# Runtime Controls (Filters & Layer Toggles)

> Reference detail for **SKILL.md § Runtime Controls**, **§ Multi-Layer Join Pattern · B** and
> **§ Switching projection at runtime**. Patterns for interactive UI controls
> (checkboxes, dropdowns, clickable legends, URL sync) that modify the map after it's loaded.

Use these patterns when you need interactive UI controls (checkboxes, dropdowns) that modify the map after it's loaded.

## Filtering data across all layers — `changeThemeStyle`

`changeThemeStyle(themeName, styleString, mode)` modifies a live layer property and triggers a re-render. For aggregate layers (grid counts, sparklines) it also **re-aggregates** — cells recount correctly with only the filtered rows.

**Mode values:**

| Mode | Behaviour |
|------|-----------|
| `"set"` | Replace property with the given value (default) |
| `"remove"` | Delete the property entirely |
| `"factor"` | Multiply the current numeric value by the given factor (e.g. `"gridwidthpx:1.1"` → 10% larger) |
| `"set\|silent"` | Set value WITHOUT triggering a redraw (use for low-priority zoom tweaks) |

**Prerequisites:**
1. Every layer that should respond must have `name` in its `.meta()` (see Rule 21)
2. Must call via the **Promise API** — `myMap.then(map => ...)` — NOT the fluent chain

```javascript
function applyFilter(activeValues) {
  // activeValues = array of selected values, e.g. ["M", "F"]
  const szFilter = (activeValues.length === totalCount)
    ? null   // all selected → remove filter
    : 'WHERE fieldName in (' + activeValues.join(',') + ')';

  myMap.then(function(map) {
    ['layerNameA', 'layerNameB', 'layerNameC'].forEach(function(id) {
      if (szFilter) {
        map.changeThemeStyle(id, 'filter:' + szFilter, 'set');
      } else {
        map.changeThemeStyle(id, 'filter', 'remove');
      }
    });
  });
}
```

> ⚠️ `ixmaps.map().changeThemeStyle()` returns `{szMap: null}` and silently does nothing — that form cannot find the live map instance.

**Other common `changeThemeStyle` uses — opacity and grid size sliders:**

```javascript
// Opacity slider (fillopacity is 0–1, slider is 0–100)
opSlider.addEventListener('input', function () {
  myMap.then(function(api) {
    api.changeThemeStyle("layerName", "fillopacity:" + (+this.value / 100), "set");
  }.bind(this));
});

// Grid cell size slider (px value as plain number string)
gridSlider.addEventListener('input', function () {
  myMap.then(function(api) {
    api.changeThemeStyle("layerName", "gridwidthpx:" + this.value, "set");
  }.bind(this));
});
```

**All themes at once — `null` as the theme name.** `changeThemeStyle(null, …)` applies the change to
**every theme except FEATURE themes** (base geometries are skipped), no `meta.name` needed. This is
the standard wiring for one "chart size" slider that resizes all chart themes together:

```javascript
// global form (leading null = the map; two identical leading args are shifted)
sizeSlider.addEventListener('input', function () {
  ixmaps.changeThemeStyle(null, null, 'scale:' + this.value, 'set');
});
// handle form
myMap.then(api => api.changeThemeStyle(null, "scale:1.5", "set"));
```

Use `"set"` for a slider (the slider value *is* the scale); `"factor"` compounds on every input
event and only suits +/- step buttons. `"scale:0"` is ignored (flat treats it as a zero resize
factor and skips it).

**Modes** (3rd argument): `set`, `remove`, `factor` (current × v), `add`/`delta` (current + v),
`pow` (current^v, not for `scale`). The arithmetic modes apply to numeric properties only
(`scale`, `opacity`, `fillopacity`, `valuescale`, `linewidth`, `gridwidthpx`, `normalsizevalue`,
`maxcharts`, …); anything else is simply set. `silent` / `fast` / `direct` (e.g. `"set|silent"`)
only suppress the "... processing ..." message — the theme is **still redrawn**.

> ❌ Wrong (silently ignored): `api.changeThemeStyle("name", "fillopacity", "0.5")` — the second argument must be `"prop:value"`, not two separate arguments for property and value.

