# Design decisions & rationale

Why the app is built the way it is. Read alongside `../CLAUDE.md`.

## Single self-contained file

Goal: "run anywhere and share without the dev machine." A single `index.html` with CSS and
JS inlined and **no web fonts** can be emailed, dropped on any static host, or opened from
`file://`. No build step means nothing to install or break later.

## Sync via BroadcastChannel + localStorage

Because the board and control run in the **same browser on the same machine**,
`BroadcastChannel` gives instant cross-window messaging and `localStorage` is the persisted
source of truth. A board opened *after* edits hydrates from `localStorage` immediately, and
a `storage` event listener is a fallback if a broadcast is missed.

Trade-off accepted: this is same-origin / same-browser only. It will **not** cross devices
or browsers. Doing so would require a realtime backend (websockets), which shared hosting
often can't run — so it was kept out of scope.

## Control is the only writer

The control panel owns all mutations; the board is a pure renderer. The board sends only
three things back: a heartbeat ping, an "alert finished N passes" clear request, and a
"send me current state" request on load. This keeps undo history coherent (it lives with the
single writer) and avoids write races.

## Live sync vs. "stage then push"

Stats update live as the DM edits. The alternative — staging edits and pushing on commit —
was considered to avoid players seeing mid-edit values. Live was chosen for simplicity; the
**hidden-HP monster** feature later removed most of the leak concern for the cases that
matter (enemy HP), since hidden combatants never show numbers at all.

## Split-flap, with magnitude-scaled duration

The "train schedule board" animation steps the displayed number from old to new; the step
count scales with the size of the change, so a big HP swing flaps noticeably longer (capped
~2.6s) to sell the severity, while small changes flap briefly. `prefers-reduced-motion`
skips the flap and just flashes the cell.

## d10 reveal-on-trigger

Players should learn the table of effects only as faces come up. Each roll sets
`dice.revealed[face]`; the legend shows revealed faces and `?` for the rest. A forced result
reveals the same way because players watch the die land — they can't tell it was forced.

## Initiative as explicit order

`players` array order **is** the display order. Initiative is a number used by an optional
"sort by initiative"; drag-to-reorder handles ties and edge cases without fighting an
implicit sort. The active pointer walks the array; wrapping past the end bumps the round.

## Health tiers from a "vital" column

Tiers, the bloodied tint, and the down/skull state all derive from a designated **vital**
column (first `vital`-flagged column, else one named like HP, else the first column), so the
concept generalizes to any stat set rather than hardcoding "HP."

## Persisted undo history

Undo/redo stacks are written to `localStorage` on every commit and reloaded on boot, so the
DM can close and reopen the control window mid-session without losing the ability to undo.
Capped at `HIST_MAX` (150) snapshots; state is small, so storage stays well within limits.

## Palette = accent + flag gradient

Each palette is a color list. `colors[0]` is the accent (chips, dice numbers, selection);
the full list is the flag gradient (active-row seat, alert tick, bars). Adding a palette is
one entry in `PALETTES`.
