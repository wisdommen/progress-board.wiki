## Where data lives

Everything is stored under `~/.claude/progress-board/`, regardless of `CLAUDE_CONFIG_DIR`:

```text
plans/<encoded ID>/plan.json         the plan (authoritative)
plans/<encoded ID>/PLAN.md           generated readable view
plans/<encoded ID>/log.jsonl         who, when, what, why, approval
plans/<encoded ID>/checks.json       pull request and branch results
plans/<encoded ID>/monitor.json      monitor lease, summary and estimated cost
plans/<encoded ID>/suggestions.json  suggestions and delivery receipts
plans/<encoded ID>/settings.json     per-plan overrides
plans/<encoded ID>/reports/*.md      generated reports
notifications/receipts.json          waiting-notification receipts
locales/<code>.json                  your overrides and machine translations
sessions/<id>.json                   session records
repos/<repo>-<hash>.json             repository index
```

Global preferences are kept in Claude Code's plugin store.

## How writes are protected

- Files are written to a temporary file and renamed into place.
- Plan updates take a directory lock, read the latest state, change only the targeted fields and append to the log.
- Recovery from a stale lock is serialized; a holder that lost the lock cannot write.
- Older records stay readable as new optional fields are added.

## Retention

| Data | Kept |
|---|---|
| Ended session records | Seven days after the session ended |
| Activity | Up to 5,000 log entries per plan and 5,000 session events from the last seven days |
| Suggestions | 100 open and 200 resolved, seven days |
| Monitor cost estimates | 30 days |
| Priority quote evidence | Last ten own messages per session, as hashes and 200-character previews; cleared when the session ends |

## Trust boundary

The mod protects against models and other sessions acting without your request. It does not protect against a program running as your user on the same machine, which can read and change these files directly.
