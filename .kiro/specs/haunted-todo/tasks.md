# Implementation Plan: Haunted To-Do

## Overview

The entire application is delivered as a single `index.html` file with inline `<style>` and
`<script type="module">` blocks. Implementation proceeds in layers: scaffold → data/storage →
undo stack → task manager → sound → renderer + CSS → responsive layout → App wiring → tests →
final integration.

---

## Tasks

- [x] 1. Scaffold `index.html` with page structure and CSS custom properties
  - Create `haunted-todo/index.html` with `<!DOCTYPE html>`, `<head>` (charset, viewport, title,
    Google Font link for Creepster), and `<body>`.
  - Add an empty `<style>` block in `<head>` and a `<script type="module">` block at the end of
    `<body>`.
  - Define CSS custom properties for the colour palette:
    `--bg: #0d0d0d`, `--surface: #1a1a2e`, `--border: #2d2d4e`,
    `--accent-purple: #a020f0`, `--accent-orange: #ff6600`,
    `--text: #e8e8f0`, `--text-muted: #888899`.
  - Add the semantic HTML landmarks: `<header>` (title + mute button), `.add-form`, `#task-list`,
    `.undo-bar`, `#graveyard`.
  - _Requirements: 10.1, 10.2, 10.6_

- [x] 2. Implement `LocalStorageManager` and the `Task` data model
  - [x] 2.1 Define the `Task` object shape and `LocalStorageManager` module inside the script block
    - Document the `Task` schema (`id`, `title`, `dueDate`, `completed`, `completedAt`, `createdAt`).
    - Implement `LocalStorageManager.save(tasks)`: serialise with `JSON.stringify`, write under key
      `haunted-todo-tasks`; catch all exceptions and log `console.warn`.
    - Implement `LocalStorageManager.load()`: read the key, `JSON.parse`, validate result is an
      array; on any error log `console.warn` and return `[]`.
    - Implement `LocalStorageManager.saveMute(muted)` and `LocalStorageManager.loadMute()` using
      key `haunted-todo-muted`; `loadMute` returns `false` on error.
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 9.6, 9.7_

  - [ ]* 2.2 Write property test for `LocalStorageManager` serialisation round trip
    - **Property 9: LocalStorage serialisation round trip preserves all task data**
    - **Validates: Requirements 8.2**
    - Use fast-check to generate arbitrary `Task[]` arrays; assert `load()` after `save(tasks)`
      deeply equals `tasks`.
    - Tag comment: `// Feature: haunted-todo, Property 9`

- [x] 3. Implement `UndoStack`
  - [x] 3.1 Write the `UndoStack` module
    - Implement `push(action)`, `pop()`, `peek()`, `isEmpty()`, `size()` backed by a closure array.
    - `push` appends to the end; `pop` removes and returns the last element; `peek` returns last
      without removing; `isEmpty` returns `true` when length is 0.
    - _Requirements: 7.1_

  - [ ]* 3.2 Write unit tests for `UndoStack`
    - Test `push`/`pop`/`isEmpty`/`size` with concrete action sequences.
    - Verify `pop()` on an empty stack returns `null`.
    - _Requirements: 7.1_

