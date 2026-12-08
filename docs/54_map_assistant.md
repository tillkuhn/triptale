# 54 Map Assistant

Replaces the "🗺 Trip Map" button and its "🗺 Cartographer" dialog. "Cartographer" sounded too
technical; the button, menu item and dialog title are now all **🗺 Map Assistant**.

## Why

The old dialog always plotted every start point of the whole trip. For a trip that starts on
another continent (flight from home, then the actual journey) the map zooms out to half the
globe and the interesting part is a cluster of overlapping pins (see the Thailand/Malaysia
example: one pin in the Netherlands, eight squeezed together in Southeast Asia).

## Entry points

| Where                                      | Default range                     |
|--------------------------------------------|-----------------------------------|
| `🗺 Map Assistant` button in the entry form | the current day only              |
| My Trips → `🗺 Map Assistant…` (new)        | the whole trip (first to last day) |

Same pattern as Export Tale / Export Diary. If the current day has no saved entry, the button
falls back to the nearest saved entry. A trip without entries still opens the dialog; it just
has nothing to put on screen.

## Dialog

```
🗺 Map Assistant
┌──────────────────────────────────────────────────────────────┐
│ Thailand Malaysia Sumatra Railtrip '26                        │
│ 📍 3 start points · 🏁 stop point · 📷 12 photo locations      │
├──────────────────────────────────────────────────────────────┤
│ From: [Day 4: Bukittinggi ▾]  To: [Day 6: … ▾]               │
│ ┌──────────────────────────────────────────────────────────┐ │
│ │                                                          │ │
│ │     placeholder until "On Screen" is clicked, then       │ │
│ │     the self-rendered OSM tile map (960×640)             │ │
│ │                                                          │ │
│ └──────────────────────────────────────────────────────────┘ │
│ [ ] 📷 Photo Locations from Backpack  Style: [OpenTopoMap ▾]  Zoom: [Normal ▾]  [Close] [🖥 On Screen] │
└──────────────────────────────────────────────────────────────┘
```

- **From / To** combos as in Export Diary (`Day N: Title` labels, capped at 300 px); moving
  one end past the other drags the other along. Range above the map; the photos checkbox, the
  tile style combo and the zoom combo sit on the left of the button bar (`ButtonData.LEFT`, in
  that order), On Screen (`ButtonData.APPLY`) next to Close on the right.
- **On demand:** opening the dialog makes no network request. The map area shows a placeholder
  ("Choose a range, then put it on screen") until **🖥 On Screen** (a Star Trek nod) is
  clicked. Changing the range or the photos checkbox afterwards marks the shown map as stale
  (the placeholder text returns over a dimmed map) until the next On Screen. Changing the tile
  style or the zoom level instead **re-engages automatically** once a map is already on screen
  — tiles are disk-cached (`OsmTileClient`) and EXIF reads are disk-cached (`ExifReader`, todo
  80), so re-rendering on every style/zoom pick is cheap; a change made while a render is still
  in flight is deferred and fires once that render completes, rather than stacking tasks. The
  On Screen button is a repeatable action (event filter + `consume()`), it doesn't close the
  dialog.
- **Size:** fixed 960×640 map area, rendered at native 256px tile resolution (no retina
  supersampling — an accepted trade-off of moving off Mapbox, see `docs/61_osm_trip_maps.md`).
