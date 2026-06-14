# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file HTML5 Canvas top-down 2D cabaret build-and-manage game. The player
builds a club during a pre-open phase (shop for furniture/hostesses, place them
on a grid), then runs a 5-minute night seating guests, assigning hostesses,
resolving timed table events (fetch chores), serving drinks, and running
pole-dance shows — across recurring days with a persistent economy.

**File:** `cabaret.html` — all HTML, CSS, and JS in one file (~3000 lines).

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
  and stage-assign), `#stage-prompt`,
  `#drink-menu` (drink type selection), `#panel` (live hostess roster + stamina),
  `#money`, `#earnings`, `#timer`, `#end-overlay`, `#day-summary`,
  `#pre-open-controls`, `#open-error`, `#shop-modal`, `#mgmt-modal`, `#toast`.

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
- `money` — persistent bank (starts $1300, shown as `$`). Spent in the shop / on
  hires; the night's `earnings` rolls into it at `showEndOverlay()`.
- `earnings` — the current night's tally (shown as `¥`), reset each day.
- `startNextDay()`: `dayNumber++`, charges each hostess's daily `commission`
  (day 2+); a hostess the player can't pay for leaves (reported via
  `#day-summary`). Rebuilds every obstacle through `createObstacle()` to wipe
  per-night state while keeping placement, resets hostesses/player/timers,
  refreshes shop candidates, returns to PRE_OPEN.
- Cheats: **`i`** during PRE_OPEN adds $100; **`-`** / **`=`** during OPEN
  subtract / add 30s to the session timer.

### Grid & furniture placement
- `CELL=32`, `GRID_COLS=25`, `GRID_ROWS=16`. `ROOM_W=800`, `ROOM_H=512`. A
  1-cell wall ring (`WALL_CELLS`) borders the placeable area.
- `obstacles` is **dynamic** (starts empty on day 1) — furniture is bought into
  `inventory`, then drag-placed in edit mode. `FURNITURE_TYPES`:
  `table` 2×2, `bar` 2×5, `stage` 3×3, `sofa` 1×1.
- `createObstacle(type, x, y)` builds a piece and seeds its per-type runtime
  state (table/stage/sofa each get different fields; bar has no runtime state —
  its three zones are computed spatially, see **Bar zones**).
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
const PREP_DURATION = 1.125, BILL_DURATION = 2, CLEAN_DURATION = 4; // CLEAN_DURATION = dirty-table clean
const CLEAN_EVENT_DURATION = 3;  // hold-E for the mid-session 'cleaning' event
const SESSION_LENGTH = 300;   // 5-minute night
const SESSION_DURATION = 45;  // fixed served-session block (first block + each extension)

const CELL = 32, HUD_HEIGHT = 84, HUD_BOTTOM_OFFSET = 72;
const GRID_COLS = 25, GRID_ROWS = 16, WALL_CELLS = 1;
const ROOM_W = 800, ROOM_H = 512;

// Hostess stats
const STAT_RANKS = ['F','D','C','B','A','S','SS','SSS'];
const RANK_MULT  = { F:0.6, D:0.7, C:1.0, B:1.1, A:1.25, S:1.4, SS:1.6, SSS:1.85 };
const STAMINA_MAX = 100, STAMINA_REGEN = 0.3, STAMINA_DRAIN = 10, STAMINA_LOCK = 20;
const EXTEND_BASE = 0.5, EXTEND_WRONG = 0.1, EXTEND_CAP = 0.8;

// Shop / roster
const ROSTER_MAX = 6, BAR_LIMIT = 1;

// Stages & sofas
const STAGE_GAP = 96, STAGE_MIN_STAM = 40, STAGE_PERFORM = 45;
const STAGE_COOLDOWN = 5, STAGE_DRAIN = 40, STAGE_MOOD = 0.5;
const SOFA_WAIT = 60, SOFA_PAY = 150, SOFA_DRINK_PAY = 100;
const SOFA_DRINK_BASE = 0.3, SOFA_DRINK_CAP = 0.6, SOFA_DRINK_INTERVAL = 15;

