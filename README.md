# BeG0nE

**Tools and mods that remove unwanted features and faults from video games.** Each cure comes in two shapes: a
toolkit for modders, human or AI, that says where to look in a new game and shows the exact code that worked in
each earlier one, and a drop-in fix for gamers, per game, that just needs copying into the game folder.

| Cure | What it removes | Where it stands |
| --- | --- | --- |
| [**Occlusion Drift BeG0nE**](occlusion-drift/) | In VR, a two-handed weapon's aim drifting because the front hand hides the back controller from the headset. The cure: hold the weapon with the left controller just above the right, and the game accepts that as a proper grip. | Shipped inside the [RE Village VR scope](https://github.com/TefMeister/re-village-scope-vr/releases/latest) since its v1.1.1 (2026-10-02). No separate download. |
| [**Camera Jitter/Shake BeG0nE**](camera-jitter/) | The stepped, jittery camera that VR mods written with AI code so often have. First job: find out why. Then a tool for modders, and a jitter-free camera for specific games. | Since 2026-10-08 a mod can log the three moments that matter (pose read, camera written, picture out) and a rider in the background files each VR session's verdict and its cause into `camera-jitter/data/`. Rides along every Lanes session (0.52.0). In daily use: 492 sessions from nine games read so far (2026-12-23), boiled down to 75 patterns in `camera-jitter/knowledge/`. It finds the cause; there is no ready-made cure yet. |
| [**Ghost Hand BeG0nE**](ghost-hand/) | In VR, the gaps between your real hand and the player's hand: lag, offset and sudden jumps that make hand gestures (racking a slide, grabbing, two-handed holds) miss. The tool records both controllers, the game's hands and the weapon every frame and points at where the two part. | Since 2026-10-12 the recorder (`ghosthand.lua`) and its reader ship in Lanes (0.62.0). In daily use: 1,551 reports so far (2026-12-23) from Resident Evil Village, Silent Hill 2, The Darkness, Resident Evil 2, Resident Evil 3 and Hard Reset. |
| [**Flickers BeG0nE**](flickers/) | In VR, parts of the picture flashing wrong for a single frame, like the grass in Resident Evil 4 with REFramework. First it catches the flash and shows what it is; then it shows the frame before in its place. | Since 2026-10-26 the catcher and its reader work, tested with fake flickers on the OpenXR Simulator, as one REFramework plugin file. First real catch in RE4 is next. No download yet. |
| [**Eye Difference BeG0nE**](eye-difference/) | In VR, anything that differs between the left and the right eye: plants or objects drawn in one eye only, one eye darker or tinted, one eye more jagged, the eyes out of line. It reads the Flickers catcher's pictures, takes out the normal 3D shift between the eyes, and says what is left, which eye has it and where. | Built 2026-11-02 and tested on made-up eye pairs (16 checks pass). First real use: the plants seen in one eye only in Resident Evil 4. |

## The tools live in Lanes

Since 2026-10-12 the tools' code (the recorders a mod carries, the rider and the programs that turn a recording into a short report) ships inside the [Lanes plugin](https://github.com/TefMeister/lanes-plugin), in its `begone/` folder, so everyone who installs Lanes has them. This repo keeps what is not code for one PC: the fault and its cure explained, each game's cure, and the reports and knowledge gathered (`<tool>/data/`, `camera-jitter/knowledge/`), which Lanes writes here when `begone = <this clone>` is set.

## How this repo is organised

One folder per cure. Inside each: a `README.md` that explains the fault and the cure in plain words, a
`guide/` for modders, and `games/<game>/` with the code and install notes for each game it has been done in.
`docs/specs/` holds the design notes, `ideas/` the ideas filed for this repo.

## Downloads

A game gets a download only after the cure has been tested in that game and passes its own test, written in
the cure's README. Every download says which game and, where it applies, which VR mod it needs.

The tools and the knowledge they have gathered so far: **[download everything as one zip](https://github.com/TefMeister/BeG0nE/archive/refs/heads/main.zip)** (always the newest copy; no account or Lanes needed). The tools themselves run inside [Lanes](https://github.com/TefMeister/lanes-plugin).

## What this is, and what it is not

- **It is** a set of small add-ons for games, and for games that already have a VR mod. Each one changes one
  thing and nothing else.
- **It is not** a VR mod by itself. Nothing here makes a flat game run in VR.
- **It contains** no game files, only our own code. Every add-on needs a legitimately owned copy of the game.
- Non-commercial fan work. Rights holders can ask for a correction or removal at any time and it will be done.

## Credits

See [CREDITS.md](CREDITS.md).

## History

Started on 2026-09-28 as *VR Super Infinite OCCLUSION DRIFT BeGonE 3000XXL Turbo*, a kit for one fault only.
Renamed BeG0nE on 2026-10-01 when the second cure was added and the repo became the home for all of them.