- [x] 4. Implement `TaskManager`
  - [x] 4.1 Implement `TaskManager.createTask(title, dueDate)`
    - Trim the title; throw `Error('empty title')` (or return `null`) if the trimmed value is empty.
    - Build a `Task` object: `id` via `crypto.randomUUID()` with fallback to
      `Date.now() + Math.random()`, `createdAt` from `new Date().toISOString()`, `completed: false`,
      `completedAt: null`.
    - _Requirements: 1.2, 1.3_

  - [ ]* 4.2 Write property test for task creation
    - **Property 1: Task creation populates all required fields**
    - **Validates: Requirements 1.2**
    - Use fast-check to generate non-empty strings and optional ISO date strings; assert all fields
      are correctly populated.
    - Tag comment: `// Feature: haunted-todo, Property 1`

  - [ ]* 4.3 Write property test for empty/whitespace title rejection
    - **Property 2: Whitespace and empty titles are always rejected**
    - **Validates: Requirements 1.3, 3.3**
    - Generate strings composed only of whitespace; assert `createTask` throws or returns `null`
      without mutating the task list.
    - Tag comment: `// Feature: haunted-todo, Property 2`

  - [x] 4.4 Implement `TaskManager.editTask(id, title, dueDate)` and `TaskManager.deleteTask(id)`
    - `editTask`: find task by `id`; guard against not found or already-completed (log
      `console.warn`, no-op); validate non-empty trimmed title; update `title` and `dueDate` in
      place; return the updated task.
    - `deleteTask`: find task by `id`; remove from array; return the deleted task for undo.
    - _Requirements: 3.2, 3.3, 4.1_

  - [ ]* 4.5 Write property test for edit isolation
    - **Property 10: Edit updates only the edited task and leaves all others unchanged**
    - **Validates: Requirements 3.2**
    - Generate a task list with ≥ 1 task; edit one; assert all other tasks are deeply equal to
      their originals.
    - Tag comment: `// Feature: haunted-todo, Property 10`

  - [ ]* 4.6 Write property test for delete precision
    - **Property 11: Delete removes exactly the targeted task**
    - **Validates: Requirements 4.1**
    - Generate a task list; delete one task by id; assert list length is `n - 1` and no other task
      was removed.
    - Tag comment: `// Feature: haunted-todo, Property 11`

  - [x] 4.7 Implement `TaskManager.completeTask(id)` and `TaskManager.computeGhostLevel(dueDate)`
    - `completeTask`: set `completed: true`, set `completedAt` to today's ISO date string; return
      the updated task; guard against not-found or already-completed (no-op with `console.warn`).
    - `computeGhostLevel(dueDate)`: return `0` if `dueDate` is `null`; compute days between today
      and `dueDate`; return `0` if not overdue, `1` for 1–2 days, `2` for 3–6 days, `3` for ≥ 7.
    - _Requirements: 2.4, 5.1_

  - [ ]* 4.8 Write property test for `computeGhostLevel`
    - **Property 4: Ghost Level mapping is correct and exhaustive**
    - **Validates: Requirements 2.4**
    - Use fast-check to generate integers `d >= 0` representing days overdue; assert the return
      value matches the specified mapping for every `d`.
    - Tag comment: `// Feature: haunted-todo, Property 4`

  - [ ]* 4.9 Write property test for completing a task
    - **Property 7: Completing a task sets the correct state**
    - **Validates: Requirements 5.1**
    - Generate active tasks; call `completeTask`; assert `completed` is `true`, `completedAt` is a
      non-null ISO date string, and the task is absent from the active sub-array.
    - Tag comment: `// Feature: haunted-todo, Property 7`

- [x] 5. Checkpoint — verify data layer
  - Ensure all tests pass, ask the user if questions arise.

- [x] 6. Implement `SoundManager`
  - [x] 6.1 Write the `SoundManager` module
    - Lazily initialise `AudioContext` on the first call to `play()`; skip silently if
      `window.AudioContext` is undefined.
    - Implement `playSpookySound(ctx)` from the design's implementation sketch: primary sine
      oscillator (220→110 Hz sweep), envelope gain (0→0.5→0 over 0.8 s), lowpass filter (600 Hz,
      Q=5), texture sawtooth oscillator (440→220 Hz, gain 0.07).
    - Implement `play()`, `toggleMute()`, `isMuted()`, `setMuted(bool)`.
    - On `play()`: skip silently if muted.
    - _Requirements: 9.1, 9.2, 9.4, 9.5_

  - [ ]* 6.2 Write unit tests for `SoundManager` mute state
    - Verify `toggleMute()` alternates the muted state correctly.
    - Verify `play()` does not throw when `AudioContext` is unavailable (mock `window.AudioContext`
      as `undefined`).
    - _Requirements: 9.2, 9.4, 9.5_

- [x] 7. Implement Ghost Level CSS animations and task card styles
  - [ ] 7.1 Add Ghost Level keyframes and class definitions to the `<style>` block
    - Add `@keyframes ghost-float-1` (vertical −6 px, 4 s), `ghost-float-2` (−12 px + rotate,
      3 s), `ghost-float-3` (−18 px multi-step, 2.5 s), and `ghost-flicker` (opacity variation).
    - Add `.ghost-level-1` (subtle purple glow, `ghost-float-1`), `.ghost-level-2`
      (purple-orange glow, `ghost-float-2`), `.ghost-level-3` (dramatic glow,
      `ghost-float-3` + `ghost-flicker`).
    - Add `.ghost-level-3::after` with `content: '👻'` positioned absolutely (top: −14 px,
      right: −6 px).
    - Ensure `.task-card` has `position: relative` so the pseudo-element is positioned correctly.
    - _Requirements: 2.5, 2.6, 2.7_

  - [ ] 7.2 Add base task card, tombstone card, and graveyard styles
    - Style `.task-card`: background `var(--surface)`, border `var(--border)`, border-radius,
      padding, flex row layout with wrap at < 360 px, CSS transitions for add/remove.
    - Style `.tombstone-card`: distinct tombstone-themed background, rounded arch top via
      `border-radius`, muted text colours.
    - Style `#graveyard`: CSS grid, 1 column default, 2 columns at ≥ 480 px.
    - Add empty graveyard placeholder text styling.
    - _Requirements: 6.2, 6.3, 6.4_

