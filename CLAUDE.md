# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file HTML5 Canvas incremental top-down 2D cabaret management game.

**File:** `cabaret.html` — all HTML, CSS, and JS in one file (~1100+ lines).

## Remote

GitHub: https://github.com/elamhut/mimosa_web

## Stack

- HTML5 Canvas 2D API, no frameworks, no build step
- `requestAnimationFrame` game loop with delta time capped at 100ms: `const dt = Math.min((ts - last) / 1000, 0.1)`
- DOM overlays absolutely positioned over canvas via `#wrap` (position: relative)
- Single file — never split into multiple files unless explicitly asked

## Architecture

### Canvas / DOM split
- Game world rendered on `<canvas id="c">` (800×600)
- UI overlays are DOM elements: `#modal` (hostess assignment), `#charm-popup` (charm choice), `#panel` (hostess status), `#earnings`, `#timer`, `#end-overlay`

### Game phases
`gamePhase`: `'playing'` → `'ending'` → `'done'`
- `playing`: full gameplay, guests spawn, timers run, extends allowed
- `ending`: triggered when 5-min timer hits 0 — no new spawns, no extends, finish remaining tables
- `done`: end overlay shown, input blocked

### Key constants
```js
const W = 800, H = 600;
const WALL = 40, SPEED = 150, R = 14, GUEST_R = 9, HOSTESS_R = 9;
const HOSTESS_SPEED = 80, SPAWN_INTERVAL = 20;
const PREP_DURATION = 7, BILL_DURATION = 2, CLEAN_DURATION = 4;
const SESSION_LENGTH = 300;
const HOSTESS_NAMES  = ['Yuki', 'Hana', 'Mika', 'Sora'];
const CHARM_TOPICS   = ['Joke', 'Business', 'Life', 'Compliment'];
const CHARM_OPTIONS  = [
  { label: 'Tell a Joke',       topic: 'Joke' },
  { label: 'Talk Business',     topic: 'Business' },
  { label: 'Talk about Life',   topic: 'Life' },
  { label: 'Compliment Client', topic: 'Compliment' },
];
```

### Obstacles / tables
Five tables plus bar, staff area, entrance zone. Tables carry all per-session state:
`occupied`, `mood`, `abandoned`, `billReady`, `dirty`, `guestTimer`, `extendFlash`,
`prefHostess`, `prefTopic`, `dangerTimer`, `charmCooldown`, `charmFlashTimer`, `charmFlashCorrect`

### Hostess state machine
`idle → walking → serving → returning → idle`
Each hostess: `{ name, color, x, y, homeX, homeY, status, target, hint, hintTimer, hintRollTimer }`

### Input model
All interactions go through `handleE()` (tap E) and `handleEHold()` (hold E).
`getContext()` computes what's available each frame — **always destructure all returned fields** when using them, or you'll get a ReferenceError that silently aborts the function.

### Charm system (popup)
- Press E near a served table (hostess `status === 'serving'`, `charmCooldown === 0`) → 4-option DOM popup
- Correct topic (`=== table.prefTopic`): +35 mood, +80¥, green ✓ flash
- Wrong topic: +8 mood, no earnings, yellow ✗ flash
- 8s cooldown after any attempt; `charmFlashTimer` drives the fading ✓/✗ above the table

### Hint system
Hostess shows a thought-bubble hint (`h.hint`) sporadically when player is within 70px of the table.
- Correct hostess or 50% chance → hint shows the real topic; otherwise a random wrong topic
- Two-timer system: `hintTimer` (visibility), `hintRollTimer` (roll interval)
- Lower mood → higher roll chance (`0.1 + (1 - mood/100) * 0.8`)

### Mood & danger
- Decay rate: no hostess 1.0/s, hostess present 0.7/s, wrong hostess 1.4/s
- mood ≤ 20 → 10s danger window (`dangerTimer`); charm above 20 cancels it
- Danger expires → angry departure (dirty table, no bill)

### Guest timers
- `guestTimer`: patience before leaving (no hostess) or session length (with hostess)
- Extend (playing phase only): right hostess 50% chance, wrong hostess 10% chance → +300¥, new timer
- Leave → `billReady = true`; player holds E 2s to collect bill

## Common pitfalls

- **`getContext()` destructuring**: always include every field you use in the destructured list inside `handleE()` / draw — missing one causes a silent ReferenceError that aborts the caller.
- **Phase gates**: most actions are allowed in both `playing` and `ending`; only `done` fully blocks input. Don't add extra `gamePhase === 'playing'` guards unless the feature is truly playing-only.
- **`checkAllCleared()`**: call this any time a table transitions out of `occupied` or `billReady` during the ending phase, or the end screen will never trigger.
- **`closeCharmPopup()` and `closeModal()`**: call both in `startEndPhase()` and `resetGame()` to avoid stale overlays.
