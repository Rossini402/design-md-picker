# design-md-picker

> A visual picker for browsing **74 brand design systems** as `DESIGN.md` files — with live light/dark preview, full DESIGN.md viewer, search, category filters, and bilingual (中 / EN) UI.
>
> 一个可视化的「品牌设计系统选择器」：把 74 个大厂品牌的 `DESIGN.md` 做成可浏览、可实时预览、可挑选的静态 GUI。

[`DESIGN.md`](https://stitch.withgoogle.com/docs/design-md/overview/) is a plain-text design-system document that AI coding agents read to generate consistent UI. This project turns a whole catalog of them into a browsable gallery: pick a brand, see its design tokens rendered live, then copy its `DESIGN.md` into your own project and tell your AI agent *"build me a page that looks like this."*

## ✨ Features

- **74 brand design systems** across 6 categories (Claude, Stripe, Apple, Ferrari, Tesla, Notion, Vercel…)
- **Live preview** — each brand's color palette, typography, buttons, cards, spacing, radius and elevation rendered in a real HTML page
- **Light / Dark** toggle per brand
- **DESIGN.md viewer** — read the full spec with a section nav, one-click "copy all"
- **Search & filter** — by name, style tags, mood, or category
- **Bilingual UI** — full 中文 / English switch
- **Zero build, zero deps** — pure static `index.html`, open it and go

## 🚀 Usage

```bash
# Any static server works — e.g.:
python3 -m http.server 8765
# then open http://localhost:8765/index.html
```

Or just open `index.html` directly in a browser (note: the in-page `fetch` of `brand-index.json` / `DESIGN.md` needs an `http://` origin in some browsers, so a local server is recommended).

### Using a design in your own project

1. Pick a brand in the GUI and review its preview + `DESIGN.md`.
2. Copy that brand's `DESIGN.md` into your project root.
3. Tell your AI coding agent to build UI following it.

## 📁 Structure

```
index.html                     # the whole GUI (HTML + CSS + JS, no build)
brand-index.json               # catalog: id, name, category, description, style_tags, mood
design-md-repo/design-md/<id>/
  ├─ DESIGN.md                 # the design system spec
  ├─ README.md
  ├─ preview.html              # rendered light-mode preview
  └─ preview-dark.html         # rendered dark-mode preview
```

To add a brand: drop a new folder under `design-md-repo/design-md/<id>/` (with `DESIGN.md` + `preview.html` + `preview-dark.html`) and append an entry to `brand-index.json`.

## 🗂️ Brands (74)

**AI & Machine Learning (12)** — Claude, Cohere, ElevenLabs, Minimax, Mistral AI, Ollama, OpenCode AI, Replicate, RunwayML, Together AI, VoltAgent, xAI

**Developer Tools & Platforms (15)** — Cursor, Expo, Linear, Lovable, Mintlify, PostHog, Raycast, Resend, Sentry, Shopify, Supabase, Superhuman, Vercel, Warp, Zapier

**Infrastructure & Cloud (6)** — ClickHouse, Composio, HashiCorp, MongoDB, Sanity, Stripe

**Design & Productivity (11)** — Airtable, Cal.com, Clay, Figma, Framer, Intercom, Miro, Notion, Pinterest, Slack, Webflow

**Fintech & Crypto (6)** — Binance, Coinbase, Kraken, Mastercard, Revolut, Wise

**Enterprise & Consumer (24)** — Airbnb, Apple, BMW, BMW M, Bugatti, Dell 1996, Ferrari, HP, IBM, Lamborghini, Meta, NVIDIA, Nike, Nintendo 2001, PlayStation, Renault, SpaceX, Spotify, Starbucks, Tesla, The Verge, Uber, Vodafone, Wired

## 🙏 Credits

The `DESIGN.md` collection in `design-md-repo/` is sourced from [**VoltAgent/awesome-design-md**](https://github.com/VoltAgent/awesome-design-md) (MIT). All brand names and trademarks belong to their respective owners; the design specs are inspired interpretations for educational use. This repo adds the browsable GUI, the rendered light/dark previews, and the catalog index on top.

## 📄 License

MIT — see [`design-md-repo/LICENSE`](design-md-repo/LICENSE) for the upstream collection's license.
