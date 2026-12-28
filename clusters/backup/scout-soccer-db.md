# fbref-db becomes scout-soccer-db, with a way back

What it does: copy `fbref-db` into a new database cluster `scout-soccer-db`, make the copy compact (260 GB to about 120 GB),
start a second Scout on it, and let the load balancer move visitors over. The old Scout and `fbref-db` keep running
untouched the whole time, and take the visitors back alone if the new side does not answer. Why: asp
`services/fbref/docs/adr/0018`.

Everything in `scout-soccer-db.yaml` is suspended. Each step below is one commit on `scout-only`.

## 0. Before merging the asp pull request

Merge this branch into `scout-only` FIRST. It sets `dbMigrate.enabled: false` on the old release and fixes its web app
versions. Without that, the asp release would run the compacting migration on the live `fbref-db`. Check:

```sh
kubectl -n flux-system get helmrelease fbref -o jsonpath='{.spec.values.dbMigrate}'   # {"enabled":false}
```

Then merge the asp pull request and wait for its releases (chart, engine, web app, migrations).

## 1. The backup key

The bucket `scout-db-cnpg` exists and is empty; every sport can share it, one folder per database cluster. In Cloudflare, R2, "Manage API tokens", create a token with
"Object Read & Write" on this bucket only. Then:

```sh
cd apps/backup/databases/scout-soccer-db
cp scout-soccer-db-r2-credentials.enc.yaml.example scout-soccer-db-r2-credentials.enc.yaml
# put the two values in the copy, then encrypt it BEFORE committing:
sops -e -i scout-soccer-db-r2-credentials.enc.yaml
grep -c 'ENC\[AES256' scout-soccer-db-r2-credentials.enc.yaml   # at least 2, or the values are not encrypted
```

## 2. Copy

`scout-soccer-db` reads the old database with its replication certificate, which lives in the other namespace:

```sh
kubectl create namespace scout
for s in fbref-db-replication fbref-db-ca; do
  kubectl -n fbref get secret $s -o json | jq '{apiVersion, kind, type, metadata: {name: .metadata.name, namespace: "scout"}, data: (.data | del(.["ca.key"]))}' | kubectl apply -f -
done
```

Set `suspend: false` on `scout-soccer-db`. The copy first waits for a checkpoint of the old database, up to 30 minutes; this
starts it at once:

```sh
kubectl -n fbref exec fbref-db-1 -c postgres -- psql -U postgres -c CHECKPOINT
kubectl -n scout wait cluster/scout-soccer-db --for=condition=Ready --timeout 3h
```

## 3. Rename the database inside the copy

The operator made an empty `scout` next to the copied `fbref`. The first query must answer 0 before the drop.

```sh
q() { kubectl -n scout exec -i scout-soccer-db-1 -c postgres -- psql -U postgres -v ON_ERROR_STOP=1 "$@"; }
q -d scout -Atc "select count(*) from pg_class where relkind = 'r' and relnamespace = 'public'::regnamespace"
q -c 'DROP DATABASE scout WITH (FORCE)' -c "select pg_terminate_backend(pid) from pg_stat_activity where datname = 'fbref'" -c 'ALTER DATABASE fbref RENAME TO scout'
kubectl -n scout delete secret fbref-db-replication fbref-db-ca
```

## 4. New Scout, which makes the copy compact

Set `suspend: false` on `scout-next`. Its install runs the migrations first; V107 compares every number, old against
new, and stops without changing anything if one differs (32 minutes on the test copy). Follow it with
`kubectl -n scout logs -f job/scout-schema-migrate -c flyway`.

The AI gateway access of the old release (`apps/backup/fbref/ai-gateway-egress.yaml` and its token) is not copied: no web app version
uses it yet. Once one does, `scout-next` needs both, for namespace `scout` and `app: scout-webapp-build`.

## 5. Fill the search tables

```sh
kubectl -n scout create job first-refresh --from=cronjob/scout-scout-refresh
kubectl -n scout wait job/first-refresh --for=condition=Complete --timeout 4h
```

It takes about 2 hours. It puts the corrected player seasons in place only at its end, after the search tables were built
from the old ones, so build those two again (about 15 minutes; `q` is from step 3):

```sh
q -d scout -c "set role app" -c "select scout.refresh_step('scout.build_search_row')" -c "select scout.refresh_step('scout.build_search_list')"
```

## 6. First backup

In `apps/backup/databases/scout-soccer-db/`, set `enabled: true` on the backup plugin (end of `kustomization.yaml`) and `suspend: false` in
`scheduledbackup.yaml`, in the same commit. The database restarts once and a full backup starts. Do not go on before it says `completed`:

```sh
kubectl -n scout get backup
```

## 7. Check, then switch

Nobody sees the new side yet. In a browser on https://scout.eliorion.fr, open the console and run
`document.cookie = "scout-db=next; path=/"`: only this browser moves. The response header `X-Scout-Side` says `next`.
Check a search, a player, a club, your lists and notes.

Switch everyone: in `apps/backup/fbref/kustomization.yaml`, `next: {..., live: true}`.

## 8. Going back

- By itself: when the new web app or its database does not answer, the old Scout answers within about 5 seconds, and the
  new one takes over again when it is back (`X-Scout-Fallback: 1` while it lasts).
- By hand: `live: false`. For one browser: cookie `scout-db=current`.
- Notes, lists and accounts are the same on both sides. Player data collected after step 9 is only in `scout-soccer-db`: the old
  side shows the data as copied.

Keep `fbref-db` until you are sure. Deleting it is a separate decision, not part of this.

## 9. Crawler

Only after step 7: the new crawler writes the new tables only.

1. Set `suspend: false` on `infra-keda`, then `scraper-db`, then `scraper`.
2. In `apps/backup/scout/kustomization.yaml`, remove the four lines that switch off `engine`, `refresh`, `enrich` and `audit`.
   The engine sends its site definitions to the crawler when it starts.
3. Admin pages, tailnet only, as for the homepage (`README.md`):
   `sudo tailscale serve --bg --https=<port> http://<ClusterIP of scout/admin-ui>:8080`, same for `scraper/admin-ui`.

What is missing here compared with Talos:

- Two of the three proxies are offline (the Raspberry Pi and node-b). Pages are fetched from this machine's own home
  address; node-c is set up but gets no traffic unless marked residential.
- No object storage: raw pages are not kept, so a later change of the extraction rules has to fetch pages again.
- The crawler's queue starts empty (its last backup is on Garage). What to fetch next is in `scout-soccer-db`.
- The browser solver may use up to 6 GB of memory while it runs; one at a time.

## When Talos comes back

Its `fbref-db` is still in the old shape, and the asp chart now carries V107. Set `dbMigrate.enabled: false` on its
`fbref` release before it starts, or its next upgrade tries to rewrite 260 GB inside a 5 minute hook.
