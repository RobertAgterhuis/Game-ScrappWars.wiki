# FAQ

## The game

**Is it really free?**
Yes. ScrappWars is free to download, play and pass on unchanged. No purchases, no account needed to play.

**Does it need an internet connection?**
No, it plays fully offline. It only goes online to check for a new version when the main menu opens; switch that off in the main menu under *Settings > Updates...*.

**Mac, Linux, Steam Deck?**
Only Windows 10 and 11 (64-bit) so far. Ask for another platform in the [Ideas](https://github.com/RobertAgterhuis/Game-ScrappWars/discussions/categories/ideas).

**Why does Windows warn me before it starts?**
The game is not code-signed, so SmartScreen does not know it. Choose *More info* and *Run anyway*. The updater itself checks that every file is the one that was released: each release is signed, and a changed file is refused.

**Will an update break my saves?**
No. Updates never touch your [data folder](Saves-and-Data-Folder), and older saves keep loading. The updater keeps the previous version as a backup and restores it if an update fails.

**Is it finished? Is it a beta?**
ScrappWars is complete from start to ending, and still growing. Stable versions are the default; *Settings > Updates...* can add beta versions.

**Can I stream it or make videos?**
Yes, including on channels that earn money from ads or donations, and you can share your screenshots and photos. The licence (LICENSE.md in the public repository) has the details.

**Is the source code available?**
No. The public repository holds the releases, the update channels, the release notes and the website.

## Playing

**I don't know what to do next.**
Press **J** (D-pad up) to hear WREN's current objective again. Some objectives have no marker until you **pulse the scanner** (F / Y) near the target: the map shows a search ring for where to look. Open the map (**M**) to see what you have charted.

**There is no objective marker.**
Check *Settings > Accessibility > Objective marker* (Always, After a while, Never), and see the answer above about search objectives.

**My parts stopped working.**
Either SD-7 **overheated** (the thruster, grapple, torch, scanner and defence parts lock until heat drops to 55 %: find shade) or the part is **broken** (0 % durability: repair it with scrap). See [Parts and Upgrades](Parts-and-Upgrades).

**I keep running out of energy.**
Fit a Solar Panel or Battery Cell, buy Battery cell upgrades, use charge pads, solar masts and energy caches, and turn the headlamp off by day. See [Energy, Heat and Weather](Energy-Heat-and-Weather).

**What happens when I run flat?**
SD-7 is carried to an explored rescue base with a full charge. Nothing is lost, except on Ultra. See [Difficulty](Difficulty).

**I need different legs, but the workbench is far away.**
Pack a **field kit** at a workbench (4 scrap, carry up to 2), then hold **Interact** in the desert to swap one part.

**Something keeps erupting under me in the open desert.**
That is the deep worm: it feels fast wheels and the thruster. Slow down, walk, get onto metal or reach a camp. See [Creatures and Hazards](Creatures-and-Hazards).

**The storm keeps pushing me off things.**
Shelter behind something upwind, or clamp on with Mag-Legs on metal; Spider Legs keep their footing too.

**How do I get more scrap?**
Look around after every storm, take traders' contracts, salvage stunned scrap hunters, load freight on the scrap train once a day, and finish WREN's side jobs. See [Scrap and Trade](Scrap-and-Trade).

**Can I change difficulty mid-game?**
Yes, any time in the pause menu's Settings. See [Difficulty](Difficulty).

**What happens after the ending?**
The game goes on in that slot, the radio goes quiet, and the journal shows a checklist of everything you have not found yet.

## Controls and settings

**Can I play with a controller?**
Yes. Prompts use neutral button names (A, B, X, Y by position), you can rebind everything except Pause and the bug-report shortcut, and switch between controller and keyboard at any time. See [Controls](Controls).

**Holding buttons is hard for me.**
*Settings > Accessibility*: hover, cutting torch, shield and grapple reel can each be press-once toggles.

**In photo mode, B on my controller leaves instead of sinking.**
B is both Throw (which sinks the camera) and Back. Bind Throw to another button if you want to sink with the controller. See [Photo Mode](Photo-Mode).

**The text is too small.**
*Settings > Display... > UI scale* and *Settings > Accessibility > Subtitle size*.

**It runs slowly.**
See [Graphics and Performance](Graphics-and-Performance): lower the render scale first.

**Where are my saves and photos?**
In `%APPDATA%\Godot\app_userdata\ScrappWars` by default. *Settings > Data folder...* shows and moves it.

**How do I report a bug?**
Press **Ctrl+Alt+B**. See [Reporting Bugs](Reporting-Bugs).