## Region selector with zoom navigation

Use a `<select>` dropdown to filter all theme layers to a single geographic region **and** pan/zoom to it. The map needs to be declared as `var myMap` (not `const`) in outer scope so both `buildMap()` and `changeRegion()` can access it.

**Key facts:**
- Filter uses single-value equality: `WHERE field = value`
- Empty `<option value="">` is the "show all" sentinel — triggers filter removal
- Navigation uses `myMap.view()` called **outside** `.then()` — it is safe to call on the fluent chain after init
- `myMap.view()` only pans/zooms; it does not reset layers

**REGION_VIEWS lookup table:**
```javascript
const REGION_VIEWS = {
    "":  { lat: 42.5, lng: 12.5, zoom: 6 },   // full extent
    "1": { lat: 44.9, lng:  7.9, zoom: 8 },
    // ... one entry per region code
};
```

**changeRegion function:**
```javascript
var myMap;   // outer scope — shared by buildMap() and changeRegion()

function changeRegion(code) {
    var THEME_NAMES = ["themeA", "themeB", "themeC"];  // all named themes that should filter
    var filterStr = code ? "WHERE regionField = " + code : null;
    var v = REGION_VIEWS[code] || REGION_VIEWS[""];

    myMap.then(function(m) {
        THEME_NAMES.forEach(function(name) {
            if (filterStr) {
                m.changeThemeStyle(name, "filter:" + filterStr, "set");
            } else {
                m.changeThemeStyle(name, "filter", "remove");
            }
        });
    });

    myMap.view({ center: { lat: v.lat, lng: v.lng }, zoom: v.zoom });
}

function buildMap() {
    myMap = ixmaps.Map("map", { ... });
    // ...layers...
}
```

**Overlay selector UI** — centered over the map, no background bar, map interaction passes through the wrapper:
```html
<!-- CSS -->
#region-bar {
    position: absolute;
    top: 20px; left: 50%; transform: translateX(-50%);
    z-index: 1001;
    display: flex; align-items: center; gap: 8px;
    pointer-events: none;        /* wrapper is click-through */
}
#region-bar label {
    color: #333; font-size: 0.78rem;
    pointer-events: none;
}
#region-select {
    background: rgba(20,20,20,0.72);
    border: 1px solid rgba(255,255,255,0.22);
    border-radius: 6px; color: #f0f0f0;
    padding: 5px 10px; cursor: pointer;
    pointer-events: all;         /* select itself is interactive */
}
#region-select option { background: #1e1e1e; color: #f0f0f0; }

<!-- HTML (inside the 1024px container div, above the map div) -->
<div id="region-bar">
    <label for="region-select">Regione:</label>
    <select id="region-select" onchange="changeRegion(this.value)">
        <option value="">— Tutta Italia —</option>
        <option value="1">Piemonte</option>
        <!-- ... -->
    </select>
</div>
```

> ⚠️ Always include `<option value="">` as the first option — it is the "show all" state that triggers `filter remove`. Presetting a region on load via `selected` means removing the initial `.filter()` from layer definitions; conversely, if a region is pre-filtered in `.filter()`, set `selected` on the matching option so the UI and the data stay in sync.

## Toggling layer visibility — `hideTheme` / `showTheme`

`hideTheme` and `showTheme` resolve themes by `name` in `.meta()` — just like `changeThemeStyle`. Once `name` is set on every layer, the standard calls work:

```javascript
ixmaps.hideTheme("grid");       // hides layer named "grid"
ixmaps.showTheme("grid");       // shows it again
// Usage: <input type="checkbox" onchange="this.checked ? ixmaps.showTheme('grid') : ixmaps.hideTheme('grid')">
```

**Initially hidden layer** — add `visible: false` to `.style()` — do NOT call `hideTheme` from `myMap.then()`:

```javascript
myMap.layer("danno")
  .binding({ ... })
  .type("CHART|BUBBLE|CATEGORICAL|GLOW")
  .style({
    colorscheme: [...],
    values:      [...],
    visible:     false    // ✅ layer starts hidden; toggle via showTheme/hideTheme at runtime
  })
  .define();
// ❌ WRONG: myMap.then(function() { ixmaps.hideTheme('danno'); });  — unreliable timing
```

