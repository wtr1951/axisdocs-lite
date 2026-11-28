# AxisDocs Lite (MIT)

Standalone, open-source Astro 5 + Tailwind CSS v4 + MDX starter for developer product landing pages and technical documentation.

## Quickstart

`axisdocs-lite` has zero private workspace dependencies and builds independently with `pnpm`:

```bash
pnpm create astro --template wtr1951/axisdocs-lite
cd my-docs-site
pnpm install
pnpm dev
```

Available scripts:

- `pnpm dev` — Start local Astro dev server (`http://localhost:4321`)
- `pnpm check` — Run `astro check` and `tsc --noEmit`
- `pnpm build` — Build static HTML/CSS/asset bundle into `./dist`
- `pnpm preview` — Preview the production `./dist` build locally

## Routes

- `/` — Precision Slate homepage with static config showcase, architecture grid, and Editions comparison
- `/docs/getting-started` — Installation, scripts, directory layout, and `Callout` MDX component usage
- `/docs/configuration` — Precision Slate CSS tokens, automatic `color-scheme`, OFL typography, and Shiki dual themes
- `/docs/deployment` — Static `./dist` output and Cloudflare Workers Static Assets (`wrangler.jsonc`) setup

## Lite vs Pro Comparison

| Capability | AxisDocs Lite ($0, MIT) | AxisDocs Pro ($49 Solo / $99 Team) |
|---|---|---|
| **Marketing Homepage & Changelog** | Precision Slate split hero + architecture grid | 3 switchable Hero scenarios + Monthly/Annual pricing toggle + typed `/changelog` |
| **Documentation & Search** | Single-level MDX collection (`glob` loader) + sidebar | Multi-version `v2` & `v1` MDX + dual-pane `<ApiEndpoint />` + offline Pagefind `<dialog>` (`Cmd/Ctrl+K`) + `Copy for LLMs` |
| **Visual System & Navigation** | Precision Slate dark/light parity + dual Shiki | 4 WCAG AA studio themes (`Precision Slate`, `Daylight Paper`, `Terminal Moss`, `Nordic Steel`) + Zero-FOUC + View Transitions |
| **OG, SEO & Compliance** | Base meta tags, canonical link, SVG favicon | Build-time `1200x630` Satori/Resvg OG PNGs (local OFL fonts) + sitemap + JSON-LD + `/privacy`, `/terms`, `/refund` |
| **Delivery & Support** | Public MIT repository | Standalone ZIP + private Pro repo access (1 or 5 seats) + `Weekend Support SLA (Sat-Sun, UTC+8)` at [https://templates.xyside.com](https://templates.xyside.com) |

## Licensing & Image Service Note

- **Source code**: MIT License (`LICENSE`)
- **Self-hosted typography**: `OFL-1.1` (`@fontsource-variable/geist` and `@fontsource-variable/jetbrains-mono`)
- **Build-time image handling**: `astro.config.mjs` enables `passthroughImageService()` (`astro/assets/services/noop`), so `sharp` is never invoked during build and zero binary image dependencies are bundled into `./dist`.
