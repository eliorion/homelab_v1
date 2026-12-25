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
