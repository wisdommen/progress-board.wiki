Three mechanisms keep the plan in step with reality. None of them marks work done without evidence.

## Event reminders

The mod watches for git push, merge and tag; GitHub pull request create, merge and ready; agents returning; successful task notifications; and messages from other sessions. Read-only forms such as `merge-base`, `tag --list`, `--help` and `--dry-run` do not count. Message bodies are never used as evidence.

After such an event, the session working on the plan is reminded, at a measured pace, to check affected items against commits, pull requests and tests. A failed command can prompt a check but never proves completion. A session in an indexed repository with no claim is reminded once, after eight tool calls, to claim its work.

## Pull request and branch checks

Attach references to an item:

```json
{"action":"set_item","plan":"acme/v3","item":"p1-1","refs":{"pr":[{"repo":"acme/app","number":42}],"branch":["feature/login"]}}
```

A successful `gh pr create` is attached automatically when exactly one live item is claimed and the output has one pull request URL. Otherwise the model is asked to attach it.

Checks run every five minutes, backing off to hourly for idle plans. One session runs them for everyone. Merged and closed results are cached. The mod runs, without a shell:

- `gh pr view <number> [--repo owner/repo] --json state,mergedAt,isDraft`
- `git ls-remote --heads origin <branch>`
- `gh pr list --head=<branch> --state merged --limit 100 --json number,mergedAt,headRefOid,headRefName`

What the results do:

- An open, non-draft pull request passes a milestone named for pull requests.
- A merged pull request moves the item to wrapping and passes the pull request and merge milestones.
- Automatic completion needs **Complete on merge** (or merge as the final milestone) **and every pull request on the item merged**. Closed unmerged pull requests are ignored.
- A branch proves a merge only when a pull request matches its name and current head and merged after the branch was attached. Prefer pull request references.
- Results only move items forward. They never reopen done or voided items.

A reference without a repository needs a single repository declared by the plan and a live session rooted there. Missing tools, failed authentication or ambiguous repositories never move progress.

## Suggestion-only monitor

Every 15 minutes by default, one live interactive session builds a summary of up to 12,000 characters: claimed, wrapping and open work, recent completions, session activity and up to 20 recent commits per repository, including worktree branches.

Only when that evidence has changed and a session was recently active does it ask Haiku for suggestions (low effort, at most 1,600 output tokens, 60-second limit). No separate Claude process is started.

- Up to five suggestions per run, strictly validated.
- Suggestions never change the plan and never add to the waiting count.
- The coordinating session receives each suggestion once, checks the facts, updates the plan normally, and then resolves the suggestion. Rejecting needs a reason; a rejected suggestion is not repeated while the item is unchanged.

```json
{"action":"resolve_suggestion","plan":"acme/v3","id":"<suggestion id>","accepted":false,"reason":"Completion is not verified"}
```

Up to 100 open and 200 resolved suggestions are kept for seven days. At the open limit, new suggestions stop rather than replacing unresolved ones.

**Cost is an estimate.** Using published Haiku 5.5 rates ($0.10 input, $0.50 output, $0.01 cache read, $0.125 five-minute cache write per million tokens), a typical run costs about $0.0004 to $0.0013. Subscriptions and provider routing may differ. See [pricing](https://platform.claude.com/docs/en/about-claude/pricing). Daily estimates are kept for 30 days.
