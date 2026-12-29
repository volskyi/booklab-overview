# BookLab: overview

> **Source code is private** (live shop with payment credentials). This repository describes the product
> and how it is built and run. **Live:** [booklabtienda.es](https://booklabtienda.es)

**A Madrid bookshop with a physical store and an online shop, thousands of items, run on one digital
ecosystem: storefront in Spanish, Ukrainian and English, back office for staff, and analytics.**

![OpenCart](https://img.shields.io/badge/OpenCart-4-23A1D1)
![PHP](https://img.shields.io/badge/PHP-8.3-777BB4)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1)
![Redis](https://img.shields.io/badge/Redis-7-DC382D)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)
![Caddy](https://img.shields.io/badge/Caddy-2-1F88C0)

## What the shop does

- **Catalogue**: every book in three languages with its own SEO URLs, `hreflang` and sitemaps. Publisher
  data is derived from the ISBN registrant range, not scraped guesses
- **Checkout**: guest or account; store pickup, national post (home or service point), parcel lockers;
  card and instant mobile payments through a bank gateway; gift certificates
- **Fulfilment**: shipping labels and tracking from the admin order page, an in-store POS with invoicing,
  cost / margin / profit per order
- **AI shopping assistant**: a streaming chat on the storefront, backed by a hybrid full-text + vector
  index of the catalogue
- **Marketing and analytics**: Meta pixel + Conversions API, first-party Umami analytics with a purchase
  funnel, abandoned-cart reminders, consent recorded together with its wording
- **Mail**: transactional mail through a delivery provider; inbound routing at the DNS edge

## Custom work on top of OpenCart

Payment gateway (card + mobile payments), two carrier integrations, a shipping-label aggregator,
Meta CAPI, Umami, abandoned-cart reminders, admin POS, the AI assistant with its embedding pipeline, and
a design system for the storefront skin.

## How it runs

```
 Cloudflare DNS ─► Caddy (TLS, per-site config files, SSE-aware compression)
                      │
                 PHP-FPM 8.3 (OpenCart 4) ── Redis 7 (sessions/cache)
                      │
                 MySQL 8.4  (internal-only network, no published ports)
```

- **Single production environment**, so everything is verified before it is deployed, and again where it
  takes effect (response headers, DB rows, real-browser layout measurements)
- **Deploy script** checks PHP syntax, restarts the PHP container (the only reliable opcache reset),
  clears compiled templates and flushes Redis
- **Weekly PHP image refresh** rebuilds on the upstream base, swaps only if the image changed, rolls back
  automatically if the shop stops answering, and notifies the owner
- **Effective-config audit**: a script that checks 30+ runtime settings (cookie flags, versions, ports,
  security headers, backup timers) at the layer where they actually apply
- **Backups**: nightly DB dumps, weekly image archives, and a weekly *restore-and-compare* into a
  throwaway MySQL, plus provider-level daily backups
- **Releases** are date-versioned git tags with a changelog entry per verified deploy
- Secret scanning on every commit (gitleaks hook + shared CI workflow)

## My role

Founder. I created the whole digital ecosystem: migration from the previous shop version, all custom extensions, catalogue data
method, infrastructure, deploy and backup tooling, SEO and analytics setup.