**CSS injection fallback** — if `hideTheme` behaves unexpectedly for a layer type, inject/remove a style rule instead:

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

The category filter and layer-visibility toggle work independently and can be freely combined.

## Isolating categorical classes — `markThemeClass` / `unmarkThemeClass`

Use these to isolate one or more categorical classes in a `CATEGORICAL` layer. Marked classes stay visible; all others are hidden. When zero classes are marked, every class is shown again — no reset call needed.

```javascript
// Mark (isolate) class at index n — index = position in the `values:` array (0-based)
ixmaps.markThemeClass("themeName", n);

// Remove the isolation for class n
ixmaps.unmarkThemeClass("themeName", n);
```

**Clickable legend pattern** — toggle isolation on click, track state in a `Set`:
```javascript
const markedClasses = new Set();

function toggleClass(classIdx) {
    if (markedClasses.has(classIdx)) {
        markedClasses.delete(classIdx);
        ixmaps.unmarkThemeClass("myLayer", classIdx);
    } else {
        markedClasses.add(classIdx);
        ixmaps.markThemeClass("myLayer", classIdx);
    }
    // update legend UI: dim items not in markedClasses (only when set is non-empty)
    document.querySelectorAll(".leg-item").forEach(el => {
        const c = parseInt(el.dataset.class, 10);
        el.classList.toggle("off", markedClasses.size > 0 && !markedClasses.has(c));
    });
}
// HTML: <div class="leg-item" data-class="0" onclick="toggleClass(0)">…</div>
```

> Multiple classes can be marked simultaneously — all marked classes show together. The `themeName` must match `name` in `.meta()` (same rule as `changeThemeStyle`).

## Highlighting a single item — `highlightThemeItems` / `clearHighlight`

Use this to draw a bold outline over one specific feature (e.g. a legend row hover highlighting
its region on the map, mirroring a Leaflet/MapLibre `feature-state` hover pattern). Undocumented
elsewhere in the ixMaps API surface — found by inspecting `htmlgui.js` directly.

```javascript
ixmaps.highlightThemeItems(themeName, itemId);   // draws the outline
ixmaps.clearHighlight();                         // removes it (global — clears any theme's highlight)
```

- `themeName` — the theme's `name` from `.meta()` (same rule as `changeThemeStyle` / `hideTheme`).
- `itemId` — **the full SVG group id, not the bare lookup/join value.** ixMaps renders each choropleth
  feature as an SVG group `id="<layerName>::<lookupValue>"` (e.g. a layer `myMap.layer("regions")`
  joined on code `"19"` renders as `id="regions::19"`). Passing just `"19"` silently does nothing —
  no error, the call just no-ops. Build the id as `layerName + "::" + code`.
- `clearHighlight()` takes no arguments and clears whatever is currently highlighted, regardless of
  theme — there is no per-theme clear.

**Legend-hover pattern:**
```javascript
document.querySelectorAll(".rank-row").forEach(function (row) {
  var itemId = "regions::" + row.dataset.code;   // "<layerName>::<code>"
  row.addEventListener("mouseenter", function () { ixmaps.highlightThemeItems("tfr-choropleth", itemId); });
  row.addEventListener("mouseleave", function () { ixmaps.clearHighlight(); });
});
```

## Reacting to zoom / pan — `.on()` events

Use `.on(events, handler)` to subscribe to view events. Multiple space-separated events are accepted in one call.

### View events

| Event | Fires when |
|-------|-----------|
| `zoomend` | Zoom level changed |
| `moveend` | Map panned without zoom change |
| `viewchange` (alias `zoompan`) | Any zoom or pan |

Handler receives `{ nZoom, zoomChanged, panChanged, szMap }`.

