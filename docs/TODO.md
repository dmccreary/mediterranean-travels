# Zensical Migration TODO

Written by the Zensical migration (2026-12-01). Auto-excluded from the built
site via `**/TODO.md` in `exclude_docs`.

## Missing images (pre-existing content gap, not fabricated)

All 109 MicroSim, poster, and story pages that declare `image:` frontmatter
point at a file that does not exist yet on disk (screenshots/covers were
never generated for any of them). The migration fixed the **path** on every
one of these 109 entries (each had a leading `/`, which produces a broken
double-slash URL against `site_url`), so the frontmatter is now
*structurally* correct and will resolve the moment the real image file is
added at the stated path. Only the cover (`docs/index.md` -> `img/cover.png`)
has a real image file today, and its social-preview tags were verified live.

No image was invented to "pass" the migration — this is flagged, not fixed.
Representative paths (full list is every `sims/*/index.md`,
`posters/*/index.md`, and `stories/*/index.md` page):

- `sims/antikythera-gears/antikythera-gears.png`
- `posters/column-types/column-types.png`
- `stories/gods-who-moved-in/cover.png`

## iframe path note (expected, not a bug)

`docs/appendices/timeline-of-events.md` is the one flat (non-`index.md`)
page in this book that embeds a MicroSim via `<iframe src="...">`. Its path
was changed from `../../sims/.../main.html` (hand-adjusted for MkDocs'
directory-url nesting) to `../sims/.../main.html` (the form Zensical's own
rewrite expects) — the "mirror-case" iframe gotcha from the fleet rollout
notes. This means the embedded MicroSim on this one page will appear broken
under `mkdocs serve`/`mkdocs build` (expected, and the reason
`hooks/mkdocs_serve_warning.py` exists) but resolves correctly under
`zensical build`/`zensical serve`, which is what actually deploys. Verified
by real URL resolution against the live site prefix, not just local
file-existence.
