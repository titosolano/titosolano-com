Site content language: English
Conversation: Spanish with Tito
(Code and internal docs: English.)

Group rules: titosolano-handbook → rules/ (GitHub titosolano/titosolano-handbook).

# titosolano.com — Tito's own website

What the site is, links and folder map: `README.md`. Where things stand: `docs/status.md`.

## What it is
- Production site **titosolano.com** (portfolio: home, case studies, contact). Scope **titosolano**. Rebuilt from Webflow to code in 2026.
- Stack: Astro + React islands, TypeScript, GSAP, Swiper; content from **Sanity** (`@sanity/client`; studio in `sanity/`); contact endpoint in `api/contact.js`. Deployed on **Vercel** (project `ts2026-astro`, linked in `.vercel/`, git-ignored).
- Commands: `npm install` · `npm run dev` · `npm run build` (verified from this folder 2026-11-11: 9 pages, no errors).
- `.env` (git-ignored, local only) holds the required values (names in `.env.example`); never commit it.

## Rules for this repo
- **Live production site, deployed from `main`.** Commit to `main` only what is ready to go live; ask before pushing.
- **Public repo on purpose** (needed for free Vercel hosting): never commit secrets, private contact details or client
  information here. The Vercel project keeps its old name `ts2026-astro` and follows the repo by ID.
- Vercel and Sanity don't depend on the local path.

## Projects
- Planning notes that name past clients (e.g. the site-screenshots project) live in the files folder (`files/titosolano/titosolano-com/projects/`), never here: this repo is public.

## Identity
- GitHub: `titosolano/titosolano-com` (public; renamed from `ts2026-astro` 2026-11-11).
- ClickUp: space **Tito Solano** › list **`titosolano.com`** (`901423199258`), the site backlog. New ideas, fixes and mini projects for the site go there as tasks.
- Files: `files/titosolano/titosolano-com/` under the work folder (Drive: titosolano Google account):
  - `design-2026/`: design working files of the current site (Affinity mockups, project images, backgrounds, OG image). The mockups will age fast.
  - `sanity-studio-backup/`: earlier standalone Sanity studio (code only; `node_modules`/`dist` left out).
  - `webflow-export-ts2026/`: export of the previous Webflow build. `1779805381246.png`: loose image from the old folder.
- Active location: this repo since 2026-11-11; the old `website v2` folder in Documents is an archive; deleting it is the Tech lead's call.
