# ixMaps Troubleshooting Guide

Solutions to common issues when creating ixMaps visualizations.

> **Diagnosing an existing map?** Every entry here describes something that actually **fails** —
> renders nothing, or does the opposite of what was intended. A map that merely uses a different
> accepted form than this skill teaches (`.view([lat,lng], zoom)`, `gridwidth:"5px"`, a bare
> `colorscheme:"#hex"`, a global `ixmaps.layer(…).define()` that *is* attached elsewhere) is not
> broken — see SKILL.md § Two Modes. Confirm a symptom is real before "fixing" style.

## Table of Contents

1. [Silent Failure Hotspots (full table)](#silent-failure-hotspots-full-table)
2. [Scale-Dependent Visibility](#scale-dependent-visibility)
3. [Map Not Displaying](#map-not-displaying)
4. [Data Not Showing](#data-not-showing)
5. [Tooltips Not Working](#tooltips-not-working)
6. [Performance Issues](#performance-issues)
7. [Styling Issues](#styling-issues)
8. [GeoJSON Issues](#geojson-issues)
9. [Type Modifier Issues](#type-modifier-issues)
10. [Coordinate Problems](#coordinate-problems)
11. [Browser Issues](#browser-issues)
12. [Reserved HTML Element IDs](#reserved-html-element-ids)
13. [Debugging Checklist](#debugging-checklist)
14. [Getting Help](#getting-help)
15. [Common Error Messages](#common-error-messages)
16. [Data Hosting Issues](#data-hosting-issues)
17. [Best Practices to Avoid Issues](#best-practices-to-avoid-issues)
18. [Runtime API Issues (Filters & Layer Toggles)](#runtime-api-issues-filters--layer-toggles)

---

## Silent Failure Hotspots (full table)

The short list is in SKILL.md; the numbers are the same. These produce **no error, no warning, no console message** — the map just silently renders wrong. Check these first when something looks broken.

| # | What you did | What happens | Fix |
|---|---|---|---|
| 1 | Omitted `showdata: "true"` | Layer loads, data processes, nothing renders — completely invisible | Add `showdata: "true"` to every `.style()` |
| 1a | Omitted `showdata: "true"` on an AGGREGATE layer that already has a `datafields` + `tooltip: "{{theme.item.data}}"` | The chart itself (`{{theme.item.chart}}`) still draws fine — bubbles/squares appear normally, so it doesn't look broken. Only the `{{theme.item.data}}` listing is silently empty | `showdata` gates the whole data-display phase, not just initial rendering — required even when the chart is already visibly working |
| 2 | Used different layer name for overlay vs FEATURE base | Overlay renders nothing; no error | Overlay name must exactly match the FEATURE base name |
| 3 | Omitted the `ixmaps.Map()` assignment (`var myMap = …`) | Map may partially init; further calls fail or do nothing | Always capture the instance in a variable named `myMap` (never `map`). Use `var`/outer scope if it's reassigned in `buildMap()` or shared across functions; `const` is fine for a single self-contained block |
| 4 | Omitted `name` in `.meta()` | `changeThemeStyle` / `hideTheme` / `showTheme` silently no-op | Add `name: "themeName"` to every `.meta()` you'll reference at runtime |
| 4a | Passed the **layer name** (`myMap.layer("citta")`) to `changeThemeStyle`/`hideTheme`/`showTheme`/`removeTheme` instead of the **theme name** (`.meta({name:...})`) — easy when the two strings differ, since every other call in the same chain (`.binding()`, `.title()`, etc.) legitimately uses the layer name | Silent no-op, same as omitting `meta.name` entirely — no error, the style slider/toggle just does nothing | These are two different identifier slots even though both read as "the name": layer name = geometry/data slot (FEATURE+overlay matching); theme name = runtime-mutation target. When they're set to different strings (not merely omitted), double-check which one you're passing — don't reach for whichever string is most recently typed in the chain |
| 5 | Called `changeThemeStyle` via `ixmaps.map()` or fluent chain | Returns `{szMap: null}`; no update | Use `myMap.then(api => api.changeThemeStyle(...))` |
| 6 | Missing `.binding()` | Layer skipped entirely | `.binding()` with `geo` + `value` is required on every layer |
| 7 | Missing `.define()` | Layer never registered | `.define()` must close every layer chain |
| 8 | `objectscaling: "dynamic"` without `normalSizeScale` | All symbols invisible or wildly oversized | Add `normalSizeScale: "8000000"` (match to zoom level) |
| 9 | *(same as #2)* | | |
| 10 | `FEATURE\|SILENT` on base + overlay needs tooltips | Overlay renders but tooltip never fires | Drop `\|SILENT` from any base that has overlays needing hover |
| 11 | `values:` for CATEGORICAL contains numbers | Categories silently unmatched; no color applied | Cast all `values:` entries to strings: `["1","2","3"]` |
| 12 | `fillopacity: 0` to hide a fill | Silently coerced to `1` (fully opaque) — fill shows at full strength, the opposite of intended | Use `colorscheme: ["none"]` (array) to hide a fill; never `fillopacity: 0` |
| 13 | Redefining an overlay under a **new** `meta.name` without `removeTheme(prev)` | Old theme stays — themes stack | Reuse the **same** `meta.name` (auto-replaces) **or** call `api.removeTheme(prev)` before `.define()` |
| 14 | Geometry branch mismatch (main=2026 codes vs data=2024) | Some regions silently unjoined (Sardinia etc.) | Pin geometry to commit `0153a0e` for 2024-compatible ISTAT codes |
| 15 | Used `geometry:{type:"Sphere"}` on a non-Orthographic projection | Nothing renders; no error, theme reports done | `Sphere` is Orthographic-only — use the dense-polygon world-bounding-box technique for other projections |
| 16 | Used `geometry:{type:"Sphere"}` against an ixmaps-flat build without native Sphere support | Nothing renders; no error, theme reports done | Confirm the loaded engine build/version includes the fix (added 2026-07-03) before assuming a config mistake |
| 17 | Called global `ixmaps.layer(name)....define()` and never passed the result to `myMap.layer(theme)` | Data loads, theme registers, legend can even populate with the correct value range — but zero elements render (0 `<circle>`/`<path>` in the map SVG) | Use `myMap.layer(name)....define()` inline on the captured instance, **or** if using define-then-add, follow it with `myMap.layer(theme)` / `myMap.layer(theme, "direct")` — see Rule 1a |
| 18 | Used `Data.merger()` without `label:` in `addSource`, then bound to the original column names | **Every** merged column is renamed `"<name>.<sourceIndex + 1>"` — including the first source's (`livello.1`, `latitude.2`). The join succeeds, the row count is exactly right, no error is logged — and nothing renders, because `.binding()` points at columns that no longer exist | Pass `label` positionally matching `columns` (`label` identical to `columns` keeps the names). A correct row count proves nothing here — check `mergedTable.columnNames()`. See DATA_JS_GUIDE.md § Data.Merger |
| 19 | Used `table.select('WHERE "col" >= "…"')` (or `<=`/`>`/`<`/`BETWEEN`) on a date or other non-purely-numeric string column | Both sides of the comparison are coerced through `Number()`; a value like `"2026-08-04"` becomes `NaN` on the query side (and is truncated to `2026` on the row side), so the comparison is always false. `select()` returns an empty table — no error, no warning | Never use `>`,`<`,`>=`,`<=`,`BETWEEN` in `select()` on non-numeric strings (dates included). Use `.getArray()` + `.columnNames()` and filter with plain JS string comparison instead — correct for `YYYY-MM-DD` since lexicographic order matches chronological order. `=` and `<>` are unaffected and safe for any string. See DATA_JS_GUIDE.md § `select(szSelection)` |
| 20 | Added `AGGREGATE\|COUNT` to a `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` theme, reasoning that `MULTIGRID` needs `AGGREGATE` (a comment inside the engine's aggregation code mentions both together) | `COUNT` (or `SUM`) selects the merge-into-one-item path shared with `PIE`/`SEQUENCE`/`BAR` — it collapses all N same-position records into a single item holding a value array. `MULTIGRID`'s draw-time position-spreading then has only 1 item to place, not N — theme reports done, one item renders instead of the N-item grid you were expecting, no error | `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` need **no** `AGGREGATE` at all — their position-spreading runs in the draw loop on whatever items already exist (one per record, by default), independent of `AGGREGATE`. See SKILL.md § Chart Shapes |
| 21 | Assumed `GROUP` merges values too, since it enters the same engine function (`aggregateValues()`) as `AGGREGATE` and the function name itself says "aggregate" | It doesn't — `GROUP` explicitly skips the merge branch. Item count stays N (nothing collapses), only position (snap) and order (sort by value, `UP`/`DOWN`) change. Code that then reads a merged multi-value array (e.g. expects `CATEGORICAL` slices) finds N separate single-value items instead — chart renders, but not the shape expected, no error | `GROUP` and `AGGREGATE` gate the *same* decision in opposite directions — only one of them ever applies. If you need merged category counts, use `AGGREGATE`; if you need N individual items snapped/sorted for `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` to then spread, use `GROUP`. See SKILL.md § Chart Shapes |
| 22 | Used `colorfield` (style) on a `CHART\|BUBBLE` theme to color bubbles by a field different from the one driving size/value (the pattern documented for CHOROPLETH/VECTOR/DOT categorical coloring) | Every bubble renders in **one single color** — `colorScheme[0]` — regardless of the per-item class, which IS computed correctly (`itemA[a].nClass`/`.szColor` resolve right) but the BUBBLE draw path never reads them: it recomputes color fresh from the chart *value* (`nClass = nValue − 1`), ignoring `colorfield` entirely. No error, no warning — the legend can even show the right classes while every bubble on the map is identical | `colorfield` genuinely doesn't work on BUBBLE. Use the **category field as `binding.value` directly** instead (§ Special Patterns "CATEGORICAL + bubble size from a numeric field" — this is the engine's own supported path for BUBBLE categorical color, decoupled size via `binding.size`). If you truly need `colorfield` semantics (color field ≠ value field) keep the chart as `CHART\|SYMBOL` instead of `BUBBLE` (`symbols:"circle"` looks identical) — SYMBOL's draw path does read the resolved per-item color |
| 23 | Assumed hover/tooltip priority among overlapping `CHART` themes on the same or nearby geometry follows visual z-order (later `.layer()` call = drawn on top = wins hover) | It follows **definition order** instead — the theme defined **earlier** in the `.layer(...)` chain wins hover, even when a later-defined theme is visually on top. A `VECTOR`/`BEZIER` line theme also has a mouse hit-area noticeably wider than its rendered stroke, so an early-defined flow/line theme can silently steal hover from nearby `BUBBLE`/`CHOROPLETH` points that only *look* unrelated. No error — the wrong theme's tooltip just shows | Reorder `.layer(...)` calls: put the theme you want hover/tooltip priority for **earliest**, and push wide-hit-area `VECTOR`/`BEZIER` line themes as **late** as possible in the chain. If a tooltip shows the "wrong" theme's content, suspect layer *order* before debugging tooltip HTML/CSS |
| 24 | Set `objectscaling: "dynamic"` + a very large `normalSizeScale` (e.g. `"150000000"`, for a world/zoom-1 view) on a `CHART\|BUBBLE\|CATEGORICAL` theme that has **no per-item size binding** (every bubble meant to render at the same fixed size via `style.scale` alone) | Some — not all — category classes silently collapse: their SVG group keeps an identity transform (`matrix(1 0 0 1 0 0)`) and an unscaled raw radius (e.g. `r="100"`), so those items render at zero effective size at the SVG origin instead of at their real position. Confirmed reproducible on a genuine hard reload (not a stale-tab artifact) with 2 of 3 classes affected and the third rendering correctly — the legend still shows correct per-class counts throughout, so it looks like a data problem rather than a draw one | `objectscaling: "dynamic"` has nothing to scale *from* when there's no `binding.size` value — drop `objectscaling`/`normalSizeScale` from `.options()` entirely for a theme where every bubble is meant to be the same fixed size (control size with `style.scale` alone). Only enable dynamic scaling when a real per-item size value exists to drive it. If a map's bubbles inexplicably work for some categories but not others with the legend counts still correct, suspect this before suspecting the data |
| 25 | Built a swappable `CHOROPLETH` overlay reusing a `FEATURE` base's geometry (same layer name, § Multi-Layer Join Pattern · B), binding the overlay with only `geo` + `value` (+ `title`) — no `id` — reasoning that the overlay supplies its own full geometry from the same source file, so no join key should be needed | Only a small, non-random fraction of records get classified/colored — confirmed 1,107 of 7,894 polygons (clustered by insertion order in the source file, e.g. all from the first province) — the rest silently keep the base layer's fallback fill color. `theme done` logs normally, no error, no warning | Give the overlay's `.binding()` an explicit `id` matching the base layer's own `id` field, even though the overlay isn't doing a separate-CSV lookup join: `.binding({ geo: "geometry", id: "PRO_COM", value: field, title: "NAME" })`. Confirmed empirically: without `id`, 6,787/7,894 stuck at the base fill; with it, 7,893/7,894 correctly classified. Add this `id` any time an overlay redefine on a shared layer name covers less than the full dataset with no visible cause |
| 26 | Set `mode: "info"` in `ixmaps.Map()` and got no hover tooltips (**older builds only**: on ixmaps-flat 1.0.43 tooltips work without any extra call, tested on bubbles, choropleths and Equal Earth) | Hover tooltips stay dead with no error, because `map.szMapToolType` is `""` and the hover handler returns early | Call `myMap.then(function(){ ixmaps.setMapTool("info"); })`. Harmless on current builds. Still **required** after a runtime projection switch, see Hotspot #33 |
| 27 | Redefined the **same** theme repeatedly from a control-driven redraw function (Year/Age/Sex-style dropdowns, § Animated/Timeseries Maps), with `.data({ url: DATA_URL, type: "csv" })` reloaded on every redraw and no `name`+`cache:"true"` | Every redraw re-runs the full fetch→parse pipeline (`Data.Broker.addSource` → `__doCSVImport` → `__processCSVData`) even though the URL never changed — confirmed via console timing: ~450ms per redraw for a real CSV, vs ~5-15ms once cached. No error, no warning — the map just redraws slower than it needs to, and reading `ixmaps.getThemeObj(name).objTheme.dbFields/dbRecords` synchronously right after that `.define()` (e.g. building a custom click/hover panel per Hotspot below) races the reload and can return stale/`null` data | Add `name: "someLabel", cache: "true"` to the repeatedly-reloaded `.data()` call so ixmaps reuses the already-parsed table across redraws instead of re-fetching — this applies to a single theme redefined many times over, not just multiple simultaneous themes sharing one load (API_REFERENCE.md's documented use case). Cleanest of all: fetch/parse the CSV **once** yourself and redefine with `obj: cachedData` instead of `url:` thereafter — the pattern SKILL.md's own swappable-theme example already uses. Either way, still hook `layerdraw`/`"theme done"` rather than assuming any given redraw is fast enough to read synchronously — see the custom-tooltip Hotspot below |
| 28 | Used a field of the **base geometry** (e.g. `{{NAME}}`) in the tooltip of a `CHOROPLETH` joined with `.binding({ lookup: ... })` | It renders **empty**, no error. The overlay's tooltip only sees the columns of its **own** `.data()` | Use a name column of the joined table: `{{csv_name_col}}`. If the table has none, add the name to it before `.data({obj:…})`. For a fully custom panel, read `ixmaps.getThemeObj(themeName).objTheme.dbFields` / `.dbRecords` and suppress the native tooltip with `tooltip: "{{}}"` (`tooltip: ""` does not fully disable it) |
| 29 | Attached a custom `mousemove` listener via delegation on the map container (e.g. `document.getElementById("map").addEventListener("mousemove", handler)`, the same delegation pattern that works for `click`) to build a custom hover tooltip | The listener never fires. ixmaps attaches its own mousemove/mouseover handlers directly on the SVG item groups for its native hover-highlight system, and those call `stopPropagation()` — a normal bubble-phase listener on the container never receives the event. Click delegation is unaffected (ixmaps doesn't stop that one) — only mousemove/hover | Register the listener on the **capture phase** instead: `addEventListener("mousemove", handler, true)` (3rd argument `true`, or `{capture:true}`). Capture fires top-down before ixmaps' bubble-phase `stopPropagation()` can block it |
| 30 | Applied `name`+`cache:"true"` to every `.data()` call as a blanket habit (following Hotspot #27's fix), rather than scoping each `name` to one specific data source — e.g. reused a generic label like `"data"` across two `.data()` calls that actually load different URLs, or the same URL filtered/queried differently upstream | The **second** theme silently gets the **first** theme's already-cached data object instead of loading its own — `name` is a manually-chosen cache key, and ixmaps has no way to know the two calls were supposed to differ. No error, no warning, no mismatch in row count necessarily — the theme just renders with the wrong dataset behind it | `name`+`cache:"true"` is not a default to sprinkle everywhere — add it only where a `.data({url:...})` genuinely reloads the same source repeatedly (redraw/animated/swappable patterns, Hotspot #27), and give each distinct data source its own `name`. On a theme defined once and never redefined, it's inert boilerplate with no benefit either way |
| 31 | Tried to build a 2D/3D-globe toggle by calling `ixmaps.Map()` a second time for the new projection (a fresh div included) — reasoning that `mapProjection` being init-time-only just meant "re-run init" | The second call returns an empty stub object (`{}`, no `.view()`/`.layer()`) — `ixmaps.Map()` is a page-wide singleton, not scoped per div. Separately, the *correct* live-swap technique (`ixmaps.getProjectString()`/`setProjectJSON()`, § Switching projection at runtime) has its own gotcha: switching Orthographic → Equal Earth leaves the SVG transform permanently stuck off-screen (every path still in the DOM, `getZoom()`/`getCenter()` report correctly, nothing fixes it short of a reload) — no error either way, both fail silently into a blank or broken map | Never re-call `ixmaps.Map()` once a map exists on the page. Use the `getProjectString`/`setProjectJSON` swap instead — and for the one broken direction (3D → 2D), reload the page rather than continuing to fight the stuck transform. Full mechanism, code, and the reload workaround → § Switching projection at runtime |
| 32 | Wrote a `.filter()` with `OR` to select a set of values (e.g. `CNTR_ID == "NL" OR CNTR_ID == "CH" OR ...` to pick 6 countries out of a world dataset) — reasoning that the skill's own `.filter()` examples say "use AND/OR" | Only the **first** clause ever matches — confirmed in the engine source (`maps/svg/js/maptheme.js`): the filter tokenizer only continues past one clause if the next token is literally `"AND"`; anything else, including `"OR"`, breaks the loop and silently discards every remaining clause (source comment: `// only 'AND' combination (OR tdb)` — never implemented). `theme done` logs normally, no error — the theme just renders with 1 record selected instead of 6 | `OR` genuinely does not work in `.filter()` — only `AND` does (confirmed: a 6-clause `<>`/`AND` exclusion filter worked correctly). To select a *set* of values, filter the source data yourself in plain JS before it reaches ixmaps (fetch, `.filter()` the array/features, then `.data({obj: filtered, ...})`) rather than trying to express it as an ixmaps WHERE clause. See API_REFERENCE.md § `.filter(expression)` |
| 33 | Built a live projection toggle (`ixmaps.setProjectJSON()`, § Switching projection at runtime) on a map that already correctly called `ixmaps.setMapTool("info")` once at init (Hotspot #26), assuming that call would keep hover tooltips armed for the rest of the page's life | Hover tooltips work fine until the **first** projection switch, then go silently dead — `setProjectJSON` (via the theme redraw it triggers) resets `map.szMapToolType` back to `""`, the exact same gate as Hotspot #26. No error, no warning. Confirmed the obvious fix doesn't stick: calling `ixmaps.setMapTool("info")` synchronously right after `setProjectJSON()` is a no-op, because the async redraw the swap triggers overwrites the tool state again a moment later; calling the identical line from the console *after* the swap has visibly finished works immediately | Re-arm with a short delay placed **after** the `setProjectJSON`/theme-swap block, not inline with it: `setTimeout(function(){ try { ixmaps.setMapTool("info"); } catch(e){} }, 400);`. Needed on every runtime projection switch, in addition to the one-time init call from Hotspot #26 — the two are independent, both required |

---

## Scale-Dependent Visibility

**Gotcha: use `chartupper` / `chartlower`, NOT `clipupper` / `cliplower`**

The style properties for hiding a layer outside a scale range are:

```javascript
.style({
  chartupper: "1:5000",    // hide when zoomed OUT beyond 1:5000 (denominator > 5000)
  chartlower: "1:500",     // hide when zoomed IN beyond 1:500  (denominator < 500)
})
```

- `chartupper` — hides the layer when the map scale denominator is **larger** than the value (more zoomed out).
- `chartlower` — hides the layer when the map scale denominator is **smaller** than the value (more zoomed in).
- `clipupper` / `cliplower` are **not valid** style properties and will be silently ignored.

---

## Map Not Displaying

### Problem: Blank page or white screen

**Possible causes:**

1. **JavaScript error in code**
   - Open browser console (F12)
   - Check for red error messages
   - Common errors:
     - Syntax error in JavaScript
     - Missing commas or brackets
     - Typo in method names

2. **ixMaps library not loaded**
   ```html
   <!-- Make sure this is in <head> -->
   <script src="https://cdn.jsdelivr.net/gh/gjrichter/ixmaps-flat@1/ixmaps.js"></script>
   ```

3. **Map container has no height**
   ```css
   #map {
       width: 100%;
       height: 100vh;  /* REQUIRED - give map a height */
   }
   ```

4. **Invalid map type name**
   ```javascript
   // WRONG:
   mapType: "CartoDB Positron"

   // CORRECT (note spaces and dash):
   mapType: "CartoDB - Positron"
   ```

### Problem: Map loads but shows gray tiles

**Solution:** Check internet connection - base map tiles require network access.

---

## Data Not Showing

### Problem: Map displays but no data points/features visible

> **Why it fails silently:** ixMaps has a two-phase rendering model — it loads and processes data in the first phase, then decides what to *draw* in the second. `showdata: "true"` is the gate that opens the second phase. Without it, data is fully loaded and parsed but the draw phase never starts. No error is thrown because the load succeeded; the draw just never happened. Similarly, `.binding()` without `geo` means ixMaps has coordinates of `undefined` for every row, which it silently skips rather than erroring.

**Checklist:**

1. **Missing `showdata: "true"` in style** ⚠️ Most common issue
   ```javascript
   .style({
       colorscheme: ["#0066cc"],
       showdata: "true"  // REQUIRED - must be string "true"
   })
   ```

2. **Missing or incorrect `.binding()`**
   ```javascript
   // WRONG - missing binding:
   .data({ obj: data, type: "json" })
   .style({ ... })

   // CORRECT:
   .data({ obj: data, type: "json" })
   .binding({ geo: "lat|lon", title: "name" })  // REQUIRED
   .type("CHART|BUBBLE|SIZE|VALUES")
   .style({ ... })
   ```

3. **Invalid coordinates**
   - Latitude must be -90 to 90
   - Longitude must be -180 to 180
   - Check for swapped lat/lon
   - Check for null/undefined coordinates

4. **Data outside map view**
   - Zoom out to see if data appears
   - Check center/zoom settings match data location
   - Verify coordinate system (must be WGS84/EPSG:4326)

5. **Missing `.define()` at end of layer**
   ```javascript
   .title("Layer Title")
   .define()  // REQUIRED - don't forget this!
   ```

6. **Wrong visualization type for data**
   - Point data: Use `CHART|...` types
   - GeoJSON: Use `FEATURE` or `FEATURE|CHOROPLETH` types

### Problem: Legend populates with the correct value range, but nothing renders on the map

> **Why it fails silently:** the global `ixmaps.layer(name)....define()` form (not called on a captured map instance) only *builds* a theme — it loads the data, computes the value range, and can register the theme with the legend UI. But the actual SVG render group only gets mounted onto a specific map's Leaflet overlay pane when that theme is explicitly attached to a map instance. If the `.define()` call's return value is discarded and never passed anywhere, the theme is fully built and "looks done" (legend shows the right numbers) but is orphaned — nothing is ever drawn.

**Diagnostic signature:** legend shows a plausible value range, but `document.querySelector('#map svg').querySelectorAll('circle').length` (or `path`, depending on chart type) is `0`.

**Fix — two valid patterns:**
```javascript
// ✅ Inline — build and attach in one step (default; use this unless you have a reason not to)
myMap.layer("name").data({...}).binding({...}).type(...).style({...}).meta({...}).define();

// ✅ Define-then-add — only when you deliberately need a reusable/swappable theme object
var theme = ixmaps.layer("name").data({...}).binding({...}).type(...).style({...}).meta({...}).define();
myMap.layer(theme, "direct");   // <-- this is the attach step; skipping it is the bug

// ❌ Broken — global call, return value discarded, never attached to any map
ixmaps.layer("name").data({...}).binding({...}).type(...).style({...}).define();
```
See SKILL.md § CRITICAL RULES, Rule 1a.

### Problem: Some data shows, some doesn't

**Solutions:**

1. **Check for data validation issues**
   - Look for null/undefined values
   - Verify all required fields exist
   - Check for malformed coordinates

2. **Filter might be excluding data**
   - Remove `.filter()` temporarily to test

3. **Color scheme issue**
   - If using categorical, ensure enough colors
   - Try `colorscheme: ["100", "tableau"]` to auto-calculate

---

## Tooltips Not Working

### Problem: No tooltips appear on hover

> **Why it fails silently:** ixMaps only registers mouseover hit targets when constructed with `mode: "info"`. In `"pan"` mode (or when `mode` is omitted), no hit-detection layer is created at all — hover events are simply never wired. Adding `.meta({tooltip})` afterward has nothing to attach to. This is a constructor-time decision that can't be patched after the fact.

**Solutions:**

1. **Missing `mode: "info"` in Map constructor**
   ```javascript
   // WRONG:
   ixmaps.Map("map", {
       mapType: "VT_TONER_LITE"
   })

   // CORRECT:
   ixmaps.Map("map", {
       mapType: "VT_TONER_LITE",
       mode: "info"  // REQUIRED for tooltips
   })
   ```

2. **Missing `.meta()` method**
   ```javascript
   .meta({
       tooltip: "{{theme.item.chart}}{{theme.item.data}}"
   })
   ```

3. **Invalid field names in tooltip template**
   ```javascript
   // For GeoJSON, reference properties directly:
   // WRONG:
   tooltip: "{{properties.NAME}}"

   // CORRECT:
   tooltip: "{{NAME}}"
   ```

### Problem: Tooltips show "undefined" values

**Solution:** Field names don't match data

- Check exact field names (case-sensitive)
- For GeoJSON: use property names directly
- For point data: use exact field names from data object

### Problem: Tooltips missing on a CHOROPLETH/CHART overlay, but the base layer alone works fine

> **Why it fails silently:** `|SILENT` on a `FEATURE` base layer suppresses tooltips/legend/statistics for that theme — but any CHOROPLETH or CHART overlay sharing the same layer name has no hover of its own and relies entirely on the base for hit-detection. Add `|SILENT` to the base and every overlay reusing its geometry loses hover, with no error anywhere.

**Solution:** Default to plain `FEATURE` (no `|SILENT`) for a base layer whenever any overlay on it needs hover tooltips — which is the common case.

```javascript
// WRONG — kills tooltips for every overlay built on this base:
myMap.layer("provinces")
    .type("FEATURE|SILENT")
    .define();

// CORRECT:
myMap.layer("provinces")
    .type("FEATURE")
    .define();
```

Only use `|SILENT` on a base if you deliberately want the whole join (base + every overlay) to have no tooltip at all — e.g. a decorative graticule with no overlay. See SKILL.md Critical Rule 16a.

### Problem: Tooltip text is dark / unreadable on dark basemaps

ixmaps renders tooltips in a `#tooltip` element whose text color is inherited from the page. On dark basemaps (`CartoDB - Dark matter`, etc.) the inherited color is often dark, making text invisible.

**Fix:** Add this CSS rule:

```css
#tooltip { color: #e8eaf6 !important; }
#tooltip * { color: #e8eaf6 !important; }
```

Always include this rule when using dark basemaps (`CartoDB - Dark matter`, `CartoDB - Positron` in dark contexts, etc.).

---

## Performance Issues

### Problem: Map loads slowly or lags

**Solutions:**

1. **Disable animation for large datasets**
   ```javascript
   .options({
       flushChartDraw: 1000000  // Instant rendering
   })
   ```

2. **Use aggregation for many points**
   ```javascript
   // Instead of 10,000 individual points:

   // Use aggregation:
   .type("CHART|BUBBLE|SIZE|AGGREGATE")
   .style({ gridwidthpx: "5" })
   ```

3. **Simplify GeoJSON geometry**
   - Use TopoJSON (compressed format)
   - Simplify geometries before use (e.g., mapshaper.org)

4. **Reduce color stops in gradient**
   ```javascript
   // Instead of 20 colors:
   colorscheme: [...20 colors...]

   // Use fewer:
   colorscheme: ["#ffffcc", "#ffeda0", "#f03b20"]
   ```

5. **Use external URLs instead of inline data**
   ```javascript
   // Instead of embedding large dataset:
   .data({ obj: largeDataArray, type: "json" })

   // Use external URL:
   .data({ url: "data.json", type: "json" })
   ```

### Problem: Browser freezes when loading map

**Solution:** Data is too large

- Break into smaller datasets
- Use aggregation
- Simplify geometries
- Consider server-side tile generation for very large datasets

---

## Styling Issues

### Problem: Colors not applying

> **Why it fails silently:** `fillcolor` is not a valid ixMaps property — it's inherited naming from other mapping libraries. ixMaps uses `colorscheme` for fills and `linecolor` for borders. Passing `fillcolor` is silently ignored; ixMaps falls back to its default gray. (Note: `opacity` and `fillopacity` are **not** aliases — `fillopacity` fades only the fill, while `opacity` fades the whole SVG element including the stroke/border. Use `fillopacity` unless you intend the border to fade too.)

**Solutions:**

1. **Using wrong property name**
   ```javascript
   // WRONG:
   fillcolor: "#ff0000"

   // CORRECT:
   colorscheme: ["#ff0000"]
   ```

2. **Missing `showdata: "true"`**
   - See "Data Not Showing" section

3. **Invalid color format**
   ```javascript
   // WRONG:
   colorscheme: "#ff0000"  // String instead of array

   // CORRECT:
   colorscheme: ["#ff0000"]  // Array
   ```

4. **Categorical coloring needs dynamic scheme OR explicit parallel arrays**
   ```javascript
   // Auto-palette (ixMaps chooses colors):
   .binding({ value: "category_field" })
   .type("CHART|DOT|CATEGORICAL")
   .style({
       colorscheme: ["100", "tableau"],  // Dynamic
       showdata: "true"
   })

   // Explicit color-to-value binding (parallel arrays):
   .style({
       colorscheme: ["#e74c3c", "#27ae60", "#2980b9"],
       values:      ["CategoryA", "CategoryB", "CategoryC"],
       colorfield:  "category_field",
       showdata:    "true"
   })
   ```

5. **Using `colorfield` with embedded hex values in data (does NOT work)**
   ```javascript
   // WRONG — ixMaps does not read colors from a data field:
   .style({ colorfield: "color_hex" })  // data: { color_hex: "#e74c3c" }

   // CORRECT — use parallel colorscheme + values arrays:
   .style({
       colorscheme: ["#e74c3c", "#27ae60"],
       values:      ["TypeA", "TypeB"],
       colorfield:  "type_field",
       showdata:    "true"
   })
   ```

### Problem: Symbols too small/large

**Solutions:**

1. **Adjust scale**
   ```javascript
   .style({
       scale: 2.0  // Make 2x larger
   })
   ```

2. **Adjust normalSizeScale (map-level)**
   ```javascript
   .options({
       objectscaling: "dynamic",
       normalSizeScale: "2000000"  // Larger = smaller symbols
   })
   ```

3. **Set normalsizevalue (layer-level)**
   ```javascript
   .type("CHART|BUBBLE|SIZE|VALUES")
   .type("FEATURE")
   .type("FEATURE|CHOROPLETH")
   .style({
       normalsizevalue: 100000  // Value of 100k = 30px
   })
   ```

### Problem: Missing `normalSizeScale` error

**Solution:** When using `objectscaling: "dynamic"`, MUST include `normalSizeScale`

```javascript
.options({
    objectscaling: "dynamic",
    normalSizeScale: "1000000"  // REQUIRED
})
```

### Problem: Custom top-left HTML panel visually collides with ixMaps' own UI

**Why it happens:** With `tools: true` (the default), ixMaps creates its own UI overlay in the map's top-left corner. A custom legend/layer panel placed in that same corner overlaps it.

**Solution:** Set `tools: false` in the Map constructor when you're placing your own panel there.

```javascript
ixmaps.Map("map", {
    mapType: "VT_TONER_LITE",
    mode: "info",
    tools: false   // suppress ixMaps' own top-left UI overlay
})
```

This is independent of the "tools" link in the map's bottom footer (`.map-footer` chrome) — that stays regardless of this option.

---

## GeoJSON Issues

### Problem: GeoJSON features not displaying

> **Why it fails silently:** The GeoJSON spec wraps all properties under a `properties` object, but ixMaps flattens them into the data row automatically. Referencing `"properties.NAME"` looks for a field literally named `"properties.NAME"` (which doesn't exist), finds nothing, and renders without error. The binding silently resolves to `undefined` for every row.

**Solutions:**

1. **Wrong visualization type**
   ```javascript
   // WRONG for GeoJSON — CHART types expect point data, not geometry:
   .type("CHART|BUBBLE|SIZE|VALUES")

   // CORRECT — polygon/feature types:
   .type("FEATURE")                        // uniform fill, geometry only
   // or
   .type("FEATURE|CHOROPLETH|QUANTILE")    // colored by a numeric value
   ```

2. **Missing `value: "$item$"` for simple features**
   ```javascript
   .binding({
       geo: "geometry",
       value: "$item$",  // REQUIRED for simple features
       title: "name"
   })
   ```

3. **Wrong property reference**
   ```javascript
   // WRONG:
   .binding({ title: "properties.NAME" })

   // CORRECT (direct reference):
   .binding({ title: "NAME" })
   ```

4. **Invalid GeoJSON format**
   - Validate at http://geojson.io
   - Check for valid coordinate arrays
   - Verify coordinate order [lng, lat] not [lat, lng]

### Problem: TopoJSON not loading

**Solutions:**

1. **Check data type**
   ```javascript
   .data({
       url: "data.json",
       type: "topojson"  // Not "json"
   })
   ```

2. **CORS issues with external URLs**
   - File must be served from CORS-enabled server
   - Test with public URLs first
   - Consider using CDN or hosting on GitHub

---

## Type Modifier Issues

### Problem: Diverging scale not centered correctly

**Common mistake:** Using odd number of colors with `rangecentervalue`

```javascript
// WRONG - 7 colors (odd number):
.style({
    colorscheme: [
        "#b71c1c", "#d32f2f", "#e57373",  // 3 below
        "#ff9800",                          // 1 at center (wrong!)
        "#66bb6a", "#43a047", "#2e7d32"   // 3 above
    ],
    rangecentervalue: 65
})
// Creates unequal distribution with middle color AT 65

// CORRECT - 6 colors (even number):
.style({
    colorscheme: [
        "#b71c1c", "#d32f2f", "#e57373",  // 3 below 65%
        "#66bb6a", "#43a047", "#2e7d32"   // 3 above 65%
    ],
    rangecentervalue: 65  // 65% is the BOUNDARY between reds and greens
})
```

**Why even numbers required:**
- Center value is a BOUNDARY, not a color itself
- With 6 colors: 3 below + 3 above = equal distribution
- With 7 colors: creates unbalanced scale
- Always use even numbers: 4, 6, 8, 10, etc.

**Note:** `ranges` property works with any number of colors since you explicitly define breaks.

---

### Problem: Using deprecated EXACT classification

**Common mistake:**

```javascript
// WRONG - EXACT is deprecated:
.type("FEATURE|CHOROPLETH|EXACT")

// CORRECT - Use modern classification methods:
.type("FEATURE|CHOROPLETH|QUANTILE")
.type("FEATURE|CHOROPLETH|EQUIDISTANT")
.type("FEATURE|CHOROPLETH|CATEGORICAL")
```

**Why EXACT is deprecated:**

1. **Obsolete algorithm** - From older ixmaps versions
2. **Replaced by better methods** - QUANTILE, EQUIDISTANT, CATEGORICAL
3. **Can cause errors** - Not supported in current ixmaps
4. **Like CATEGORICAL was** - EXACT was a classification method, not a modifier

**Background:**
- In older ixmaps: `EXACT` was used like `CATEGORICAL` as a classification method
- In current ixmaps: `EXACT` is deprecated and must not be used
- Exact values are preserved regardless of classification method chosen

**Valid classification methods:**
- `QUANTILE` - Equal frequency distribution
- `EQUIDISTANT` - Equal interval ranges
- `CATEGORICAL` - One color per category

**Chart types and options:**
- `BUBBLE`, `PIE`, `BAR`, `DOT`, `GRID`
- `SIZE`, `VALUES`, `AGGREGATE`

**Never use:** `EXACT` ❌ (deprecated)

---

## Coordinate Problems

### Problem: Data appears in wrong location

**Solutions:**

1. **Swapped lat/lon**
   ```javascript
   // Check your data - might be lon,lat instead of lat,lon
   // If so, swap in binding:
   .binding({ geo: "lon|lat" })  // Reverse order
   ```

2. **Wrong coordinate system**
   - ixMaps requires WGS84 (EPSG:4326)
   - If data is in different projection, convert first
   - GeoJSON coordinates must be [longitude, latitude]

3. **Coordinates as strings instead of numbers**
   ```javascript
   // WRONG:
   { lat: "41.9", lon: "12.5" }

   // CORRECT:
   { lat: 41.9, lon: 12.5 }
   ```

### Problem: Points cluster at 0,0 (null island)

**Solution:** Missing or invalid coordinates

- Check for null/undefined lat/lon values
- Verify field names match data
- Ensure coordinates are numeric

---

## Browser Issues

### Problem: Works in Chrome but not Safari/Firefox

**Solutions:**

1. **Console polyfills**
   - Add to beginning of script:
   ```javascript
   if (!window.console) window.console = {};
   if (!console.log) console.log = function() {};
   ```

2. **ES6 syntax**
   - Avoid arrow functions in older browsers
   - Use `var` instead of `const`/`let` if targeting IE

### Problem: CORS errors with external data

**Solution:** Data must be served from CORS-enabled server

- Use CDN with CORS headers
- Host on GitHub Pages (CORS-enabled)
- Use https://cors-anywhere.herokuapp.com/ proxy (development only)
- Embed data inline as workaround

### Problem: File loads in browser but not from file://

**Solution:** Use local web server

```bash
# Python 3:
python -m http.server 8000

# Python 2:
python -m SimpleHTTPServer 8000

# Node.js:
npx http-server
```

Then open: http://localhost:8000/map.html

---

## Reserved HTML Element IDs

ixMaps internally creates and manages several DOM elements by fixed ID. **Never use these IDs for your own elements** — ixMaps will hijack them, leaving visible artifacts (e.g. a white rectangle stuck on the map).

| Reserved ID | What ixMaps uses it for |
|---|---|
| `loading-div` | Internal loading indicator — ixMaps overrides its classes and display state |
| `tooltip` | Hover tooltip panel |
| `contextmenu` | Right-click context menu |

**Symptom:** A white or semi-transparent box persists on the map after data has loaded, sometimes partially shrunk, with ixMaps-added classes like `pointer-events-none z-index-9999`.

**Fix:** Rename your overlay div to a non-conflicting ID such as `app-loading`, `my-spinner`, etc.

```html
<!-- ❌ WRONG — conflicts with ixMaps internal element -->
<div id="loading-div">…</div>

<!-- ✅ CORRECT -->
<div id="app-loading">…</div>
```

---

## Custom Loading Overlay Vanishes Mid-Init

A custom loading overlay/spinner, even with a non-conflicting id, can still disappear partway
through a cold init — this is a *different* problem from the reserved-ID collision above.

**Why it happens:** during `ixmaps.Map()`/`.embed()` init, ixMaps loads its own `mappage.html`
resource, which runs `document.getElementById(targetDiv).innerHTML = html` roughly 2-3 seconds
into a cold load (well before the map itself is ready, which can take ~9s on a cold CDN fetch).
This **replaces the entire contents of the map's target `<div>`**, destroying any element that was
appended as a *child* of that div at `ixmaps.Map()` call time — with no error, no warning, and no
relation to which ID you used.

**Fix:** attach any custom loading overlay to `document.body` (e.g. `position: fixed`, positioned
over the map div's `getBoundingClientRect()`), never as a child of the map's target div. Remove it
in the `ixmaps.Map(...).then(...)` ready callback (fires once the base map is visible), plus a
timeout safety net in case `.then()` never resolves.

---

## Debugging Checklist

**First, establish whether anything rendered at all** — a clean console proves nothing, because
ixMaps fails silently:

```javascript
document.querySelectorAll('#map svg circle, #map svg path, #map svg rect, #map svg image').length
```

`0` means nothing drew. Then walk the stages of **SKILL.md § The Render Contract** in order — the
first one that fails is the cause:

| Stage | Check |
|---|---|
| **1. Page** | ixMaps `<script>` loaded? `#map` div has non-zero height? No reserved ids (`loading-div`, `tooltip`, `contextmenu`) reused? Console errors (F12)? |
| **2. Init** | `ixmaps.Map()` result captured in a variable (named `myMap`, not `map`)? First arg matches the div id? |
| **3. Data** | Data actually arrived? Inline `obj:`, or a CORS-reachable `url:` (not `file://`)? `type:` matches the payload? |
| **4. Layer** | `.binding()` present and correct? `.define()` closes the chain? Theme **attached** to the map — inline, or a global define whose result was passed to `myMap.layer(theme)`? |
| **5. Draw** | `showdata: "true"` present? viztype matches the data shape? `normalSizeScale` set if `objectscaling:"dynamic"`? Join overlay's layer name identical to its FEATURE base's? |
| **6. Visible** | Center/zoom over the data? lat/lng transposed? `fillopacity:0` (silently becomes `1`)? A `chartupper`/`chartlower` gate excluding this zoom? `values:` entries strings? |

A non-zero count with nothing visible points at stage 6 — it drew, somewhere you aren't looking.

---

## Getting Help

If you're still stuck:

1. **Check browser console** - error messages are very helpful
2. **Simplify** - Start with minimal example, add complexity gradually
3. **Validate data** - Use online validators for JSON/GeoJSON
4. **Compare with examples** - See EXAMPLES.md for working code
5. **Check API reference** - See API_REFERENCE.md for correct syntax

---

## Common Error Messages

### "Cannot read property 'geo' of undefined"

**Cause:** Missing `.binding()`

**Fix:** Add binding method:
```javascript
.binding({ geo: "lat|lon", title: "name" })
```

### "normalSizeScale is required with objectscaling"

**Cause:** Using `objectscaling: "dynamic"` without `normalSizeScale`

**Fix:**
```javascript
.options({
    objectscaling: "dynamic",
    normalSizeScale: "1000000"  // Add this
})
```

### "Data not loaded" or "Data is undefined"

**Cause:** Data URL unreachable or wrong format

**Fix:**
- Check URL is accessible
- Verify CORS headers
- Check data type parameter matches file format
- Test URL directly in browser

### "Invalid GeoJSON geometry"

**Cause:** Malformed GeoJSON structure

**Fix:**
- Validate at http://geojson.io
- Check coordinate arrays format
- Verify geometry type is valid

---

## Data Hosting Issues

### Problem: CORS errors with local files

**Error:** "Access to fetch at 'file:///...' from origin 'null' has been blocked by CORS policy"

**Cause:** Browsers block local file access due to CORS security restrictions. ixMaps cannot read CSV/JSON files from your filesystem when opening HTML files locally (file:// protocol).

**Solution:** Use external hosting

1. **GitHub + CDN (recommended):**
   ```javascript
   .data({
       url: "https://cdn.jsdelivr.net/gh/<user>/ixmaps-data@main/path/to/data.csv",
       type: "csv"
   })
   ```
   - Free, fast, reliable
   - CORS-enabled by default
   - See DATA_HOSTING_GUIDE.md for setup

2. **Inline data (for small datasets):**
   ```javascript
   const data = [{...}];  // Embed in HTML
   .data({ obj: data, type: "json" })
   ```
   - Works immediately
   - No external dependencies
   - Bloats HTML for large datasets

### Problem: Data URL returns 404

**Error:** "Failed to load resource: the server responded with a status of 404 (Not Found)"

**Possible causes:**

1. **Incorrect file path (case-sensitive)**
   ```javascript
   // WRONG:
   url: ".../By-Date/2026-02/Cities.csv"  // Wrong capitalization

   // CORRECT:
   url: ".../by-date/2026-02/cities.csv"  // Exact path
   ```

2. **Wrong branch name**
   ```javascript
   // Check your default branch
   url: ".../main/..."  // or
   url: ".../master/..."
   ```

3. **File not yet pushed to GitHub**
   ```bash
   # Verify file exists on GitHub:
   https://github.com/<user>/ixmaps-data/blob/main/path/to/file.csv
   ```

4. **Repository is private**
   - Raw GitHub URLs only work with public repositories
   - Make repository public for CORS access

**Solutions:**
```bash
# Verify exact path
ls -la ~/ixmaps-data/by-date/2026-02/

# Check git status
git status

# Verify on GitHub
# Visit: https://github.com/<user>/ixmaps-data
# Navigate to file location
```

### Problem: CDN not updating with new data

**Error:** Map shows old data after updating CSV file on GitHub

**Cause:** jsDelivr CDN caches files for 5-10 minutes. Your updates haven't synced yet.

**Solutions:**

1. **Wait 5-10 minutes** (recommended for production)
   - CDN will automatically sync
   - Check again after delay

2. **Use raw URL for development:**
   ```javascript
   // Development - immediate updates, no cache
   url: "https://raw.githubusercontent.com/<user>/ixmaps-data/main/path/to/data.csv"

   // Production - fast CDN, cached
   url: "https://cdn.jsdelivr.net/gh/<user>/ixmaps-data@main/path/to/data.csv"
   ```

3. **Cache bust (temporary fix):**
   ```javascript
   url: "https://cdn.jsdelivr.net/gh/<user>/ixmaps-data@main/path/to/data.csv?v=" + Date.now()
   ```

4. **Use version tags (best for published maps):**
   ```bash
   # Tag new version
   git tag -a v1.0.1 -m "Update dataset"
   git push origin v1.0.1
   ```

   ```javascript
   // Immutable version URL
   url: "https://cdn.jsdelivr.net/gh/<user>/ixmaps-data@v1.0.1/path/to/data.csv"
   ```

### Problem: Rate limit errors with raw GitHub URLs

**Error:** "API rate limit exceeded for..." (HTTP 429)

**Cause:** GitHub raw content has rate limits:
- Unauthenticated: ~60 requests/hour
- Authenticated: ~5000 requests/hour

**Solutions:**

1. **Switch to CDN URLs (no rate limits):**
   ```javascript
   // No limits, faster
   url: "https://cdn.jsdelivr.net/gh/<user>/ixmaps-data@main/path/to/data.csv"
   ```

2. **Reduce request frequency:**
   - Don't reload map repeatedly during development
   - Cache data in browser

3. **Wait for limit reset:**
   - Limits reset after 1 hour
   - Check `X-RateLimit-Reset` header

### Problem: Token authentication failed

**Error:** "Bad credentials" or "Not Found" when using GitHub API for automated uploads

**Possible causes:**

1. **Token expired**
   - Fine-grained tokens expire (default: 90 days)
   - Create new token at https://github.com/settings/tokens

2. **Wrong permissions**
   - Token needs: Contents (Read and Write)
   - Repository access: ixmaps-data only

3. **Token not in environment**
   ```bash
   # Check if set
   echo $IXMAPS_GITHUB_TOKEN

   # Set token
   export IXMAPS_GITHUB_TOKEN="ghp_xxxxxxxxxxxx"
   export IXMAPS_REPO_USER="<your-username>"

   # Make permanent (add to ~/.bashrc or ~/.zshrc)
   echo 'export IXMAPS_GITHUB_TOKEN="ghp_xxx"' >> ~/.bashrc
   ```

4. **Token in wrong format**
   ```bash
   # WRONG:
   export IXMAPS_GITHUB_TOKEN=ghp_xxx  # Missing quotes

   # CORRECT:
   export IXMAPS_GITHUB_TOKEN="ghp_xxxxxxxxxxxx"
   ```

**Solutions:**
```bash
# Re-create token with correct permissions
# 1. Go to: https://github.com/settings/tokens
# 2. Generate new token (fine-grained)
# 3. Repository access: Only ixmaps-data
# 4. Permissions: Contents (Read and Write)
# 5. Expiration: 90 days
# 6. Generate and copy token

# Set in environment
export IXMAPS_GITHUB_TOKEN="ghp_xxxxxxxxxxxx"
export IXMAPS_REPO_USER="your-username"

# Test
./upload-helper.sh test.csv
```

### Problem: File too large for GitHub

**Error:** "file exceeds maximum size" (HTTP 422)

**GitHub limits:** 100 MB per file

**Solutions:**

1. **Compress data:**
   ```bash
   # Convert GeoJSON to TopoJSON (much smaller)
   npm install -g topojson
   geo2topo data.geojson > data.topojson
   ```

2. **Split large files:**
   ```bash
   # Split CSV into chunks
   split -l 10000 large.csv chunk-
   # Creates: chunk-aa, chunk-ab, chunk-ac, etc.
   ```

3. **Reduce precision:**
   ```javascript
   // Round coordinates to fewer decimal places
   // 6 decimals = ~10cm precision (usually enough)
   lat: 41.902800  // 6 decimals
   lon: 12.496400  // 6 decimals

   // Not: 41.90280000000000 (unnecessary precision)
   ```

4. **Aggregate data:**
   - Use grid aggregation instead of individual points
   - Remove unnecessary fields from CSV
   - Filter out low-importance data

5. **Alternative hosting (for very large files):**
   - S3 + CloudFront (costs money)
   - Backblaze B2 (cheaper)
   - CloudFlare R2 (no bandwidth fees)

### Problem: Data shows but map is slow

**Cause:** Dataset too large for browser to handle efficiently

**Solutions:**

1. **Use aggregation:**
   ```javascript
   // Instead of 100,000 individual points
   .type("CHART|BUBBLE|SIZE|AGGREGATE")
   .style({
       gridwidthpx: "5",  // Aggregate into grid
       showdata: "true"
   })
   ```

2. **Reduce data volume:**
   ```bash
   # Filter CSV to reduce rows
   awk 'NR==1 || $3>1000000 {print}' data.csv > filtered.csv
   ```

3. **Use TopoJSON for geometry:**
   - 80-90% smaller than GeoJSON
   - Faster to load and parse

4. **Simplify geometries:**
   ```bash
   # Use mapshaper to simplify
   mapshaper input.json -simplify 10% -o output.json
   ```

### Quick Reference: Data Hosting

| Scenario | Solution | URL Format |
|----------|----------|------------|
| Local file won't load | Use GitHub hosting | `cdn.jsdelivr.net/gh/...` |
| 404 Not Found | Check path, branch, public | Verify on GitHub web |
| CDN not updating | Wait 5-10 min or use raw URL | `raw.githubusercontent.com/...` |
| Rate limits | Switch to CDN | `cdn.jsdelivr.net/gh/...` |
| Token failed | Re-create with correct permissions | Environment variable |
| File too large | Compress, split, or aggregate | TopoJSON, chunked files |
| Slow performance | Aggregate or simplify data | AGGREGATE type, gridwidth |

**For complete guide, see DATA_HOSTING_GUIDE.md**

---

## Best Practices to Avoid Issues

1. **Always start with working example**
   - Copy from EXAMPLES.md
   - Modify incrementally
   - Test after each change

2. **Use validation tools**
   - JSON: jsonlint.com
   - GeoJSON: geojson.io
   - TopoJSON: mapshaper.org

3. **Keep browser console open**
   - Catch errors immediately
   - Watch for warnings

4. **Test with small datasets first**
   - Verify logic works
   - Then scale up

5. **Follow the critical rules**
   - Include `.binding()`
   - Include `showdata: "true"`
   - Include `.meta()`
   - Include `.define()`

6. **Use proper method order**
   - data → binding → type → style → meta → title → define

7. **Save working versions**
   - Keep backups of working code
   - Easy to revert if something breaks

---

For more information:
- **SKILL.md** - Core skill documentation
- **EXAMPLES.md** - Working code examples
- **API_REFERENCE.md** - Complete API reference

---

## Runtime API Issues (Filters & Layer Toggles)

### Problem: `changeThemeStyle` has no effect — filter does nothing

**Symptom:** Calling `changeThemeStyle` returns `{szMap: null}` or doesn't update the map.

**Cause:** Using the wrong API form. `ixmaps.map()` (global accessor) cannot find the live map instance — it returns `{szMap: null}`. `changeThemeStyle` is also not available on the fluent chain (calling it there throws "Method is not supported by the fluent chaining API").

**Fix:** Always use the Promise API:
```javascript
// ❌ WRONG — returns {szMap: null}, silently no-ops:
ixmaps.map().changeThemeStyle("punti-theme", "filter:WHERE ...", "set");

// ❌ WRONG — not on fluent chain:
myMap.changeThemeStyle("punti-theme", "filter:WHERE ...", "set");

// ✅ CORRECT — Promise API:
myMap.then(function(map) {
  map.changeThemeStyle("punti-theme", "filter:WHERE tipo in (M,F)", "set");
});

// To remove the filter:
myMap.then(function(map) {
  map.changeThemeStyle("punti-theme", "filter", "remove");
});
```

---

### Problem: `changeThemeStyle` silently does nothing even with Promise API

**Symptom:** `myMap.then(map => map.changeThemeStyle(...))` runs without error but the map doesn't update.

**Cause:** The theme can't be found. `changeThemeStyle` finds themes by `name` in `.meta({ name: "..." })` — **not** by the string passed to `myMap.layer("name")`. If `name` is absent from `.meta()`, the call silently no-ops.

**Fix:** Add `name` to every layer's `.meta()` that you plan to filter at runtime:
```javascript
// ❌ WRONG — layer string doesn't become the theme name:
myMap.layer("punti")
  .meta({ tooltip: "..." })   // no name → changeThemeStyle("punti-theme", ...) won't find it
  .define();

// ✅ CORRECT:
myMap.layer("punti")
  .meta({ name: "punti-theme", tooltip: "..." })   // meta.name ≠ layer name; this is what changeThemeStyle looks up
  .define();
```

This applies to ALL layer types including aggregate/gridsize layers.

**Filter syntax:**
```javascript
// Single value:
map.changeThemeStyle("myLayer", "filter:WHERE tipo == M", "set");

// Multiple values (IN list):
map.changeThemeStyle("myLayer", "filter:WHERE tipo in (M,F)", "set");

// Remove filter entirely:
map.changeThemeStyle("myLayer", "filter", "remove");
```

**Re-aggregation bonus:** When you apply a filter to a `AGGREGATE|GRIDSIZE` layer (grid counts, sparklines), it properly re-aggregates — cell counts and sparkline trends update to reflect only the filtered rows.

---

### Problem: `hideTheme` / `showTheme` has no effect on a layer

**Symptom:** Calling `ixmaps.hideTheme("grid-theme")` does nothing — the layer stays visible.

**Cause:** `hideTheme` and `showTheme` resolve themes by `name` in `.meta()`, exactly like `changeThemeStyle`. If `name` is absent from `.meta()`, the theme can't be found and the call silently no-ops.

**Fix:** Add `name` to the layer's `.meta()` (same fix as for `changeThemeStyle`):
```javascript
// ❌ WRONG — no name → hideTheme/showTheme can't find this theme:
myMap.layer("grid").meta({ }).define();

// ✅ CORRECT:
myMap.layer("grid").meta({ name: "grid-theme" }).define();   // meta.name ≠ layer name
```

Then the standard calls work for all layer types:
```javascript
ixmaps.hideTheme("grid-theme");    // hide
ixmaps.showTheme("grid-theme");    // show

// Checkbox wiring:
// <input type="checkbox" checked
//   onchange="this.checked ? ixmaps.showTheme('grid-theme') : ixmaps.hideTheme('grid-theme')">
```

**CSS injection alternative** — if `hideTheme` still behaves unexpectedly for a particular layer type, inject/remove a style rule instead:

```javascript
function toggleLayer(id, show) {
  const styleId = 'hide-' + id;
  if (!show) {
    if (!document.getElementById(styleId)) {
      const s = document.createElement('style');
      s.id = styleId;
      s.textContent = '[id*=":' + id + ':"] { display: none !important; }';
      document.head.appendChild(s);
    }
  } else {
    document.getElementById(styleId)?.remove();
  }
}
```

The layer-visibility toggle and the `changeThemeStyle` filter work independently and can be freely combined — you can hide a layer while a type filter is active, then show it again and it will re-render with the filter still applied.
