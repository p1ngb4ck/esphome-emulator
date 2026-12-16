# esphome-emulator

## Purpose
`emulator`: a game emulator app for the ESP32-P4 - NES, Game Boy / Color, Master System / Game Gear, PC Engine, Lynx,
MSX, Game & Watch, SNES and Mega Drive. Games are files on a storage; the picture goes in one PPA pass straight into
the display's frame buffer, the sound to an ESPHome speaker; HID gamepads, keyboards or the touchscreen play. Save
states, several players and a network link between two devices are built in.

## How it works
`emulator.start` loads a game file from a storage and runs its core (from Retro-Go). Every frame is scaled in one
non-blocking PPA pass into the rows of LVGL's `video_output` canvas; the scale steps down by the measured pass time.
Systems whose native picture does not fit the screen at `min_scale` are left out at build time. Keys come from HID
inputs and LVGL's key bindings, the sound goes to a `speaker`, save files and states go through the storage worker.

## Quick start
Chips: ESP32-P4

Needs: [esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display),
[esphome-hid](https://github.com/p1ngb4ck/esphome-hid),
[esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface),
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform),
[esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers) (`esp_ldo`)

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-emulator@main
    components: [emulator]
  - {source: github://p1ngb4ck/esphome-mipi-display@main, components: [display, lvgl, mipi, mipi_dsi]}
  - {source: github://p1ngb4ck/esphome-hid@main, components: [hid]}
  - {source: github://p1ngb4ck/esphome-storage-interface@main, components: [storage]}
  - {source: github://p1ngb4ck/esphome-esp32-platform@main, components: [esp32]}
  - {source: github://p1ngb4ck/esphome-storage-drivers@main, components: [esp_ldo]}
esp_ldo: [{channel: 3, voltage: 2.5V}]
storage:
display:
  - {platform: mipi_dsi, id: dsi_display, model: JC1060P470, enable_pin: GPIO22}
lvgl:
  id: lvgl_main
  displays: [dsi_display]
  video_output: {canvases: [video_canvas]}
  widgets:
    - canvas: {id: video_canvas, width: 1024, height: 600, external_buffer: true}
emulator: {lvgl_id: lvgl_main, systems: {nes: /sdcard/games/nes}}
```

Use your board's pins and display model; the games folder lies on a mounted storage (e.g. `sd_storage` of
esphome-storage-drivers). Sound: `speaker:`; input: `hid_ids:` (esphome-usb-drivers, esphome-bluetooth).

## Main options
| Option | What it does | Default |
|---|---|---|
| [`lvgl_id`][o-emu] | the LVGL instance whose display's video output shows the game | required |
| [`systems`][o-emu] | systems built in, each with its game folder (`nes`, `gb`, `snes`, `md` ...) | required |
| [`min_scale`][o-emu] | smallest scale a system may need on this screen (systems below are left out) | `1.0` |
| [`speaker`][o-emu] | the sound output | - |
| [`hid_ids`][o-emu] | HID inputs that play | `[]` |
| [`keys` / `menu_keys`][o-emu] | keys per button / keys that open the in-game menu | per button / `[BUTTON_11]` |
| [`close_action`][o-emu] | key binding action that ends the game when held | `home` |
| [`link`][o-emu] | two devices linked over the network (`port`, `peers`) | - |
| [`emulator.start`][o-act] | start a game file (`path`); further actions: stop, pause, save / load state, players | - |

[o-emu]: CONFIGURATION.md#emulator
[o-act]: CONFIGURATION.md#actions

## Catalog
Components (folder on `main` - options):
- [`emulator`](https://github.com/p1ngb4ck/esphome-emulator/tree/main/components/emulator) -
  [emulator][o-emu], [actions][o-act]

Branches:
- [main](https://github.com/p1ngb4ck/esphome-emulator/tree/main) (the whole topic)
- [pr/emulator](https://github.com/p1ngb4ck/esphome-emulator/tree/pr/emulator)
- [pr/emulator-close](https://github.com/p1ngb4ck/esphome-emulator/tree/pr/emulator-close)
- [pr/emulator-close-action](https://github.com/p1ngb4ck/esphome-emulator/tree/pr/emulator-close-action)

Needed topic repos:
- [esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display): `display`, `lvgl`, `mipi`, `mipi_dsi`
  (DSI scanout, LVGL).
- [esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video): `pr/display-video-output-rows`, the video output
  the picture is drawn into.
- [esphome-hid](https://github.com/p1ngb4ck/esphome-hid): `hid` (input, LVGL key bindings).
- [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface): `storage` (games, saves).
- [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform): `esp32` (IDF component override
  path, `LOOP_TASK_CORE`).
- [esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers): `esp_ldo` (with `mipi_dsi`),
  `sd_storage` for the games folder.
- Input sources: [esphome-usb-drivers](https://github.com/p1ngb4ck/esphome-usb-drivers) (`usb_hid`),
  [esphome-bluetooth](https://github.com/p1ngb4ck/esphome-bluetooth) (`bt_hid`, `ble_client_hid`).
- Sound: [esphome-audio](https://github.com/p1ngb4ck/esphome-audio) (`speaker`).

All topics together: `github://p1ngb4ck/esphome@dev`.

---

# Detailed version

`emulator`: a game emulator app for the ESP32-P4 - NES, Game Boy / Color, Master System / Game Gear, PC Engine,
Lynx, MSX, Game & Watch, SNES and Mega Drive. Games are files on a storage; the picture is scaled by the P4's PPA in
one pass straight into the display's frame buffer, the sound goes to an ESPHome speaker, and any HID input (USB or
Bluetooth gamepads, keyboards) or the touchscreen plays. Save states, several players and a network link between two
devices are built in.

Base: ESPHome `dev` at `994a87176f`.

## Examples

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-emulator@main
    components: [emulator]
  - {source: github://p1ngb4ck/esphome-mipi-display@main, components: [display, lvgl, mipi, mipi_dsi]}
  - {source: github://p1ngb4ck/esphome-hid@main, components: [hid]}
  - {source: github://p1ngb4ck/esphome-storage-interface@main, components: [storage]}
  - {source: github://p1ngb4ck/esphome-esp32-platform@main, components: [esp32]}

emulator:
  lvgl_id: lvgl_main
  speaker: main_speaker
  hid_ids: [gamepad]
  systems:
    nes: /sdcard/games/nes
    gb: /sdcard/games/gb
    md: /sdcard/games/md

button:
  - platform: template
    name: Start game
    on_press:
      - emulator.start:
          path: /sdcard/games/nes/game.nes
```

This part alone does not build: `lvgl_main` must be an `lvgl` with a `video_output` canvas (`external_buffer:
true`) on a `mipi_dsi` display, `storage:` must be configured and `/sdcard` mounted, `main_speaker` and `gamepad` are
the ids of your speaker and HID input. The Quick start above has the display / lvgl / storage part.

Needs a MIPI DSI display with scanout (esphome-mipi-display, `pr/mipi-dsi-scanout`), LVGL's video output
(esphome-esp-video, `pr/display-video-output-rows`), `hid` (esphome-hid), `storage` (esphome-storage-interface) and
`esp32` (esphome-esp32-platform). Only the systems listed are built in.

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every option - systems and their folders, scaling, keys and menu keys,
players, the network link, save states, the close gesture, all actions and triggers.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `994a87176f`.
Per branch: change; needs; chips.

- `pr/emulator`: `emulator`: the game emulator app - one non-blocking PPA pass per frame into the video output's
  rows, the scale stepped down by the measured pass time (kept per system), systems gated by the screen size at
  build time (`min_scale`), keys through LVGL's key bindings, save files / states through the storage worker,
  players, link; needs `pr/display-video-output-rows`
  ([esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video)), `pr/mipi-dsi-scanout`
  ([esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display)), `pr/lvgl-hid-input`
  ([esphome-hid](https://github.com/p1ngb4ck/esphome-hid)), `pr/storage`
  ([esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface)),
  `pr/esp32-idf-component-override-path` and `pr/esp32-loop-task-core`
  ([esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform)); P4.
- `pr/emulator-close`: the close gesture - the close key held or two fingers held (`touchscreen_id`) ends the game;
  needs `pr/emulator`; P4.
- `pr/emulator-close-action`: the close gesture a configured key binding (`close_action`, default `home`); needs
  `pr/emulator-close`; P4.

All topics together: `github://p1ngb4ck/esphome@dev`. `external_components` replaces components only; the ESPHome
core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).
- Third-party code keeps its own licence:
  - `emulator/emu/`: the emulator cores under their own licences, in each core's folder - nofrendo, gnuboy, SMS Plus,
    PCE-GO (GPL-2.0), Gwenesis, LCD-Game-Emulator (GPL-3.0), Handy (zlib-style), fMSX and Snes9x (their own licences,
    which do not allow commercial use). A firmware that includes a core is bound by that core's licence.

## Thanks

The emulator cores come from [Retro-Go](https://github.com/ducalex/retro-go) by Alex Duchesne and its contributors,
and the cores' own authors: nofrendo (Matthew Conte), gnuboy (Laguna, Gilgamesh), SMS Plus (Charles MacDonald),
PCE-GO / HuExpress, Handy (K. Wilkins), fMSX (Marat Fayzullin), Snes9x (Gary Henderson, Jerremy Koot and the Snes9x
team), Gwenesis and LCD-Game-Emulator (bzhxx). Thank you all - decades of emulation work made this possible. Each
core keeps its licence file in `esphome/components/emulator/emu`. Everyone this project builds on:
[ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Every branch holds only this topic's components in `components/` (for `external_components`); the ESPHome core and every other component come from the installed ESPHome or from the topic repos named above. Each `pr/` branch holds one part of this topic and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

- `pr/emulator`: `pr/display-video-output-rows` of p1ngb4ck/esphome-esp-video, `pr/storage` of
  p1ngb4ck/esphome-storage-interface (as its `BRANCH.md` says today); the code also needs `pr/mipi-dsi-scanout` of
  p1ngb4ck/esphome-mipi-display, `pr/lvgl-hid-input` of p1ngb4ck/esphome-hid, `pr/esp32-idf-component-override-path`
  and `pr/esp32-loop-task-core` of p1ngb4ck/esphome-esp32-platform (see Branches)
- `pr/emulator-close`: `pr/emulator`
- `pr/emulator-close-action`: `pr/emulator-close`
