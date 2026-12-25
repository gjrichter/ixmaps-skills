---
name: create-ixmap
description: Creates interactive maps using ixMaps framework. Use when the user wants to create a map, visualize geographic data, or display data with bubble charts, choropleth maps, pie charts, or bar charts on a map.
argument-hint: "[filename] [options]"
allowed-tools: Write, Read, AskUserQuestion, Bash
---

# Create ixMap Skill

Creates complete HTML files with interactive ixMaps visualizations for geographic data.

## 📐 Two Modes: Authoring vs. Reading

This skill is used both to **write new maps** and to **read, adapt, explain, or review existing
ones**. The rules below are written for authoring. Applying them as pass/fail checks against
existing code produces false failures, because ixMaps accepts several equivalent forms and this
skill deliberately teaches only one of each.

| Mode | What the rules mean |
|---|---|
| **Authoring** (writing a new map, or new code in an existing one) | Follow the canonical form. Where two forms both work, the canonical one is chosen to make a silent error unrepresentable. |
| **Reading / adapting / reviewing** (learning from a map, porting one, changing part of one) | The canonical form is **not** a correctness criterion. Accepted variants are correct code — do not rewrite them, and do not report them as defects. Match the surrounding file's existing style when adding to it. |

**Three categories — only the third is a defect:**

| Category | In existing code | Examples |
|---|---|---|
| **Accepted variant** — works, equivalent | ✅ Leave it. Not a bug, not a style violation to "fix" unasked. | `.view([lat,lng], zoom)` vs `.view({center,zoom})` · `gridwidth:"5px"` vs `gridwidthpx:"5"` · `colorscheme:"#hex"` vs `["#hex"]` · global `ixmaps.layer(…).define()` + attach vs inline `myMap.layer(…).define()` |
| **Deprecated** — works, discouraged | ⚠️ Mention if relevant; replace only when asked or when already editing that line. | `\|EXACT` → `CATEGORICAL` · `Data.broker()` / `new Data.Broker()` → `Data.provider()` |
| **Actually broken** — silently fails | ❌ Flag and fix. Renders nothing, or does the opposite of what's intended. | missing `showdata:"true"` · `fillopacity:0` (coerced to `1`) · `.tooltip()`, `fillcolor`, `strokecolor` (don't exist) · `CHART\|GRID\|AGGREGATE` (doesn't exist) · single quotes in `.filter()` · `ixmaps.showLayer/hideLayer` (don't exist) · a global `ixmaps.layer(…).define()` whose result is **never** attached anywhere |

> Not variants at all: `fillopacity` and `opacity` are **different properties** (fill only vs.
> fill + stroke), as are `linecolor` (geometry outline) and `bordercolor` (chart background box).
> Seeing the less common one is not evidence of a mistake — check what's being styled.

**When examining a map, judge against "does this work?", not "is this how I'd write it?"**

---

## ✅ The Render Contract (the one guarantee this skill must keep)

**Every map generated from scratch must actually render — data visible on screen, not a blank
map.** This is the skill's single hard guarantee. Style preferences are negotiable; this is not.

ixMaps fails **silently**: a map missing any item below loads without a single console error,
reports the theme as done, and can even populate the legend with a correct value range — while
drawing nothing. So "no errors" is **not** evidence of success. Only seeing rendered elements is.

Stages a map must clear, in order. If output is blank, the first failing stage tells you where:

| Stage | Must be true | If false |
|---|---|---|
| **1. Page** | ixmaps CDN `<script>` present; `#map` div exists with a non-zero **height** (`height:100vh` or fixed px); no reserved ids (`loading-div`, `tooltip`, `contextmenu`) reused | Blank page / zero-height map |
| **2. Init** | `ixmaps.Map("map", …)` result captured — `var myMap = …`, never named `map`; first arg matches the div id | Partial init; later calls no-op |
| **3. Data** | `.data()` resolves: inline `obj:` **or** a CORS-reachable `url:` (never `file://`); `type:` matches the payload | No rows; nothing to draw |
| **4. Layer** | `.binding()` present with `geo` (data-driven layers also need `value`); chain closed by `.define()`; theme **attached** — inline `myMap.layer(…)`, or global `ixmaps.layer(…).define()` whose result is passed to `myMap.layer(theme)` | Layer skipped or orphaned — legend may still look right |
| **5. Draw** | `showdata: "true"` in every data-driven `.style()`; viztype matches data shape (`CHART\|…` for points, `FEATURE\|…` for geometry); `normalSizeScale` set whenever `objectscaling:"dynamic"`; a join overlay's layer name **exactly** equals its FEATURE base's | Invisible, or oversized/undersized to nothing |
| **6. Visible** | `.view()` centred over the data at a sensible zoom; lat/lng not transposed; fill not accidentally hidden (`fillopacity:0` silently becomes `1`; use `colorscheme:["none"]` to hide deliberately); no `chartupper`/`chartlower` gate excluding the current zoom; `values:` entries are strings | Renders off-screen or clipped away |

**Gate:** do not report a map as done until stage 6 is satisfied *and* verified — see Workflow
step 6. If verification isn't possible in the current environment, say the map is unverified
rather than implying it works.

## ⚠️ CRITICAL RULES (Never Skip)

> These are **authoring** rules — see § Two Modes above before applying them to existing code.

1. `ixmaps.Map()` returns a **MapBuilder** — use `.then()` to capture the real map instance

   Simple setup chains work without `.then()` via an internal queue mechanism:
   ```javascript
   // ✅ works for initial setup chain
   ixmaps.Map("map", { ... })
       .view({ ... })
       .options({ ... })
       .layer(theme);
   ```
   But `.then()` is **required** whenever you need the real map instance later —
   in event handlers, dynamic updates, or calls that live on the Api rather than the
   chainable builder (`removeTheme`, `changeThemeStyle` etc.). Note `hideTheme` /
   `showTheme` / `getZoom` / `getCenter` are **global** `ixmaps.*` calls and need no
   `.then()` — see § Runtime Controls:
   ```javascript
   // ✅ always safe — prefer this pattern
   ixmaps.Map("map", { ... }).then(function(map) {
       map.view({ ... }).options({ ... }).layer(theme);
       button.onclick = function() { map.layer(newTheme); }; // real map instance available
   });

   // ⚠️ works for initial setup only — breaks if myMap is used later in event handlers
   const myMap = ixmaps.Map("map", { ... });
   myMap.view(...).layer(...);       // fine here — queued and executed on init
   myMap.layer(newTheme);            // risky if called from an event handler or timeout
   ```
1a. **The global `ixmaps.layer(name)....define()` form only BUILDS a theme — it does NOT put it on any map.** There are exactly two safe ways to end a layer definition; never leave it in neither:
    - **Inline (default — use this unless you have a specific reason not to):** call `.layer("name")` directly on the captured map instance/builder, e.g. `myMap.layer("name").data(...).binding(...).type(...).style(...).meta(...).title(...).define();` — this builds **and** attaches in one step.
    - **Define-then-add (only for a deliberate reason — reusable theme object, or a multi-theme map where layers are loaded/swapped on demand):** `var theme = ixmaps.layer("name")....define();` **followed by** `myMap.layer(theme)` or `myMap.layer(theme, "direct")` (`"direct"` skips the loading spinner). The second call is what actually attaches it — skipping it is the mistake.
    - ❌ **Broken, no error — in a finished program:** `ixmaps.layer("name")....define();` where the return value is discarded and *never* passed to `myMap.layer(...)` anywhere. Data loads, the theme registers, the legend can even populate with a correct value range — but zero elements ever render (`document.querySelector('#map svg').querySelectorAll('circle').length` stays `0`). When copying a standalone `ixmaps.layer(...).define();` into real code, make sure you also add where its result gets attached.
      > ⚠️ The bug is the **missing attachment**, not the global form. A doc fragment or excerpt showing only `ixmaps.layer(...).define()` is the accepted define-then-add variant with the attach call outside the excerpt — see § Two Modes. Flag it only when you can see the whole program and the theme is never attached.
    - **Only use the global/define-then-add form when explicitly asked for a swappable/dynamic multi-theme setup** (sidebar picker, time slider, KDE recompute-on-slider — see § Multi-Layer Join Pattern · B). For a normal single always-visible layer, always use the inline form on the captured instance.
2. **ALWAYS include `.binding()`**, with `geo` **and** `value` on any data-driven layer (CHART/CHOROPLETH). Exception: a `FEATURE` base that carries only geometry omits `value` (use `id` there instead, for the join) — see API_REFERENCE.md § `value` field on FEATURE layers
3. **ALWAYS include `showdata: "true"`** in `.style()`
4. **ALWAYS include `.meta()`** with tooltip (default: `{ tooltip: "{{theme.item.chart}}{{theme.item.data}}" }`)
   - **Also include `name`** whenever you plan to use `changeThemeStyle` at runtime (see rule 21)
5. **NEVER use `.tooltip()`** — doesn't exist
6. **NEVER combine `CHART` and `CHOROPLETH`** in one type string — mutually exclusive
7. **NEVER use `|EXACT` classification** — deprecated; use `CATEGORICAL`
8. **NEVER use `map` as variable name** — conflicts with internals; use `myMap`
8a. **NEVER use reserved HTML element IDs** — ixMaps owns `loading-div`, `tooltip`, `contextmenu`. Using them causes visible artifacts (a white box stuck on the map). Use `app-loading` or any other non-conflicting name for your own overlays.
9. **Use `fillopacity`, not `opacity`, to control transparency** in `.style()` — `fillopacity` fades only the fill; `opacity` fades the whole SVG element (fill *and* stroke/border). `fillopacity` is what most map styling calls for
10. **NEVER use `fillcolor`** — use `colorscheme: ["#hex"]`
11. **NEVER add `.legend("string")`** unless user explicitly requests it — destroys the default color legend. Show the legend with the map option `legend: "open"` (or `"closed"`); without either, none appears. For a map title, use `.title("...")` on the layer instead; for subtitle/description text, use `meta.snippet`/`meta.description` — see § Map title, subtitle & description
12. **ALWAYS use CDN** `https://cdn.jsdelivr.net/gh/gjrichter/ixmaps-flat@1/ixmaps.js`
    - **Default engine is ixmaps-flat.** Use ixmaps-gl only per § Choosing the Engine (flat | gl) below. Never mix both scripts on one page.
    - **data.js** (`https://cdn.jsdelivr.net/gh/gjrichter/data.js@master/data.js`) is **already loaded by ixmaps** — `Data.*` functions are available inside `query:` and `process:` callbacks without any extra `<script>` tag
    - **Only include the data.js CDN explicitly** when you need `Data.*` functions *outside* ixmaps theme realization (e.g. pre-processing data in your own `<script>` block before defining layers)
