The band is two lines drawn above the prompt: the current session first, then the overall plan. It uses the selected [[Languages|language]].

```text
● This session  Add login rate limit  ■■■■■■······  2/5   Working on Write tests
  Overall       ■■■■■■■■■■■■········  12/30  3 sessions · Waiting for you 2
```

## Session line

- Goal, completed steps, current step, background work and elapsed time.
- The leading dot spins while the model is working.
- A coordinating session shows its claimed work and how many agents it has dispatched and how many have returned.
- A session that dispatches agents but records no steps shows dispatch counts instead of an empty fraction.
- With no goal recorded, the line says so. By default the fourth tool call of a multi-step task pauses once to ask the model for a goal (see [[Settings]]).

## Plan line

- Completed and planned items, phases not yet planned, items being wrapped up, participating sessions, and **Waiting for you N**.
- Only the waiting count means you need to act. A plan awaiting approval is shown in its place.

## Colors

| Color | Meaning |
|---|---|
| Green | Done |
| Yellow | Wrapping up (implemented; review, acceptance or merge remains) |
| Accent | Claimed by this session |
| Gray | To do |
| Dim gray | Not yet planned |

Each nonzero segment gets at least one cell. Red is never used.

## Width

The band has layouts for 100 or more columns, 60 to 99 columns, and under 60 columns. Decorations give way before the numbers do. CJK characters and emoji keep their display width.

If `■` draws two cells wide in your terminal, choose `█` or `▅` in [[Settings]].
