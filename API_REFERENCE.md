# ixMaps API Reference

Complete reference for the ixMaps JavaScript API.

## Table of Contents

1. [Map Constructor](#map-constructor)
2. [Map Methods](#map-methods)
3. [Map Events](#map-events)
4. [Layer Methods](#layer-methods)
5. [Data Configuration](#data-configuration)
6. [Binding Configuration](#binding-configuration)
7. [Style Properties](#style-properties)
8. [Visualization Types](#visualization-types)
9. [Chart Shapes, and Four Ways to Handle Shared Positions](#chart-shapes-and-four-ways-to-handle-shared-positions)
10. [Multi-Variable Charts](#multi-variable-charts)
11. [CHART|SYMBOL|SEQUENCE — Categorical Symbol Stack](#chartsymbolsequence--categorical-symbol-stack)
12. [CHART|SYMBOL|PLOT|LINES — Time-Series Curve Chart](#chartsymbolplotlines--time-series-curve-chart)
13. [CHART|SYMBOL|PLOT|LINES — Curves Anchored to Geo-Points](#chartsymbolplotlines--curves-anchored-to-geo-points-no-grid)
14. [CHART|SYMBOL|PLOT|LINES — Pattern A vs Pattern B](#chartsymbolplotlines--pattern-a-vs-pattern-b-choosing-the-right-shape)
15. [Color Schemes](#color-schemes)
16. [Meta Configuration](#meta-configuration)
17. [Complete API Flow](#complete-api-flow)
18. [Common Property Conflicts](#common-property-conflicts)
19. [View-Dependent Statistics](#view-dependent-statistics--ixmapsdatagetfacets)
20. [Quick Reference Card](#quick-reference-card)
21. [Graticule](#graticule-world-grid-lines)
22. [Time Slider](#time-slider--timefield-in-binding)
23. [Programmatic Time Control](#programmatic-time-control--ixmapssetthemetimeframe)
24. [CHART|USER — Custom Draw Functions](#chartuser--custom-draw-functions)

---

## Map Constructor

### `ixmaps.Map(elementId, options)`

Creates a new map instance.

**Parameters:**
- `elementId` (string) - ID of the HTML element to contain the map
- `options` (object) - Map configuration options

**Options:**
```javascript
{
    mapType: "VT_TONER_LITE",  // Base map style
    mode: "info"                // Enable tooltips on hover
}
```

**Valid mapType values:**
- `"VT_TONER_LITE"` - Clean minimal base map (default)
- `"white"` - Plain white background (use with projections)
- `"OpenStreetMap - Osmarenderer"` - Standard OpenStreetMap
- `"CartoDB - Positron"` - Light CartoDB style (note spaces)
- `"CartoDB - Dark matter"` - Dark CartoDB style (note spaces)
- `"Stamen - terrain"` - Terrain with hill shading

**Valid mapProjection values:**

| Value | Alias | Projection |
|---|---|---|
| *(omit)* | — | Default Web Mercator (Leaflet tiles) |
| `"mercator"` | — | Mercator (SVG, no tile layer) |
| `"winkel"` | — | Winkel Tripel |
| `"equalearth"` | — | Equal Earth |
| `"albersequalarea"` | `"albers"` | Albers Equal-Area Conic |
| `"lambertazimuthalequalarea"` | `"lambert"` | Lambert Azimuthal Equal-Area (EPSG:3035) |
| `"orthographic"` | — | Orthographic (globe view) |

- Lookup is **case-insensitive**; unknown values fall back to Mercator
- `.view({center: {lat, lng}, zoom})` works under every projection — use the object form, not the positional array (see § `.view()`). For world-scale projections use a low `zoom` (0–1)
- Set background color directly in `mapType` (hex or keyword): `mapType: "#0a1929"`, `"dark"`, `"black"`, `"white"` — do **not** use CSS `background` on `#map`
- **Albers only:** `projectionParams` in map options tunes standard parallels / center

**Valid mode values:**
- `"info"` - Show tooltips on mouseover (recommended)
- `"pan"` - Pan/zoom only, no tooltips
- `undefined` - Default behavior

**Example:**
```javascript
ixmaps.Map("map", {
    mapType: "CartoDB - Positron",
    mode: "info"
})
```

---

## Map Methods

Methods called on the map instance (fluent API - chainable).

### `.options(opts)`

Configure map behavior and rendering.

**Parameters:**
```javascript
{
    objectscaling: "dynamic",        // Enable dynamic symbol scaling
    normalSizeScale: "1000000",      // REQUIRED with objectscaling
    basemapopacity: 0.6,             // Base map opacity (0-1)
    flushChartDraw: 1000000          // Rendering speed
}
```

**Key Options:**

**objectscaling** (string)
- `"dynamic"` - Symbols scale with zoom level
- `undefined` - Fixed size symbols
- ⚠️ Only enable this when a theme actually has a per-item value driving size (`binding.size`, or `binding.value` on a `SIZE` type). On a theme with **no** size-driving value — e.g. a `CATEGORICAL` theme where every bubble is meant to be the same fixed size via `style.scale` alone — `objectscaling: "dynamic"` has nothing to scale from, and combined with an extreme `normalSizeScale` (e.g. a world/zoom-1 view) has been observed to silently collapse some (not all) category classes to zero size at the SVG origin, with the legend still showing correct counts throughout. See SKILL.md Silent Failure Hotspot #24. Drop `objectscaling`/`normalSizeScale` from `.options()` entirely for a fixed-size theme.

**normalSizeScale** (string) ⚠️ REQUIRED with objectscaling
- The **map scale denominator** at which charts render at their normal/default size — i.e. the scale part after "1:" in "1:n"
- This is the **starting scale** for zoom-dependent chart sizing: charts grow when zooming in past this scale, shrink when zooming out
- **Set it to match the initial zoom level of the map** so charts appear correctly sized on first load
- Rough zoom → scale reference (web Mercator, mid-latitudes):
  - zoom 4 (continent): `"30000000"`
  - zoom 5 (large country): `"15000000"`
  - zoom 6 (country, e.g. Italy): `"8000000"`
  - zoom 8 (region): `"2000000"`
  - zoom 10 (province/county): `"500000"`
  - zoom 12 (city): `"100000"`
  - zoom 14 (district): `"25000"`
- Larger denominator = charts appear smaller at that zoom; smaller = larger
- ⛔ **NEVER set to `"1"` or any value below ~`"10000"`** — this tilts the entire scaling mechanism and produces wildly oversized or invisible charts at all zoom levels. Always use a geographically meaningful scale denominator.

**featurescaling** (string)
- `"true"` - Scale individual features (points/symbols) relative to each other based on zoom
- Works together with `objectscaling`

**dynamicScalePow** (number/string)
- Exponent controlling how aggressively symbols grow/shrink with zoom when `objectscaling: "dynamic"`
- `"1.0"` - linear scaling
- `"1.8"` - recommended for dense point datasets (symbols grow faster on zoom-in, preventing clutter at low zoom)
- Higher values = more contrast between zoom levels

**basemapopacity** (number)
- Opacity of base map tiles: `0.0` (invisible) to `1.0` (opaque)
- Default: `0.6`

**flushChartDraw** (number)
- `1` - Animate slowly (one chart at a time)
- `100` - Animate medium speed (batches of 100)
- `1000000` - No animation (instant rendering) - recommended

**worksilent** / **loadsilent** (string, `"true"`/`"false"`)
- Suppress the **engine-level** tile/progress UI: `worksilent` gates message dialogs during processing, `loadsilent` gates the tile-loading progress bar. `worksilent` defaults to `true`; `loadsilent` defaults to `false`.
- This is a **different mechanism** from a layer's own "loading ..." splash text in the legend panel (that one is per-layer, suppressed via `NOLEGEND`/`NOINFO` in `.type()` — see § Visualization Types). If a layer already has `NOLEGEND` and you still see loading/progress chrome, it's this engine-level one you need.

**Example:**
```javascript
.options({
    featurescaling: "true",
    objectscaling: "dynamic",
    normalSizeScale: "50000",     // lower value for city-scale maps
    dynamicScalePow: "1.8",       // aggressive zoom scaling for dense data
    basemapopacity: 0.7,
    flushChartDraw: 1000000
})
```

### `.view(config)`

Set initial map view (center and zoom). Works with every projection, including the SVG ones.

**Always use the object form:**
```javascript
{
    center: { lat: 42.5, lng: 12.5 },  // Center coordinates
    zoom: 6                             // Zoom level (1-18)
}
```

**Example:**
```javascript
.view({
    center: { lat: 40.7128, lng: -74.0060 },  // New York City
    zoom: 11
})
```

> ℹ️ A positional array form `.view([lat, lng], zoom)` also works and you may encounter it in
> older code — but **do not write it**. Its order is `[lat, lng]`, the opposite of GeoJSON's
> `[lng, lat]`, so a transposed pair silently centres the map in the wrong place with no error.
> The named `center: {lat, lng}` keys make that mistake impossible.

**Zoom levels guide:**
- `1-3` - World/continent view
- `4-6` - Country view
- `7-10` - Region/state view
- `11-14` - City view
- `15-18` - Street/building view

> ⚠️ **Default (tiled Web Mercator) world maps: check pixel width, don't trust "1-3" blindly when
> data spans most of the globe.** The default map (no `mapProjection` set) is a single non-repeating
> Leaflet tile layer `256 * 2^zoom` px wide. If that's narrower than the actual viewport, the world
> renders once with margin and everything is visible — but if it's wider, only the portion around
> `center` shows and points far from center (in longitude) get silently cut off at the edge, with no
> error. This bites specifically when data spans close to the full 360° (e.g. a dataset with points
> in both the Americas and Asia/Australia): zoom 2-3 (the "world view" range above) can already be
> too high for a typical viewport. Rule of thumb: pick `zoom` so `256 * 2^zoom ≲` viewport width in
> px — for a ~700-800px-wide pane that's usually `zoom: 1`, not 2-3. When in doubt, compute it from
> the data's actual longitude range rather than guessing, and verify by checking that every expected
> element renders (§ Render Contract stage 6), not just that the map "looks like a world map."
> (SVG world projections — `equalearth`, `orthographic`, etc. — don't have this failure mode; they
> already use `zoom: 0-1` per § Projections above.)

### `.legend(title)`

Set a custom legend title **at the map level**, replacing the entire legend body.

> ⚠️ **Do not use this to set a map title if the map has a CATEGORICAL legend you want to keep.**
> `.legend(title)` replaces the whole legend panel the default renderer builds — it does **not**
> compose with the auto-generated color-swatch rows, it removes them. For a title that coexists
> with the auto swatches (the common case), use `.title(text)` on the **layer** instead, plus
> `meta.snippet`/`meta.description` for subtitle/description text — see § Legend Title, Snippet &
> Description and SKILL.md's Critical Rule 11. Reserve `.legend(title)` for a map with no
> CATEGORICAL theme (nothing to preserve) or when a fully custom legend body is genuinely wanted.

**Parameters:**
- `title` (string) - Legend title text

**Example:**
```javascript
.legend("Population by Region")   // only if there's no CATEGORICAL swatch legend to preserve
```

**Notes:**
- Call after `.view()` and before `.layer()`
- Omit to hide legend

### `.layer(layerDefinition)`

Add a data layer to the map.

**Parameters:**
- `layerDefinition` - Layer object created with `ixmaps.layer()`

**Example:**
```javascript
.layer(
    ixmaps.layer("layer_id")
        .data({...})
        .binding({...})
        .type("...")
        .style({...})
        .meta({...})
        .title("...")
        .define()
)
```

**Notes:**
- Can chain multiple `.layer()` calls for multi-layer maps
- Each layer must have unique ID

---

## Map Events

Subscribe to map and feature events with `myMap.on(event, handler)`.

### View events

| Event | Fires when |
|-------|-----------|
| `viewchange` (alias `zoompan`) | Any zoom or pan |
| `zoomend` | Zoom level changed |
| `moveend` | Map panned without zoom change |

```javascript
var _timer = null;
myMap.on("viewchange", function() {
    clearTimeout(_timer);
    _timer = setTimeout(syncURL, 400);   // debounce URL sync
});
```

**Inside handlers** — call `ixmaps.getZoom()` / `ixmaps.getCenter()` directly (no `.then()` needed). Use `myMap.then(api => ...)` only when you need to call `api.changeThemeStyle()` or `api.getBounds()`.

### Feature (item) events

| Event | Fires when | Handler receives |
|-------|-----------|-----------------|
| `mouseover` / `itemover` | Pointer enters a feature | `{ szId, id, theme, szMap }` |
| `mouseout` / `itemout` | Pointer leaves a feature | same |
| `click` / `itemclick` | Feature clicked | same |

`szId` = full compound id `"themeId::itemKey"` · `id` = item key only · `theme` = layer id

```javascript
myMap.on("click",     function(e) { showDetail(e.id); });
myMap.on("mouseover", function(e) { highlight(e.id); });
myMap.on("mouseout",  function()  { clearHighlight(); });
```

### Lifecycle events

| Event | Fires when |
|-------|-----------|
| `ready` / `mapready` | SVG engine fully loaded |
| `layerdraw` / `drawtheme` | A layer finishes rendering |
| `layeradd` / `newtheme` | A layer is created |
| `layerremove` / `removetheme` | A layer is removed |

**`layerdraw` — standard pattern with guards:**

```javascript
myMap.on("layerdraw", function(e) {
    var themeObj = ixmaps.getThemeObj(e.id);
    if (!themeObj || !themeObj.fVisible) return;
    // skip helper layers that should not trigger stats or UI updates
    if (themeObj.szFlag && themeObj.szFlag.match(/SILENT|NOLEGEND/)) return;
    // → safe to call getFacets, update counters, show/hide panels here
});
```

> ⚠️ `FEATURE|SILENT` and `CHART|...|NOLEGEND` layers **do fire `layerdraw`** — always add the `szFlag` guard or your stats/UI code will run on the wrong layer and produce incorrect counts.

**`getBounds()` inside handlers** — returns a flat 4-element array `[swLat, swLng, neLat, neLng]`, NOT a Leaflet `LatLngBounds`. Always guard: `if (!bounds || bounds.length !== 4) return;`

---

## Layer Methods

Methods called on layer objects created with `ixmaps.layer(id)`.

### `ixmaps.layer(id)`

Create a new layer.

**Parameters:**
- `id` (string) - Layer/geometry-bucket name. **Not necessarily unique** — a FEATURE base and the overlays reusing its geometry share the same `id`; a standalone CHART layer with its own geo data can use any arbitrary name. The *unique* theme identity is `meta.name` (see warning below), which must be a **different** string from `id`.
- `flag` (string, optional) - Fluency flag for adding/replacing a theme: `"direct"` (aliases `"fast"`, `"silent"`) suppresses the loading spinner, status messages, and the intermediate render flash during a theme swap. It does **not** decide whether a replace happens (that's `meta.name`); it only makes the transition smooth. Also accepted as a `changeThemeStyle` mode.

**Returns:** Layer object (chainable). Called as `ixmaps.layer(id)` it defines a theme **without** adding it to the map and returns the theme object; `myMap.layer(themeObj, flag)` then adds it.

**Method chain order (IMPORTANT):**
1. `.data()` - Define data source
2. `.binding()` - Map data fields
3. `.filter()` - Optional data filter
4. `.type()` - Visualization type
5. `.style()` - Visual styling
6. `.meta()` - Metadata/tooltips
7. `.title()` - Layer title
8. `.define()` - Finalize

### `.data(config)`

Define the data source.

**For inline data (JSON):**
```javascript
.data({
    obj: dataArray,
    type: "json"
})
```

**For external file (URL):**
```javascript
.data({
    url: "https://example.com/data.csv",
    type: "csv"  // or "json", "geojson", "topojson"
})
```

**Supported types:**
- `"json"` - JSON array
- `"jsonl"` - JSON line array
- `"csv"` - Comma-separated values
- `"geojson"` - GeoJSON format
- `"topojson"` - TopoJSON format
- `"parquet"` - Parquet format
- `"geoparquet"` - GeoParquet format
- `"geopackage"` - GeoPackage format
- `"gpck"` - GeoPackage format
- `"flatgeobuf"` - FlatGeoBuf format
- `"fgb"` - FlatGeoBuf format
- `"geobuf"` - GeoBuf format
- `"pbf"` - GeoBuf format

**Optional `name` — sharing one dataset across themes:**

`name` labels the in-memory JavaScript data object.
- **Omitted** → ixMaps generates a unique id and **each theme keeps its own copy** of the data.
- **Same `name` on two or more themes** → they **share a single loaded/parsed data object** instead of fetching/parsing it again (pair with `cache: "true"` for `query`/`process` sources).

```javascript
// Both themes load the dataset once and share it:
myMap.layer("a").data({ url: "data.csv", type: "csv", name: "shared" }) … .define();
myMap.layer("b").data({ url: "data.csv", type: "csv", name: "shared" }) … .define();
```

> This is the **data-source** name — completely separate from the layer name and from `meta.name` (Rule 24). It only controls data-object reuse.

**This also applies to a single theme redefined repeatedly over time** — e.g. a Year/Age/Sex-style control panel that calls `.data({ url: DATA_URL, type: "csv" }).binding(...).define()` again on every change (§ Animated/Timeseries Maps, Multi-Layer Join Pattern · B). It's easy to read this section as being only about *multiple simultaneous* themes and skip `name`+`cache:"true"` on a redraw function's single `.data({url:...})` call, since the URL never changes between calls — but without them, **every redraw re-fetches and re-parses the whole file from scratch**, confirmed via console timing at ~450ms per redraw for a real CSV vs ~5-15ms once `name`+`cache:"true"` let ixmaps reuse the already-parsed table. This also means code that reads `ixmaps.getThemeObj(name).objTheme.dbFields/dbRecords` synchronously right after that `.define()` (e.g. a custom click/hover panel) can race an in-flight reload and see stale or missing data — see SKILL.md Silent Failure Hotspot #27. The cleanest option for a redraw function is often to fetch/parse the data **once** yourself and pass the cached result back in via `obj:` on every subsequent `.define()`, rather than `url:` — the pattern SKILL.md's own swappable-theme example uses.

> ⚠️ **`name`+`cache:"true"` is not a blanket default for every `.data()` call** — add it deliberately wherever a `.data({url:...})` genuinely gets reloaded for the same source (the redraw/animated/swappable pattern above), not as a habit applied everywhere. Two failure modes in opposite directions: (1) on a theme defined only **once**, it's inert boilerplate — there's no second load to skip, so it does nothing; (2) more importantly, `name` is a manually-chosen cache key — if two `.data()` calls that are meant to load **different** data (different `url`, or the same `url` filtered/queried differently upstream) end up sharing the same `name`, ixmaps silently serves the first one's cached object to the second instead of loading its own data. No error, no warning, just the wrong dataset behind a theme that looks like it loaded fine — see Silent Failure Hotspot #30. Scope every `name` to one specific data source, never a generic reused label like `"data"` or `"popData"` copied across unrelated layers.

**For programmatic multi-source loading (`query` + `ixmaps.setExternalData`):**

Use this pattern when you need to load multiple files, merge them, and/or transform the combined result before handing it to the layer. The `query` property takes a function string (like `process`); the function receives a `themeObj` and an `options` object and must call `ixmaps.setExternalData(table, options)` to inject the final Data.Table.

```javascript
var loadData = function(themeObj, options) {
    Data.provider()                // ✅ preferred form; Data.broker() / new Data.Broker() are deprecated
        .addSource("https://example.com/data_2022.csv.gz", "csv")
        .addSource("https://example.com/data_2023.csv.gz", "csv")
        .addSource("https://example.com/data_2024.csv.gz", "csv")
        .load(function(dataA) {   // .realize() is an older alias for the same method
            // Keep only needed columns (saves memory with large datasets)
            for (var i = 0; i < dataA.length; i++) {
                dataA[i] = dataA[i].subtable({ fields: ['lat', 'lon', 'category', 'value'] });
            }
            // Merge all tables into dataA[0]
            dataA[0].append(dataA[1]);
            dataA[0].append(dataA[2]);

            // Optionally transform columns in place
            dataA[0].column("category").map(function(v) {
                if (v == 1) return "Low";
                if (v == 2) return "Medium";
                if (v == 3) return "High";
                return v;
            });

            // REQUIRED: inject the merged table into the layer
            options.type = "dbtable";
            ixmaps.setExternalData(dataA[0], options);
        });
};

myMap.layer("accidents")
    .data({
        name: "themeDataObj",      // fixed name — tells ixmaps to expect external data
        query: loadData.toString(), // serialized function string
        cache: "true"              // cache so shared layers reuse the same load
    })
    .binding({ position: "lat|lon", value: "value", title: "category" })
    .type("CHART|BUBBLE|SIZE|VALUES|CATEGORICAL|AGGREGATE|COUNT|RECT")
    .style({ ... })
    .define();
```

**Key points:**
- `name: "themeDataObj"` — fixed sentinel name; tells ixmaps the data comes via `setExternalData`
- `query: fn.toString()` — serialized function string; the function receives `(themeObj, options)` and must call `ixmaps.setExternalData(data, options)` when ready
- **`options.type` must be set before calling `setExternalData`** — two valid values:
  - `options.type = "dbtable"` — when passing a Data.js table (from `Data.provider().load()`)
  - `options.type = "json"` — when passing a plain JSON array of objects (e.g. from `fetch()` + manual CSV parse)
- `ixmaps.setExternalData(data, options)` — injects the data into the waiting layer
- `cache: "true"` — multiple layers sharing the same `name` reuse one load (efficient for overlays)
- Use `subtable({ fields: [...] })` before `append()` to discard unneeded columns — critical for memory when merging millions of rows
- `Data.Broker` is the right tool for Data.js tables; use `fetch()` + manual parse for multi-source CSV with custom transformations

**Pattern: multi-CSV fetch with custom parsing (e.g. semicolon-delimited, European decimals):**
```javascript
var loadData = function(themeObj, options) {
    var csvUrls = { "2020": "https://...", "2021": "https://..." };

    function parseCSV(text, anno) {
        var lines = text.split('\n');
        var sep = lines[0].indexOf(';') >= 0 ? ';' : ',';
        var header = lines[0].split(sep).map(function(h) { return h.trim(); });
        var latIdx = header.findIndex(function(h) { return /^latitud/i.test(h); });
        var lonIdx = header.findIndex(function(h) { return /^longitud/i.test(h); });
        var records = [];
        for (var i = 1; i < lines.length; i++) {
            var cols = lines[i].split(sep);
            var lat = parseFloat((cols[latIdx] || '').replace(',', '.'));  // fix EU decimals
            var lon = parseFloat((cols[lonIdx] || '').replace(',', '.'));
            if (!isNaN(lat) && !isNaN(lon)) records.push({ lat, lon, anno });
        }
        return records;
    }

    var annos = Object.keys(csvUrls), allRecords = [], loaded = 0;
    annos.forEach(function(anno) {
        fetch(csvUrls[anno]).then(function(r) { return r.text(); }).then(function(text) {
            allRecords = allRecords.concat(parseCSV(text, anno));
            if (++loaded === annos.length) {
                options.type = "json";                   // ← plain JSON array
                ixmaps.setExternalData(allRecords, options);
            }
        });
    });
};

myMap.layer("sinistri")
    .data({ name: "sinistriData", query: loadData.toString(), cache: "true" })
    .binding({ position: "lat|lon", value: "anno" })
    ...
    .define();
```
⚠️ **The function must be entirely self-contained** (no closure variables) because `.toString()` serialises only the function body — any variables referenced from an outer scope will be `undefined` when ixmaps evaluates the serialised string.

---

### `.binding(config)` ⚠️ REQUIRED

Map data fields to map properties.

**For point data (lat/lon):**
```javascript
.binding({
    geo: "lat|lon",         // Separate fields
    // OR geo: "coordinates" // Single field
    value: "fieldname",     // Data value (optional for dots)
    title: "titlefield"     // Display name
})
```

**For GeoJSON/TopoJSON:**
```javascript
.binding({
    geo: "geometry",
    value: "$item$",        // For simple features
    // OR value: "fieldname" // For categorical coloring
    title: "NAME_ENGL"      // Property name directly
})
```

**For aggregation:**
```javascript
.binding({
    geo: "lat|lon",
    value: "$item$",  // Count items, not sum
    title: "location"
})
```

**Key points:**
- `geo` - Geographic coordinates
  - Point data: `"lat|lon"` or single field
  - Geometry: `"geometry"`
- `value` - Data values to visualize
  - Use `"$item$"` for: GeoJSON features, aggregation counts
  - Use field name for: sizing, categorical coloring
  - Omit for: simple uniform dots
- `title` - Display name in tooltips
  - GeoJSON: reference properties directly, no "properties." prefix

### `.filter(expression)` (Optional)

Filter data before visualization.

**Examples:**
```javascript
.filter("WHERE value > 100")
.filter("WHERE year == 2024")
.filter("WHERE CNTR_CODE == \"IT\"")       // string value — escaped " inside JS string
.filter("WHERE category == \"Active\"")    // NEVER use single quotes for string values!
```

**String value quoting rules:**
- ⚠️ **NEVER use single quotes `'`** — they are NOT string delimiters in ixMaps filters; they become part of the matched value and produce no matches
- Unquoted (no spaces): `.filter("WHERE code == IT")`
- Quoted (explicit / spaces): use escaped double quotes → `.filter("WHERE name == \"New York\"")`

**⚠️ `OR` is not implemented — only `AND` chaining actually works, and `OR` fails silently.**
Verified directly in the engine source (`maps/svg/js/maptheme.js`, the filter tokenizer): after
parsing one `field op value` clause, the loop only continues if the next token is literally
`"AND"` — anything else (including `"OR"`) breaks the loop immediately, silently discarding every
clause after it. The code comment even says so: `// only 'AND' combination (OR tdb)` ("to be
done" — never implemented). Confirmed empirically: a 6-clause `CNTR_ID == "A" OR CNTR_ID == "B"
OR ...` filter matched **only** the first clause (`A`) — no error, no warning, `theme done` logs
normally, and the other 5 records were just silently absent.
```javascript
// ❌ BROKEN — only the first clause ("NL") ever matches; the rest are silently dropped
.filter('WHERE CNTR_ID == "NL" OR CNTR_ID == "CH" OR CNTR_ID == "FR"')

// ✅ Excluding a set works fine — <> chained with AND is fully supported
.filter('WHERE CNTR_ID <> "NL" AND CNTR_ID <> "CH" AND CNTR_ID <> "FR"')
```
To select a **set** of values (the inverse — an inclusion list, which needs real `OR` semantics),
`.filter()` cannot do it at all. Instead, filter the source data yourself before it reaches
ixMaps:
- **GeoJSON/JSON data**: fetch it yourself, filter the `features`/rows in plain JS, then pass
  the filtered result via `.data({ obj: filteredData, type: "geojson" })` (or `"json"`).
- **TopoJSON data**: the same client-side approach needs a TopoJSON→GeoJSON conversion your page
  would have to do itself — simpler to fetch the **GeoJSON** twin of the same dataset instead (a
  GISCO topojson URL's `/topojson/….json` path segment has a matching `/geojson/….geojson` one)
  and filter that, rather than fighting the engine's own topojson loader.

### `.type(vizType)`

Specify visualization type.

**Point data types:**
- `"CHART|DOT"` - Uniform dots
- `"CHART|DOT|CATEGORICAL"` - Categorical dots
- `"CHART|BUBBLE|SIZE"` - Sized bubbles, **no labels** (preferred default)
- `"CHART|BUBBLE|SIZE|VALUES"` - Sized bubbles **with numeric value labels** rendered inside each circle (`VALUES` activates the text)
- `"CHART|PIE"` - Pie charts
- `"CHART|BAR|VALUES"` - Bar charts
- `"CHART|BAR|STACKED"` - Stacked/grouped bar charts; add `|SIZE|GRID|BOX|VALUES` for full display
  - `gridx: N` in `.style()` — values per bar group (e.g. `gridx:2` → 2 stacked segments per bar)
  - `colorscheme` array maps to binding `value` array in the same order
- `"CHART|BUBBLE|SIZE|AGGREGATE"` - Density grid (circles, sized by count)
- `"CHART|SYMBOL|AGGREGATE|RECT|SUM|GRIDSIZE"` + `symbols:"square"` - Density grid (filled squares)
- `"CHART|VECTOR|BEZIER|POINTER"` - Directional flow arrows (origin → destination)

**GeoJSON/TopoJSON types:**
- `"FEATURE"` - Simple features (boundaries/shapes only)
  - **Line geometry:** `colorscheme` sets the stroke/line color — `linecolor` is overridden and has no effect. Color-class arrays in `colorscheme` apply as line-color classes. Use `colorscheme: ["none"]` to hide lines entirely (array form preferred; a bare string works only for a single color).
  - **Polygon geometry:** `colorscheme` sets the **fill color** (single value or array for color classes); `linecolor` sets the **border/outline color**. Use `fillopacity` for fill transparency and `linewidth` for border thickness.
- `"FEATURE|CHOROPLETH"` - Numeric choropleth
- `"FEATURE|CHOROPLETH|EQUIDISTANT"` - Equal intervals
- `"FEATURE|CHOROPLETH|QUANTILE"` - Quantile breaks
- `"FEATURE|CHOROPLETH|QUANTILE|VALUES|DTEXT"` - Quantile choropleth with sized value labels on regions
  - `|VALUES` — renders value labels; `|DTEXT` — makes those labels properly sized
- `"FEATURE|CHOROPLETH|CATEGORICAL"` - Category choropleth
- `"CHOROPLETH|QUANTILE|DOPACITYMAX"` - Dynamic opacity (varies transparency by data values)
- `"CHOROPLETH|QUANTILE|DOPACITYMINMAX"` - Dynamic opacity highlighting min/max extremes

**Type Modifier: DOPACITYMAX**

Adds dynamic opacity to choropleth maps based on data values, creating linear opacity gradient from low to high.

**Usage:**
```javascript
.type("CHOROPLETH|QUANTILE|DOPACITYMAX")
```

**Requires style properties:**
- `dopacitypow`: Interpolation curve power (default: 1)
- `dopacityscale`: Opacity intensity multiplier (default: 1)

**Effect:** High values become more opaque, low values more transparent, creating visual hierarchy.

See SKILL.md "Dynamic Opacity (DOPACITYMAX)" for detailed documentation and examples.

**Type Modifier: DOPACITYMINMAX**

Adds dynamic opacity with U-shaped curve that highlights both minimum AND maximum values while fading mid-range values.

**Usage:**
```javascript
.type("CHOROPLETH|QUANTILE|DOPACITYMINMAX")
```

**Requires style properties:**
- `dopacitypow`: U-curve steepness (default: 1)
- `dopacityscale`: Opacity intensity multiplier (default: 1)

**Effect:** Both low and high values become opaque (prominent), mid-range values become transparent (fade), creating outlier emphasis.

**Use cases:**
- Outlier detection (quality control, anomalies)
- Diverging data (temperature hot/cold, sentiment positive/negative)
- Performance extremes (best and worst performers)
- Deviation from norm (above/below target)

See SKILL.md "Dynamic Opacity - Min/Max Variant (DOPACITYMINMAX)" for detailed documentation and examples.

**Type: VECTOR (Flow Visualization)**

Creates directional arrows showing flows between geographic locations.

**Usage:**
```javascript
.type("CHART|VECTOR|BEZIER|POINTER")
```

**Requires binding properties:**
- `position`: Origin/source location field
- `position2`: Destination/target location field

**Common modifiers:**
- `BEZIER`: Smooth curved arrows (vs straight lines)
- `POINTER`: Adds arrowheads showing direction
- `DASH`: Animated flowing dashes along flow direction
- `GRADIENT`: Gradient color from origin to destination — **color must be set via `linecolor: ["#from","#to"]` array, NOT `colorscheme`**
- `GAP`: Leaves a gap at the arrowhead so it doesn't overlap the destination symbol
- `NOSCALE`: Constant arrow thickness (doesn't scale with zoom)
- `AGGREGATE`: Combines multiple flows between same origin-destination
- `SUM`: Sums values when aggregating (use with AGGREGATE)

**Binding — two patterns:**

*Direct lat/lon (preferred for point data):*
```javascript
.binding({ position: "olat|olon", position2: "dlat|dlon", value: "flow_value", title: "name" })
```

*Region/feature name (when a FEATURE base layer is loaded):*
```javascript
.binding({ position: "origin_region", position2: "destination_region", value: "flow_value" })
```

**Style properties:**
- `sizefield`: Field name for arrow thickness (e.g., `"value"`)
- `normalsizevalue`: Data value that maps to normal thickness (higher = thinner lines)
- `rangescale`: Thickness variation range (typical: 3–10)
- `colorfield`: Field for per-arrow categorical color (use with `colorscheme` + `values`)
- `linecolor`: Single string for uniform color; array `["#c","#c"]` for `|GRADIENT`
- Use `fillopacity`, NOT `opacity`

**Example — lat/lon flows with gradient:**
```javascript
.binding({ position: "olat|olon", position2: "dlat|dlon", value: "share", title: "country" })
.type("CHART|VECTOR|BEZIER|POINTER|DASH|GRADIENT|GAP")
.style({
    linecolor:       ["#c0392b", "#2980b9"],  // gradient: red → blue
    sizefield:       "share",
    normalsizevalue: 50,
    fillopacity:     0.85,
    showdata:        "true"
})
```

**Example — simple black flows:**
```javascript
.binding({ position: "olat|olon", position2: "dlat|dlon", value: "share", title: "country" })
.type("CHART|VECTOR|BEZIER|POINTER|DASH|GAP")
.style({
    linecolor:       "#222",
    sizefield:       "share",
    normalsizevalue: 50,
    fillopacity:     0.85,
    showdata:        "true"
})
```

See SKILL.md "Flow Visualization (VECTOR)" and EXAMPLES.md "Flow Visualization Examples" for complete documentation.

**ixmaps-gl only — flow tree (`TREE`) and flow dashes** (flat ignores these; check with `npx ixmaps-grammar --engine gl page.html`):
```javascript
// many origins -> one hub, merged into a flow tree: each segment carries everything upstream
.binding({ position: "lat|lon", position2: "lat2|lon2", size: "commuters" })
.type("CHART|VECTOR|TREE|DASH|SIZE")
.style({
    treebias:        0.5,    // 0 merges most, ~1 a shortest-path star (default 0.5)
    treebiasfar:     0.3,    // factor of treebias at the farthest origin: far origins merge more (1 = same for all)
    sizepow:         2,      // width = linewidth * (cumulative size / normalsizevalue)^(1/sizepow), no minimum share
    normalsizevalue: 20000,  // the cumulative size that draws at the full line width
    maxcharts:       5000,   // only the biggest n segments of the view
    twinbow:         0.05,   // the two opposite flows of a pair bow apart (a part of their length); lanes: true shifts them instead
    dashunits:       "px", dashlength: 30, dashgap: 2, dashspeed: 2, linecap: "round"   // flow dashes (also on plain VECTOR/BEZIER)
})
```
`dash: false` draws a `DASH` theme solid and `dash: true` dashes one without the flag, live with `changeThemeStyle`.
`dynamicscalepow` sets the dynamic object-scaling exponent for one theme only (steeper bubbles, gentler lines).
Straight flow lines: `BEZIER` with a low `rangescale` (the bow, default 5; 0-1 is nearly straight).

**Notes:**
- Point types MUST include `CHART|` prefix
- Add `|AGGREGATE` for density visualization
- Add `|CATEGORICAL` for category-based coloring

### `.style(properties)` ⚠️ REQUIRED

Visual styling properties.

**Must include:**
```javascript
.style({
    colorscheme: ["#0066cc"],  // Colors array
    showdata: "true",          // REQUIRED - enables data display
    // ... other properties
})
```

See [Style Properties](#style-properties) section for all options.

### `.meta(config)` ⚠️ REQUIRED

Metadata and tooltip configuration.

**Default (always include):**
```javascript
.meta({
    tooltip: "{{theme.item.chart}}{{theme.item.data}}"
})
```

**Custom HTML tooltip:**
```javascript
.meta({
    tooltip: "<h3>{{FIELD_NAME}}</h3><p>{{OTHER_FIELD}}</p>"
})
```

See [Meta Configuration](#meta-configuration) section for details.

### `.title(text)`

Set layer title (shown in legend).

**Example:**
```javascript
.title("Population by City")
```

### `.define()`

Finalize layer definition (REQUIRED at end of chain).

**Example:**
```javascript
.define()
```

---

## Data Configuration

### Inline Data Format

**JSON array:**
```javascript
const data = [
    { name: "Rome", lat: 41.9, lon: 12.5, population: 2870500 },
    { name: "Milan", lat: 45.5, lon: 9.2, population: 1378000 }
];

.data({ obj: data, type: "json" })
```

**Required fields:**
- Geographic: `lat`/`lon` or combined coordinate field
- Optional: value fields for sizing/coloring
- Optional: title/name field for tooltips

### External Data Sources

**CSV file:**
```javascript
.data({
    url: "https://example.com/data.csv",
    type: "csv"
})
```

**GeoJSON file:**
```javascript
.data({
    url: "https://example.com/regions.geojson",
    type: "geojson"
})
```

**Inline GeoJSON (computed at runtime — e.g. Turf.js output):**
```javascript
// ⚠️ key is obj: — using data: silently fails
.data({ obj: myFeatureCollection, type: "geojson" })
```

**TopoJSON file:**
```javascript
.data({
    url: "https://example.com/countries.json",
    type: "topojson"
})
```

**CSV format example:**
```csv
name,lat,lon,population
Rome,41.9028,12.4964,2870500
Milan,45.4642,9.1900,1378000
```

### Data Preprocessing with `process`

The `process` property allows you to transform data **after loading but before visualization**. This is useful for:
- Adding computed columns (categories, derived values, parsed sub-fields)
- Standardizing or transforming existing column values
- Filtering records
- Enriching data before binding

**Syntax:**
```javascript
// IMPORTANT: process requires STRING representation of function
.data({
    url: "data.csv",
    type: "csv",
    process: functionName.toString()  // ← Convert function to string!
})
```

**Preprocessing function signature:**
```javascript
function preprocessData(data) {
    // data: a Data.Table object — NOT a plain array
    // Use data.addColumn(), data.column(), data.filter(), etc.

    data.addColumn({ source: 'existingField', destination: 'newField' }, function(value, row) {
        return transformedValue(value);
    });

    return data;  // Return the Data.Table
}
```

> ❌ **Do NOT use** `data.forEach(record => {...})` — `data` is a **Data.Table**, not an array.
> ✅ Use `data.addColumn()`, `data.column().map()`, `data.filter()`, `data.select()`.
> See `DATA_JS_GUIDE.md` for the full Data.Table API reference.

**Example 1: Extract fields from a nested JSON column**

When the API returns nested objects (e.g. `{ "current": { "temperature": 25, "humidity": 60 } }`):
```javascript
var extractFields = function(data) {
    data.addColumn({ source: 'current', destination: 'temperature' }, function(c, row) {
        return c ? Math.round(c.temperature || 0) : 0;
    });
    data.addColumn({ source: 'current', destination: 'humidity' }, function(c, row) {
        return (c && c.humidity != null) ? c.humidity.toFixed(1) : '-';
    });
    return data;
};

myMap.layer("weather")
    .data({ url: apiUrl, type: "json", process: extractFields.toString() })
    .binding({ position: "latitude|longitude", value: "temperature", title: "city" })
    .type("CHART|BUBBLE|SIZE|VALUES")
    .define();
```

**Example 2: Add a computed category column**
```javascript
var addCategory = function(data) {
    data.addColumn({ source: 'aqi', destination: 'category' }, function(v, row) {
        if (v <= 20)  return 'Good';
        if (v <= 40)  return 'Fair';
        if (v <= 60)  return 'Moderate';
        if (v <= 80)  return 'Poor';
        if (v <= 100) return 'Very Poor';
        return 'Extremely Poor';
    });
    return data;
};
```

**Example 3: Standardize an existing column in place**

Use `data.column('name').map(fn)` to transform values in place (no new column added):
```javascript
var standardizeRegions = function(data) {
    data.column('region').map(function(value, row, index) {
        if (value === 'EMILIA ROMAGNA')     return 'EMILIA-ROMAGNA';
        if (value === 'TRENTINO ALTO ADIGE') return 'TRENTINO-ALTO ADIGE';
        return value;
    });
    return data;
};

myMap.layer("regions")
    .data({
        url: "https://example.com/data.csv",
        type: "csv",
        process: standardizeRegions.toString()
    })
    .binding({ lookup: "region", value: "population" })
    .type("CHOROPLETH")
    .define();
```

**Example 4: Add a row-index column (using closure counter)**

`addColumn` callbacks do not receive row index — use a closure counter:
```javascript
var addNames = function(data) {
    var names = ['Roma', 'Milano', 'Napoli', 'Torino'];
    var i = 0;
    data.addColumn({ destination: 'city' }, function(row) {
        return names[i++] || '';
    });
    return data;
};
```

**Example 5: Combine two source columns into one**
```javascript
var combineFields = function(data) {
    data.addColumn({ source: ['first_name', 'last_name'], destination: 'full_name' },
        function(first, last, row) {
            return first + ' ' + last;
        }
    );
    return data;
};
```

**Key Points:**
- ✅ `data` is a **Data.Table** — use `data.addColumn()`, `data.column()`, `data.columnIndex()`
- ✅ `addColumn({ source: 'field', destination: 'newField' }, fn)` — `fn(sourceValue, row)`
- ✅ `addColumn({ source: ['f1','f2'], destination: 'out' }, fn)` — `fn(v1, v2, row)` for multi-source
- ✅ `addColumn({ destination: 'out' }, fn)` — no source → `fn(row)` only (use closure counter for index)
- ✅ `column('name').map(fn)` — `fn(value, row, index)`, transforms column in place
- ✅ `data.filter(fn)` — keep rows where `fn(row)` is truthy
- ✅ `data.select('WHERE "col" = "val"')` — SQL-like filtering
- ✅ `data.json()` — convert to array of plain objects (useful for debugging)
- ✅ **CRITICAL:** Use `.toString()` to convert function to string: `process: myFunc.toString()`
- ❌ Do NOT use `data.forEach(...)` — Data.Table is not a plain array
- ❌ Do NOT use `data.column('x').index` — use `data.columnIndex('x')` instead

**Common Use Cases:**
1. **Nested object extraction**: Unpack `current.temperature` into a top-level `temperature` column
2. **Computed categories**: Map numeric ranges to string labels
3. **Name standardization**: Fix spelling variations, change case
4. **Derived fields**: Combine, calculate, or classify values
5. **Record filtering**: Remove incomplete or out-of-range rows

---

## Binding Configuration

Complete binding reference.

### Point Data Binding

**Simple dots (no values):**
```javascript
.binding({
    geo: "lat|lon",
    title: "name"
})
```

**Sized by values:**
```javascript
.binding({
    geo: "lat|lon",
    value: "population",
    title: "name"
})
```

**Categorical coloring:**
```javascript
.binding({
    geo: "coordinates",  // Single field with lat,lon
    value: "category",   // Color by this field
    title: "name"
})
```

**Aggregation (count):**
```javascript
.binding({
    geo: "lat|lon",
    value: "$item$",  // Count items
    title: "location"
})
```

### GeoJSON/TopoJSON Binding

**Simple features:**
```javascript
.binding({
    geo: "geometry",
    value: "$item$",
    title: "NAME_ENGL"  // Property directly
})
```

**Categorical coloring:**
```javascript
.binding({
    geo: "geometry",
    value: "region_type",  // Color by this field
    title: "name"
})
```

**Key differences from point data:**
- Always use `geo: "geometry"`
- Use `value: "$item$"` for simple features
- Use `value: "fieldname"` for categorical coloring
- Reference properties directly (no "properties." prefix)

**Silent/background layer — `FEATURE|CHOROPLETH|SILENT` (no legend, no tooltips, no stats):**

Use for graticules, computed isoline/isoband overlays, or any decorative GeoJSON that should not appear in the legend or trigger statistics.

> ⚠️ **Include `CHOROPLETH` when you need `changeThemeStyle` to work on this layer.** Plain `FEATURE|SILENT` does not respond to `changeThemeStyle` calls — style updates (e.g. changing `fillopacity` via a slider) are silently ignored. Adding `CHOROPLETH` opts the layer into the redraw cycle so runtime style changes take effect. Pan/zoom redraws are not affected by this distinction.

```javascript
myMap.layer("overlay")
    .data({ obj: myFeatureCollection, type: "geojson" })  // obj: for inline data
    .binding({ geo: "geometry" })   // no value — omit it for SILENT
    .type("FEATURE|CHOROPLETH|SILENT")   // CHOROPLETH required for pan/zoom redraw
    .style({
        colorscheme: ["#ff4444"],   // LINE color for LineString; FILL color for Polygon
        linewidth:   1.5            // NOT strokewidth
        // to hide a polygon fill use colorscheme: ["none"] — NEVER fillopacity: 0 (coerced to 1)
    })
    .define();
    // omit showdata:, value in binding, and .meta() — not needed and may cause errors
```

> **Line vs Polygon style rules:**
> - **LineString/MultiLineString** — `colorscheme` sets the stroke/line color. `linecolor` has no effect on lines. Use `linewidth` (never `strokewidth` or `strokecolor` — both invalid).
> - **Polygon** — `colorscheme` sets fill color; `linecolor` sets border color; `linewidth` sets border width.

---

## Style Properties

Complete style property reference.

### Required Properties

**showdata** (string) ⚠️ REQUIRED
- MUST be `"true"` (string, not boolean)
- Enables data display on map elements
- Omitting this will result in invisible data

**colorscheme** (array) ⚠️ REQUIRED
- Array of color values
- Static: `["#0066cc"]` or `["#ffffcc", "#ff0000"]`
- Dynamic: `["100", "tableau"]` for categorical

### Color Properties

**colorscheme** (array)
- Static single color: `colorscheme: ["#0066cc"]`
- **Multi-stop palette** — `colorscheme: ["#ffffcc", "#ff9800", "#ff0000"]` (no leading count): each
  color maps 1:1 to a class, in order — 3 colors → 3 classes, **no interpolation**. Use with an
  explicit `ranges` array (`n+1` breaks for `n` colors) for full control over where breaks fall, or
  with `QUANTILE`/`EQUIDISTANT` if `ranges` is omitted.
- **2/3-color gradient (auto-interpolated)** — `["N", colorA, colorB]` sweeps N classes from
  `colorA` to `colorB` through an automatically-computed middle tone. `["N", colorA, colorB,
  colorC]` uses `colorC` as an **explicit** middle color instead — this is how to get a smooth
  red→yellow→green-style ramp from one `.style()` call:
  ```javascript
  colorscheme: ["24", "#c94f35", "#4f9153"]              // red → auto pale middle → green
  colorscheme: ["24", "#c94f35", "#4f9153", "#f2d16b"]   // red → yellow → green
  ```
  ⚠️ This form caps out at 3 anchor colors (written start, end, middle) — passing 5 explicit hex colors here
  does **not** produce a 5-stop gradient; colors past the 2nd/3rd slot are read as shape-tuning
  keywords (`linear`, `dynamic`, `2low`/`2high`, `2narrow`/`2wide`, `shift`, ...), not more anchors.
  For a genuine multi-hue (4+) palette, use the Multi-stop palette form above instead. Full
  reference → **[Colors & Classification](https://gjrichter.github.io/docs/ixmaps/colors_classification.html)**.
- Dynamic colors: count + palette
  ```javascript
  colorscheme: ["100", "tableau"]  // Up to 100 colors from tableau palette
  ```
- Available palettes: "tableau", "paired", "set1", "set2", "set3", "pastel1", "pastel2", "dark2", "accent"

**linecolor** (string | array)
- Border/stroke color — accepts a single string **or** an array of two hex strings
- Single: `"#ffffff"` or named color `"white"`
- Array: `["#c0392b", "#2980b9"]` — used with `CHART|VECTOR|BEZIER|GRADIENT` to define the gradient from origin to destination color; **for VECTOR|GRADIENT, the gradient must be set here, NOT in `colorscheme`**
- Default: `"#000000"`

**linewidth** (number)
- Border/stroke width in pixels
- Example: `2` or `0.5`
- Default: `1`

### Size Properties

**scale** (number)
- Size multiplier for all symbols
- `1` = normal size
- `1.5` = 50% larger
- `0.5` = 50% smaller

**normalsizevalue** (number)
- Data value that corresponds to 30px chart size
- Example: `normalsizevalue: 1000` means value of 1000 = 30px
- Useful for consistent sizing across datasets
- Avoid with `|AGGREGATE` (unknown max values)

### Position / Alignment Properties

**align** (string, optional)
- Controls where the chart is positioned relative to its anchor point
- Default: `"center"` (chart centered on its geographic position)
- **Basic values:** `"center"` `"left"` `"right"` `"top"` `"bottom"` `"above"` `"below"`
- **Combined values** (space-separated): `"top left"`, `"above right"`, `"below left"`, etc.
- **Pixel offset syntax:** `"23right"` / `"23left"` — shift by fixed pixel amount
- **Percentage offset syntax:** `"10%right"` / `"10%left"` — shift by % of chart width
- Only add on user request; default `"center"` is correct for most use cases
- Examples:
  ```javascript
  align: "right"         // anchor left edge of chart to the geo point
  align: "above"         // chart sits above its geo point
  align: "top left"      // chart above and to the left
  align: "23right"       // shift 23px to the right
  align: "10%left"       // shift 10% of chart width to the left
  ```

### Opacity Properties

**fillopacity** (number) — preferred
- Fill transparency only: `0.0` (invisible) to `1.0` (opaque)
- Default: `1.0`

**opacity** (number) — a different property, not an alias for `fillopacity`
- Overall element transparency: fades the fill **and** the stroke/border together
- Use `fillopacity` unless you specifically want the border/outline to fade too

### Shadow Properties

**shadow** (boolean/string) — real drop-shadow, works on `FEATURE`/`CHOROPLETH` *and* `CHART`
- `shadow: "true"` (or `true`) adds a genuine SVG drop-shadow filter (`feGaussianBlur` +
  `feOffset` + `feColorMatrix` + `feMerge`) to the theme's rendered shapes — confirmed in the
  engine source (`maps/svg/js/maptheme.js`), not just documentation: `MapTheme.prototype.chartMap`
  applies it per-item (works for `CHOROPLETH` polygons and `CHART` symbols/bars alike — both are
  drawn through this same shared loop), and a separate `FEATURE`-only branch (search "make shadow
  for the FEATURES") applies one shadow filter to a `FEATURE` layer's whole group.
- Real production usage confirmed for both a plain `FEATURE` boundary layer (`shadow: true` on
  `.type("FEATURES|NOLEGEND|SILENT")` — an Italy-outline layer) and multiple `CHART`/`CHOROPLETH`
  dashboards.
- Default `false` — must be explicitly enabled.
- This is a `.style()` **property**, not a `|SHADOW` type-string flag — do not confuse it with the
  unrelated `SHADOW` token accepted inside a `CHART|USER` type string (see below).
- Example — shadow on a choropleth overlay:
  ```javascript
  myMap.layer("countries")
      .data({ url: DATA_URL, type: "csv" })
      .binding({ lookup: "iso3", value: "pct" })
      .type("CHOROPLETH|QUANTILE")
      .style({ colorscheme: ["#fff2cc", "#a83232"], shadow: "true", showdata: "true" })
      .meta({ tooltip: "{{pct}}%" })
      .define();
  ```

**⚠️ The blur/offset amounts are hardcoded and NOT exposed as a style property — they can be
imperceptible on a `FEATURE` layer under non-Mercator projections.** The `FEATURE`-only shadow
branch ("make shadow for the FEATURES") builds its SVG filter with fixed constants —
`feGaussianBlur stdDeviation="0.3"`, `feOffset dx="0.2" dy="0.5"` — with no style-property hook to
change them. These are reasonable against a small lat/lng-degree coordinate space, but this
engine's non-Mercator projections (Lambert, Albers, Equal Earth, …) render into a much larger
internal SVG coordinate system (confirmed: a Lambert-projection Europe view used a `viewBox`
spanning `7400×16040` units) — against that scale, a 0.3-unit blur is a small fraction of a
pixel. Symptom: `shadow: "true"` is confirmed genuinely applied (`filter: url(#DropShadowFilter…)`
is present on the shape's `<g>`, and the toggle indisputably works on smaller-scale content) but
the drop-shadow is visually indistinguishable from no shadow at all — no error, nothing to debug
in your own map config, because the map config is correct.
- **Fix:** after the map draws, find the generated filter node and override its amounts directly
  — it's a plain SVG element once created, nothing ixmaps-internal is protecting it:
  ```javascript
  function boostFeatureShadow() {
      var filt = document.getElementById("DropShadowFilterShape:antizoomandpan");
      if (!filt) return;                                    // not created until a FEATURE
      var blur = filt.querySelector("feGaussianBlur");       // theme with shadow:"true" draws
      var off  = filt.querySelector("feOffset");
      if (blur) blur.setAttribute("stdDeviation", "25");     // tune to your own coordinate scale
      if (off)  { off.setAttribute("dx", "15"); off.setAttribute("dy", "30"); }
  }
  myMap.on("layerdraw", boostFeatureShadow);   // idempotent — safe to call on every redraw
  ```
- The id is always `DropShadowFilterShape:antizoomandpan` (`map.szShadowFilterShapeId` in the
  source) — it's created lazily on the first `FEATURE` theme that draws with `shadow: "true"`, so
  don't query for it before that. The **per-item** chart/choropleth shadow filter is a **separate**
  element (`DropShadowFilterObjects:antizoomandpan`, larger defaults of `stdDeviation="10"`,
  `dx="10"`, `dy="10"` — tuned for small point-symbol coordinate deltas, not polygon geometry) and
  would need the same treatment if it also reads as too small/large for a given coordinate scale.
- There's no formula to pick the right numbers from first principles — the correct scale depends
  on the actual coordinate magnitude of your projected geometry, which varies by projection and
  view. Start from a value visibly wrong in either direction and adjust from what you see.

**shadowupper** / **shadowlower** (scale string, e.g. `"1:2000000"`)
- Scale-dependent gate: shadow only renders within this map-scale range — same mechanism as
  `layerupper`/`layerlower` but scoped to the shadow filter alone (the shapes themselves still draw
  outside that range, just without the shadow).

**maxshadow** (number)
- Caps how many shadowed items may render at once (maps to the engine's `nMaxShadowCharts`,
  default `1000`). Existing code comment: "chrome crashes if more objects with shadow" — lower this
  for large point-chart datasets with `shadow: true` to avoid renderer slowdown/crashes.

**`SHADOW` inside a `CHART|USER` type string** — a different, narrower mechanism
- Only meaningful for custom D3 draw functions (`pinnacleChart`/`arrowChart` — see § CHART|USER),
  e.g. `.type("CHART|USER|SIZE|3D|SHADOW|...")`. Inside those scripts, `args.theme.szFlag.match(/SHADOW/)`
  gates drawing an extra hand-built skewed grey polygon behind a 3D bar/arrow shape, only when the
  bar is tall enough (`nHeight > 100`). It does **not** apply the generic SVG filter above and has
  no effect outside those specific USER draw functions.

### Aggregation Properties

> ⚠️ **Omitting `gridwidthpx`/`gridwidth` entirely does not disable `|AGGREGATE` — it changes
> what it groups by.** Verified in `maptheme.js`'s aggregation dispatch, which branches in this
> order:
> 1. `szAggregationField` set → group by that field's value
> 2. else `nGridWidth` set (i.e. `gridwidth`/`gridwidthpx` given) → snap each point to a
>    **pixel-sized grid cell** (`newPos`, rounded to the grid), zoom-dependent — points closer
>    together than the cell can merge
> 3. else (**neither given**) → group by each point's **exact position**
>    (`szSelectionId`) — no snapping, no pixel radius, nothing zoom-dependent. Two points a
>    few metres apart never merge; only points sharing the *identical* coordinate do.
>
> There is **no silent default cell size** — a bare `|AGGREGATE` with no grid property groups
> by exact coordinate match. That is normally what you want for "aggregate several rows that
> share one point's exact coordinates" (e.g. several dated records geocoded to the same city).
> Reach for `gridwidthpx` only when you deliberately want a **spatial density grid** — nearby-
> but-distinct points folding into shared cells (heatmaps, "generalize by area"). Setting it
> without meaning to introduces the very risk people reach for `gridwidthpx` to get: two real,
> distinct locations close enough together can silently end up in one aggregated symbol,
> depending on zoom. Check real inter-point distances in the data before choosing a cell size —
> don't assume "small" is safe without comparing it to the closest pair.

**gridwidthpx** (string) — ✅ canonical; write this form
- Grid cell size for aggregation, as a **unitless** numeric string: `"5"`, `"30"`, `"100"`
- Only used with `|AGGREGATE` types
- Larger values = coarser aggregation
- This is the same name `changeThemeStyle` uses — `api.changeThemeStyle("name", "gridwidthpx:40", "set")`
  — so a layer written this way needs no rename when runtime control is added later. It also
  supports `"factor"` mode there for zoom-scaling.

**gridwidth** (string) — accepted variant
- Identical effect, but the value carries a `px` unit: `"5px"`, `"10px"`, `"20px"`
- Valid, and common in existing maps — leave it alone when reading or adapting one (see
  SKILL.md § Two Modes). Prefer `gridwidthpx` in new code: `changeThemeStyle` only recognises
  `gridwidthpx`, so starting with `gridwidth` means renaming it the moment you add a slider.

**aggregation** (string) — value reduction function for AGGREGATE layers
- Sets how multiple source values inside one grid cell are combined into a single display value
- Values: `"mean"` · `"sum"` · `"count"` · `"max"` · `"min"`
- Equivalent to adding the modifier to the type string: `AGGREGATE|MEAN`, `AGGREGATE|SUM`, etc.
- ❌ Do NOT use `dominantfilter` for this — that property is only for `CHOROPLETH|DOMINANT` (dominant category coloring); it is silently ignored on AGGREGATE layers

**scale** (string) — symbol fill fraction within its grid cell
- `"1.0"` fills the full cell (cells touch), `"0.9"` leaves a small gap between cells
- Cleaner visual alternative to using `linecolor: "none"` to hide borders

### Diverging Scale Properties

**rangecentervalue** (number)
- Creates automatic diverging color scale around a center value
- Center value is the BOUNDARY between colors, not a color itself
- **IMPORTANT: Use EVEN number of colors** (4, 6, 8, etc.) for equal distribution above and below
- Perfect for target-based visualizations (e.g., EU 65% target)
- DO NOT combine with QUANTILE, EQUIDISTANT classification methods
- Use with plain `CHOROPLETH` or `FEATURE` type only

**Example:**
```javascript
.style({
    colorscheme: [
        "#b71c1c", "#d32f2f", "#e57373",  // 3 reds (below 65%)
        "#66bb6a", "#43a047", "#2e7d32"   // 3 greens (above 65%)
    ],  // 6 colors total (even number) - 65% is the boundary between reds and greens
    rangecentervalue: 65,  // EU target - boundary between color groups
    fillopacity: 0.7,
    showdata: "true"
})
.type("FEATURE|CHOROPLETH")  // No QUANTILE/EQUIDISTANT
```

**ranges** (array)
- Explicitly defines class break values for choropleth
- Array must have n+1 values for n colors
- First value = minimum, last value = maximum, middle values = breaks
- Allows precise control over class intervals
- **Can use ANY number of colors** (not restricted like rangecentervalue)
- Allows asymmetric distributions (e.g., 3 below center, 4 above center)
- DO NOT combine with QUANTILE, EQUIDISTANT classification methods
- Use with plain `CHOROPLETH` or `FEATURE` type only

**Example (symmetric, 6 colors):**
```javascript
.style({
    colorscheme: [
        "#b71c1c",  // 1. <50%
        "#d32f2f",  // 2. 50-57.5%
        "#e57373",  // 3. 57.5-65%
        "#66bb6a",  // 4. 65-72.5%
        "#43a047",  // 5. 72.5-80%
        "#2e7d32"   // 6. >80%
    ],
    ranges: [0, 50, 57.5, 65, 72.5, 80, 100],  // 6 colors = 7 values
    fillopacity: 0.7,
    showdata: "true"
})
.type("FEATURE|CHOROPLETH")  // No QUANTILE/EQUIDISTANT
```

**Example (asymmetric, 7 colors):**
```javascript
.style({
    colorscheme: [
        "#b71c1c",  // <50%
        "#d32f2f",  // 50-55%
        "#e57373",  // 55-60%
        "#ff9800",  // 60-65%
        "#66bb6a",  // 65-70%
        "#43a047",  // 70-80%
        "#2e7d32"   // >80%
    ],
    ranges: [0, 50, 55, 60, 65, 70, 80, 100],  // 7 colors = 8 values, 4 below + 3 above
    fillopacity: 0.7,
    showdata: "true"
})
.type("FEATURE|CHOROPLETH")
```

**When to use:**
- `rangecentervalue` - Simple, automatic, symmetric distribution around target/threshold (use even number of colors)
- `ranges` - Full control, asymmetric intervals, specific meaningful breaks (any number of colors)

**IMPORTANT:** Both properties conflict with classification methods (QUANTILE, EQUIDISTANT). Use plain `CHOROPLETH` type when using these properties.

### Example Styles

**Simple dot style:**
```javascript
.style({
    colorscheme: ["#0066cc"],
    scale: 1,
    fillopacity: 0.7,
    showdata: "true"
})
```

**Categorical style:**
```javascript
.style({
    colorscheme: ["100", "tableau"],
    scale: 1.5,
    fillopacity: 0.8,
    showdata: "true"
})
```

**Sized bubble style:**
```javascript
.style({
    colorscheme: ["#ff5722"],
    normalsizevalue: 500000,
    fillopacity: 0.7,
    linecolor: "#ffffff",
    linewidth: 1,
    showdata: "true"
})
```

**Aggregation style:**
```javascript
.style({
    colorscheme: ["#ffeb3b", "#ff9800", "#f44336"],
    gridwidthpx: "5",
    scale: 1.5,
    fillopacity: 0.7,
    showdata: "true"
})
```

**GeoJSON choropleth style:**
```javascript
.style({
    colorscheme: ["#ffffcc", "#ffeda0", "#feb24c", "#f03b20"],
    fillopacity: 0.7,
    linecolor: "#ffffff",
    linewidth: 2,
    showdata: "true"
})
```

### Properties That DON'T Exist

❌ **These properties are NOT valid (silently ignored):**
- `fillcolor` - Use `colorscheme` instead
- `symbolsize` - Use `scale` or `normalsizevalue`
- `strokecolor` - Use `linecolor`
- `strokewidth` - Use `linewidth`
- `bordercolor` - for a **geometry** outline, use `linecolor`. (⚠️ `bordercolor` *is* valid, but only for the **background box** of chart themes — see § CHART|SYMBOL|PLOT|LINES. Don't reach for it to outline polygons.)
- `borderwidth` - Use `linewidth`

ℹ️ **Not an alias — a distinct property:**
- `opacity` fades fill + stroke together; `fillopacity` fades only the fill. They are not interchangeable — use `fillopacity` unless the border should fade too (see § Opacity Properties)

---

## Visualization Types

Complete visualization type reference.

### Point Data Types

**CHART|DOT**
- Simple uniform dots
- All same size and color
- Use with: uniform colorscheme

**CHART|DOT|CATEGORICAL**
- Dots colored by category field
- Different color per category value
- Use with: dynamic colorscheme `["100", "tableau"]`

**CHART|BUBBLE|SIZE**
- Bubbles sized by data values, **no text labels** — preferred default for clean maps
- Larger values = larger circles
- Use with: `value` binding and `normalsizevalue` or `scale`

**CHART|BUBBLE|SIZE|VALUES**
- Same as above but **renders the numeric value as a text label inside each circle**
- The `VALUES` modifier is what activates the text — omit it to suppress labels
- Use only when the number inside the bubble adds meaningful information

**CHART|BUBBLE|GLOW|CATEGORICAL** (fixed-size colored dots, legend-selectable)
- Bubbles with **no `size` binding** — every dot is the same fixed size
- `normalsizevalue` controls the dot diameter: **smaller value = larger dot** (e.g. `"10"` → small dot, `"2"` → larger dot)
- `scale: 1` is the right baseline — use it as the slider multiplier, not as the size control
- `GLOW` adds a subtle halo for readability on dense maps
- **`BUBBLE` is required** (not `DOT`) to enable **legend-item click → filter by category**; `DOT` does not support interactive legend selection
- Pattern:
  ```js
  .type("CHART|BUBBLE|GLOW|CATEGORICAL")
  .style({
    colorscheme: ["#cc0000", "#000000"],
    values:      ["class A", "class B"],
    label:       ["Label A", "Label B"],
    normalsizevalue: "10",   // tune for desired dot size; higher = smaller
    scale:           1,      // neutral baseline; multiply via slider
    fillopacity:     "0.7",
    linecolor:       ["none"]
  })
  ```

**CHART|PIE**
- Pie charts at locations
- Use with: multiple value fields (pipe-separated)
- Example: `value: "age_0_14|age_15_64|age_65_plus"`

**CHART|BAR|VALUES**
- Bar charts at locations
- Use with: single or multiple value fields

**CHART|BAR|STACKED**
- Stacked/grouped bar charts at locations; add `|SIZE|GRID|BOX|VALUES` for full styled display
- `gridx: N` in `.style()` — N values per bar group (e.g. `gridx:2` → pairs of M/F per bar; `gridx:3` → 3 separate bars)
- `colorscheme` array maps to binding `value` array in the same order
- Extra style: `xaxis:[]`, `maxvalue`, `normalsizevalue`, `boxcolor`, `boxopacity`, `bordercolor`, `borderradius`, `boxmargin` — these style the chart's **background box**, not the map geometry

**CHART|BUBBLE|SIZE|AGGREGATE**
- Density grid with sized bubbles
- Use with: `value: "$item$"` and `gridwidth` in style

**CHART|SYMBOL|AGGREGATE|RECT|SUM|GRIDSIZE** (square cell density)
- Density grid with filled square cells (heatmap style)
- Use with: `value: "$item$"`, `gridwidth` in style, and **`symbols: "square"`** in style
- ❌ `CHART|GRID|AGGREGATE` does NOT exist — always use `CHART|SYMBOL|AGGREGATE|RECT|SUM|GRIDSIZE` + `symbols:"square"` for square cells

**CHART|DOT|AGGREGATE**
- Density grid with dots
- Use with: `value: "$item$"` and `gridwidth` in style

---

## Chart Shapes, and Four Ways to Handle Shared Positions

### Shapes

`BUBBLE`, `SQUARE`, and `LABEL` sit at the same level — interchangeable point-chart shapes
(circle, square, horizontal rectangle respectively). Every other modifier (`SIZE`, `CATEGORICAL`,
`AGGREGATE`, `3D`, …) applies the same way regardless of which shape is chosen; the shape only
changes what gets drawn, not how binding/style/aggregation work.

### `AGGREGATE` vs `GROUP` vs `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` — do not conflate these

Three modifiers exist to handle several items sharing one map position. `AGGREGATE` and `GROUP`
share one detection pass and gate the *same* merge decision in opposite directions; `MULTIPLE` /
`MULTIGRID` / `MULTIQUAD` are a fully separate, independent mechanism:

**Layer 1 — detection (`aggregateValues()`), entered by either `AGGREGATE` or `GROUP`:**

Same-position items are found by snapping to a pixel grid if `gridwidth`/`gridwidthpx` is set,
otherwise by grouping on exact coordinate match (see § Aggregation Properties above). What
happens next is where `AGGREGATE` and `GROUP` diverge:

| | `AGGREGATE` | `GROUP` |
|---|---|---|
| **What it does** | **Merges** same-position items into one item. With `CATEGORICAL`, the merged item holds an **array** of values — one per unique category found — which `PIE`/`SEQUENCE`/`BAR` etc. then render as slices/segments. | **Never merges.** Sorts the same-position items by value (`UP`/`DOWN` direction) and re-keys them to share one selection id, reinserting each under its own unique key. Item count is unchanged. |
| **Result for N items at one point** | 1 item, holding up to N aggregated values | N items — still N, now sorted and sharing a selection id |
| **Typical use** | "How many of each category at this point?" — `PIE`, `SEQUENCE`, density grids | "These N points are nearly (not exactly) coincident — snap them together and give them a defined stack order" before spreading with `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` |
| **Combine with `MULTIPLE`/`MULTIGRID`/`MULTIQUAD`?** | Rarely useful — by the time the spreading pass runs there's only 1 item left to place | This is the intended pairing — `GROUP` positions/sorts, `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` then spreads the still-N items apart |

`AGGREGATE` and `GROUP` are mutually exclusive in effect: both enter `aggregateValues()` and gate
the same code path, and only one direction (merge vs skip-merge-but-sort) can apply per theme.

**Layer 2 — spreading (`chartMap`'s `chartPosA` position registry), triggered by `MULTIPLE` /
`MULTIGRID` / `MULTIQUAD`:**

This runs inside the draw loop itself, per item, keyed by **resolved screen position**
(`getNodePosition()`'s x,y) — entirely independent of whether `AGGREGATE` or `GROUP` ran at all.
It detects items that resolve to the same screen position and **keeps every one of them as its
own separate item**, offsetting each into a grid/pattern (`MULTIGRID`/`MULTIQUAD`) or a stacked
line (`MULTIPLE`) so they don't visually overlap. Nothing is merged or counted here.

If your source records already share identical (or pixel-close) coordinates, `MULTIPLE` /
`MULTIGRID` / `MULTIQUAD` alone is enough — no `GROUP` needed. Add `GROUP` only when points are
close but not identical (so a `gridwidth`/`gridwidthpx` snap is needed to make them collide in
Layer 2 at all) or when you need a defined value-based sort/stack order that Layer 2's
position-only comparison can't provide.

> ⚠️ **Do not infer from one comment in the source that `MULTIGRID` needs `AGGREGATE`.**
> `aggregateValues()` contains a code branch whose comment mentions "needed for MULTIPLE or
> MULTIGRID" — but that branch handles what happens *if* aggregation is already running
> (whether to merge into one multi-value item or keep items distinct via `GROUP`), not whether
> `MULTIGRID`'s own position-spreading (Layer 2) needs `AGGREGATE`/`GROUP` to be enabled at all.
> It doesn't. If checking this against source, read `chartMap`'s `chartPosA` handling, not the
> top of `aggregateValues()`.

**Style properties for `MULTIGRID`/`MULTIQUAD` spacing:**
- `gridx` — items per row before wrapping (default `7`). ⚠️ **`gridx` means something different
  on `BAR|STACKED`** (see above: there it's values-per-bar-group) — same property name, unrelated
  meaning, gated by which chart type it's attached to.
- `rangescale` — scale factor feeding the per-item spacing distance; larger spreads items further
  apart. Also controls chart size elsewhere (see § Style Properties) — same dual-purpose caveat
  as `gridx`.
- `UP` — lay the grid out top-to-bottom instead of the default left-to-right.

### A fourth option: manual lat/lon jitter — not an engine feature

The three mechanisms above all operate on records that already share (or nearly share) coordinates.
For a **small, known cluster** of real coincident points — e.g. two organizations sharing one
building, or a handful of unrelated cases all handled by the same regulator's office — it's often
simpler to just decide the source coordinates aren't exactly equal in the first place: offset each
record's `lat`/`lon` by a tiny amount (roughly 0.0005–0.02°, i.e. tens of meters to ~1km) directly
in the data, before it ever reaches ixMaps.

**Tradeoff vs. `GROUP` + `MULTIPLE`/`MULTIGRID`/`MULTIQUAD`:**

| | `GROUP` + `MULTIPLE`/`MULTIGRID`/`MULTIQUAD` | Manual jitter |
|---|---|---|
| Position after spreading | Arbitrary synthetic grid/pattern — no relation to real position | Each point stays roughly where it really is |
| Scales to | Any number of coincident items, no manual tuning | Only a handful (2-5) — offsets are hand-picked |
| Looks right at street-level zoom | Not necessarily (positions are synthetic) | Yes, if jitter is kept small relative to the zoom level shown |
| Individually addressable tooltip/click | Yes | Yes |

Use jitter when geographic fidelity at close zoom matters and the cluster is small and known in
advance; use `GROUP`+`MULTIPLE`/`MULTIGRID`/`MULTIQUAD` for anything larger, or where the exact
sub-position within the cluster doesn't matter.

---

## Multi-Variable Charts

Multi-variable charts display **more than one value** per location — either by breaking a categorical field into per-category counts, or by showing a multi-field value array. Each grid cell or point gets its own mini-chart (pie, bar, sequence of symbols, line curve, etc.).

### How the value array is built

There are three ways to feed a multi-variable chart:

| Method | Binding | Style | Aggregation |
|--------|---------|-------|-------------|
| **Explicit fields** | `values: "f1\|f2\|f3"` | `label:[]` names the segments | No aggregation needed |
| **Categorical count** | `value: "catField"` | `values:[...]` lists the categories | `CATEGORICAL\|AGGREGATE\|COUNT\|RECT` — counts rows per category per grid cell |
| **Categorical sum** | `value: "catField"` + `sizefield: "numericField"` | `values:[...]` lists the categories | `CATEGORICAL\|AGGREGATE\|SUM\|RECT` — sums `sizefield` per category per grid cell |

The `values:` + `label:` arrays in `.style()` always map the **category codes** → **display labels** (and implicitly define the segment order and colorscheme index).

**Categorical sum detail:** `sizefield` in `.style()` names the numeric column to sum. The `value` binding still defines the categorical axis (which segment), while `sizefield` provides the magnitude to accumulate:

```javascript
.binding({ position: "lat|lon", value: "accident_type" })
.type("CHART|SYMBOL|SEQUENCE|CATEGORICAL|AGGREGATE|SUM|RECT|...")
.style({
    sizefield:   "injured_count",  // ← numeric column to sum per category per cell
    values:      ["rear-end", "side", "pedestrian"],
    label:       ["Rear-end", "Side", "Pedestrian"],
    colorscheme: ["#0066cc", "#ddbb22", "#ff0088"]
})
```

Without `sizefield`, use `COUNT` instead of `SUM` (no numeric column needed — just tallies rows).

### Available multi-variable chart types (partial list — more will be added)

| Type | Description |
|------|-------------|
| `CHART\|PIE` | Pie / donut chart |
| `CHART\|BAR` | Horizontal bar chart |
| `CHART\|SYMBOL\|SEQUENCE` | Stack of colored symbols (circles/squares), one per category |
| `CHART\|SYMBOL\|PLOT\|LINES` | Line / area curve chart (time series per cell) |

---

### CHOROPLETH|DOMINANT — dominant field per record

```javascript
.binding({ lookup: "joinField", value: "class1|class2|class3|...classN", title: "nameField" })
.type("CHOROPLETH|DOMINANT")
.style({ colorscheme: [...N distinct colors], values: ["class1","class2",...,"classN"], showdata: "true" })
```
Picks, **per record**, whichever piped field most exceeds the mean of *that record's own* N fields — e.g. with 21 age-band columns piped in, colors each comune by its own peak age band relative to its own age profile. Confirmed with a controlled 3-field test (Roma 2024 male: `0-4`=1.71, `50-54`=4.07, `100+`=0.01 → mean 1.93) — renders `50-54` (the correct within-record winner, 211% of that 3-field mean), matching a from-scratch calculation exactly.

> ⚠️ **`|PERCENTOFMEAN` changes the comparison axis entirely** — `CHOROPLETH|DOMINANT|PERCENTOFMEAN` compares each piped field against **that field's own mean across all records** instead (e.g. Roma's `100+` share vs. the *national average* `100+` share), not against the other fields within the same record. On the same Roma test, adding `PERCENTOFMEAN` picked `100+` as "dominant" — a band where Roma's raw value (0.0085%) is negligible in absolute terms, but far above what `100+` typically looks like nationally (most small comuni round to 0% for a band that rare). Confirmed reproducible, not a bug: it answers a legitimately different question ("which class is this record the biggest *national* outlier for", vs. plain `DOMINANT`'s "which class dominates *within* this one record"). Reach for whichever axis the question actually needs — they are easy to conflate since both render, both report `theme done`, and neither errors.

---

## CHART|SYMBOL|SEQUENCE — Categorical Symbol Stack

Renders a **stacked column of proportionally-sized colored symbols** (one symbol per category), sized by count or sum. The overall chart height represents the total, and each segment's height represents its category share. Used for spatial aggregation of categorical point data.

**Typical use:** show the breakdown of accident types, land-use categories, incident categories, etc. per grid cell.

### Full type string

```
GLOW|CHART|SYMBOL|VALUES|SEQUENCE|STAR|SORT|DOWN|SIZEP1|CATEGORICAL|AGGREGATE|COUNT|RELOCATE|TEXTLEGEND|RECT|CLIPTOGEOBOUNDS
```

### Key flags explained

| Flag | Role |
|------|------|
| `CHART\|SYMBOL` | Base: render a chart made of symbols (circles by default) |
| `SEQUENCE` | Stack symbols vertically, one per active category |
| `STAR` | **Radial/star layout** — symbols radiate outward from the center like flower petals instead of stacking in a vertical column. Each category gets its own petal, sized by its share. Preferred over the default linear stack when there are many categories (5+), since no single direction is overloaded and the overall shape stays compact and readable at small sizes. |
| `SORT\|DOWN` | Sort segments largest-first, descending |
| `SIZEP1` | Size the first (dominant) segment proportionally to the total |
| `CATEGORICAL` | Treat the value field as categorical (not numeric) |
| `AGGREGATE\|COUNT` | Spatial aggregation: count rows per category per grid cell |
| `RECT` | Rectangular grid cell aggregation (vs hexagonal) |
| `RELOCATE` | Used with `AGGREGATE`: repositions the aggregated chart to the geographic center of the aggregated point positions (instead of the fixed grid cell center) |
| `TEXTLEGEND` | Show text-based legend (category names as labels) |
| `VALUES` | Render numeric count labels on segments |
| `CLIPTOGEOBOUNDS` | Clip charts to the map geographic bounds |
| `GLOW` | Add a soft glow/halo behind each symbol for legibility |
| `NOLEGEND` | Suppress the layer from the legend panel (use when a companion legend exists) |

### Binding

```javascript
.binding({
    position: "lat|lon",   // point positions
    value: "UART",         // categorical field — unique values become segments
    title: "UART"
})
```

### Style

```javascript
.style({
    // Explicit category → color mapping (parallel arrays)
    colorscheme: ["none", "#0066cc", "#ddbb22", "#ff0088", "#88dd88"],
    values:      ["0",    "1",       "3",       "6",       "4"],   // category codes
    label:       ["other","rear-end","side",    "pedestrian","head-on"], // display names

    fillopacity:    0.9,
    scale:          1,             // overall chart scale factor
    normalsizevalue: 20,           // cell count where chart appears at "normal" size
    valuescale:     1,
    valuedecimals:  0,
    clipparts:      10,            // max segments to render per chart
    maxcharts:      100000,        // cap on total charts rendered

    // Zoom-dependent aggregation cell size
    aggregation: ["1:1", "3px", "1:500000", "2px"],  // [scale, px, scale, px, ...]

    // Scale-dependent visibility
    chartupper:  "1:1000000",  // hide charts when zoomed out beyond this scale (denominator > N)
    chartlower:  "1:1000",     // hide charts when zoomed in beyond this scale (denominator < N)
    valuesupper: "1:10000",    // hide value labels above this map scale

    showdata: "true",
    name: "chart"              // theme name for changeThemeStyle() targeting
})
```

### Complete example

```javascript
myMap.layer("accidents")
    .data({ url: "accidents.csv", type: "csv" })
    .binding({
        position: "lat|lon",
        value: "accident_type",
        title: "accident_type"
    })
    .type("GLOW|CHART|SYMBOL|VALUES|SEQUENCE|STAR|SORT|DOWN|SIZEP1|CATEGORICAL|AGGREGATE|COUNT|RECT|CLIPTOGEOBOUNDS")
    .style({
        colorscheme:     ["#0066cc", "#ddbb22", "#ff0088", "#88dd88", "#aaaaaa"],
        values:          ["rear-end", "side", "pedestrian", "head-on", "other"],
        label:           ["Rear-end", "Side impact", "Pedestrian", "Head-on", "Other"],
        fillopacity:     0.9,
        scale:           1,
        normalsizevalue: 20,
        clipparts:       5,
        maxcharts:       100000,
        aggregation:     ["1:1", "3px", "1:500000", "2px"],
        chartupper:      "1:1000000",
        showdata:        "true"
    })
    .meta({ title: "Accident Types" })
    .define();
```

---

## CHART|SYMBOL|PLOT|LINES — Time-Series Curve Chart

Renders a **line/area curve chart** per grid cell, showing how a value changes across an ordered set of categories (typically years or time steps). Each cell shows its own mini sparkline. Used for trend analysis across time within spatial grid cells.

**Typical use:** show how accident counts, case numbers, or measurements evolved year-by-year per area.
**Composite map use:** for Europe country maps that combine a latest-year choropleth with overlaid mini trends, start from `template-europe-choropleth-sparklines.html`.

### Full type string

```
CHART|SYMBOL|PLOT|LINES|AREA|LASTARROW|SMOOTH|CATEGORICAL|BOX|XAXIS|FIXSIZE|GRIDSIZE|ZEROISNOTVALUE|AGGREGATE|RECT|SUM|NOSORT|NOLEGEND|CLIPTOGEOBOUNDS
```

### Key flags explained

| Flag | Role |
|------|------|
| `CHART\|SYMBOL\|PLOT` | Base: render a plot/chart as a symbol per location |
| `LINES` | Draw lines connecting data points |
| `AREA` | Fill area under the line |
| `SMOOTH` | Smooth/interpolate the curve between points |
| `LASTARROW` | Draw a directional arrow at the last data point (shows trend direction) |
| `BOX` | Draw a background box behind the chart |
| `XAXIS` | Show x-axis labels (from `xaxis:` style array) |
| `FIXSIZE` | Chart has a fixed size regardless of data values |
| `GRIDSIZE` | Chart size matches the grid cell size |
| `CATEGORICAL` | Treat value field as categorical (here: year values as categories) |
| `AGGREGATE\|SUM` | Spatial aggregation: **sum** the numeric value per category per cell |
| `AGGREGATE\|COUNT` | Alternative: count occurrences per category per cell |
| `RECT` | Rectangular grid cell aggregation |
| `NOSORT` | Keep categories in declared order (crucial for time series — do NOT sort years) |
| `ZEROISNOTVALUE` | Do not plot zero values (gaps in line where data is absent) |
| `NOLEGEND` | Suppress the layer from the legend panel |
| `CLIPTOGEOBOUNDS` | Clip charts to geographic bounds |

### Binding

```javascript
.binding({
    position: "lat|lon",
    value: "UJAHR"    // The field whose unique values form the X-axis (e.g. year)
})
```

### Style

```javascript
.style({
    colorscheme:     ["#666666"],  // single color for the line/area
    fillopacity:     "0.05",       // area fill opacity (low = subtle)
    shadow:          "true",

    // Define the ordered X-axis categories
    values:  ["2020", "2021", "2022", "2023", "2024"],  // category codes (must match data values)
    label:   ["2020", "2021", "2022", "2023", "2024"],  // X-axis labels
    xaxis:   ["2020", "2021", "2022", "2023", "2024"],  // which labels to show on X-axis

    normalsizevalue: "20",    // cell count where chart appears at normal size
    scale:           "0.9",   // overall scale factor
    rangescale:      "1",     // Y-axis scale factor
    linewidth:       "2",     // line stroke width
    markersize:      "3",     // data point marker size
    offsetx:         "-18",   // horizontal offset from grid cell center
    offsety:         "0",     // vertical offset
    boxopacity:      "0.001", // background box opacity
    bordercolor:     "none",  // background box border
    valuescale:      "1",
    gridwidthpx:     "100",   // grid cell width in pixels
    name:            "curves" // theme name for changeThemeStyle() targeting
})
```

### Complete example

```javascript
myMap.layer("yearly_trends")
    .data({ url: "events.csv", type: "csv" })
    .binding({
        position: "lat|lon",
        value: "year"          // categorical year field
    })
    .type("CHART|SYMBOL|PLOT|LINES|AREA|SMOOTH|LASTARROW|CATEGORICAL|BOX|XAXIS|FIXSIZE|GRIDSIZE|ZEROISNOTVALUE|AGGREGATE|RECT|COUNT|NOSORT|NOLEGEND|CLIPTOGEOBOUNDS")
    .style({
        colorscheme:     ["#0066cc"],
        fillopacity:     "0.1",
        values:          ["2020", "2021", "2022", "2023", "2024"],
        label:           ["2020", "2021", "2022", "2023", "2024"],
        xaxis:           ["2020", "2021", "2022", "2023", "2024"],
        normalsizevalue: "20",
        scale:           "1",
        rangescale:      "1",
        linewidth:       "2",
        markersize:      "3",
        gridwidthpx:     "100",
        name:            "curves"
    })
    .meta({ title: "Events per Year" })
    .define();
```

### Pairing SEQUENCE + PLOT on the same data

A powerful pattern is to show SEQUENCE charts as the primary layer and toggle PLOT curves as an overlay, both sharing the same `Data.provider()` load via `cache: "true"`. The curves layer is added/removed dynamically:

```javascript
// Toggle curves on/off
var toggleCurves = function(show) {
    if (show) {
        myMap.add(curvesLayer);   // layer pre-defined as variable
    } else {
        myMap.remove('curves');   // remove by style.name
    }
};
```

---

## CHART|SYMBOL|PLOT|LINES — Curves Anchored to Geo-Points (no grid)

A **variant** of the grid-based curve chart where each chart is pinned to the **exact geographic position** of a data point rather than a grid cell. Use this when your data is **already aggregated** (one row per location-year) and you want one curve per named location.

**Key difference from the GRIDSIZE variant:**

| | Grid-based (`GRIDSIZE`) | Point-anchored (`SIZE`, no `GRIDSIZE`) |
|---|---|---|
| Data format | Raw events (one row per event) | Pre-aggregated (one row per location-year) |
| Chart position | Grid cell centroid | Exact point lat/lon |
| Chart size | Matches cell size | Scaled by `SIZE` flag + `normalsizevalue` |
| Y-axis | COUNT or SUM of events per cell-year | SUM of `size:` field per location-year |
| `RECT` flag | Required | Not used |
| `GRIDSIZE` flag | Required | **Not used** |

### Binding

```javascript
.binding({
    position: "lat|lon",
    value:    "year",       // categorical field → X-axis grouper; string or ["year"]
    size:     "prestiti",  // numeric field → aggregated (SUM) per X-axis category
    title:    "name"
})
```

- **`value:`** — the categorical field whose distinct values map to X-axis positions; accepts a string `"year"` or array `["year"]`
- **`size:`** — the numeric field to SUM per category; drives chart height and the `SIZE` scaling
- **`values:` in style** — **defines the X-axis sequence**: order, count, and which categories appear; data field values are matched against this array

### Type flags (working set)

```
CHART|SYMBOL|PLOT|LINES|AREA|SMOOTH|FADE|BOX|TITLE|XAXIS|SIZE|NOSORT|ZEROISNOTVALUE|CATEGORICAL|AGGREGATE|SUM
```

| Flag | Role |
|------|------|
| `SIZE` | Scale chart by total aggregated value — replaces `GRIDSIZE` for point-anchored charts |
| `FADE` | Fade effect on chart |
| `TITLE` | Show title text from `.meta({ title: "…" })` in the legend panel |
| `XAXIS` | Show X-axis labels (from `label:` style array) |
| `NOSORT` | Keep categories in declared `values:` order — **critical for time series** |
| `ZEROISNOTVALUE` | Skip zero/null values (leaves gaps in the curve) |
| `CATEGORICAL\|AGGREGATE\|SUM` | Group rows by `value:` category, SUM the `size:` field per group |
| `LINES` / `AREA` / `SMOOTH` | Line, area fill, interpolation |
| `BOX` | Background box behind the chart |

### Style

```javascript
.style({
    colorscheme:     ["#1565C0"],
    fillopacity:     "0.12",           // area fill opacity
    values:          ["2016","2017","2018","2019","2020","2021","2022","2023"],
    label:           ["'16","'17","'18","'19","'20","'21","'22","'23"],
    xaxis:           ["'16","","","'19","'20","","","'23"],  // sparse labels
    normalsizevalue: "5000000",        // reference value: chart at 100% when size=this
    scale:           "0.05",           // overall chart scale
    rangescale:      "0.6",            // Y-axis zoom factor
    linewidth:       "2",
    markersize:      "1",
    valuescale:      "0.5",
    textscale:       "3",
    boxopacity:      "0.5",
    bordercolor:     "#cccccc",
    borderradius:    "10",
    boxmargin:       "5",
    showdata:        "true"
})
```

### Tooltip with inline chart preview

```javascript
.meta({
    tooltip: "{{theme.item.chart}}{{name}}",  // {{theme.item.chart}} = mini chart in tooltip
    title:   "label shown in legend panel"
})
```

### Complete example — library loans 2016–2023

```javascript
// Data: one row per library-year  { name, lat, lon, year: "2016", prestiti: 35000 }
myMap.layer("biblioteche")
    .data({ obj: libData, type: "json" })
    .binding({
        position: "lat|lon",
        value:    "year",
        size:     "prestiti",
        title:    "name"
    })
    .type("CHART|SYMBOL|PLOT|LINES|AREA|SMOOTH|FADE|BOX|TITLE|XAXIS|SIZE|NOSORT|ZEROISNOTVALUE|CATEGORICAL|AGGREGATE|SUM")
    .style({
        colorscheme:     ["#1565C0"],
        fillopacity:     "0.12",
        values:          ["2016","2017","2018","2019","2020","2021","2022","2023"],
        label:           ["'16","'17","'18","'19","'20","'21","'22","'23"],
        xaxis:           ["'16","","","'19","'20","","","'23"],
        normalsizevalue: "5000000",
        scale:           "0.05",
        rangescale:      "0.6",
        linewidth:       "2",
        markersize:      "1",
        valuescale:      "0.5",
        textscale:       "3",
        boxopacity:      "0.5",
        bordercolor:     "#cccccc",
        borderradius:    "10",
        boxmargin:       "5",
        showdata:        "true"
    })
    .meta({
        tooltip: "{{theme.item.chart}}{{name}}",
        title:   "prestiti per anno per biblioteca"
    })
    .define();
```

---

## CHART|SYMBOL|PLOT|LINES — Pattern A vs Pattern B (choosing the right shape)

The two grid-based sparkline patterns differ in **how the data is shaped**, which determines which type modifiers to use.

### Choosing which pattern to use

| | Pattern A — single column, categorical year | Pattern B — multiple pre-aggregated columns |
|---|---|---|
| **Data shape** | One row per event; year stored in a single field (e.g. `year: 2021`) | One row per location; each time step has its own column (e.g. `val2020`, `val2021`) |
| **`value:` binding** | Name of the year/category field: `value: "year"` | Pipe-chained column names: `value: "val2020\|val2021\|val2022"` |
| **Required aggregation flags** | `CATEGORICAL\|AGGREGATE\|RECT\|SUM` | ❌ None — data is already aggregated |
| **Style modifiers** | `AREA\|FADE\|LASTARROW\|FIXSIZE\|NOCLIP` (same) | `AREA\|FADE\|LASTARROW\|FIXSIZE\|NOCLIP` (same) |

### Role of aggregation flags (Pattern A only)

These flags are **aggregation semantics**, not visual style:
- `CATEGORICAL` — the `value:` field contains discrete category labels (year strings like `"2020"`, `"2021"`), not a numeric measure to plot directly
- `AGGREGATE` + `RECT` — partition the map into rectangular grid cells and aggregate records that fall inside each cell
- `SUM` — within each cell, sum counts per category to get the Y-axis value for each time step

### FIXSIZE and normalsizevalue

`FIXSIZE` makes all sparklines render at the **same physical size**, independent of data magnitude:
- **With `FIXSIZE`**: spark size is constant; controlled by `normalsizevalue` — a **larger value makes sparks smaller** (it is the reference data value that maps to the standard 30 px size, so higher = each unit is worth fewer pixels)
- **Without `FIXSIZE`**: spark height scales with the data — cells with more events get taller charts

### Pattern A — minimal example

```javascript
// Data: { lat, lon, year: 2021, ... }  — one row per incident
myMap.layer("sparks")
    .data({ obj: events, type: "json" })
    .binding({ geo: "lat|lon", value: "year" })
    .type("CHART|SYMBOL|PLOT|LINES|AREA|FADE|LASTARROW|NOCLIP|GRIDSIZE|CATEGORICAL|AGGREGATE|RECT|SUM|FIXSIZE")
    .style({
        colorscheme:     ["#00e5ff"],
        fillopacity:     0.3,
        gridwidthpx:       "100",
        normalsizevalue: "100",   // tune this: larger = smaller sparks
        showdata:        "true"
    })
    .meta({ tooltip: "{{theme.item.chart}}{{theme.item.data}}" })
    .define();
```

### Pattern B — minimal example

```javascript
// Data: { lat, lon, val2020: 12, val2021: 18, val2022: 9, val2023: 21 }
myMap.layer("sparks")
    .data({ obj: preAgg, type: "json" })
    .binding({ geo: "lat|lon", value: "val2020|val2021|val2022|val2023" })
    .type("CHART|SYMBOL|PLOT|LINES|AREA|FADE|LASTARROW|NOCLIP|GRIDSIZE|FIXSIZE")
    .style({
        colorscheme:     ["#00e5ff"],
        fillopacity:     0.3,
        gridwidthpx:       "100",
        normalsizevalue: "100",
        showdata:        "true"
    })
    .meta({ tooltip: "{{theme.item.chart}}{{theme.item.data}}" })
    .define();
```

---

### GeoJSON/TopoJSON Types

**FEATURE**
- Simple geographic features
- Uniform or single color
- Use with: `value: "$item$"`

**FEATURE|CHOROPLETH**
- Colored by numeric data values
- Color intensity represents value
- Use with: numeric field or `"$item$"`

**FEATURE|CHOROPLETH|EQUIDISTANT**
- Choropleth with equal interval breaks
- Values divided into equal ranges

**FEATURE|CHOROPLETH|QUANTILE**
- Choropleth with quantile breaks
- Each class contains equal number of features

**FEATURE|CHOROPLETH|CATEGORICAL**
- Colored by category/text field
- Different color per unique value
- Use with: `value: "fieldname"` and dynamic colorscheme

**⚠️ Important: When to omit classification methods**

When using `rangecentervalue` or `ranges` in style properties, DO NOT include classification methods:

```javascript
// WRONG - conflict between rangecentervalue and QUANTILE:
.style({ rangecentervalue: 65 })
.type("FEATURE|CHOROPLETH|QUANTILE")

// CORRECT - use plain CHOROPLETH:
.style({ rangecentervalue: 65 })
.type("FEATURE|CHOROPLETH")

// CORRECT - explicit ranges:
.style({ ranges: [0, 50, 60, 65, 70, 80, 100] })
.type("FEATURE|CHOROPLETH")
```

Classification methods (QUANTILE, EQUIDISTANT) calculate their own class breaks, which conflicts with explicit range definitions.

---

### ⚠️ Deprecated: EXACT Classification

**DO NOT USE: `|EXACT`**

`EXACT` was a classification method in older ixmaps versions (similar to `CATEGORICAL`, `QUANTILE`, `EQUIDISTANT`) but is now **deprecated**.

**What NOT to do:**
```javascript
// DEPRECATED - Don't use EXACT:
.type("FEATURE|CHOROPLETH|EXACT")
```

**What to do instead:**
```javascript
// Use modern classification methods:
.type("FEATURE|CHOROPLETH|QUANTILE")      // Quantile breaks
.type("FEATURE|CHOROPLETH|EQUIDISTANT")   // Equal intervals
.type("FEATURE|CHOROPLETH|CATEGORICAL")   // Categories
```

**Why it's deprecated:**
- Obsolete classification algorithm from older ixmaps versions
- Replaced by more robust classification methods
- Can cause unexpected behavior in current ixmaps
- Modern methods provide better results

---

## Color Schemes

### Static Color Schemes

**Single color:**
```javascript
colorscheme: ["#0066cc"]
```

**Gradient (2+ colors):**
```javascript
colorscheme: ["#ffffcc", "#ff0000"]
colorscheme: ["#f7fbff", "#deebf7", "#c6dbef", "#6baed6", "#08519c"]
```

**Multi-class:**
```javascript
colorscheme: ["#4CAF50", "#2196F3", "#FF9800", "#F44336"]
```

### Dynamic Color Schemes (Categorical)

**Format:** `["count", "palette_name"]`

```javascript
colorscheme: ["100", "tableau"]
```

- First value: maximum number of colors
- Second value: palette name
- ixMaps automatically calculates exact number needed

**Available palettes** (source-verified against `colorscheme.js` — this is the complete list; any other name silently resolves to white `#ffffff` with no error):
- `"tableau"` - Tableau 10 colors, repeats past 10
- `"tableau10"` / `"tableau20"` - Tableau's 10- and 20-color qualitative sets
- `"office"`, `"mineral"`, `"pastel"`, `"harvest"`, `"fruit"` - built-in qualitative palettes
- `"kmeans"` / `"kmeansp"` - built-in qualitative palettes tuned for cluster distinctness
- `"pimp"`, `"intense"`, `"fluo"` - built-in high-contrast qualitative palettes
- `"viridis"`, `"plasma"`, `"magma"` - sequential (perceptually uniform) colormaps — for ordered/numeric data, not unordered categories

⚠️ **ColorBrewer names are NOT implemented** — `"paired"`, `"set1"`/`"set2"`/`"set3"`, `"pastel1"`/`"pastel2"`, `"dark2"`, `"accent"` do not exist in the engine. Passing any of them produces a broken all-white scheme with no error. Use one of the names above instead.

Separately, `["count", "spectrum", stylePreset, hueStart, hueEnd]` (aliases: `spectral`) generates a hue-wheel sweep instead of picking from a fixed palette — `stylePreset` is one of `default`/`pastel`/`soft`/`hard`/`light`/`pale` (avoid `work`, it's broken upstream).

### Explicit CATEGORICAL Color Binding (colorscheme + values)

When you need to **pin specific colors to specific category values** (e.g., for cross-visualization color consistency), use **parallel `colorscheme` and `values` arrays** instead of a palette name.

**Two valid approaches for explicit CATEGORICAL color binding:**

**Option 1 — Parallel arrays (colorscheme + values):**
```javascript
.style({
    colorscheme: ["#e74c3c", "#27ae60", "#2980b9"],  // one color per category
    values:      ["Lombardia", "Toscana", "Veneto"],  // matching category labels
    colorfield:  "origin",                            // field that holds category values
    showdata:    "true"
})
```
- `colorscheme` and `values` must be the same length
- Position i in `colorscheme` is assigned to position i in `values`
- Any category value not listed in `values` falls back to the first color

**Option 2 — Function as colorscheme** (requires ixMaps engine ≥ 1.0.5 / ixmaps-flat ≥ 1.0.21 — older engine builds silently corrupt a literal function value instead of calling it):

There are two distinct function forms — they are NOT interchangeable, and neither one receives a bare "value" argument on its own; pick based on what you want to happen:

*(a) `["byvalue", fn]` — called once per distinct category value, receives just that value:*
```javascript
.style({
    colorscheme: ["byvalue", function (value) {
        var map = { "Lombardia": "#e74c3c", "Toscana": "#27ae60", "Veneto": "#2980b9" };
        return map[value] || "#aaaaaa";
    }],
    colorfield: "origin",
    showdata: "true"
})
```

*(b) A bare literal function — called once with the whole theme object, must fill in `theme.colorScheme` itself:*
```javascript
.style({
    colorscheme: function (theme) {
        var map = { "Lombardia": "#e74c3c", "Toscana": "#27ae60", "Veneto": "#2980b9" };
        var labels = theme.szColorField ? Object.keys(theme.colorFieldA) : theme.szLabelA;
        for (var i = 0; i < labels.length; i++) {
            theme.colorScheme[i] = map[labels[i]] || "#aaaaaa";
        }
    },
    colorfield: "origin",
    showdata: "true"
})
```
Form (a) is almost always what you want for per-category color lookups like this example. Form (b) is lower-level (same contract as the older `colorscheme: "functionName"` string-reference form) and only worth reaching for when you need to compute the whole array at once — e.g. deriving colors from `theme.nMin`/`theme.nMax`.

⚠️ A literal function passed anywhere it isn't one of these two forms (e.g. as `linecolor`, or nested inside a plain array without the `"byvalue"` marker) is not supported and will not be called.

**⚠️ What does NOT work:**
```javascript
// WRONG — ixMaps does not support inline colorfield with embedded hex values:
.style({
    colorfield: "color",   // field that contains "#e74c3c" etc.  ← NOT supported
    showdata: "true"
})
```

### Cross-Visualization Color Consistency

When a map is combined with an external chart (D3, ECharts, Vega, etc.) and both must use the **same colors per category**, build a shared color lookup and derive the ixMaps parallel arrays from it:

```javascript
// 1. Build shared color dictionary (sorted alphabetically → stable across renders)
const palette = ["#e74c3c", "#27ae60", "#2980b9", "#8e44ad", "#d35400" /*, ... */];
const allNames = [...new Set(data.map(d => d.region))].sort();
const regionColors = {};
allNames.forEach((name, i) => { regionColors[name] = palette[i % palette.length]; });

// 2. Use regionColors in the external chart (D3 example)
const color = name => regionColors[name];

// 3. Build parallel arrays for ixMaps layers
//    (nameMap translates data names → TopoJSON / ixMaps geometry names if needed)
const ixNames  = Object.keys(nameMap).filter(k => regionColors[k]).map(k => nameMap[k]);
const ixColors = Object.keys(nameMap).filter(k => regionColors[k]).map(k => regionColors[k]);

// 4. Apply to VECTOR layer — call on the already-captured `myMap` instance, not the
//    global `ixmaps.layer()`, or the theme builds but never attaches (SKILL.md Rule 1a)
myMap.layer("regions")
    .data({ obj: flowData, type: "json" })
    .binding({ position: "origin", position2: "destination" })
    .type("CHART|VECTOR|BEZIER|POINTER|AGGREGATE|SUM")
    .style({
        colorscheme: ixColors,   // parallel array
        values:      ixNames,    // parallel array
        colorfield:  "origin",
        sizefield:   "value",
        fillopacity: 0.67,
        showdata:    "true"
    })
    .define();

// 5. Apply identically to BUBBLE layer — same colorscheme + values
myMap.layer("regions")
    .data({ obj: bubbleData, type: "json" })
    .binding({ position: "region" })
    .type("CHART|BUBBLE|SIZE|VALUES|CATEGORICAL")
    .style({
        colorscheme: ixColors,
        values:      ixNames,
        colorfield:  "region",
        sizefield:   "total",
        fillopacity: 0.8,
        showdata:    "true"
    })
    .define();
```

**Key points:**
- Alphabetical sort of category names → deterministic color assignment across renders
- Same `colorscheme` / `values` arrays reused across all ixMaps layers → guaranteed consistency
- Name translation map needed when data labels differ from geometry labels (e.g., `"EMILIA ROMAGNA"` → `"Emilia-Romagna"`)
- Works for VECTOR, BUBBLE, DOT, and CHOROPLETH|CATEGORICAL layers

### Colored Bubbles with Independent Size and a Real Displayed Value

The natural-looking way to color a `CHART|BUBBLE` by one field while sizing it by another is
`style.colorfield` (as used above for CHOROPLETH/VECTOR/DOT). **It does not work on BUBBLE** —
confirmed against engine source (`maptheme.js`): the BUBBLE draw path recomputes color fresh
from the chart *value* (`nClass = nValue - 1; szColor = colorScheme[nClass]`) and never reads
`itemA[a].szColor`/`.nClass`, which is where `colorfield` resolution actually lands. Every
bubble silently renders as `colorScheme[0]` — no error, and the legend can even show the
correct per-class breakdown while every bubble on the map is one flat color, because the
legend reads a different, correctly-resolved code path.

**The engine's actual supported path for BUBBLE is simpler: bind the category field as `value`
directly** (the same field a plain single-field categorical bubble would use), and use
`binding.size` for the independently-driven radius:

```javascript
.binding({ lookup: "id", value: "categoryField", size: "numericField", title: "label" })
.type("CHART|BUBBLE|SIZE|CATEGORICAL")
.style({ colorscheme: [...], values: [...], normalsizevalue: "80", showdata: "true" })
```

This alone gets size + categorical color right. But `binding.value` is now spent on the
category — so `{{theme.item.data}}` (tooltip) and the on-bubble text label (`VALUES|DTEXT`)
have nothing left to show but the raw class index (or a constant `1`), not `numericField`'s
real value. Fix by mirroring the size field back in as the **displayed** value:

```javascript
.binding({ lookup: "id", value: "categoryField", size: "numericField", title: "label" })
.type("CHART|BUBBLE|SIZE|CATEGORICAL|VALUES|DTEXT|VALUEBACKGROUND|SUM")
.style({
    colorscheme: [...], values: [...],
    valuefield:  "numericField",     // same field name as binding.size
    normalsizevalue: "80", valuedecimals: 0, units: " ab.", showdata: "true"
})
```

- `style.valuefield` maps to the engine's `szValueField`; when it equals `szSizeField`
  (from `binding.size`), a dedicated branch substitutes the real size value for display —
  `{{theme.item.data}}` and the on-bubble label both show it correctly, tooltip included.
- `|SUM` changes what the **legend rows** aggregate: without it they show a per-class
  mean/representative value; with it, each row sums `valuefield` (i.e. the size field)
  across every item in that class — e.g. total population per acceleration class, not
  per-comune population.
- If you genuinely need `colorfield`-style semantics (color driven by a field that's neither
  the category nor the size field), switch the base shape from `BUBBLE` to `SYMBOL` —
  `CHART|SYMBOL|SIZE|CATEGORICAL` with `style.symbols: "circle"` looks pixel-identical to a
  bubble, and SYMBOL's draw path *does* read the colorfield-resolved per-item color, unlike
  BUBBLE's.

**Urban trees preset (species color + diameter size + GLOW):**
```javascript
.binding({ geo: "lat|lon", value: "SPECIE", size: "DIAMETRO", title: "LUOGO" })
.type("CHART|BUBBLE|CATEGORICAL|GLOW")
.style({
  colorscheme: [...],
  values: [...],               // species list, fixed order
  normalsizevalue: "220",
  scale: 0.32,
  fillopacity: 0.8,
  showdata: "true"
})
// map options: objectscaling:"dynamic", normalSizeScale:"5000"
```

### Color Scheme Examples

**Red-to-green gradient:**
```javascript
colorscheme: ["#ff0000", "#ffff00", "#00ff00"]
```

**Blue gradient (light to dark):**
```javascript
colorscheme: ["#e3f2fd", "#90caf9", "#42a5f5", "#1e88e5", "#1565c0"]
```

**Heat colors:**
```javascript
colorscheme: ["#ffeb3b", "#ff9800", "#ff5722", "#d32f2f"]
```

**Categorical with tableau:**
```javascript
colorscheme: ["100", "tableau"]
```

---

## Meta Configuration

### Tooltip Templates

**Default (always use):**
```javascript
.meta({
    tooltip: "{{theme.item.chart}}{{theme.item.data}}"
})
```

- `{{theme.item.chart}}` - Visual representation (bubble/chart)
- `{{theme.item.data}}` - Data values formatted

**Custom HTML tooltips:**
```javascript
.meta({
    tooltip: "<h3>{{field_name}}</h3><p>{{other_field}}</p>"
})
```

**Field placeholders:**
- Use `{{FIELD_NAME}}` to reference data fields
- For GeoJSON: reference properties directly
- HTML allowed: `<h1>`, `<p>`, `<strong>`, `<br>`, etc.

### Tooltip Examples

**Simple title:**
```javascript
.meta({
    tooltip: "<h3>{{name}}</h3>"
})
```

**Title + value:**
```javascript
.meta({
    tooltip: "<strong>{{name}}</strong><br>Population: {{population}}"
})
```

**Multi-field:**
```javascript
.meta({
    tooltip: "<h3>{{AMBITO}}</h3><p>{{LISTA_COMUNI}}</p><small>{{DESCRIZIONE}}</small>"
})
```

**Styled tooltip:**
```javascript
.meta({
    tooltip: "<div style='background: #333; color: white; padding: 10px;'>" +
             "<strong>{{name}}</strong><br>{{category}}</div>"
})
```

**Data only (no chart):**
```javascript
.meta({
    tooltip: "{{theme.item.data}}"
})
```

### `{{theme.item.chart}}` on a CHOROPLETH — sibling CHART theme in the tooltip

`{{theme.item.chart}}` does **not** always render the hovered theme's own chart. For a
**CHOROPLETH**, ixMaps' `__add_chart` scans all themes for a *sibling* chart theme to render
instead — so you can show a **per-feature line/sparkline (time series) inside a choropleth
tooltip** while the choropleth itself only carries a single value for colour. This is the
correct, native way to get "sparkline in the tooltip, not on the map" (no hand-rolled SVG).

The sibling is matched by **three conditions — all required**:

1. **Same base layer name** — the CHART theme must use the *same* `myMap.layer("NAME")` as the
   choropleth (so `szThemes` matches). Reuses the base geometry (see SKILL.md § Geometry Reuse Pre-flight Checklist).
2. **`szFlag` is a chart** — `CHART|…|PLOT|LINES` (or any `CHART`/`COMPOSECOLOR`).
3. **`title` binding == the choropleth's geo-key value** — ⚠️ **the trap.** CHART|PLOT items are
   keyed by *centroid coordinates*, so the primary key lookup fails and ixMaps falls back to
   matching the chart item's `szTitle` against the hovered choropleth's geo value
   (`hoveredItemId.split("::")[1]`). If you join on a **code** (base `id:"ISO3_CODE"`, choropleth
   `lookup:"countryiso3code"` → hovered item `…::IND`), the chart theme must bind
   **`title:"countryiso3code"`** (→ `szTitle "IND"`), **not** the human name. With the name the
   match silently fails and the tooltip shows the **class-distribution histogram** instead of the line.

**Switch the sparkline OFF the map but keep it in the tooltip** — give the CHART theme
scale-visibility thresholds so it isn't drawn at the working zoom, yet still feeds the tooltip:

```javascript
// choropleth: colour by latest year; its {{theme.item.chart}} will render the line below
myMap.layer("World_countries")
  .data({ obj: pivot, type: "jsondb" })
  .binding({ lookup: "countryiso3code", value: latestYear, title: "country_value" })
  .type("CHOROPLETH|QUANTILE|DOPACITYMAX")
  .style({ colorscheme: ["25","#F7FAF2","#669900"], showdata: "true", name: "choro" })
  .meta({ name: "choro", tooltip: "<b>{{country_value}}</b><br>{{theme.item.chart}}" })
  .define();

// sibling sparkline: SAME layer name, title == the join code, scale-gated off the map
myMap.layer("World_countries")
  .data({ obj: pivot, type: "jsondb" })
  .binding({ lookup: "countryiso3code", value: years.join("|"), title: "countryiso3code" }) // ← title = code
  .type("CHART|SYMBOL|SEQUENCE|PLOT|LINES|SIZE|AREA|LASTPOP|NOCLIP|BOX|BOTTOMTITLE|FAST")
  .style({
    colorscheme: ["#669900"], fillopacity: "0.1", scale: "0.06", linewidth: "10",
    maxvalue: "auto", xaxis: years.map(y => Number(y)%5===0 ? String(y) : " "),
    chartupper: "1:30000000", boxupper: "1:10000000", // hidden at world zoom
    valuescale: "0",          // ← suppress per-point value labels → clean line (else cluttered)
    showdata: "true", name: "curves"
  })
  .meta({ name: "curves", tooltip: "{{theme.item.chart}}" })
  .define();
```

- `chartupper`/`boxupper` keep the curve off the map until you zoom in; the tooltip
  chart renders regardless of those thresholds.
- If the choropleth join is by **name** instead of code, set the chart `title` to that same name field.
- Reference implementation: `flat_multi/.../pages/ACLED/political_violence.html`.

### Legend Title, Snippet & Description

A map's title/subtitle/description text belongs in ixMaps' own legend panel — via `.title()` on
the layer plus `meta.snippet` and `meta.description` — rather than a custom overlay `<div>` (see
SKILL.md § Map title, subtitle & description for the recommended pattern and code example).

**Why this works and persists across redraws:** `.meta({...})` fields are merged straight into
the theme's internal style object by the engine (`ixmaps.newTheme`: `for (i in theme.meta)
theme.style[i] = theme.meta[i]`), and the legend-rendering code (`ui/js/tools/legend.js`) reads
`styleObj.snippet`/`styleObj.description` fresh **every time it rebuilds the panel** — rendering
`snippet` as an `<h4>` right after the title and `description` as a `<div>` after the
auto-generated CATEGORICAL color-swatch list, before the chart-size slider. Because this happens
inside the engine's own redraw path (triggered by `markThemeClass`/`unmarkThemeClass`, zoom, and
pan), it survives all of them automatically — no reinjection code needed, unlike a hand-rolled
overlay injected via a one-shot `myMap.then()` call.

`.title(text)` sets `theme.style.title`, which the same renderer reads as the legend heading
(`themeObj.szTitle`). Calling `.legend("title")` on the **map builder** instead looks like the
obvious way to set a title, but it replaces the whole legend body the default renderer wires up —
confirmed by inspecting the DOM it produces, the color-swatch rows disappear entirely, leaving
only a bare title. This is why Critical Rule 11 says never call `.legend()` unless explicitly
requested.

---

## Complete API Flow

### Basic Flow

```javascript
// 1. Create map
ixmaps.Map("map", { mapType: "VT_TONER_LITE", mode: "info" })

// 2. Configure options
.options({
    objectscaling: "dynamic",
    normalSizeScale: "1000000",
    basemapopacity: 0.6,
    flushChartDraw: 1000000
})

// 3. Set view
.view({
    center: { lat: 42.5, lng: 12.5 },
    zoom: 6
})

// 4. Add layer(s) — the layer's own .title() becomes the legend heading; see
//    § Legend Title, Snippet & Description for subtitle/description text.
//    Don't call .legend() here unless you have no CATEGORICAL swatches to keep.
.layer(
    ixmaps.layer("layer_id")
        .data({ obj: data, type: "json" })
        .binding({ geo: "lat|lon", value: "population", title: "name" })
        .type("CHART|BUBBLE|SIZE|VALUES")
        .style({ colorscheme: ["#0066cc"], showdata: "true" })
        .meta({ tooltip: "{{theme.item.chart}}{{theme.item.data}}" })
        .title("Layer Title")
        .define()
);
```

### Multi-Layer Flow

```javascript
// IMPORTANT: Don't use 'map' as variable name - conflicts with ixMaps internals
const myMap = ixmaps.Map("map", { mapType: "white", mode: "info" })
    .options({ ... })
    .view({ ... });
    // title comes from each layer's own .title(); see § Legend Title, Snippet & Description

// Layer 1
myMap.layer(
    ixmaps.layer("layer1")
        .data({ ... })
        .binding({ ... })
        .type("...")
        .style({ ... })
        .meta({ ... })
        .title("Layer 1")
        .define()
);

// Layer 2
myMap.layer(
    ixmaps.layer("layer2")
        .data({ ... })
        .binding({ ... })
        .type("...")
        .style({ ... })
        .meta({ ... })
        .title("Layer 2")
        .define()
);
```

---

## Common Property Conflicts

Properties that look similar but are NOT interchangeable. Using the wrong one is silently ignored.

### Fill color vs border color vs opacity

| Goal | Preferred | Wrong (silently ignored) |
|---|---|---|
| Set fill color | `colorscheme: ["#hex"]` | `fillcolor`, `color`, `fill` |
| Set geometry border/outline color | `linecolor: "#hex"` | `strokecolor` (`bordercolor` is a *chart-box* border, not a geometry outline) |
| Set fill transparency | `fillopacity: 0.7` (`opacity` fades fill + stroke together — not the same property) | `alpha`, `fillOpacity` (camelCase) |
| Set border thickness | `linewidth: 1` | `strokewidth`, `borderwidth` |
| Make fill invisible | `colorscheme: ["none"]` | `fillopacity: 0` (ixMaps bug: silently coerced to `1` — fill shows fully opaque, the opposite of intended) |

### `colorscheme` vs `linecolor` — depends on geometry type

| Geometry | `colorscheme` controls | `linecolor` controls |
|---|---|---|
| **Polygon** | fill color | border/outline color |
| **Line** | stroke/line color | overridden by `colorscheme` — no effect |
| **VECTOR\|GRADIENT flow** | not used for gradient | gradient: use `linecolor: ["#from","#to"]` array |

### `normalSizeScale` vs `normalsizevalue` vs `scale`

| Property | Where | What it does |
|---|---|---|
| `normalSizeScale` | `.options()` | Map-level: the map zoom scale at which charts render at "normal" size. **Higher = smaller symbols** (reference scale is farther out). Required with `objectscaling: "dynamic"` — but only add `objectscaling`/`normalSizeScale` at all when a theme has a real per-item size value; on a fixed-size `CATEGORICAL` theme (sized via `normalsizevalue`/`scale` alone, no `binding.size`), skip both — see SKILL.md Silent Failure Hotspot #24. |
| `normalsizevalue` | `.style()` | Layer-level: the data value that maps to the default symbol size. **Higher = smaller symbols** (the reference value is above most data). Also works **without a `size` binding** — acts as fixed dot diameter for `BUBBLE|CATEGORICAL` themes (e.g. `"10"` → small dot). |
| `scale` | `.style()` | Layer-level: simple size multiplier on top of both above. Start at `1`. For fixed-size categorical bubbles, keep `scale:1` as the neutral baseline and expose it via a slider. |

### `lookup` vs `id` vs `geo`

| Property | Where | Use when |
|---|---|---|
| `geo` | `.binding()` | Binding data directly to geometry coordinates (point data) or GeoJSON geometry field |
| `id` | `.binding()` on FEATURE base | Exposes the join key from geometry for matching overlay rows |
| `lookup` | `.binding()` on CHOROPLETH/CHART overlay | The field in the overlay data that matches `id` in the FEATURE base |

Never put `lookup` in `.data()` — it belongs only in `.binding()`.

### `value` field on FEATURE layers

- `FEATURE` base layers that load only geometry don't need `value` in `.binding()` at all — omit it
- Exception: `FEATURE|SILENT` (graticule, backdrop) — also omit `value` and `showdata`
- `value: "$item$"` counts rows — use for simple feature rendering with a count fallback

### `CHART` vs `CHOROPLETH` — mutually exclusive

Never combine in a single type string.

| Use case | Type | Wrong |
|---|---|---|
| Points/symbols with data | `CHART|BUBBLE|SIZE` | ~~`CHART|CHOROPLETH`~~ |
| Region fill from joined data | `CHOROPLETH|QUANTILE` | ~~`CHART|CHOROPLETH`~~ |
| Region fill + geometry loaded together | `FEATURE|CHOROPLETH|QUANTILE` | ~~`CHART|FEATURE|CHOROPLETH`~~ |

### `myMap.layer("name")` vs `.meta({name: "name"})`

These look similar but are completely different identifiers:

| Identifier | Purpose | Used by |
|---|---|---|
| `myMap.layer("name")` | Geometry bucket — determines which FEATURE base provides coordinates | ixMaps renderer (geometry reuse) |
| `.meta({name: "id"})` | Theme identity — a handle to find the rendered theme at runtime | `changeThemeStyle`, `hideTheme`, `showTheme`, `removeTheme` |

Setting `myMap.layer("comuni")` does NOT make `changeThemeStyle("comuni", ...)` work — you must also set `.meta({name: "comuni"})`.

> ⚠️ **Layer name and meta `name` must be different strings.** If both are the same value, `changeThemeStyle` silently fails. Always use a distinct meta name:
> ```javascript
> myMap.layer("density")…meta({ name: "kde" })     // ✅ different — changeThemeStyle("kde") works
> myMap.layer("density")…meta({ name: "density" }) // ❌ same — changeThemeStyle silently no-ops
> ```

---

## View-Dependent Statistics — `ixmaps.data.getFacets()`

Compute category counts for the **currently visible map extent** after each render. Call inside `layerdraw` so counts always reflect the freshly drawn set.

### Minimal pattern — counters without sidebar

```javascript
myMap.on("layerdraw", function(e) {
    var themeObj = ixmaps.getThemeObj(e.id);
    if (!themeObj || !themeObj.fVisible) return;
    if (themeObj.szFlag && themeObj.szFlag.match(/SILENT|NOLEGEND/)) return;

    var facets = ixmaps.data.getFacets(
        themeObj.szFilter || "",    // current filter — read from theme, never a local variable
        "user_legend",              // facet mode
        ["myField"],                // fields to facet (array of field names)
        e.id,                       // theme id from the layerdraw event
        "map",                      // scope: "map" = visible extent only
        "NONUMERIC"                 // suppress range-slider for numeric-but-categorical fields
    );

    if (facets && facets.length) {
        var vc    = facets[0].valuesCount || {};  // { "value": count, ... }
        var total = facets[0].nValuesSum  || 0;   // total visible count
        document.getElementById("cnt-total").textContent = total.toLocaleString();
        document.getElementById("cnt-a").textContent = (vc["A"] || 0).toLocaleString();
        document.getElementById("cnt-b").textContent = (vc["B"] || 0).toLocaleString();
    }
});
```

### Return structure

Each element of the returned array corresponds to one requested field:

| Property | Type | Description |
|---|---|---|
| `facets[i].id` | string | Field name |
| `facets[i].values` | array | Unique values in visible extent |
| `facets[i].valuesCount` | object | `{ "value": count, … }` — count per category |
| `facets[i].nValuesSum` | number | Total count across all categories (= visible feature count) |

### Key rules

| Rule | Why |
|---|---|
| Always read `themeObj.szFilter` | The facet engine updates the theme filter internally — a local copy goes stale |
| `"map"` scope | Counts only features in the current viewport; omit or pass `""` for the full dataset — **except see the AGGREGATE/RELOCATE caveat below** |
| `"NONUMERIC"` last arg | Suppresses range-slider behaviour for fields like year codes or severity IDs that are numeric but categorical |
| Values in `valuesCount` are **strings** | Match with string keys even when data values are numbers: `vc["2"]`, not `vc[2]` |
| Call from `layerdraw`, not `viewchange` | `layerdraw` fires after each re-render (including post-pan/zoom), ensuring counts match what's actually drawn |

> ⚠️ **`getFacets` always walks `theme.indexA`/`itemA` — the items the theme actually drew for the current viewport — regardless of the scope argument.** For a `CHART|BUBBLE|...|AGGREGATE|RELOCATE` grid/hotspot layer that re-buckets on every pan/zoom, if the current view happens to show zero points for that theme, `getFacets` silently returns `[]` (with a console warning, no exception) **even with thousands of records loaded** — passing `""` or omitting scope does not recover the full dataset here, because there's nothing in `indexA`/`itemA` to read. This is correct/expected behavior for the "live visible counts" use case above; it's the wrong tool if you need the full, viewport-independent range or distinct values of a field (e.g. to size a slider's min/max once). For that, read `ixmaps.getThemeObj(name).objTheme.dbRecords` + `.dbFields` directly instead — the same technique EXTENSIONS_GUIDE.md's KDE pattern uses to pull raw columns straight from the loaded dataset.

---

## Quick Reference Card

### Essential Three Rules

1. ⚠️ **ALWAYS** include `.binding()` with `geo` and appropriate `value`
2. ⚠️ **ALWAYS** include `.type()` before `.style()`
3. ⚠️ **ALWAYS** include `showdata: "true"` in `.style()`
4. ⚠️ **ALWAYS** include `.meta()` with tooltip template

### Method Chain Order

```
ixmaps.layer(id)
  → .data()
  → .binding()     [REQUIRED]
  → .filter()      [optional]
  → .type("CHART|BUBBLE|SIZE|VALUES")  // point data
  → .type("FEATURE")                  // GeoJSON/TopoJSON
  → .style()       [MUST include showdata: "true"]
  → .meta()        [REQUIRED]
  → .title()
  → .define()      [REQUIRED]
```

### Quick Syntax

**Point data:**
```javascript
.binding({ geo: "lat|lon", value: "field", title: "name" })
```

**GeoJSON features:**
```javascript
.binding({ geo: "geometry", value: "$item$", title: "name" })
```

**Categorical:**
```javascript
.binding({ geo: "...", value: "category_field", title: "name" })
.type("...|CATEGORICAL")
.style({ colorscheme: ["100", "tableau"], showdata: "true" })
```

**Aggregation:**
```javascript
.binding({ geo: "lat|lon", value: "$item$", title: "location" })
.type("CHART|BUBBLE|SIZE|AGGREGATE")
.style({ gridwidthpx: "5", showdata: "true" })
```

---

## Graticule (world grid lines)

```javascript
(function() {
  var step = 10, features = [];
  for (var lon = -180; lon <= 180; lon += step) {
    var coords = [];
    for (var lat = -90; lat <= 90; lat += 2) coords.push([lon, lat]);
    features.push({ type:"Feature", geometry:{ type:"LineString", coordinates:coords }, properties:{} });
  }
  for (var lat = -80; lat <= 80; lat += step) {
    var coords = [];
    for (var lon = -180; lon <= 180; lon += 2) coords.push([lon, lat]);
    features.push({ type:"Feature", geometry:{ type:"LineString", coordinates:coords }, properties:{} });
  }
  myMap.layer("graticule")
    .data({ obj: { type:"FeatureCollection", features:features }, type: "geojson" })
    .binding({ geo: "geometry" })
    .type("FEATURE|SILENT")
    .style({ colorscheme: ["#7aaabb"], linewidth: 0.6 })
    .define();
})();
```
**Note:** `FEATURE|SILENT` layers do not need `value` in `.binding()` or `showdata` in `.style()` — omit both to avoid 'type not found' load errors. This is a scoped exception to SKILL.md Critical Rules 2/3 for `|SILENT` bases with no overlay (e.g. this decorative graticule) — see SKILL.md Rule 16a for why `|SILENT` on a base with an overlay is different (it kills the overlay's tooltip) and TROUBLESHOOTING.md § Tooltips Not Working.

Intermediate points every 2° ensure smooth curves in Lambert projection. Define graticule **before** the countries layer so it renders underneath.

---

## Time Slider — `timefield` in `.binding()`

Adding `timefield` to `.binding()` **automatically creates an interactive time slider** in the ixMaps legend panel.

```javascript
.binding({
    geo: "lat|lon",    // or "geometry" for GeoJSON
    value: "magnitude",
    title: "place",
    timefield: "time"  // ← field containing date/time values
})
```

Works with any layer type: CHART|BUBBLE, CHART|DOT, CHART|SYMBOL, FEATURE|CHOROPLETH, etc.

**Accepted time formats** (via JavaScript `new Date()`):
- Unix timestamp in **milliseconds** — `1707834000000` ✅ (best)
- ISO date string — `"2024-02-14"` ✅
- ISO datetime string — `"2024-02-14T08:30:00Z"` ✅

**Adaptive range buttons** (auto-shown based on total data span):

| Data span | Range buttons | Window size |
|-----------|--------------|-------------|
| < 1 day | (none) | single point |
| 1–7 days | Hour | 1-hour window |
| 7–55 days | Hour, Day | 1-hour or 1-day window |
| 55–365 days | Day, Week | 1-day or 7-day window |
| > 365 days | Week, Month | 7-day or 28-day window |

**Requirements:**
- `legend: 'open'` in `ixmaps.Map()` so slider is visible on load
- Time field must exist in data; if missing: `ERROR: timefield 'fieldname' not found!`

**Special values:** `timefield: "$index$"` — frame-based animation using row index

**Full example — USGS earthquake map:**
```javascript
const myMap = ixmaps.Map('map', { mapType: 'CartoDB - Dark matter', mode: 'info', legend: 'open' })
    .view({ center: { lat: 35, lng: -100 }, zoom: 4 });

myMap.layer('earthquakes')
    .data({ obj: geojsonData, type: 'geojson' })
    .binding({ geo: 'geometry', value: 'mag', title: 'place', timefield: 'time' })
    .type('CHART|BUBBLE|SIZE|VALUES')
    .style({ colorscheme: ['#ffffb2','#fecc5c','#fd8d3c','#f03b20','#bd0026'],
             fillopacity: 0.80, showdata: 'true', units: ' M' })
    .meta({ name: 'earthquakes-theme', tooltip: '{{place}} — M{{mag}}' })  // meta.name ≠ layer name
    .define();
```

---

## Programmatic Time Control — `ixmaps.setThemeTimeFrame()`

Filters a theme's visible features to a time window from JavaScript — without rebuilding the theme. Use when building a custom slider UI.

```javascript
ixmaps.setThemeTimeFrame(themeId, startTimeMs, endTimeMs);
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `themeId` | string | Must match `name` in `.meta({ name: '...' })` — NOT the layer name |
| `startTimeMs` | number | Window start as Unix timestamp (ms) |
| `endTimeMs` | number | Window end as Unix timestamp (ms) |

**Requirements:** theme must have `timefield` in `.binding()`; use `legend: 'closed'` to hide built-in slider.

**Pattern — load once, filter on slider move:**
```javascript
myMap.layer('quakes')
    .data({ obj: allFeatures, type: 'geojson' })
    .binding({ geo: 'geometry', value: 'mag', timefield: 'time' })
    .meta({ name: 'quakes-theme' })   // meta.name ≠ layer name
    .define();

slider.addEventListener('input', function () {
    var endMs   = Number(this.value);
    var startMs = endMs - windowMs;
    ixmaps.setThemeTimeFrame('quakes-theme', startMs, endMs);  // matches meta.name
});
```

| Approach | `legend` | When to use |
|----------|----------|-------------|
| `timefield` + `legend: 'open'` | open | Quick built-in slider |
| `timefield` + `setThemeTimeFrame()` | closed | Custom slider UI, full programmatic control |

> ⚠️ **One slider driving multiple themes: call `setThemeTimeFrame(null, start, end)`, not one call per theme.** On ixmaps-flat builds before v1.0.24, `setThemeTimeFrame` debounced through a timer shared across *all* themes, so calling it back-to-back for theme A, then B, then C in the same tick (`themeNames.forEach(name => ixmaps.setThemeTimeFrame(name, min, max))`) silently cancelled A's and B's pending updates — only the last call actually applied, no error. Passing `null` as `themeId` updates every loaded theme in one atomic pass through that same debounce, so it can't collide with itself — this is also what the engine's own built-in time slider uses internally. Fixed at the source in v1.0.24 (per-theme debounce), but `setThemeTimeFrame(null, ...)` remains the safe, version-independent pattern for a multi-theme slider — use it unless you've confirmed the pinned CDN build is ≥ 1.0.24.

---

## CHART|USER — Custom Draw Functions

Lets you draw fully custom SVG shapes at each feature centroid using D3.

**Required dependencies** (load after ixmaps.js):
```html
<script src="https://d3js.org/d3.v3.min.js"></script>
<!-- pre-built options: -->
<script src="https://cdn.jsdelivr.net/gh/gjrichter/ixmaps-flat@1/usercharts/d3/chart.js"></script>       <!-- pinnacleChart -->
<script src="https://cdn.jsdelivr.net/gh/gjrichter/ixmaps-flat@1/usercharts/d3/arrow_chart.js"></script> <!-- arrowChart -->
```
Load order between these scripts does not matter:

| Draw function | Scripts needed |
|---|---|
| `arrowChart` | `d3.v3.min.js` + `arrow_chart.js` |
| `pinnacleChart` | `d3.v3.min.js` + `chart.js` + `arrow_chart.js` |

Note: `ixmaps-flat` with **hyphen** (not underscore).

**Layer definition:**
```javascript
myMap.layer("myLayer")
    .data({ obj: data, type: "json" })
    .binding({ lookup: "joinField", value: "mainValue", title: "nameField" })
    .type("CHART|USER|SIZE|VALUES")
    .style({
        userdraw:         "myChart",   // must match window.ixmaps.myChart function name
        colorscheme:      ["#c62828","#1b5e20"],
        rangecentervalue: 0,
        fillopacity:      0.85,
        rangescale:       0.2,         // ← height factor, see Sizing below
        showdata:         "true"
    })
    .define();
```

**Sizing `pinnacleChart` and `arrowChart`** (measured on ixmaps-flat `@1`):

`height = base × (value / normalsizevalue)^(1 / sizepow) × rangescale × scale`

With `normalSizeScale: "8000000"` at zoom 6, `base` is about **320 px for `pinnacleChart`** and 60 px for `arrowChart`.
Charts grow as you zoom in.

| Key | Effect |
|---|---|
| `normalsizevalue` | the value drawn at full height. If omitted, it is **the theme's own maximum** |
| `rangescale` | peaks: height, and more mildly the label; the width stays. Arrows: the whole chart |
| `scale` | the whole chart: height, width and label |
| `sizepow` | default `2` (square root, keeps small values visible); `1` = height proportional to the value |

- **Starting point for peaks on a country map:** `normalsizevalue` = the largest value, `rangescale: 0.35` (tallest peak
  ~110 px). If labels still overlap, add `scale: 0.5` and raise `rangescale` to `0.7`.
- ⚠️ **Two themes meant to be compared need the same `normalsizevalue` and `sizepow`.** If it is omitted, each theme fills
  the full height with its own maximum, so equal peaks stand for different values. No error.

**Multiple data fields** — use `values:` (pipe-separated):
```javascript
.binding({ lookup: "name", values: "wind_speed|wind_dir|precip", title: "name" })
// args.value  === args.values[0]
// args.values[1] === wind_dir, args.values[2] === precip
// ⚠️ args.item.szLabel is ALWAYS null in CHART|USER — do not use as lookup key
```

**Key `args` properties in draw function:**

| Property | Source |
|----------|--------|
| `args.value` | first field in `value:` / `values:` |
| `args.values[]` | all pipe-separated fields |
| `args.theme.colorScheme` | `colorscheme` array |
| `args.theme.nMax` / `nMin` | auto-computed range |
| `args.theme.nRangeScale` | `rangescale` property (your function must apply it) |
| `args.theme.fillOpacity` | `fillopacity` |
| `args.theme.szUnits` | `units` |
| `args.maxSize` | computed max display size |
| `args.item.szTitle` | title from binding |
| `args.target` | CSS selector for SVG element |

**Minimal draw function skeleton:**
```javascript
window.ixmaps = window.ixmaps || {};
ixmaps.myChart_init = function (SVGDocument, args) { /* shared SVG defs once */ };
ixmaps.myChart = function (SVGDocument, args) {
    var val     = args.value || 0;
    var nHeight = args.maxSize * 20 * (args.theme.nRangeScale || 1);
    if (!args.item || nHeight === 0) return false;
    var sc      = nHeight / 900;
    var szColor = args.color || args.theme.colorScheme[args.class || 0];
    var svg = d3.select(args.target);
    var g   = svg.append("g").attr("transform", "scale(" + sc + ")");
    g.append("rect")
        .attr("x", -30).attr("y", -900).attr("width", 60).attr("height", 900 * (val / args.theme.nMax))
        .attr("style", "fill:" + szColor + ";fill-opacity:" + args.theme.fillOpacity);
    return { x: 0, y: 0 };
};
```

**Type flags for CHART|USER:**
`USER` (required) · `SIZE` · `VALUES` · `TITLE` · `ZOOM` · `SILENT`

**Pre-built functions:**

| Script | `userdraw` value | Shape |
|--------|-----------------|-------|
| `chart.js` | `"pinnacleChart"` | triangle/peak with gradient |
| `arrow_chart.js` | `"arrowChart"` | up/down arrows for signed values |

### Pre-built functions: modifiers

The `userdraw` style property names the draw function (`"pinnacleChart"` or `"arrowChart"`).
Key type modifiers used with USER charts:

| Modifier | Role |
|---|---|
| `DIFFERENCE` | computes `value[1] − value[0]` from a `"a\|b"` binding |
| `NONEGATIVE` | **render flag** — suppresses drawing the chart symbol where the computed value ≤ 0 (data row is still processed; only rendering is skipped) |
| `RELOCATE` | relocates the chart symbol to the geometry centroid |
| `BOX` | adds a background box behind the label |
| `BOTTOMTITLE` | places title below the chart symbol |
| `NOLEGEND` | excludes this layer from the map legend |

### Split-winner pattern — two layers from one dataset, no pre-filtering needed

```javascript
// Layer A — shows only communes where Sì wins (voti_si − voti_no > 0)
myMap.layer("comuni")
    .data({ url: DATA_URL, type: "csv" })
    .binding({ lookup: "cod_istat", value: "voti_no|voti_si", title: "desc_com" })
    .type("CHART|USER|3D|DIFFERENCE|AGGREGATE|RECT|RELOCATE|SUM|VALUES|NONEGATIVE|BOX|BOTTOMTITLE|NOLEGEND")
    .style({
        name:             "chart_si",
        userdraw:         "pinnacleChart",
        colorscheme:      SI_COLORS,
        sizepow:          2,
        normalsizevalue:  1000000,   // the largest margin; the SAME value in both layers
        rangescale:       0.35,
        aggregationfield: "desc_com",
        titlefield:       "desc_com",
        datafields:       ["desc_com","desc_prov","margin_f"],
        showdata:         "true"
    })
    .meta({ name: "chart_si", tooltip: "{{desc_com}}<br>voti in più Sì: {{raw.margin_f}}" })
    .define();

// Layer B — shows only communes where No wins: swap binding order, NONEGATIVE drops the rest
myMap.layer("comuni")
    .data({ url: DATA_URL, type: "csv" })
    .binding({ lookup: "cod_istat", value: "voti_si|voti_no", title: "desc_com" })  // ← swapped
    .type("CHART|USER|3D|DIFFERENCE|HEADTAIL|AGGREGATE|RECT|RELOCATE|SUM|VALUES|NONEGATIVE|NOLEGEND")
    .style({ name: "chart_no", userdraw: "pinnacleChart", colorscheme: NO_COLORS,
             sizepow: 2, normalsizevalue: 1000000, rangescale: 0.35,   // same as Layer A, or heights are not comparable
             aggregationfield: "desc_com", titlefield: "desc_com", showdata: "true" })
    .meta({ name: "chart_no", tooltip: "..." })
    .define();
```
> Binding order determines sign: `"a|b"` → `b − a`. With `NONEGATIVE`, only locations where the result > 0 get a chart drawn. Swapping `a` and `b` between two layers gives "A wins" vs "B wins" without any data pre-processing.
> With `datafields` set, the tooltip can only use the fields listed there. `{{raw.fieldname}}` works only for values that parse as a number (`"12.345"`, not `"1.234.567"`).

### Rotated arrowChart wrapper — tilt arrows left/right to distinguish two groups visually

Redirect `args.target` to a rotated child `<g>` before calling the standard `arrowChart`, then restore it. The outer group keeps its ixmaps-assigned translate; only the drawn shapes rotate.

```javascript
window.ixmaps = window.ixmaps || {};

function makeRotatedArrowChart(angle) {
  return function(SVGDocument, args) {
    var origTarget = args.target;
    var rotG = d3.select(origTarget)
                 .append("g")
                 .attr("transform", "rotate(" + angle + ")")
                 .node();
    args.target = rotG;
    var result = ixmaps.arrowChart(SVGDocument, args);
    args.target = origTarget;
    return result;
  };
}
ixmaps.arrowChartLeft_init  = function(s,a) { if (typeof ixmaps.arrowChart_init === "function") ixmaps.arrowChart_init(s,a); };
ixmaps.arrowChartRight_init = function(s,a) { if (typeof ixmaps.arrowChart_init === "function") ixmaps.arrowChart_init(s,a); };
ixmaps.arrowChartLeft  = makeRotatedArrowChart(-15);   // ← tilts left  (e.g. CS/left bloc)
ixmaps.arrowChartRight = makeRotatedArrowChart(+15);   // → tilts right (e.g. CDX/right bloc)
```

Then use `userdraw: "arrowChartLeft"` / `userdraw: "arrowChartRight"` in `.style()`.

### Simultaneous theme stacking on one layer — two themes rendered at the same position

Calling `.define()` multiple times on the same layer name *adds* themes (they stack). Use this when you need two independent visual signals at the same geo-coordinates (e.g. one red arrow group + one blue arrow group). Each theme must have a distinct `name` in `.meta()` so they can be removed independently.

```javascript
// Both themes render simultaneously on layer "sedi"
// Pre-filtered: csWins has only sedes where CS leads; cdWins only where CDX leads
myMap.layer("sedi")
  .data({ obj: csWins, type: "json" })
  .binding({ geo: "sez_da", value: "margin" })
  .type("CHART|USER|SIZE|VALUES")
  .style({ userdraw: "arrowChartLeft", colorscheme: ["#e74c3c","#e74c3c"],
           normalsizevalue: 100, rangescale: 0.5, fillopacity: 0.85,
           showdata: "true", units: " voti", valuedecimals: 0 })
  .meta({ name: "cs_dom", title: "CS in testa", tooltip: "..." })
  .define();                               // ← adds theme, does NOT replace

myMap.layer("sedi")
  .data({ obj: cdWins, type: "json" })
  .binding({ geo: "sez_da", value: "margin" })
  .type("CHART|USER|SIZE|VALUES")
  .style({ userdraw: "arrowChartRight", colorscheme: ["#2980b9","#2980b9"],
           normalsizevalue: 100, rangescale: 0.5, fillopacity: 0.85,
           showdata: "true", units: " voti", valuedecimals: 0 })
  .meta({ name: "cd_dom", title: "CDX in testa", tooltip: "..." })
  .define();                               // ← stacks on top of cs_dom

// To refresh: remove both by name, then redefine
myMap.then(function(api) {
  try { api.removeTheme("cs_dom"); } catch(e) {}
  try { api.removeTheme("cd_dom"); } catch(e) {}
  // ... redefine both
});
```

> ⚠️ Stacking only works correctly when the two datasets are **mutually exclusive** per feature (e.g. pre-filtered so each sede appears in at most one theme). If the same `sez_da` id appears in both, both themes draw at that location and visually overlap.

### Invisible point anchor layer — load centroid geometry without rendering anything

```javascript
// Required when CHART|USER layers need to snap to precise urban centroids
// For POINT geometry: colorscheme:["none"] + scale:0 suppress the dot completely.
// (Do NOT rely on fillopacity:0 — ixMaps coerces it to 1, so it never hides anything.)
myMap.layer("centroids")
    .data({ url: CENTROIDS_URL, type: "geojson" })
    .binding({ geo: "geometry", id: "PRO_COM", title: "PRO_COM" })
    .type("FEATURE|NOLEGEND")
    .style({
        colorscheme: ["none"],
        scale:       0,         // ← required for point geometry
        linecolor:   "none",
        linewidth:   0,
        showdata:    "true"
    })
    .define();
```

**Suppressing tooltips on FEATURE layers:**
```javascript
.type("FEATURE|SILENT")   // .meta({tooltip:""}) alone is NOT enough
```

---

For more information:
- **SKILL.md** - Skill decision guide and critical rules
- **EXAMPLES.md** - Complete working examples
- **TROUBLESHOOTING.md** - Common issues and fixes
