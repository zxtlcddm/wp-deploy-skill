# Standard Plugin Package

One package, 12 items: 10 plugins + Blocksy parent theme + Blocksy Child
theme. Built and published by CI from
https://github.com/z-dm826/wp-standard-package (weekly check against wp.org;
a new Release `pkg-YYYYMMDD-N` is cut only when something changed). The
panel's plugin manager downloads the latest Release and verifies SHA256.

| # | Item | Slug | Role |
|---|------|------|------|
| 1 | Blocksy Companion | blocksy-companion | Theme companion |
| 2 | Secure Custom Fields | secure-custom-fields | Custom fields (SCF) |
| 3 | Contact Form 7 | contact-form-7 | Forms / enquiries |
| 4 | Flamingo | flamingo | Stores form submissions |
| 5 | FluentSMTP | fluent-smtp | Mail transport (only on real sending sites) |
| 6 | SEOPress | wp-seopress | SEO |
| 7 | Admin and Site Enhancements | admin-site-enhancements | Admin hardening/utilities |
| 8 | Redis Object Cache | redis-cache | Object cache (page cache lives in Nginx FastCGI / Cloudflare) |
| 9 | Complianz | complianz-gdpr | Cookie consent |
| 10 | WPCode | insert-headers-and-footers | Single entry point for snippets |
| 11 | Blocksy (parent theme) | blocksy | Theme — install only, never edit |
| 12 | Blocksy Child | blocksy-child | Theme — active; all theme-level code lives here |

Rules:

- The list is full at 10 plugins. Adding one means replacing one or getting
  the owner's explicit approval.
- Free versions only by default ($0/site/year). Paid upgrades only on the
  owner's documented triggers.
- CF7 skip-mail is NOT a package item. It is a seeded default behaviour
  (sites have no MX; submissions must land in Flamingo without mail). Do not
  look for it in the package and do not count it as a plugin.
- The child theme in the package is the minimal standard child theme; a
  site's real child-theme customisations live in that site's Git, based on
  this seed.
