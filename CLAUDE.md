# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file HTML5 Canvas top-down 2D cabaret build-and-manage game. The player
builds a club during a pre-open phase (shop for furniture/hostesses, place them
on a grid), then runs a 5-minute night seating guests, assigning hostesses,
charming clients, serving drinks, and running pole-dance shows — across
recurring days with a persistent economy.

**File:** `cabaret.html` — all HTML, CSS, and JS in one file (~2400 lines).

## Remote

GitHub: https://github.com/elamhut/mimosa_web

## Stack

- HTML5 Canvas 2D API, no frameworks, no build step, no dependencies
- `requestAnimationFrame` game loop with delta time capped at 100ms: `const dt = Math.min((ts - last) / 1000, 0.1)`
- DOM overlays absolutely positioned over the canvas via `#wrap` (position: relative)
- Single file — never split into multiple files unless explicitly asked
- No `node`/build available locally; you cannot syntax-check by running it — read carefully instead

## Architecture

### Canvas / DOM split
- Game world rendered on `<canvas id="c">` (800×600). The top `ROOM_H` (512px) is
  the play area; the bottom strip is reserved for HUD/inventory.
- UI overlays are DOM elements: `#modal` (hostess picker, shared by table-assign
  and stage-assign), `#charm-popup`, `#stage-prompt`, `#panel` (live hostess
  roster + stamina), `#money`, `#earnings`, `#timer`, `#end-overlay`,
  `#day-summary`, `#pre-open-controls`, `#open-error`, `#shop-modal`,
  `#mgmt-modal`, `#toast`.

### Two-layer phase model
The game runs **two orthogonal phase variables** — always check both:

`dayPhase`: `'PRE_OPEN'` → `'OPEN'`
- `PRE_OPEN`: club is closed. Shop / inventory edit / hostess management /
  furniture placement. No guests, timers, or gameplay. `#pre-open-controls`
  visible. `openCabaret()` validates (≥1 table, a bar, ≥1 hostess) then flips to OPEN.
- `OPEN`: the night runs. All gameplay systems tick (see `update()` — most
  systems are gated behind `dayPhase === 'OPEN'`).

`gamePhase`: `'playing'` → `'ending'` → `'done'` (only meaningful while OPEN)
- `playing`: full gameplay, guests spawn, timers run, extends allowed
- `ending`: triggered when the 5-min timer hits 0 — no new spawns, no extends, finish remaining tables
- `done`: end overlay shown, input blocked → `startNextDay()` resets per-night state and returns to `PRE_OPEN`

### Economy & day loop
- `money` — persistent bank (starts $1000, shown as `$`). Spent in the shop / on
  hires; the night's `earnings` rolls into it at `showEndOverlay()`.
- `earnings` — the current night's tally (shown as `¥`), reset each day.
- `startNextDay()`: `dayNumber++`, charges each hostess's daily `commission`
  (day 2+); a hostess the player can't pay for leaves (reported via
  `#day-summary`). Rebuilds every obstacle through `createObstacle()` to wipe
  per-night state while keeping placement, resets hostesses/player/timers,
  refreshes shop candidates, returns to PRE_OPEN.
- Cheat: pressing **`i`** during PRE_OPEN adds $100.

### Grid & furniture placement
- `CELL=32`, `GRID_COLS=25`, `GRID_ROWS=16`. `ROOM_W=800`, `ROOM_H=512`. A
  1-cell wall ring (`WALL_CELLS`) borders the placeable area.
- `obstacles` is **dynamic** (starts empty on day 1) — furniture is bought into
  `inventory`, then drag-placed in edit mode. `FURNITURE_TYPES`:
  `table` 2×2, `bar` 2×4, `stage` 3×3, `sofa` 1×1.
- `createObstacle(type, x, y)` builds a piece and seeds its per-type runtime
  state (table/stage/sofa each get different fields; bar has none).
- `isValidPlacement()` enforces: inside wall ring, no overlap, clears the STAFF
  zone; stages need `STAGE_GAP` (96px) clearance from other stages; sofas must
  sit within `STAGE_GAP` of some stage.
- Drag/drop (`mousedown`/`mousemove`/`mouseup`) only active in `editMode` during
  PRE_OPEN: drag from the inventory bar to place, or drag a placed piece back
  onto the bar to return it. `dragState` holds the in-flight drag.

