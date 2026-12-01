# Status — titosolano.com

## Now (2026-11-11)
- In production on Vercel. Migrated to the work folder on the external drive (copy verified: 15,533 files; build passes from the new folder).

## Review findings (system card, 2026-12-01)
Doc/code mismatches found while writing `SYSTEM.md` (card 3). For each one: fix the stale source, or note which source is right.
- `api/contact.js` needs `RECAPTCHA_SECRET`, which is missing from `.env.example`; `.env.example` lists `SANITY_API_TOKEN`, which the code never uses; the studio reads `SANITY_STUDIO_PROJECT_ID` and `SANITY_STUDIO_DATASET`, also missing from `.env.example`.
- The README lists a `projects/` folder that moved to the files folder in commit d2ed4d8.

## Pending
- Site screenshots project (not urgent): notes in the files folder, `files/titosolano/titosolano-com/projects/2026-11-site-screenshots/`.

## Done
- 2026-11-11: migrated from the old `website v2` folder in Documents (+ design files from `Planning`). Records: `_system/reorg/tito-leftovers.md`.
