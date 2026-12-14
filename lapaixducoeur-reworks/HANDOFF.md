# Handoff: La Paix du Cœur website (read this first in a new session)

State as of 2026-12-13. This file is the entry point for any new Claude session working on the
La Paix du Cœur site. Read it, then `README.md`, then the folder of the concept being worked on.

## What exists

- **Client:** La Paix du Cœur / Kimia Na Motema, a Christian non-profit founded in Montréal in 2014.
  Current site: https://www.lapaixducoeur.ca. All client facts and the content rules are in
  `shared/BUILD-BRIEF.md`. Never invent figures, names or stories: unknowns stay as visible
  «Exemple — à confirmer» markers.
- **Five finished proposals,** all static, bilingual (`/fr/` first, `/en/` at parity), built with
  `node build.mjs` (Node 22, no dependencies) into each site's `dist/`:

  | # | Folder | Concept | Focus |
  |---|---|---|---|
  | 1 | `site-1-lumiere` | Lumière d'espérance | Giving and transparency |
  | 2 | `site-2-lettre` | Lettre d'amour | Stories and faith, podcast, prayer wall |
  | 3 | `site-3-kimia` | Kimia | Mission timeline, map, volunteer form |
  | 4 | `site-4-nord` | Chaleur du Nord | Events calendar, food drives, volunteer shifts |
  | 5 | `site-5-coeur-ouvert` | Cœur ouvert | Campaigns, verse cards, press kit |

- **Shared:** `BRAINSTORM.md` (research and choices), `shared/BUILD-BRIEF.md` (contract every site
  meets), `shared/EDITOR-GUIDE.md` (staff guide), `shared/CALENDAR-BRIEF.md`,
  `shared/tools/calendar-sync.mjs` (Google Calendar → `content/events/`),
  `shared/tools/make-portable.py` and `make-bundle.py` (preview bundles),
  `shared/deploy/publish.yml` (GitHub Actions template, currently targets Cloudflare Pages).
- **Published preview (private artifact):** "Propositions La Paix du Cœur",
  https://claude.ai/artifact/YbVgsr1FnYTG8TnPGu1VUT. It is the output of
  `python3 shared/tools/make-bundle.py . <out>` (`<out>/artifact/`, 477 files) and was up to date
  with this folder on 2026-12-13. To refresh it, rebuild the bundle and republish to that URL.
- **Related claude.ai doc:** "Mettre en place le site La Paix du Cœur : GitHub et accès OVH",
  https://claude.ai/artifact/UxRUCKg34TAqBJHya78VcE.

## Hosting: OVH Canada account (where the site will be deployed)

Read with the **"Ovhcloud MCP CA"** connector (tools `mcp__Ovhcloud_MCP_CA__*`, endpoint
`https://mcp.ca.ovhcloud.com/mcp`, API `ca.api.ovh.com`) on 2026-12-13:

| Item | Value |
|---|---|
| Account | `ms389957-ovh` (OVH Canada) |
| Connector signed in as | local IAM user `eliorion`, group `PRESTATAIRES` ("Développeur du site lapaixducoeur.ca") |
| Domain | `lapaixducoeur.ca`: state ok, OVH anycast DNS (`dns200.anycast.me`, `ns200.anycast.me`), auto-renew, expires 2028-09-19, DNSSEC off |
| Web hosting | `lapaixz.cluster051.hosting.ovh.net`, status READY |
| Website on it | `Website-www`, document root `www/`, 3 linked domains, Git deploy disabled |

Rights: the `eliorion` user can read the domain and the hosting, but **IAM refused**
`webHosting/attachedDomain/get` (HTTP 403). Any further refusal means the `PRESTATAIRES` group's
IAM policy needs that action; ask the user to add it, do not work around it.

A second, unrelated OVH account (`ks273736-ovh`, OVH Europe) also exists; it is **not** the
deployment target.

## dev.lapaixducoeur.ca (created 2026-12-13)

- Concept chosen by the user: **site-1-lumiere (Lumière d'espérance)**.
- Created on the hosting with the CA connector: website `Website-dev`, folder `dev/`, FQDN
  `dev.lapaixducoeur.ca` (DNS A record set by OVH to 51.161.122.78, Let's Encrypt SSL ACTIVE).
  The live site (`lapaixducoeur.ca`, `www.`, folder `www/`) was not touched.
- `/` redirects to `/fr/` or `/en/`: cookie `lang` (set on FR/EN clicks), else browser language,
  else French; `/?choisir` shows the chooser.
- Build for it: `python3 shared/deploy/build-ovh.py site-1-lumiere https://dev.lapaixducoeur.ca <out> --noindex`
  (sets `site_url`, builds, converts `_headers` to `.htaccess`, blocks search engines).
- Deployment: OVH Git deploy (webhook tested: a push to `deploy-dev` is live in ~15 s) from **`lapaixducoeur-kimia-na-motema/Site-la-Paix-du-coeur`** (moved there on 2026-12-14 from
  `Eliorion-Forge/Lapaixducoeur-site`, which is no longer used), source on
  `main`, built output on `deploy-dev` that OVH pulls into `dev/`. From now on the chosen site is
  edited in that repository, not here. The workflow template is `docs/deploy-dev.workflow.yml`
  there: Claude's GitHub access lacks the `workflow` scope, so the user copies it to
  `.github/workflows/` by hand. OVH Git deploy (Multisite → dev.lapaixducoeur.ca → Git, plus the
  OVH SSH key as a read-only deploy key) is configured by the user in the OVH panel.

## Credentials: rules

- **No password is stored anywhere in this repo, and none must be.** The user pasted the account
  password in chat on 2026-12-13 and was asked to change it. Never ask for it again and never use a
  password to log in; access goes through the OVH connector (OAuth) or scoped credentials.
- Deploy secrets (SFTP/FTP user of the hosting, or an OVH API token) go into the site repository's
  GitHub Actions secrets or a secure credential form, never into chat or a file.

## Next steps (agreed direction, nothing done yet)

1. **Client choice:** which concept (or mix) to ship. Open client questions are at the end of
   `README.md` (CRA number, team, regions, real photos, Zeffy, social accounts).
2. **Deploy target:** upload the chosen site's `dist/` to `www/` on
   `lapaixz.cluster051.hosting.ovh.net`. Plan: adapt `shared/deploy/publish.yml` from Cloudflare
   Pages to an SFTP upload, using an FTP/SFTP user created on that hosting (secrets in the site
   repo). Keep the hourly calendar sync.
3. **Before switching the live site:** check what currently sits in `www/` (back it up) and which
   3 domains point at `Website-www`; confirm HTTPS certificate on the hosting; the static site needs
   `_headers` rules translated to Apache `.htaccess` (OVH web hosting runs Apache, not Cloudflare).
4. Do not change DNS, hosting files or IAM without asking the user first.

## How to start a new session

Open a session on repository `eliorion/homelab_v1`, branch `claude/determined-newton-oex8gd`
(the La Paix du Cœur work lives there, in `lapaixducoeur-reworks/`, next to the unrelated homelab
cluster files). First message:

> Read `lapaixducoeur-reworks/HANDOFF.md` and continue the La Paix du Cœur deployment from it.