**Typical zoom-adaptive pattern** — debounce to avoid firing on every intermediate step:
```javascript
var _zoomTimer = null;
myMap.on("zoomend moveend", function() {
    clearTimeout(_zoomTimer);
    _zoomTimer = setTimeout(function() {
        var z = ixmaps.getZoom();   // global, no .then() needed
        myMap.then(function(m) {
            m.setBasemapOpacity(Math.max(0, Math.min(0.8, (z - 9) / 3)), "absolute");
            m.changeThemeStyle("layerName", "minvaluesize:" + (z > 10 ? 1 : 15), "set");
        });
    }, 400);
});
```

### Item (feature) events

| Event | Fires when | Handler receives |
|-------|-----------|-----------------|
| `mouseover` / `itemover` | Pointer enters a feature | `{ szId, id, theme, szMap }` |
| `mouseout` / `itemout` | Pointer leaves a feature | same |
| `click` / `itemclick` | Feature clicked | same |

`szId` = full compound id `"themeId::itemKey"` · `id` = item key only · `theme` = layer id

### Lifecycle events

| Event | Fires when |
|-------|-----------|
| `ready` / `mapready` | SVG engine fully loaded |
| `layerdraw` / `drawtheme` | A layer finishes drawing |
| `layeradd` / `newtheme` | A layer is created |
| `layerremove` / `removetheme` | A layer is removed |

```javascript
myMap
  .on("ready",     function()  { hideSpinner(); })
  .on("layerdraw", function(e) { console.log("drawn:", e.id); })
  .on("click",     function(e) { showDetail(e.id); })
  .on("mouseover", function(e) { highlight(e.id); })
  .on("mouseout",  function()  { clearHighlight(); });
```

**Inside handlers** — call `ixmaps.getZoom()` / `ixmaps.getCenter()` directly (no Promise); use `myMap.then(m => ...)` only when you need to call `m.changeThemeStyle()` or `m.setBasemapOpacity()`.

**`getBounds()` note** — returns a flat **4-element array** `[swLat, swLng, neLat, neLng]`, NOT a Leaflet `LatLngBounds` object. Always guard: `if (!bounds || bounds.length !== 4) return;`

**Legacy hook — `ixmaps.htmlgui_onZoomAndPan`** — still works; prefer `.on()` for new code:
```javascript
ixmaps.htmlgui_onZoomAndPan = function() {
  myMap.then(function(m) { updateLegend(m.getBounds()); });
};
```
When another handler already owns `htmlgui_onZoomAndPan`, wrap it to call `_prev` first instead of overwriting.

**Live legend pattern** — update sidebar counts from inline data on every pan/zoom:
```javascript
myMap.on("viewchange", function() {
  myMap.then(function(m) { updateLegend(m.getBounds()); });
});
// Also fire once on load:
myMap.then(function(m) { updateLegend(m.getBounds()); });

function updateLegend(bounds) {
  if (!bounds || bounds.length !== 4) return;
  const [swLat, swLng, neLat, neLng] = bounds;
  const counts = {};
  for (const t of DATA) {
    if (t.lat < swLat || t.lat > neLat || t.lon < swLng || t.lon > neLng) continue;
    counts[t.category] = (counts[t.category] || 0) + 1;
  }
  // update DOM legend elements with new counts
}
```

## Persisting the map view in the browser URL

Storing `lat`/`lng`/`zoom` in URL params lets users bookmark or share the exact view. Use `ixmaps.getCenter()` and `ixmaps.getZoom()` (global, no Promise needed) to read state, and `history.replaceState` to update silently.

**Important:** if another handler (e.g. a data provider) already owns `htmlgui_onZoomAndPan`, use a **wrapper** that calls `_prev` first — never overwrite blindly.

