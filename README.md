# altSponsors — Tildagon App

*Messages from our alternate valued partners.*

A light-hearted fork of the EMF Camp sponsor-logos app that shows a slideshow of
spoof/fictional sponsors instead of the real ones. Built for the Tildagon badge.

## Sponsors

| Sponsor | Background |
|---------|------------|
| Hal 9000 Sensortec | black |
| Brawndo | white |
| Initech | white |
| Ellingson Mineral | black |
| Tejón Coffee | white |
| Bleepie Paging | black |

## Features

- Fullscreen logo slideshow with crossfade transitions (the background colour
  crossfades too).
- Auto-advances every 4 seconds, or use the buttons to navigate manually.
- Each logo is shown on a black **or** white screen to match its artwork, and is
  scaled to fill the round display without clipping.
- IMU mode (press OK to toggle) — rotate the badge to cycle through logos; the
  display counter-rotates to keep the logo upright.

## Controls

| Button | Action |
|--------|--------|
| Left / Right / Up / Down | Previous / next logo |
| OK | Toggle IMU (tilt-to-select) mode |
| Cancel | Exit to launcher |

## Deploy to the badge

You need [mpremote](https://docs.micropython.org/en/latest/reference/mpremote.html):

```
pipx install mpremote
```

Connect your Tildagon over USB and run:

```
./deploy.sh
```

Or specify a serial port explicitly:

```
./deploy.sh /dev/cu.usbmodem83101
```

This copies `app.py`, `metadata.json`, `tildagon.toml` and the `logos/` folder to
`/apps/sammachin_altSponsors/` and resets the badge. The app then appears in the
launcher under the **Badge** category as **altSponsors**.

## Adding or changing logos

Logos live in `logos/` as JPEGs and are listed in the `_SPONSORS` manifest near the
top of `app.py`:

```python
# (name, filename, width, height, dark_bg)
_SPONSORS = [
    ("Hal 9000 Sensortec", "hal_9000.jpg", 240, 49, True),
    ...
]
```

- `width` / `height` are the image's pixel dimensions — they only need to give the
  correct **aspect ratio**, which the app uses to scale the logo to fill the round
  screen.
- `dark_bg` is `True` for logos whose artwork has a black background (shown on a
  black screen) and `False` for logos on white.

For the cleanest result on the circular display, pre-process source images so the
artwork fills the frame and the background is pure black (`#000000`) or pure white
(`#ffffff`) to match its `dark_bg` setting.
