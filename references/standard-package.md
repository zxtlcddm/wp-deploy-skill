# Standard Plugin Package

One package, 10 items: 8 plugins + Blocksy parent theme + Blocksy Child
theme. Built and published by CI from
https://github.com/z-dm826/wp-standard-package (weekly check against wp.org;
a new Release `pkg-YYYYMMDD-N` is cut only when something changed). The
panel's plugin manager downloads the latest Release and verifies SHA256.

| # | Item | Slug | Role |
|---|------|------|------|
| 1 | Blocksy Companion | blocksy-companion | Theme companion |
| 2 | Secure Custom Fields | secure-custom-fields | Custom fields (SCF) |
| 3 | FluentSMTP | fluent-smtp | Mail transport (only on real sending sites) |
| 4 | SEOPress | wp-seopress | SEO |
| 5 | Admin and Site Enhancements | admin-site-enhancements | Admin hardening/utilities |
| 6 | Redis Object Cache | redis-cache | Object cache (page cache lives in Nginx FastCGI / Cloudflare) |
| 7 | Complianz | complianz-gdpr | Cookie consent |
| 8 | WPCode | insert-headers-and-footers | Single entry point for snippets |
| 9 | Blocksy (parent theme) | blocksy | Theme — install only, never edit |
| 10 | Blocksy Child | blocksy-child | Theme — active; all theme-level code lives here |

Not in the package: WP Inquiry Chatbot. It is the 9th baseline plugin
(2026-12-13 baseline; replaces retired CF7 + Flamingo), self-developed,
not on wordpress.org. It travels on its own Gitea update channel
(`wpi_update_token`) and is installed separately — never look for it in
this package, and never use the package's old CF7/Flamingo to backfill a
cutover site (the panel's `sync-site` skips those two outright).

Rules:

- The list is full at 8 plugins + chatbot. Adding one means replacing one
  or getting the owner's explicit approval.
- Free versions only by default ($0/site/year). Paid upgrades only on the
  owner's documented triggers.
- CF7 skip-mail is NOT a package item. It is a seeded default behaviour
  (sites have no MX; submissions must land in Flamingo without mail). Do not
  look for it in the package and do not count it as a plugin.
- The child theme in the package seeds the GTM loader (set option
  `fork_gtm_container` to the site's container ID, e.g.
  `wp option set fork_gtm_container GTM-XXXXXXX`; unset means no GTM),
  the GA4 click bridge (event delegation: WhatsApp / mailto: / tel: to
  dataLayer `generate_lead`), the chatbot form product-page loader, and
  the 8 Blocksy palette aliases. A site's real child-theme customisations
  live in that site's Git, based on this seed.
