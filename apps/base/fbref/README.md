# fbref

`fbref` is the football-data application: an ingest process that drives a breadth-first crawl of
fbref.com and transfermarkt.com, an admin UI, and `fbref-mcp`, a read-only MCP server over the
resulting database. Like `asp`, this directory holds no application manifests — a single
`HelmRelease` points at the `k8s/charts/fbref` chart in the private `asp` repository, and the
values here are environment overrides only. fbref runs in its own `fbref` namespace against its
own CNPG cluster `fbref-db`, and it is the first and currently only client of the central
scraper platform. `fbref-mcp` is the one publicly reachable surface in this stack (currently switched off, see the values table).

## How it is wired

Shared by both clusters. Talos adds the feedback board in `../../staging/fbref/`; the backup cluster turns off what it lacks in
`../../backup/fbref/`, and runs a second release under the name `scout` from `../../backup/scout/`.

Files in this directory:

| File | What it does |
|---|---|
| `kustomization.yaml` | lists `release.yaml`. It sets no `namespace:` — the release targets `fbref` itself |
| `release.yaml` | `HelmRelease` `fbref` in `flux-system`, `targetNamespace: fbref` |

`release.yaml` settings: `interval: 30m`, chart `k8s/charts/fbref` from GitRepository `fbref`
with `chart.spec.interval: 12h` and `reconcileStrategy: Revision`,
`install.createNamespace: true`, `install.remediation.retries: 3`, `upgrade.remediation`
`retries: 3` / `strategy: rollback`, and `test.enable: true`.

Values set here:

| Value | Setting |
|---|---|
| `global.imagePullSecrets` | `ghcr-pull-secret` — the private GHCR image |
| `adminUi.service.annotations` | `tailscale.com/expose: "true"`, `tailscale.com/hostname: fbref-admin-ui` |
| `otel.enabled` | `true` |
| `otel.endpoint` | `http://alloy-receiver.monitoring.svc.cluster.local:4318` |
| `otel.environment` | `staging` |
| `engine.sites` | `"fbref,transfermarkt"` |
| `engine.maxInFlightOverrides.transfermarkt` | `10` |
| `mcp.enabled` | `false` — SWITCHED OFF (memory on staging-controlplane-1): no Deployment, Service, egress policy, family-counts CronJob or mcp_ro helm test. The settings below stay so waking it is one flip |
| `components.fbref-vision.enabled` | `false` — SWITCHED OFF, same reason. Vision runs requested from the admin UI stay `pending` until it is back |
| `mcp.auth.enabled` | `true` |
| `mcp.auth.issuerUrl` | `https://staging-keycloak.eliorion.fr/realms/mcp` |
| `mcp.auth.resourceUrl` | `https://fbref-mcp.eliorion.fr/mcp` |
| `mcp.auth.requiredScopes` | `mcp:tools` |
| `mcp.allowedHosts` | `fbref-mcp.eliorion.fr`, `fbref-mcp:8080`, `fbref-mcp.fbref.svc.cluster.local:8080`, `localhost:*` |
| `mcp.originAllowlist` | `https://claude.ai`, `https://chatgpt.com` |

Flux applies this through the `apps` Kustomization in
[`../../../clusters/staging/apps.yaml`](../../../clusters/staging/apps.yaml) (`path: ./apps/staging`,
`prune: true`, SOPS decryption, `dependsOn: db-migrations`); `apps/staging/kustomization.yaml`
lists `fbref/` explicitly.

The chart lives in the private `asp` repository. GitRepository `fbref` is declared in
[`../../../clusters/staging/sources.yaml`](../../../clusters/staging/sources.yaml) — note that
there is no `clusters/staging/fbref-source.yaml`, all four app sources share that one file. It
points at `ssh://git@github.com/Eliorion/asp`, branch `main`, read-only `asp-deploy-key` Secret,
`interval: 1m0s`, with an `ignore` block narrowed to `/k8s/charts/fbref/`.

Everything else fbref depends on is owned elsewhere:

- The `fbref` namespace, the CNPG cluster `fbref-db` and the `fbref-mcp-ro` credential Secret —
  [`../../base/databases/fbref/README.md`](../../base/databases/fbref/README.md).
- `ghcr-pull-secret` — mirrored into `fbref` by the central reflector source,
  [`../../../infrastructure/controllers/staging/reflector/README.md`](../../../infrastructure/controllers/staging/reflector/README.md).
