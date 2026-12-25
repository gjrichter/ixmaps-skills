# ixMaps Skill Changelog

## 2026-12-25 — Peak chart sizing and EEA raster endpoints

- **API_REFERENCE.md § CHART|USER**: measured sizing formula and starting values. Corrected the claim that `scale` has no
  effect: it resizes the whole chart, `rangescale` mainly the height of peaks. The split-winner example now sizes both layers alike.
- **EXTENSIONS_GUIDE.md § WMS**: the four Copernicus endpoints, and what a 403 from the EEA servers looks like.

## 2026-12-25 — Fixes found by test maps

- **UK missing in `template-change-choropleth.html`**: GISCO `CNTR_ID` uses `UK` and `EL`, not `GB` and `GR`. Also noted in SKILL.md.
- **`.legend()` removed** from two templates, the join example and five examples in EXAMPLES.md: it replaces the
  colour legend (Rule 11). They now set the map option `legend: "open"`, without which no legend appears at all.
  `legend_title` now means `.title()` on the main layer. The layer panel in `template-multi-layer.html` moved to
  the bottom right, clear of the legend.
- **`gridupper` removed** from the sparkline-tooltip example; the engine has no such key.
- **`template-multi-layer.html`**: a comment contained the `{{LAYERS}}` placeholder, so a literal fill broke the script.
- **Empty tooltip titles** in `example-multi-layer-join.md`: they used geometry fields, which an overlay cannot see
  (Hotspot #28). They now use a CSV column, and the trap is listed under Common Mistakes.
- **Broken pointers** fixed: `§ Special Cases` in SKILL.md, `§ changeThemeStyle` in EXTENSIONS_GUIDE.md.
- **Italian regions geometry** added to SKILL.md § Geometry Sources.

## 2026-12-25 — Shorter SKILL.md: advanced patterns moved to the reference files

SKILL.md goes from ~106 KB to ~82 KB. Each moved section keeps its heading there, with the silent traps and a pointer:

- **RUNTIME_CONTROLS.md** — swappable themes on one base; switching projection at runtime.
- **API_REFERENCE.md** — graticule; sibling CHART theme in the tooltip; `CHOROPLETH|DOMINANT`; `CHART|USER`
  modifiers, split-winner and rotated arrows; theme stacking; invisible point anchor; urban trees preset.
- **EXTENSIONS_GUIDE.md** — `WMS|IMAGE` raster overlays.

The size + category bubble example was already in API_REFERENCE.md and is no longer repeated. The workflow now says
what to do when a host loads only the `.md` files and the templates are missing.

## 2026-12-22 — Shorter SKILL.md: hotspot details moved to TROUBLESHOOTING.md

SKILL.md loads in full on every use, and the hotspot table was its largest block. It now holds one short line
per hotspot (mistake, result, fix). The full rows, with the same numbers, are in TROUBLESHOOTING.md § Silent
Failure Hotspots (full table). #9 was a duplicate of #2 and is gone from the short list. Fixed the unescaped
pipes that broke the row for #24.

## 2026-12-22 — Corrections checked against ixmaps-flat 1.0.43

Engine behaviour was tested in headless Chromium on the released build:

- **Three-colour ramp order** is `["N", start, end, middle]`; SKILL.md said start→middle→end.
- **`"Stamen Terrain"` → `"Stamen - terrain"`**; the old name gives a blank background.
- **Join tooltips** only see the columns of the overlay's own data. Fixed the static join example and Hotspot #28.
- **`datafields`** hides every unlisted `{{field}}`, not only rows of `{{theme.item.data}}`.
- **`{{raw.field}}`** renders empty for values that do not parse as a number.
- **Hotspot #26** (`mode:"info"` leaves tooltips dead) is now marked as older builds only. #33 still applies.
- **`decimals` → `valuedecimals`** in the Europe sparklines template and EXAMPLES.md.
- **gl gate command** is `npx ixmaps-grammar` (on npm since v0.1.37); `npx ixmaps-check` never worked.

## 2026-12-15 — ixmaps-gl flow tree (TREE), flow dash keys, per-theme dynamicscalepow

API_REFERENCE.md § VECTOR gets an "ixmaps-gl only" block: `CHART|VECTOR|TREE` (`treebias`, `treebiasfar`,
`sizepow` / `normalsizevalue` widths, `maxcharts` per view, `twinbow`, `lanes`), the flow dash keys (`dash`,
`dashlength`, `dashgap`, `dashunits`, `dashspeed`, `linecap`) and the per-theme `dynamicscalepow`. Found while building
the MITMA Spain and ISTAT commuter flow maps: `rangescale` is the BEZIER bow (default 5), `archeight` only lifts 3D arcs,
and a VECTOR without `BEZIER` drew nothing in gl on a lookup-joined flow table.

## 2026-11-25 — Engine choice: ixmaps-flat (default) or ixmaps-gl (opt-in)

The skill was flat-only. ixmaps-gl (MapLibre + deck.gl, same builder API) now runs real pages, so
SKILL.md gains § Choosing the Engine (flat | gl):

- **Default stays flat** (stable `@1`; every rule, template and hotspot here is verified on it).
- **gl is offered** on request or for large point counts, globe / 3D arcs, heatmap/KDE and
  vector-tile layers — only after `npx ixmaps-check --engine gl page.html` shows no
  `gl-unsupported` theme finding (page-chrome options such as `tools`, `search`, `mapName` are fine).
- **Switching = the script tag only**, never a rewrite of the page's API calls.
- Known differences listed (`objectscaling` default, flags drawn plainly, WebGL required, hotspots
  verified on flat only). Critical Rules 12 and 13 updated to match.

## 2026-10-08 — `changeThemeStyle(null, …)`: change all themes at once; full mode list

Porting a chart-size slider (`ixmaps.changeThemeStyle(null, null, 'scale:' + v, 'set')`) to
ixmaps-gl showed that this form was used by real pages but documented nowhere. Traced through
the flat source (htmlgui.js 2050 → mapapi.js 1474 → maptheme.js 4464 / 5002 / 3326 / 26544):

- **`null` as the theme name = every theme except FEATURE themes**, no `meta.name` needed. The
  4-argument global form's two leading nulls are the map + theme (identical leading args are
  shifted). → RUNTIME_CONTROLS.md, SKILL.md runtime-controls list.
