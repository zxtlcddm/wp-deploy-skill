# WordPress Deploy (Hestia Fork Panel)

Deploy a production WordPress site on a Hestia-fork panel node to the house
standard, fast: domain + DNS + SSL, one site / one database, the standard
plugin package, seeded defaults, and end-to-end verification. This skill is
written for an AI agent with SSH access to the panel node.

## House rules (non-negotiable)

- The panel is the `v-*` commands. GUI and CLI operate the same state; never
  hand-edit panel config files to fake a step the panel should do.
- One panel user per node holds all its sites. One site = one database = one
  DB user. Database name `db_<domain-body>`, DB user `<domain-body>`, where
  domain-body replaces every non-alphanumeric character with `_`; `.com`
  domains take no suffix, other TLDs append `_<tld>`
  (e.g. `freeglass3d.com` -> `db_freeglass3d` / `freeglass3d`;
  `zxtlcd.jp` -> `db_zxtlcd_jp` / `zxtlcd_jp`). DB password: random 16-24 chars.
- Blocksy is the only theme. The parent theme is install-only, never edited;
  a Blocksy Child theme must be active. Theme-level code goes in the child
  theme (under Git); snippets go through WPCode, nowhere else.
- Exactly 10 standard plugins (see `references/standard-package.md`). An 11th
  plugin requires explicit owner approval or replaces an existing one.
  Defaults are free-tier only ($0/site/year).
- PHP 8.3 for the site unless a named exception exists. One PHP-FPM pool per
  domain (panel default).
- There is no phpMyAdmin and no web terminal in this panel. Manage databases
  with WP-CLI and the mysql CLI.
- Never judge success by a status code alone. Verify page *content* and
  *effective values* (the config the process actually loaded).

## Preconditions

- SSH root (or sudo) on the target panel node; panel service active:
  `systemctl is-active hestia`
- The node's panel user exists (one per node).
- Cloudflare DNS automation configured in the panel
  (`v-fork-dns-config count` >= 1) so the panel can add records and sign
  certificates via DNS-01. If it is not configured, create DNS records in
  Cloudflare yourself and say so in the report.
- The standard plugin package is available: panel-side at
  `/usr/local/fork-assets/package/` (check
  `/usr/local/fork-assets/.package-status`), or downloadable from
  https://github.com/z-dm826/wp-standard-package/releases/latest

## Inputs

- Domain (e.g. `example.com`)
- Node + its panel user
- Site language / title if the owner gave them; otherwise WordPress defaults
  and report what was used. Do not invent an admin password: the panel flow
  generates or the owner provides it; report where it was stored, never print
  it in chat or logs.

## Procedure

Prefer the one-shot path; fall back to the step-by-step path when the script
is unavailable or fails.

### Path A — one-shot (fork script on the node)

```bash
/usr/local/fork-scripts/add-wp-site.sh <domain> [panel-user]
/usr/local/fork-scripts/add-wp-site.sh --verify <domain> <panel-user>
```

The script creates the panel user if missing (reuses it if it exists), then
the web domain (mm-standard template + FastCGI cache), the database with the
naming rule above, Let's Encrypt + forced HTTPS, WordPress core, Blocksy +
child theme, the 10 standard plugins, Redis object cache, the CF7 no-mail
mu-plugin, and permalinks — then runs its own acceptance (homepage 200 /
security headers / blocksy-child active / 8 plugins + chatbot present / Redis
connected). A non-zero exit means a gate failed: read its output, fix the
cause, re-run — do not paper over a failed gate. `--verify` re-runs only the
acceptance checks without changing the site.

### Path B — step by step

1. Web domain:
   `v-add-web-domain <panel-user> <domain>` then set the template:
   `v-change-web-domain-tpl <panel-user> <domain> mm-standard`
   Create the FastCGI cache dir if missing:
   `mkdir -p /var/cache/nginx/micro/<domain>` (owner `www-data:root`, 740).
2. DNS: panel automation adds the A records on domain creation when a CF
   token matches the zone. Verify with `dig +short <domain>` and
   `dig +short www.<domain>` pointing at this node.
3. SSL: `v-add-letsencrypt-domain <panel-user> <domain> "" yes` (DNS-01 via
   panel token). Enable force-HTTPS only when the zone's Cloudflare SSL mode
   is Full or Strict; with Flexible it creates a redirect loop — check the
   mode first.
4. Database: `v-add-database <panel-user> <db-body> <db-user> <password> mysql`
   following the naming rule (the fork's rule already produces
   `db_<body>` / `<body>`; verify with `v-list-databases <panel-user>`).
5. WordPress: use the panel's WordPress quick install (GUI or its installer
   backend, `WordPressSetup.php`), or WP-CLI directly:
   `wp core download && wp core install ...` run as the panel user in the
   domain's `public_html`. Then set `wp-config` DB constants to the database
   from step 4 and verify the *effective* values:
   `wp config get DB_NAME` / `DB_USER` / `DB_HOST` must print the new values.
6. Standard package: if the panel package is ready, install through
   `v-fork-plugin-package` tooling / the quick-install "standard package"
   option. Otherwise download the latest release tar from
   `z-dm826/wp-standard-package`, unpack the 12 zips, install with WP-CLI:
   `wp plugin install <zip> --activate` for the 8 package plugins + chatbot,
   `wp theme install blocksy.zip` and the child theme zip, then
   `wp theme activate blocksy-child`.
7. Seeded defaults (part of the standard, not optional):
   - CF7 no-mail mode: a must-use snippet that hooks `wpcf7_skip_mail` so
     form submissions are stored by Flamingo without sending mail (sites have
     no MX by default). The fork seeds this automatically when the package
     path is used; on the manual path, add it and verify a test submission
     lands in Flamingo.
   - Redis object cache: `wp redis enable` (Redis runs on the node,
     127.0.0.1 only).
   - Permalinks: `wp rewrite structure '/%postname%/'`.
8. Run the full verification below. Only then report the site as deployed.

## Verification gates (all must pass)

From `references/verify-checklist.md`:

- `wp core is-installed` true; `wp db tables | wc -l` = 12 core tables.
- `wp plugin list` shows exactly the 10 standard plugins, all `active`;
  `wp theme list` shows Blocksy parent + child, child `active`.
- `wp config get DB_NAME` equals `db_<domain-body>`; site actually answers
  from the new database (create a draft post via WP-CLI, read it back,
  delete it).
- Public checks with real content: homepage returns the site's own title,
  one inner page (e.g. permalink sample or /blog/) loads, `/wp-login.php`
  shows the login form. A 200 with a placeholder or default page is a FAIL.
- HTTPS works end-to-end and HTTP redirects once to HTTPS (no loop).
- DNS resolves to this node from a public resolver.

## Report

State: domain, node, panel user, database name, package release tag used,
which path (A or B), every gate's result, and anything skipped or left for
the owner (e.g. CF token missing, content not yet written). Never include
passwords or tokens.

## Pointers

- Standard package (public, CI-built weekly):
  https://github.com/z-dm826/wp-standard-package
- This skill (public): https://github.com/z-dm826/wp-deploy-skill
- Full house baseline documents live in the owner's doc repo
  (`mm/muse-web-skills`, `wangzhangujia/references/`): BASELINE,
  SITE-ARCHITECTURE-V2, SCF-FIELDS, CHECKLIST. This skill is the deploy
  procedure; those are the design rules behind it.