- The public route for `fbref-mcp.eliorion.fr` — a Cloudflare Tunnel route configured in the
  vendor dashboard, not an Ingress object:
  [`../../../infrastructure/services/staging/cloudflare/README.md`](../../../infrastructure/services/staging/cloudflare/README.md).
- The `mcp` Keycloak realm, its `mcp:tools` scope and the audience mapper —
  [`../../../documentations/02-keycloak.md`](../../../documentations/02-keycloak.md) and
  `infrastructure/services/base/keycloak/realm/realm-mcp.yaml`.
- The scraping itself — [`../scraper/README.md`](../scraper/README.md).
- The trace collector `alloy-receiver` and the Tempo store —
  [`../../../monitoring/controllers/base/alloy/README.md`](../../../monitoring/controllers/base/alloy/README.md).

The admin UI is reached on the tailnet at `https://fbref-admin-ui.<your-tailnet>.ts.net`.

### Overlays

There is no `apps/base/fbref/`: this staging directory is the whole
component.

## Why it is like this

**Values here are environment overrides, never image tags.** `images.fbref.tag` lives in the
chart's `values.yaml` and CI bumps it on every fbref release; combined with
`reconcileStrategy: Revision`, a release rolls out with zero manual steps and no commit in this
repository.

**`install.createNamespace: true` on a namespace someone else owns.** The `fbref` namespace is
created by the databases tier, which runs first in the `databases` → `db-migrations` → `apps`
chain. `createNamespace` is harmless belt-and-braces in case the app tier ever races ahead.

**Failure handling.** `upgrade.remediation` `retries: 3` / `strategy: rollback` means a failed
upgrade — pods never Ready, or a failing helm test — reverts to the last released revision
instead of sticking half-deployed. `test.enable: true` runs the chart's own test hooks (a psql
probe of `url_queue`, and a POST to `http://fbref-mcp:8080/mcp`) after every install and
upgrade; a failure marks the release failed, which is what feeds that rollback remediation.

**Scraping moved out of this chart.** The in-chart scraper lanes and FlareSolverr are retired
(chart defaults `scraper.enabled: false` and `flaresolverr.enabled: false`). The central scraper
service (`apps/staging/scraper`) now scrapes fbref through its own FlareSolverr, routed via the
Tailscale egress proxy to the `rsp-asp` residential exit — that is the scraper release's `solver`
block plus `engine.pools[tailscale]`. `fbref-ingest` drives the BFS: it claims from `url_queue`,
POSTs to `/v1/scrape`, writes the results and enqueues the discovered links. It sends only `url`
and `kind`; the scraper platform assigns the residential egress pool. Hence there is no proxy
configuration here — the chart defaults (`ingest.enabled: true`) suffice.

**transfermarkt is a second source on the same process.** The chart default for `engine.sites` is
`"fbref"` alone. transfermarkt already has its own `site_config`/grammar row, antibot pin and
egress floor on the scraper platform, and a 200-request live verify through the pinned
`camoufox_replay` lane showed zero `antibot_escalated` events (the transfermarkt-onboarding study
in the asp repository, phases 0 and 1). Setting `sites: "fbref,transfermarkt"` is that study's
phase 5 switch. The first crawl is deliberately small: `comp_codes` is seeded to `["GB1"]` only
and every `crawl_*` flag stays off except the confederation-index seed.

**`maxInFlightOverrides.transfermarkt: 10` is small on purpose.** A newly onboarded source shares
the same two residential pools every other site on the scraper platform draws from. Widen it
once phase 5's throughput and error-rate checks are clear.

**Tracing is switched on here, not in the chart.** The chart's `otel` block is off by default;
enabling it gives the engine, the audit and refresh CronJobs, `fbref-mcp` and the admin UI the
`OTEL_*` environment, and each NetworkPolicy one egress rule to `monitoring` on TCP 4318. The
services then send traces over OTLP/HTTP to `alloy-receiver`, which forwards them to Tempo.
Traces only: stdout logs already reach Loki, and each JSON log line written inside a span
carries `trace_id`/`span_id`, which `alloy-node` turns into a link to the trace. fbref was the
pilot, before scraper and asp. Setting `otel.enabled: false` is the one-commit rollback; an
unreachable collector only drops spans.

**The MCP server is the one public surface, so it is authenticated.** It is reached at
`https://fbref-mcp.eliorion.fr/mcp` through the Cloudflare tunnel — there is no Ingress object —
because hosted AI providers must be able to call it: claude.ai on the web and ChatGPT connectors
call from the provider's cloud, where a `kubectl port-forward` is invisible. Without
`mcp.auth.enabled: true` that route would publish an unauthenticated reader of the whole fbref
database. Authentication is a Keycloak realm (`mcp`) on the self-hosted Keycloak; this server
only verifies tokens, it never issues them.

