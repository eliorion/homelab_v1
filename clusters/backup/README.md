# backup: Scout and CI on workstation-01 while the Talos cluster is off

Single-node k3s on workstation-01 (NixOS module `k3s.nix` in Eliorion-Forge/workstation-01). Flux
follows branch `scout-only` and only `clusters/backup`, which holds the Flux Kustomizations; what they apply is in
`apps/backup/` and `infrastructure/services/backup/`. **Never merge this branch into
`main`, and never point it at `main`**: `main` is the Talos cluster.

Bootstrap, once: create the Secret `flux-system` (read-only deploy key of homelab_v1) in namespace
`flux-system`, then

```sh
kustomize build --load-restrictor LoadRestrictionsNone clusters/backup | kubectl apply --server-side -f -
```

(twice: the first run registers the CRDs).

## State

Secrets: `reencrypt-secrets` copies them from the staging files for this machine's key.
`scout-oidc-client` is not in git on Talos: its client secret is read from the restored Keycloak
database, its `auth-secret` is new (everyone signs in again).

The public tunnel runs HERE since 2026-12-25. On Talos, Deployment `cloudflare/cloudflared` is at 0 replicas with
the annotation `kustomize.toolkit.fluxcd.io/reconcile: disabled`, so Flux there leaves it stopped, even after a reboot.
To go back: suspend `scout-tunnel` and scale cloudflared to 0 here, copy `scout-customer` and `keycloak-db` back,
then remove that annotation on Talos (Flux restores the 2 replicas).

- The restore is one-shot: for the final switch, delete the Clusters so they restore again from the
  last backup written by Talos. `scout-customer` is the exception:
  its data was copied with pg_dump, so repeat the copy.
- When Talos comes back, stop `scout-tunnel` BEFORE its cloudflared starts. Its databases resume where
  they stopped: notes, lists and accounts written here in between are lost unless copied back first.

Keycloak admin console: https://workstation-01.tail45b0ca.ts.net:8443/admin/ (tailnet). Set once on the machine, kept over
reboots: `sudo tailscale serve --bg --https=8443 https+insecure://<ClusterIP of identity/keycloak-service>:8443`.
The `master` realm's Frontend URL in keycloak-db follows it. After copying keycloak-db back to Talos, set it back to
https://keycloak-admin.tail45b0ca.ts.net, or the console there redirects here.

Scout's MCP (`/api/mcp`, asp docs/42) is on. Its Keycloak clients `claude-code` and `chatgpt` were imported by hand in the
admin console (no realm import here); on Talos the realm import creates them.

Move of Scout to the compact `scout-soccer-db`, and the crawler here: [scout-soccer-db.md](scout-soccer-db.md) (done
2026-12-29; `fbref-db` and the old web app stay as the fallback). Admin pages, tailnet only, no login: Scout
https://workstation-01.tail45b0ca.ts.net:8449, crawler https://workstation-01.tail45b0ca.ts.net:8450. Set once on the machine,
kept over reboots: `sudo tailscale serve --bg --https=8449 http://<ClusterIP of scout/admin-ui>:8080`, 8450 for `scraper/admin-ui`.

## Other apps

- `asp`: web app on asp-db restored from R2 (backup of 2026-12-25 03:05 UTC). It only reads, so nothing to copy back.
  Its admin UI stays off: no login, and the tunnel has a public route to it.
- `harbor`: started empty, only for CI's E2E images, reachable from this machine alone (`registry.eliorion.fr` =
  10.43.0.112 in `/etc/hosts` and in the Dagger engine). Its certificate is a copy valid to 2027-02-12, not renewed here.
- `homepage`: links and status of what runs here, https://workstation-01.tail45b0ca.ts.net (tailnet only). Set once on the
  machine, kept over reboots: `sudo tailscale serve --bg --https=443 http://10.43.0.113:3000`.
- `ai-gateway`: Bifrost, started empty, https://workstation-01.tail45b0ca.ts.net:8446 (tailnet only, login in Secret
  `ai-gateway-admin`). Set once on the machine, kept over reboots: `sudo tailscale serve --bg --https=8446 http://10.43.0.114:8080`.
  Models and Scout's virtual key are declared in `infrastructure/services/backup/ai-gateway/release-patch.yaml`; no backup of its database.
  - `local/qwen4-35b-a3b` on `/v1/chat/completions`: on this machine's graphics card, from Docker (`serving/` in
    Eliorion-Forge/local-llm). Starts on the first request (about 90 s), stops after 10 idle minutes, answers one request at a
    time. While loaded it takes about 28 GB of memory, so CI has about 17 GB left.
  - `laya/multilingual` on `/v1/decisions` or `/typesafe/v1/systemone`: `apps/backup/fbref/laya.yaml`, always on, processor only.
  - Scout's key: Secret `scout-ai-gateway-token` in `fbref` (same value as `SCOUT_VIRTUAL_KEY` of the gateway). It opens these
    two models only. Scout's web app may reach the gateway but does not use it yet.
- Not here: apps whose data is only on the Talos disks or on Garage (n8n, OpenBao, Advisor, Quackback,
  MLflow, scraper, GLPI, Linkding, Audiobookshelf, AzuraCast).
