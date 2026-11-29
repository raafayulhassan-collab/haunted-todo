# Design Document

## Overview

Haunted To-Do is a self-contained, client-side web application delivered as a single HTML file with
inline CSS and JavaScript. There is no build step, no server, and no external JavaScript or CSS
framework. The file can be opened directly in a browser or hosted on GitHub Pages.

The application manages a list of Tasks. Active tasks are displayed in a scrollable card list.
Overdue tasks gain one of three Ghost Levels, each with escalating CSS animation and glow effects.
Completing a task "lays it to rest" and moves it to a Graveyard section styled with tombstone cards.
All mutations are reversible through an in-memory undo stack. Data is serialised to `localStorage`
after every change. A synthesised Web Audio API sound plays on task completion.

---

## Architecture

### File Structure

```
haunted-todo/
└── index.html          # Entire application: markup, <style>, <script>
```

All CSS lives in a `<style>` block in `<head>`. All JavaScript lives in a `<script type="module">`
block at the end of `<body>`. This keeps the app self-contained and deployable as a single file
to GitHub Pages.

### Module Breakdown

The JavaScript is organised into plain ES module objects/classes defined within the single script
block. No imports from external files are needed; modules are simply named objects with clearly
separated responsibilities.

```
┌─────────────────────────────────────────────┐
│                    App                       │
│  (bootstrap, event wiring, top-level state) │
└──────┬──────────┬────────────┬──────────────┘
       │          │            │
  TaskManager  UndoStack  Renderer
       │                       │
  LocalStorage            SoundManager
  Manager
```

| Module               | Responsibility                                                                 |
|----------------------|--------------------------------------------------------------------------------|
| `TaskManager`        | CRUD on the Task array; computes Ghost Level; calls LSM and UndoStack          |
| `UndoStack`          | LIFO stack of Actions; exposes `push`, `pop`, `isEmpty`, `size`                |
| `LocalStorageManager`| Serialise / deserialise Task array to `localStorage`; handles errors silently  |
| `SoundManager`       | Synthesise and play spooky sound via Web Audio API; track mute state           |
| `Renderer`           | Pure DOM-manipulation functions that re-render lists from state; no side effects|
| `App`                | Wires DOM events to module calls; holds the single source-of-truth task array  |

---

## Components and Interfaces

### TaskManager

```js
TaskManager = {
  createTask(title, dueDate)  → Task,
  editTask(id, title, dueDate) → Task,
  deleteTask(id)               → Task,         // returns deleted task for undo
  completeTask(id)             → Task,          // returns completed task
  computeGhostLevel(dueDate)   → 0 | 1 | 2 | 3 // 0 = not overdue
}
```

`computeGhostLevel` accepts a `dueDate` string (ISO 8601) and the current date, compares them, and
returns the appropriate level:

| Days overdue | Ghost Level |
|---|---|
| 0 (not overdue or no due date) | 0 |
| 1 – 2 | 1 |
| 3 – 6 | 2 |
| 7 + | 3 |

### UndoStack

```js
UndoStack = {
  push(action)   → void,
  pop()          → Action | null,
  peek()         → Action | null,
  isEmpty()      → boolean,
  size()         → number
}
```

The stack is a plain JavaScript array stored in a closure. `push` appends to the end; `pop` removes
from the end. The stack is never persisted — it resets on page reload.

### LocalStorageManager

```js
LocalStorageManager = {
  STORAGE_KEY: 'haunted-todo-tasks',
  MUTE_KEY:    'haunted-todo-muted',
  save(tasks)      → void,
  load()           → Task[],       // returns [] on error
  saveMute(muted)  → void,
  loadMute()       → boolean       // returns false on error
}
```

`save` serialises the task array with `JSON.stringify` and writes it under `STORAGE_KEY`.
`load` reads the key, parses JSON, validates the result is an array, and returns it.
On any exception — `localStorage` quota exceeded, unavailable in private mode, malformed JSON — it
logs a `console.warn` and returns an empty array (or `false` for `loadMute`).

### SoundManager

