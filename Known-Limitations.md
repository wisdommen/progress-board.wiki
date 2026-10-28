## Claude Code behavior

- **Interrupt ends the turn, not every process.** A running shell command may be moved to the background instead of being stopped.
- **Dispatched agents have no name.** The built-in Agent tool has no name field, so agents are identified by their task description.
- **Mods cannot send on their own in auto mode.** Controls therefore go through the model's SendMessage after you submit the request (see [[Session Controls]]).
- **Both sessions need the mod loaded.** A session that has never loaded the mod, or a headless session, is not visible and cannot be controlled. Restart sessions after updating.
- **No change events for shared settings.** Other sessions pick up setting changes on their ten-second refresh.
- Another mod that draws above the prompt may show its band alongside this one.

## Evidence and checks

- Steps depend on the model reporting them. Automatic evidence does not replace completion criteria, tests, review or acceptance.
- Closed pull requests are cached and not checked again for reopening; update reopened work by hand.
- Automatic pull request association recognizes `github.com` URLs only. GitHub Enterprise works with explicit references and your `gh` setup.
- Priority quotes must fall within the first 200 characters of one of your last ten messages; otherwise repeat the instruction. Recognition of a yes as approval works in English and Chinese; panel and plan-mode approvals work in any language.

## Sessions and history

- Liveness uses the process table (`/proc` on Linux, `ps` elsewhere), not a Claude session registry.
- Parent lineage depends on the environment variable surviving the dispatch channel; a `/clear` chain is the fallback.
- Activity keeps a limited history (see [[Storage and Safety]]); older events cannot be recovered.
- The full text of your latest prompt is kept in memory only. After a mod reload, press the panel button again.

## Imports

- Plans imported with version 0.5 may have used item keys that 0.6 corrected. They are not migrated by guessing: the old item may stay and a corrected item may appear on the next import. Review those plans once; new imports are unaffected.

## Translations

- Bundled translations have not been reviewed by native speakers.
