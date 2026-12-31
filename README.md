# Worms 4: Mayhem Vita

<img src="shot1.png"></img><br>

Port of Worms 4: Mayhem (PS2) for PSVita through a custom static recompiler.

## Features

- 960x544 internal resolution with MSAA 4x.
- Up to 60 FPS with optional framelock at 30 (Disabled by default).
- True widescreen support (Enabled by default).
- Possibility to invert Y axis, separately for the first person view (`Invert Y Axis (Aim)`) and the third person camera (`Invert Y Axis (Movement)`).
- Possibility to disable the rear touchpad for those having ghost inputs with it.

## Special Controls

- L2 / R2 are mapped to the left / right half of the rear touchpad.
- L3 / R3 are mapped to the bottom left / bottom right corners of the touchscreen.
- Tapping the top left corner of the touchscreen opens the port's own options menu.
- Cross / Start skip the videos.

## How to Install

- Install the vpk from the Release tab.
- Place the iso file of `Worms 4: Mayhem (SLES-53096 PAL)` for PS2 named as `worms4.iso` in `ux0:data/worms4`. Other versions of the game are not supported.
- (Optional) Convert the game videos. Without this step, the game will just skip them:
  - Install [Python](https://www.python.org/) 3.8 or newer and [FFmpeg](https://ffmpeg.org/) on your PC.
  - Download [make_movies.py](make_movies.py) and run `python make_movies.py "worms4.iso"`. Add `--language ENGLISH` to convert the videos of a single language only.
  - Copy the resulting `movies` folder in `ux0:data/worms4`.

## Changelog

### v.1.0

- Initial release.

## Credits

- Maxx for the Livearea assets.