13. **NEVER use info from** `ixmaps.ca` or `ixmaps.com` — only `github.com/gjrichter/ixmaps-flat` (and `github.com/gjrichter/ixmaps-gl` for the gl engine)
14. **ONE `.data()` per layer** — never chain two `.data()` calls on the same layer
15. **🔑 SAME LAYER NAME = GEOMETRY REUSE** — see § Geometry Reuse Pre-flight Checklist below for the authoritative rules. Quick example:

    ```javascript
    // ✅ Both named "regions" → overlay binds onto regions' geometry
    myMap.layer("regions").data({url:geo}).type("FEATURE").define();
    myMap.layer("regions").data({url:csv}).binding({lookup:"code",value:"pct"})
                          .type("CHOROPLETH|QUANTILE").define();

    // ❌ Different names → overlay has nothing to draw on, silently broken
    myMap.layer("stats").type("CHOROPLETH").define();
    ```

    For runtime theme swapping (sidebar picker, time slider) → see § Multi-Layer Join Pattern · B. Swappable themes for the full `setTheme` / `removeTheme` pattern.

16. **NO `FEATURE` on overlay layers** — base layer gets `FEATURE`; choropleth/chart overlays do not:
    - ✅ `myMap.layer("x").type("FEATURE")` → `myMap.layer("x").type("CHOROPLETH|CATEGORICAL")`
    - ❌ `myMap.layer("x").type("FEATURE")` → `myMap.layer("x").type("FEATURE|CHOROPLETH|CATEGORICAL")`
16a. **`|SILENT` on a `FEATURE` base kills tooltips for every overlay reusing its geometry** — `SILENT` suppresses tooltips/legend/statistics for the theme it's attached to, but a CHOROPLETH/CHART overlay on the same layer name has no hover of its own; it relies on the base. Default to plain `FEATURE` (no `|SILENT`) whenever the overlay needs hover tooltips — which is the common case. Only add `|SILENT` to a base if you deliberately want the whole join (base + overlay) to have no tooltip at all (e.g. a decorative graticule with no overlay). See Silent Failure Hotspot #10.
17. **`objectscaling: "dynamic"` requires `normalSizeScale`** — set to map scale denominator:
    zoom 4→30M · 5→15M · 6→8M · 8→2M · 10→500k · 12→100k
18. **`lookup` goes in `.binding()`**, not in `.data()`
19. **`values:` for CATEGORICAL must be strings** — ixMaps bug: numeric values silently ignored
20. **To make a fill invisible** use `colorscheme: ["none"]` — NOT `fillopacity: 0`. ⚠️ ixMaps bug: `fillopacity: 0` is silently coerced to `1` (fully opaque), so it does the **opposite** of hiding the fill
21. **FEATURE layer styling depends on geometry type:**
    - **Line features** — `colorscheme` sets the line/stroke color; `linecolor` is overridden by `colorscheme` and has no effect. Use `colorscheme: ["none"]` to make lines invisible. Color classes (multi-value array) apply as line-color classes. Data-driven colorization (CHOROPLETH|QUANTILE, CHOROPLETH|CATEGORICAL, etc.) works symmetrically with polygon features — `colorscheme` drives stroke color instead of fill.
    - **Polygon features** — `colorscheme` sets the **fill color** (single value or array for color classes); `linecolor` sets the **border/outline color** of the polygon. `fillopacity` controls fill transparency; `linewidth` controls border thickness.
22. **`changeThemeStyle` requires `name` in `.meta()`** — it finds themes by `name`, NOT by the string in `myMap.layer("name")`. Without `name`, calls silently have no effect:
    ```javascript
    .meta({ name: "punti", tooltip: "..." })   // ✅ — changeThemeStyle("punti", ...) will work
    .meta({ tooltip: "..." })                   // ❌ — theme is invisible to changeThemeStyle
    ```
23. **`hideTheme`/`showTheme` also resolve themes by `name` in `.meta()`** — same rule as `changeThemeStyle`. Once `name` is set, use `ixmaps.hideTheme(name)` / `ixmaps.showTheme(name)` for layer visibility. CSS injection (`[id*=":name:"] { display: none !important }`) remains a reliable fallback if `hideTheme` behaves unexpectedly for a given layer type.
24. **NEVER use the same string for a layer name and a `meta.name`** — reusing one string for both has caused failures. They are different identifiers:
    - **Layer name** (`myMap.layer("comuni")`) = geometry bucket; shared by a FEATURE base and the overlays that reuse its geometry, and **not unique**. A standalone CHART layer with its own geo data can use any arbitrary name (even `"generic"`).
    - **`meta.name`** = the **unique** theme id used by `changeThemeStyle` / `hideTheme` / `showTheme` / `removeTheme`.
    Keep them distinct — e.g. layer `"comuni"` + `meta.name: "comuni-choropleth"`.
25. **ALWAYS write `.view()` in the object form** — `.view({ center: { lat: L, lng: G }, zoom: Z })`. A positional array form `.view([lat, lng], zoom)` also works and appears in some older code, but never emit it: its order is `[lat, lng]`, the **opposite** of GeoJSON's `[lng, lat]`, so a transposed pair silently centres the map somewhere else with no error. Named keys make that mistake unrepresentable.

---

## 🔴 Silent Failure Hotspots

These produce **no error, no warning, no console message**: the map just renders wrong. Check this
list first when something looks broken. For symptoms, causes and evidence, read the row with the
same number in **TROUBLESHOOTING.md § Silent Failure Hotspots (full table)**.

| # | Mistake | Result → fix |
|---|---|---|
| 1 | Missing `showdata: "true"` | nothing renders; add it to every `.style()` |
| 1a | AGGREGATE layer without `showdata` | chart draws, `{{theme.item.data}}` is empty; add it |
| 2 | Overlay layer name ≠ FEATURE base name | overlay blank; names must match exactly |
| 3 | `ixmaps.Map()` result not captured | later calls no-op; `var myMap = …` |
| 4 | No `name` in `.meta()` | `changeThemeStyle` / `hideTheme` / `showTheme` no-op; add it |
| 4a | Layer name passed where the theme name belongs | same no-op; runtime calls take `meta.name` |
| 5 | `changeThemeStyle` via `ixmaps.map()` or the chain | no update; `myMap.then(api => api.changeThemeStyle(…))` |
| 6 | Missing `.binding()` | layer skipped; `geo` + `value` required |
| 7 | Missing `.define()` | layer never registered |
| 8 | `objectscaling:"dynamic"` without `normalSizeScale` | symbols invisible or huge; set it for the zoom |
| 10 | `FEATURE\|SILENT` base under an overlay with tooltips | tooltips dead; drop `\|SILENT` |
| 11 | Numbers in CATEGORICAL `values:` | no colours; use strings |
| 12 | `fillopacity: 0` to hide a fill | becomes fully opaque; `colorscheme: ["none"]` |
| 13 | New `meta.name` on every swap, no `removeTheme` | themes stack; reuse the name or remove the previous one |
| 14 | 2026 ISTAT geometry with 2024 data | some comuni unjoined; pin geometry to `0153a0e` |
| 15 | `Sphere` geometry on a non-orthographic projection | nothing renders; use a dense world polygon |
| 16 | `Sphere` on a flat build older than 2026-07-03 | nothing renders; use a newer build |
| 17 | Global `ixmaps.layer(…).define()` never attached | legend fills, map empty; `myMap.layer(theme)` (Rule 1a) |
| 18 | `Data.merger()` without `label:` | columns renamed to `x.1`, binding misses; pass `label` |
| 19 | `select()` with `>` `<` `BETWEEN` on dates or text | always 0 rows; filter in plain JS |
| 20 | `AGGREGATE\|COUNT` added to `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` | items merge into one; no `AGGREGATE` there |
| 21 | Expecting `GROUP` to merge values | it only snaps and sorts; `AGGREGATE` merges |
| 22 | `colorfield` on `CHART\|BUBBLE` | all one colour; category in `binding.value`, number in `binding.size` |
| 23 | Hover shows the wrong theme | earliest-defined theme wins; define it first, `VECTOR` lines last |
| 24 | `objectscaling:"dynamic"` on a CATEGORICAL bubble theme with no size binding | some classes vanish; drop `objectscaling` |
| 25 | Overlay re-supplies `geo` without `id` | most or all polygons uncoloured; add the base's `id` |
| 26 | Tooltips dead at load despite `mode:"info"` (older builds) | `ixmaps.setMapTool("info")` in `.then()` |
| 27 | Same CSV URL reloaded on every redraw | slow redraws, stale reads; `name` + `cache:"true"`, or `obj:` |
| 28 | Base-geometry field in a joined overlay's tooltip | empty; use a column of the overlay's own data |
| 29 | Custom `mousemove` listener on `#map` | never fires; register it on the capture phase |
| 30 | One `.data({name})` shared by different sources | second theme gets the first one's data; one name per source |
| 31 | Second `ixmaps.Map()` call to change projection | returns an empty stub; § Switching projection at runtime |
| 32 | `OR` in `.filter()` | only the first clause applies; filter the data in JS |
| 33 | Tooltips dead after a runtime projection switch | re-arm `setMapTool("info")` after ~400 ms |

---

## Geometry Reuse Pre-flight Checklist

Run this mental check before writing **any** overlay layer (CHOROPLETH, CHART on polygons):

```
[ ] Is this overlay's myMap.layer("NAME") identical to the FEATURE base layer name?
    → If NO: rename it. A different name = no geometry = nothing renders.

[ ] Does this overlay need to be swappable at runtime (sidebar picker, time slider)?
    → If YES: add name to .meta(). Reuse the SAME meta.name on each swap → auto-replaces.
              (Or use a different name per theme + api.removeTheme(prev) before each .define().)
    → If NO: no meta.name required (unless changeThemeStyle is needed)
```

---

## Choosing the Engine (flat | gl)

Same builder API, two renderers. **Default: ixmaps-flat** (SVG/Leaflet, stable `@1`, every rule,
template and hotspot in this skill is verified against it).
**ixmaps-gl** (MapLibre + deck.gl, 0.x) is an opt-in second option.

**Offer gl only when the user asks for it, or when one of these applies:**
- more than ~50k points/features, or pan/zoom smoothness is the problem
- a globe (orthographic) view or 3D flow arcs (`3D` on `CHART|VECTOR|BEZIER`)
- heatmap/KDE or vector-tile / PMTiles layers (`HEATMAP`, `KDE`, `MLHEATMAP`, `MLPMTILES`)

