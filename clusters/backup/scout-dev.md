# Scout: production and dev

| | Production | Dev |
|---|---|---|
| Address | https://scout.eliorion.fr | the same, for a browser that chose dev |
| Version | the newest release, `0.64.0` | the next one, `0.65.0-dev.live` |
| Comes from | asp `main`, tested, when the release pull request is merged | the files of `/home/skh/repos/eliorion/scout-dev` as they are, no build, no test |
| Database | `scout-soccer-db` (namespace `scout`) | `scout-dev-db` (namespace `scout-dev`), copied from production while it runs |
| Accounts | Keycloak, client `scout` | the same: one login, one session |
| Lists, notes, settings | `scout-customer` (namespace `fbref`) | `scout-customer` (namespace `scout-dev`), empty at first |
| Migrations | the released ones | the released ones; a new one by hand, on the copy |

## Go to dev and back

The account menu has "Ouvrir la version de développement", for the group `scout-raters` (the switch `devVersion`, in
`apps/backup/scout/kustomization.yaml`); a banner on every page of dev leads back. Production's router checks that switch on every
request, because `next dev` shows its source code to whoever reaches it. While dev does not answer, that browser gets production:
no banner means production, and what is saved then is saved there.

An assistant always works on production. To try one on dev, make Claude Code send the header `Cookie: scout-db=next`.

## Change something

On workstation-01, edit `/home/skh/repos/eliorion/scout-dev`: the page follows in about a second. `git switch <branch>` puts a
branch on dev. After a change of `package.json` or `next.config.ts`: `kubectl -n scout-dev rollout restart deploy scout-dev-webapp`.
Errors: `kubectl -n scout-dev logs deploy/scout-dev-webapp -f`. To ship it: a pull request to `main`, where every check runs.

## Copy production's database

The first time, then whenever dev needs newer data or its own is broken. It only reads production, which keeps running, and
replaces the DEV database: read the namespace twice.

```sh
flux suspend kustomization scout-dev-db
kubectl -n scout-dev delete cluster scout-dev-db --ignore-not-found
for s in scout-soccer-db-replication scout-soccer-db-ca; do
  kubectl -n scout get secret $s -o json | jq '{apiVersion, kind, type, metadata: {name: .metadata.name, namespace: "scout-dev"}, data: (.data | del(.["ca.key"]))}' | kubectl apply -f -
done
flux resume kustomization scout-dev-db
kubectl -n scout exec scout-soccer-db-1 -c postgres -- psql -U postgres -c CHECKPOINT # else the copy waits for the next one
kubectl -n scout-dev wait cluster/scout-dev-db --for=condition=Ready --timeout 2h
kubectl -n scout-dev delete secret scout-soccer-db-replication scout-soccer-db-ca # they open production's database
```
