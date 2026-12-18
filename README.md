# Kabul Spy — English Extended Release for (Commodore 64) 

![Kabul Spy — Extended Edition](telas/capa.png)

**Afghanistan, the 1980s.** Professor Paul Eisenstadt has been captured by the KGB and is being held somewhere in the country. You are the agent tasked with finding him and bringing him back.

It all begins at the entrance to a small airport in Pakistan, with a pistol and some cash in your pocket. On your way to Kabul, you will traverse cities, deserts, forests, caves, and military checkpoints; interact with those you encounter; and meet your contact, Hisrin. Examine everything—hardly anything is there by chance.

A fan-made version, built from the ground up for the Commodore 64, based on Tim Wilson’s 1982 graphic adventure for the Apple II (Sirius Software).

- 115 locations, each featuring its own multicolored bitmap screen
- Full Portuguese-language text (including diacritics) and a command parser (e.g., "TAKE LANTERN," "GIVE MONEY TO GUARD")
- New scenes and puzzles, a 470-point scoring system, and three possible endings
- SID-based music for each region, musical interludes, and sound effects
- Fast-loader for 1541 floppy disks and game-save functionality
- Compatible with PAL and NTSC C64 systems; no hardware expansions required

| | |
|---|---|
| ![Terminal](telas/03_sala_001_terminal.png) | ![Inferno Bar](telas/06_sala_025_bar_inferno.png) |
| ![Church](telas/07_sala_031_igreja.png) | ![MiG](telas/09_sala_055_mig.png) |

## Download

Download `kabulspy-c64-1.2.2.zip` from **[Releases](../../releases/latest)** or from the game's page on **[itch.io](https://asapreta.itch.io/kabul-spy-commodore-64)**. The package includes:

| File | Purpose |
|---|---|
| `discos/kabulspy.d81` | The entire game on a single disk: for emulators, 1581 drives, or SD2IEC |
| `discos/kabulspy_lado1.d64` … `lado5.d64` | The game across 5 sides of 1541-format floppy disks, with a fast loader |
| `discos/kabulspy_lado6.d64` | Save-game disk (for 1541-format floppy disks) |
| `Manual.pdf`, `Etiquetas.pdf` | Game manual and labels for the floppy disks |

## How to play

**In VICE:** Drag and drop `kabulspy.d81` into the x64sc window (or go to File › Smart attach › Autostart). Use warp mode (Alt+W) during loading sequences. **Using 1541 floppy disks (VICE or a real C64):** Keep the accurate drive emulation enabled in VICE, load side 1 using:

LOAD"*",8,1
RUN

When the game prompts you to "Insert disk N," switch to side N and press any key. For physical floppy disks: sides 1 and 2 are on the first disk, 3 and 4 on the second, and 5 and 6 (save files) on the third. Works with Epyx FastLoad.

**SD2IEC or 1581:** Use `kabulspy-en.d81` (the fast loader used for .d64 files requires a real or emulated 1541 drive).

After a mission, press **I** to view a summary of commands, or **J** to play. Use `SAVE` and `RESTORE` to save and load your progress; the RUN/STOP key toggles the sound on and off. Tested in VICE (PAL and NTSC; 1541, 1541-II, and Epyx FastLoad).

**Stuck?** Type HELP in the game; it often provides a hint. If you’re still unable to progress, leave a comment on the [itch.io page](https://asapreta.itch.io/kabul-spy-commodore-64) asking for a hint—or the full solution, if you prefer.

## Credits

Art direction and script for the extended edition: asapreta. Screens generated using ChatGPT. Programming, music, and sound effects: Claude (Anthropic).
Bitfire loader © Tobias Bindhammer (BSD-3); compression by dali/salvador (Emmanuel Marty, zlib); music routine from GoatTracker 2 (Lasse Öörni). Full license information available in [LICENCAS.txt](LICENCAS.txt). Kabul Spy © 1982 Sirius Software, Inc. (original game by Tim Wilson). This is an unofficial, non-profit fan version.

| | |
|---|---|
| ![Terminal](telas/03_sala_001_terminal.png) | ![Bar Inferno](telas/06_sala_025_bar_inferno.png) |
| ![Igreja](telas/07_sala_031_igreja.png) | ![MiG](telas/09_sala_055_mig.png) |


### English

A fan-made, from-scratch Commodore 64 version of Tim Wilson's 1982 Apple II graphic adventure *Kabul Spy*: 115 locations with new multicolor screens, new scenes and puzzles, three endings, SID music and a 1541 fast loader. **The game text is in Portuguese.** Download the ZIP from [Releases](../../releases/latest) or [itch.io](https://asapreta.itch.io/kabul-spy-commodore-64); in VICE, just drag `kabulspy.d81` onto the window. Non-profit fan project.
