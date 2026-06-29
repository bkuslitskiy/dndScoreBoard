# CLAUDE.md — Encounter Board

Handoff notes for Claude Code (and humans) working on this project.

## What this is

A two-window tabletop combat scoreboard. One **player-facing board** and one **DM
control panel**, both served from a single `index.html`. The role is chosen by URL hash.

## Project docs

- [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) — the confirmed spec (what it must do).
- [`docs/DECISIONS.md`](docs/DECISIONS.md) — why it's built this way.
- [`docs/IDEAS.md`](docs/IDEAS.md) — backlog, the proposed d10 effects, and open items to revisit.
- `README.md` — user-facing quick start, deploy, features, shortcuts.

### Hard constraints (do not break these)

- **Single file.** All markup, CSS, and JS live in `index.html`. No build step, no
  bundler, no external runtime dependencies, no web fonts (must work offline / `file://`).
- **Vanilla JS only.** No framework.
- **Runs anywhere.** Must work from a static host *and* from `file://` (Chrome).
- **Same-origin, same-browser, same-machine sync.** Transport is `BroadcastChannel` +
  `localStorage`. There is intentionally no server; do not add cross-device sync without
  a deliberate design discussion (it would require a backend).

## Roles & transport

Role routing is at the top of the script:

- `#board` → player display (read-only renderer).
- `#control` → DM panel (the **only** writer of shared state).
- `?preview=1#board` → the board running inside the control panel's preview `<iframe>`.

Message flow over the `encounter-board` `BroadcastChannel`:

- **control → all:** `{type:"state", state}` on every change.
- **board → control:** `{type:"ping", preview}` (heartbeat), `{type:"clearAlert", id}`
  (board finished N alert passes), `{type:"request-state"}` (fresh board asks for current).
- A `storage` event listener is a cross-window safety net so a board hydrates even if a
  broadcast is missed.

The board also reads `localStorage` on load, so a board opened *after* edits is correct
immediately rather than blank.

## State shape

```js
state = {
  encounter: "string",
  players: [{
    id, name, init,                  // identity + initiative number
    statuses: ["Poisoned", ...],     // free-text badges
    hidden: false,                   // true = monster, show health tier not numbers
    temp: 0,                         // temp HP (absorbs damage first)
    death: { s: 0, f: 0 },           // death saves: successes / failures (0..3)
    color: "#rrggbb" | null,         // per-combatant row accent
    stats: { [columnId]: { cur, max } }
  }],
  columns: [{ id, name, bar: false, vital: false }], // bar = draw cur/max bar; vital = 0 means down
  activeIndex: 0,                    // index into players (explicit display order)
  round: 1,
  blackout: false,                   // blank the player monitor
  alert: { id, text, passes } | null,// scrolling top banner
  staticMsg: "string",               // static bottom line
  dice: {
    faces: [10 strings],             // effect text per face (1..10)
    revealed: [10 bools],            // reveal-on-trigger: a face shows in the legend once rolled
    last: 1..10 | null,              // last rolled face
    nonce: 0                         // bumped per roll to trigger the board's spin animation
  },
  palette: "rainbow",                // key into PALETTES
  _rollAlerts: true                  // UI pref: announce rolls in the top alert
}
```

`players` order **is** the display order. Initiative is just a number; "Sort by
initiative" reorders the array, and drag-to-reorder handles ties. `activeIndex` walks
this array; advancing past the end increments `round`.

## Mutation pipeline

- `mutate(fn)` — snapshot for undo, run `fn`, then `commit()`. Use for user actions.
- `quiet(fn)` — run `fn` + `commit()` **without** an undo snapshot. Use for auto/transient
  changes (e.g. blackout toggle, auto-clearing a finished alert).
- `commit()` → `normalize()` → `persist()` → `broadcast()` → (control only) `saveHistory()`
  + `renderControl()` + `refreshUndoButtons()`.
- `normalize()` keeps invariants: clears death saves when a combatant is above 0, clamps
  temp ≥ 0.
- `migrate(state)` backfills newer fields on load/import/slot-load so old saves don't crash.

**Undo history** (`past` / `future`, cap `HIST_MAX`) is persisted to `localStorage`
(`HIST_KEY`) on every commit and reloaded on boot, so it survives reopening the control
window.

## Rendering notes

- **Board** uses keyed reconciliation by `player.id` so split-flap cells keep their
  previous value (`lastShown` map) and can animate the delta. Don't replace the roster
  wholesale or you lose flap memory.
- **Control** rebuilds the player list on each commit. Because of that, use `onchange`
  (fires on blur) for undoable text/number edits and `oninput` only for live-but-not-
  checkpointed updates (e.g. typing a name or dragging the color picker). Steppers/buttons
  are fine since they're discrete clicks.
- **Never let a render throw.** A crash in `renderPlayersControl` aborts the whole pass
  *after* `applyPalette()` has run, which looks like "palette recolors but nothing else
  updates." New player objects must include all fields; `buildPlayerEditor` also defensively
  backfills `death`/`temp`/`statuses`.
- **Split-flap**: `animateFlap` steps from old→new; step size scales with the magnitude so
  big swings flap longer (capped ~2.6s). `prefers-reduced-motion` skips the flap and just
  flashes.
- **Health tiers** (`tierFor`) and "down" state derive from the **vital column**
  (`vitalCol`: first `vital` column, else a column named like HP, else the first column).
- **Dice**: the board watches `dice.nonce` to trigger the spin; `dice.revealed[n-1]` is set
  on every roll (random and forced both reveal, since players watch it land).

## How to extend

- **Default d10 effects:** fill `dice.faces` in `defaultState()`. A proposed set of ten
  small, non-game-breaking effects lives in the project chat / `IDEAS` below.
- **New palette:** add an entry to `PALETTES` (`{label, colors:[...]}`). Accent is
  `colors[0]`; the flag gradient is the full list.
- **New per-combatant field:** add it to `defaultState().players`, the add-player
  constructor, **and** `migrate()`. Render it in both `updateRow` (board) and
  `buildPlayerEditor` (control).
- **New stat behavior:** columns carry `bar` and `vital` flags; extend the column object
  and handle it in `setStatCell` / `buildStatCell`.

## Testing

No automated tests yet. Manual smoke test:

1. Open `#control` and `#board` in two windows of the same browser.
2. Add/remove players, edit stats with steppers and the quick-apply bar, confirm the board
   flaps and the preview mirrors it.
3. Roll the d10 random and forced; confirm reveal-on-trigger and the alert.
4. Mark a monster; confirm the board shows a tier, not numbers.
5. Drop a PC to 0; confirm death saves appear; heal above 0; confirm they clear.
6. Undo/redo, reload the control window, confirm history survives.
7. Export/import an encounter `.json`.

A Playwright E2E suite would be a reasonable future addition (drive two pages, assert the
board DOM reflects control actions). Keep it out of the shipped file.

## IDEAS / backlog

The proposed d10 default effects, unbuilt feature suggestions, and open decisions to revisit
live in [`docs/IDEAS.md`](docs/IDEAS.md). Nothing there is wired into `index.html` yet.
