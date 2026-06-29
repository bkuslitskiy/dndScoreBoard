# Encounter Board

A two-window combat scoreboard and DM control panel for tabletop (D&D-style) play,
in a **single self-contained `index.html`** — no build step, no backend, no dependencies.

- **Player monitor** shows a split-flap "departure board": one line per combatant with
  live stats, a scrolling alert banner, a rollable d10 with a reveal-as-you-go effect
  legend, and a static bottom line.
- **DM control panel** drives all of it from a hidden window, with a live preview of the
  player board so you can run the table even when the monitor faces away from you.

Everything is one file. Email it, drop it on any static host, or double-click it.

---

## Quick start

Open the **same file twice in the same browser on the same machine**, choosing a role
with the URL hash:

| Window | URL | Where it goes |
| --- | --- | --- |
| Player board | `index.html#board` | dragged to the external monitor, press **F** for fullscreen |
| DM control | `index.html#control` | your laptop's own display |

The control panel embeds a live preview, sends updates over `BroadcastChannel`, and
persists to `localStorage`. **Same browser + same machine is required** — the sync does
not cross devices or browsers by design (no server).

### Run it locally

Any of these work from inside the project folder:

```bash
# Python (recommended; ships with macOS and WSL)
python3 -m http.server 8000
# then open http://localhost:8000/#control

# or Node
npx --yes serve -l 8000 .
```

Or just **double-click `index.html`** — but if you do, use **Chrome**. Safari is flaky
with `localStorage`/`BroadcastChannel` over `file://`; serving over `http://` avoids it.

### Deploy it (sharing)

It's a static file, so any host works: GitHub Pages, Netlify, Cloudflare Pages, S3, or
plain shared hosting. Upload `index.html` (an empty `.nojekyll` is included for GitHub
Pages). The board and control are the same URL with `#board` / `#control`.

---

## Features

- **Split-flap stats** that flap on change like a train schedule board; bigger swings
  flap longer (capped), with a green/red flash on increase/decrease.
- **Initiative order** with drag-to-reorder, "sort by initiative", active-row highlight,
  advance/back turn, and a round counter.
- **d10** with random or forced results (a forced result plays the same fake spin and
  lands on your pick). Faces reveal into the legend only once rolled; unseen faces stay `?`.
  Each roll can also fire the top alert.
- **Hidden-HP monsters**: mark a combatant as a monster and players see a health **tier**
  (Healthy / Hurt / Bloodied / Critical / Down) instead of numbers.
- **Quick damage / heal / temp HP** bar that targets the active combatant by default.
  Damage absorbs temp HP first, then the vital stat (floored at 0).
- **Death saves** (3 ✓ / 3 ✗), **bloodied** row tint at ≤50%, and a **temp-HP shield**.
- **Per-combatant colors** (name token + row accent).
- **Custom stat columns** with optional health **bar** and **vital** (0 = down) flags.
- **Scrolling alerts** that clear after N passes, and a **static** bottom line.
- **Blackout / panic** to instantly blank the player monitor.
- **Undo / redo** (history persists across reopening the control window).
- **Pride palettes** (7), live preview, board heartbeat indicator.
- **Encounter presets**: named save slots plus export/import to a `.json` file.

### Keyboard

| Key | Where | Action |
| --- | --- | --- |
| `⌘/Ctrl + Z` | control | Undo |
| `⌘/Ctrl + Shift + Z` (or `Ctrl + Y`) | control | Redo |
| `B` | control | Toggle blackout |
| `F` | board | Toggle fullscreen |

---

## Data & privacy

All state lives client-side in `localStorage` under the `encounter-board:*` keys —
nothing leaves the machine. Use **Export .json** to move an encounter between machines,
and **Import .json** to load it back.

---

## Project structure

```
.
├── index.html     # the entire app (markup + CSS + JS inlined)
├── README.md      # this file
├── CLAUDE.md      # architecture + handoff notes for Claude Code / contributors
├── docs/
│   ├── REQUIREMENTS.md  # the confirmed spec
│   ├── DECISIONS.md     # design rationale
│   └── IDEAS.md         # backlog, proposed d10 effects, open items
├── LICENSE        # MIT (set the copyright holder)
├── package.json   # convenience scripts only — no dependencies
├── .gitignore
└── .nojekyll      # lets GitHub Pages serve the file as-is
```

## License

MIT — see [`LICENSE`](./LICENSE). Set the copyright holder line before publishing.