- [x] 8. Implement `Renderer`
  - [x] 8.1 Implement `Renderer.renderTaskList(tasks)` and `Renderer.renderGraveyard(tasks)`
    - `renderTaskList`: filter `tasks` to active tasks; rebuild `#task-list` innerHTML; for each
      task compute `computeGhostLevel` and apply the matching `ghost-level-N` class; include edit,
      delete, and complete controls on each card; display due date when present.
    - `renderGraveyard`: filter `tasks` to completed tasks; rebuild `#graveyard` innerHTML; render
      each as a `.tombstone-card` with title and formatted `completedAt`; show placeholder message
      when empty.
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 6.1, 6.2, 6.3_

  - [ ]* 8.2 Write property test for ghost level class assignment
    - **Property 5: Task without a due date never carries a ghost level class**
    - **Validates: Requirements 2.2**
    - Generate tasks with `dueDate: null`; call `renderTaskList`; assert the produced HTML does not
      contain `ghost-level-1`, `ghost-level-2`, or `ghost-level-3`.
    - Tag comment: `// Feature: haunted-todo, Property 5`

  - [ ]* 8.3 Write property test for non-overdue task class absence
    - **Property 6: Non-overdue task never carries a ghost level class**
    - **Validates: Requirements 2.3**
    - Generate tasks with `dueDate` on or after today; call `renderTaskList`; assert no
      `ghost-level-*` class appears in the output.
    - Tag comment: `// Feature: haunted-todo, Property 6`

  - [x] 8.4 Implement `Renderer.renderUndoButton(isEmpty)` and `Renderer.renderMuteButton(muted)`
    - `renderUndoButton`: enable/disable `#undo-btn` based on `isEmpty`; update aria-label or
      visual indicator when disabled.
    - `renderMuteButton`: update `#mute-btn` label/icon to reflect current mute state.
    - _Requirements: 7.7, 9.3_

- [x] 9. Implement responsive layout and Halloween visual design
  - Add global reset, `body` background (`var(--bg)`), and `font-family` (system stack).
  - Style `header` with Creepster font for the app title and orange/purple accent colours.
  - Style `.add-form` as a flex row at ≥ 480 px and stacked column below 480 px; style `input`
    and `button` elements with the Halloween colour scheme.
  - Add `.app-container` with `max-width: 680px`, `margin: 0 auto`, `padding: 0 1rem`.
  - Add two `@media` queries: one for `< 480px` (stack form, 1-column graveyard) and one for
    `≥ 480px` (flex-row form, 2-column graveyard).
  - Add visible `:focus` indicators using `var(--accent-purple)` outlines on all interactive
    elements.
  - Add CSS transitions/keyframe animations for task card entry and removal.
  - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 10.6_

- [x] 10. Checkpoint — verify visual layer
  - Ensure all tests pass, ask the user if questions arise.

- [x] 11. Implement inline edit form and validation UI
  - In `Renderer.renderTaskList`, when a task is in edit mode, replace its card body with an
    inline edit form pre-populated with the task's current title and due date.
  - Add an inline validation message element that is shown/hidden without re-rendering the whole
    list (set text content and display style directly).
  - Wire cancel button to discard changes and restore the original card view.
  - _Requirements: 3.1, 3.2, 3.3, 3.6_

