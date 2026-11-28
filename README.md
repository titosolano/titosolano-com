# titosolano.com

Source for the production site at [titosolano.com](https://titosolano.com): Tito Solano's portfolio (home, case
studies, contact), rebuilt from Webflow to code in 2026.

## Stack
Astro + React islands, TypeScript, GSAP, Swiper; content from Sanity (studio in `sanity/`); contact endpoint in
`api/contact.js`. Deployed on Vercel.

## Development
```bash
npm install
npm run dev
npm run build
```

Requires a `.env` file at the project root; variable names are in `.env.example`.

## Links
| What | Where |
|---|---|
| Live site | https://titosolano.com |
| Hosting | Vercel, project `ts2026-astro` |
| Content | Sanity (studio in `sanity/`) |
| GitHub | `titosolano/titosolano-com` (public, needed for free Vercel hosting) |
| ClickUp | Tito Solano › `titosolano.com` (site backlog) |

## What's in this repo
| Path | What |
|---|---|
| `src/`, `public/`, `api/`, `sanity/` | Site code, static files, contact endpoint, Sanity studio |
| `docs/status.md` | Where things stand |
| `docs/learnings.md` | Learnings from this site worth reusing elsewhere |
| `projects/` | Dated projects (`YYYY-MM-<topic>/`) |
| `AGENTS.md`, `CLAUDE.md` | Instructions for AI agents |

Last reviewed: 2026-11-28
