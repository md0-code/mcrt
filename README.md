# M-CRT preset for MiSTer

A MiSTer FPGA video processing preset that reproduces the look of the
[m-crt](https://github.com/md0-code/m-crt) shader as closely as the MiSTer scaler allows.

## What it reproduces

| m-crt feature | MiSTer preset |
|---|---|
| Nearest-neighbour image with soft 3x3 gaussian edges (blur 0.8) | Custom horizontal and vertical polyphase filters |
| Subtle 5% scanlines | Folded into the vertical filter, locked to source lines |
| Gamma 0.8 | Custom gamma curve |
| Faint 3-column stripe | Its average brightness is folded into the gamma curve (the stripe itself is finer than the shadow mask can reproduce) |
| Curvature, overscan, vignette, rounded corners, monochrome modes | Not possible: the MiSTer video pipeline has no geometry or per-position effects |

Default tuning: 720p HDMI output and 240-line cores (the common 3x case).

## Install

Copy the contents of `dist/` to the root of the MiSTer SD card (`/media/fat`), or upload over SSH:

```
pip install paramiko
python tools/deploy.py --host <mister-ip>
```

On the MiSTer, open the OSD for a core, go to **Video Processing → Load preset** and pick **M-CRT**.
To apply it to every core by default, add this to `MiSTer.ini`:

```
preset_default=M-CRT
```

## Rebuilding for another output resolution

```
python tools/build.py --output-height 1080 --source-height 240
```

Options: `--output-height` (HDMI output lines), `--source-height` (typical core lines), `--aspect` (game viewport aspect,
default 4:3). The files are regenerated in `dist/`.
