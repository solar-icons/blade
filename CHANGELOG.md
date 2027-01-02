# Changelog

All notable changes to `solar-icons/blade` will be documented in this file.

## Unreleased

## v2.4.1

Built from @solar-icons/static 2.9.1 (+0 added, ~0 modified, -0 removed SVG files).

Embed the public package registry in CLI and MCP overviews, correct Figma alias migrations and catalogue attribution, and fix the packed codemod by externalizing its runtime TypeScript dependency.

## v2.4.0

Built from @solar-icons/static 2.9.0 (+2154 added, ~1092 modified, -0 removed SVG files).

Expand catalogue to 2,027 icon families (12,162 SVGs):

- Add 359 new icon families across all 6 canonical styles (`Bold`, `BoldDuotone`, `Broken`, `Linear`, `LineDuotone`, `Outline`). Largest growth by category: `ui` (58), `devices` (43), `food` (31), `text-formatting` (28), `nature` (22), `tools` (20), `parts` (17), `business` (16), `video` (12), `time` (11), `messages` (10), and `building`, `home`, `money` (9 each). Highlights:
  - Bot expressions and AI hardware: `bot-angry`, `bot-confused`, `bot-error`, `bot-expressionless`, `bot-happy`, `bot-laugh`, `bot-love`, `bot-sad`, `bot-sleeping`, `bot-smile`, `bot-surprised`, `bot-thinking`, `bot-wink`, `cpu-ai`, `gpu`, `circuit-board`, `brain-circuit`, `robot-arm`, `drone`, `solar-panel`.
  - Food and drink: `sandwich`, `shrimp`, `popsicle`, `lollipop`, `candy-cane`, `cup-soda`, `ice-cream-bowl`, `champagne-glasses`, `egg`, `egg-fried`, `avocado`, `banana`, `beer`, `bread`, `cake-slice`, `cheese`, `croissant`, `cupcake`, `drumstick`, `popcorn`.
  - Charts and diagrams: `chart-bar-stacked`, `chart-bell-curve`, `chart-column-stacked`, `chart-network`, `chart-radar`, `chart-spline`, `diagram-flow-horizontal`, `diagram-flow-vertical`, `diagram-sankey`, `graph-path`, `graph-ring`, `waypoints`.
  - Nature and animals: `bee`, `cow`, `crab`, `deer`, `duck`, `fox`, `horse`, `panda`, `shark`, `spider`, `whale`, `clover`, `rose`, `parasol`, `tent`, `tree-palm`, `tree-pine`, `trees`, `volcano`, `wheat`.
  - Buildings and places: `bridge`, `castle`, `church`, `mosque`, `lighthouse`, `hotel`, `school`, `brick-wall`, `fence`.
  - Text formatting: `heading-1` to `heading-6`, `spell-check`, `remove-formatting`, `replace`, `replace-all`, `text-search`, `whole-word`, `case-sensitive`, `line-height`.
  - Shapes and layout: `triangle`, `pentagon`, `parallelogram`, `squircle`, `cuboid`, `cylinder`, `pyramid`, `cone`, `layout-grid-circles`, `layout-template`, `shapes`.
  - Transport: `motorcycle`, `helicopter`, `hot-air-balloon`, `cable-car`, `caravan`, `sailboat`, `ship-wheel`, `steering-wheel`, `tractor`, `forklift`, `ambulance`, `train-high-speed`, `plane-landing`, `plane-takeoff`.
  - Chess and leisure: `chess-pawn`, `chess-knight`, `chess-bishop`, `chess-rook`, `chess-queen`, `chess-king`, `beach-ball`.
  - Modifier completions across existing families: `*-plus`, `*-minus`, `*-x`, `*-off`, `*-check`, `*-lock`, `*-cog`, `*-pen`, `*-search`, `*-sparkles` and `*-upscale` variants (for example `folder-plus`, `cart-minus`, `bag-plus`, `diskette-check`, `server-lock`, `chat-square-lock`, `gallery-sparkles`), plus `bot` and `camera`/`videocamera` off and x states.
- Standardize modifier badge size and placement on existing families (large and small tiers), and refine or redraw several existing families (`bot`, `broom`, `copy`, file-fold alignment, `noise-square`, `cog` cutouts).
- Normalize 24 legacy icon names to shape-based suffixes or generic equivalents, retaining every previous name as a generated `deprecatedAliases` export until v3. This includes `add` -> `plus`, `add-folder` -> `folder-plus`, `remove-folder` -> `folder-minus`, `home-add-angle` -> `home-plus-angle`, `close` -> `x`, `text-underline-cross` -> `text-underline-square`, `muted` -> `volume-x`, `figma` -> `pen-tool`, `file-figma` -> `file-pen-tool`, `win-rar` -> `file-zip`, `gameboy` -> `handheld-console`, `i-phone` -> `smartphone-notch`, and `trash-bin-trash` -> `trash-bin`. The `bill-2` icon moves from the `list` category to `money` (name unchanged).

## v2.3.0

Built from @solar-icons/static 2.8.0 (+828 added, ~194 modified, -0 removed SVG files).

Expand catalogue to 1,692 icon families (10,152 SVGs), normalize `*-off` icons, and standardize modifier suffixes:

- Add 96 new icon families across all 6 canonical styles (`Bold`, `BoldDuotone`, `Broken`, `Linear`, `LineDuotone`, `Outline`):
  - Media rewind intervals ([#763](https://github.com/saoudi-h/solar-icons/issues/763)): `rewind-20-seconds-back`, `rewind-20-seconds-forward`, `rewind-30-seconds-back`, `rewind-30-seconds-forward`.
  - Slashed `*-off` states ([#764](https://github.com/saoudi-h/solar-icons/issues/764) and completions): `restart-off`, `refresh-off`, `repeat-off`, `bot-off`, `bug-off`, `flashlight-off`, `globe-off`, `keyboard-off`, `megaphone-off`, `mouse-off`, `pen-off`, `pin-off`, `server-off`, `radio-off`, `route-off`, `screen-share-off`, `umbrella-off`, `wrench-off`.
  - Animals starter batch ([#761](https://github.com/saoudi-h/solar-icons/issues/761)): `bird`, `dog`, `paw-print`, `rabbit`, `turtle`, `snail`, `owl`, `feather`, `squirrel`, `butterfly`.
  - Modifier family completions (`64` icons): `*-x`, `*-plus`, `*-minus`, `*-check`, `*-lock`, `*-pen`, `*-cog`, `*-sync`, `*-search`, `*-clock` variants across existing parent families.
- Normalize all 14 legacy `*-off` icons (`wi-fi-off`, `heart-off`, `star-off`, `map-point-off`, `bookmark-off`, `eye-off`, `shield-off`, `microphone*-off`, `webcam-off`, `volume-off`, `cloud-off`) to the unified top-left-to-bottom-right (`\`) diagonal slash across all 6 styles, and harmonize `*-off` `LineDuotone` variants to 50% subject opacity with a 100% slash.
- Standardize 42 existing modifier icon names to geometric suffixes (`-x`, `-plus`, `-minus`, `-off`) while retaining every previous name as a generated `deprecatedAliases` export until v3.

## v2.2.0

Built from @solar-icons/static 2.7.0 (+120 added, ~9 modified, -0 removed SVG files).

Expand catalogue to 1,596 icon families (9,576 SVGs):

- Add 20 new `Sports` icon families across all 6 canonical styles (`Bold`, `BoldDuotone`, `Broken`, `Linear`, `LineDuotone`, `Outline`): `sport-shoe`, `footprints`, `kettlebell`, `biceps-flexed`, `jump-rope`, `yoga-mat`, `baseball`, `ping-pong`, `hockey`, `cricket`, `tennis-racket`, `skiing`, `boxing-glove`, `kayak`, `bow-arrow`, `fishing-rod`, `swimming-pool`, `whistle`, `sport-field`, and `flag-checkered`.

- Fix open stroke endpoints to use round caps in 9 `tools` icons: `opacity` (Broken, Linear), `contrast` (Linear, LineDuotone), `flat-brush` (Linear, LineDuotone), `exclude` (Linear) and `subtract-minimalistic` (Linear, LineDuotone).

## v2.1.0

Built from @solar-icons/static 2.6.0 (+354 added, ~306 modified, -0 removed SVG files).

Fix the secondary tone of duotone icons rendering lighter than intended on about 300 icons (for example `printer` in Bold Duotone). The secondary opacity was applied on the group and again on each element inside it, so it multiplied (0.25 instead of 0.5 by default). It is now applied once per accent layer, so `--solar-secondary-opacity` means what it says.

Expand catalogue to 1,576 icon families (9,456 SVGs):

- Add 59 new icon families across all 6 canonical styles (`Bold`, `BoldDuotone`, `Broken`, `Linear`, `LineDuotone`, `Outline`): `bank`, `factory`, `chart-area`, `chart-candlestick`, `chart-gantt`, `chart-scatter`, `bluetooth-off`, `lightbulb-off`, `monitor-off`, `plug`, `apple`, `burger`, `cake`, `fork-knife`, `ice-cream-cone`, `pizza`, `door-closed`, `git-merge`, `workflow`, `flask`, `microscope`, `bitcoin`, `coins`, `piggy-bank`, `pound`, `rupee`, `yen`, `fish`, `flower`, `mountains`, `sprout`, `tree`, `airplane`, `anchor`, `bicycle`, `ship`, `truck`, `fingerprint`, `wrench`, `highlighter`, `paragraph`, `subscript`, `superscript`, `text-align-center`, `text-align-left`, `text-align-right`, `calendar-check`, `calendar-close`, `pen-tool`, `cursor-click`, `diamond`, `dice`, `flag-off`, `gavel`, `justice-scale`, `megaphone`, `puzzle`, `skull`, and `gallery-off`.

## v2.0.4 (Built from @solar-icons/static 2.5.0 (+228/~42/-0))

## v2.0.3 (Built from @solar-icons/static 2.4.0 (+168/~754/-0))

## v2.0.2 (Built from @solar-icons/static 2.3.4 (+0/~7542/-0))

## v2.0.1 (Manual PHP-only release)

- Stroke width is now applied once from the package config instead of being baked into each file: this removes the duplicate `stroke-width` attribute Blade Icons produced when overriding the stroke width on a static `<x-solar-*>` component or via `svg()`. Raw SVGs published as assets ship without a baked `stroke-width` and render with the SVG default when used standalone.

## v2.0.0 (Initial release, in line with the Solar Icons v2 family)

- Full catalog generated from `@solar-icons/static` (8,784 SVGs: 1,451 icons × 6 styles + 13 deprecated aliases × 6), with catalog guards (per-style counts, no root dimensions, no hardcoded hex, solar classes) and generated `SolarIcon` enum (8,706 canonical cases).
- Dynamic `<x-solar-icon name="…" weight="…" />` component with fail-fast validation and path-traversal guards.
- Local Laravel playground (`playground/`, never published) with full icon grid and controls.
- Initial release scaffold (P0): ServiceProvider with single `solar` set, config, generation map, test suite and CI. First release will be versioned `2.0.0`, in line with the Solar Icons v2 family.