**Gate, before proposing gl:** run the grammar checker on the finished page.
  `npx ixmaps-grammar --engine gl page.html`   (needs Node 20+)
Any `gl-unsupported` finding on a theme type, flag or style key → stay on flat and say why.
`gl-unsupported` on page chrome only (`tools`, `toolbutton`, `search`, `mapName`, `mapService`,
`flushChartDraw`) is acceptable: gl has no toolbar or search UI.

**Switching:** change only the script tag; never rewrite the page's API calls.
  `<script src="https://cdn.jsdelivr.net/gh/gjrichter/ixmaps-gl@0/ixmaps-gl.js"></script>`
(replaces the flat `<script>`; MapLibre, deck.gl and data.js are loaded by the engine itself.)

**Known differences to tell the user:** `objectscaling` defaults to `"dynamic"` in gl; pie/bar
`3D`, `VOLUME`, `TRENDLINE`, `ZOOM` and flow `DYNAMICWIDTH` are logged and drawn plainly;
needs WebGL (no WebGL, no map); this skill's Silent Failure Hotspots are verified on flat only,
so for gl pages verify rendering visibly (Render Contract, stage 6), not by absence of errors.
Debug with `.options({validate:true})` or `?ixmaps-validate` on the page URL.

Full gl feature list and limits → `github.com/gjrichter/ixmaps-gl` README.

## Choosing Visualization Type

```
Is your data...

├─ Points (lat/lon)?
│  ├─ Just locations?                    → CHART|DOT
│  ├─ Colored by category (legend-selectable)? → CHART|BUBBLE|CATEGORICAL  ⚠️ NOT DOT|CATEGORICAL
│  ├─ Sized by value?                    → CHART|BUBBLE|SIZE|VALUES
│  ├─ Density heatmap (circles)?         → CHART|BUBBLE|SIZE|AGGREGATE  + gridwidthpx:"5"
│  ├─ Density heatmap (squares)?         → CHART|SYMBOL|GRIDSIZE|AGGREGATE|RECT|SUM|DOPACITY|VALUES  + symbols:["square"] + gridwidthpx:"80"
│  ├─ Sparklines per grid cell?          → CHART|SYMBOL|PLOT|LINES  (see Sparklines below)
│  ├─ Flows origin→destination?          → CHART|VECTOR|BEZIER|POINTER
│  ├─ Multi-value per point?             → CHART|SYMBOL|SEQUENCE  (|STAR for 5+ categories)
│  ├─ Several records at ONE point, want to MERGE them into counts/sum? → add |AGGREGATE (+ COUNT/SUM) — see § Chart Shapes below
│  ├─ Several records at ONE point, want ALL of them visible, not merged? → add |MULTIPLE, |MULTIGRID, or |MULTIQUAD instead — NOT |AGGREGATE (see § Chart Shapes below — these two are independent mechanisms, easy to conflate)
│  ├─ Records at NEARLY (not exactly) the same point, or need a defined sort/stack order, before spreading them with MULTIPLE/MULTIGRID/MULTIQUAD? → add |GROUP (+ gridwidth/gridwidthpx) alongside them — GROUP snaps/sorts position only, it NEVER merges values, item count stays N (see § Chart Shapes below)
│  └─ Stacked/grouped bars per location? → CHART|BAR|STACKED  (add |SIZE|GRID|BOX|VALUES for full display)
│     gridx:N in .style() = values per bar group (gridx:2 → 2 segments per bar; gridx:3 → 3 separate bars)
│     ⚠️ gridx also controls |MULTIGRID/|MULTIQUAD spacing (items per row) — same name, unrelated meaning there
│
└─ Polygons (GeoJSON/TopoJSON)?
   ├─ Boundaries only?                   → FEATURE
   ├─ Colored by data (geometry+data)?   → FEATURE|CHOROPLETH  (|QUANTILE | |EQUIDISTANT | |CATEGORICAL)
   └─ Data joined to pre-loaded geometry?→ CHOROPLETH only — NEVER FEATURE|CHOROPLETH
```

**Key type modifiers:**
- `|GLOW` — glow effect on any CHART type
- `|DOPACITYMAX` — dynamic opacity (high values prominent); add `alpha: "field"` to `.binding()`
- `|DOPACITYMINMAX` — dynamic opacity (extremes prominent)
- `|CATEGORICAL` — discrete category coloring; `values:` array in style maps to `colorscheme` in order
- `|SILENT` — excludes layer from legend, statistics **and** suppresses tooltips on its items
- `|NOLEGEND` / `|NOINFO` — excludes layer from legend only (tooltips still work); this is also what suppresses that layer's own "loading ..." splash text in the legend panel while its data is still processing — `.meta({splash:"..."})` only changes that text, it doesn't suppress it
- `|NOOUTLIER` — removes extreme outliers from classification calculations
- `|ZEROISNOTVALUE` — suppresses rendering where value ≤ 0 (useful for sparse/incomplete time series)
- `|NOSCALE` — disables dynamic zoom scaling; flows/symbols stay constant size regardless of zoom
- `|GRADIENT` — gradient color along flow lines (origin color → destination color); use with `CHART|VECTOR|BEZIER` — **gradient must be defined via `linecolor: ["#from","#to"]` array, NOT `colorscheme`**
- `|CLIPTOGEOBOUNDS` — clips chart rendering to the containing polygon boundary
- `|DOMINANT` — colors each record by whichever of several piped fields most exceeds the mean *of that record's own fields* (within-record "peak class"); `|PERCENTOFMEAN` changes the axis to *that field's own mean across all records* (cross-record "biggest outlier") — easy to conflate, see § Special Patterns "Dominant class per record" for the verified worked example and the difference in practice
- `|DTEXT` — makes `VALUES`-generated text labels on `CHOROPLETH` themes properly sized (always pair with `|VALUES` on choropleth layers that show value labels)
- `|SMOOTH` — smoothing interpolation on sparkline curves
- `|SORT` / `|SORT|DOWN` — sort sparkline categories ascending / descending
- `|TEXTLEGEND` — renders category labels directly on chart symbols instead of in the legend box
- `|TEXTONLY` — text labels only, no chart symbol (combine with `CHART|LABEL|VALUES|FIXSIZE|NOLEGEND`)

**Aggregation modifiers** (replace the value of each cell with the aggregate):

| Modifier | Computes |
|---|---|
| `SUM` | Sum of all values in cell |
| `COUNT` | Count of rows in cell |
| `MEAN` | Arithmetic mean |
| `MIN` | Minimum value |
| `MAX` | Maximum value |

### § Chart Shapes — and four ways to handle shared positions

`BUBBLE` / `SQUARE` / `LABEL` are interchangeable shapes (circle / square / horizontal
rectangle) — every other modifier applies the same way regardless of which one is picked.

Four ways exist to handle several records landing on the same (or nearly the same) point —
picking the wrong one is a common source of "renders, but not the shape I expected" with no error:

| Need | Use | Item count after |
|---|---|---|
| Merge into counts/totals per category (PIE/SEQUENCE/BAR slices) | `AGGREGATE` (+ `COUNT`/`SUM`/…) | 1 |
| Keep every record visible, snapped/sorted first (nearly-coincident points, or a defined stack order) | `GROUP` + `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` | N |
| Keep every record visible, already exactly coincident | `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` alone | N |
| A handful (2-5) of real coincident points, want to preserve rough true position | Manual `lat`/`lon` jitter (~0.0005–0.02°) in the source data | N |

`AGGREGATE` and `GROUP` are mutually exclusive (same detection pass, opposite merge decision).
`MULTIPLE`/`MULTIGRID`/`MULTIQUAD` are a fully independent mechanism keyed on *resolved screen
position*, not on whether `AGGREGATE`/`GROUP` ran. Manual jitter is the odd one out — it's not an
engine feature, just deciding the source coordinates aren't exactly equal in the first place;
prefer it over `GROUP`+`MULTIPLE` only for a small, known cluster where each point should still
look roughly right at close zoom (`GROUP`+`MULTIPLE` scales further but spreads items into an
arbitrary pattern unrelated to their real position).

> ⚠️ Don't infer from a comment inside the engine's aggregation code that `MULTIGRID` needs
> `AGGREGATE` — it doesn't; `MULTIGRID`'s position-spreading runs independently in the draw loop.
> Full mechanism, worked comparison table, and the jitter tradeoff in detail →
> **API_REFERENCE.md § Chart Shapes, and Four Ways to Handle Shared Positions**.

**Classification methods** (used with `CHOROPLETH` and `CHART`):

| Method | Description |
|---|---|
| `EQUIDISTANT` | Equal-width intervals across the data range |
| `QUANTILE` | Equal-count intervals — each class has the same number of features |
| `HEADTAIL` | Head/tail breaks — iteratively splits at the mean; best for heavy-tailed distributions |
| `NATURAL` | Jenks natural breaks — minimises within-class variance |
| `LOG` | Logarithmic intervals — useful when values span several orders of magnitude |

**VECTOR sub-modifiers:**
- `|DASH` — animated flowing dashes along flow direction (combine freely with BEZIER|POINTER|FADEIN)
- `|GRADIENT` — gradient color from origin to destination along each flow line

**Deprecated modifiers — do NOT use:**
- ~~`SIZEP1`~~ → use `SIZE` + `sizepow: 1` in `.style()` instead
- ~~`EXACT`~~ → use `CATEGORICAL` instead

> For full type-string reference and all modifiers → **API_REFERENCE.md § Visualization Types**

---

## Workflow

1. **Parse** the user's request: data source, visualization goal, styling preferences
2. **Ask** if key info is missing (data format? geographic scope?)
3. **Choose template**:
   - `template-points.html` — CSV/JSON with lat/lon
   - `template-geojson.html` — GeoJSON/TopoJSON
   - `template-multi-layer.html` — multiple layers with join
   - `template-kde.html` — weighted KDE / density heatmap (Turf.js extension)
   - `template-change-choropleth.html` — delta/variation between two periods (arrows)
   - `template-world-flows.html` — origin → destination flows
   - `template-europe-choropleth-sparklines.html` — choropleth + per-feature sparkline
   - `template-flexible.html` — fully configurable, complex logic
   - `template.html` — general purpose
   - Templates not in the skill folder (some hosts load only the `.md` files)? Say so and build from § Map Init Pattern.