// Table events — three-phase deterministic system
const EVENT_TYPES = ['drink_refill','ashtray','menu','cleaning','ice','ladies_glass'];
const EVENT_EMOJI = { drink_refill:'🥂', ashtray:'🚬', menu:'📋', cleaning:'🧹',
                      ice:'🧊', ladies_glass:'🍷' };
const EVENT_WINDOW = 15;        // seconds before an unresolved event expires
const LADIES_GLASS_STAMINA = 25; // stamina restored to hostess on ladies glass delivery
const PHASE_FIRE_TIMES = [5, 20, 35];   // seconds elapsed when each phase event fires
const PHASE_WEIGHTS = [
  { menu:6, drink_refill:3, ashtray:0, cleaning:0, ice:0, ladies_glass:1 }, // arrival
  { menu:1, drink_refill:6, ashtray:3, cleaning:3, ice:3, ladies_glass:1 }, // comfort
  { menu:0, drink_refill:3, ashtray:6, cleaning:3, ice:6, ladies_glass:1 }, // decline
];

// Heartbeat
const HEARTBEAT_INTERVAL = 5;     // seconds between mood swings while a hostess is serving
const HEARTBEAT_STAGE_WEIGHT = 0.15;  // favorability bonus per performing stage
const HEARTBEAT_STAGE_CAP    = 0.45;  // total stage bonus cap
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
  `hireCost` = `max(200, round(300 × avgMult³ /50)×50)` where `avgMult = statSum/4`
  (so cost scales cubically with average rank: ~$200 all-F → ~$1900 all-SSS), and
  `commission` (~12% of hireCost/day, to nearest $10).
- Stats feed multipliers via `RANK_MULT`: Charm → extend chance + heartbeat
  swing favorability, Elegance → bill/sofa payouts, Allure → sofa drink-order
  chance. **Endurance** is the exception:
  it scales stamina drain via its own `ENDURANCE_DRAIN` table (F 2.5 → SSS 0.3),
  NOT `RANK_MULT` — `RANK_MULT[endurance]` is still used only in `statSumOf`
  (hire cost).
- **Stamina** (`STAMINA_MAX` 100; all drain via `drainStamina`, scaled by
  `ENDURANCE_DRAIN`):
  - Continuous while working (`updateStamina`/`updateStages`): serving a table
    `STAMINA_DRAIN_ATTEND` 0.25/s; performing a show `STAMINA_DRAIN_PERFORM` 1.0/s
    (only during the show, not stage cooldown). Walking/returning/idle: none.
  - Flat on top: `STAMINA_DRAIN` 10 when a session ends (normal/angry), `STAGE_DRAIN`
    40 when a show completes.
  - Regen `STAMINA_REGEN` 0.3/s (+3 per 10s) only while idle in the STAFF area.
  - Below `STAMINA_LOCK` (20) can't be assigned; a show needs `STAGE_MIN_STAM` (40).

### Hostess state machine
Two branches off `idle`, both returning home:
- Table: `idle → walking → serving → returning → idle`
- Stage: `idle → toStage → ready → performing → (stage COOLDOWN) → returning → idle`

Each hostess: `{ name, color, x, y, homeX, homeY, status, target, stageTarget,
stamina, stats, statSum, hireCost, commission }`.

### Shop / roster / management (PRE_OPEN only)
- `#shop-modal` has two tabs: **Furniture** (`SHOP_ITEMS`, `buyItem` → inventory;
  bar capped at `BAR_LIMIT`) and **Hire Hostess** (`shopCandidates`, regenerated
  per day by `refreshShopCandidates()`; `hireCandidate` respects `ROSTER_MAX`=6).
  On **day 1** the first candidate is forced to an F–D stat pool so its `hireCost`
  floors at the $200 minimum — a guaranteed affordable starter.
- Hire tab has a **Reroll Candidates** button (`rerollCandidates`): pays `rerollCost`
  (starts `REROLL_BASE` $50, +$50 each reroll, resets each day in `startNextDay`)
  to wipe all un-hired candidates for a fresh fully-random set; disabled if unaffordable.
- `#mgmt-modal` (`renderMgmt`/`fireHostess`): fire hostesses (no refund); blocked
  if it would drop the roster below 1.
- Only one PRE_OPEN modal open at a time — `openShop`/`openMgmt` close the other.

