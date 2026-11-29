# Requirements Document

## Introduction

Haunted To-Do is a single-page, client-side web application with a Halloween theme. Users can create, edit, and complete tasks. Overdue tasks visually transform into ghosts. Completed tasks move to a Graveyard section displayed as tombstones. The app supports undo via a stack, persists all data in localStorage, and plays an optional spooky sound when a task is marked done. The app is built with plain HTML, CSS, and JavaScript — no frameworks or backend — so it can be hosted on GitHub Pages.

## Glossary

- **App**: The Haunted To-Do single-page web application.
- **Task**: A user-created item with a title, an optional due date, a completion state, and a creation timestamp.
- **Active_Task**: A Task that has not been marked as complete.
- **Overdue_Task**: An Active_Task whose due date is earlier than the current date.
- **Ghost_Level**: An integer from 1 to 3 representing how overdue a Task is: 1 = overdue by 1–2 days, 2 = overdue by 3–6 days, 3 = overdue by 7 or more days.
- **Graveyard**: The section of the UI that displays completed tasks as tombstone cards.
- **Tombstone**: The visual representation of a completed Task inside the Graveyard, showing the task title and completion date.
- **Undo_Stack**: A last-in-first-out stack held in memory that records reversible mutations to the Task list.
- **Action**: A single reversible mutation recorded on the Undo_Stack (add, edit, delete, or complete).
- **Sound_Manager**: The subsystem responsible for playing and muting spooky audio.
- **LocalStorage_Manager**: The subsystem responsible for reading and writing the Task list to the browser's localStorage.

---

## Requirements

### Requirement 1: Task Creation

**User Story:** As a user, I want to add a new task with a title and an optional due date, so that I can track things I need to do.

#### Acceptance Criteria

1. THE App SHALL provide an input field for a task title and an optional date picker for a due date.
2. WHEN the user submits the add-task form with a non-empty title, THE App SHALL create a new Task with the provided title, the optional due date, a unique identifier, a creation timestamp, and a completion state of false.
3. WHEN the user submits the add-task form with an empty title, THE App SHALL prevent task creation and display an inline validation message.
4. WHEN a new Task is created, THE App SHALL push an "add" Action onto the Undo_Stack.
5. WHEN a new Task is created, THE App SHALL pass the updated Task list to the LocalStorage_Manager to persist it.

---

### Requirement 2: Task Display

**User Story:** As a user, I want to see all my active tasks in a list, so that I know what I still need to do.

#### Acceptance Criteria

1. THE App SHALL render all Active_Tasks in a scrollable task list section distinct from the Graveyard.
2. WHEN an Active_Task has no due date, THE App SHALL display the task title without any overdue styling.
3. WHEN an Active_Task is not overdue, THE App SHALL display its due date alongside the title without overdue styling.
4. WHEN an Active_Task is overdue, THE App SHALL apply Ghost_Level styling to its card based on the number of days past the due date.
5. WHILE a task card has Ghost_Level 1, THE App SHALL apply a subtle floating animation and a soft purple glow to the card.
6. WHILE a task card has Ghost_Level 2, THE App SHALL apply a more pronounced floating animation and an intensified purple-orange glow to the card.
7. WHILE a task card has Ghost_Level 3, THE App SHALL apply the most dramatic floating animation, a flickering glow effect, and a ghost emoji overlay to the card.

---

### Requirement 3: Task Editing

**User Story:** As a user, I want to edit the title and due date of an existing task, so that I can correct mistakes or update plans.

#### Acceptance Criteria

1. WHEN the user activates the edit control on an Active_Task card, THE App SHALL display an inline edit form pre-populated with the task's current title and due date.
2. WHEN the user submits the edit form with a non-empty title, THE App SHALL update the Task's title and due date and close the edit form.
3. WHEN the user submits the edit form with an empty title, THE App SHALL prevent saving and display an inline validation message.
4. WHEN a Task is successfully edited, THE App SHALL push an "edit" Action onto the Undo_Stack containing the previous state of the Task.
5. WHEN a Task is successfully edited, THE App SHALL pass the updated Task list to the LocalStorage_Manager to persist it.
6. WHEN the user cancels the edit form, THE App SHALL discard all changes and restore the original card view.

---

### Requirement 4: Task Deletion

**User Story:** As a user, I want to delete a task, so that I can remove items I no longer need.

#### Acceptance Criteria

1. WHEN the user activates the delete control on a task card, THE App SHALL remove the Task from the Task list and re-render the task list.
2. WHEN a Task is deleted, THE App SHALL push a "delete" Action onto the Undo_Stack containing the full Task data.
3. WHEN a Task is deleted, THE App SHALL pass the updated Task list to the LocalStorage_Manager to persist it.

---

### Requirement 5: Completing a Task (Laid to Rest)

**User Story:** As a user, I want to mark a task as done so that it moves to the Graveyard and I feel a sense of closure.

