# TK’s Big Island Top 10

A curated Big Island guide from Tom Karren: beaches, food, snorkeling, cycling, lava missions, mountain views, and local-favorite stops.

Yes, it is called “Top 10.” No, there are not only ten. Aloha defeated arithmetic.

## Local preview

Open `index.html` in a browser.

## Data

Google Places-enriched place data lives in `data/places.json`.

## Production and deployment

Production: https://tks-big-island-top-10.pages.dev

The repository root is the deployable static site (`index.html`, `map.html`, and
`assets/`). The December 2026 sync restores the previously uncommitted November
redesign and adds Makalawena as stop 36. Preserve the existing stop numbering;
South Kona Grindz remains unchanged pending Tom's decision.

Deploy a clean staging directory containing only the two HTML files and assets:

```sh
wrangler pages deploy <staging-directory> --project-name tks-big-island-top-10 --branch main
```

Authenticate with `wrangler login` first if the saved Cloudflare session expired.
Check desktop card numbers, mobile horizontal overflow, both filter groups,
Leaflet tiles and all map pins, and route-image/GPX downloads after deployment.
The published GPX must not contain heart-rate samples. `data/places.json` is
retained reference data; it does not generate or drive the current static site.