### Input model
- WASD moves the player (blocked while a modal/popup/drag/prep/drinkMenu is active
  or `done`).
- All world interactions go through `handleE()` (tap E). `handleE` is called only
  on `keydown` with `!e.repeat` — key-repeat while holding E does not re-fire it,
  preventing carry items from being auto-dropped after prep completes.
- `getContext()` computes what's available each frame and returns the frozen `NONE`
  object when any modal is open (including `drinkMenuOpen`), `gamePhase === 'done'`,
  or `dayPhase !== 'OPEN'`.
- `getContext()` fields: `nearEntrance, seatTarget, assignTarget, nearBar,
  drinkDropReady, deliverTarget, iceDeliver, ladiesGlassDeliver, billTarget,
  cleanTarget, stageTarget, sofaSeatTarget, sofaDeliver, barZone, barMenuReady,
  barTrashReady, menuDeliver, ashtrayPickup, ashtrayDeliver, cleaningTarget`.
  **Always destructure every field you use** — a missing one is a ReferenceError
  that silently aborts the caller (`handleE`/`draw`). The prompt chain in `draw()`
  mirrors `handleE()`'s resolution order so the on-screen prompt always names the
  action E will perform.
- Hold-E actions (bar prep, collect bill, clean) are driven by `keys['e']` inside
  per-system update functions, not by `handleE`.

### Bar zones (`barZoneAt`)
The 2×5 bar is split into three vertical zones; only the zone the player is
adjacent to responds, and only when its action is currently available.
`barZoneAt(playerY, bar)` clamps Y into the bar and bands it: top cell = `menu`
(📋), middle 3 cells = `drink` (🥂), bottom cell = `trash` (🚬). Permanent emoji
labels are drawn per-zone in `drawBar`. `getContext` derives:
- `barMenuReady` — in the menu zone, tap E toggles `hasMenu`: pick up when a
  `menu` event is active somewhere and the one "other item" slot is free
  (`!hasAshtray`), or **drop** a carried menu back at any time (so it can't get
  stuck if the event expires while carrying).
- `nearBar` — in the drink zone, not carrying any drink item, not prepLocked →
  tap E opens the `#drink-menu` selection popup (Guest Drink / Ice / Ladies Glass).
  Prep is **always available** here — no event or sofa order required.
- `drinkDropReady` — in the drink zone while carrying any drink-type item
  (`hasTray || hasIce || hasLadiesGlass`) → tap E drops the item immediately.
- `barTrashReady` — in the trash zone carrying a **dirty** ashtray
  (`hasAshtray && !ashtrayClean`) → tap E empties it (sets `ashtrayClean`).

### Player carry items
**Drink-type items** (mutually exclusive — only one at a time):
- `hasTray` — guest drink tray (🥂), for `drink_refill` events and sofa orders
- `hasIce` — ice (🧊), for `ice` events
- `hasLadiesGlass` — ladies glass (🍷), for `ladies_glass` events

**Non-drink items** (one allowed alongside a drink item; menu/ashtray mutually exclusive):
- `hasMenu` — menu (📋), for `menu` events
- `hasAshtray` + `ashtrayClean` + `ashtrayTable` — dirty (🚬) or clean (✨) ashtray

**Drink prep flow** (two-step E interaction):
1. E tap at drink zone (no drink carried) → `#drink-menu` popup opens
2. Click option → `prepType` set + `drinkTypeChosen = true`, menu closes — nothing starts yet
3. E tap at drink zone again (`drinkTypeChosen` true) → `prepLocked = true`, bar starts filling
4. Hold E for `PREP_DURATION` (1.125s) → produces the item (`hasTray`/`hasIce`/`hasLadiesGlass`)
5. After completion, E is still `!e.repeat`-guarded — player must release before any follow-up

All drink carries and `drinkTypeChosen` reset in `startNextDay`.

### Table events — three-phase deterministic system (`updatePhaseEvents`)
Each 45-second served session is divided into three phases. Exactly one event
fires per phase at a fixed elapsed time:
- **Arrival** (fires at 5s): mostly `menu`, occasional `drink_refill`, rare `ladies_glass`
- **Comfort** (fires at 20s): mix of `drink_refill`, `ashtray`, `cleaning`, `ice`, rare `ladies_glass`
- **Decline** (fires at 35s): skews `ashtray` and `ice`, plus `drink_refill`/`cleaning`, rare `ladies_glass`