**`resourceUrl` exists because Keycloak 26 has no RFC 8707.** The audience cannot be requested per
resource, so it is stamped by a mapper on the `mcp:tools` **default** client scope
(`infrastructure/services/base/keycloak/realm/realm-mcp.yaml`). `resourceUrl` is this server's
identity and the `aud` every token must carry, which is what stops a token minted for another
client in the same realm being replayed here.

**`allowedHosts` and `originAllowlist` are DNS-rebinding protection.** The in-cluster host entries
are not optional (see Traps). A missing `Origin` header is always allowed, which is what keeps
CLI clients working while still fencing browser origins to the two hosted connectors.

## Traps

- **Never set image tags in `release.yaml`.** The chart's `values.yaml` owns them and CI bumps
  them.
- **`mcp.auth.issuerUrl` is compared to the token's `iss` by exact string.** A trailing slash
  breaks every token.
- **`mcp.auth.resourceUrl` must match the `aud` stamped by the audience mapper** on the `mcp:tools`
  default client scope in `infrastructure/services/base/keycloak/realm/realm-mcp.yaml`. If the two
  drift apart, every token is rejected. Keeping `mcp:tools` a *default* scope is part of the same
  contract — see [`../../../documentations/02-keycloak.md`](../../../documentations/02-keycloak.md).
- **`issuerUrl` and `resourceUrl` must both be set when `mcp.auth.enabled: true`.** The server
  exits non-zero otherwise, so a half-configured switch cannot ship — but do not read that as
  permission to disable auth: the tunnel route is public.
- **`allowedHosts` must keep its in-cluster entries.** `Host` is matched exactly and the chart's
  helm test hook POSTs to `http://fbref-mcp:8080/mcp`. Listing only the public hostname turns
  every helm test — and therefore every Flux upgrade — into an HTTP 421.
- **`allowedHosts` and `originAllowlist` must be set together.** The server refuses to start with
  only one of them.
- **A missing `Origin` header is always allowed.** `originAllowlist` fences browsers, not
  scripts; it is not the access control — the Keycloak token is.
- **`engine.sites` is one process driving both sources.** Adding a site here without its
  `site_config`/grammar row and antibot pin on the scraper platform starts crawling a source the
  platform cannot pace.
- **Do not raise `maxInFlightOverrides.transfermarkt` casually.** The two residential pools are
  shared with every other site; extra in-flight work for one source comes out of the others.
- **`otel.endpoint` is the OTLP/HTTP base URL, port 4318, without `/v1/traces`.** The SDKs append
  the path. Port 4317 is gRPC, and the chart's egress rule opens `otel.collector.port` (4318)
  only.
- **`reconcileStrategy: Revision` plus the GitRepository `ignore` block are a pair.** Widen the
  `ignore` allowlist beyond `/k8s/charts/fbref/` and every unrelated commit to the `asp`
  repository re-reconciles this release.

## Operating it

```sh
kubectl kustomize apps/staging/fbref        # render check before commit
flux get helmreleases -n flux-system fbref
flux reconcile helmrelease fbref -n flux-system --with-source
kubectl -n fbref get pods
```

Check the public MCP surface (401 without a token is the expected answer):

```sh
curl -si https://fbref-mcp.eliorion.fr/mcp | head -1
curl -sS https://fbref-mcp.eliorion.fr/.well-known/oauth-protected-resource/mcp
```

Traces in Grafana (Explore → Tempo, TraceQL):

```
{resource.service.namespace="fbref"}
{name="fbref-engine.tick"}
{resource.service.name="fbref-mcp" && kind=server}
```

More probes, and the tunnel-side configuration, are in
[`../../../infrastructure/services/staging/cloudflare/README.md`](../../../infrastructure/services/staging/cloudflare/README.md).

## Scout login (asp docs/17 §3)

`webapp.auth` turns on Scout's own login: Auth.js in the webapp against the Keycloak realm
`staging-apps`, client `scout`. Anyone may request an account on Keycloak's sign-up form (it lands in
the group `scout-requests`); the owner approves by moving it to `scout-users` (admin console,
tailnet). An account without `scout-users` sees a "waiting for approval" page. The Secret
`scout-oidc-client` (`client-secret`, `auth-secret`) is born in `identity` from OpenBao and
reflected here (infrastructure/services/base/keycloak/README.md, "Scout and Quackback").

