<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-settings.png" alt="The Settings tab" width="760">

The Settings tab lists every option with all its choices. The current value is highlighted; select any choice to set it. Selecting an option shows a short explanation of what it does.

## What costs tokens

The top section of Settings lists which features use tokens and whether they are on. In the panel, these features are marked with **$**.

| Feature | Model | Limit |
|---|---|---|
| Suggestion monitor | Haiku | 1,600 output tokens per run, only when evidence changed |
| Translation of a language without a bundled catalog | Haiku | 7,000 output tokens per batch |
| Recognizing a free-text language name | Haiku | 64 output tokens, once per name |
| Compact, check progress, messages, dispatch | The target session's model | Variable; counts against that session's usage |

Reports are generated as plain text without a model call. Everything else reads local files and events.

## Preferences

| Preference | Choices | Default |
|---|---|---|
| Bar glyph | `■`, `█`, `▅` | `■` |
| Require a goal | on / off | on |
| Step reminder | 3 / 5 / 8 calls | 3 |
| Away-summary threshold | 15 / 30 / 60 minutes | 30 |
| Suggestion monitor | on / off | on |
| Monitor interval | 5 / 10 / 15 / 30 minutes | 15 |
| Complete on merge | on / off | off |
| Show ended sessions | 6 / 24 / 72 hours | 24 |
| Context warning | 70 / 80 / 90 percent | 80 |
| Waiting notifications | off / toast / toast + sound | off |

- **Require a goal:** once per session, the fourth tool call of multi-step work pauses until the model records a goal.
- **Step reminder:** how many tool calls pass before the model is reminded to update its steps.
- **Complete on merge:** mark an item done automatically when all its pull requests are merged (see [[Progress Freshness]]).
- **Waiting notifications:** when something new is waiting, notify the session you used most recently, after ten seconds without your input. A tie notifies no session. Sound plays a short bundled tone where the host supports playback; some Linux and Windows terminals skip it.

## Global and per-plan values

Global values are shared by all sessions. The plugin's install options provide their initial defaults. Each preference is stored separately, so changing one never overwrites another. Other sessions pick up changes within ten seconds.

Monitor on/off, monitor interval and complete on merge can be overridden for a single plan. Choosing "Follow global" removes the override. The away-summary setting changes the display only; the rule that approval evidence must be under 30 minutes old is unchanged.

## Language

See [[Languages]].