### Key constants
```js
const W = 800, H = 600;
const WALL = 32, SPEED = 150, R = 14, GUEST_R = 9, HOSTESS_R = 9;
const HOSTESS_SPEED = 80, SPAWN_INTERVAL = 20;
const PREP_DURATION = 4.5, BILL_DURATION = 2, CLEAN_DURATION = 4;
const SESSION_LENGTH = 300; // 5 minutes
const CHARM_TOPICS = ['Joke', 'Business', 'Life', 'Compliment'];

const CELL = 32, HUD_HEIGHT = 84, HUD_BOTTOM_OFFSET = 72;
const GRID_COLS = 25, GRID_ROWS = 16, WALL_CELLS = 1;
const ROOM_W = 800, ROOM_H = 512;

// Hostess stats
const STAT_RANKS = ['F','D','C','B','A','S','SS','SSS'];
const RANK_MULT  = { F:0.6, D:0.7, C:1.0, B:1.1, A:1.25, S:1.4, SS:1.6, SSS:1.85 };
const STAMINA_MAX = 100, STAMINA_REGEN = 0.5, STAMINA_DRAIN = 10, STAMINA_LOCK = 20;
const EXTEND_BASE = 0.5, EXTEND_WRONG = 0.1, EXTEND_CAP = 0.8;
const DRINK_BASE = 0.5, DRINK_CAP = 0.75;

// Shop / roster
const ROSTER_MAX = 6, BAR_LIMIT = 1;

// Stages & sofas
const STAGE_GAP = 96, STAGE_MIN_STAM = 40, STAGE_PERFORM = 45;
const STAGE_COOLDOWN = 5, STAGE_DRAIN = 40, STAGE_MOOD = 0.5;
const SOFA_WAIT = 60, SOFA_PAY = 150, SOFA_DRINK_PAY = 100;
const SOFA_DRINK_BASE = 0.3, SOFA_DRINK_CAP = 0.6, SOFA_DRINK_INTERVAL = 15;
```

### Zones (fixed)
`zones` holds the two non-movable areas: `STAFF` (bottom-right, where hostesses
idle/regen and `staffHomeFor(i)` lays out a 3×2 home grid) and `ENTRANCE` (a
3-wide doorway in the top wall where the guest queue forms). `zones[1]` is the
entrance.

### Hostesses (stats, ranks, stamina)
- `makeHostess(name, color, x, y, pool)` rolls four stats —
  `charm, elegance, endurance, allure` — each a rank from `STAT_RANKS`
  (optionally capped by `pool`; day-1 Yuki is capped to B–A). Derives `statSum`,
  `hireCost` (~`300 × statSum`), and `commission` (~12% of hireCost/day).
- Stats feed multipliers via `RANK_MULT`: Charm → extend chance, Elegance →
  bill/sofa payouts, Endurance → less stamina drain (`drainStamina`), Allure →
  drink-order chance.
- **Stamina**: `STAMINA_MAX` 100; regenerates only while idle in the STAFF area;
  drains on serving a finished session and (heavily) on completing a show. Below
  `STAMINA_LOCK` (20) a hostess can't be assigned (greyed out in the picker).

### Hostess state machine
Two branches off `idle`, both returning home:
- Table: `idle → walking → serving → returning → idle`
- Stage: `idle → toStage → ready → performing → (stage COOLDOWN) → returning → idle`

Each hostess: `{ name, color, x, y, homeX, homeY, status, target, stageTarget,
hint, hintTimer, hintRollTimer, stamina, stats, statSum, hireCost, commission }`.

### Shop / roster / management (PRE_OPEN only)
- `#shop-modal` has two tabs: **Furniture** (`SHOP_ITEMS`, `buyItem` → inventory;
  bar capped at `BAR_LIMIT`) and **Hire Hostess** (`shopCandidates`, regenerated
  per day by `refreshShopCandidates()`; `hireCandidate` respects `ROSTER_MAX`=6).
- `#mgmt-modal` (`renderMgmt`/`fireHostess`): fire hostesses (no refund); blocked
  if it would drop the roster below 1.
- Only one PRE_OPEN modal open at a time — `openShop`/`openMgmt` close the other.

### Input model
- WASD moves the player (blocked while a modal/popup/drag/prep is active or `done`).
- All world interactions go through `handleE()` (tap E). `getContext()` computes
  what's available each frame and returns the frozen `NONE` object when any modal
  is open, `gamePhase === 'done'`, or `dayPhase !== 'OPEN'`.
- `getContext()` fields: `nearEntrance, seatTarget, assignTarget, charmTarget,
  nearBar, deliverTarget, billTarget, cleanTarget, stageTarget, sofaSeatTarget,
  sofaDeliver`. **Always destructure every field you use** — a missing one is a
  ReferenceError that silently aborts the caller (`handleE`/`draw`).
- Hold-E actions (bar prep, collect bill, clean) are driven by `keys['e']` inside
  per-system update functions, not by `handleE`.

### Charm system (popup)
- Tap E near a served table (a hostess `status === 'serving'` on it,
  `charmCooldown === 0`) → 4-option `#charm-popup`.
- Correct topic (`=== table.prefTopic`): +25 mood, +80¥, green ✓ flash.
- Wrong topic: +5 mood, no earnings, yellow ✗ flash.
- 20s cooldown after any attempt; `charmFlashTimer` drives the fading ✓/✗.
- Charm that lifts mood above 20 cancels an active danger window.

### Hint system
A serving hostess shows a thought-bubble hint (`h.hint`) sporadically when the
player is within 70px of her table.
- Hint topic set on arrival: real `prefTopic` if she's the preferred hostess or a
  50% roll; otherwise a random wrong topic.
- Two timers: `hintTimer` (visibility) + `hintRollTimer` (roll interval). Lower
  mood → higher show chance (`0.1 + (1 - mood/100) * 0.8`).