```javascript
/* ── 1. Read initial view from URL (before map init) ── */
var _urlParams = new URLSearchParams(window.location.search);
var _initLat   = parseFloat(_urlParams.get("lat"))  || 46.8;   // default fallback
var _initLng   = parseFloat(_urlParams.get("lng"))  || 2.3;
var _initZoom  = parseFloat(_urlParams.get("zoom")) || 6;

const myMap = ixmaps.Map("map", { ... })
    .view({ center: { lat: _initLat, lng: _initLng }, zoom: _initZoom })
    ...

/* ── 2. Write current view back to URL (debounced) ── */
var _urlUpdateTimer = null;

function updateUrlFromView() {
    try {
        var c = ixmaps.getCenter();
        var z = ixmaps.getZoom();
        if (!c || z == null) { return; }
        var params = new URLSearchParams(window.location.search);
        params.set("lat",  c.lat.toFixed(6));
        params.set("lng",  c.lng.toFixed(6));
        params.set("zoom", z.toFixed(4));
        history.replaceState(null, "", "?" + params.toString());
    } catch(e) {}
}

/* ── 3. Wrap the existing htmlgui_onZoomAndPan (don't replace it) ── */
function hookUrlUpdate() {
    var _prev = ixmaps.htmlgui_onZoomAndPan;   // save whatever is already there
    ixmaps.htmlgui_onZoomAndPan = function(nZoom) {
        try { if (_prev) { _prev.call(this, nZoom); } } catch(e) {}
        clearTimeout(_urlUpdateTimer);
        _urlUpdateTimer = setTimeout(updateUrlFromView, 400);
    };
}

/* ── 4. Install after map is ready; setTimeout fallback for edge cases ── */
myMap.then(function() { hookUrlUpdate(); updateUrlFromView(); });
setTimeout(function()  { hookUrlUpdate(); updateUrlFromView(); }, 1000);
```

> `ixmaps.getCenter()` / `ixmaps.getZoom()` are global — call them directly, no `myMap.then()` needed.
> Shareable URL format: `map.html?lat=48.856900&lng=2.347800&zoom=14.0000`

---

## Swappable themes on the same base (remove-then-define)

For apps where the user flips between multiple visualizations of the same geometry
(choropleth / dominant / sparkline / arrows / etc.), use **one FEATURE base** plus a single
swappable overlay always redefined under the **same layer name** as the base. Do **not**
create a separate layer per theme.

**Two identifiers — don't confuse them:**
- **Layer name** (`myMap.layer("comuni")`) = GEOMETRY bucket — must equal the FEATURE base's name (not unique).
- **meta.name** (`.meta({name: "pie-theme-rd"})`) = THEME identity — unique, and the **key that drives replacement**.
- ⚠️ **Never make these two the same string** (see SKILL.md Rule 24) — reusing one string for both has caused failures. Keep the `meta.name` distinct from the layer name.

⚠️ **The overlay always needs an explicit `id` in its `.binding()`, matching the base's `id`** —
even when the overlay's own `.data()` call re-supplies full `geo` geometry from the *same* source
file as the base (not a separate lookup CSV). Omitting it silently joins only a fraction of
records (confirmed: ~14% of a 7,894-feature set, with no error) — see SKILL.md Hotspot #25.

**Replacement is automatic by `meta.name`.** Adding a theme whose `meta.name` already exists
on the map *replaces* the existing one in place. So there are two ways to swap:

- **Same `meta.name` on every swap → automatic replace** (simplest; no `removeTheme` needed).
- **Different `meta.name` per theme** (e.g. one per year/category) → each `.define()` ADDS a
  new theme, so you must track the previous name and call `api.removeTheme(prev)` before
  defining the next, or they stack. The example below uses this form.

