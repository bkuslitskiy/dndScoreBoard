# Requirements

The confirmed specification for Encounter Board, as agreed during design. This is the
source of truth for *what* the app must do; `../CLAUDE.md` covers *how* it's built.

## Context

A tabletop (D&D-style) combat aid. The **scoreboard** is shown to players on an external
monitor attached to the DM's MacBook; the **control panel** is hidden on the MacBook's own
display. Both run in the same browser on the same machine, in two windows.

## Scoreboard (player-facing)

- One line per combatant with ever-changing stats.
- A top line for attention-grabbing, temporary, **scrolling** alerts / notifications.
- A side area with a rollable die showing its effects.
- A bottom line for static messages.

## Control panel (DM-facing)

- Controls for each combatant, including adding more combatants.
- Custom stats as columns (e.g. HP, Hype).
- A die-roll trigger supporting **both** a random roll and a **forced** result, with an
  entry field for every face's effect.
- A text field for the scrolling top alert.
- A text field for the static bottom line.
- A small live **preview** of the scoreboard (since the real monitor faces away from the DM).

## Hosting

- Must run from **shared hosting or locally**, and — restated later — **run anywhere and be
  shareable without the original dev machine**. This drove the single-file design.

## Confirmed decisions (from Q&A)

- **Transport:** same machine, different windows → `BroadcastChannel` + `localStorage`,
  same browser. No backend. (Cross-device was explicitly out of scope.)
- **Packaging:** one self-contained `index.html`; role chosen by URL hash
  (`#board` / `#control`); preview is an `<iframe>` of the board.
- **Stats editing:** both +/- steppers **and** manual typing.
- **Initiative:** ordered list with active-row highlight, advance/back turn, round counter,
  and drag-to-reorder for ties.
- **Die:** a **d10** (changed from the original d6), faces **1–10**.
  - Rolls show a **fake spin**; a forced result plays the same spin and lands on the choice.
  - **Reveal-on-trigger legend:** a face's effect becomes visible only once it has been
    rolled (random or forced); unrolled faces show `?`.
  - **Encounter reset clears the reveals.**
  - A roll also fires the top alert (per-roll toggle, default on).
- **Alerts:** expire after **N passes**, where **N is set alongside the alert text**.
- **Number animation:** **split-flap** ("train schedule board") on change; **big swings flap
  longer** to emphasize severity; green/red flash on increase/decrease.
- **Presets / history:** encounter save/load presets, **undo**, and **pride palettes**.
- **Status & death:** status badges and a death state are included.

## Second round of features (all implemented)

Requested as "tier 1 except condition durations," plus per-combatant color and persisted
history:

- **Hidden-HP monsters** → players see a health **tier** (Healthy / Hurt / Bloodied /
  Critical / Down) instead of numbers. (Also closes the live-edit info leak.)
- **Quick damage / heal / temp** bar; damage absorbs **temp HP first**, then the vital stat,
  floored at 0; healing above 0 clears death saves.
- **Blackout / panic** key (`B`) to instantly blank the player monitor.
- **Death saves** (3 ✓ / 3 ✗), **bloodied** row tint at ≤50% HP, and **temp HP**.
- **Per-combatant color** (name token + row accent).
- **Persisted undo history** (survives reopening the control window).

## Explicitly out of scope

- **Condition durations** (auto-decrementing timed statuses) — deliberately excluded.
- **Cross-device / multi-browser sync** — would require a server; not wanted.
