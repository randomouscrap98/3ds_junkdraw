# Migrate `ignore/claude` notes to records

Date: 2026-12-10
Status: accepted 2026-12-10

## What was asked

Move the Claude notes wiki out of `ignore/claude` and into the repository's
`records/` format. The old notes were to be kept in place, unmodified.

## Source

`ignore/claude` was a self-contained mkdocs wiki:

- `index.md`, `research/index.md` — navigation pages
- `plan.md` — pending work and reminders
- `history.md` — dated log
- `research/architecture.md` — layout, data format, render pipeline
- `research/review-findings.md` — bugs/risks found by reading the code
- `research/rewrite-completion-proposal.md` — phased proposal (not a plan)
- `research/engine-module-design.md` — proposed engine philosophy and modules
- `.gitignore`, `mkdocs.yml`, built `site/` — wiki scaffolding

The unrelated `ignore/qwen*.md` status notes were out of scope and left alone.

Dates for the research pages came from the old history:

- `2026-10-21`: architecture and review findings
- `2026-11-19`: rewrite completion proposal and engine module design

## Destination layout

```
records/
  .gitignore
  history.md
  todo.md
  research/
    20261021_architecture.md
    20261021_review-findings.md
    20261119_rewrite-completion-proposal.md
    20261119_engine-module-design.md
  reports/
    20261210_migrate-ignore-notes.md
  private/
    local-notes.md          (gitignored)
```

| Old file | New file |
|---|---|
| `ignore/claude/plan.md` | [todo.md](../todo.md) |
| `ignore/claude/history.md` | [history.md](../history.md) |
| `ignore/claude/research/architecture.md` | [research/20261021_architecture.md](../research/20261021_architecture.md) |
| `ignore/claude/research/review-findings.md` | [research/20261021_review-findings.md](../research/20261021_review-findings.md) |
| `ignore/claude/research/rewrite-completion-proposal.md` | [research/20261119_rewrite-completion-proposal.md](../research/20261119_rewrite-completion-proposal.md) |
| `ignore/claude/research/engine-module-design.md` | [research/20261119_engine-module-design.md](../research/20261119_engine-module-design.md) |

## Conversion details

- **Plan → TODO.** The content of `plan.md` is preserved in `todo.md`. The heading
  changed to `TODO`, and links now point at the dated research files and at
  `history.md`.
- **History.** All existing dated entries are preserved in order. Links were rewritten
  to the new relative paths. A new `2026-12-10` entry records this migration and links
  this report.
- **Research.** Each page was copied to a date-prefixed filename in `records/research/`.
  The prose is unchanged except for internal links:
  - `[plan](../plan.md)` → `[TODO](../todo.md)`
  - `architecture.md` → `20261021_architecture.md`
  - `rewrite-completion-proposal.md` → `20261119_rewrite-completion-proposal.md`
  - `review-findings.md` → `20261021_review-findings.md`
- **Dropped wiki scaffolding.** `index.md` and `research/index.md` are unnecessary
  because `history.md` and the `research/` folder serve as the index. `mkdocs.yml`
  and the generated `site/` were not migrated.
- **No content changes.** Research conclusions, warnings, status markers, and open
  questions are untouched. Nothing was re-evaluated as part of the move.

## Discussions, deferred and rejected ideas

There were no discussion documents, and the old wiki's git history never contained a
`discussions/` folder or any rejected/parked writeup (three commits, nine files total).
The only deferred item was `datascanner_next` reading two page bytes past a trailing
`.`, which is preserved in [todo.md](../todo.md) and the
[review findings](../research/20261021_review-findings.md). The rewrite proposals were
pending a user decision, not rejected; they remain in `research/` with the
"under consideration" note in the TODO.

## Local-only notes

- The environment note from `CLAUDE.local.md` (no devkitARM/make in the sandbox, so
  code claims come from reading only) was moved to the gitignored `records/private/`
  folder so it is not committed with the repository.
- `CLAUDE.local.md` itself is git-excluded. It was updated to point at `records/`
  and to say that the old wiki remains as a snapshot.

## Preservation

`ignore/claude` was not modified or deleted. It remains as the original wiki,
including its own git history and generated site.

## Verification

- All four research files, [todo.md](../todo.md), and [history.md](../history.md)
  exist at the new paths.
- Relative links in `records/` resolve to existing files.
- `ignore/claude` is unchanged (its own working tree is clean).
- No source code was modified; no build was attempted.
