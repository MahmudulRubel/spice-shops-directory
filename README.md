# Spice Shops Directory

An independent directory of **52 verified spice shops and online spice
merchants** in the United States — physical storefronts and online-only
merchants, each verified from a live public source on 9 Dec 2026.

- **Live site:** https://spice-shops-directory.vercel.app
- **Dataset:** [`data.json`](publish/data.json) · [`data.csv`](publish/data.csv)
- **Last checked:** 2026-12-09

## What is in here

- `publish/index.html` — the directory: featured merchants, search + filters
  (storefront / online-only, bulk & refill, single-origin, blends), a
  price-checked comparison of the best online spice merchants, a
  how-to-choose buying guide, FAQ, and methodology.
- `publish/shops/<slug>/index.html` — one detail page per listing, with
  attributes, source, verification date, and Store + BreadcrumbList JSON-LD.
- `publish/robots.txt`, `publish/llms.txt`, `publish/llms-full.txt`,
  `publish/sitemap.xml` — SEO / AEO / GEO files.
- `data.json` — the full verified dataset (source + source URL per listing).
- `build.py` — the generator. Edit `data.json`, run `python3 build.py`.

## How listings were verified

Every listing traces to a live public source checked on 9 Dec 2026: chain
store locators (Savory Spice, Penzeys, The Spice House), franchise
announcements and brand posts (The Spice & Tea Exchange), and published
guides — GoodListicle's price-checked guide of 7 Dec 2026, plus city and
trade guides for the independents. Nothing is invented: where a source is
silent, the field is blank or marked "not stated in sources checked".

Featured listings are editorial, not paid: the six online merchants ranked
in GoodListicle's 7 Dec 2026 price-checked guide, plus storefronts
repeatedly named best-in-class by major food guides. No shop paid for
placement.

## Independence

Independent directory. Not affiliated with any shop listed, with Savory
Spice, Penzeys, The Spice House, The Spice & Tea Exchange, or any merchant.
A listing is not a test result — we have not visited or taste-tested these
shops.
