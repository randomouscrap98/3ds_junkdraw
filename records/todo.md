# TODO

Pending work and reminders only. Finished items move to [history](history.md).

## Under consideration
- Considering Claude's whole approach to finishing the rewrite; still need to make decisions on it. Covers the [rewrite completion proposal](research/20261119_rewrite-completion-proposal.md) (phases + open decisions) and the [engine module design](research/20261119_engine-module-design.md) (philosophy, new `source/` modules, open questions). Nothing from either is planned until decided.

## Reminders (carried over from the old todo-ideas notes, 2026-10-23)
- Wire up "Exit App" / `MAIN_MODE_EXIT` (the `ENDMAINLOOP` label is still unused).
- Re-check Claude's copy and layerwindow tests against the 10-21 scanner/datacontainer sync rewrite (`c930fd6`, `0886e11`).
- Minor: the init-failure `LOGDBG`s in `main()` should be `LOGERR`.
- Deferred (your call): `datascanner_next` reads 2 page bytes past a trailing `.` (see [review findings](research/20261021_review-findings.md)).
- Leftover: if data is invalidated while a pending stroke belongs to a unit outside the current range, it still gets finished onto that unit. Only wasted work.
