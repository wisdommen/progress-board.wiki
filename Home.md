**progress-board** is a Claude Code mod that shows what each session is doing, how far the overall plan has come, and what is waiting for you. It reads ordinary Claude Code events, project files, git and, optionally, the GitHub CLI. No particular workflow is required.

For installation, see the [README](https://github.com/wisdommen/progress-board#install). A Chinese introduction is available: [[Chinese introduction|中文介绍]].

<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-progress.png" alt="The Progress tab of the /progress panel" width="760">

## Using it

- [[The Band]]: the two lines above the prompt.
- [[The Panel]]: the five tabs of `/progress` and their shortcuts.
- [[Commands]]: every `/progress` command.
- [[Settings]]: each preference, its choices, and which features use tokens.
- [[Languages]]: language selection, translation and overrides.

## How it works

- [[Recording Progress]]: the model tools, plan approval, attribution and history.
- [[Priorities and Dispatch]]: priority levels, the quote rule, and dispatching an item now.
- [[Session Controls]]: compact, check progress, interrupt and message other sessions, and the security model.
- [[Progress Freshness]]: event reminders, pull request and branch checks, and the suggestion-only monitor.
- [[Reports and Imports]]: Markdown reports and importing plans from other tools.
- [[Storage and Safety]]: where data lives and how writes are protected.
- [[Known Limitations]]

## Core ideas

- **Waiting for you is the only call to action.** Everything else is information. Failed work never turns the display red.
- **Plans change only with your approval.** A plan the model proposes stays a draft until you accept it, and changes made while you are away wait for review.
- **Evidence, not guesses.** Merged pull requests can move items forward, but nothing is marked done without its completion criteria being checked.
- **Controls start with you.** A button or command fills the prompt; nothing runs until you press Enter.