- **Modes beyond set/remove/factor:** `add`/`delta` and `pow` also exist (numeric properties only);
  `scale` is a resize factor, so `"scale:0"` is ignored.
- **Correction:** `silent`/`fast`/`direct` only suppress the "... processing ..." message — the
  theme is still redrawn (docs previously said "set without triggering a redraw").

## 2026-09-20 — World bubble map + live projection toggle: corrected `.view()` guidance, new `|SUM`+`valuefield` legend pattern, new worked example

Building a world-scale WRI power-plant bubble map (categorical color + numeric size, dark
theme, native legend, live Equal Earth ⟷ Orthographic globe toggle) surfaced one correction to
existing docs and one new documented pattern, both confirmed with live browser instrumentation:

**§ "Switching projection at runtime": the documented `myMap.view({...})` call after
`setProjectJSON` is build-dependent, not universally required.** The existing doc said this
call was required to force the SVG transform to follow the new center/zoom. On this session's
engine build, adding that same call **silently reverted the entire projection swap** —
confirmed via `JSON.parse(ixmaps.getProjectString()).map.map` reading back the *previous*
projection's `.svg` path immediately after calling `.view()`, as if `setProjectJSON` had never
run. No error either way. Updated the section to say this is build-dependent and to test
without `.view()` first, verifying via a `getProjectString()` readback rather than trusting a
screenshot.

**New pattern: `|SUM` + `style.valuefield` makes a CATEGORICAL bubble legend show summed value,
not facility count.** A `CATEGORICAL` bubble theme's native legend defaults to showing each
class's item count (or a placeholder index) because `binding.value` is spent driving color.
Setting `style.valuefield` to the same field driving `binding.size`, plus `|SUM` in the type
string, makes the legend sum that field per class instead — verified against the raw CSV
(legend read Coal ≈1,964,838 MW etc., matching an independent per-fuel `sum(capacity_mw)`, not
the ~2,330-facility count that showed before the fix).

