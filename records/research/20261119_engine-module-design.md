# Engine module design

Claude's proposed design philosophy and new `source/` modules (2026-11-19), worked out from the existing code at `92666cf`. **A proposal, not decided.** It goes with the [rewrite completion proposal](20261119_rewrite-completion-proposal.md), which has the phases these modules slot into.

## Philosophy (taken from the existing code)

1. **Caller owns the memory; modules use init/free/reset.** Structs live inside `MainSystem` or on the stack. `xxx_init` returns an int error and `xxx_free` releases it. Big buffers are allocated once at init (`datacontainer`, `layer`, `layerwindow` are the only places that allocate). New modules should allocate nothing per frame and ideally nothing at all.
2. **Throwaway cursors are returned by value.** `DataScanner` and `PageRange` are cheap value types that point into something bigger. New iteration-style things should follow that pattern.
3. **Work is resumable and budgeted per frame.** `max_scan`/`max_draw` and the pending stroke mean nothing blocks the frame. Anything that touches a lot of data (color history, export) should either take a budget or say clearly that it blocks.
4. **GPU code stays in two files.** Only `layer.c` and `layercompositor.c` include citro2d. Everything else is plain C over `DataContainer`/`LineContainer`/`RenderLine`, which is why `source_test` can exercise it. This is the most important rule to keep.
5. **The owner defines the types.** `datacontainer.h` owns `page_t`, `layer_t` and the limits, and other modules borrow them. A new module defines only what it alone owns.
6. **The engine knows nothing about the app.** No menus, no `MainSystem`, no input. Logging is inverted: `utils.h` declares `LOGERR` and the app provides it.
7. **Each module has its own constant prefix** (`JDDC_`, `JDL_`, `JDLC_`, `JDLCM_`), and colors arrive at layers already converted.

## Proposed modules

| Module | Owns | Shape | GPU? |
|---|---|---|---|
| `stroke.c` | Turning raw points into a `LineContainer` | `stroke_begin(sb, page, layer, style, width, color)`, `stroke_addpoint(sb, x, y)` returns how many new segments (for preview), `stroke_full(sb)`. Slow-pen smoothing as a mode flag. Wraps a `LineContainer`, doesn't replace it. | no |
| `undo.c` | A ring of `char*` end positions | `undo_push(u, end)`, `undo_pop(u)` returns `char*` or NULL, `undo_reset`. Fixed capacity at init. Never touches the container: the caller sets `dc->end` and invalidates, so data mutation stays in one place. | no |
| `palette.c` | Palette banks, selected color, color history, 16↔32-bit conversion | Pure data, port of `deprecated/color.c`. History filled by scanning a page, via a passed-in `DataScanner` or a budgeted helper. | no |
| `datafile.c` | Bytes on disk ↔ `DataContainer` | `datafile_write(dc, path)`, `datafile_read(dc, path)` (validates header, converts legacy files). Paths only: folder layout and naming belong in `source_app/saveload.c`. | no |
| `pagerender.c` | Rendering one page synchronously into software Layers | `pagerender_page(dc, page, layers, count, linebuf)` reusing scanner → parseline → `LineConverter` → `layer_drawlines`. PNG and GIF sit on top (GIF could be `gifexport.c`, or stay in the app). | SW layers only |
| `layercompositor` (extend) | The view transform | Add `layercompositor_screen_to_canvas()` beside offset/zoom, since it inverts math the compositor already owns. | yes (existing) |

**Not in `source/`:** tools (a small table in the app), `DrawState`, settings/ini, color picker rendering, save-folder naming. Those are app policy, not engine.

## Where the philosophy is under pressure

- **Live preview** has the app drawing into a HW layer directly. It's acceptable because it goes through `layer_drawlines`, the same API the engine uses. A `layerwindow_preview(lw, page, layer, lines, n)` wrapper would keep the app out of unit internals.
- **Undo vs invalidation:** global `datacontainer_invalidate` is simple but heavy. If it's slow, the fix belongs in `layerwindow` (invalidate the units for one page), not in undo.
- **Duplicated render path:** `layerwindow_pull` and `pagerender` both run scan → convert → draw. Factor out a shared "render stroke into layers" step only if `pagerender` grows past a screenful.

## Open questions
1. Should `stroke.c` own the style choice (stroke vs collection), or stay purely geometric with style left to the caller?
2. GIF export: engine (`source/`) or app?
3. `layerwindow_preview` wrapper, or a direct `layer_drawlines` call from the app?
