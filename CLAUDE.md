# k3s cluster for learning

3-node bare-metal **Talos Linux** cluster (`Homelab_staging`:
`staging-controlplane-1/2/3` at `192.168.1.101-103`, API VIP `192.168.1.100`;
Talos `v1.14.2`, k8s `v1.36.1`, all control planes also run workloads) managed
entirely by **Flux GitOps** — never `kubectl apply` resources by hand; change
the YAML, commit, push, let Flux reconcile. (Migrated from a single-node k3s
box — the repo name is historical; see `documentations/06`–`08`.)

## Where the documentation lives

**Read the local `README.md` before editing a directory.** Every component owns
one, and it carries what the manifests no longer say: how the component is
wired, why, and what breaks if you change it. Start at the tier README
(`infrastructure/controllers/`, `infrastructure/services/`, `apps/`,
`monitoring/`, `clusters/`, `scripts/`, `bootstraping/`) and follow it down.

`documentations/` holds the numbered narrative guides — migrations, incidents,
drills — that span more than one component:
`00` bootstrap, `01` architecture, `02` Keycloak, `03` database backups,
`04` CI runners and cache, `05` alerting, `06`/`07` Talos + Longhorn migration
and HA, `08` Cilium CNI and ingress, `09` etcd backup and DR, `10` n8n,
`11`/`13` AzuraCast capacity, `12` Garage object storage,
`14` design decisions, `15` node-1 spare-disk expansion,
`16` USB disk qualification for Ceph,
`17` LINSTOR + SeaweedFS migration, `18` observability (Loki, Tempo, Alloy,
Dagger CI telemetry), `20` cluster health 2026-10 (etcd timing, OOM limits,
`ssd-cnpg`, CPU right-sizing).

## Repo layout

- `bootstraping/` — Talos layer: `render.sh` runs `talosctl gen config` with
  `patches/` to render the 3 node configs to `clusterconfig/`; secrets in
  `talsecret.sops.yaml`
- `clusters/staging/` — Flux entrypoints pointing at the tiers below; `clusters/backup/` — the same for the k3s
  cluster on workstation-01, whose overlays are named `backup/`
- `infrastructure/controllers/` — operators; `infrastructure/services/` —
  platform workloads; `apps/`, `monitoring/` — application and monitoring tiers
- Each tier uses `base/` + one overlay per cluster: `staging/` (Talos) and
  `backup/` (workstation-01). `clusters/<name>/` holds Flux objects only, never
  app settings or secrets.

## Documentation convention (applies to every change)

- **Every subcomponent directory owns a `README.md`**, and that file carries the
  explanation: what the component is, how it is wired, why it is wired that way,
  what was rejected, and what breaks if you change it. For a component with
  `base/` + overlays the README lives in `base/<component>/`; an overlay-only
  component keeps it in its own directory, and it covers the overlays too.
- **Manifests carry almost no comments.** A comment survives in a manifest only
  if it is a *trap marker* — a constraint whose violation breaks something
  concrete: a workaround pin, an inverted flag, a value that must match another
  file, a "do not set this", a field the operator silently ignores. One short
  line naming what a non-obvious block does is allowed on top of that. Anything
  longer, and anything explaining *why*, goes to the README.
- **Rationale: context is expensive.** A manifest should be the smallest thing
  that still answers "can I change this line safely". The README answers "why is
  it like this". Prose in YAML is re-read by every agent and every reviewer that
  opens the file, whether or not they needed it.
- When you touch a directory that still carries prose comments, move them to its
  README as part of the change rather than leaving two sources of truth.
- The same rule applies to `scripts/` and any code: file-level and inline
  comments only where a reader would otherwise break something. Two scripts
  print their own header via `sed` (`etcd-restore-drill`, `sops-updatekeys`), so
  there the header *is* the `--help` output — check `scripts/README.md` first.

### Three exceptions, all load-bearing

- **`configMapGenerator` inputs are content, not annotation.** Editing a comment
  in `infrastructure/services/staging/garage-gateway/haproxy.cfg` or in
  `infrastructure/services/base/keycloak/realm/realm-{mcp,master,apps}.yaml`
  changes the generated ConfigMap's hash, which rolls HAProxy and re-runs the
  realm import Job. Leave their comments alone.
- **SOPS files are never edited by hand** for comment cleanup (`*.enc.yaml`,
  `talsecret.sops.yaml`). Their `.example` templates are fair game.
- **Vendored upstream manifests** (anything under an `upstream/` directory) keep
  the vendor's comments verbatim; describe them in the README instead.

## Conventions

- Secrets: two systems. Application credentials live in **OpenBao** and reach pods
  through a namespaced External Secrets `SecretStore`; bootstrap, recovery,
  alerting-path and data-encryption keys stay SOPS-encrypted (`*.enc.yaml`, age
  key, see `.sops.yaml`). The rule and the list are in
  `infrastructure/services/base/openbao/README.md`. Never
  commit plaintext secrets. No `.enc.yaml` lives under a `base/` path.
- Chart versions are pinned and Renovate bumps them. Container image tags under
  `apps/` are **not** — `renovate.json` scopes the kubernetes manager to
  `/apps/.+/db-migrations/.+\.yaml$/` and `infrastructure/` (minus `upstream/`
  and `policies/tests/`), so every other image pin is manual. The
  two ARC charts (`gha-runner-scale-set-controller` and `gha-runner-scale-set`)
  must stay on the same version.
- Node config is rendered by **plain `talosctl`** (talhelper was archived and
  removed 2026-10-09): edit `bootstraping/patches/` (versions and per-node facts in
  `bootstraping/render.sh`), run `bootstraping/render.sh`, review
  `talosctl apply-config --dry-run`, then apply. Never regenerate `talsecret`
  (new PKI = dead cluster).
- CNI is **Cilium** `1.20.2`, kube-proxy-free, with LB-IPAM (`192.168.1.110-130`)
  + L2 announce and Gateway API — `infrastructure/controllers/base/cilium/README.md`.
- Storage: **LINSTOR/DRBD** (Piraeus) is the block tier — class `ssd`, the
  cluster default, two replicas plus a diskless tiebreaker across all three
  nodes. **SeaweedFS** is the bulk and S3 tier — class `hdd`. **Longhorn and
  Rook/Ceph are both gone**, removed 2026-08-24. Read
  `documentations/17-linstor-seaweedfs-migration.md` before touching storage:
  node-3 carries no HDD, so SeaweedFS has only two data nodes and the `hdd`
  tier goes read-only — reads keep serving — if either one is lost.
- CI is two ARC scale sets; images cache in **Harbor**, language packages
  (PyPI) in Nexus — `infrastructure/services/staging/arc-runner-set/README.md`.
- Backups are CNPG → R2 or Garage and etcd → Garage, age-encrypted with an
  **offline** key — `infrastructure/services/base/etcd-backup/README.md`.

## Verify changes

```bash
kubectl kustomize infrastructure/services/staging   # render check before commit
flux get kustomizations
flux get helmreleases -A
```

For Talos node-config changes (`bootstraping/patches/`, `bootstraping/render.sh`):

```bash
bootstraping/render.sh   # renders + validates all three
talosctl -n 192.168.1.101 apply-config --mode=no-reboot --dry-run \
  --file bootstraping/clusterconfig/Homelab_staging-staging-controlplane-1.yaml
```
