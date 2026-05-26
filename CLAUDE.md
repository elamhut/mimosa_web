# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file HTML5 Canvas top-down 2D cabaret build-and-manage game. The player
builds a club during a pre-open phase (shop for furniture/hostesses, place them
on a grid), then runs a 5-minute night seating guests, assigning hostesses,
resolving table events (fetch chores and conversation topic-picks), serving
drinks, and running pole-dance shows — across recurring days with a persistent
economy.

**File:** `cabaret.html` — all HTML, CSS, and JS in one file (~2850 lines).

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
  and stage-assign), `#convo-popup` (conversation topic-pick), `#stage-prompt`,
  `#panel` (live hostess roster + stamina), `#money`, `#earnings`, `#timer`,
  `#end-overlay`, `#day-summary`, `#pre-open-controls`, `#open-error`,
  `#shop-modal`, `#mgmt-modal`, `#toast`.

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
- Cheat: pressing **`i`** during PRE_OPEN adds $100.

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
const PREP_DURATION = 4.5, BILL_DURATION = 2, CLEAN_DURATION = 4; // CLEAN_DURATION = dirty-table clean
const CLEAN_EVENT_DURATION = 3;  // hold-E for the mid-session 'cleaning' event
const SESSION_LENGTH = 300; // 5 minutes

const CELL = 32, HUD_HEIGHT = 84, HUD_BOTTOM_OFFSET = 72;
const GRID_COLS = 25, GRID_ROWS = 16, WALL_CELLS = 1;
const ROOM_W = 800, ROOM_H = 512;

// Hostess stats
const STAT_RANKS = ['F','D','C','B','A','S','SS','SSS'];
const RANK_MULT  = { F:0.6, D:0.7, C:1.0, B:1.1, A:1.25, S:1.4, SS:1.6, SSS:1.85 };
const STAMINA_MAX = 100, STAMINA_REGEN = 0.5, STAMINA_DRAIN = 10, STAMINA_LOCK = 20;
const EXTEND_BASE = 0.5, EXTEND_WRONG = 0.1, EXTEND_CAP = 0.8;

// Shop / roster
const ROSTER_MAX = 6, BAR_LIMIT = 1;

// Stages & sofas
const STAGE_GAP = 96, STAGE_MIN_STAM = 40, STAGE_PERFORM = 45;
const STAGE_COOLDOWN = 5, STAGE_DRAIN = 40, STAGE_MOOD = 0.5;
const SOFA_WAIT = 60, SOFA_PAY = 150, SOFA_DRINK_PAY = 100;
const SOFA_DRINK_BASE = 0.3, SOFA_DRINK_CAP = 0.6, SOFA_DRINK_INTERVAL = 15;

// Table events (fire on occupied, hostess-attended tables)
const EVENT_TYPES    = ['drink_refill','ashtray','menu','cleaning','stuck','bored','opportunity']; // 7 types
const EVENT_DURATION = { drink_refill:30, ashtray:25, menu:30, cleaning:25, stuck:20, bored:15, opportunity:20 };
const EVENT_EMOJI    = { drink_refill:'🥂', ashtray:'🚬', menu:'📋', cleaning:'🧹', stuck:'😰', bored:'🥱', opportunity:'🤩' };
const EVENT_COOLDOWN_MIN = 25, EVENT_COOLDOWN_MAX = 40;   // s between events
const EVENT_EXPIRE_MOOD  = 15, EVENT_EXPIRE_STAM  = 5;    // penalty when an event times out

// Conversation topics (table.prefTopic stores a topic id)
const TOPICS = [ {id:'humor',emoji:'😂'}, {id:'work',emoji:'💼'}, {id:'sports',emoji:'⚽'},
                 {id:'life',emoji:'💭'}, {id:'romance',emoji:'❤️'} ];
const HINT_ACCURACY = { F:0.30, D:0.30, C:0.50, B:0.65, A:0.65, S:0.85, SS:0.85, SSS:0.85 };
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
- Stats feed multipliers via `RANK_MULT`: Charm → extend chance + mood-swing
  favorability (and via `HINT_ACCURACY` → conversation-hint accuracy), Elegance →
  bill/sofa payouts, Allure → sofa drink-order chance. **Endurance** is the exception:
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
- WASD moves the player (blocked while a modal/popup/drag/prep is active or `done`).
- All world interactions go through `handleE()` (tap E). `getContext()` computes
  what's available each frame and returns the frozen `NONE` object when any modal
  is open, `gamePhase === 'done'`, or `dayPhase !== 'OPEN'`.
