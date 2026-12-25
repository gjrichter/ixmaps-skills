# Extensions Guide — Client-Side Computed Layers (Turf.js & external libraries)

How to use an external JS library (Turf.js, d3-contour, simple-statistics, …) to
**compute a derived GeoJSON layer at runtime** and inject it into an ixMaps map as
a normal theme. The flagship example is a **weighted KDE (Kernel Density
Estimation) "danger index" heatmap**; the same pattern fits any computed overlay
(isolines, buffers, hulls, clustering, …).

> **Runnable scaffold → `template-kde.html`.** This guide explains the *concepts*
> and the two things you customize; the template is the complete, copy-and-fill file.
> ixMaps draws; the library computes.
>
> Also here: **server-rendered raster overlays** (`WMS|IMAGE`) → § WMS / External Raster Overlays.

---

## The extension pattern (4 steps)

1. **Load the library** via CDN, after `ixmaps.js`.
2. **Read the data you need** — usually the *currently visible* records of an
   existing theme, so the computation follows pan/zoom/filter.
3. **Compute a GeoJSON FeatureCollection** with the library.
4. **Inject it** as a layer and add it through the **map promise**, removing any
   previous instance first so it can be recomputed repeatedly:

```javascript
var _mapPromise = ixmaps.Map("map", {...}, map => map.view(...).layer(__host));

function inject(fc) {
    var def = ixmaps.layer("computed")
        .data({ obj: fc, type: "geojson" })   // obj: = inline data
        .binding({ geo: "geometry" })          // no value for SILENT
        .type("FEATURE|CHOROPLETH|SILENT")     // CHOROPLETH → changeThemeStyle works
        .style({ colorscheme: "#cc2200", fillopacity: 0.15, linewidth: 0.01 })
        .meta({ name: "computed" })            // unique name → remove/restyle target it
        .define();
    _mapPromise.then(api => { try { api.removeTheme("computed"); } catch(e){} api.layer(def); });
}
```

**Two requirements** (both in API_REFERENCE.md): include **`CHOROPLETH`** in the
type or `changeThemeStyle` (e.g. an opacity slider) silently no-ops; give the layer
a **unique `meta.name`** or `removeTheme`/`changeThemeStyle` hit the wrong theme.

---

## Reading the visible records of a theme

```javascript
var objTheme  = ixmaps.getThemeObj("chart");
var dbRecords = objTheme.objTheme.dbRecords;   // all rows (array of arrays)
var dbFields  = objTheme.objTheme.dbFields;    // [{id:"FERITI"}, …] column meta
var iField    = dbFields.findIndex(f => f.id === "FERITI");   // column index by name

var recIdx = [];                               // visible record indices
objTheme.indexA.forEach(ix => {                // indexA = visible items
    var item = objTheme.itemA[ix];
    if (!item) return;
    if (item.dbIndex != null) recIdx.push(item.dbIndex);          // single record
    if (Array.isArray(item.dbIndexA)) item.dbIndexA.forEach(d => recIdx.push(d));  // aggregated cell
});
```

**Coordinates depend on the data source:**

| Source | Coordinates in… | Read with |
|---|---|---|
| **CSV** lat/lng columns | `dbFields` columns | `+rec[iLat]`, `+rec[iLng]` |
| **TopoJSON / GeoJSON** points | the `geometry` field (JSON string) | `JSON.parse(rec[iGeo]).coordinates` → `[lng, lat]` |

---

## Weighted KDE — the two things you customize

The template carries the full engine (Gaussian KDE on a zoom-adaptive grid →
`turf.isobands` → stacked polygons). For your data you edit only:

**(A) coordinate extraction** — pick the row matching your source (table above).

**(B) the weight = the "index".** This is the whole point of a *weighted* KDE —
change it to ask a different question:

| Goal | Weight expression |
|---|---|
| **Danger / severity** (template default) | `deaths*10 + injured` (fatalities dominate) |
| Plain incident frequency | `1` for every point |
| Single field | `(+rec[iWeight] || 1)` |
| Custom severity index | `deaths*9 + injured*3 + 1` (equivalent-accident style) |

Floor the weight to `>= 1` if every record should contribute regardless of casualties.

---

## Why the "stacked isobands" trick works

`turf.isobands` returns **rings** (donuts) between successive break values. The
template discards the holes (keeps only `coordinates[0]`), so each band becomes a
*filled* blob: the 0.15 band covers everything above 0.15, the 0.30 band a smaller
area on top, etc. Drawn with **one color + one opacity**, the overlaps stack — the
peak (under all 4 bands) is darkest, the fringe lightest. A single `fillopacity`
slider rescales the whole ramp at once.

---

## Performance

- **Sample record indices *before* parsing geometry** — parsing tens of thousands
  of `geometry` JSON strings per redraw is the bottleneck; cap to `ptCap` first.