The **`"direct"` flag** (aliases **`"fast"`**, **`"silent"`**), passed as the 2nd argument to
`.layer(...)`, makes the add/replace *fluent* — it suppresses the loading spinner and status
messages and skips the intermediate render flash during a replace. It does **not** decide
*whether* a replace happens (that's `meta.name`); it only makes the transition smooth. The
same flag also works as a mode on `changeThemeStyle`.

```javascript
// ONE FEATURE base — defined once, no meta.name so it's never removed
// ⚠️ NO |SILENT here: the swappable overlays below carry tooltips, and |SILENT
// on this base would kill hover for all of them (see SKILL.md Rule 16a).
myMap.layer("comuni")
    .data({ url: GEO_URL, type: "topojson" })
    .binding({ geo: "geometry", id: "com_istat_code_num", title: "name" })
    .filter("WHERE reg_istat_code_num == 1")
    .type("FEATURE")
    .style({ colorscheme: ["#d9e4dc"], fillopacity: 0.55, linecolor: "#8a9d8c", linewidth: 0.2, showdata: "true" })
    .define();

// Remove-then-define swapper.
// removeTheme lives on the embedded Api (not the MapBuilder shim), so the call
// goes through myMap.then(api => ...). Defining the new layer INSIDE the same
// callback guarantees remove-before-add ordering.
let ACTIVE_THEME_NAME = null;

function setTheme({ id, value, value100, type, style, tooltip }) {
  const themeName = "theme-" + id;
  const prev      = ACTIVE_THEME_NAME;
  const bind = { lookup: "ISTAT", title: "COMUNE", value };
  if (value100) bind.value100 = value100;

  myMap.then(api => {
    if (prev) { try { api.removeTheme(prev); } catch(e){} }

    const meta = { name: themeName };
    if (tooltip) meta.tooltip = tooltip;

    myMap.layer("comuni")                                 // ← same name as FEATURE base
      .data({ obj: DATA, type: "json", cache: "true" })
      .binding(bind)
      .type(type)
      .style(Object.assign({ showdata: "true" }, style))
      .meta(meta)                                         // ← meta.name = theme handle
      .define();

    ACTIVE_THEME_NAME = themeName;
  });
}

// Each sidebar click = one setTheme({id, ...}) call — overlays REPLACE, not stack.
setTheme({ id: "rd",        value: "% di RD [RD/RT]",
           type: "CHOROPLETH|QUANTILE|VALUES",
           style:{ colorscheme:["5","#FF4800","#7CB832","auto","#F7FA7A"], title:"% RD" }});
setTheme({ id: "sparkline", value: "% RD 2011|% RD 2012|% RD 2013|% RD 2014",
           type: "CHART|SYMBOL|PLOT|LINES|AREA|AGGREGATE|RECT|GRIDSIZE|MEAN",
           style:{ gridwidthpx:"150", xaxis:["2011","2012","2013","2014"] }});
```

**Common mistakes — DO NOT DO THIS:**
```javascript
// ❌ Different layer names → overlay has no geometry to bind to
myMap.layer("comuni").type("FEATURE").define();
myMap.layer("theme").type("CHOROPLETH")...   // blank / error

// ❌ No meta.name + no removeTheme → every click STACKS a new theme on the map
function setTheme(opts) {
  myMap.layer("comuni").type(opts.type)....define();   // stacks forever
}

// ⚠️ "direct"/"fast"/"silent" is a FLUENCY flag, NOT the replace mechanism.
// Replacement is keyed on meta.name; the flag only suppresses spinner/messages
// and the intermediate render flash. With NO meta.name it still stacks.
myMap.layer("comuni", "direct")...   // smooth, but only replaces if meta.name matches
```
For replacement, give each swap a **stable `meta.name`** (automatic replace) — or use
**different** names plus an explicit `removeTheme(prev)`. Either way the layer name stays
`"comuni"` so the overlay reuses the base geometry.

---

## Switching projection at runtime (e.g. a 2D/3D-globe toggle button)

`mapProjection` is an init-time-only option on `ixmaps.Map()` — there is no documented call to
change it on a live map. **Do not try to work around this by calling `ixmaps.Map()` again**
(even targeting a brand-new, never-before-used div): confirmed empirically, once one instance
exists on the page, every subsequent `ixmaps.Map()` call returns an empty stub object with no
`.view()`/`.layer()` methods at all — `ixmaps.Map()` is a page-wide singleton, not scoped per
div, regardless of target id.

The real mechanism — found in production code (a live `ixmap_interactive_legend.html` demo),
completely undocumented elsewhere — is a lower-level project-JSON swap that never touches
`ixmaps.Map()`:

```javascript
function switchProjection(name) {           // "equalearth" | "orthographic" | "winkel" | "mercator" | "lambert" | ...
  var project = JSON.parse(ixmaps.getProjectString());
  project.map.map = ixmaps.szResourceBase + "maps/svg/maps/generic/" + name + ".svg";
  project.map.center = { lat: 0, lng: 0 };   // set inside the JSON — see caveat below on .view()
  project.map.zoom   = 1;
  ixmaps.setProjectJSON(project);
  // Do NOT chain a `myMap.view({...})` call here on every build — see caveat below.
}
```

- Existing themes (FEATURE base, CHOROPLETH overlay) reproject in place automatically — no
  redefine needed. Confirmed: switching an Equal Earth choropleth to Orthographic changed the
  rendered path count from 1626 to 808 (back-hemisphere countries correctly clipped) while
  keeping the same theme instance and its color mapping.
- A **dense-polygon** ocean background (the Equal Earth/Lambert technique, SKILL.md § Projections) does **not**
  reproject correctly through this swap — it needs `removeTheme` + a fresh `.define()` with the
  geometry appropriate for the new projection (`{type:"Sphere"}` for orthographic, the polygon
  otherwise), same as building either projection from scratch.
- ⚠️ **Whether a trailing `myMap.view({...})` call is needed after `setProjectJSON` is
  build-dependent — test both ways.** One session found it necessary (without it, the rendered
  SVG transform silently kept its old pan/zoom even though `getCenter()`/`getZoom()` reported
  the new values correctly). A later session, on a different engine build, found the exact
  opposite: adding that same `myMap.view({...})` call **silently reverted the whole projection
  swap** — confirmed by reading `JSON.parse(ixmaps.getProjectString()).map.map` immediately
  after, which showed the *previous* projection's `.svg` path and the *original* init
  center/zoom, as if `setProjectJSON` had never run. No error either way. Try the swap **without**
  `.view()` first (rely on `project.map.center`/`.zoom` alone), verify via a
  `getProjectString()` readback that `map.map` actually changed, and only add `.view()` back if
  the projection changed but the pan/zoom visibly didn't follow. Full worked example (world
  bubble map, Equal Earth ⟷ Orthographic toggle switch) → **example-world-bubble-projection-toggle.md**.
