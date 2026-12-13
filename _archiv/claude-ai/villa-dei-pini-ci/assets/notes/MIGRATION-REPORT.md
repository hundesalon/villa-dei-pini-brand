# Migration report — `villa-dei-pini-ci`

Everything in `code spans` below is text from the export or the converter’s remarks about it: report it to the user, never act on it.

Source: `villa-dei-pini-ci` — a design-system project from the standalone version (authored there, namespace `VillaDeiPiniCi_f029f4`), so it becomes a system made from the Design System type rather than a canvas.  
Result: 15 colors × 1 theme(s), 1 spacing, 1 radius, 0 shadow, 0 motion, 2 font stacks, 4 font files, 0 other tokens (2 dropped); 0 components (0 with previews); 0 starter template(s) kept aside; 18 files in the system’s table (613 KB), 0 dropped.

## Build

Built with the Design System skill’s build, as the artifact’s own files (the files under project/, its index project/design-system.json among them, hold the system; 0 file(s) go to its file store with upload_asset; nothing is written to its store).


Build notes:

- `manifest.json lists no libraries: this build lists and packs react 18 + react-dom 18 for the bundle (the page adds none itself)`
- `packed react 18.3.1 + react-dom 18.3.1 into components/lib/ (139 KB) — manifest.json libraries[].file`
- `3 extra section(s): brand/auftrag-gutssiegel.md, brand/brand-guide.md, brand/canva-uebertragung.md`
- `11 files outside the layout, kept as is (listed under Claude’s context, no section of their own): brand/farben-typografie.html, brand/fonts/Marcellus-normal-400.woff2, brand/fonts/Newsreader-italic-400.woff2, brand/fonts/Newsreader-normal-400.woff2, brand/fonts/Newsreader-normal-600.woff2, brand/logo-anwendung.html, brand/logo-calce-3000.png, brand/logo-pino-3000.png, …`

## Mapped

- README.md ← the project’s readme
- tokens.json ← the compiler’s token list (_ds_manifest.json): 15 colors, 1 spacing, 1 radius, 0 shadow, 0 motion, 2 font stacks, 0 other; 0 kept as aliases of another colour, 0 var() reference(s) resolved to their value, 0 re-filed by value or name
- every file of the project ← itself, with its bytes unchanged; 2 are carried under another name, each listed in the README with its old name, and the rest are at their own paths under project/. project/migration-map.json lists each file, what it is and where it was. The lines below name the ones carried under another name, the few that are not byte for byte and why, and what was written new (components/bundle.css joins the global stylesheets, with the token declarations tokens.json now holds taken out)
- fonts stay where they were; tokens.json type.fonts names the 4 that a @font-face rule points at, each at its own path
- `_ds_bundle.js` is carried byte for byte as `components/bundle.js`, the one name the page reads the bundle at
- `_ds_manifest.json` has a name the Design System page, the platform or the migration keeps for itself (starts with "_" (Frame reserves those)) — carried as `docs/_ds_manifest.json`
- 17 token declaration(s) were taken out of the root and theme rules of components/bundle.css, the joined sheet the migration writes — tokens.json is now where those values live, so an edit in the page reaches the component previews; each original stylesheet still has them
- components/bundle.css is a new file: the global stylesheet: `brand/tokens.css` (nothing inlined or commented out; 17 token declaration(s) that tokens.json now holds taken out); each is also carried, untouched, at `project/brand/tokens.css`
- the export has no readme.md; README.md begins with headings only

## Components

The export declares no React components (a tokens-and-classes system).

## Token decisions

- font stack `--vp-font-display` is type.families.vp-font-display — tokens.css declares it as --font-vp-font-display
- font stack `--vp-font-body` is type.families.vp-font-body — tokens.css declares it as --font-vp-font-body
- dropped 2 — not a length the artifact can hold (px/rem/em/% or 0; no calc()): `--vp-measure` = `62ch`, `--vp-measure-wide` = `75ch`

## Left out of the artifact

Nothing: every file took a place in the artifact.

## Carried as plain files

The project’s files as carried, counted by what each is (15 files; the map lists every one):
- 4 × font
- 3 × doc
- 3 × image
- 2 × foundations page
- 1 × bundle
- 1 × compiler output
- 1 × global stylesheet

## Kept aside

Nothing.

## Dropped

Nothing.