**New Hotspot #33: `setProjectJSON` also resets the map's tool state, silently killing hover
tooltips a second time.** A rebuild of this same map (fresh session, following the recorded
recipe above) surfaced a gotcha the first pass missed: `ixmaps.setMapTool("info")` at init
(Hotspot #26) is not enough once a live projection toggle exists — `setProjectJSON`'s redraw
resets `map.szMapToolType` back to `""` again, so tooltips work fine until the *first* toggle
click, then go dead with no error. Confirmed the obvious fix doesn't stick: calling
`setMapTool("info")` synchronously right after `setProjectJSON()` is a no-op (the async theme
redraw overwrites it again moments later); the identical call from the console *after* the swap
visibly finishes works immediately. Fix: `setTimeout(() => ixmaps.setMapTool("info"), 400)`
placed after the `setProjectJSON`/theme-swap block, not inline with it. Added to
§ "Switching projection at runtime" and as Silent Failure Hotspot #33.

Full worked example (complete code, all gotchas, testing checklist) →
**example-world-bubble-projection-toggle.md**.

## 2026-09-04 — Two multi-theme/hover gotchas from a swappable-choropleth build

Building a 3-theme swappable choropleth (one `FEATURE` base + a `CHOROPLETH` overlay redefined
per theme, § Multi-Layer Join Pattern · B) surfaced two silent failures, both confirmed with live
browser instrumentation rather than assumed from symptoms:

**Overlay join needs an explicit `id` (Hotspot #25).** Binding the overlay with only `geo` +
`value` (+ `title`) — reasoning that it re-supplies its own geometry from the same source file, so
no join key should be needed — silently classified only 1,107 of 7,894 polygons (clustered by
insertion order in the source file), leaving the rest at the base layer's fallback fill with no
error. Adding `id: "PRO_COM"` (matching the base's own `id` field) to the overlay's `.binding()`
fixed it completely: 7,893/7,894 correctly classified. Root cause not traced into engine source,
but the fix is cheap, reliable, and empirically verified before/after.

**`mode:"info"` doesn't arm hover-tooltips by itself (Hotspot #26).** Tooltips stayed completely
dead on a fresh load despite `mode:"info"` in the init options, a correctly-registered
`.meta().tooltip` (verified via `ixmaps.getThemeObj(name).objTheme.theme.szTooltip`), and a
confirmed-firing hover handler (`map.Event.defaultMouseOver`, verified by monkey-patching it).
Traced the handler's source: it gates the actual `displayTooltip()` call on
`map.szMapToolType !== ""`, and that property stays `""` at init regardless of the `mode` option,
`tools:true/false`, or wait time. First suspected this was a false alarm from earlier manual
testing (clicking near the toolbar may have coincidentally toggled it) — re-verified from scratch
across four isolated variants (`tools:true`, `tools:false`, no `mode` set, long-wait) with both
synthetic `MouseEvent` dispatch and genuine mouse hover via the `computer` tool, on a minimal
single-bubble repro independent of the original map entirely. All four stayed broken; all were
fixed by calling `ixmaps.setMapTool("info")` once the map is ready — the same call the `tools:true`
toolbar's own PAN/INFO toggle button invokes internally.

## 2026-09-03 — `objectscaling:"dynamic"` silently collapses some CATEGORICAL classes with no size binding

While re-verifying a set of already-shipped maps after a skill update, one map's bubbles were
mostly missing: 8 of 10 points across 2 of its 3 `CATEGORICAL` classes had silently stopped
rendering, while the legend still showed correct per-class counts throughout — a strong signal
it looked like a data problem rather than a draw one. Traced it live in the browser: the affected
items' SVG groups kept an identity transform (`matrix(1 0 0 1 0 0)`) and an unscaled raw radius
(`r="100"`), meaning they never received their real screen position/size at all. Confirmed
reproducible on a genuine hard reload (`location.reload(true)`) in a fresh tab — not a stale-tab
artifact.

The map had `objectscaling: "dynamic"` + a very large `normalSizeScale` (`"150000000"`, for a
world/zoom-1 view) set on a `CHART|BUBBLE|CATEGORICAL` theme with **no per-item size binding** —
every bubble was meant to render at the same fixed size via `style.scale` alone. Dynamic scaling
had nothing to actually scale *from*, and combined with the extreme scale denominator, silently
broke the position/size transform for some (not all) classes. Removing `objectscaling` and
`normalSizeScale` from `.options()` entirely (unnecessary for a fixed-size theme) fixed all 10
points immediately, verified in a genuinely fresh tab.

- Added Silent Failure Hotspot #24 to SKILL.md.
- Added a warning to API_REFERENCE.md's `objectscaling` option description and to the
  `normalSizeScale` vs `normalsizevalue` vs `scale` comparison table: only enable
  `objectscaling`/`normalSizeScale` when a theme has a real per-item size value driving it: skip
  both for a fixed-size `CATEGORICAL` theme.

## 2026-09-03 — Native legend title/snippet/description pattern; 8 gotchas from a session audit; size/structure trim pass

While building a series of real-data maps, a hand-rolled floating `<div>` used for map
title/subtitle/description text kept losing its content on every legend redraw (clicking a
legend swatch to mark/unmark a class, zoom, pan all rebuild the legend DOM from scratch, wiping
out anything injected into it via one-shot JS after load). Traced through the engine source
(`ixmaps.newTheme` in `htmlgui.js`, and `ui/js/tools/legend.js`) and found the legend renderer
already reads `styleObj.snippet`/`styleObj.description` — populated from `.meta({snippet,
description})`, since every `meta` key is merged straight into the theme's internal style
object — fresh on every rebuild, rendering them as an `<h4>` right after the title and a `<div>`
after the auto color-swatch rows respectively. Using the native fields instead of a custom
overlay means the content just persists, with no reinjection code needed.

- Documented the pattern in SKILL.md § Map title, subtitle & description and API_REFERENCE.md
  § Legend Title, Snippet & Description, including the `.legend(title)` trap: calling it on the
  map builder (instead of `.title()` on the layer) replaces the whole legend body and destroys
  the auto-generated CATEGORICAL color-swatch legend — confirmed by inspecting the DOM it
  produces. Fixed two stale `.legend("...")` examples in API_REFERENCE.md's "Complete API Flow"
  that predated this finding and would have hit the same trap.
- Audited every past-session memory file against the skill for undocumented ixMaps engine
  gotchas and added 8 that were missing: VECTOR/BEZIER hover priority follows layer definition
  order (not z-order); `worksilent`/`loadsilent` (engine-level loading UI) vs `NOLEGEND`/
  `NOINFO` (per-layer splash text) are different mechanisms; `setThemeTimeFrame` shares one
  debounce timer across all themes pre-v1.0.24, so a multi-theme slider must call it with
  `szId=null`; chained `htmlgui_onDrawTheme` wraps execute newest-first; `getFacets` is always
  viewport-scoped even when scope is omitted, and silently returns empty for an AGGREGATE/
  RELOCATE grid layer with nothing currently in view; `mappage.html` wipes the map div's
  children ~2-3s into init, so a custom loading overlay must attach to `document.body`; `scale`
  can live on a separate label-overlay theme from `valuescale` on the primary theme; Python
  f-string HTML generation needs 4 braces in source for a 2-brace mustache tag in output.
- Also added a fourth option (manual lat/lon jitter) to § Chart Shapes, and Four Ways to Handle
  Shared Positions, for a small known cluster of real coincident points where `GROUP`+`MULTIPLE`
  would spread items into an arbitrary pattern unrelated to their true position.
- Trim pass: SKILL.md had grown steadily since the last real sync (2026-08-05) and was
  duplicating depth already covered in API_REFERENCE.md in two places (the Chart Shapes
  mechanism, and the legend-persistence mechanism above) — condensed both to a decision
  table/code example plus a pointer, moving the full explanations into API_REFERENCE.md so the
  file loaded on every skill invocation carries less redundant weight.

## 2026-08-30 — `colorfield` is silently broken on BUBBLE; documented the working size+color+value pattern

While colorizing a BUBBLE theme's circles by one field (seismic acceleration class) while
sizing them by another (population), `style.colorfield` — the documented pattern for
CHOROPLETH/VECTOR/DOT categorical coloring — produced every bubble in one flat color
(`colorScheme[0]`), no error. Traced to engine source (`maptheme.js`): BUBBLE's draw path
recomputes color fresh from the chart value (`nClass = nValue - 1`) and never reads the
correctly-resolved `itemA[a].szColor`/`.nClass` that `colorfield` populates — a genuine BUBBLE-
only engine bug, not a config mistake. The legend can even render correctly (it uses a
different, correct code path) while the map itself shows one color, which made this easy to
misdiagnose as a legend-vs-map inconsistency rather than a broken binding.

The working path was already half-documented in SKILL.md § Special Patterns ("CATEGORICAL +
bubble size from a numeric field": `binding.value` = category, `binding.size` = radius) but
stopped short of the display-value problem that pattern creates: with `value` spent on the
category, the on-bubble label and tooltip (`{{theme.item.data}}`) have nothing real to show.
Found the fix in engine source too — `style.valuefield` set to the same field name as
`binding.size` triggers a dedicated branch that substitutes the size value for display.
Also found `|SUM` changes what legend rows aggregate (sum across a class vs. a per-class
mean/representative value) — needed for a legend that shows "total population per class"
rather than a single sample value.

- Added Silent Failure Hotspot #22 to SKILL.md: `colorfield` on BUBBLE, with the fix (use
  `binding.value` for BUBBLE, or switch to `CHART|SYMBOL|...|symbols:"circle"` — pixel-identical
  to a bubble — if `colorfield` semantics are genuinely needed).
- Extended the existing "CATEGORICAL + bubble size" quick-ref pattern in SKILL.md with a
  second example showing `valuefield` + `|SUM`, and a cross-reference to the hotspot.
- Added a full worked writeup (broken vs. working code, why each piece is needed) to
  API_REFERENCE.md § Color Schemes, right after the existing categorical color-binding
  section it builds on.

## 2026-07-18 — Corrected colorscheme gradient docs: 3-color sweep, not a bug

Initially misdiagnosed `colorscheme: ["N", c1, c2, c3, c4, c5]` (5 explicit anchor colors after
the leading count) as a broken/unreliable ixMaps feature, after testing it against a red→green
choropleth and seeing it only interpolate between the first two colors. Studying the actual
`colorscheme.js` source and the official docs (`colors_classification.qmd`) showed this was a
misuse, not a bug: the leading-count gradient form caps at **3** anchor colors (start, middle,
end) — extra hex strings past the 3rd are parsed as shape-tuning keywords, not more anchors.

- Corrected API_REFERENCE.md § Color Properties: the old text labeled a 3-explicit-color array
  (no leading count) as "Gradient", which is wrong — that's the multi-stop palette form (1:1
  mapping, no interpolation). Added the actual 3-color sweep form (`["N", colorA, colorB,
  colorC]` — explicit middle color) with a worked red→yellow→green example.
- Added the same clarification to SKILL.md § Key Style Properties.
- Filed the same gap against the official docs (`gjrichter/docs`, `ixmaps/colors_classification.qmd`)
  — the 2-color gradient section there never documented the 3rd/4th array slots either.

## 2026-07-17 — `highlightThemeItems`/`clearHighlight`, and z-index for custom panels

Documented two findings from building an Italy regions choropleth with a legend-hover-highlights-
map interaction (mirroring a Leaflet/MapLibre `feature-state` hover):

- **`ixmaps.highlightThemeItems(themeName, itemId)` / `ixmaps.clearHighlight()`** — a native
  highlight API, previously undocumented anywhere in this skill, found by inspecting `htmlgui.js`
  directly. Added a new § Highlighting a single item to RUNTIME_CONTROLS.md and a quick-ref line
  to SKILL.md § Runtime Controls. The gotcha: `itemId` must be the full SVG group id
  `"<layerName>::<lookupValue>"`, not the bare lookup value — the bare value silently no-ops.
- **Custom HTML panels need `z-index: 1000`+** — ixMaps' own Leaflet panes top out around
  `z-index: 700`; a custom legend/info panel left at a low z-index (e.g. the common default `10`)
  renders underneath the map instead of on top of it. `#tooltip` is `10000` and `#contextmenu` is
  `99999`, so `1000`–`2000` is the safe range. Added alongside the existing `tools:false` note in
  § Map Init Pattern, since both concern a custom panel coexisting with the map.

## 2026-07-17 — `|SILENT` on a FEATURE base silently kills overlay tooltips

Promoted Silent Failure Hotspot #10 to a top-level critical rule (16a): `FEATURE|SILENT` on a
base layer suppresses tooltips for any CHOROPLETH/CHART overlay reusing its geometry, since the
overlay has no hover of its own — it relies on the base theme. This was easy to miss because it
was documented only in the hotspot table; an agent following the skill still produced a
choropleth with dead tooltips by copying `FEATURE|SILENT` out of habit. Also fixed the
"Swappable themes" example in § Multi-Layer Join Pattern, which used `FEATURE|SILENT` as its base
despite its own swappable overlays carrying tooltips — a contradiction within the skill itself.

## 2026-07-11 — data.js: `.load()`/`.merge()` aliases, Data.Merger, remote-parquet bbox

Synced DATA_JS_GUIDE.md and API_REFERENCE.md with three data.js changes (bumped documented
version 1.62 → 1.63):

- `Data.Broker` (`Data.provider()`) gained a `.load(callback)` alias for `.realize(callback)` —
  matches `Data.feed(...).load(...)`'s naming. Updated all `Data.provider()` code examples to use
  it; `.realize()` still works and is noted as the older name.
- `Data.Merger` (`Data.merger()`) similarly gained a `.merge(callback)` alias for `.realize()`.
  **`Data.Merger` itself was previously undocumented in this skill** — added a full `## Data.Merger`
  section (constructor, `addSource(table, {lookup, columns, label})`, `setOutputColumns()`,
  `merge()`, `error()`) plus a namespace-level `Data.merger()` entry, so an agent joining two
  already-loaded tables by a shared key knows this exists instead of hand-rolling a lookup.
- **Remote parquet by bounding box was entirely undocumented** — data.js's `parquet` loader now
  supports `bbox`/`columns`/`crs`/`proj4`/`maxRows` options: with `bbox` set, it queries a remote
  GeoParquet URL directly via DuckDB WASM's `httpfs` extension (genuine HTTP range reads) instead
  of downloading the whole file, with automatic CRS detection/reprojection (built-in proj4 defs for
  EPSG 3035/3857/2154/25832/25833/32632/32633) and a 2GB fallback gate if `httpfs` fails to load.
  Added a full "Remote parquet by bounding box" subsection to DATA_JS_GUIDE.md, linking to the
  new full guide at gjrichter.github.io/docs/data.js/docs/remote_parquet_bbox.html.

## 2026-07-10 — `tools: false` needed alongside a custom top-left panel

Documented (SKILL.md § Map Init Pattern) that a custom HTML overlay (e.g. a legend/layer-picker
panel) placed in the map's top-left corner needs `tools: false` in the map options — otherwise
ixMaps creates its own UI overlay in that same corner, colliding with the custom panel. Noted
this is unrelated to the "tools" link in the bottom `.map-footer` chrome, which is unaffected by
this option (found while building the Copernicus WMS coexisting-layers map, which uses a custom
top-left legend).

## 2026-07-10 — WMS layers are swappable via the standard meta.name pattern

Confirmed via a live 4-layer Copernicus/EEA showcase (Urban Atlas, Riparian Zones, Corine Land
Cover, Imperviousness Density switched by button clicks over Milano) that the `WMS|IMAGE` theme
type swaps cleanly using the same **stable `meta.name` → auto-replace** pattern already documented
for CHOROPLETH/CHART themes (§ Multi-Layer Join Pattern · B) — no `removeTheme` call needed, no
stacking/ghosting between layers. Added a short example to SKILL.md § WMS / External Raster
Overlays.

## 2026-07-10 — WMS/raster overlay theme documented + pixel-size gotcha

Documented (SKILL.md § WMS / External Raster Overlays) the native `WMS|IMAGE` theme type for
dropping server-rendered raster layers (Copernicus/EEA Urban Atlas, Riparian Zones, etc.) on the
map via `ixmaps.layer(name).type("WMS|IMAGE|NOLEGEND").data({server: url}).style({opacity, layerupper})`.

- The theme speaks **Esri ArcGIS REST `MapServer/export`** conventions
  (`?f=image&transparent=true&bbox=...&bboxSR=4326&size=W,H`), not literal OGC WMS `GetMap` — point
  `server` at the ArcGIS REST `export`/`exportImage` endpoint, not a `WMSServer`/`GetCapabilities` URL.
- `layerupper`/`layerlower` style props give native scale-gating (e.g. `"1:750000"`) — no custom
  zoom-threshold JS needed.
- **Critical gotcha found via live testing:** `width`/`height` in `ixmaps.Map()`/`ixmaps.embed()`
  options must be explicit pixel strings (`window.innerWidth + "px"`) — `"100%"` silently breaks the
  theme's internal SVG scale math, shrinking the raster `<image>` to a few invisible SVG-units even
  though the underlying HTTP request succeeds. Confirmed this is identical across the modern
  `ixmaps.Map()` loader and the classic `ixmaps.embed()` + `htmlgui_flat.js` path — a sizing-string
  issue, not an old-vs-new-API issue.
- Also noted: small `width`/`x`/`y` values on the theme's `<image>` element (e.g. `width:1.3`) are
  normal internal SVG user-coordinates scaled by the outer viewBox, not a sign of breakage — verify
  visibility with a screenshot instead of the raw attribute value.

## 2026-06-23 — Sparkline-in-CHOROPLETH-tooltip mechanism

Documented (SKILL.md § Tooltip Mustache Reference) how `{{theme.item.chart}}` on a CHOROPLETH
renders a **sibling CHART/PLOT theme** rather than the hovered theme's own chart — the native way
to show a per-feature time-series sparkline *in the tooltip* while keeping it *off the map*.

- Sibling match requires: same base layer name (`szThemes`), a `CHART` flag, **and** the chart
  theme's `title` binding equal to the choropleth's geo-key value (CHART|PLOT items are keyed by
  centroid coords, so ixMaps falls back to `szTitle == geoValue`). Binding `title` to the human
  name instead of the join code silently degrades the tooltip to the class-distribution histogram.
- Hide the curve on the map but keep it in the tooltip via `chartupper`/`boxupper`/`gridupper`
  scale thresholds; add `valuescale: "0"` to drop per-point value labels for a clean line.
- Reference: `flat_multi/.../pages/ACLED/political_violence.html`.

## Version 2.0 - Complete Overhaul (2026-02-07)

### 🚨 Critical Fixes

#### template.html - Fixed Blocking Issues

**Before:** Template was missing critical required options that caused maps to malfunction.

**After:** All required options now included:

1. **Added `mode: "info"`** (Line 72)
   - Enables tooltips on mouseover
   - Without this, hover tooltips don't work
   - Impact: HIGH - Tooltips are expected feature

2. **Added `normalSizeScale`** (Line 76)
   - Required when using `objectscaling: "dynamic"`
   - Missing this causes errors or incorrect rendering
   - Impact: CRITICAL - Breaks maps with scaling

3. **Added `flushChartDraw`** (Line 78)
   - Controls animation speed
   - Default value (1000000) = instant rendering
   - Without this, large datasets render slowly
   - Impact: MEDIUM - Performance issue

4. **Added `.legend()` method** (Line 84)
   - Allows custom legend titles
   - Common requirement for professional maps
   - Impact: MEDIUM - Feature gap

5. **Added error handling** (Lines 70, 119-128)
   - try/catch wrapper around map creation
   - User-friendly error messages
   - Console logging for debugging
   - Impact: MEDIUM - Better UX

6. **Added loading indicator** (Lines 62-64, 116-118)
   - Shows "Loading map..." during initialization
   - Hidden after 1 second or on error
   - Impact: LOW - UX improvement

### 📚 Documentation Improvements

#### SKILL.md - 48% Size Reduction (631 → 326 lines)

**Changes made:**

1. **Removed redundancy**
   - Consolidated repeated critical rules
   - Combined similar sections
   - Removed duplicate examples
   - Moved detailed examples to EXAMPLES.md

2. **Better organization**
   - Added "Critical Rules" section at top (most important first)
   - Added decision tree for choosing visualization types
   - Grouped related content
   - Created clear hierarchy

3. **Improved readability**
   - Shorter sections
   - More headings
   - Better formatting
   - Removed verbosity

4. **Added quick reference**
   - Common patterns section
   - Default values list
   - Template selection guide

**Impact:** Claude can process skill instructions faster and more accurately.

#### EXAMPLES.md - New File (18 Examples at the time; 23 today)

Extracted all examples from SKILL.md into dedicated file:

1. Point Data Examples (4)
   - Simple dots
   - Sized bubbles
   - Categorical dots
   - Pie charts

2. GeoJSON Examples (4)
   - Simple features
   - Numeric choropleth
   - Categorical choropleth
   - Custom tooltips

3. TopoJSON Examples (2)
   - Simple features
   - Categorical coloring

4. Aggregation Examples (2)
   - Point density
   - Hexagonal grid

5. Multi-Layer Examples (2)
   - Boundaries + points
   - Multiple point layers

6. Custom Styling Examples (3)
   - Color gradients
   - Dark theme
   - Minimal white background

7. Complete HTML Example (1)
   - Full working template

**Impact:** Easy to find and copy working code examples.

#### API_REFERENCE.md - New File (Complete API Docs)

Comprehensive reference covering:

1. Map Constructor
   - Parameters
   - Valid map types
   - Mode options

2. Map Methods
   - .options()
   - .view()
   - .legend()
   - .layer()

3. Layer Methods
   - All 8 methods documented
   - Correct order specified
   - Required vs optional marked

4. Data Configuration
   - Inline data format
   - External sources
   - All supported types

5. Binding Configuration
   - Point data patterns
   - GeoJSON patterns
   - All variations covered

6. Style Properties
   - All valid properties listed
   - Invalid properties marked with ❌
   - Examples for each

7. Visualization Types
   - Complete type reference
   - When to use each
   - Required bindings

8. Color Schemes
   - Static schemes
   - Dynamic schemes
   - Available palettes

9. Meta Configuration
   - Tooltip templates
   - Field placeholders
   - Custom HTML

10. Quick Reference Card
    - Essential rules
    - Method chain order
    - Quick syntax patterns

**Impact:** Complete reference for correct API usage.

#### TROUBLESHOOTING.md - New File (Problem Solving)

Common issues organized by category:

1. Map Not Displaying
   - Blank page issues
   - Gray tiles
   - Common errors

2. Data Not Showing
   - Most common: missing `showdata: "true"`
   - Missing binding
   - Invalid coordinates
   - Data outside view

3. Tooltips Not Working
   - Missing `mode: "info"`
   - Missing `.meta()`
   - Invalid field names

4. Performance Issues
   - Slow loading solutions
   - Browser freezing
   - Optimization tips

5. Styling Issues
   - Colors not applying
   - Symbol sizing
   - Missing normalSizeScale

6. GeoJSON Issues
   - Wrong visualization type
   - Property references
   - Format validation

7. Coordinate Problems
   - Swapped lat/lon
   - Wrong projection
   - String vs numeric

8. Browser Issues
   - Cross-browser compatibility
   - CORS errors
   - Local file access

**Plus:**
- Debugging checklist
- Common error messages explained
- Best practices to avoid issues

**Impact:** Faster problem resolution, fewer errors.

#### README.md - New File (Directory Guide)

Overview document covering:

1. What the skill does
2. Quick start examples
3. File descriptions
4. Improvements summary
5. Usage guide
6. Key features
7. Critical rules
8. File structure
9. Version history

**Impact:** Easy onboarding and reference.

### 🎨 New Templates

#### template-flexible.html

**Purpose:** Advanced template with maximum flexibility

**Features:**
- Configuration object approach
- Conditional logic for optional features
- Better error handling with error div
- Loading state management
- Supports all map types
- Cleaner code structure

**Use when:** Need maximum control or complex configurations

#### template-points.html

**Purpose:** Optimized for CSV/JSON point data

**Features:**
- Streamlined for point visualizations
- All point-specific options
- Simplified structure
- Inline data support

**Use when:** Displaying points with lat/lon coordinates

#### template-geojson.html

**Purpose:** Optimized for GeoJSON/TopoJSON

**Features:**
- Geometry-focused configuration
- Choropleth map optimized
- External file loading
- Polygon styling options

**Use when:** Displaying polygons, regions, or features

#### template-multi-layer.html

**Purpose:** Multiple data layers on one map

**Features:**
- Multiple layer support
- Layer toggle controls
- Control panel UI
- Layer visibility functions

**Use when:** Combining different data sources on one map

### 📊 Comparison

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| SKILL.md lines | 631 | 326 | -48% |
| Template files | 1 | 5 | +4 |
| Documentation files | 0 | 4 | +4 |
| Critical issues | 4 | 0 | Fixed |
| Examples in SKILL.md | 8 | 0 | Moved |
| Examples in EXAMPLES.md | 0 | 18 | Created |
| API docs | Scattered | Complete | Organized |
| Troubleshooting | None | 8 sections | Created |

### 🎯 Impact Summary

**For Claude:**
- Faster skill processing (smaller SKILL.md)
- Clearer instructions (better organization)
- Fewer errors (critical rules prominent)
- Better examples (dedicated file)
- Complete reference (API_REFERENCE.md)

**For Users:**
- Maps work correctly (critical fixes)
- Better tooltips (mode: "info" added)
- Faster rendering (flushChartDraw added)
- More options (new templates)
- Easier troubleshooting (TROUBLESHOOTING.md)

**For Developers:**
- Better documentation (4 new docs)
- Working examples (18 examples at the time of the v2.0 overhaul; 23 today)
- Complete API reference
- Clear file structure
- Easy to contribute

### 📁 Files Added

```
New files:
✅ EXAMPLES.md (17KB)
✅ API_REFERENCE.md (20KB)
✅ TROUBLESHOOTING.md (12KB)
✅ README.md (6.4KB)
✅ CHANGELOG.md (this file)
✅ template-flexible.html (5.1KB)
✅ template-points.html (2.4KB)
✅ template-geojson.html (2.4KB)
✅ template-multi-layer.html (2.5KB)

Modified files:
📝 SKILL.md (24KB → 9.4KB)
📝 template.html (2.5KB → 4.0KB)

Backup files:
💾 SKILL_OLD_BACKUP.md (24KB)
```

### 🔍 Testing Checklist

All improvements tested and validated:

- [x] template.html includes all required options
- [x] SKILL.md is concise and well-organized
- [x] EXAMPLES.md has working code examples
- [x] API_REFERENCE.md is complete and accurate
- [x] TROUBLESHOOTING.md covers common issues
- [x] README.md provides good overview
- [x] All new templates are functional
- [x] File structure is clean and organized
- [x] Old SKILL.md backed up

### 🚀 Future Improvements

Potential enhancements for future versions:

1. Add more color palette examples
2. Create wizard-style template selector
3. Add data validation helpers
4. Include performance profiling tips
5. Add internationalization examples
6. Create video tutorials/GIFs
7. Add unit tests for templates
8. Create interactive documentation

---

## Version 1.0 - Initial Release

- Basic ixMaps skill functionality
- Single template.html file
- Large SKILL.md (631 lines)
- No separate documentation
- Missing critical options
- No error handling
- No examples file

---

**Changelog maintained by:** Claude Sonnet 4.5
**Last updated:** 2026-07-18
