# 👻 Haunted To-Do

**Too scared to start? Your tasks will haunt you.**

A spooky Halloween to-do list. Overdue tasks turn into ghosts that get scarier the longer you ignore them, and finished tasks are laid to rest as tombstones in a graveyard.

Built for **Kiroween 2026** (category: **Costume Contest**).

🔗 **Live demo:** https://raafayulhassan-collab.github.io/haunted-todo/

---

## ✨ Features

- **Add, edit and delete tasks**, each with an optional due date and time
- **Ghosts:** overdue tasks float and glow, with 3 levels of spookiness
- **Live countdown** on each task ("in 2h 15m" / "10m overdue"); a task turns into a ghost the minute it's late
- **Graveyard:** finished tasks become stone tombstones
- **Undo** add, edit, delete and complete, using a stack
- **Saves automatically** in your browser (localStorage), so tasks stay after a refresh
- **Spooky sound** when you finish a task, generated with the Web Audio API (no audio files), plus a mute button
- **Spooky design:** a glowing moon, drifting fog, bats, lightning when you add a task, a soul that rises into the graveyard, candles (blue flames on ghosts) and a sleepy ghost when the list is empty
- **Works on phones**, and respects "reduce motion" settings

## 🧰 Built with

Plain HTML, CSS and JavaScript in one file (`index.html`). No frameworks, no backend, no build step.

## 🚀 Run it

Open `index.html` in any browser, or use the live demo link above.

---

## 🤖 How Kiro was used

This project was built with **Kiro's spec-driven development**. The spec is in [`.kiro/specs/haunted-todo/`](.kiro/specs/haunted-todo/):

| File | What it contains |
|---|---|
| [`requirements.md`](.kiro/specs/haunted-todo/requirements.md) | 10 requirements with user stories and acceptance criteria |
| [`design.md`](.kiro/specs/haunted-todo/design.md) | Architecture (6 modules), data model, Web Audio sound design, ghost animation design, 11 correctness properties |
| [`tasks.md`](.kiro/specs/haunted-todo/tasks.md) | 13-step implementation plan, linked back to each requirement |

**My workflow:**
1. Described the app idea in Kiro's **Spec** mode
2. Reviewed and approved the generated **requirements**, then the **design**, then the **task list**
3. Ran each task one at a time in **Supervised** mode, accepting the file changes
4. Kiro's final checkpoint task found and fixed 2 bugs (missing card styles, and an off-by-one date on tombstones)
5. Skipped the optional property-based test tasks to stay within the free credits

**Kiro built:** the spec and the whole core app: task management, the ghost level logic and animations, the graveyard, the undo stack, localStorage saving, the synthesised sound, and the responsive layout.

**Also used:** Claude (Anthropic) as an AI assistant, for the extra visual polish (moon, fog, bats, lightning, the rising soul, stone tombstones, candles, empty state, undo messages) and the optional due-time feature with live countdowns.

---

## 📄 License

[MIT](LICENSE)
