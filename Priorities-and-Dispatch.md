## Priority levels

<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-priorities.png" alt="The Priorities tab" width="760">

Every item has one of five levels: **pinned, high, normal, low, deferred**. An item inherits its phase's level unless it has its own. In the Priorities tab, use the arrows or the level picker to change it. Expanded rows in Progress are sorted by effective level, keeping plan order within a level. Markers: `⇡` pinned, `↑` high, `↓` low, `‖` deferred. The band does not change.

## Only you set priorities

You can set priorities directly in the panel. A model can set one with `progress_plan` action `set_priority` only when it quotes your own words:

- The quote must come from your own prompt in that session (typed or through Remote Control). Messages from other sessions and injected notices do not count.
- It must be at least eight display cells or two words long, and contain the item ID, a distinctive part of its title (four or more cells), or a word for the level.
- Its timestamp must match your message within two minutes. One message can be used once per target.
- Width, case, spaces and punctuation are normalized on both sides.

These checks prove the words were yours. They do not interpret ambiguous instructions, and a model must never choose a priority on its own judgment.

## How sessions use priorities

Sessions working on a plan see its pinned, high and deferred items in their prompt. The coordinating session (or the one with the most claims) gets a single reminder when priorities change.

Picking lower-priority work while higher-priority work is unclaimed, or picking deferred work, is **allowed**. The model is asked to record why with `progress_plan` action `explain_priority`. The reason appears beside the item and in Activity.

## Dispatch now

The **▶** button appears at the start of open rows in Priorities only. It costs tokens.

1. Press it twice within five seconds. An optional toggle also interrupts the holder's current turn; it resets after each attempt.
2. The prompt is filled with a request carrying a single-use ID, valid for ten minutes. Check it and press Enter.
3. The model calls `progress_control` with that ID. The mod checks that the ID is in your most recent own prompt and that the plan, item and interrupt choice match.
4. If the item is held by another session, the model sends it a one-time message with the built-in SendMessage tool. Otherwise the model starts an agent for it.

The item is pinned **only after** the message is actually delivered or the agent actually starts. A refused or failed dispatch leaves the priority unchanged and shows why. Delivery means the request is queued, not that the work is done.

Agents started this way may update only the item they were assigned. Agents started for other reasons are attributed to the session but cannot write to the plan. The built-in Agent tool has no name field, so dispatched agents are identified by their task description.
