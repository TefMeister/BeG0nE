# prototype-vr (openxr, VR, headset or simulator not recorded)

Log `prototype-vr_20261203-135157.jl`, checked 2026-12-03 13:55. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 174.54 s; 90.0 pictures, 90.0 pose reads, 472.5 camera writes a second
- turning 1 s, jitter 1 s

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-03_13-52-05.mp4`; the log starts -7.56 s into it (log file made).
  - jitter 33-34s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-03_13-54-52_openxr/jitter_33-34s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-03_13-52-04.mp4`; the log starts -7.56 s into it (log file made).
  - jitter 33-34s: 90 frames; on screen 3 pictures held, 2 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-03_13-54-52_openxr/jitter_33-34s_game/` (sheet.jpg)
