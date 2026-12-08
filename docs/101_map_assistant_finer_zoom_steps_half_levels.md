# 101 Map Assistant: Finer zoom steps (half levels) (M)

Follow-up to todo 61 (self-rendered OSM trip maps) and its SNUG/WIDER follow-up.

## Problem

In Sgt. Mapper (Map Assistant) the step from *Normal* to *Snug* felt too coarse: one more level
in between was wanted. First idea: drop the named `OsmMapRenderer.ZoomLevel` enum and make the
zoom a plain number that can be increased/decreased around a sensible default.

## Finding

A plain number alone gains nothing:

- Raster tiles exist only at **integer** zoom levels; every step doubles the scale.
- For multiple points, `fitZoom` takes the tightest integer zoom that fits the bbox
  (`WebMercator.fitZoom`, `BASE_MARGIN_FRACTION`) and adds `zoomBias`. The six names already
  map to every integer offset in the useful range: Close +2, Snug +1, Normal 0, Wide −1,
  Wider −2, Very wide −3. Normal and Snug are adjacent integers; there is nothing between them.
- Because the base fit rounds **down** to an integer, "Normal" fills the frame anywhere between
  ~50 % and ~100 % depending on the trip, which makes the jump to Snug feel even bigger.
- Exception: the **single-point** case uses fixed zooms 16/14/12/9/7/5 and does skip integer
  levels (15, 13, 11, 10, 8, 6). A number would help there.

## Options considered

1. **Keep names, accept factor-2 steps** (chosen for now). Optionally fill the single-point gaps.
2. **Fractional zoom by downscaling:** compute the fit zoom as a double, allow 0.5 steps, fetch
   tiles at `ceil(z)` and scale the stitched image by `2^(z - ceil(z))` (~0.71 at a half step).
   Pins, route and attribution are drawn afterwards at native size, so they stay crisp. Cost:
   tile labels shrink to ~71 %.
3. **Fractional zoom by upscaling:** tiles at `floor(z)`, scaled up ~1.41×; labels larger but blurry.

If picked up: option 2 with 0.5 steps, zoom stored as a number in `MapOptions` /
`TripMapSettings` (PNG tEXt), with the old enum names mapped to their offsets on load
(`CLOSE`→2 … `VERY_WIDE`→−3), and a −/+ stepper or slider instead of the combo box.

## Decision

Not implemented: not worth the effort for a level that can only exist through scaled tiles.

## Relevant files

- `src/main/java/net/timafe/triptale/map/OsmMapRenderer.java` (`ZoomLevel`, `fitZoom`, `renderImage`)
- `src/main/java/net/timafe/triptale/map/WebMercator.java` (integer `fitZoom`, `pixelX/Y`)
- `src/main/java/net/timafe/triptale/map/MapOptions.java`, `TripMapSettings.java` (persisted zoom)
- `src/main/java/net/timafe/triptale/ui/dialog/MapAssistantDialog.java` (zoom combo)
