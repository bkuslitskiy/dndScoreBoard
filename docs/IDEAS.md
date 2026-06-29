# Ideas, backlog & open items

Things proposed but not (yet) built, plus decisions worth revisiting. None of this is wired
into `index.html`.

## Proposed d10 default effects (not wired in)

Small, flavorful, low-impact. Candidates for the `dice.faces` defaults in `defaultState()`.
Most are symmetric or single-instance so none swings an encounter.

1. **Opposites Attract** — the two most distant characters are pulled 5 ft (1 tile) closer
   to each other.
2. **Repulsion Field** — the two closest characters are shoved 5 ft apart. (Mirror of #1.)
3. **Second Wind** — the character with the lowest current HP regains `1d4 + current round`.
4. **Crossed Wires** — the two characters who most recently acted swap initiative slots for
   the next round only.
5. **Lucky Penny** — one character (DM's pick) holds a single d6 they may add to any one roll
   before the next die roll; unused, it fades.
6. **Heavy Air** — until the start of the next round, all forced movement (pushes and pulls)
   is reduced by 1, minimum 1.
7. **Momentum Shift** — whoever leads in Hype loses 2; whoever trails gains 2 (never below 0).
8. **Tailwind** — one character's movement speed increases by 5 ft until the end of their
   next turn.
9. **Echo** — the previously revealed effect happens again at half value (round down). If
   nothing has been rolled yet, the die hums and nothing happens.
10. **Glint of Hope** — remove one failed death save from a downed character; if none are
    down, the lowest-HP character gains 2 temporary HP.

Several lean on positioning (1, 2, 6) and fit a grid/push mechanic if this board ever sits
on one; retheme if not.

## Suggested features, not built

- **Synth sound cues** (WebAudio, no asset files): dice clatter on roll, a low knell when a
  combatant drops, a sting on alert push. Keeps the single-file constraint.
- **Keyboard combat control:** number keys to set the active combatant, space/arrows to
  advance/back, so the DM isn't hunting buttons in the dark.
- **Per-combatant emoji token** in addition to the color dot, for at-a-glance identity.
- **Condition durations** — intentionally excluded for now; would extend status badges with
  an optional round counter that auto-decrements on Advance Turn.

## Open decisions to revisit

- **Tier thresholds** are 75 / 50 / 25 %, with "Bloodied" at ≤50% (5e-style). Retune in
  `tierFor()` if desired.
- **Damage floors at 0** — no negative HP, and no massive-damage / instant-death rule.
  Change in `quickDamage()` if you want negatives or a death threshold.
- **Dice column width** is `16em`; verify it holds up with your longest effect text, or make
  it wrap/scale.
- **"New Encounter"** keeps the cast and their numbers; it resets round, turn, alert, and die
  reveals. Decide whether it should also reset stats to full (e.g. heal everyone).
- **Undo granularity for text/color:** name and color use `oninput` (live) then `onchange`
  (checkpoint), so an undo lands on the post-edit value rather than fully reverting the keystrokes.
  Fine for now; revisit if finer-grained undo is wanted.

## Status

Feature-complete v1. The inline script is syntax-checked; it was **not** browser-tested in
the authoring environment, so do a manual smoke test (see `../CLAUDE.md` → Testing) on first
run. A Playwright E2E suite driving two pages would be a sensible next addition, kept out of
the shipped file.
