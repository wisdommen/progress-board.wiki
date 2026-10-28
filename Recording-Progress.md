## Session progress

The model records this session's progress with `progress_session`: goal, steps, coordinator role, claims, decisions and queued questions. A claim's `by` names the worker it is held for. Steps should be updated as they finish, not all at the end. Claims are released when work stops; completed or voided items release their claims automatically.

If the model has not used `progress_session` yet, TodoWrite and TaskCreate/TaskUpdate provide fallback steps. The mod also records tool calls, dispatched agents, background work, questions, approvals, messages between sessions and session start and end. Only the main conversation counts toward progress; subagents do not. Headless sessions are not recorded.

## Plans

`progress_plan` is the authority for overall progress. It proposes and confirms plans, inserts, splits and voids phases, adds items, sets milestones and updates item states.

| State | Meaning |
|---|---|
| `todo` | Not finished |
| `wrapping` | Implemented; review, acceptance or merge remains |
| `done` | Completion criteria checked (`meets_criteria: true`) |
| `void` | Dropped |

Moving an item backwards, or reducing its milestone progress, requires a reason. Milestones are stations within an item, not a change of scope, so naming them needs no approval.

An agent assigned a plan item must update that item when it finishes, not only its own steps. Dispatch matching needs a single live target: an item ID, a plan or phase reference, or a title at least six cells wide. Ambiguous references are not guessed.

## Approval

Creating a plan or changing its phase list needs evidence that you approved it:

- an approved plan mode;
- your yes to a question that names the plan;
- your own words, quoted with a timestamp;
- or a direct action in the panel or a command.

Evidence is checked against that session's own messages and used once. Without it, a new plan stays a draft. Approval relayed from another session, or changes made while you are away, take effect but wait for your review. Undo refuses to overwrite a phase that changed after the reviewed edit.

## Attribution

A session is linked to a plan by, in order of confidence:

- **Confident:** the `PROGRESS_BOARD_PLAN` environment variable, parent lineage (`PROGRESS_BOARD_PARENT`, including after `/clear`), explicit claims, worktree names.
- **Speculative:** repository indexes and mentions in the first message.

Worktree matching needs whole version and phase tokens and a single target. Attribution affects where a session is shown, never the progress numbers.

## Away summaries

Only your own prompts (typed or through Remote Control) reset the away clock. Messages from other sessions, scheduled prompts and notifications do not. Your first prompt after the threshold produces the away summary. It covers the focused plan and plans this session is confidently linked to, with dates when the period spans midnight.

## Questions and history

Queued question IDs are local to a session. Answering by question text resolves the same question in every session. Asking again creates a new ID.

`done_at` accepts ISO timestamps or epoch milliseconds between 2000-01-01 and now. Reopening a completed item restores its previous milestone count.
