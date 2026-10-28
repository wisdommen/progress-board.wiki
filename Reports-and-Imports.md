## Reports

`/progress report [plan]` writes `plans/<encoded ID>/reports/YYYY-MM-DD-HHMM.md` and shows its path. A numeric suffix keeps two reports from the same minute apart.

The report is plain Markdown in your language, without terminal colors. It contains the completion criteria, a bar and counts per phase, what was completed today and since the previous report, who holds work in progress, pinned and high-priority open work, what is waiting for you, and decisions made while you were away. It is generated without a model call.

## Imports

`/progress import [path|source]` (or `progress_plan` action `import`) turns an existing plan into a **draft**. Nothing becomes active until you accept it. If several sources are found, they are listed for you to choose.

| Source | Reads |
|---|---|
| GSD | `.planning/ROADMAP.md`, phase `NN-MM-PLAN.md` files and their `-SUMMARY.md`; roadmap checklists as a fallback |
| spec-kit / Kiro | `specs/*/tasks.md` and `.kiro/specs/*/tasks.md`, one phase per specification |
| Taskmaster | `.taskmaster/tasks/tasks.json`, including tags, subtasks and done or in-progress states |
| Markdown | A given `.md` file, or a TODO, PLAN, TASKS or ROADMAP file. `##` headings become phases; nested checklists are flattened. `plan-mode <path>` also accepts numbered or bulleted plans. |
| GitHub | Milestones and issues through your `gh` setup |

GitHub details: closed-as-completed issues are done; `not_planned` issues (and cancelled or deferred Taskmaster tasks) are voided, not counted as completed. Only an open or merged pull request in the same repository that closes the issue moves it to wrapping; plain mentions do not. Projects (v2) are not supported.

### Re-importing

Running the import again reconciles the plan:

- New work is added and states only move forward. Your local titles, priorities and references are kept.
- Items missing from the source are kept and logged once.
- Completions found in history have no known date, so they do not count toward the 14-day history or the report's "today" section.
- A failed read keeps the previous state. Fetching and parsing happen outside the plan lock, and a result is discarded if the plan changed in the meantime.

### Safety

All paths are resolved inside the session's project root (the git top level, otherwise the working directory). `~` is expanded first. Paths that escape the root, including through symbolic links, are refused. An import that finds nothing creates no draft.