- `getContext()` fields: `nearEntrance, seatTarget, assignTarget, nearBar,
  deliverTarget, billTarget, cleanTarget, stageTarget, sofaSeatTarget,
  sofaDeliver, barZone, barMenuReady, barTrashReady, menuDeliver, ashtrayPickup,
  ashtrayDeliver, cleaningTarget, convoTarget`. **Always destructure every field you use** — a missing one is a
  ReferenceError that silently aborts the caller (`handleE`/`draw`). The prompt
  chain in `draw()` mirrors `handleE()`'s resolution order so the on-screen
  prompt always names the action E will perform.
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
- `nearBar` — in the drink zone with a drink reason (a sofa order or a
  `drink_refill` event) and not already carrying a tray → the hold-E prep
  mechanic (`updateBarPrep`, `PREP_DURATION`) makes a tray.
- `barTrashReady` — in the trash zone carrying a **dirty** ashtray
  (`hasAshtray && !ashtrayClean`) → tap E empties it (sets `ashtrayClean`).

### Player carry items
Three independent carry flags drive the physical fetch events: `hasTray`
(drink), `hasMenu`, `hasAshtray` (+ `ashtrayClean` and `ashtrayTable` — the table
the ashtray must return to). A tray may coexist with **one** of menu/ashtray (menu
and ashtray are mutually exclusive). Each carried item draws its own emoji above
the player (🥂 tray / 📋 menu / 🚬 ashtray — same 🚬 whether dirty or clean). All
reset in `startNextDay`.

### Table events (`updateEvents`, `fireEvent`)
An occupied, hostess-attended table (not bill/dirty/abandoned) runs a
25–40s `eventCooldown`; on expiry it rolls one random `EVENT_TYPES` event onto
`table.event = { type, timer, maxTimer, resolved }`. One event per table; events
fire only in `gamePhase === 'playing'`. An unresolved event whose `timer` hits 0
costs `EVENT_EXPIRE_MOOD`/`EVENT_EXPIRE_STAM`, then clears and re-arms. Resolving
clears the event via `clearTableEvent`. `updateEvents` auto-clears events on
tables that left the served state; `startEndPhase` clears all events. The active
event's `EVENT_EMOJI[type]` is drawn **below** the table by `drawTableServer`,
where it replaces the serving hostess's name (see **Table visuals**).

**Physical events** — resolved at/around the table. Each pays via `rewardTable`
(+20 mood, +5 stamina, green ✓ flash) plus earnings:
- `drink_refill` 🥂 — prep a tray at the drink zone, deliver to the table
  (`deliverTarget`). +150¥.
- `ashtray` 🚬 — a **two-leg round trip**: tap E at the table to pick up the dirty
  ashtray (`ashtrayPickup`; the event stays active, still showing 🚬) → empty it
  at the trash zone (`barTrashReady`, sets `ashtrayClean`, no reward yet) → return
  it to the **same** table (`ashtrayDeliver`, only when `o === ashtrayTable`).
  Resolves on the return for +80¥. If the event expires/clears mid-fetch,
  `dropAshtrayIfFor` auto-drops the carry.
- `menu` 📋 — pick up at the menu zone, deliver to the table (`menuDeliver`). +80¥.
- `cleaning` 🧹 — a **mid-session** tidy: stand at the occupied table and **hold E
  for `CLEAN_EVENT_DURATION` (3s)** (`cleaningTarget`). +80¥. Release/walk away
  cancels (event stays active). This is the **hold while the guest is seated** —
  distinct from the dirty-table clean (`cleanTarget`, hold E 4s, after departure).
  Both run through `updateBillAndClean`'s `keys['e']` else-if chain (bill > clean >
  cleaning, mutually exclusive); cleaning needs no `handleE` branch since a
  cleaning-event table matches none of handleE's tap actions.
- Delivering a menu / ashtray to a non-matching table does nothing (item kept).

**Conversation events** (`stuck`, `bored`, `opportunity`) — `CONVO_EVENTS`. Tap E
at the table (`convoTarget`) → `#convo-popup` with 3 topic buttons (correct
`table.prefTopic` + 2 random wrong, shuffled). The popup is positioned **beside**
the table (left, or flipped right if no room) so it never overlaps it. While open,
`convoTable` freezes that table's mood/swings/event timer and blocks world input;
the below-table glyph becomes the hostess's hint topic and the **centre** mood
face becomes the client's **state** face (`drawClientState`, `STATE_EMOJI` by mood
band, distinct from the normal mood faces). `resolveConvo`:
- correct = picked == `prefTopic`; goodAff = picked ∈ `STATE_AFFINITY[moodState]`.
- tier: both → **great**, exactly one → **good**, neither → **bad**.
- `applyConvoOutcome`: standard great +35/+8/+120¥ (green ✓), good +20/+4/+60¥
  (yellow ✓), bad −8/−3/0 (red ✗). `bored` doubles bad mood (−16).
  `opportunity` is all-upside: great +50/+10/+200¥, good +20/+4/+60¥, bad
  +5/0/+20¥ (no penalty). Flash via `flashTable` (`eventFlashColor`/`Symbol`).
