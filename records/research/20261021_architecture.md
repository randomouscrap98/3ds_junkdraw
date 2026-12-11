# Architecture notes (softrend branch, as of 5a4eed0)

Written by Claude from reading the code. No build was possible (no devkitARM in sandbox),
so nothing here was compiled or run.

## Layout
- `source/` – reusable core (data format, layers, rendering cache, compositor, edit ops)
- `source/external/` – vendored/own libs: littlemenu(+_extra), littlelogbox, littletextbox,
  linkedlist, msf_gif.h, ini.h
- `source/deprecated/` – old master-branch code split into files. Only built by `Makefile_test`.
- `source/pending/` – tabmenu (abandoned per commit 32ac6db, not built by either Makefile)
- `source_app/` – the new app: main loop, controls, cpad, logging, saveload (load menu)
- `source_test/main.c` – on-device test suite (`Makefile_test` → `3ds_junkdraw_test.3dsx`)
- `ignore/main.c` – old monolithic master main.c (76KB), reference for features not yet ported

## Data pipeline (per frame)
```
DataContainer (ASCII stroke log, linearAlloc'd, 5MB)
   │  DataScanner (one per LayerWindowUnit; resumable, page-filtered, max_scan throttle)
   ▼
datascannerresult_parseline → LineContainer (one stroke, ≤5000 segments)
   ▼
LineConverter (throttled: max_draw lines/frame; per-layer vector<RenderLine>)
   ▼
layer_drawlines → Layer (HW: VRAM RGBA5551 render-target texture; SW: linear u32 buf)
   ▼
LayerCompositor → bottom screen (C2D_DrawImageAt w/ zoom+offset, onion tint, scrollbars)
```

## DataContainer format (datacontainer.c)
- 16-byte header: `JUNKDRAW01` + 6 bytes metadata (resolution, layer_count-1, onion, bgcolor);
  `_` = unset → default.
- Each stroke: `.` + page(2 chars) + style/layer(1) + width-1(1) + color(3) + body.
  Chars are `'0' + 6 bits` (range 48–111), so `.` (46) never appears in data → safe resync.
- Body: STROKE = first point (2+2 chars) then var-width zigzag deltas (5 bits + continue bit);
  COLLECTION = raw 4×2-char coords per segment.
- Append-only; edits (copy/swap/move/delete in edit.c) rewrite page bytes in place or compact.
- `sequence` counter invalidates scanners on `datacontainer_reset`.
- Page ids 4094/4095 reserved (TMP/DEL).

## LayerWindow (layerwindow.c)
- Cache of rendered pages: `unit_count` units, each = `layer_count` Layers + a DataScanner.
- Page→unit is `page % unit_count`; unit_count from JDLC_MAXPIXELS (2M px) / layer size.
- `layerwindow_pull(range)`: reset units whose page changed, finish leftover pending stroke,
  then scan/convert/render pages in PageRange order until max_draw exhausted. A stroke is
  either fully converted or left pending (`pending_unit`) for next frame.
- Incremental: scanners keep position, so newly appended strokes render next frame without rescan.

## PageRange (pagerange.c)
Iterates page..page+offset (offset negative for onion skins), clamps at 0 or wraps at loop_point.

## Layer (layer.c)
- HW: power-of-2 VRAM texture with JDL_EDGEBUF(10)px border (citro2d edge bug workaround).
  Lines drawn as one C2D_DrawRectSolid per Bresenham step (square brush).
- SW: same Bresenham into u32 buffer, stored byte-reversed for DMA (`JD_REVERSE32`).
- `layer_copy` SW↔HW via C3D_SyncDisplayTransfer; `layer_export_png` SW only.

## App (source_app/main.c)
- MainSystem holds everything; menu `dataptr` = MainSystem (menu callbacks fetch it via tui_menu_root).
- Modes: DRAW / MENU / FAILURE / EXIT (only DRAW and MENU handled).
- Not yet ported from old main: actual drawing input, undo, palettes, save, load (stub),
  export, onion rendering (calc_layerdraw TODO), zoom controls, page changes.
