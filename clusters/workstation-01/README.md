# workstation-01: Scout while the Talos cluster is off

Single-node k3s on workstation-01 (NixOS module `k3s.nix` in Eliorion-Forge/workstation-01). Flux
follows branch `scout-only` and only `clusters/workstation-01`. **Never merge this branch into
`main`, and never point it at `main`**: `main` is the Talos cluster.

Bootstrap, once: create the Secret `flux-system` (read-only deploy key of homelab_v1) in namespace
`flux-system`, then

```sh
kustomize build --load-restrictor LoadRestrictionsNone clusters/workstation-01 | kubectl apply --server-side -f -
```

(twice: the first run registers the CRDs).

## State

Secrets: `workstation-01/reencrypt-secrets` copies them from the staging files for this machine's key.
`scout-oidc-client` is not in git on Talos: its client secret is read from the restored Keycloak
database, its `auth-secret` is new (everyone signs in again).

`scout-tunnel` stays suspended until cloudflared is stopped on Talos.

- The restore is one-shot: for the final switch, delete the Clusters so they restore again from the
  last backup written by Talos. `scout-customer` is the exception:
  its data was copied with pg_dump, so repeat the copy.
- When Talos comes back, stop `scout-tunnel` BEFORE its cloudflared starts. Its databases resume where
  they stopped: notes, lists and accounts written here in between are lost unless copied back first.
