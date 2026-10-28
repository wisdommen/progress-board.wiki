Open the panel with `/progress`. It has five tabs; press `1` to `5` or click a tab. The panel remembers the last tab you used.

| Key | Tab | Contents |
|---|---|---|
| `1` | Progress | Plan overview, 14-day completion history, search and filters, phases, waiting and away cards |
| `2` | Priorities | Open items from pinned to deferred, phase controls, an unclaimed-only filter |
| `3` | Sessions | Sessions grouped by plan, with model, cost, context use, state, current step or tool, and last reply |
| `4` | Activity | Seven days of events, newest first, with filters and pages of 40 rows |
| `5` | Settings | Global preferences, per-plan overrides and language |

Row actions sit at the start of each row. Selecting a row in Sessions or Priorities opens a one-line action menu below it; select it again to close.

## Progress

<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-progress.png" alt="The Progress tab" width="760">

- **Overview row.** Every active plan appears as a button; press one to focus it. Plans come from the repository index, attributed sessions, claims, and the focused or most recent plan.
- **Completion history.** Items completed per day over the last 14 local calendar days, including back-filled dates. There is no estimated finish date. Daily counts are also shown as text.
- **Search and filters.** Type in the pane's input box to filter item titles (on surfaces without one, `/progress find` is filled into the prompt). Status filters: all, in progress, wrapping, not started, completed. Matching phases open; others collapse.
- **While you were away** appears after an away period. It lists completed items and steps, and decisions made on your behalf with how to undo them. Dismiss it with `d`.
- **Waiting for you** lists draft plans, changes awaiting review, open questions and queued decisions. The same question asked from several sessions counts once.
- **The plan** shows its completion criteria, progress, last update, approval basis and phases. Click a phase to expand it. The first unfinished phase, and phases with claimed or wrapping items, open by default. Completed repositories collapse to one line.
- **Items** show their holder and step progress. Optional milestones show passed and remaining stations and the next one.
- **Sessions** confidently attributed to the plan are listed separately from sessions that only look related.

Shortcuts: `a` accept draft, `e` edit draft, `x` reject draft, `v` inspect changes, `u` undo the selected change, `d` dismiss the away summary, `r` refresh. The host only supports digits and lowercase letters as button keys, so `/` does not open search; use the input box or `/progress find`.

## Priorities

<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-priorities.png" alt="The Priorities tab" width="760">

Open items grouped by level: pinned, high, normal, low, deferred. Empty groups are hidden, and finished items and sessions that have ended are left out. Use the arrows or the level picker on a row to change its level. The **▶** button at the start of a row dispatches that item now; it costs tokens and asks for confirmation. See [[Priorities and Dispatch]].

## Sessions

<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-sessions.png" alt="The Sessions tab" width="760">

Each card shows the model, this session's own cost, context use (with a warning at the threshold set in [[Settings]]), state, current step or tool, and the last reply clipped to 80 cells. Missing usage data is shown as unavailable. The action menu offers compact, check progress, interrupt and send a message; see [[Session Controls]].

## Activity

<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-activity.png" alt="The Activity tab" width="760">

Completions, events and decisions from the last seven days. Filters: all, completions, events, decisions.

## Settings

<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-settings.png" alt="The Settings tab" width="760">

See [[Settings]].