- **Saved, not just shown (todo 61):** every "On Screen" render is written to
  `attachments/<year>/<slug>/map-<from>-<to>.png` (`AttachmentsDir.mapFile`; superseded by todo 82: renders are temporary until saved as a day's `tripmap.png`), overwriting any
  earlier render of the same range, so exports/WordPress can reuse the file without a separate
  "Save as…" step.
- **Tile style:** `Style: [OpenTopoMap ▾]` combo (`map.TileSource`) — remembered across sessions
  in `.triptale/state.yml`, not per-trip (since todo 78 together with zoom, format and both
  checkboxes, as `lastMapOptions`). Ships OpenTopoMap (nature look: contours,
  hillshading, forests, paths), OSM Standard (plain street map) and CyclOSM (cycling-oriented,
  flatter nature look); overlay-only or API-key sources (Waymarked Trails, Thunderforest) are
  future todos.
- **Zoom:** `Zoom: [Close|Normal|Wide|Very wide]` combo, defaulting to Normal
  (`OsmMapRenderer.DEFAULT_ZOOM`). For multiple points, a shared 12% margin first finds the
  tightest fit-to-bounds zoom (`WebMercator.fitZoom`), then each level steps that zoom by a fixed
  number of levels (+2 / 0 / -1 / -3, see `OsmMapRenderer.ZoomLevel.zoomBias`) — a margin-only
  difference between levels was too small to ever flip the integer zoom pick for most real trips,
  so Close and Normal used to render identically. For a single point, an explicit zoom
  (16 / 12 / 9 / 5) is used instead, since fitting a zero-size bounding box would otherwise zoom
  all the way to the tile source's max zoom regardless of level.

## What's plotted

| Kind  | Source                                              | Pin                          |
|-------|-----------------------------------------------------|------------------------------|
| Start | `start_lat`/`start_lon` of every entry in range      | dark red circle (todo 78)    |
| Stop  | `stop_lat`/`stop_lon` of the **last** entry in range | near-black circle            |
| Photo | EXIF GPS of backpack images of the days in range     | smaller light red circle     |

- **Stop:** only the last day's stop, as before — a daily stop is usually the next day's
  start. With a single-day range this gives exactly start → stop for that day.
- **Route line** (todo 78): optional dashed grey line through the pins in time order, see
  `docs/78_route_line_map_assistant.md`. Pin colours were also reworked there.
- **Place names** (todo 100): optional `🏷 Labels` checkbox, off by default, remembered
  like the route line (`labels` in `lastMapOptions` and the PNG settings). Each day pin with a
  `start_place`/`stop_place` gets its name, country code stripped and each place only once, in
  dark bold text on a white halo. A label goes right of its pin, else left, above or below,
  whichever is free of other labels, day pins and the attribution; with no free spot it's left
  out. Labels don't affect the framing. Pins without a place stay unnamed (no lookup).
- **Photos:** off by default (`📷 Photo Locations from Backpack` checkbox, not remembered). All
  backpack images (`attachments/<year>/<slug>/<date>/`) that pass the base filter and carry
  EXIF GPS. No photo-library scan. The fave filter does **not** apply: the backpack is already
  a curated pick, and its copies (e.g. `…_mini.jpg`) rarely match a pattern like `*+.jpg`
  (originally faves only, changed 2026-10-12).
- **Nothing to plot:** whatever points exist are rendered, photos alone are enough. With no
  points at all the placeholder says "Nothing to put on screen for this range", plus a hint to
  tick the checkbox when it's unticked and the range has backpack images (counted without reading EXIF,
  so they may turn out to have no GPS).

## Too many pins

Unlike Mapbox's static-image API, there's no URL length limit here — the cap
(`OsmMapRenderer.MAX_PINS`, 150) is purely to keep the image legible and rendering fast. Day
pins (starts + stop) are always kept. Since todo 78, photo pins are first thinned by pixel
distance at the rendered zoom (a photo hidden under another pin is dropped); the even sampling
across the list only applies as a safety cap after that. The header says how many are shown:
`📷 60 of 212 photo locations`.

## Code

- `map.MapPoints` (package `map`, no JavaFX): the points of a range — starts, last stop,
  and optional photo locations — and thins photos to a budget. Unit-tested.
- `map.PhotoLocations`: the backpack images of a date range (`images`, no EXIF reads) and their
  EXIF GPS locations (`ImpressionsService` + `ExifReader`). Created in `MainController`, passed
  to the dialog.
- `map.TileSource` (todo 61): a tile server's URL template, attribution and max zoom —
  `OPEN_TOPO_MAP` only for now.
- `map.WebMercator` (todo 61): pure Web Mercator slippy-map tile math (`pixelX`/`pixelY`,
  `fitZoom`), no I/O, unit-tested independently of rendering.
- `map.OsmTileClient` (todo 61): fetches tiles over `java.net.http`, cached on disk under
  `<data-dir>/.tile-cache/<source>/<z>/<x>/<y>.png`; identifying User-Agent per OSM's tile usage
  policy.
- `map.OsmMapRenderer` (todo 61): stitches the tiles and draws pins + attribution with AWT
  `Graphics2D`, saves PNG via `ImageIO`. `ZoomLevel` (Close/Normal/Wide/Very wide) controls the
  margin fraction / single-point zoom, same shape as the old `MapboxService.ZoomLevel` it
  replaced. See `docs/61_osm_trip_maps.md` for why Mapbox was replaced and the design decisions.
- `ui.dialog.MapAssistantDialog`: owns the range combos, checkbox, tile style/zoom combos,
  placeholder and On Screen button; loads entries itself (like `ExportDiaryDialog`); the render
  (tile fetch + stitch + save) runs in a background `Task`, off the FX thread.
- `MainController`: `onShowTripMap` → `onMapAssistant` (current day) plus
  `onMapAssistantTrip` (whole trip, menu).

