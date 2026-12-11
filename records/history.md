# History

## 2026-10-21
- Code review of the `softrend` branch (at `5a4eed0`). Wrote the [architecture](research/20261021_architecture.md) and [review findings](research/20261021_review-findings.md) notes.
- Claude took on test code (`source_test/`); the user keeps ownership of all app and library code.
- User rewrote scanner/datacontainer sync (`0886e11`, `c930fd6`).

## 2026-10-23
- All numbered review findings fixed by the user. Failure mode (#4) was done more simply than first planned: `failstate()` runs before the main loop, then `goto ENDAPP` skips `mainsystem_free`. Tested on hardware.
- Small items fixed too: closedir, lineconverter leak, `vector_reserve`, `layerwindow_init` return value.
- Decided: one rect per pixel in HW line drawing is intentional (keeps HW output identical to SW).

## 2026-11-19
- Set up the notes repo as an mkdocs wiki at `ignore/claude`. Moved the old `ignore/notes/` pages into research; the pending items from `todo-ideas.md` went into the plan and its history into this file.
- Wrote the [rewrite completion proposal](research/20261119_rewrite-completion-proposal.md): phased suggestions for finishing the rewrite, plus open decisions. Nothing decided yet.
- Wrote the [engine module design](research/20261119_engine-module-design.md): design philosophy drawn from existing code plus proposed `source/` modules (stroke, undo, palette, datafile, pagerender, compositor transform). User is considering the whole approach; decisions pending.
- Audited the notes repo against the updated global doc conventions: already compliant, strict build clean. Confirmed nothing in `ignore/` duplicates the docs-hub (the hub's `3ds_junkdraw` entry is a snapshot of this repo).

## 2026-12-10
- Converted the `ignore/claude` notes to the records format: plan became [TODO](todo.md), research pages moved to dated files under `research/`, and the old wiki was left unmodified as a snapshot. See the [migration report](reports/20261210_migrate-ignore-notes.md).
