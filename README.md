# What You Never See at a Restaurant

The website for Gilbert Yeremian's owner column — built from the approved
Homepage Mock v3 (`~/workspace/ventures/owners-column/concept/Homepage-Mock-v3.html`).

Static site, no build step. Open `index.html` in a browser, or serve the
folder with any static file server.

## Pages

- `index.html` — the house: hero, the threshold (standing-description plaque
  + "Before You Sit Down" principles), the hallway of four rooms, Tonight's
  Piece, the four room sections, At Close, and the Visitors' Book.
- `the-empty-hours.html` — Piece No. 1, "The Empty Hours" (full text from
  `~/workspace/ventures/owners-column/Post-01-Draft.md`, draft header stripped).

## The rules this build follows (Gilbert's, from the mock)

- **No solid color fields anywhere.** Every body/section surface is a pictured
  room (flat scene image). The only CSS-colored things are in-world objects:
  brass plaques, paper, chalkboards, a wax seal.
- All copy is live HTML text — nothing is baked into the images.
- Scenes are flat WebP images with JPEG fallbacks and portrait crops for
  phones (`<picture>`, no JavaScript anywhere on the site).
- First screen weighs ~360 KB on desktop, ~280 KB on phone (budget: ~1 MB).

## Notes

- The plaque and principles texts are **drafts pending Gilbert's final
  approval** — they are built in exactly as drafted, draft markers included.
- Subscribe points to the Substack (the mailbox):
  https://whatyouneversee.substack.com — there is no form backend here.
- The "Opening Film" board and the "Listen" plaque are placeholders from the
  approved design; the film and the narration audio do not exist yet.
- Artwork sources live in `~/workspace/ventures/owners-column/concept/`;
  processed web versions are in `assets/img/`.
