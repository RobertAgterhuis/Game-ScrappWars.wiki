# Reporting bugs

Found something broken? Press **Ctrl+Alt+B** right where it happens: in the menu, while playing or in photo mode. This shortcut is fixed (it cannot be rebound) and works everywhere.

## What happens

1. The game **saves a screenshot** of the frame on screen and **pauses**.
2. A small form asks for a **title**, **what happened** and what you expected.
3. **Open on GitHub** opens a new issue in your browser on the public repository, already filled in with your text and the game's details. The folder with the screenshot opens next to it, so you can drag the picture in.
4. You read it, and you send it yourself with **Submit new issue** on GitHub, using your own GitHub account (a free account is enough).

**Nothing is uploaded automatically.** The game holds no GitHub login and never posts anything itself; the issue only exists once you submit it on GitHub. If the text is too long for a web address, it is cut in the browser and the full text is put on your clipboard to paste.

## What the report contains

The form shows exactly what goes in. The game's part is:

| Line | What it says |
| --- | --- |
| Version | The game version |
| OS | Windows and its version |
| Graphics | Your graphics card, the tier and the window size |
| Input | Keyboard or controller, the input setting, how many controllers are connected and how many custom bindings you have |
| Data folder | Only "default" or "chosen by the player", never the path |
| Scene, Where | The scene, the zone SD-7 is in and its position |
| Difficulty | The difficulty and the slot number |
| Objective | WREN's current objective |
| Time | The in-game day and time |

## Optional boxes

Three tick boxes, each optional:

| Box | What it does |
| --- | --- |
| **Add the last lines of the game log** (ticked by default; untick to leave it out) | Puts the last 40 lines of the game's log in the report. Folder paths and your Windows user name are taken out first. |
| **Put my latest session log next to the screenshot** (off by default) | Copies your newest [session log](Saves-and-Data-Folder#session-logs) into the screenshot folder, so you can drag it in too. |
| **Attach my save: put a copy next to the screenshot** (off every time the form opens) | Saves the game and copies the current slot's save into the screenshot folder, so the bug can be replayed exactly. Your save holds only game progress. |

Again, nothing is uploaded: you drag the files in yourself.

The screenshots live in the **bug_reports** folder of your [data folder](Saves-and-Data-Folder); the newest 20 are kept.

## Without the game

[Open a bug report](https://github.com/RobertAgterhuis/Game-ScrappWars/issues/new?template=bug_report.md) directly, or [see the open issues](https://github.com/RobertAgterhuis/Game-ScrappWars/issues).

## Not a bug?

Ideas, questions, playtest reports and photos go to the [Discussions](https://github.com/RobertAgterhuis/Game-ScrappWars/discussions):

- [Ideas](https://github.com/RobertAgterhuis/Game-ScrappWars/discussions/categories/ideas)
- [Playtest reports](https://github.com/RobertAgterhuis/Game-ScrappWars/discussions/categories/playtest-reports)
- [Help & questions](https://github.com/RobertAgterhuis/Game-ScrappWars/discussions/categories/help-questions)
- [Photo mode](https://github.com/RobertAgterhuis/Game-ScrappWars/discussions/categories/photo-mode)

What is being worked on is on the [project board](https://github.com/users/RobertAgterhuis/projects/6).