Inert until the asp fbref chart and the fbref-webapp image both carry the login. Until it is
verified live, Scout's Cloudflare Access application stays in front (two gates, both pass);
delete that application only afterwards (infrastructure/services/staging/cloudflare/README.md §5).

## Scout for assistants (asp docs/42)

`webapp.mcp.enabled` opens `https://scout.eliorion.fr/api/mcp`, where a customer's own assistant
(Claude Code, ChatGPT) reads and writes that customer's data. It is the ONLY MCP server running here
(`mcp.enabled` above stays off) and the only one that reaches the customer database. Sign-in: the
Keycloak clients `claude-code` and `chatgpt` (infrastructure/services/base/keycloak/README.md). Each
customer still has to allow it on `/account`, where the default is nothing. The audience in those
clients is `$(env:SCOUT_URL)/api/mcp` and must stay equal to `webapp.siteUrl` + `/api/mcp`.

Check: `curl -si -X POST https://scout.eliorion.fr/api/mcp` answers 401 with a `WWW-Authenticate` header.
Switch off for everyone: `webapp.mcp.enabled: false`. One account: take it out of `scout-users`
(refused within 5 minutes). One lost device: Keycloak admin > Users > Consents > revoke the client.

## ML pipelines (asp docs/25, docs/27)

The ML runs (the lake extract, trainings, the step-up publication) execute in **`mlops`**, from the
`mlops-pipelines` code location (`../../../infrastructure/services/base/mlops/README.md`). fbref only
provides the database roles and the schema the results land in (`model.*`, asp docs/27 D2):

| Object | Where | What |
|---|---|---|
| roles `ml_ro`, `model_rw` (LOGIN) | `../../base/databases/fbref/database.yaml` | asp fbref V60 (reads every schema) and V59 (writes `model.*`); the run pods read the **replica** as `ml_ro` |
| Secrets `fbref-model-rw`, `fbref-mlflow-pipelines` (the reader `ml_ro`'s Secret `ml-ro` is born in `mlops` and reflected here, asp docs/27 D10) | `../../staging/databases/fbref/externalsecrets.yaml` | OpenBao `kv/fbref/*` (this namespace is onboarded: `eso-namespaces.txt`); CNPG reads the role Secrets here, and reflector copies both into `mlops` |

**Seed before the first reconcile** (hex only), then create the MLflow user once MLflow and the entry
exist:

```sh
mise bao kv put kv/fbref/model-rw password="$(openssl rand -hex 32)"
mise bao kv put kv/fbref/mlflow-pipelines password="$(openssl rand -hex 32)"
mise mlflow-user pipelines kv/fbref/mlflow-pipelines
```

Without them the two ExternalSecrets stay `SecretSyncedError` and CNPG keeps `model_rw` NOLOGIN;
the code server still runs, only a launched run fails.

Verify:

```sh
kubectl -n fbref get externalsecret,secret | grep -E 'ml-ro|model-rw|mlflow-pipelines'
kubectl -n mlops get secret | grep -E 'fbref-|s3-ml-lake|mlops-dagster-db'
kubectl -n fbref get cluster fbref-db -o jsonpath='{.status.managedRolesStatus.byStatus}'; echo
```

## Scout judging (asp docs/38)

Experts in the Keycloak group **`scout-raters`** (realm `staging-apps`, members added by hand) rate the
similar-players lists in Scout; the judgements train and evaluate the model and are never shown to
customers. The write path is the role `scout_judge` (asp fbref V96: EXECUTE on four `judge.*` functions,
nothing else), used by the webapp's second pool on the primary.

| Object | Where | What |
|---|---|---|
| role `scout_judge` (LOGIN) | `../../base/databases/fbref/database.yaml` | managed role, password from Secret `fbref-scout-judge` |
| Secret `fbref-scout-judge` | `../../staging/databases/fbref/externalsecrets.yaml` | OpenBao `kv/fbref/scout-judge` (password) |
| Keycloak group `scout-raters` | realm `staging-apps`, by hand | no mapper change: the existing `groups` claim carries it |

**Seed before merging** (hex only):

```sh
mise bao kv put kv/fbref/scout-judge password="$(openssl rand -hex 32)"
```

Then turn the feature on in `release.yaml` (`webapp.judge.enabled: true`) once the webapp release that
carries it is deployed. Each judgement stores the rater's Keycloak account id (asp fbref V97).
