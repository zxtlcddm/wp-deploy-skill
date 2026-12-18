# Deploy Verification Checklist

Run every item against the live site. A deploy is done only when all pass.
Verify content and effective values, never a status code alone.

## WordPress core

- [ ] `wp core is-installed` succeeds in the domain's `public_html`
- [ ] `wp db tables | wc -l` = 12
- [ ] `wp config get DB_NAME` = `db_<domain-body>`; `DB_USER` = `<domain-body>`
- [ ] Draft round-trip: create draft via WP-CLI, read it back, delete it

## Package

- [ ] `wp plugin list`: exactly the 10 standard plugins, all active, no extras
- [ ] `wp theme list`: Blocksy + Blocksy Child present, child active
- [ ] No file under the Blocksy parent theme differs from the packaged zip
- [ ] Redis: `wp redis status` = Connected
- [ ] Permalinks: `wp option get permalink_structure` = `/%postname%/`

## Seeded defaults

- [ ] CF7 skip-mail active (form test submission appears in Flamingo,
      no `mail_failed` in the CF7 result)
- [ ] FastCGI cache dir exists: `/var/cache/nginx/micro/<domain>/`

## Network / public

- [ ] `dig +short <domain>` and `www.<domain>` resolve to this node
- [ ] Homepage: 200 with the site's own title in the HTML (not a placeholder,
      not a panel default page)
- [ ] One inner page (sample page / blog index / a product page) loads with
      real content — catches broken permalink rules that a homepage hides
- [ ] `/wp-login.php` shows the WordPress login form
- [ ] HTTP -> HTTPS is a single redirect, no loop (check the zone's
      Cloudflare SSL mode before enabling force-HTTPS: Flexible + forced
      origin HTTPS = loop)
- [ ] Certificate is a real Let's Encrypt cert for the domain (not the
      panel's self-signed default) when the SSL mode requires it