- **Debounce** the recompute 200–300 ms (pan/zoom fire many draw events).
- **Scale bandwidth + grid budget with zoom** (the template's table) — a fine grid
  at region zoom is wasted; a coarse grid at street zoom looks blocky.
- KDE is O(gridCells × points); both are bounded by the zoom table, so a redraw
  stays in the tens-of-ms range.

---

## Gotchas

- **Capture the map promise** (`var _mapPromise = ixmaps.Map(...)`) — the layer is
  injected via `_mapPromise.then(api => api.layer(def))`, recomputed repeatedly,
  not added at build time.
- **Remove before re-adding** every recompute, or duplicate layers stack up.
- **`fillopacity: 0` is coerced to 1** — hide a fill with `colorscheme: ["none"]`.
- **`CHOROPLETH` + unique `meta.name`** are both required for the opacity slider.
- **Guard `typeof turf === "undefined"`** so the map still works if the CDN fails.
- **Host theme must be drawn first** — the recompute reads its `objTheme` record
  store, which exists only after the theme has loaded/drawn. Recompute on its
  draw event (debounced).

---

## WMS / External Raster Overlays (Copernicus, EEA, Esri REST services)

ixMaps has a native `WMS|IMAGE` theme type for dropping a **server-rendered raster image** on the map (e.g. Copernicus Land Monitoring Service layers — Urban Atlas, Riparian Zones — hosted by EEA):

```javascript
// Single, always-visible WMS layer — inline form (default per SKILL.md Rule 1a; no swap needed here)
ixmaps.Map("map", {
        mapType: "VT_TONER_LITE",
        mode:    "pan",
        width:   window.innerWidth + "px",     // ⚠️ MUST be explicit pixels — see gotcha below
        height:  window.innerHeight + "px",
        legend:  "closed"
    },
    map => map.view({ center: { lat: 45.4642, lng: 9.1900 }, zoom: 12 }).options({ basemapopacity: "0.6" })
        .layer("urban_atlas")
            .type("WMS|IMAGE|NOLEGEND")
            .data({ server: "https://image.discomap.eea.europa.eu/arcgis/rest/services/UrbanAtlas/UA_UrbanAtlas_2018/MapServer/export" })
            .style({ opacity: "0.8", layerupper: "1:750000" })   // layerupper = scale-gate; hides layer when zoomed out past this denominator
            .define()
);
```

- **`type("WMS|IMAGE|...")`** — the `data({server: url})` value goes to an internal `szServer`/Esri REST **`MapServer/export`** (or `ImageServer/exportImage`) endpoint — `?f=image&transparent=true&bbox=...&bboxSR=4326&size=W,H` gets appended automatically. This is **not** literal OGC `WMS GetMap` syntax — a true OGC WMS endpoint (`SERVICE=WMS&REQUEST=GetMap&...`) will not work here. EEA hosts Copernicus datasets on Esri ArcGIS Server, so their REST `export` endpoints are the correct URLs to use (find one via the ArcGIS REST metadata: `.../MapServer?f=json`, or by dropping `/WMSServer` and appending nothing to the base `MapServer` URL).
- **`layerupper` / `layerlower`** (style props) — scale-string gates (`"1:750000"`) that hide the theme above/below a given map-scale denominator; use this instead of hand-rolled zoom-threshold JS.
- No `.data({url:...})`/`.binding()` needed — this theme type draws one image per redraw, not per-record data.

> ⚠️ **Critical gotcha:** `width`/`height` in the `ixmaps.Map()`/`ixmaps.embed()` options **must be explicit pixel strings** (`window.innerWidth + "px"`), never `"100%"`. Percentage sizing breaks this theme's internal SVG scale math — the image request still fires and succeeds (confirm via network tab), but the `<image>` element renders a few SVG-units across, i.e. invisible. This affects both the modern `ixmaps.Map()` loader and the classic `ixmaps.embed()` + `htmlgui_flat.js` path identically — it is a sizing-string issue, not an old-API-vs-new-API issue.
>
> Also don't be alarmed by tiny `width`/`x`/`y` numbers on the `<image>` element in devtools (e.g. `width:1.3`) — those are the engine's internal SVG user-coordinate space, scaled up by the outer `<svg>` viewBox to real pixel size. Verify visibility with a screenshot, not by eyeballing those attribute values.

**Switchable WMS layers (e.g. a dataset picker for several Copernicus/EEA services)** — the same **stable `meta.name` → auto-replace** pattern from RUNTIME_CONTROLS.md § Swappable themes works identically for `WMS|IMAGE` themes, confirmed with a 4-layer Copernicus showcase (Urban Atlas / Riparian Zones / Corine Land Cover / Imperviousness Density) switched via button clicks with no stacking or ghosting:

```javascript
var WMS_THEME_NAME = "copernicus-wms";   // same name every time = auto-replace, no removeTheme needed

function setLayer(cfg) {
    myMap.then(function (api) {
        myMap.layer("copernicus")                    // layer name is arbitrary for WMS|IMAGE (no geometry to bind)
            .type("WMS|IMAGE|NOLEGEND")
            .data({ server: cfg.server })
            .style(Object.assign({ opacity: "0.8" }, cfg.style))
            .meta({ name: WMS_THEME_NAME })
            .define();
    });
}
```

Endpoints used in that showcase, all under `https://image.discomap.eea.europa.eu/arcgis/rest/services/`:

| Dataset | Path |
|---|---|
| Corine Land Cover 2018 | `Corine/CLC2018_WM/MapServer/export` |
| Urban Atlas 2018 | `UrbanAtlas/UA_UrbanAtlas_2018/MapServer/export` (use `layerupper: "1:750000"`) |
| Riparian Zones | `RiparianZones/LCLU/MapServer/export` |
| Imperviousness Density 2015 | `GioLandPublic/HRL_ImperviousnessDensity_2015/MapServer/export` |

> ⚠️ **403 from the EEA servers.** On 2026-12-25 every request got `403 Forbidden`, including the service catalogue and a
> plain browser tab. The map then shows only the basemap; the console may report `ERR_BLOCKED_BY_ORB`, because the 403 page
> is not an image. Open the `/export` URL in a browser first. If it fails there too, the map code is not the cause: tell
> the user the raster is unverified instead of changing the code.

Each `setLayer(cfg)` call swaps the raster in place — no `removeTheme` call needed as long as `meta.name` stays constant across all options in the picker.

---

> Complete runnable file → **template-kde.html**
> Inline-GeoJSON injection & SILENT layers → **API_REFERENCE.md § Silent/background layer**
> meta.name uniqueness → **API_REFERENCE.md § `myMap.layer("name")` vs `.meta({name: "name"})`**
