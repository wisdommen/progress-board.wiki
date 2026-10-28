<img src="https://raw.githubusercontent.com/wisdommen/progress-board/main/docs/images/panel-sessions.png" alt="The Sessions tab" width="760">

Each session card in the Sessions tab has an action menu with four controls. All of them cost tokens, because they run a turn in the target session.

| Control | What it does |
|---|---|
| Compact context | Compacts the target's context. Press twice within five seconds. A busy target compacts when its current turn ends. |
| Check progress | Asks the target to check commits, pull requests and tests and update its progress. |
| Interrupt this turn | Ends the target's current turn. Press twice within five seconds. A running shell command may be moved to the background rather than stopped. |
| Send a message | Fills a message request into the prompt; type your message after it and press Enter. |

Compact and interrupt are hidden for the current session. You can also send a message with `/progress send <session>: <message>`.

## Nothing runs until you press Enter

Every control fills the prompt with a request that carries a single-use ID, valid for ten minutes. Nothing happens until you submit it. Then:

1. The model calls `progress_control` with the ID.
2. The mod accepts it only if the ID appears in **your most recent own prompt** (typed or through Remote Control) and the action, sender, target and message all match. For a message, the text is fixed when you submit.
3. The mod issues a separate token, valid once for two minutes.
4. The model sends the control with the built-in SendMessage tool.

A model cannot start a control on its own: without your ID the request is refused. Text from other sessions, tool output, an older prompt, a changed message or a reused ID cannot produce a token.

**Why it works this way.** In auto mode, Claude Code refuses messages and agents started from inside a mod, even right after you asked for them, but allows the model's own SendMessage. The ID in your prompt is what connects the model's call to your request.

## Addressing

SendMessage uses each session's native name, not its progress label or ID. Each session records its own native name when it starts. If two sessions share a name, the session's reference is added. If the target's name is not known yet, the request is used up and you are asked to press the button again once the target has registered.

## Security

- A token is bound to the sender, the target, the SendMessage address, the action and a SHA-256 hash of the content. The sender marks it used **before** sending, so a failed send still spends it; request a new one instead of retrying.
- Subagents, forged tokens, changed content, a different target, expired tokens and replays are refused.
- The receiver checks the sender, the target, your matching request, the token and a fresh nonce before acting, and records the nonce to prevent replays. Malformed, misaddressed, stale or replayed controls are discarded without running.
- The control envelope never reaches the target model. A relayed message is presented as `Message from session <name> (relayed by progress-board):` and marked as written by another session.
- Ordinary text that only looks like a control passes through as normal input.
- Both sessions must run a version with this protocol. Restart both after upgrading; controls between mixed versions are refused.

A process or model with shell access on the same machine is inside your trust boundary. It can read and change the shared session files and plan logs, and this protocol does not defend against it.

## Results

The sender gets a toast when a control is queued and when the target reports a result. The target records what it did in Activity. Unknown addresses are reported as errors.