4. **Check against the Render Contract — before writing.** Walk stages 1–6 of § The Render
   Contract against the code you are about to emit. Concretely:
   - [ ] ixmaps CDN `<script>` present; `#map` div has non-zero height; no reserved ids reused
   - [ ] `myMap = ixmaps.Map(...)` — instance captured in a variable (`var` if reassigned/shared, `const` for a single block; never name it `map`)
   - [ ] `.data()` resolves — inline `obj:`, or a CORS-reachable `url:` (never `file://`)
   - [ ] `.binding()` has `geo` (plus `value` on data-driven layers; a FEATURE base uses `id` instead)
   - [ ] `.style()` has `showdata: "true"` on every data-driven layer
   - [ ] Every layer chain is closed by `.define()` **and** attached — inline `myMap.layer(name)....define()`, or (only for a deliberately swappable/multi-theme map) a global `ixmaps.layer(name)....define()` whose result is passed to `myMap.layer(theme)` / `myMap.layer(theme, "direct")`. Never leave a global define's return value discarded — see Rule 1a
   - [ ] viztype matches the data shape; join overlay's layer name == its FEATURE base's name
   - [ ] If `objectscaling:"dynamic"` → `normalSizeScale` set
   - [ ] `.view()` centred over the data (object form, Rule 25); lat/lng not transposed
   - [ ] Map call sequence is `Map(…)` → `.view()` → `.options()` → `.layer()` — `.view()` must
         precede every `.layer()`, since layer symbols size against the current view (see
         § Map call sequence)
   - [ ] `.meta()` present with tooltip; `name` in `.meta()` for anything addressed at runtime
   - [ ] If the map needs a title/subtitle/description, use `.title()` + `meta.snippet` + `meta.description` (§ Map title, subtitle & description) — not a custom overlay `<div>`
   - [ ] Start with `scale: 1` — let user request size adjustments

   **Optional programmatic check** — for parameter-driven maps, validate a JSON config
   against `skill-ui.yaml` before generating:
   ```bash
   node validate-config.js config.json    # checks types, ranges, valid options, deps
   # one-time setup if missing: npm install js-yaml
   ```
   > Full `skill-ui.yaml` parameter/type/schema reference → **UI_YAML_GUIDE.md**
5. **Write** the HTML file
6. **Verify it renders — do not skip, and do not substitute "file created" for this.**
   A written file is not a working map; ixMaps fails silently, so an unverified map is an
   unknown one.
   Verification is **host-dependent by design** — this skill declares no browser tool of its
   own. Use whatever preview/browser capability the calling environment provides (an in-app
   browser pane, a Playwright/Chrome tool, a local preview server). Its absence is a property
   of the environment, not a misconfiguration to fix.
   - With such a tool, run this **preflight first — in order. An element count means nothing
     until all three gates pass**, and a failed gate says the environment cannot verify, *not*
     that the map is broken:
     ```javascript
     // GATE 1 — container has real size. Everything downstream is meaningless without this.
     var d = document.getElementById('map');
     d.offsetWidth > 0 && d.offsetHeight > 0        // must be true
     // GATE 2 — the page actually executed its script
     typeof window.ixmaps === 'object'              // must be true
     // GATE 3 — the theme finished drawing (console logs "theme done - <meta.name>");
     //          poll, don't measure once — drawing completes asynchronously
     ```
     Only then the actual test:
     ```javascript
     document.querySelectorAll('circle, path, rect, image').length
     // > 0 = drew. Compare the count and the painted fills against your data
     // (e.g. N categories → N distinct fills) — that is what proves the join and
     // the colour mapping, not the raw number.
     ```
     Also check the console is clean and the data sits inside the current view. A screenshot is
     good supporting evidence, but the element count is the actual test — a map can look
     plausible while showing only the basemap.
     > ⚠️ **Rule out the tool before blaming the map — these are false negatives, not defects.**
     > - **Gate 1 failing (`0x0` container) is the worst trap:** a headless, background or
     >   unfronted tab commonly reports a `0x0` viewport. Then `height:100%` resolves to `0`,
     >   Leaflet cannot compute tile bounds, and ixMaps cannot size its SVG. The symptom cluster
     >   is **no basemap + `getZoom()` returning a low fallback value + elements present in the
     >   DOM at nonsense transforms + counts that change between calls**. Every one of those
     >   looks like a map bug and none of them is. Check `offsetWidth`/`offsetHeight` before
     >   reading anything else.
     > - **Gate 2 failing:** some preview panes render files outside the project folder as static
     >   snapshots and never execute JavaScript.
     > - **Gate 3 failing:** measuring before `theme done` undercounts — the same page can report
     >   3 elements and then 30 seconds later.
     > - If any gate fails, do not edit the map. Open the file directly in a browser (a map with
     >   inline data needs no server — it works straight from disk) or serve it over HTTP, and
     >   re-run the preflight there. If it still cannot be verified, report it **unverified**.
     > - Likewise, if a synthetic `hover`/`click` doesn't raise a tooltip, dispatch a real
     >   `MouseEvent` on the chart group before deciding tooltips are broken — automated pointer
     >   events don't always reach ixMaps' handlers.
     > - **Two clicks at the same spot in quick succession read as a double-click** — Leaflet's
     >   native zoom fires, jumping to a very high zoom with a blank viewport (`getZoom()` far
     >   above the coded value, nothing renders) — a tool artifact, not a defect. Space out clicks;
     >   don't immediately re-click a spot that didn't seem to register.
     > - **`navigate()` to the identical URL in an already-used tab can leave stale engine state**
     >   (e.g. `getZoom()` wrong even though the DOM/title are correct). Don't chase this by
     >   re-navigating the same tab — open a fresh tab (`tabs_create` → `navigate`) instead.
     >
     > When the tool cannot give you a clean preflight, a **static control** is the honest
     > fallback and is worth more than a bad measurement: check the emitted code against
     > § The Render Contract and the Critical Rules (chain order, `showdata`, binding fields
     > present in the data, `values:` all strings, `meta.name` ≠ layer name), and cross-check
     > every tooltip `{{field}}` against the actual data keys.
   - **Without one:** re-walk the step-4 checklist, then say plainly that the map is written
     but **unverified**, and give the user the one-line check above to run themselves. Never
     report it as working — an unverified map is exactly where a silent failure hides.
7. **Explain** what the map shows; offer to enhance

> **Hosting local data** — if the user's data is a local file but a layer needs a `data({url:…})`
> (CORS blocks `file://`), upload it to get a CDN URL:
> ```bash
> ./upload-helper.sh data.csv [project-name]   # GitHub API → git → manual fallback
> ```
> Needs `IXMAPS_GITHUB_TOKEN` + `IXMAPS_REPO_USER` env vars for automated upload; otherwise it
> prints manual steps. Full setup → **DATA_HOSTING_GUIDE.md**. (Or skip hosting entirely and
> inline the data via `obj:` — see § Data Configuration.)

---

## Defaults

| Setting | Default |
|---------|---------|
| filename | `ixmap.html` |
| mapType | `"VT_TONER_LITE"` ← always use unless user asks otherwise |
| center | `{ lat: 42.5, lng: 12.5 }` (Italy) |
| zoom | 6 |
| colorscheme | `["#0066cc"]` |
| basemapopacity | 0.6 |
| flushChartDraw | 1000000 |
| flushPaintShape | *(not set)* — set to `1000000` when rendering large polygon datasets (municipalities, communes) to avoid rendering hangs |
| zoomAnimation | `true` — smooth zoom transitions; set `false` to disable |
| tools | true |

**Valid basemaps** (case-sensitive): `"VT_TONER_LITE"` · `"white"` · `"CartoDB - Dark matter"` · `"CartoDB - Positron"` · `"Stamen - terrain"` · `"OpenStreetMap - Osmarenderer"`
❌ NOT: `"OpenStreetMap"` · `"OSM"` · `"CartoDB Positron"` → See **MAP_TYPES_GUIDE.md** for full list

---

## Map Init Pattern

> ⚠️ **Scrollbar pitfall** — never use `width: 100vw; height: 100vh` on the map `<div>`. When a scrollbar appears, `vw`/`vh` exceed the viewport and trigger a feedback loop. Always use:
> ```css
> html, body { width: 100%; height: 100%; overflow: hidden; }
> #map { width: 100%; height: 100%; }
> ```

```javascript
const myMap = ixmaps.Map("map", {
    mapType: "VT_TONER_LITE",
    mode:    "info",
    legend:  "closed",   // or "open"
    tools:   true
})
.view({ center: { lat: 42.5, lng: 12.5 }, zoom: 6 })
.options({
    objectscaling:   "dynamic",
    normalSizeScale: "8000000",   // match to zoom (zoom6≈8M, zoom12≈100k)
    basemapopacity:  0.6,
    flushChartDraw:  1000000
});
```

> ⚠️ **Custom top-left overlay (e.g. your own legend/layer panel) vs `tools`** — if you're placing your own HTML panel (not ixMaps' built-in legend) in the map's top-left corner, set `tools: false`. With `tools: true`, ixMaps creates its own UI overlay in that same corner, which visually collides with a custom panel there. This is independent of the "tools" link in the map's bottom footer (`.map-footer` chrome) — that stays regardless of this option.
>
> ⚠️ **Custom panel/legend needs `z-index: 1000` or higher** — ixMaps' own map surface (Leaflet panes: tile pane, marker pane, etc.) tops out around `z-index: 700`, so a custom overlay with a low z-index (e.g. the CSS default `10`) can render **underneath** the map instead of on top of it. Give any custom HTML panel `z-index: 1000`+ to sit above the map surface. Stay below ixMaps' own floating chrome (`#tooltip` is `10000`, `#contextmenu` is `99999`) so native tooltips/context menus can still render on top of your panel if they ever overlap it — `1000`–`2000` is a safe range.

### Map title, subtitle & description — use the native legend panel, not a custom overlay

**Recommended default whenever a map needs a title + subtitle + explanatory note (and optionally a source citation):** put it in ixMaps' own legend panel instead of building a custom absolutely-positioned `<div>`. A custom overlay collides with the INFO/LEGEND buttons or bottom chrome and needs manual z-index tuning — and worse, gets **wiped out on every legend redraw** (mark/unmark a class, zoom, pan all rebuild the legend DOM from scratch). The native fields below are re-rendered by the engine itself on every redraw, so they just persist.

```javascript
myMap.layer("name")
    // ...data/binding/type/style...
    .meta({
        name:        "name",                         // unique theme id
        tooltip:     "...",
        snippet:     "One-line subtitle, shown right below the title",
        description: "Longer explanatory paragraph, shown near the bottom of the " +
                      "legend panel, after the auto color-swatch rows." +
                      "<div style='margin-top:0.6em;padding-top:0.5em;border-top:1px solid #e5e5e5;font-size:0.8em;color:#888'>" +
                      "Source: ...</div>"             // citation nested inside description — no separate slot for it
    })
    .title("Map Title Shown as the Legend Heading")   // NOT .legend("...") — see warning below
    .define();
```

