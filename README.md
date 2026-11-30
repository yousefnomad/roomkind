# Roomkind

A furnishing-assistant prototype built for the Innovators Guild Retail AI & Agents Hackathon on 24 November 2026, with AI-assisted development.

Upload a room photo, choose a budget and style, explore real catalogue products, and generate an illustrative furnished preview.

## Features

- Supports homes, conference rooms and other spaces, with optional user instructions.
- NVIDIA Nemotron through Nebius Token Factory analyses room photos and recommends products.
- Four IKEA UK catalogue products with dimensions, recorded prices and retailer links.
- Validates product IDs and recommended basket totals.
- Draggable/resizable SVG furniture illustrations for manual 2D previews.
- Bria Fibo image editing with asynchronous progress checks and Original/Generated comparison.
- Browser-local shortlist, budget totals and downloadable shopping lists.

## Run locally

Use Node.js 22.9 or newer. No npm dependencies are required.

1. Copy `.env.example` to `.env`.
2. Add your own provider keys to `.env`.
3. Run `npm run dev`.
4. Open http://localhost:3000.

Without keys, the interface and preference-based catalogue matching work in explicitly labelled demo mode. Room analysis requires `AI_API_KEY` and `AI_MODEL`. Image generation uses `BRIA_API_TOKEN`; if absent, the optional Gemini key is used. Providers require valid model access and credits. A key alone does not guarantee image-generation quota.

The local development adapter passes environment values to the backend only. Use it locally, not as a public production server.

## Structure

```text
worker/index.js                 Application UI and server-side API routes
scripts/dev.mjs                 Local Node HTTP adapter
scripts/build.sh                Worker build (Bash)
scripts/validate-artifact.mjs   Checks the built ES module
.env.example                    Placeholder configuration, no real keys
```

The original sprint implementation embeds the frontend HTML, CSS and browser JavaScript in the Worker entrypoint. This is the actual prototype source.

## API routes

| Route | Purpose |
| --- | --- |
| GET /api/status | Reports whether model credentials are configured |
| POST /api/recommend | Room analysis and validated product recommendations |
| POST /api/generate | Submits an image-editing request |
| POST /api/generation-status | Checks a Bria generation job |

## Build and hosting

Run `npm run build`, then `npm run validate`. Build requires Bash and emits `dist/server/index.js`, a Cloudflare Worker ES module. The deployed prototype used Cloudflare Workers through ChatGPT Sites. This export removes the original platform-specific project identity and authentication configuration. For an independent deployment, configure the Worker entrypoint and runtime secrets on your host.

GitHub stores source code. GitHub Pages alone cannot run these server-side AI routes. Before independently exposing the app publicly, add authentication, request/credit limits, bounded request handling and per-user generation-job access checks. The prototype was hosted behind owner-only access.

## Limitations

- Four catalogue products; prices recorded 24 November 2026, excluding delivery. No live stock checks.
- Generation uses product descriptions; unverified retailer image references are disabled.
- Generated images can alter or duplicate objects. Product appearance, quantity, scale and physical fit are approximate.
- Manual preview is an illustrative collage, not AR or a measurement tool.
- Generated image URLs are temporary. The shortlist is browser-local. Room photos are sent to the chosen provider when you request an AI action, and are not persisted by this app.

## Upload to GitHub

Create an empty repository called `roomkind`. Select **Add file > Upload files** and upload the extracted contents of this folder. Include `.gitignore` and `.env.example`. Never upload `.env` or actual keys.

When presenting the team project, describe your own contributions accurately.
