# prototype-vr (openxr, VR, headset or simulator not recorded)

Log `prototype-vr_20261203-133733.jl`, checked 2026-12-03 13:44. `[measured]`: one VR session.

JITTER in 3 of 3 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 3 of 3 jittery seconds the camera held about as often as the pose repeated; 99% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 357.06 s; 90.0 pictures, 90.0 pose reads, 974.1 camera writes a second
- turning 3 s, jitter 3 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 3 of 3 jittery seconds the camera held about as often as the pose repeated
- 99% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-03_13-37-44.mp4`; the log starts -10.99 s into it (log file made).
  - jitter 11-12s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-03_13-43-30_openxr/jitter_11-12s_headset/` (sheet.jpg)
  - jitter 35-36s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-03_13-43-30_openxr/jitter_35-36s_headset/` (sheet.jpg)
  - jitter 70-71s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-03_13-43-30_openxr/jitter_70-71s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-03_13-37-44.mp4`; the log starts -10.99 s into it (log file made).
  - jitter 11-12s: 90 frames; on screen 6 pictures held, 2 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-03_13-43-30_openxr/jitter_11-12s_game/` (sheet.jpg)
  - jitter 35-36s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-03_13-43-30_openxr/jitter_35-36s_game/` (sheet.jpg)
  - jitter 70-71s: 90 frames; on screen 21 pictures held, 8 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-03_13-43-30_openxr/jitter_70-71s_game/` (sheet.jpg)