- Hint accuracy: preferred hostess always correct; else `HINT_ACCURACY[charm]`
  chance of pointing at the correct topic (otherwise a shown wrong one).
- Ignoring a conversation event still triggers the normal expiry penalty.

### Table visuals
A served table reads top-to-bottom: the **guest mood face** sits in the table's
centre, always visible (`drawMoodEmoji`; danger pins 😡, the convo popup swaps in
the state face). The serving hostess is **not** drawn at the table — the hostess
draw loop skips `status === 'serving'` and `drawTableServer` prints her name (in
her colour) just **below** the square instead; an active event replaces that name
with its `EVENT_EMOJI`. There is no "OCCUPIED" text label any more (only `DIRTY`/
`ABANDONED` tables keep a centre label). Whenever the centre mood face **changes
band** (any source: swing, decay, event, stage boost) a green ↑ / red ↓ flashes
to the **right** of the table for 2s (`drawSwingArrow`, armed and ticked in
`updateMoodFlash`). The bill icon sits above-right when `billReady`.

### Mood & danger
- Decay rate: no hostess 1.0/s, hostess present 0.7/s, wrong hostess 1.4/s.
- **Mood is frozen once the check is requested (`billReady`)**: decay, swings, and
  the stage boost all skip `billReady` tables, so the bill reflects the mood at
  check time and the emoji stops moving.
- mood ≤ 20 → 15s danger window (`dangerTimer`); decay halts during it; a mood
  recovery above 20 cancels it. Expiry → angry departure (dirty table, no bill).
- mood hitting 0 outside danger → `abandoned` (playing) or `billReady` (ending).
- **Swings** (`updateSwings`/`applySwing`): a served table (occupied, assigned
  hostess, not bill/abandoned/dirty) swings its mood every `swingTimer` 8–14s.
  Direction is weighted by `favorability = charm_mult*0.7 + stamina/100*0.3`
  (positive if `rand < favorability/2 + 0.05`); magnitude is a random 5–12, mood
  clamped 0–100. A swing trips the 3s emoji flash; the ↑ / red ↓ indicator is
  **not** armed here — `updateMoodFlash` arms `swingArrowDir`/`swingArrowTimer`
  (2s) whenever the displayed `moodEmoji` band changes between two consecutive
  served frames (gated by `prevServed`/`prevMood` so seating's jump to
  `queueMood` doesn't fire one), so decay-driven band crossings also surface it.
- **Display**: mood is shown as an emoji face in the **centre** of the table
  (`moodEmoji`/`drawMoodEmoji`), not a bar, and is **always visible** for a seated
  table (occupied or `billReady`). The 0-100 value is kept internally; only the
  glyph changes (😡 ≤20, 😟 ≤40, 😐 ≤60, 🙂 ≤80, 😄 else). In danger the angry
  face is pinned and `drawDangerBorder` adds a pulsing red outline. During a
  conversation popup the centre instead shows the client **state** face
  (`STATE_EMOJI`), a distinct 5-glyph set.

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

### Drinks (sofas, and the `drink_refill` event)
- The original table drink-order mechanic (`updateDrinkOrder`/`drinkOrderTable`)
  was **removed** — it conflicted with the `drink_refill` table event, which now
  covers table drinks. Tray prep at the bar's **drink zone** (`hasTray`) feeds
  the `drink_refill` event (see **Table events**) and sofas.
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
  must call `closeModal()`, `closeConvoPopup()`, `closeStagePrompt()` (and
  `startNextDay` also `closeShop()`/`closeMgmt()`) to avoid stale popups.
- **`createObstacle` per-type state**: only `table`/`stage`/`sofa` get runtime
  fields; guard by `o.type` before touching them. Tables carry the event/topic
  fields (`event`, `eventCooldown`, `eventFlash*`, `prefTopic`) — add new
  per-night table fields here so they reset.
- **Events fire only in `playing`**: `updateEvents` early-returns otherwise and
  `startEndPhase` clears events. The `charm` **stat** survives (extends, swings,
  conversation-hint accuracy) — only the old charm *minigame* was removed.
- **A modal-blocking flag pairs everywhere**: `convoTable` (like `modalTable` /
  `stagePromptStage`) must appear in the `getContext`/`handleE` gates, the
  movement gate, and the Escape handler, or input leaks while the popup is open.
