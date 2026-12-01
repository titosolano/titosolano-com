---
card: 3                      # format version (rules/system-card.md)
name: titosolano.com
company: titosolano
visibility: public           # public on purpose (free Vercel hosting); sensitive blocks say private
brain: private (ask the Tech lead)   # public repo
summary: >-
  Source of titosolano.com, Tito Solano's portfolio site (home, case studies, contact): Astro + React islands with
  content from Sanity, deployed on Vercel from main. Rebuilt from Webflow to code in 2026.
status: live                 # production site (AGENTS.md, docs/status.md)
version: none                # no releases or tags; package.json version 0.0.1 is not maintained
deployed_ref: main           # Vercel deploys from main (AGENTS.md); deployed commit not re-checked
owner_role: Tech lead
repo: https://github.com/titosolano/titosolano-com
runtime: "Vercel: static Astro build + one serverless function (api/contact.js); Sanity hosted content (studio in sanity/)"
docs:
  readme: README.md
  status: docs/status.md
  learnings: docs/learnings.md
  agents: AGENTS.md
clickup: private (ask the Tech lead)   # public repo
serves: [internal]           # Tito Solano's own business site
drive: private (ask the Tech lead)   # public repo: Drive location not written here
integrations:
  - sanity: "content (projects, posts, milestones, testimonials, FAQ) read with @sanity/client at build time (src/lib/sanity.ts); studio in sanity/"
  - vercel: "hosting, builds from main, serverless function api/contact.js"
  - google_recaptcha_v3: "spam check on the contact form (ContactForm.tsx → api/contact.js, score ≥ 0.5)"
  - formspree: "receives contact form messages forwarded by api/contact.js"
  - google_tag_manager: "container loaded in src/layouts/BaseLayout.astro (tags inside not documented)"
secrets:                     # names only; where set: private (ask the Tech lead)
  - RECAPTCHA_SECRET: "used by api/contact.js; where set: private (ask the Tech lead); not listed in .env.example"
  - SANITY_API_TOKEN: "listed in .env.example; not used by the code; where set: private (ask the Tech lead)"
  # not secrets: PUBLIC_SANITY_PROJECT_ID, PUBLIC_SANITY_DATASET (site), SANITY_STUDIO_PROJECT_ID, SANITY_STUDIO_DATASET (studio)
outputs:
  - what: "the live site (home, case studies, contact)"
    where: "https://titosolano.com"
    cadence: "on every push to main (Vercel build)"
    used_by: "prospective clients and visitors"
  - what: "contact form messages"
    where: "Formspree (account private, ask the Tech lead)"
    cadence: "per submission"
    used_by: "Tito"
accounts: private (ask the Tech lead)   # Vercel, Sanity, Formspree, reCAPTCHA, GTM, domain/DNS owners
access: private (ask the Tech lead)
data:
  personal_data: yes
  what: "contact form: name, email, subject, message; GTM analytics (tags not documented)"
  where: "contact form → Vercel function → Formspree; account details private (ask the Tech lead). Not in git."
  law: "?"                   # no law named in the repo
criticality: >-
  Tito's public portfolio and contact channel: if it is down or the contact function fails, prospects can't reach
  him through the site. Tito notices first.
recovery: >-
  Code: re-clone from GitHub, create .env from .env.example (plus RECAPTCHA_SECRET), npm install && npm run build
  (README.md); Vercel redeploys from main, or an earlier Vercel deployment can be promoted (Vercel feature, no written procedure here). Content: Sanity project
  (studio in sanity/); Sanity content backup or export procedure ? A content change in Sanity needs a new build to
  show (static site, no rebuild hook in the repo).
costs: private (ask the Tech lead)   # public repo
last_verified: 2026-12-01    # checked against the repo's docs and code; live services not re-checked
related: private (ask the Tech lead)   # public repo
---

# titosolano.com: system card

## What it does
- Serves titosolano.com: Tito Solano's portfolio with the home page, case study pages and a contact page.
- Content (projects, posts, milestones, testimonials, FAQ) is edited in Sanity and pulled in when the site builds.
- The contact form checks reCAPTCHA v3 in a Vercel function and forwards the message to Formspree.

## How it is built
Astro (static output) with React islands, TypeScript, GSAP (`src/lib/animations.ts`, `data-anim` attributes) and
Swiper. Pages in `src/pages/` (`index`, `contact`, `case-studies/[slug]`), sections in `src/components/`, Sanity
schemas in `sanity/schemas/`. Folder map: `README.md` → "What's in this repo".

## Entry points
- `npm run dev` · `npm run build` · `npm run preview` (root); `npm run dev|build|deploy` in `sanity/` for the studio.
- `POST /api/contact` (Vercel function `api/contact.js`).

## How to install or run
`README.md` → Development: `npm install`, a `.env` with the names in `.env.example`, then `npm run dev`. Node
≥ 22.12 (`package.json`).

## Outputs
The live site and contact form messages; see `outputs` above.

Keep this card current: update it in the same commit as any change to what runs, what it connects to, who owns it or
where its files are (`rules/system-card.md`).