Add `legend: "open"` to the map init options (instead of `"closed"`) so the panel is visible on load without the user having to click the LEGEND toggle.

> ⚠️ **Don't call `.legend("title")` on the map builder for this** — it destroys the auto color-swatch legend (Critical Rule 11). Use `.title("...")` on the **layer** instead. Full mechanism (why `meta.snippet`/`meta.description` survive redraws) → **API_REFERENCE.md § Legend Title, Snippet & Description**.

### `mode`: pan on touch, info on desktop

`mode: "info"` makes a tap/click query features (tooltips) — good for a mouse, but on a touch device it fights with finger-dragging, so the map feels unresponsive to pan. Start touch devices in `"pan"` mode and keep `"info"` for mouse/desktop. Detect the **input type**, not the screen size — a coarse pointer means touch is the primary input (phones, tablets, touch laptops without a mouse):

```javascript
// touch (coarse pointer) → pan; mouse/desktop (fine pointer) → info
var MAP_MODE = (window.matchMedia && window.matchMedia("(pointer: coarse)").matches) ? "pan" : "info";

var myMap = ixmaps.Map("map", { mapType: "white", mode: MAP_MODE, legend: "closed", tools: true })
    .view({ center: { lat: 42.5, lng: 12.5 }, zoom: 6 })
    .options({ /* … */ });

// mode:"info" arms hover-tooltips on ixmaps-flat 1.0.43; some earlier builds did not (Hotspot #26).
// Harmless safeguard:
myMap.then(function () {
    if (MAP_MODE === "info") { try { ixmaps.setMapTool("info"); } catch (e) {} }
});
```

- Use `(pointer: coarse)` — NOT a `max-width` breakpoint. Screen size ≠ input type (a small window on a desktop is still mouse-driven; a large tablet is still touch).
- Pure CSS media queries can't set `mode` (it's a JS init option), so this branch must run in JS before `ixmaps.Map(...)`.
- The user can still switch modes at runtime via the ixMaps tools toolbar; this only sets the **initial** mode.
- **Tooltips dead on first paint despite `mode: "info"`?** Not reproducible on ixmaps-flat 1.0.43, but seen on earlier builds; call `ixmaps.setMapTool("info")` as above. See Hotspot #26.

### Projections

All projections use SVG-based rendering. Omit `mapProjection` for the default Web Mercator / Leaflet tile setup.

| `mapProjection` value | Also accepted | Projection |
|---|---|---|
| *(omit)* | — | Default Web Mercator (Leaflet tiles) |
| `"mercator"` | — | Mercator (SVG, no tile layer) |
| `"winkel"` | — | Winkel Tripel |
| `"equalearth"` | — | Equal Earth |
| `"albersequalarea"` | `"albers"` | Albers Equal-Area Conic |
| `"lambertazimuthalequalarea"` | `"lambert"` | Lambert Azimuthal Equal-Area (EPSG:3035) |
| `"orthographic"` | — | Orthographic (globe view) |

- Lookup is **case-insensitive**; unknown values fall back to Mercator
- `.view({center: {lat, lng}, zoom})` works with every projection — always use this object form (never the positional `[lat, lng]` array; see Rule 25). For world-scale projections use a low `zoom` (0–1).
- Set `mapType` to the background/sea color instead of using CSS: `mapType: "#0a1929"` (dark), `mapType: "black"`, `mapType: "dark"`, `mapType: "white"`, or any hex color. Do **not** use `mapType: "white"` + CSS `background` on `#map` — set it directly in `mapType`.
- Add a graticule layer **before** data layers for smooth curves (see Graticule below)
- **Albers only:** pass `projectionParams` in map options to set custom standard parallels / center for conic tuning

#### Lambert projection (Eurostat style — Europe)
```javascript
var myMap = ixmaps.Map("map", {
  mapType:       "white",
  mapProjection: "lambert",      // Lambert Azimuthal Equal-Area — EPSG:3035
  mode:          "pan",
  legend:        "closed",
  tools:         false
})
.view({ center: { lat: 53.4, lng: 16.9 }, zoom: 3.7 })
.options({ basemapopacity: 0, flushChartDraw: 1000000 });
```

#### Equal Earth projection (world maps)
```javascript
var myMap = ixmaps.Map("map", {
  mapType:       "#0a1929",      // dark ocean — set background directly in mapType, not CSS
  mapProjection: "equalearth",
  mode:          "info",
  legend:        "closed",
  tools:         false
})
.view({ center: { lat: 0, lng: 0 }, zoom: 1 })   // zoom: 0–1 for world-scale projections
.options({ basemapopacity: 0, flushChartDraw: 1000000 });
```

#### Orthographic projection (globe view) — ocean/sea background
```javascript
var myMap = ixmaps.Map("map", {
  mapType:       "white",
  mapProjection: "orthographic",
  mode:          "info",
  legend:        "closed",
  tools:         false
})
.view({ center: { lat: 13.24, lng: 23.2 }, zoom: 2 })
.options({ basemapopacity: 0.5, flushChartDraw: 1000000 })

// Ocean/sea background — native engine support, define BEFORE data layers so they draw on top.
.layer(
  ixmaps.layer("Ocean")
    .data({
      obj: { type: "FeatureCollection",
             features: [{ type: "Feature", geometry: { type: "Sphere" }, properties: {} }] },
      type: "geojson"
    })
    .binding({ geo: "geometry" })
    .type("FEATURE|NOLEGEND|SILENT")
    .style({ colorscheme: ["#0a2a4a"], fillopacity: "1", showdata: "true", linecolor: "none", linewidth: "0" })
    .meta({ name: "ocean-backdrop", tooltip: "" })   // meta.name ≠ layer name (Rule 24)
    .define()
);
```
- `geometry: {type:"Sphere"}` (no `coordinates` — unlike every other GeoJSON type) draws the full visible-globe disc for the current rotation, and auto-recenters on every pan/zoom/rotate as part of the theme's ordinary redraw cycle — no `moveend`/`zoomend` listeners needed, unlike a hand-rolled geodesic-circle workaround.
- **Orthographic-only.** For every other projection (`equalearth`, `lambert`, etc.) `Sphere` is a no-op (nothing renders, no error) — those projections need the dense-polygon world-bounding-box technique instead (see the ocean-background layer in the Equal Earth/Lambert-style templates).
- Do **not** use a full ±180°/±90° world-bounding polygon for the orthographic ocean background (the classic d3 "Sphere hack") — this engine's orthographic renderer does adaptive horizon-clamping per vertex, and a polygon spanning both hemispheres collapses into a degenerate sliver instead of a disc. `{type:"Sphere"}` is the correct native replacement.
- ⚠️ Requires an ixmaps-flat build with native Sphere support (added 2026-07-03). If the sea silently doesn't render and the theme otherwise reports done with no error, the loaded engine predates this feature — confirm the build/version before assuming a config mistake.

#### Switching projection at runtime (e.g. a 2D/3D-globe toggle button)