Per-table state tracks this: `sessionElapsed` counts up from 0 while a hostess
is actively serving; `firedPhases[3]` (boolean array) ensures each phase fires
exactly once. Both reset when the hostess arrives and when a guest extends.

Event is set as `table.event = { type, timer: EVENT_WINDOW, maxTimer: EVENT_WINDOW }`.
The 15-second window counts down in `updatePhaseEvents`; if unresolved at 0:
`jumpBandDown(mood, 1)` + −5 hostess stamina + `clearTableEvent`. Only one event
active per table at a time — if an event is already active when a phase fires,
that phase is skipped.

**The session timer does NOT pause during events.** Events continue to fire and
tick through the `ending` phase (gated only on `gamePhase === 'done'`).

**Physical events** — resolved at/around the table. Each pays via `rewardTable`
(`jumpBandUp(mood, 1)`, +5 stamina, green ✓ flash) plus earnings:
- `drink_refill` 🥂 — prep a Guest Drink tray at the drink zone, deliver to the
  table (`deliverTarget`). +150¥.
- `ashtray` 🚬 — **two-leg round trip**: tap E at the table to pick up dirty
  (`ashtrayPickup`; player icon → 🚬) → empty at trash zone (`barTrashReady`;
  player icon → ✨, table icon → ✨) → return to **same** table (`ashtrayDeliver`).
  Resolves on return for +80¥. `dropAshtrayIfFor` drops the carry if the event
  clears mid-fetch.
- `menu` 📋 — pick up at the menu zone, deliver to the table (`menuDeliver`). +80¥.
- `cleaning` 🧹 — stand at the occupied table and **hold E for 3s**
  (`cleaningTarget`). +80¥. Release/walk away cancels.
- `ice` 🧊 — prep ice at the bar drink zone, carry to the event table
  (`iceDeliver`), tap E. Reward: `jumpBandUp(mood, 1)` + +5 stamina + +80¥ + green
  ✓ flash. Wrong-table delivery: nothing (item kept).
- `ladies_glass` 🍷 — prep ladies glass at the bar, carry to the event table
  (`ladiesGlassDeliver`), tap E. This is a free drink for the hostess: **no
  earnings**; restores `LADIES_GLASS_STAMINA` (25) stamina to the serving hostess
  (clamped to `STAMINA_MAX`); `jumpBandUp(mood, 1)` + green ✓ flash. Wrong-table
  delivery: nothing (item kept).

### Heartbeat system (`updateHeartbeats`, `fireHeartbeat`)
While a hostess is actively serving (status `'serving'`) and no event is active,
the table rolls a mood swing every `HEARTBEAT_INTERVAL` (5s). The timer starts
when the hostess arrives — **no immediate heartbeat on arrival**. It pauses (timer
reset to null) whenever the per-table `guarded` condition holds (`!occupied ||
billReady || dirty || abandoned || event` or no serving hostess) and restarts
fresh at 5s when the guard releases (e.g. after `clearTableEvent`).
`updateHeartbeats` has **no phase guard** — the per-table guards are the sole
gate, so it runs naturally through `playing` and `ending` and idles in `done`
(all tables resolved). Do NOT re-add a `playing`-only guard.

Direction is favorability-weighted: `favorability = RANK_MULT[charm]*0.7 +
stamina/100*0.3 + stageBonus` (stage bonus = `HEARTBEAT_STAGE_WEIGHT` per
performing stage, capped at `HEARTBEAT_STAGE_CAP`); positive if
`rand < favorability/2 + 0.05`. Magnitude is a random pull from a band whose width
widens with the hostess's stat variance (balanced ≈5–10, spiky wider). A negative
swing that lands at mood 0 calls `failTable` inline. The ↑/↓ arrow is armed
directly here and also by `updateMoodFlash` on any band crossing.

