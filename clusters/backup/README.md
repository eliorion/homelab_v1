# backup: Scout and CI on workstation-01 while the Talos cluster is off

Single-node k3s on workstation-01 (NixOS module `k3s.nix` in Eliorion-Forge/workstation-01). Flux
follows branch `scout-only` and only `clusters/backup`. **Never merge this branch into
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

## Scout for assistants

Scout's own MCP endpoint, `https://scout.eliorion.fr/api/mcp` (`webapp.mcp.enabled`, `apps/staging/fbref/README.md`).
No realm import runs here, so its two Keycloak clients are added by hand, once, BEFORE the switch:
admin console, realm `staging-apps`, Clients > Import client, one file at a time, Save:
`clusters/backup/identity/clients/claude-code.json`, then `chatgpt.json`. They are the clients of
`infrastructure/services/base/keycloak/realm/realm-apps.yaml` with `SCOUT_URL` filled in: change both together.
They hold no secret. They live in keycloak-db, so copying it back to Talos carries them along.

Check: `curl -si -X POST https://scout.eliorion.fr/api/mcp` answers 401 with a `WWW-Authenticate` header.

## Other apps

- `asp`: web app on asp-db restored from R2 (backup of 2026-12-25 03:05 UTC). It only reads, so nothing to copy back.
  Its admin UI stays off: no login, and the tunnel has a public route to it.
- `harbor`: started empty, only for CI's E2E images, reachable from this machine alone (`registry.eliorion.fr` =
  10.43.0.112 in `/etc/hosts` and in the Dagger engine). Its certificate is a copy valid to 2027-02-12, not renewed here.
- `homepage`: links and status of what runs here, https://workstation-01.tail45b0ca.ts.net (tailnet only). Set once on the
  machine, kept over reboots: `sudo tailscale serve --bg --https=443 http://10.43.0.113:3000`.
- Not here: apps whose data is only on the Talos disks or on Garage (n8n, OpenBao, Advisor, Quackback, AI gateway,
  MLflow, scraper, GLPI, Linkding, Audiobookshelf, AzuraCast).