```js
SoundManager = {
  play()          → void,
  toggleMute()    → boolean,  // returns new mute state
  isMuted()       → boolean,
  setMuted(bool)  → void
}
```

Detailed synthesis design is covered in the [Web Audio API Sound Synthesis](#web-audio-api-sound-synthesis) section.

### Renderer

```js
Renderer = {
  renderTaskList(tasks)       → void,   // updates #task-list element
  renderGraveyard(tasks)      → void,   // updates #graveyard element
  renderUndoButton(isEmpty)   → void,   // enables/disables #undo-btn
  renderMuteButton(muted)     → void    // updates #mute-btn label/icon
}
```

Each function rebuilds the target container's `innerHTML` from scratch on every call. Because the
task list is small (dozens of items at most) this is simpler and more reliable than diffing. Each
function is a pure transformation from state to DOM with no internal state.

### App (Bootstrap and Event Wiring)

`App.init()` runs on `DOMContentLoaded`:

1. Loads tasks from `LocalStorageManager.load()`.
2. Loads mute state from `LocalStorageManager.loadMute()` and passes it to `SoundManager`.
3. Calls `Renderer.renderTaskList` and `Renderer.renderGraveyard` with initial state.
4. Attaches all event listeners (form submit, edit, delete, complete, undo, mute toggle).

The single source-of-truth task array is held in `App.state.tasks` — a plain JS array.
Every mutation goes through `TaskManager`, updates `App.state.tasks`, persists via
`LocalStorageManager`, then triggers a full re-render via `Renderer`.

---

## Data Models

### Task

```js
{
  id:          string,   // crypto.randomUUID() or Date.now().toString() fallback
  title:       string,   // non-empty after trim()
  dueDate:     string | null,  // ISO 8601 date string "YYYY-MM-DD" or null
  completed:   boolean,
  completedAt: string | null,  // ISO 8601 date string when completed, else null
  createdAt:   string   // ISO 8601 datetime string from new Date().toISOString()
}
```

### Action (Undo entry)

```js
{
  type:     'add' | 'edit' | 'delete' | 'complete',
  task:     Task,         // snapshot of the task at the time of the action
  index:    number | null // original list index, used for 'delete' undo re-insertion
}
```

### UndoStack (runtime only)

A plain JavaScript array `Action[]` held in memory. The last element is always the most recent
action. It is never serialised to `localStorage`.

### LocalStorage Schema

| Key | Value |
|---|---|
| `haunted-todo-tasks` | JSON array of `Task` objects |
| `haunted-todo-muted` | JSON boolean (`true` or `false`) |

The `tasks` value is the complete task array — both active and completed tasks — serialised in one
write per mutation. Reading back the array and filtering by `task.completed` reconstructs both the
active list and the Graveyard.

---

## Web Audio API Sound Synthesis

The spooky completion sound is entirely synthesised at runtime using the Web Audio API. No audio
files are loaded.

### Signal Graph

```
OscillatorNode (sine, 220 Hz → 110 Hz sweep)
        │
   GainNode (ADSR envelope)
        │
   BiquadFilterNode (lowpass, Q=5, freq=600 Hz)
        │
  AudioContext.destination
```

A second oscillator (sawtooth wave, 440 Hz → 220 Hz sweep, lower gain) is mixed in to add a
raspy, ghostly texture:

```
OscillatorNode (sawtooth, 440 Hz → 220 Hz sweep)
        │
   GainNode (fixed 0.07 gain for subtle texture)
        │
  AudioContext.destination
```

### Synthesis Parameters

| Parameter | Value | Purpose |
|---|---|---|
| Primary oscillator type | `sine` | Smooth, eerie base tone |
| Primary start frequency | 220 Hz | Mid-range, not too harsh |
| Primary end frequency | 110 Hz | Downward frequency sweep (ghostly moan) |
| Sweep duration | 0.8 s | Full sound length |
| Texture oscillator type | `sawtooth` | Adds harmonics and roughness |
| Texture start frequency | 440 Hz | Octave above primary |
| Texture end frequency | 220 Hz | Parallel downward sweep |
| Texture gain | 0.07 | Keeps texture subtle |
| Envelope attack | 0.02 s | Near-instant onset |
| Envelope sustain peak gain | 0.5 | Moderate loudness |
| Envelope decay to | 0.0 | Full fade-out |
| Envelope release | 0.75 s | Slow fade to silence |
| Lowpass filter cutoff | 600 Hz | Removes harsh high frequencies |
| Lowpass filter Q | 5 | Slight resonance for eeriness |
| Total sound duration | 0.8 s | Short enough to feel snappy |

### Implementation Sketch

```js
function playSpookySound(ctx) {
  const now = ctx.currentTime;

  // Primary oscillator
  const osc = ctx.createOscillator();
  osc.type = 'sine';
  osc.frequency.setValueAtTime(220, now);
  osc.frequency.exponentialRampToValueAtTime(110, now + 0.8);

  // Envelope
  const env = ctx.createGain();
  env.gain.setValueAtTime(0, now);
  env.gain.linearRampToValueAtTime(0.5, now + 0.02);
  env.gain.exponentialRampToValueAtTime(0.001, now + 0.8);

  // Filter
  const filter = ctx.createBiquadFilter();
  filter.type = 'lowpass';
  filter.frequency.value = 600;
  filter.Q.value = 5;

  osc.connect(env);
  env.connect(filter);
  filter.connect(ctx.destination);
  osc.start(now);
  osc.stop(now + 0.85);

  // Texture oscillator
  const osc2 = ctx.createOscillator();
  osc2.type = 'sawtooth';
  osc2.frequency.setValueAtTime(440, now);
  osc2.frequency.exponentialRampToValueAtTime(220, now + 0.8);

  const texGain = ctx.createGain();
  texGain.gain.value = 0.07;

  osc2.connect(texGain);
  texGain.connect(ctx.destination);
  osc2.start(now);
  osc2.stop(now + 0.85);
}
```

`SoundManager` lazily initialises `AudioContext` on the first user interaction (required by browser
autoplay policy). If `window.AudioContext` is undefined, `play()` returns immediately without
throwing.

---

## Ghost Level CSS Animation Design

Each Ghost Level is expressed as a CSS class added to the task card element.
`computeGhostLevel` returns the integer 0–3; `Renderer.renderTaskList` maps it to
`ghost-level-1 | ghost-level-2 | ghost-level-3` (or no class for 0).

### Keyframes

```css
/* Shared base float — slow, sinusoidal vertical movement */
@keyframes ghost-float-1 {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(-6px); }
}

/* More pronounced float for level 2 */
@keyframes ghost-float-2 {
  0%, 100% { transform: translateY(0) rotate(-0.5deg); }
  50%       { transform: translateY(-12px) rotate(0.5deg); }
}

/* Dramatic float + subtle horizontal drift for level 3 */
@keyframes ghost-float-3 {
  0%   { transform: translateY(0) rotate(0deg); }
  25%  { transform: translateY(-18px) rotate(-1deg); }
  75%  { transform: translateY(-8px) rotate(1deg); }
  100% { transform: translateY(0) rotate(0deg); }
}

/* Flicker effect for level 3 glow */
@keyframes ghost-flicker {
  0%, 100% { opacity: 1; }
  45%       { opacity: 0.85; }
  50%       { opacity: 0.6; }
  55%       { opacity: 0.9; }
}
```

### Class Definitions

```css
/* Level 1 — subtle: soft purple glow, slow float, 4 s cycle */
.ghost-level-1 {
  animation: ghost-float-1 4s ease-in-out infinite;
  box-shadow: 0 0 10px 2px rgba(160, 32, 240, 0.4);
  border-color: rgba(160, 32, 240, 0.5);
}

/* Level 2 — moderate: purple-orange glow, faster float, 3 s cycle */
.ghost-level-2 {
  animation: ghost-float-2 3s ease-in-out infinite;
  box-shadow: 0 0 18px 4px rgba(200, 60, 255, 0.5),
              0 0 10px 2px rgba(255, 100, 0, 0.3);
  border-color: rgba(200, 60, 255, 0.6);
}

/* Level 3 — dramatic: flickering glow, fast float, ghost emoji overlay */
.ghost-level-3 {
  animation: ghost-float-3 2.5s ease-in-out infinite,
             ghost-flicker 1.8s ease-in-out infinite;
  box-shadow: 0 0 28px 8px rgba(255, 80, 255, 0.6),
              0 0 14px 4px rgba(255, 80, 0, 0.5);
  border-color: rgba(255, 80, 255, 0.8);
}

/* Ghost emoji overlay appended via ::after pseudo-element */
.ghost-level-3::after {
  content: '👻';
  position: absolute;
  top: -14px;
  right: -6px;
  font-size: 1.4rem;
  pointer-events: none;
}
```

Task cards use `position: relative` so the `::after` ghost emoji is positioned relative to the card.

### Transition Trigger

Ghost levels are recomputed every time the Renderer rebuilds the task list. Because tasks are
re-rendered on every mutation (add, edit, delete, undo), ghost levels are always current. No
JavaScript polling or timer is required during the session — the user's device date is read at
render time. If a date changes while the tab is open (midnight rollover), tasks will show updated
ghost levels on the next user interaction that triggers a re-render.

---

## Responsive Layout Approach

The layout uses CSS custom properties for spacing and a single `max-width` container to handle the
320–1440 px range.

```
Viewport
└── .app-container  (max-width: 680px, margin: 0 auto, padding: 0 1rem)
    ├── header          (title, mute button)
    ├── .add-form       (flex row on ≥ 480px, stack on < 480px)
    │   ├── input[text]
    │   ├── input[date]
    │   └── button[submit]
    ├── #task-list      (flex column, gap between cards)
    │   └── .task-card  (flex row, wraps on < 360px)
    ├── .undo-bar       (undo button)
    └── #graveyard      (CSS grid, 1 column on mobile, 2 on ≥ 480px)
        └── .tombstone-card
```

### Breakpoints

| Breakpoint | Change |
|---|---|
| `< 480px` | Add form stacks vertically; graveyard is 1 column |
| `≥ 480px` | Add form is a flex row; graveyard is 2 columns |
| `≥ 680px` | Container hits max-width and centres |

No CSS framework is needed. All responsive behaviour is achieved with Flexbox, CSS Grid, and two
`@media` queries.

### Typography

Headings use the Google Font `"Creepster"` loaded via a single `<link>` tag. Body text uses the
system font stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`). Loading a single
font weight of a display font has negligible performance impact.

### Colour Palette

| Role | Value |
|---|---|
| Background | `#0d0d0d` |
| Surface (card) | `#1a1a2e` |
| Border | `#2d2d4e` |
| Primary accent (purple) | `#a020f0` |
| Secondary accent (orange) | `#ff6600` |
| Text primary | `#e8e8f0` |
| Text muted | `#888899` |

---

## Error Handling

| Scenario | Handling |
|---|---|
| `localStorage` unavailable (private mode, quota exceeded) | `LocalStorageManager.load/save` catches the exception, logs `console.warn`, returns `[]` / continues silently |
| Malformed JSON in `localStorage` | `JSON.parse` exception caught; empty array returned; `console.warn` logged |
| `window.AudioContext` undefined | `SoundManager.play()` checks for existence before constructing; no error thrown |
| `crypto.randomUUID` unavailable (older browsers) | Fallback to `Date.now() + Math.random()` string for task IDs |
| Task ID not found on edit/delete | `TaskManager` logs `console.warn` and returns without mutation |
| Edit/complete called on already-completed task | Guard check in `TaskManager`; no-op with `console.warn` |

---

## Testing Strategy

### Unit Tests

Unit tests cover pure logic functions using example-based assertions with a standard test framework
(e.g. Jest or plain `describe`/`it` blocks with `assert`). Focus areas:

- `computeGhostLevel` with specific day values at and around boundaries (0, 1, 2, 3, 6, 7, 100)
- `LocalStorageManager.load` with malformed JSON and with a missing key
- `UndoStack.push/pop/isEmpty` with specific action sequences
- `TaskManager.createTask` with a known title and date
- `Renderer` output for a fixed set of tasks (verify HTML structure)

Unit tests are intentionally narrow — they catch concrete bugs at known boundaries and serve as
regression anchors. Property tests handle the broader input space.

### Property-Based Tests

Property tests use a property-based testing library (e.g. [fast-check](https://fast-check.dev/)
for JavaScript). Each test runs a minimum of **100 iterations** with generated inputs. Each test
is tagged with a comment referencing its design property:

```
// Feature: haunted-todo, Property N: <property text>
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a
system — essentially, a formal statement about what the system should do. Properties serve as the
bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Task creation populates all required fields

*For any* non-empty title string and optional ISO date string, `TaskManager.createTask(title, dueDate)`
returns a Task where `completed` is `false`, `completedAt` is `null`, `title` equals the trimmed
input, `dueDate` equals the input date (or `null`), `id` is a non-empty string, and `createdAt` is
a valid ISO datetime string.

**Validates: Requirements 1.2**

### Property 2: Whitespace and empty titles are always rejected

*For any* string composed entirely of whitespace characters (including the empty string),
`TaskManager.createTask(title, ...)` must throw or return `null` and must not add any item to the
task list.

**Validates: Requirements 1.3, 3.3**

### Property 3: Every mutation pushes exactly one Action onto the Undo Stack

*For any* task list and any single mutation (create, edit, delete, or complete), the undo stack
size increases by exactly 1 and the top Action's `type` matches the mutation performed.

**Validates: Requirements 1.4, 3.4, 4.2, 5.3**

### Property 4: Ghost Level mapping is correct and exhaustive

*For any* integer number of days overdue `d >= 0`, `computeGhostLevel(d)` returns exactly:
`0` when `d = 0`, `1` when `1 <= d <= 2`, `2` when `3 <= d <= 6`, and `3` when `d >= 7`.
No other return values are possible.

**Validates: Requirements 2.4**

### Property 5: Task without a due date never carries a ghost level class

*For any* task with `dueDate = null`, the CSS class string produced by `Renderer.renderTaskList`
must not contain `ghost-level-1`, `ghost-level-2`, or `ghost-level-3`.

**Validates: Requirements 2.2**

### Property 6: Non-overdue task never carries a ghost level class

*For any* task whose `dueDate` is on or after the current date, the rendered card must not contain
any `ghost-level-*` class.

**Validates: Requirements 2.3**

### Property 7: Completing a task sets the correct state

*For any* active task, calling `completeTask(id)` on it must result in a task object where
`completed` is `true`, `completedAt` is a non-null ISO date string representing today, and the task
no longer appears in the active task array.

**Validates: Requirements 5.1**

### Property 8: Undo is a round trip — any sequence of actions can be fully reversed

*For any* initial task list and any sequence of zero or more mutations (add, edit, delete, complete)
applied to it, undoing all actions in LIFO order must produce a task list equivalent to the initial
state.

**Validates: Requirements 7.2, 7.3, 7.4, 7.5, 7.6**

### Property 9: LocalStorage serialisation round trip preserves all task data

*For any* array of Task objects, calling `LocalStorageManager.save(tasks)` followed by
`LocalStorageManager.load()` must return an array deeply equal to the original (same length, same
field values for every task).

**Validates: Requirements 8.2**

### Property 10: Edit updates only the edited task and leaves all others unchanged

*For any* task list with at least one task, editing the title and/or due date of one task must
leave every other task in the list unchanged (same id, title, dueDate, completed, completedAt,
createdAt).

**Validates: Requirements 3.2**

### Property 11: Delete removes exactly the targeted task

*For any* task list and any task in that list, deleting it by id must result in a list of length
`n - 1` that contains none of the other tasks' ids being removed.

**Validates: Requirements 4.1**
