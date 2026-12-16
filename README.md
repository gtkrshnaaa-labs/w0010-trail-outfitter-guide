# Ridgeway Trail Outfitters

Built and maintained by [gtkrshnaaa](https://github.com/gtkrshnaaa).

Design stock outdoor outfitter scaffold with gear catalog, trail guides, packing checklists, and journal.

This repository is currently a scaffold template. The full product requirements live in [docs/prd.md](docs/prd.md).

## Design Direction

Editorial monochrome: canvas `#fafaf9`, accent `#171717`, primary button `#171717`. Typography pairs `'Newsreader', Georgia, 'Times New Roman', serif` for display headings with `'DM Sans', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` for interface copy.

## Routes

| `index.html` | Home |
| `pages/gear.html` | Gear |
| `pages/trails.html` | Trails |
| `pages/packing.html` | Packing |
| `pages/journal.html` | Journal |

## Local Preview

Open `index.html` directly in a browser. No build step or install is required.

To serve over HTTP instead:

```bash
python3 -m http.server 4319 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:4319`.

## Container Deployment

```bash
./scripts/sh/deploy.sh
```

The site is published on `http://127.0.0.1:4319` by default. Override the port with `HOST_PORT=4419 ./scripts/sh/deploy.sh`.

Other lifecycle commands:

```bash
./scripts/sh/redeploy.sh   # fast-forward the current branch, then redeploy
./scripts/sh/teardown.sh   # remove the container and network
```

## Architecture

```text
w0010-trail-outfitter-guide/
├── index.html
├── pages/                   route placeholders
├── assets/favicon.svg
├── src/
│   ├── data/site.data.js
│   ├── components/header.js, footer.js
│   ├── styles/tokens.css, base.css, components.css
│   └── main.js
├── scripts/sh/              deploy, redeploy, teardown, host-budget
├── docker/                  Dockerfile, docker-compose.yml, nginx.conf
├── docs/prd.md
├── tasks/
├── package.json
├── LICENSE
└── README.md
```

## Status

Scaffold template only: shared shell, theme tokens, placeholder routes, and deployment orchestration are present. Catalog data, page content, interactions, and automated tests will be added incrementally.
