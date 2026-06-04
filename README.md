# Packrift Public Offer Availability Atlas

Public source package for the already-live Packrift Public Offer Availability Atlas:

https://packrift-public-offer-availability-atlas.vercel.app/

This repository preserves the static public atlas output for discovery, citation, and archive readback. It is not a deployment workspace.

## Public Dataset

- Generated at: `2026-06-01T11:50:20Z`
- Source label: `Packrift public catalog product graph snapshot`
- Public SKU pages: 4,854
- Sitemap-listed URLs: 4,923
- Product families: 13
- Product types: 24
- Price bands: 6
- Inventory bands: 3
- Merchant status groups: 2
- Availability groups: 1
- Dimension status groups: 4

Primary public files:

- `sitemap.xml`
- `robots.txt`
- `llms.txt`
- `openapi.json`
- `agent-manifest.json`
- `.well-known/agent-manifest.json`
- `.well-known/ai-plugin.json`
- `data/offer-availability.csv`
- `data/offer-availability.json`
- `data/offer-availability.jsonl`
- `data/offer-availability.schema.json`
- `data/field-dictionary.json`
- `data/stats.json`
- `checksums.sha256`

## Boundaries

This source package includes public offer IDs, public Packrift product URLs, public price snapshots, public inventory snapshots, availability/status fields, and browse pages that already exist on the canonical public atlas.

This source package excludes deployment metadata, local QA evidence, submission/readback evidence, build scripts, supplier cost, private margin math, customer records, cart data, order history, payment data, private feed exports, private freight quote data, credentials, and local machine paths.

Public prices and inventory counts are snapshots from the public catalog graph. They are not checkout commitments, delivery promises, live rate quotes, ranking claims, or AI-placement claims. Packrift.com product pages and checkout remain the buying source of truth.

The `shopify_spec_readback` dimension-status label appears because it is part of the already-live public atlas taxonomy. It is treated here as a public dimension-status bucket, not as private Shopify Admin evidence.

## Archive Intent

The package is designed for public GitHub readback and Software Heritage archival of the atlas source output. Raw GitHub/API views, checksum files, and archive request readbacks are evidence views of the same source package rather than separate public atlas products.