`mapProjection` is init-only, and a second `ixmaps.Map()` call returns an empty stub (Hotspot #31).
Swap the project JSON instead: `ixmaps.getProjectString()` → change `project.map.map` / `.center` /
`.zoom` → `ixmaps.setProjectJSON(project)`. Read **RUNTIME_CONTROLS.md § Switching projection at
runtime** before writing it; these traps give no error:

- A trailing `.view()` can revert the swap, depending on the build. Try without it first.
- Orthographic → Equal Earth leaves the map off-screen. Use `location.reload()` for that direction.
- A dense-polygon ocean background must be removed and redefined for the new projection.
- Tooltips die after the swap. Re-arm `ixmaps.setMapTool("info")` after ~400 ms (Hotspot #33).

### Graticule (world grid lines)

A `FEATURE|SILENT` layer of generated LineStrings, defined **before** the countries layer. Put a point
every 2° along each line so it curves smoothly. It needs neither `value` nor `showdata` (exception to
Rules 2/3). Copy-paste code → **API_REFERENCE.md § Graticule**

---

**Map call sequence for a map built from scratch — emit these in this order:**
```javascript
const myMap = ixmaps.Map("map", { mapType, mode, legend, tools })  // 1. construct
    .view({ center: { lat: L, lng: G }, zoom: Z })                 // 2. view   — BEFORE options and layers
    .options({ objectscaling: "dynamic", normalSizeScale: "…" });   // 3. options — after view

myMap.layer("name") /* … */ .define();                             // 4. layers — last
```
- **`.view()` before any `.layer()`** is the load-bearing part: layer symbols are sized and
  positioned against the current view (`objectscaling:"dynamic"` derives symbol size from map
  scale), so the view must exist before a layer is defined against it.
- **`.view()` before `.options()`** matches API_REFERENCE.md (`.options()` — "call after
  `.view()` and before `.layer()`"). The engine tolerates the reverse, so this is
  canonicalisation for consistency — one sequence to emit, one to review against — not a bug
  fix. When *reading* an existing map, `.options()` before `.view()` is an accepted variant;
  leave it alone (see § Two Modes).

**Layer chain (order matters):**
```javascript
myMap.layer("name")
    .data({ url: "…", type: "csv" })   // OR obj: myArray
    .binding({ geo: "lat|lon", value: "fieldname", title: "label" })
    .filter('WHERE field == "value"')   // optional; use AND (not && /||) — OR is NOT implemented, see Hotspot #32
    .type("CHART|BUBBLE|SIZE|VALUES")
    .style({ colorscheme: ["#0066cc"], fillopacity: 0.7, showdata: "true" })
    .meta({ tooltip: "{{label}}: {{fieldname}}" })
    .title("Legend label")
    .define();
```

> Full `.options()` / `.style()` property reference → **API_REFERENCE.md § Map Constructor** and **§ Style Properties**

---

## Tooltip Mustache Reference

Tooltips in `.meta({ tooltip: "..." })` use `{{…}}` placeholders. Two prefixes control formatting:

| Syntax | Behaviour |
|--------|-----------|
| `{{fieldname}}` | ixmaps-formatted value — may apply number formatting, units, rounding |
| `{{raw.fieldname}}` | **Raw unformatted number** — only for values that parse as a number (`2025`, `"12.345"`). Text and strings like `"1.234.567"` or `"1.234,5"` render **empty** with `raw.`; use plain `{{fieldname}}`, which leaves them unchanged |
| `{{theme.item.chart}}` | Renders the built-in chart SVG/HTML for this item |
| `{{theme.item.data}}` | Renders the built-in data table for this item |

**`raw.` is the escape hatch for numbers** — when ixmaps reformats a number (rounding, thousands separator, units), use `{{raw.field}}` to get the original value.

> ⚠️ **`raw.` bypasses auto-formatting — use it only when you do NOT want ixmaps to format the value** (e.g. a year `2025` that should not become `2.025`). For everything else use `{{field}}`.
>
> ⚠️ **`datafields` restricts the whole tooltip**, not only `{{theme.item.data}}`: once it is set, any `{{field}}` / `{{raw.field}}` not in the list renders **empty**, including the bound value and title. Without `datafields`, all data fields are available. Either omit it or list every field the template uses.
>
> | Goal | Syntax | Example output |
> |---|---|---|
> | Auto-formatted number | `{{freq}}` | `"8.519"` |
> | String field | `{{provincia}}` | `"PD"` |
> | Raw unformatted number (special cases only) | `{{raw.anno}}` | `2025` |
> | Built-in value+label display | `{{theme.item.data}}` | ixmaps default table |
>
> **Pattern for CHOROPLETH tooltips:**
> ```javascript
> .binding({ lookup: "istat", value: "media", title: "comune" })
> .style({ showdata: "true" })   // no datafields needed for custom tooltip fields
> .meta({ tooltip: "<b>{{comune}}</b> ({{provincia}} — {{regione}})<br>N: {{freq}}<br>Tot: {{ammk}} k€<br>{{theme.item.data}}" })
> // string/number fields via {{field}}; use {{theme.item.data}} for the bound value display
> ```

> ⚠️ **Generating this HTML via Python f-strings (or similar templating that treats `{{`/`}}` specially)?** Use **four** braces in the source (`{{{{field}}}}`) to get the required double-brace `{{field}}` in the output — an f-string's own escaping collapses `{{` → `{` and `}}` → `}`, so a single-escaped `{{field}}` in the source produces `{field}` in the emitted HTML, which ixMaps doesn't recognize as a tooltip placeholder.

### `{{theme.item.chart}}` on a CHOROPLETH → pulls a sibling CHART theme (not a histogram)

This is the native way to put a per-feature sparkline in a choropleth tooltip. ixMaps renders a sibling
chart theme if **all three** conditions hold; otherwise it silently shows the class histogram:

1. The CHART theme uses the **same layer name** as the choropleth.
2. Its type is a chart (`CHART|…|PLOT|LINES`).
3. ⚠️ Its **`title` binding equals the choropleth's geo key**: joined on `ISO3_CODE`, bind the code, not the country name.

Full example, and how to keep the curve off the map itself → **API_REFERENCE.md § sibling CHART theme in the tooltip**

---

## Geometry Sources

**`geo: "geometry"` for GeoJSON point data** — works correctly with all CHART types.
ixmaps extracts full-precision coordinates directly from `Point.coordinates[lon,lat]`.
The `.type()` call (CHART|DOT, CHART|BUBBLE, etc.) controls the renderer — NOT the geo binding.
Use `geo: "geometry"` when source GeoJSON has Point geometry (preferred over property lat/lon fields which may be truncated).
Only use `geo: "lat|lon"` when the data has separate lat/lon columns (CSV, non-geometry JSON).

### World countries (GISCO — preferred over world-atlas)
```javascript
.data({ url: "https://gisco-services.ec.europa.eu/distribution/v2/countries/topojson/CNTR_RG_60M_2020_4326.json", type: "topojson" })
.binding({ geo: "geometry", id: "CNTR_ID", title: "NAME_ENGL" })
// ⚠️ Join field is CNTR_ID (ISO-2) — NOT CNTR_CODE
// ⚠️ Two codes differ from ISO: UK (not GB) and EL (not GR). Recode the data or those countries stay empty.
```
Scales: `60M` (default/world) · `20M` · `10M` · `3M` · `1M` (country zoom)

### Germany municipalities (LAU 2021)
```javascript
.data({ url: "https://cdn.jsdelivr.net/gh/gjrichter/geo@028b3fe/lau/germany_lau_2021_4326.topojson", type: "topojson" })
.binding({ geo: "geometry", id: "LAU_ID", title: "LAU_NAME" })
// LAU_ID = 8-digit AGS · LAU_NAME = name · POP_DENS_2021 = density (useful for alpha/DOPACITYMAX)
```

### NUTS1 Germany
```javascript
.data({ url: "https://gisco-services.ec.europa.eu/distribution/v2/nuts/topojson/NUTS_RG_60M_2021_4326_LEVL_1.json", type: "topojson" })
.filter('WHERE CNTR_CODE == "DE"')
.binding({ geo: "geometry", id: "NUTS_ID", title: "NUTS_NAME" })
// NUTS_ID examples: "DE1", "DEA"  (CNTR_CODE works for NUTS, unlike country data which uses CNTR_ID)
```

### Italy geometry sources (gjrichter/geo)

**Regions (20 polygons, 54 KB):**
```javascript
.data({ url: "https://raw.githubusercontent.com/gjrichter/geo/main/italy/boundaries/italy_istat_regions_4326_500m.topojson", type: "topojson" })
.binding({ geo: "geometry", id: "reg_istat_code_num", title: "name" })
// reg_istat_code_num = plain INTEGER 1–20. At the pinned commit below the name field is reg_name, not name
```

**Municipalities (comuni) — ISTAT, ~8 000 polygons, 500m simplified:**
```javascript
.data({ url: "https://raw.githubusercontent.com/gjrichter/geo/main/italy/boundaries/italy_istat_municipalities_4326_500m.topojson", type: "topojson" })
.binding({ geo: "geometry", id: "com_istat_code_num", title: "name" })
// com_istat_code     = zero-padded STRING "028001"  ← do NOT use for joins unless your data also has zero-padded strings
// com_istat_code_num = plain INTEGER    28001       ← use this for joins with ISTAT CSV data
// Useful properties: com_istat_code_num, com_istat_code, name, prov_istat_code_num, reg_istat_code_num
```

> ⚠️ **Geometry version pitfall** — the `main` branch of gjrichter/geo was updated to **2026 ISTAT codes** on 2026-03-24. Official data sources (MEF IRPEF, ISTAT CSVs) still use **2024 codes**. Using `main` will silently break the join for all Sardinian municipalities and any others renumbered in 2026. Pin to commit `0153a0e14da5dae877b8c94d6deb11f210d4660a` for 2024-compatible codes:
> ```
> https://raw.githubusercontent.com/gjrichter/geo/0153a0e14da5dae877b8c94d6deb11f210d4660a/italy/boundaries/italy_istat_municipalities_4326_500m.topojson
> ```

> ⚠️ **ISTAT code join pitfall** — the geometry exposes two variants of the municipality code:
> - `com_istat_code` is a **zero-padded string** (`"028001"`) — it will **not** match integers or un-padded strings from CSV data
> - `com_istat_code_num` is a plain **integer** (`28001`) — use this when your lookup data comes from ISTAT CSVs where codes are stored as numbers
>
> Always verify which variant matches your data before writing the join. Mismatching types silently renders only a fraction of features (those whose string representation happens to match).

⚠️ Use `flushPaintShape: 1000000` in `.options()` when rendering all 8 000 polygons to avoid hangs.

> ⚠️ Local `file://` URLs are blocked by browser CORS — always use CDN or inline `obj:`
> Full geometry sources list → **API_REFERENCE.md § Data Configuration**

---

## Multi-Layer Join Pattern

When joining external data to geometry (e.g. TopoJSON + CSV statistics), the overlay layer
**must reuse the FEATURE base's name** so it joins onto its geometry (see critical rule 15).

> Full real-world worked example (TopoJSON + CSV, 3-layer choropleth + bubble join) → **example-multi-layer-join.md**

### A. Static overlay (base + one data-driven layer)

```javascript
// Step 1 — FEATURE base (geometry + id field for join)
myMap.layer("regions")
    .data({ url: "regions.topojson", type: "topojson" })
    .binding({ geo: "geometry", id: "reg_code", title: "reg_name" })
    .type("FEATURE")
    .style({ colorscheme: ["#ccc"], fillopacity: 0.1, linecolor: "#666", linewidth: 0.5, showdata: "true" })
    .define();

// Step 2 — CHOROPLETH overlay (SAME layer name "regions", NO FEATURE flag, lookup joins to id)
myMap.layer("regions")
    .data({ url: "data.csv", type: "csv" })
    .binding({ lookup: "csv_code_col", value: "metric", title: "csv_name_col" })
    .type("CHOROPLETH|QUANTILE")
    .style({ colorscheme: ["#eee", "#00468b"], fillopacity: 0.75, showdata: "true" })
    .meta({ tooltip: "{{csv_name_col}}: {{metric}}" })   // fields of THIS layer's CSV; base-geometry fields (reg_name) are empty here
    .define();
```

**Critical:** `id` values in geometry must match `lookup` values in CSV exactly (case-sensitive).
Always inspect both sources to confirm field names before writing the join.

### B. Swappable themes on the same base (remove-then-define)

When the user flips between views of the same geometry, use **one FEATURE base** (no `|SILENT`, Rule 16a)
and redefine a single overlay under the **same layer name**. Never create one layer per theme.

- **`meta.name` drives replacement**, not the layer name. Same `meta.name` on every swap → automatic
  replace. Different names → call `api.removeTheme(prev)` first, or the themes stack.
- No `meta.name` at all → every click stacks a new theme.
- Layer name and `meta.name` must be different strings (Rule 24).
- If the overlay re-supplies `geo`, bind the base's `id` too, or most records don't join (Hotspot #25).
- `"direct"` (aliases `"fast"`, `"silent"`) as 2nd argument of `.layer()` only smooths the transition.

```javascript
function setTheme(t) {
  myMap.then(() => myMap.layer("comuni")            // ← same name as the FEATURE base
    .data({ obj: DATA, type: "json", cache: "true" })
    .binding({ lookup: "ISTAT", value: t.value, title: "COMUNE" })
    .type(t.type)
    .style(Object.assign({ showdata: "true" }, t.style))
    .meta({ name: "active-theme", tooltip: t.tooltip })   // ← stable name = replace in place
    .define());
}
```

> `removeTheme` variant, base layer, theme examples, common mistakes → **RUNTIME_CONTROLS.md § Swappable themes on the same base**

---

## Sparklines (CHART|SYMBOL|PLOT|LINES)

Two distinct patterns depending on data shape:

### Pattern A — single column, year as category (raw events)
```javascript
.binding({ geo: "lat|lon", value: "year" })   // year field = categorical x-axis
.type("CHART|SYMBOL|PLOT|LINES|AREA|FADE|LASTARROW|NOCLIP|GRIDSIZE|CATEGORICAL|AGGREGATE|RECT|SUM|FIXSIZE")
.style({
  gridwidthpx: "100", normalsizevalue: "30", markersize: 2,
  colorscheme: ["#00e5ff"], fillopacity: 0.5,
  values: ["2020","2021","2022","2023"],  // ordered x-axis categories (also controls sort)
  showdata: "true"
})
// CATEGORICAL+AGGREGATE+RECT+SUM = aggregation semantics (NOT style)
// AREA|FADE|LASTARROW|FIXSIZE = visual style only
// FIXSIZE: all sparks same size; normalsizevalue controls chart scale (larger = smaller sparks)
// markersize: controls LASTARROW arrow head size (default ~8; use 1–3 for smaller arrows)
// ⚠️ normalsizevalue does NOT control arrow size — use markersize for that
// LASTARROW = arrow marker on last point  |  LASTPOP = dot/pop marker on last point (use one or the other)
// MAX/MIN/MEAN/COUNT/SUM = aggregation modifiers — compute cell aggregate value; NOT sparkline visual markers
```

**BOX|GRID and XAXIS — only add on explicit user request:**
- Default (no BOX|GRID): sparkline appears as a lightweight curve/arrow on the map; xaxis/chart still visible in tooltip via `{{theme.item.chart}}`
- `BOX|GRID|XAXIS` + `label:[]+xaxis:[]` in style: renders grid boxes + x-axis labels ON the map — heavier, less performant; use only when user wants to see the grid/axes directly on the map
- `BOX` alone (without GRID): adds a background box; can be combined with `TITLE` or `BOTTOMTITLE` for chart titles; scale-dependent via `boxupper`/`boxlower` and `titleupper`/`titlelower` style params

```javascript
// Only when user explicitly wants grid + axis labels on map:
.type("...NOCLIP|BOX|GRID|GRIDSIZE|XAXIS|CATEGORICAL|AGGREGATE|RECT|SUM|FIXSIZE")
.style({
  values: ["2020","2021","2022","2023"],
  label:  ["2020","2021","2022","2023"],
  xaxis:  ["2020","2021","2022","2023"],
})
```

### Pattern B — multiple pre-aggregated columns
```javascript
.binding({ geo: "lat|lon", value: "val2020|val2021|val2022|val2023" })  // chain columns
.type("CHART|SYMBOL|PLOT|LINES|AREA|FADE|LASTARROW|NOCLIP|GRIDSIZE|FIXSIZE")
// No CATEGORICAL or SUM — data already aggregated
```

> Full sparkline reference, FIXSIZE/normalsizevalue details, point-anchored variant → **API_REFERENCE.md § CHART|SYMBOL|PLOT|LINES**

---

## Animated / Timeseries Maps

⚠️ `mapInstance` must be captured inside `.then(function(map) { mapInstance = map; })` — it is NOT the return value of `ixmaps.Map()`, which is a **MapBuilder**. The real map instance is only available inside `.then()`.

### Remove-then-define (needed only when meta.name varies)
```javascript
// This example gives each year a DIFFERENT meta.name ("year-2023", "year-2024"),
// so each showYear() would ADD a new theme — removeTheme(prev) tears down the
// previous one first. Simpler alternative: use ONE stable meta.name for all years;
// then each define auto-replaces and no removeTheme is needed.
let ACTIVE = null;   // meta.name of the currently-drawn theme

function showYear(year) {
    const themeName = "year-" + year;
    const prev = ACTIVE;
    myMap.then(api => {
        if (prev) { try { api.removeTheme(prev); } catch(e){} }
        myMap.layer("countries")                                   // SAME name as FEATURE base
            .data({ obj: yearData[year], type: "json" })
            .binding({ geo: "lat|lon", value: "metric" })
            .type("CHART|BUBBLE|SIZE|VALUES")
            .style({ colorscheme: ["#0066cc"], fillopacity: 0.7, showdata: "true" })
            .meta({ name: themeName, tooltip: "{{label}}: {{metric}}" })
            .define();
        ACTIVE = themeName;
    });
}
showYear("2023");
```
**Key:** replacement is automatic when the new theme's `meta.name` matches one already on the
map; `removeTheme` is only needed when the names differ (as above). `removeTheme` lives on the
embedded Api — reach it via `myMap.then(api => api.removeTheme(name))`. The
`"direct"`/`"fast"`/`"silent"` flag (2nd arg to `.layer(...)`) just makes the swap fluent
(no spinner / no intermediate render flash); it is not itself the upsert. Theme `name` in
`.meta()` is the replace key; layer name (`"countries"`) is the geometry bucket.

> Time slider (`timefield` in `.binding()`), `setThemeTimeFrame()` → **API_REFERENCE.md § Time Slider**

---

## Key Style Properties (quick ref)

| Property | Notes |
|----------|-------|
| `colorscheme` | Array of hex colors. `["100","tableau"]` for auto-palette. `["N", colorA, colorB, colorC]` = N-class gradient; the order is **start, end, middle** (`colorC` is the MIDDLE colour, auto-computed if omitted), e.g. red→yellow→green = `["8", "#a50026", "#1a9850", "#ffffbf"]` — caps at 3 anchor colors, does NOT extend to more; a bare list of colors with no leading count (`["c1","c2","c3","c4","c5"]`) maps 1:1 to classes instead (no interpolation) — see API_REFERENCE.md § Color Properties. A bare string (`colorscheme: "#0066cc"`) is accepted **only** for a single color — **always use the array form** (`["#0066cc"]`, `["none"]`) as best practice |
| `fillopacity` | 0–1. Fades only the fill. `opacity` also exists but fades the whole element (fill + stroke) — use `fillopacity` unless the border should fade too |
| `linecolor` / `linewidth` | NEVER `strokecolor` / `strokewidth`; `linecolor` accepts a single string **or** an array `["#c1","#c2"]` — array form required for `VECTOR\|GRADIENT` |
| `scale` | Uniform size multiplier (start at 1). On a chart/symbol theme this resizes the symbol; on a separate *label/text overlay* theme (some styles render on-map value text as its own theme layered over the chart, not as part of the chart theme) it resizes that theme's own text — check which theme is actually drawing the visible text before deciding which knob to turn |
| `valuescale` | Size of the value-label text rendered **by the theme that owns it** (e.g. `VALUES`-generated numbers on a CHOROPLETH/chart theme). Not interchangeable with a *different* label-overlay theme's `scale` (see above) — these are separate knobs on separate themes even though both visually affect "the text size" |
| `normalsizevalue` | Data value that maps to "normal" display size. **Higher = SMALLER bubbles** — a larger reference value means most real data values fall below it, so bubbles render smaller. E.g. `"1000"` → smaller bubbles than `"300"`. |
| `gridwidthpx` | Grid cell size for aggregate layers, unitless string (e.g. `"5"`). Canonical form — same name `changeThemeStyle` uses. (`gridwidth: "5px"` is an accepted variant you'll see in existing maps.) |
| `rangecentervalue` | Diverging center; requires EVEN number of colors |
| `ranges` | Explicit class breaks (n+1 values for n colors) |
| `values` | Category list for CATEGORICAL (must be **strings**). These strings are shown **verbatim** as the legend row labels — there's no separate display-label mapping, so write the full human-readable category name here (e.g. `"Ruled misleading / banned"`), not a terse internal code, if the map has a visible legend |
| `align` | Chart anchor: `"left"` `"right"` `"top"` `"bottom"` `"above"` `"below"` |
| `sizepow` | Power for size scaling: radius ∝ value^(1/sizepow). `1` = linear (width ∝ value); `2` = area proportional to value (cartographic standard, flattens apparent contrast); `3` = volume proportional to value (even flatter). Higher = smaller arrows for small values appear relatively larger |
| `rotation` | Rotate chart symbol in degrees (e.g. `35` for a tilted arrow) |
| `rangescale` | Scale factor applied after range computation |
| `aggregationfield` | Field used as aggregation key when `AGGREGATE` is set |
| `titlefield` | Field used as chart title label (overrides binding `title`) |
| `datafields` | Array restricting the tooltip to these fields: `["field1","field2"]` — unlisted fields render empty, see § Tooltip Mustache Reference |
| `textscale` | Scale factor for label text rendered on the chart |
| `boxupper` / `boxlower` | Scale-dependent box visibility threshold, e.g. `"1:250000"` — box shown only when map scale ≤ 1:250k |
| `valuesupper` / `valueslower` | Scale-dependent value label visibility threshold |
| `valuedecimals` | Decimal places for rendered value labels |
| `minvaluesize` | Minimum pixel size below which no chart symbol is drawn |
| `units` | String appended to rendered value labels, e.g. `"%"`, `"€"`, `"km"` |
| `sizefield` | Data column that drives symbol SIZE independently from the `value` (color) field — use with `CATEGORICAL` to combine category color + numeric size on one layer |
| `dopacitypow` | Power curve exponent for `DOPACITY` opacity mapping (default ≈ 1; `2` = quadratic, exaggerates contrast) |
| `dopacityscale` | Multiplier applied after opacity calculation — stretches the opacity range |
| `gridwidthpx` | (see Key Style Properties) supports `"factor"` mode in `changeThemeStyle` for runtime zoom-scaling |
| `shadow` | `"true"` adds a real SVG drop-shadow filter — works on `FEATURE`/`CHOROPLETH` polygons **and** `CHART` symbols/bars (verified in engine source, `maptheme.js` `chartMap`/FEATURE branch — see API_REFERENCE.md § Shadow Properties). Not the same thing as the `SHADOW` token inside a `CHART\|USER` type string, which only triggers a hand-drawn shadow shape in the `pinnacleChart`/`arrowChart` D3 scripts |
| `shadowupper` / `shadowlower` | Scale-gate for the shadow filter only (shape still renders outside the range, just without shadow) |
| `maxshadow` | Cap on simultaneously-shadowed items (perf/crash guard on large point datasets) |

**Trees (street-level) sizing baseline with `|GLOW`:**
- Use this as a reliable starting point for urban tree inventories (diameter in cm):
  - `objectscaling: "dynamic"`
  - `normalSizeScale: "5000"` (street-detail zoom reference)
  - `normalsizevalue: "220"` (higher value keeps bubbles controlled)
  - `scale: 0.32` (reduce apparent size added by `|GLOW`)
- Rule of thumb: with `|GLOW`, start with a **smaller `scale`** than non-glow bubbles.

> Complete style properties, dynamic opacity, diverging scales, categorical color binding → **API_REFERENCE.md § Style Properties**

---

## Runtime Controls (Filters & Layer Toggles)

Interactive controls that modify the map after load. What's available:

- **Filter across layers** — `changeThemeStyle(themeName, "filter:WHERE …", "set")` via `myMap.then(map => …)`; aggregate layers (grids, sparklines) re-aggregate. Every responsive layer needs `name` in `.meta()`.
- **Resize all charts** — `ixmaps.changeThemeStyle(null, null, 'scale:' + v, 'set')` (null = every non-FEATURE theme, no `meta.name` needed) → **RUNTIME_CONTROLS.md**
- **Region selector + zoom** — a `<select>` that filters all named themes and pans/zooms via `myMap.view()`; `<option value="">` is the "show all" sentinel.
- **Toggle visibility** — `ixmaps.hideTheme(name)` / `ixmaps.showTheme(name)` are global, so a user-triggered toggle (button, checkbox) can call them directly without `.then()`. To start a layer **hidden on load**, use `visible: false` in `.style()` — do **not** try to achieve it by calling `hideTheme` from `myMap.then()` at init time (the theme may not exist yet). See RUNTIME_CONTROLS.md § Initially hidden layer.
- **Isolate categories** — `ixmaps.markThemeClass(name, idx)` / `unmarkThemeClass(name, idx)` for clickable legends (idx = position in the `values:` array).
- **Highlight a single item** — `ixmaps.highlightThemeItems(name, itemId)` / `ixmaps.clearHighlight()`; e.g. legend-row hover highlighting its map feature. `itemId` is the full SVG group id `"<layerName>::<lookupValue>"`, not the bare lookup value — passing the bare value silently no-ops.
- **React to zoom/pan/click** — `myMap.on("zoomend moveend click mouseover …", handler)`. `ixmaps.getZoom()` / `getCenter()` are global (no `.then()`); `getBounds()` returns a flat `[swLat, swLng, neLat, neLng]` array.
- **Persist view in URL** — read `lat/lng/zoom` params on init, write back with `history.replaceState` (debounced); wrap (don't overwrite) an existing `htmlgui_onZoomAndPan`.

> ⚠️ `ixmaps.map().changeThemeStyle()` returns `{szMap:null}` and silently no-ops — always go through `myMap.then(map => …)`.
> Full patterns + copy-paste code (filter helper, region selector + overlay CSS, hide/show, mark/unmark, highlight, `.on()` event tables, URL-sync wrapper) → **RUNTIME_CONTROLS.md**

---

## Special Patterns (quick ref)

**Dominant class per record, from several piped fields (e.g. "which age band is this comune's peak?"):**
```javascript
.binding({ lookup: "joinField", value: "class1|class2|class3|...classN", title: "nameField" })
.type("CHOROPLETH|DOMINANT")
.style({ colorscheme: [...N distinct colors], values: ["class1","class2",...,"classN"], showdata: "true" })
```
Picks, **per record**, the field that most exceeds the mean of *that record's own* fields.
> ⚠️ `|PERCENTOFMEAN` answers a different question: it compares each field with **its own mean across all records**. Both render without error → **API_REFERENCE.md § CHOROPLETH|DOMINANT**

**Categorical color binding (pin specific colors to values):**
```javascript
.type("CHART|BUBBLE|CATEGORICAL")
.style({ colorscheme: ["#4fc3f7","#ffb300","#ef5350"], values: ["C","F","R"], showdata: "true" })
```
> ⚠️ **Always use `values`** with CATEGORICAL — without it, ixMaps assigns colors by **order of first occurrence** in the dataset, not by category name. This means color assignments change depending on data order and are unpredictable. `values` is the only reliable way to pin a specific color to a specific category.

**CATEGORICAL + bubble size from a numeric field (color by category AND size by value — single layer):**
```javascript
.binding({ geo: "lat|lon", value: "categoryField", title: "label", size: "numericField" })
.type("CHART|BUBBLE|CATEGORICAL|GLOW")
.style({ colorscheme: ["#4fc3f7","#ffb300","#ef5350"], values: ["C","F","R"], normalsizevalue: "80", showdata: "true" })
```
> Add `size: "numericField"` to `.binding()` to drive bubble radius from a numeric column independently from the category `value` field. This avoids needing a separate `SIZE|VALUES` layer when you want both category color and numeric sizing.
> ⚠️ This is the **only** working way to get size + categorical color on one `BUBBLE` layer — `style.colorfield` looks like the natural fit (it's how CHOROPLETH/VECTOR/DOT do it) but is silently broken for BUBBLE, see Silent Failure Hotspot #22.

**...with the real number displayed too:** add `valuefield: "numericField"` (same field as `binding.size`) to `.style()` and `|VALUES|DTEXT|VALUEBACKGROUND|SUM` to the type. Without it, label and tooltip show the class index → **API_REFERENCE.md § Colored Bubbles with Independent Size and a Real Displayed Value**

**Dynamic opacity from a field:**
```javascript
.type("CHART|BUBBLE|SIZE|DOPACITYMAX")
.binding({ geo: "lat|lon", value: "count", alpha: "density" })
```

**Glow effect:**  add `|GLOW` to any CHART type

**Flows with animated dashes:**  `CHART|VECTOR|BEZIER|POINTER|DASH`

**CHART|USER — custom draw functions:** `userdraw: "arrowChart"` (needs `d3.v3.min.js` + `arrow_chart.js`) or `"pinnacleChart"` (peaks; also needs `chart.js`), all loaded after `ixmaps.js`. Peaks are ~320 px tall by default: set `normalsizevalue` to the largest value and start at `rangescale: 0.35`. Sizing, script URLs, type modifiers, split-winner (A wins / B wins) and rotated arrows → **API_REFERENCE.md § CHART|USER**

**Two themes at the same position:** `.define()` twice on one layer name with **distinct** `meta.name` stacks them. Pre-filter so each feature is in only one dataset → **API_REFERENCE.md § Simultaneous theme stacking**

**Invisible point anchor layer** (centroids that charts snap to): `FEATURE|NOLEGEND` with `colorscheme: ["none"]` **and** `scale: 0`, never `fillopacity: 0` → **API_REFERENCE.md § Invisible point anchor layer**

> Diverging scales → **API_REFERENCE.md § Diverging Scale Properties** · SEQUENCE charts → **§ CHART|SYMBOL|SEQUENCE** · density grids → **EXAMPLES.md § Example 11**
> Complete working examples → **EXAMPLES.md**
> Data preprocessing (data.js) → **DATA_JS_GUIDE.md**
> Symbols/icons → **SYMBOLS_GUIDE.md**
> Computed layers via external libs (Turf.js), weighted KDE heatmap → **EXTENSIONS_GUIDE.md**
> Troubleshooting → **TROUBLESHOOTING.md**

---

## Facet Sidebar (filter panel updated on zoom/pan)

A clickable facet panel that auto-updates on every zoom/pan/filter. Requires three CDN plugins (`format.js`, `facet.js`, `show_facets.js`), a sidebar `<div id="show-facets-div">`, an override of `ixmaps.statistics` (calls `ixmaps.data.getFacets` → `showFacets`), wired via `myMap.on("layerdraw", …)`. Pass `"NONUMERIC"` to `getFacets` for numeric-looking category fields; a facet field matching the theme's `value` binding auto-picks up theme colors.

> Full sidebar HTML/CSS, `ixmaps.statistics` hook, layerdraw wiring, clear-filter, button-style overrides → **FACETS_GUIDE.md**

---

## Overlay Indicator Layer (small status dot on top of main bubbles)

A second `CHART|BUBBLE|CATEGORICAL|NOLEGEND` layer drawn over the main bubbles to show a per-item status flag (risk class, alert state) without touching the primary colors. Add a constant `_dot` size field, filter to only meaningful states, use `scale: ~0.1` + `align: "bottom"`. `NOLEGEND` **must** be in the type string so the layerdraw/statistics handler skips it.

> Full pattern, key rules, define-then-add (`ixmaps.layer(...).define()` + `myMap.layer(theme, "direct")`) → **FACETS_GUIDE.md § Overlay Indicator Layer**

---

## Computed Layers via External Libraries (Turf.js) — e.g. weighted KDE heatmap

Use an external geospatial-JS library (Turf.js, d3-contour, …) to **compute a GeoJSON layer at runtime** from the visible records of an existing theme, then inject it as a normal ixMaps layer. Flagship case: a **weighted KDE "danger index" heatmap** — each point weighted by severity (e.g. `morti*10 + feriti`), Gaussian density on a zoom-adaptive grid, rendered as stacked `turf.isobands` polygons. Capture the map promise (`var _mapPromise = ixmaps.Map(...)`), read `objTheme.objTheme.dbRecords/dbFields` + `indexA/itemA/dbIndexA` for visible rows (coords from lat/lng columns for CSV, or `JSON.parse(rec[iGeo]).coordinates` for topojson), compute, then `_mapPromise.then(api => { api.removeTheme("kde"); api.layer(def); })`. The injected layer needs `FEATURE|CHOROPLETH|SILENT` (CHOROPLETH so the opacity slider's `changeThemeStyle` works) and a **unique `meta.name`**. Sample record indices *before* parsing geometry and debounce the recompute (~300 ms) for performance.

> Runnable scaffold → **template-kde.html** (fill placeholders; edit coordinate extraction + weight expression). Concepts, weight choices, stacked-isoband trick, perf & gotchas, general external-library pattern → **EXTENSIONS_GUIDE.md**

---

## WMS / External Raster Overlays (Copernicus, EEA, Esri REST services)

`type("WMS|IMAGE|NOLEGEND")` with `.data({ server: "…/MapServer/export" })` draws a server-rendered raster.
No `.binding()` needed. Read **EXTENSIONS_GUIDE.md § WMS** before using it; two traps give no error:

- `width` / `height` in the map options **must be pixel strings** (`window.innerWidth + "px"`). With `"100%"` the image loads but is invisible.
- The server must be an Esri REST `export` / `exportImage` endpoint. A true OGC WMS `GetMap` URL does not work.
- The EEA servers can answer 403 to every request; the map then shows only the basemap. Open the URL in a browser before blaming the code.

---

## CSS Conflicts with External Frameworks (Bootstrap etc.)

**Never load Bootstrap 3 alongside ixmaps** — its `.hidden { display:none !important }` silently hides ixmaps' toolbar / tooltip / contextmenu (ixmaps toggles them via inline `style.display`, which `!important` beats). Ship the ~35-line standalone facet CSS instead. On dark basemaps, force `#tooltip` text color. Always run the tooltip/contextmenu class-cleanup inside `myMap.then()`.

> Standalone facet CSS, dark-basemap tooltip fix, tooltip/contextmenu cleanup, attribute-selector fallback → **CSS_INTEROP.md**
