# apps

The application tier: the workloads this cluster exists to run, as opposed to the operators and
platform services under `infrastructure/`. It follows the same `base/` plus overlay pattern as
every other tier — `base/` holds what does not change between environments, `staging/` holds the
differences plus everything encrypted. `backup/` is the overlay of the second cluster, see
[below](#backup-the-second-cluster). Several
components have no `base/` at all, because they are little more than a `HelmRelease` wrapping a
chart that lives in another repository.

## How it is wired

Three Flux Kustomizations in
[`../clusters/staging/apps.yaml`](../clusters/staging/apps.yaml) drive this tier, in order:

| Kustomization | Path | Notes |
|---|---|---|
| `databases` | `./apps/staging/databases` | `dependsOn` `infra-cnpg-plugin` and `infra-reflector`, `wait: true` — Ready once every CNPG Cluster has a serving primary (`healthCheckExprs`) |
| `db-migrations` | `./apps/staging/databases/db-migrations` | `dependsOn` `databases`, `force: true`, `wait: true` — Ready only when the Flyway Job completes |
| `apps` | `./apps/staging` | `dependsOn` `db-migrations`, `prune: true`, SOPS decryption |

On a release, running pods keep the previous image tags while the migration Job runs; the new
tags only apply once the Job has completed. A fourth Kustomization, `lab`
([`../clusters/staging/lab.yaml`](../clusters/staging/lab.yaml)), reconciles `./apps/staging/lab`
and depends on `databases` and `infra-reflector`.

`apps/staging/kustomization.yaml` is the only tier-level kustomization in this directory tree. It
lists its components explicitly:

```
asp/  audiobookshelf/  azuracast/  fbref/  glpi/  linkding/  n8n/  nextcloud/  quackback/  scraper/
```

`databases/` and `lab/` are deliberately absent from that list: each is applied by its own Flux
Kustomization, and listing them here would make the `apps` Kustomization fight those.

Four of the components are thin wrappers around Helm charts kept in the private `asp`
repository: `asp`, `fbref`, `scraper` and `lab`. Each has its own GitRepository object in
[`../clusters/staging/sources.yaml`](../clusters/staging/sources.yaml), all four sharing the
read-only `asp-deploy-key` Secret, and each is narrowed by an `ignore` allowlist down to a single
chart path — because those HelmReleases use `reconcileStrategy: Revision`, so any new artifact
revision triggers an upgrade and the artifact must only change on chart and tag commits, never on
application-code churn.

Component documentation lives with the component, in `apps/base/<app>/README.md` where that
component has a base overlay and in its own directory otherwise:

| Component | README |
|---|---|
| asp | [`base/asp/README.md`](base/asp/README.md) |
| fbref | [`base/fbref/README.md`](base/fbref/README.md) |
| scraper | [`base/scraper/README.md`](base/scraper/README.md) |
| lab | [`staging/lab/README.md`](staging/lab/README.md) — staging-only, own Flux Kustomization |
| databases | one README per cluster under `base/databases/<project>/` |
| db-migrations | [`staging/databases/db-migrations/README.md`](staging/databases/db-migrations/README.md) — staging-only, own Flux Kustomization |
| azuracast | [`base/azuracast/README.md`](base/azuracast/README.md) |
| n8n | [`base/n8n/README.md`](base/n8n/README.md) |
| quackback | [`base/quackback/README.md`](base/quackback/README.md) |
| audiobookshelf, glpi, linkding | see each component's own directory |

## `backup/`, the second cluster

What runs on the backup k3s cluster (`clusters/backup`, machine workstation-01), laid out like
`staging/`. `clusters/backup/*.yaml` holds the Flux Kustomizations only, one per component, so there is
no tier-level kustomization here. Its secrets are encrypted for that machine's own key (`.sops.yaml`),
which opens nothing of the Talos cluster.

| Path | What it is |
|---|---|
| `backup/fbref/` | Scout as visitors see it today, on `fbref-db`; also Laya, the decision model |
| `backup/asp/` | the asp web app |
| `backup/scout/` | Scout under its product name, on `scout-soccer-db` (suspended) |
| `backup/scraper/` | the crawler platform (suspended) |
| `backup/databases/<name>/` | one folder per database; `scout-soccer-db` and `scraper` are suspended |

The suspended ones wait for [`../clusters/backup/scout-soccer-db.md`](../clusters/backup/scout-soccer-db.md). The
platform services of that cluster are in `../infrastructure/services/backup/`, laid out the same way.

## Why it is like this

**The resource list in `apps/staging/kustomization.yaml` is explicit rather than a directory
scan.** The `apps` Kustomization would otherwise pick up `databases/` and `lab/`, which are owned
by their own Flux Kustomizations with their own ordering and `wait` semantics. Two Kustomizations
applying the same objects is drift by construction.

**The chain is `databases` → `db-migrations` → `apps`.** Schema first, then images: the migration
Job runs while the old pods are still serving, and `wait: true` on both upstream Kustomizations
means a failed migration stops the app rollout instead of shipping code against an unmigrated
database.

**`databases` waits for each primary, not for the whole Cluster.** Its `healthCheckExprs` count
a CNPG Cluster healthy once `status.currentPrimary` is listed in `status.instancesStatus.healthy`,
instead of the Cluster's `Ready` condition, which turns False whenever any replica is down. On
2026-10-13 one broken replica in each of `n8n-db` and `scraper-db` held `db-migrations` and every
app rollout for 21 hours (doc 20 records the same stall during the fbref re-clone). A primary that
is down still gates the chain, as it must; a missing replica fires `CNPGReplicaNotStreaming`
(`monitoring/configs/staging/cnpg-alerts/`) instead. A Cluster annotated `cnpg.io/hibernation: "on"` also counts as healthy: it has no pods, so no primary can
be listed, and without this clause switching one off would stall `databases` and everything behind it.
A new Cluster has no status yet, so the
expression errors and Flux keeps waiting until its primary is up — the intended first-install gate.

**Some components have no `base/`.** A component that exists in exactly one environment and is
little more than a single `HelmRelease` gains nothing from a base plus a one-line overlay.
`asp`, `fbref`, `scraper` and `lab` are all in that position — `lab` adds a `Namespace` object,
the other three are the release alone — so their whole definition is the staging directory.
Because encrypted files never live in `base/`, anything that carries a SOPS secret ends up in an
overlay regardless.

**There is no `production/` overlay.** The unused production tree (never reconciled, no
tier-level `kustomization.yaml`) was deleted on 2026-09-15. See the open-work section of
[`../documentations/14-design-decisions.md`](../documentations/14-design-decisions.md).

## Traps

- **Do not add `databases/` or `lab/` to `apps/staging/kustomization.yaml`.** They belong to their
  own Flux Kustomizations; the explicit resource list is what keeps them out.
- **A new component under `apps/staging/` is invisible until it is listed** in that same file.
- **`apps/base/` has no tier-level `kustomization.yaml`.** Only
  `apps/staging/` does. Do not assume a base aggregate exists.
- **Encrypted files never live in `base/`**, so a base kustomization always renders without an age
  key.
- **The four external charts are pinned by GitRepository `ignore` allowlists.** Widening one makes
  every unrelated commit in the `asp` repository re-reconcile that release, because the
  HelmReleases upgrade on artifact revision.

## Operating it

```sh
kubectl kustomize apps/staging               # render check before commit
flux get kustomizations | grep -E 'databases|db-migrations|apps|lab'
flux get helmreleases -A
```
