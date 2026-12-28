# I26-VR (VirtualDesktopXR(Bundled), real headset)

Log `I26-VR_20261228-091216.jl`, checked 2026-12-28 09:13. `[measured]`: one VR session.

JITTER in 17 of 17 turning seconds. Why: the camera is written 0.00 times per picture: it is renewed less often than pictures are drawn, so some pictures reuse the previous camera (the rate fault).

- quality: **good**
- 52.81 s; 67.5 pictures, 67.5 pose reads, 0.0 camera writes a second
- turning 17 s, jitter 17 s

## Why

- the camera is written 0.00 times per picture: it is renewed less often than pictures are drawn, so some pictures reuse the previous camera (the rate fault)

## Marks the mod left

- 0.0 s: session begun
- 0.14 s: session visible, not focused
- 0.14 s: session focused

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-28_09-07-45.mp4`; the log starts 271.65 s into it (log clock).
  - jitter 4-6s: 150 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/I26-VR/begone-frames/2026-12-28_09-13-09_VirtualDesktopXR(Bundled)/jitter_4-6s_headset/` (sheet.jpg)
  - jitter 7-9s: 150 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/I26-VR/begone-frames/2026-12-28_09-13-09_VirtualDesktopXR(Bundled)/jitter_7-9s_headset/` (sheet.jpg)
  - jitter 10-11s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/I26-VR/begone-frames/2026-12-28_09-13-09_VirtualDesktopXR(Bundled)/jitter_10-11s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_09-07-44.mp4`; the log starts 271.65 s into it (log clock).
  - jitter 4-6s: 150 frames; on screen 11 pictures held, 8 jumped, in `<recordings>/I26-VR/begone-frames/2026-12-28_09-13-09_VirtualDesktopXR(Bundled)/jitter_4-6s_game/` (sheet.jpg)
  - jitter 7-9s: 150 frames; on screen 3 pictures held, 12 jumped, in `<recordings>/I26-VR/begone-frames/2026-12-28_09-13-09_VirtualDesktopXR(Bundled)/jitter_7-9s_game/` (sheet.jpg)
  - jitter 10-11s: 90 frames; on screen 7 pictures held, 13 jumped, in `<recordings>/I26-VR/begone-frames/2026-12-28_09-13-09_VirtualDesktopXR(Bundled)/jitter_10-11s_game/` (sheet.jpg)
