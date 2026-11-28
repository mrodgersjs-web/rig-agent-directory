# RIG Agent Directory candidate, satori-v1

This surface was built together with `rig-marketplace/redesign-candidates/satori-v1/NOTES.md`, which holds
the shared law-to-cite mapping and the before state. This file records what belongs to the directory alone,
plus the parent integrations applied after independent verification on 2026-11-27.

## Numbers on this page, each recomputed from source this session
- 457 total entries, split 225 original and 232 adapted. Source: `catalog/catalog.json` in this repo.
- Department groups and counts read from the same file; the adapted 232 all come from `rig-domain-agents`.
- Attribution panel quotes `attribution.json` verbatim: byte comparison, 161 of 260 blobs identical,
  measured 2026-10-19, commit 1697f62, MIT.
- Engines by layer: cognitive 20, nature 10, physics 10, from `catalog/catalog.json`.
The page renders sample rows per group rather than all 457, and says so on the page.

## Laws applied
- Tested in context, including the origin badge drawn at 40, 15, 9 and 6 pixels. Satori(Ad0hBv_VMO0@05:50)
- A system rather than one screen: one badge family serves both ledger columns. Satori(Ad0hBv_VMO0@06:33)
- Nothing first-instinct: provenance carries the visual weight, so no robot or brain glyph appears.
  Satori(T54ytwmlObg@01:45)
- Real-world survival: works without JavaScript for the list itself. Satori(Ad0hBv_VMO0@12:45)

## Parent integrations after verification, 2026-11-27
1. Added a visually hidden `h1`. The page had none, which is a heading-order failure regardless of colour.
2. Fixed a mobile overflow: `span.note` at 224 pixels pushed the document to 463 pixels inside a 390 pixel
   viewport. Now wraps under 640 pixels with `overflow-wrap:anywhere`.
3. Notes split out of the marketplace file so this directory no longer depends on a sibling repo for its
   claim sources.

## Still needs Mike's exact-text approval
Everything visible: headline wording, the honesty line about sampling rows, and promotion out of
`redesign-candidates/` into shipped source.
