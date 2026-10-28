| Command | Purpose |
|---|---|
| `/progress` | Open the panel |
| `/progress accept [plan]` | Accept a draft plan |
| `/progress reject [plan] [reason]` | Reject a draft, recording the reason |
| `/progress review` | List changes awaiting review |
| `/progress review undo N` | Undo the Nth change |
| `/progress review ok` | Accept all changes awaiting review |
| `/progress plan` | Show the path of the current plan's generated `PLAN.md` |
| `/progress find [text]` | Filter item titles; omit the text to clear the filter |
| `/progress report [plan]` | Write a Markdown report and show its path (see [[Reports and Imports]]) |
| `/progress import [path\|source]` | Detect or reconcile a plan source into a draft (see [[Reports and Imports]]) |
| `/progress send <session>: <message>` | Fill a message request into the prompt for you to check and submit (see [[Session Controls]]). A session ID also works. |
| `/progress lang <code>` | Choose a language, for example `de` or `ja` |
| `/progress lang follow` | Follow the host's language setting |
| `/progress lang retranslate` | Retry machine translation, keeping your manual edits |

## Model tools

The mod also gives the model three tools. You do not call them directly.

| Tool | Purpose |
|---|---|
| `progress_session` | Record this session's goal, steps, claims, decisions and questions |
| `progress_plan` | Propose, change and update plans; set priorities with your quoted words; explain out-of-order work; import |
| `progress_control` | Turn a request you submitted from the panel into a one-time token for a cross-session control |

See [[Recording Progress]] for how they are used.