- [x] 12. Wire `App.init()` — bootstrap and event listeners
  - [ ] 12.1 Implement `App.init()` and add-task event wiring
    - On `DOMContentLoaded`, call `LocalStorageManager.load()` to populate `App.state.tasks` and
      `LocalStorageManager.loadMute()` to initialise `SoundManager`.
    - Call `Renderer.renderTaskList`, `Renderer.renderGraveyard`, `Renderer.renderUndoButton`, and
      `Renderer.renderMuteButton` with initial state.
    - Attach submit handler to `.add-form`: validate non-empty title; call
      `TaskManager.createTask`; push "add" Action onto `UndoStack`; call `LocalStorageManager.save`;
      re-render all; show inline validation message on empty title.
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

  - [ ] 12.2 Wire edit, delete, and complete event handlers (event delegation on `#task-list`)
    - Use event delegation on `#task-list` to handle clicks on edit, delete, complete, save-edit,
      and cancel-edit controls.
    - Edit save: validate; call `TaskManager.editTask`; push "edit" Action (pre-edit snapshot);
      persist; re-render.
    - Delete: call `TaskManager.deleteTask`; push "delete" Action (with original index); persist;
      re-render.
    - Complete: call `TaskManager.completeTask`; push "complete" Action; call `SoundManager.play()`;
      persist; re-render.
    - _Requirements: 3.1, 3.2, 3.4, 3.5, 3.6, 4.1, 4.2, 4.3, 5.1, 5.2, 5.3, 5.4_

  - [ ]* 12.3 Write property test for single-mutation undo stack growth
    - **Property 3: Every mutation pushes exactly one Action onto the Undo Stack**
    - **Validates: Requirements 1.4, 3.4, 4.2, 5.3**
    - For each mutation type (create, edit, delete, complete), assert stack size increases by
      exactly 1 and top Action `type` matches.
    - Tag comment: `// Feature: haunted-todo, Property 3`

  - [ ] 12.4 Wire undo button and mute toggle
    - Undo button click: if stack is non-empty, pop Action; reverse it (remove added task /
      restore pre-edit state / re-insert deleted task at original index / un-complete completed
      task); persist; re-render all including undo button state.
    - Mute toggle click: call `SoundManager.toggleMute()`; call `LocalStorageManager.saveMute`;
      call `Renderer.renderMuteButton`.
    - _Requirements: 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8, 9.4, 9.7_

  - [ ]* 12.5 Write property test for undo round trip
    - **Property 8: Undo is a round trip — any sequence of actions can be fully reversed**
    - **Validates: Requirements 7.2, 7.3, 7.4, 7.5, 7.6**
    - Use fast-check to generate an initial task list and a sequence of mutations; apply them; undo
      all in LIFO order; assert final task list deeply equals the original.
    - Tag comment: `// Feature: haunted-todo, Property 8`

- [x] 13. Final checkpoint — integration and smoke test
  - Ensure all tests pass, ask the user if questions arise.
  - Open `index.html` in a browser and manually verify: add a task, complete it (hear sound and
    see tombstone), edit a task, delete a task, undo each action, reload the page and confirm
    persistence, verify ghost level classes on overdue tasks, check responsive layout at ≤ 480 px
    and ≥ 680 px, confirm mute toggle persists across reload.

---

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP.
- Each task references specific requirements for traceability.
- Property tests use [fast-check](https://fast-check.dev/) and are tagged with their property
  number and requirement clause.
- Unit tests can be run with Jest or plain `describe`/`it` blocks with `assert` — no build step
  required for the application itself.
- The entire app ships as a single `index.html`; test files are separate development artefacts and
  are not bundled into the deliverable.
- Checkpoints 5, 10, and 13 gate the three major layers (data, visual, integration).

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1"] },
    { "id": 2, "tasks": ["2.2", "3.1"] },
    { "id": 3, "tasks": ["3.2", "4.1"] },
    { "id": 4, "tasks": ["4.2", "4.3", "4.4"] },
    { "id": 5, "tasks": ["4.5", "4.6", "4.7"] },
    { "id": 6, "tasks": ["4.8", "4.9", "5"] },
    { "id": 7, "tasks": ["6.1"] },
    { "id": 8, "tasks": ["6.2", "7.1"] },
    { "id": 9, "tasks": ["7.2"] },
    { "id": 10, "tasks": ["8.1"] },
    { "id": 11, "tasks": ["8.2", "8.3", "8.4"] },
    { "id": 12, "tasks": ["9"] },
    { "id": 13, "tasks": ["10"] },
    { "id": 14, "tasks": ["11"] },
    { "id": 15, "tasks": ["12.1"] },
    { "id": 16, "tasks": ["12.2"] },
    { "id": 17, "tasks": ["12.3", "12.4"] },
    { "id": 18, "tasks": ["12.5"] },
    { "id": 19, "tasks": ["13"] }
  ]
}
```