### Table visuals
A served table reads top-to-bottom: the **guest mood face** sits in the table's
centre, always visible (`drawMoodEmoji`). The serving hostess is **not** drawn at
the table — the hostess draw loop skips `status === 'serving'` and
`drawTableServer` prints her name (in her colour) just **below** the square
instead; an active event replaces that name with its `EVENT_EMOJI`. There is no
"OCCUPIED" text label any more (only `DIRTY`/`ABANDONED` tables keep a centre
label). Whenever the centre mood face **changes band** (swing, event, stage boost)
a green ↑ / red ↓ flashes to the **right** of the table for 2s (`drawSwingArrow`,
armed by `fireHeartbeat`/`updateMoodFlash`). The bill icon sits above-right when
`billReady`.

### Mood
- Mood is a 0–100 value kept internally; only the emoji **band** is shown.
  `moodBand`/`BAND_MIDDLES` split it into five bands (😡 ≤20, 😟 ≤40, 😐 ≤60,
  🙂 ≤80, 😄 else). `jumpBandUp`/`jumpBandDown` move mood to a band's fixed middle
  (10/30/50/70/90); overshooting the top snaps to 100, the bottom to 0.
- **There is no continuous mood decay.** Mood changes only at discrete moments:
  heartbeat swings (`fireHeartbeat`), event rewards (`rewardTable`, band up) and
  event expiry (band down), the preferred-hostess arrival bump, and the initial
  seating value (the guest's `queueMood`).
- **Mood failure** (`failTable`, the only failure path): when mood reaches 0 the
  guest leaves immediately — the table goes `dirty` (no bill) and the serving
  hostess is released with a stamina drain. Applied inline by `fireHeartbeat` and
  re-checked each frame as a safety net by `updateMood`, in both `playing` and
  `ending`.
- A `billReady` table is excluded from heartbeats and phase events (both guard on
  it), so its mood naturally stops moving once the check is requested.
- **Display**: the mood face is drawn in the **centre** of the table
  (`moodEmoji`/`drawMoodEmoji`), always visible for a served table (occupied or
  `billReady`). `moodFlashTimer` resurfaces the face for 3s after any discrete
  change. The ↑/↓ band-change arrow is described under **Table visuals**.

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
- `guestTimer`: patience before leaving with no hostess assigned (random 25–40s),
  or session countdown once served (`SESSION_DURATION` = 45s fixed).
- The session timer runs continuously — **events do not pause it**.
- Extend (playing only): chance = `min(EXTEND_CAP, base × moodMult × RANK_MULT[charm])`,
  base `EXTEND_BASE` (right hostess) / `EXTEND_WRONG` (wrong); `moodMult` by tier
  (mood ≤20 → 0 = auto-leave, ≤50 → 0.5, ≤80 → 1.0, else 1.3), capped at 80% →
  +300¥, new 45s block. Extension also resets `sessionElapsed` and `firedPhases`
  so the new block runs its own three phase-events.
- Session end → `billReady = true`; hold E 2s to collect the bill
  (`500 × elegance × mood/100`), leaving the table `dirty`. Hold E 4s to clean.

### Drinks (sofas, and the `drink_refill` event)
- Table drinks are handled by the `drink_refill` table event: Guest Drink tray
  prep at the bar's **drink zone** feeds both that event and sofas.
- Sofas: a seated sofa client rolls drink orders during a show (`drinkPending`,
  Allure-scaled); same bar→deliver flow pays `SOFA_DRINK_PAY × elegance`.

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
  must call `closeModal()`, `closeStagePrompt()`, `closeDrinkMenu()` (and
  `startNextDay` also `closeShop()`/`closeMgmt()`) to avoid stale popups.
- **`createObstacle` per-type state**: only `table`/`stage`/`sofa` get runtime
  fields; guard by `o.type` before touching them. Tables carry the event/phase
  fields (`event`, `sessionElapsed`, `firedPhases`, `eventFlash*`) — add new
  per-night table fields here so they reset.
- **Phase events run in both phases**: `updatePhaseEvents` is gated on
  `gamePhase === 'done'` only — events fire and expire normally during `ending`.
  Do NOT add a `playing`-only guard to this system.
- **A modal-blocking flag pairs everywhere**: any popup/modal flag (`modalTable`,
  `modalStage`, `stagePromptStage`, `drinkMenuOpen`) must appear in the
  `getContext`/`handleE` gates, the movement gate, and the Escape handler, or
  input leaks while the popup is open.