- ⚠️ **One specific direction is still broken even with the `.view()` call**: switching
  **from Orthographic back to Equal Earth** (3D globe → 2D) leaves the SVG group's transform
  matrix stuck on the Orthographic pan offset — confirmed reproducible on a clean cycle, every
  time. `ixmaps.getZoom()`/`getCenter()` report the correct restored values and every path is
  still present in the DOM (confirmed via path count) — the map is just rendered off-screen, a
  pure transform bug. Tried and confirmed **ineffective** for un-sticking it: a second
  `.view()` call, routing through `myMap.then(api => api.view(...))` instead, a repeat
  `setProjectJSON`, and even a genuine zoom-button click. No workaround found short of a full
  page reload (which does cleanly reset to Equal Earth) — for a 2D/3D toggle, make the "back to
  2D" direction specifically do `location.reload()` (persisting Year/Age/Sex-style UI state via
  `sessionStorage` across the reload) rather than fighting this further. The reverse direction
  (2D → 3D, or presumably any other same-hemisphere-style pair) is unaffected.
- ⚠️ **`setProjectJSON` also resets the map's tool state, silently killing hover tooltips** —
  the same `map.szMapToolType` gate as SKILL.md Hotspot #26, tripped a second time by the redraw the
  projection swap triggers. This bites even a map that already correctly called
  `ixmaps.setMapTool("info")` once at init — the tooltip works fine until the first projection
  toggle, then goes dead. Confirmed the naive fix doesn't stick: calling
  `ixmaps.setMapTool("info")` synchronously right after `setProjectJSON()` is a no-op (the async
  theme redraw the swap triggers overwrites it again a moment later); calling it from the
  console *after* the swap has visibly settled works immediately. Re-arm it with a short delay
  **after** the `setProjectJSON`/theme-swap block, not inline with it:
  ```javascript
  ixmaps.setProjectJSON(project);
  // ...removeTheme/define swap for the projection-specific ocean backdrop, if any...
  setTimeout(function () { try { ixmaps.setMapTool("info"); } catch (e) {} }, 400);
  ```
  Do this on every call that switches projection at runtime, in addition to the one-time
  `setMapTool("info")` call at initial map load (SKILL.md Hotspot #26) — see SKILL.md Hotspot #33.
