# Review findings (softrend @ 5a4eed0)

Status 2026-10-23: all numbered findings FIXED (#4 via failstate() + goto ENDAPP, tested on hw).
Smaller stuff: closedir, lineconverter leak, vector_reserve, layerwindow_init return FIXED.

From reading only — not compiled or run. "Confirmed" = verified by tracing the code;
"Guess" = plausible, needs hardware/test to check.

## Likely bugs
1. **C2D object limit mismatch** — `source_app/main.c:347` inits `C2D_Init(C2D_DEFAULT_MAX_OBJECTS)`
   (4096), but `layer.c:267` only flushes at `JDL_MAXOBJECTS-1` (8191). Old main used 8192
   (`ignore/main.c:265,1867`). Past 4096 rects in one batch, C2D drops draws → missing line
   pixels on big frames. Confirmed (by code); visible effect is a guess.
2. **`edit_copy_page` broken for >1 stroke** — `edit.c:24-25`: every memcpy goes to the same
   `dc->end` (only advanced after loop), and `overwritepage` relabels the *source* stroke, not
   the copy. With 1 stroke the net effect looks right (test passes at source_test:302), with N
   strokes the copies overwrite each other. Also `datacontainer_enough` ignores `copybytes`.
   Fix: write at `dc->end + copybytes`, overwrite page on the copy. Confirmed.
3. **calc_layerdraw uses wrong layer** — `main.c:171` passes `ms->layer` instead of `i`, so the
   same layer is composited `layer_count` times. Confirmed.
4. **Failure mode crashes** — if `mainsystem_newdrawing` fails, `unit_count == 0` but the loop
   still calls `layerwindow_pull`/`getlayer` → `page % 0` (`layerwindow.c:13`). Same if
   `mainsystem_init` fails. Confirmed.
5. **Stale scanners after shrink** — `datascanner_at_end` (`datacontainer.c:436`) doesn't check
   `sequence`, and `layerwindow_pull:171` / `next_loop` short-circuit on it, so the sequence
   reset in `datascanner_next` never runs if a scanner is past the new end. `edit_delete_page`
   also shrinks `end` without bumping `sequence`. Result: strokes skipped until end passes the
   old position. Currently masked because newdrawing calls `layerwindow_reset`. Confirmed (logic).
6. **Negative float → u16 offset** — `layercompositor_offset` takes `u16`, but
   `cpadprofile_translate` can return negative (`main.c:182`); same in `layercompositor_zoom:155`.
   Float→unsigned of a negative is UB; ARM vcvt likely saturates to 0 so it "works". Guess on
   behaviour, confirmed UB.

## Smaller stuff
- FIXED: `lineconverter_free` never frees `lc->pending` (40KB leak per free). `lineconversion.c:26`.
- FIXED: `saveload_fill_loadmenu` never `closedir`s (both paths). `saveload.c:16-38`.
- FIXED: `vector_reserve` realloc failure loses the old pointer. `vector.h` RESERVE.
- FIXED: `layerwindow_init` return value ignored in `mainsystem_init` (`main.c:117`).
- `MAIN_MODE_EXIT` / "Exit App" not handled; `ENDMAINLOOP:` label unused (warning).
- cpad scrolls canvas even while menu is open (`main.c:417`) — maybe intended.
- `datascanner_next` TODO at `datacontainer.c:401`: reads 2 page bytes past a trailing `.`.
  WILL FIX LATER (user's call). Proposed: after `ds->current++`, if `end - current < JDDC_PAGEBYTES`
  set current = end and break.
- `layer_copy` SW→HW display transfer: input dims `width+10` aren't multiples of 8 and differ
  from output pow2 dims. Display transfer is picky about this. Guess — check
  `test_layer_sw_to_hw_display` result on hardware.
- HW line drawing = one rect per pixel step (`layer.c:266`). INTENTIONAL: pixel-aligned rects keep
  HW output identical to SW rendering. Don't suggest replacing it.

## Test suite notes
- `edit_copy_page` test only uses 1 stroke and doesn't check the source page survives.
