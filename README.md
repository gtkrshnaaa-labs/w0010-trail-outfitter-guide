# Ridgeway Trail Outfitters

Built and maintained by [gtkrshnaaa](https://github.com/gtkrshnaaa).

Design stock outdoor outfitter scaffold with gear catalog, trail guides, packing checklists, and journal.

The full product requirements live in [docs/prd.md](docs/prd.md). The site renders directly from `file://` without a build step and ships with an unprivileged nginx container plus Playwright coverage.

## Features

- **Catalog search and filters**: search across gear items, notes, and facts, filter by season, and reset empty states cleanly.
- **Eight detail pages**: facts, three editorial sections, favorite toggle, and related gear items.
- **Trip planner drawer**: increment, decrement, clear, and submit with `localStorage` persistence.
- **Favorites**: save items locally across reloads.
- **Shared static shell**: header, footer, preview modal, and drawer rendered from one deferred script order.
- **Journal**: a journal index and four readable articles with pull quotes and related items.
- **Persistent checklist**: tick steps or packing items and keep progress in the browser.
- **3D item renders**: eight 720px 8-bit PNG renders per site, authored in Three.js and screenshotted through headless Chromium.
- **Accessibility**: skip link, visible focus rings, focus trap, Escape handling, focus restoration, live regions, and automated axe checks.
- **Creator attribution**: every footer credits gtkrshnaaa, and every page exposes author, creator, and publisher metadata.

## Pages

| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, and visit call to action |
| `pages/gear.html` | Outfitter catalog catalog with search, filters, and planner |
| `pages/gear/<slug>.html` | Eight gear item detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index with four full notes |
| `pages/journal/<slug>.html` | Full journal articles with pull quotes and related items |
| `pages/trails.html` | Trails |
| `pages/packing.html` | Packing |

## Local Preview

Open `index.html` directly in a browser. No build or install step is required.

To serve over HTTP instead:

```bash
python3 -m http.server 4319 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:4319`.

## Container Deployment

`scripts/sh/deploy.sh` samples host CPU and `MemAvailable`, computes 50% of free capacity, and injects those values into container limits.

```bash
./scripts/sh/deploy.sh
```

The site is published on `http://127.0.0.1:4319` by default. Override the port with `HOST_PORT=4419 ./scripts/sh/deploy.sh`.

Other lifecycle commands:

```bash
./scripts/sh/redeploy.sh   # fast-forward the current branch, then redeploy
./scripts/sh/teardown.sh   # remove the container and network
```

## Automated Tests

```bash
npm ci --ignore-scripts --no-audit --no-fund
npx playwright install chromium
npx playwright test --config tests/playwright.config.js
```

## 3D Item Renders

The item images are authored in code with Three.js and snapshotted through headless Chromium, then quantized to a 256-color palette at 720px.

```bash
npm run render:items
```

The renderer lives at `scripts/tools/render-items.js` with the scene builders in `scripts/tools/renderer.js`. Runtime delivery stays dependency-free: the container only serves the generated PNGs.

## Architecture

```text
w0010-trail-outfitter-guide/
├── index.html
├── pages/                   catalog, detail, journal, and info routes
├── assets/images/items/     8 Three.js rendered PNGs
├── src/
│   ├── data/                site, items, blog data
│   ├── state/store.js
│   ├── lib/focus-trap.js
│   ├── components/          cards, header, footer, modal, drawer
│   ├── pages/               home, catalog, detail, journal, info
│   ├── styles/              tokens, base, layout, catalog, detail, overlay, info
│   └── main.js
├── scripts/
│   ├── sh/                  deploy, redeploy, teardown, host-budget
│   └── tools/               item renderer, optimize-items
├── docker/                  Dockerfile, docker-compose.yml, nginx.conf
├── tests/                   Playwright config and spec
├── docs/prd.md
├── tasks/
├── package.json
├── package-lock.json
├── LICENSE
└── README.md
```

## Design Direction

Editorial monochrome: canvas `#fafaf9`, accent `#171717`, primary button `#171717`. Display headings use `'Newsreader', Georgia, 'Times New Roman', serif` and interface copy uses `'DM Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`.