### Mood & danger
- Decay rate: no hostess 1.0/s, hostess present 0.7/s, wrong hostess 1.4/s.
- mood ≤ 20 → 15s danger window (`dangerTimer`); decay halts during it; charm
  above 20 cancels it. Expiry → angry departure (dirty table, no bill).
- mood hitting 0 outside danger → `abandoned` (playing) or `billReady` (ending).
- **Swings** (`updateSwings`/`applySwing`): a served table (occupied, assigned
  hostess, not bill/abandoned/dirty) swings its mood every `swingTimer` 8–14s.
  Direction is weighted by `favorability = charm_mult*0.7 + stamina/100*0.3`
  (positive if `rand < favorability/2 + 0.05`); magnitude is a random 5–12, mood
  clamped 0–100, and each swing trips the 3s emoji flash.
- **Display**: mood is shown as an emoji face above the table (`moodEmoji`/
  `drawMoodEmoji`), not a bar. The 0-100 value is kept internally; only the
  glyph changes (😡 ≤20, 😟 ≤40, 😐 ≤60, 🙂 ≤80, 😄 else). The emoji is shown
  only when mood ≤ 30, within 3s of a discrete mood change (`moodFlashTimer`,
  driven by `updateMoodFlash`), the player is in charm range (<30px), or danger
  is active — in danger the angry face is pinned and `drawDangerBorder` adds a
  pulsing red outline.

### Entrance queue (queue mood)
- Each queued guest carries its own `queueMood` (spawns random `QUEUE_MOOD_MIN..MAX`
  = 50–80) and `waitTime`, independent of any table.
- `updateQueue` (playing only): after a `QUEUE_GRACE` (15s) grace period, queue
  mood falls `QUEUE_DECAY`/s (0.5); at/below `QUEUE_LEAVE` (20) the guest gives up
  and is spliced from the queue (no penalty). Grabbing a guest removes them from
  `queue`, so their mood freezes.
- On seating, the table's starting `mood` is set to the guest's `queueMood` (not a
  flat 100); all normal table-mood mechanics take over from there.
- Each queued guest shows its `moodEmoji(queueMood)` face above it (always visible)
  for triage.

### Guest timers & extends
- `guestTimer`: patience before leaving with no hostess, or session length once served.
- Extend (playing only): chance = `min(EXTEND_CAP, base × moodMult × RANK_MULT[charm])`,
  base `EXTEND_BASE` (right hostess) / `EXTEND_WRONG` (wrong); `moodMult` by tier
  (mood ≤20 → 0 = auto-leave, ≤50 → 0.5, ≤80 → 1.0, else 1.3), capped at 80% →
  +300¥, new timer.
- Session end → `billReady = true`; hold E 2s to collect the bill
  (`500 × elegance × mood/100`), leaving the table `dirty`. Hold E 4s to clean.

### Drinks (tables and sofas)
- Tables: `updateDrinkOrder` periodically flags one occupied table
  (`drinkOrderTable`, Allure-scaled chance). Hold E at the bar to make a tray
  (`hasTray`), tap E at the table to deliver (+30 mood, +200¥).
- Sofas: a seated sofa client rolls drink orders during a show (`drinkPending`);
  same bar→deliver flow pays `SOFA_DRINK_PAY × elegance`.

### Stages & sofas
- `assignHostessToStage` → hostess walks (`toStage`) and waits (`ready`);
  `#stage-prompt` lets the player Start Show. A show runs `STAGE_PERFORM`s
  (`PERFORMING`), then `COOLDOWN`, draining `STAGE_DRAIN` stamina.
- Performing stages passively lift seated table moods (`STAGE_MOOD`, stacking).
- Sofas must be seated by escorting a guest (`sofaSeatTarget`); each links to its
  `nearestStage`. If a show starts before `SOFA_WAIT` expires the client locks in
  and pays `SOFA_PAY × elegance` at show end; otherwise they leave unpaid.

## Common pitfalls

- **`getContext()` destructuring**: include every field you use in the destructure
  inside `handleE()` / `draw()` — a missing one causes a silent ReferenceError
  that aborts the caller.
- **Two phases, not one**: gameplay requires `dayPhase === 'OPEN'`. `getContext()`
  returns `NONE` otherwise, and most of `update()` is gated on it. Don't add stray
  `gamePhase === 'playing'` guards unless the feature is truly playing-only — most
  actions are valid in both `playing` and `ending`; only `done` fully blocks input.
- **`checkAllCleared()`**: call it any time a table leaves `occupied`/`billReady`
  during the ending phase, or the end screen never triggers.
- **Reset both per-night and per-day state**: `startNextDay()` (not a `resetGame`)
  rebuilds `obstacles` via `createObstacle` to clear runtime state while keeping
  placement; if you add new per-night fields, add them in `createObstacle` so they
  reset correctly.
- **Close every overlay on transitions**: `startEndPhase()` and `startNextDay()`
  must call `closeModal()`, `closeCharmPopup()`, `closeStagePrompt()` (and
  `startNextDay` also `closeShop()`/`closeMgmt()`) to avoid stale popups.
- **`createObstacle` per-type state**: only `table`/`stage`/`sofa` get runtime
  fields; guard by `o.type` before touching them.
