# Rewrite completion proposal

Claude's suggestion (2026-11-19) for finishing the `softrend` rewrite in the spirit of the new modular design. **This is a proposal, not the plan.** Items only move to the [TODO](../todo.md) when the user picks them. Written from reading the code at `92666cf`; nothing was built or run.

See [architecture](20261021_architecture.md) for how the engine fits together.

## Guiding rules (what the rewrite already does)
- **`source/` is the engine.** It knows nothing about the UI or the app, works on `DataContainer`/`Layer`, and can be tested in `source_test`.
- **`source_app/` is glue.** `MainSystem` owns everything, menu callbacks reach it through `dataptr`, and input becomes `control_action` → mutations.
- **Data is the only source of truth.** Anything visible comes from appending to `DataContainer` and letting `layerwindow_pull` render it.
- **Every phase ends in something testable on hardware.** Each new `source/` module gets a `source_test` test (Claude can write those).

## Phases

### 0. Loose ends
Wire up "Exit App" and `MAIN_MODE_EXIT` with the unsaved check. Re-check Claude's tests against the sync rewrite (`c930fd6`).

### 1. Drawing end to end
The biggest unknown, so it goes first.

- `source/stroke.c` (StrokeBuilder): `begin(page, layer, style, width, color)`, then `addpoint(x, y)` returns the new segment(s). Slow-pen smoothing and the 5000-segment cap (`JDDC_MAXSTROKELINES`) live here.
- `layercompositor_screen_to_canvas()`: the inverse of zoom/offset, kept in the compositor because it owns that transform.
- App side: `DrawState` {tool, width per tool, color, layer, page} plus a small tool table {style, width, fixed color}.
- **Live preview:** each touch frame, draw the new segments straight into `layerwindow_getlayer(page, layer)`, after `layerwindow_pull` and before the compositor. On release, `datacontainer_addline`. The scanner redraws the same pixels next frame. That's harmless because the blend replaces (`GPU_ONE, GPU_ZERO`) and lines are pixel-aligned, so no skip logic is needed.
- Caveat: if the unit gets reset mid-stroke (e.g. a page change while touching), the preview is lost but the data is fine.

### 2. View and navigation
Zoom (power of 2, as in the old code), page up/down, width, layer cycling, tool select. A status line on the top console that redraws only when something changes (same dirty-flag idea as the menu).

### 3. Undo/redo
`source/undo.c`: port the old RingStack (`source/deprecated/undo.c`) holding end pointers.

- Undo pushes the current end onto redo, sets `dc->end` back, and calls `datacontainer_invalidate`.
- As in the old code, both stacks reset on page change, edit ops, new and load. Otherwise an undo could silently remove a stroke on another page.
- Invalidation is global, so every cached page re-renders. The old code did the same (`FLUSH_LAYERS`). Measure first; add per-page invalidation (e.g. `layerwindow_invalidate_page`) only if it's slow.
- Add a test (append, pull, undo, pull, pixels cleared) to confirm the shrink case from review finding #5 is really handled after the sync rewrite.

### 4. Color
- `source/palette.c`: port `deprecated/color.c` (palettes, history, conversions; pure data).
- `source_app/colorpicker.c`: port `deprecated/render_palette.c`.
- Color history comes from a `DataScanner` pass over the current page (the old `fill_colorhistory`).

### 5. Save/load
- `source/datafile.c`: write `container..end` to a file and read it back. The 16-byte `JUNKDRAW01` header matches the old format. Port `deprecated/convert.c` for saves made before the header existed. Guess: stroke encoding is unchanged; confirm with a test that loads a real old save.
- App side (`source_app/saveload.c`): filename via littletextbox, overwrite alert, `aptSetHomeAllowed`/`aptSetSleepAllowed` guard, `mkdir_p`, and the same `/3ds/junkdraw/saves/<name>/` layout so old saves keep loading.
- On load: header → `layerwindow_reset` with resolution and layer count, page = `datacontainer_last_used_page`, `last_save = end`.

### 6. Edit menu
Menu items with page values that call the `edit.c` ops (copy/swap/move/delete), then invalidate and reset undo.

### 7. Onion skins and animation
- Finish `mainsystem_calc_layerdraw` using `PageRange` (loop_point = animation loop) and `LAYERDRAW_ONIONOPACITY`, back to front.
- Session menu items for onion count and loop point.
- The unit count must stay at least onion+1; use `layerwindow_estimate_totallayers`.

### 8. Export
- `source/export.c`: render one page into software Layers (scanner → `datascannerresult_parseline` → `LineConverter` → `layer_drawlines` → `layer_composite_onto`).
- PNG uses that with `layer_export_png`. GIF loops it over pages into msf_gif.
- Both block and log progress.

### 9. Options and persistence
`source_app/settings.c` using the bundled `ini.h`. Options menu for control scheme, cpad profile and similar.

### 10. Maybe later
Webserver download, reference images, date stamping (all in `source/deprecated/` and `ignore/main.c`).

## Open decisions
1. **Live preview:** draw into the layer and let the scanner redraw it (recommended), or append partial strokes to the data every frame?
2. **Undo:** end-pointer stack that resets on page change (recommended, same as old), or something finer?
3. **Save layout:** keep the old folder-per-drawing layout for compatibility (recommended)? Keep or drop the `.meta` file? Suggest dropping it at first.
4. **Cuts:** webserver, references, date stamp, toggle-mode control scheme. Which go?
5. **Color picker:** overlay on the bottom screen as before, or move it to the top screen?

## Complexity watch
`MainSystem` will grow. Split it into plain sub-structs like `DrawState`, but resist a generic tool or plugin system. A table is enough.