#### Acceptance Criteria

1. WHEN the user activates the complete control on an Active_Task card, THE App SHALL set the Task's completion state to true, record the current date as the completion date, and move the Task from the active list to the Graveyard.
2. WHEN a Task is laid to rest, THE App SHALL instruct the Sound_Manager to play the spooky completion sound.
3. WHEN a Task is laid to rest, THE App SHALL push a "complete" Action onto the Undo_Stack.
4. WHEN a Task is laid to rest, THE App SHALL pass the updated Task list to the LocalStorage_Manager to persist it.

---

### Requirement 6: Graveyard Display

**User Story:** As a user, I want to see my completed tasks in a Graveyard section, so that I can review what I've accomplished.

#### Acceptance Criteria

1. THE App SHALL render a Graveyard section below the active task list.
2. WHEN the Graveyard contains at least one Tombstone, THE App SHALL display each completed Task as a Tombstone card showing the task title and the formatted completion date.
3. WHEN the Graveyard contains no Tombstones, THE App SHALL display a placeholder message indicating the graveyard is empty.
4. THE App SHALL style Tombstone cards distinctly from Active_Task cards using tombstone-themed visuals consistent with the Halloween design.

---

### Requirement 7: Undo

**User Story:** As a user, I want to undo my last action, so that I can recover from mistakes.

#### Acceptance Criteria

1. THE App SHALL maintain an Undo_Stack in memory that holds all reversible Actions from the current session.
2. WHEN the Undo_Stack is non-empty and the user activates the undo control, THE App SHALL pop the most recent Action from the Undo_Stack and reverse it.
3. WHEN an "add" Action is undone, THE App SHALL remove the added Task from the Task list.
4. WHEN an "edit" Action is undone, THE App SHALL restore the Task to its pre-edit state.
5. WHEN a "delete" Action is undone, THE App SHALL re-insert the deleted Task at its original position in the Task list.
6. WHEN a "complete" Action is undone, THE App SHALL move the Task back to the active list and clear its completion date.
7. WHEN the Undo_Stack is empty, THE App SHALL disable the undo control and display a visual indication that no actions are available to undo.
8. WHEN any Action is undone, THE App SHALL pass the updated Task list to the LocalStorage_Manager to persist it.

---

### Requirement 8: Persistence

**User Story:** As a user, I want my tasks to still be there after I refresh the page, so that I don't lose my list.

#### Acceptance Criteria

1. WHEN the App initialises, THE LocalStorage_Manager SHALL read the Task list from localStorage and supply it to the App for rendering.
2. WHEN the LocalStorage_Manager writes the Task list, THE LocalStorage_Manager SHALL serialise the Task list as JSON and store it under a fixed key in the browser's localStorage.
3. IF localStorage is unavailable or a read produces malformed JSON, THEN THE LocalStorage_Manager SHALL return an empty Task list and log a console warning.
4. THE LocalStorage_Manager SHALL write the full Task list every time any Task is added, edited, deleted, completed, or restored by undo.

---

### Requirement 9: Sound

**User Story:** As a user, I want to hear a spooky sound when I complete a task, with the option to mute it, so that the experience feels fun without being annoying.

#### Acceptance Criteria

1. WHEN a Task is laid to rest, THE Sound_Manager SHALL synthesise a short spooky sound using the Web Audio API — composing oscillators, gain nodes, and envelope shaping — with no audio files or external assets.
2. IF the browser does not support the Web Audio API, THEN THE Sound_Manager SHALL silently skip playback without throwing an error.
3. THE App SHALL display a mute toggle button that shows the current mute state.
4. WHEN the mute toggle is activated, THE Sound_Manager SHALL toggle between muted and unmuted states.
5. WHILE the Sound_Manager is muted, THE Sound_Manager SHALL not play any audio.
6. WHEN the App initialises, THE Sound_Manager SHALL restore the mute preference from localStorage.
7. WHEN the mute preference changes, THE Sound_Manager SHALL persist the updated preference to localStorage.

---

### Requirement 10: Visual Design and Responsiveness

**User Story:** As a user, I want a dark, spooky Halloween aesthetic with smooth animations that works on my phone, so that the app is fun to use on any device.

#### Acceptance Criteria

1. THE App SHALL use a dark background colour (near-black) with purple and orange accent colours throughout the UI.
2. THE App SHALL load a spooky Google Font (such as "Creepster" or "Cinzel Decorative") for headings and a legible font for body text.
3. THE App SHALL apply CSS transitions or keyframe animations for task card interactions (add, complete, delete, ghost float).
4. THE App SHALL use a responsive layout so that the task list and all controls are fully usable on viewport widths from 320 px to 1440 px.
5. WHEN interactive elements (buttons, inputs) receive focus, THE App SHALL display a visible focus indicator consistent with the Halloween colour scheme.
6. THE App SHALL not depend on any external JavaScript framework, CSS framework, or backend service.
