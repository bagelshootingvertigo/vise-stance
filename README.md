# Stance: a phone app for VI-Stance

An app on the GTA VI phone (VISE 0.5.0 or 0.6.0) for [VI-Stance](https://github.com/embrayage/VI-Stance) by embrayage,
in the style of an air-suspension controller. It comes in addition to VI-Stance's F6 panel, which keeps
working; the VI-Stance plugin itself is not changed.

- **Home:** an air-ride controller. Its screen always shows the car you sit in from the side: a picture
  rendered from the game's own model of that car (see "Car pictures"), its wheels read live from their
  bones, so lowering, lifting and bigger wheels show as they are. A car without a picture is measured
  once with rays and drawn from that. Under the car: three presets (tap A to go there, hold A to save the
  current stance). Below the screen, every part looks the same: two rubber pads of two grey keys, the
  STANCE badge between them, the pad's name on the left and its value on the right. The badge (A, or
  left/right on it) switches the part: Air (ride height), Camber, Track, Wheel size, Wheel width (front pad
  and rear pad, arrow keys: A presses, held it keeps going; left/right step too), Automatic, Sequence and
  Profile (word keys). On a motorbike the badge offers only Wheel size, Wheel width and Profile, and the
  presets do not apply (motorbikes need the VI-Stance plugin from the releases, see "On foot and motorbikes").
- **Automatic:** VI-Stance's Airfit automatic mode: On/Off and the presets for driving, stopped and parked
  (engine off).
- **Sequence:** the order in which the axles move and the duration.
- **Profile:** save, reload, reset all, delete (delete asks a second time).

Controls are the D-pad / arrow keys, A / Enter and B / Backspace or Escape. A controller works when VISE
reads it (XInput, or a DualSense through SDL3); when the app opens, `vise.log` says which controller VISE
reads. Keyboard binds for presets are left out on purpose.
Words follow the game's language (de, en, fr, es, it, pt, pl).

Stance puts its own icon on the phone (`scripts/lib/vise_stance_icon.png`). The phone has room for one
mod icon; with the phone folder (vise-apps) installed, the icon goes into the folder with any other mod app.

**On foot and motorbikes.** VI-Stance 0.8.1-alpha.1 ends the selection when you get out and takes only
four-wheel cars. Two changes, proposed upstream, lift that: the car you left stays selected within 30 m on foot
(embrayage/VI-Stance#2), and motorbikes get wheel size and tire width, front and rear (embrayage/VI-Stance#5;
a motorbike has no plate, so its settings are kept per model). The releases have that VI-Stance plugin as its
own zip (`-plugin`) and together with the app (`-app-plugin`), built from
[bagelshootingvertigo/VI-Stance](https://github.com/bagelshootingvertigo/VI-Stance/tree/onfoot-motorbikes).

## How it works

VI-Stance's plugin writes its status into a 512-byte block (protocol 4) and reads commands from its
panel script's store (`scripts/.data/vi_stance.json`). The app runs in that panel script, beside the panel:

- `ui/vi_stance.luau` is VI-Stance's own UI template (the F6 panel, unchanged) with a few lines that start
  `scripts/lib/vise_stance_app.luau` when it is installed (proposed to VI-Stance as well). It goes in place
  of `plugins/vi-stance/ui/vi_stance.luau`; at startup the plugin fills in its address and session and
  installs it as `scripts/vi_stance.luau`.
- The app sends its commands through the panel's own queue, so F6 and the phone never overwrite each other.

The app sends the same commands as VI-Stance's own panel, so plugin and app must speak the same protocol.
When VI-Stance changes it, the app shows "VI-Stance is not running" until it is updated.

## Install (game closed)

1. VI-Stance 0.8.1-alpha.1 as its README says: `plugins/vi-stance.asi` and `plugins/vi-stance/` into the
   runner folder (`Larp/bin`). Leave out VI-Stance's `scripts/` file; the plugin writes it itself.
2. Download `vise-stance-<version>-app.zip` (or `-app-plugin.zip` for control on foot and motorbikes) from the
   [releases](https://github.com/bagelshootingvertigo/vise-stance/releases)
   and copy the contents of its `bin\` folder into that runner folder, replacing
   `plugins/vi-stance/ui/vi_stance.luau`:
   ```
   bin\plugins\vi-stance\ui\vi_stance.luau
   bin\scripts\lib\vise_stance_app.luau
   bin\scripts\lib\vise_stance_icon.png
   bin\scripts\lib\vise_stance_scan.png
   bin\scripts\lib\vise_stance_cars.luau, vise_stance_cars_1.png ... vise_stance_cars_6.png
   bin\scripts\lib\vise_stance_rims.luau, vise_stance_rimpics.luau, vise_stance_rims_1.png ... vise_stance_rims_3.png
   ```
   VISE's `ui_kit_draw.luau`, `ui_kit_font.luau` and `ui_kit_atlas.png` must be in `scripts/lib/` too (VISE's
   runner bundle has them).
3. In `vise.ini`, set `enable_overlay = true` and `enable_luau_watch = true` (VI-Stance needs both).

From this repository instead of the zip: the same files, but the car and rim pictures are not in the
repository; make them with `tools/carpics/` (see "Car pictures"). Without them every car is drawn from
its scan and the rims plainly.

## Car pictures

The release zip has them. `tools/carpics/` makes them once on your PC, outside the game, from your own game
files. Needs OpenRAGE 0.8.0 (reads the game files, only reading) and Blender 5.3 (portable zip), both
unpacked in one folder (`STANCE_TOOLS`):

    STANCE_TOOLS=<that folder> sh tools/carpics/run_all.sh <GTA VI folder>

It exports the body of every road vehicle, motorbikes and quads included (`export.sh`), renders it from the side, front to the right,
orthographic (`render.py`), and packs the pictures into 2048x2048 atlases with the table the app reads
(`pack.py`): `work/out/` holds the files for `scripts/lib/`, `work/sheets/` one look at each atlas.
A second run only does what is new. Cars OpenRAGE cannot read yet are listed in `work/glb/failed.txt`.
The rims the same way: `sh tools/carpics/rims_all.sh <GTA VI folder>` (`render_rims.py`, `pack_rims.py`,
`rims_table.py`).

## Tests

`tests/stance_test.luau` runs the app against a fake VISE and a fake VI-Stance plugin. The fake plugin
parses the commands file as the real one does and writes the same status block. It loads `ui/vi_stance.luau`, so the
F6 panel runs in it too. Run it with Trailer Hoes' Luau runner and its copy of VISE's UI kit (or VISE's
UI-kit scripts copied to `tests\lib\`):

    ..\vise-trailer\build\tests\luau_runner.exe tests\stance_test.luau scripts\lib ..\vise-trailer\tests\lib

`sh tests/preview.sh <runner> <VISE scripts/lib>` writes `preview.html`, which shows each page as the
tests drew it, with VISE's UI kit atlas.

## License

The app is MIT-licensed ([LICENSE](LICENSE)), as VI-Stance is. The car and rim pictures in the release zip
are made from the game's models and are not covered by that license.

VI-Stance is MIT-licensed (© its authors). This app contains none of VI-Stance's code. It speaks
VI-Stance's documented UI protocol. It is not affiliated with Rockstar Games, Take-Two or any maker
of air-suspension systems.
