# Saves and the data folder

## Save slots

- There are **three save slots**. Each slot keeps its own game and its own [difficulty](Difficulty).
- **The game saves by itself** whenever something changes: a part found or fitted, scrap spent, an objective done, a base woken and so on. There is no save button to forget.
- **Pause menu > Save and quit to menu** saves and returns to the main menu.
- **Load game** lists the slots. A slot shows how many [Scrap Marks](Scrap-Marks) it earned; a finished slot also shows its checklist count and a **Checklist** button. **Delete** clears a slot.
- Starting a **New game** on a used slot asks before it overwrites.

After the main story is finished, the game simply goes on in that slot. The journal then shows an **After the end** checklist: memory cores, beacons, vaults, stranded scrappers, photo jobs, other side jobs, how much of the map you charted, and one more thing to find.

Your [Scrap Marks](Scrap-Marks) profile is separate from the slots and shared by all three.

## The data folder

Everything that is yours lives in one data folder, **not** in the install folder:

| What | Where in the data folder |
| --- | --- |
| Save slots and settings | the folder itself |
| Scrap Marks profile | the folder itself |
| Photo-mode pictures | `photos` |
| Bug-report screenshots (and the copies you chose to attach) | `bug_reports` |
| Session logs (if you keep them) | `session_logs` |

The default is `%APPDATA%\Godot\app_userdata\ScrappWars`.

**Updates and uninstalling never touch your data folder.** Saves from older versions keep loading.

### Moving it

*Settings > Data folder...* (in the main menu and the pause menu):

- **Change folder...** picks a new place, for example another drive. The game saves first, copies everything there, checks every copy, and only then switches. The old copy stays until you remove it (the game offers to, and only removes files that are identical).
- If the new folder already holds ScrappWars data, files that differ from yours are moved aside into a separate folder there first, so nothing is overwritten. From the main menu you can instead choose **Use the data there**.
- **Open folder** opens it in Explorer. **Reset to default** goes back to the default folder.

If your chosen folder cannot be reached when the game starts (an unplugged drive, for example), the game uses the default folder for that session and tells you so in the menu and the HUD. It does not touch either folder or your choice; once the folder is back, *Settings > Data folder...* offers to use it again.

## Session logs

*Settings > Keep a local session log (never sent)*, on by default. The game writes a small anonymous log of each session: how long each objective took, how often SD-7 ran flat, rescues, which parts broke, and where scrap came from and went. The newest 10 are kept. It never leaves your PC, but you can attach one to a bug report or a playtest report if you like.

## Uninstall

Run `%LOCALAPPDATA%\Programs\ScrappWars\ScrappWarsUpdater.exe --uninstall`. Your data folder stays; delete it by hand if you want it gone.
