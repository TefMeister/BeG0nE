# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-102434.jl`, checked 2026-12-28 10:37. `[measured]`: one VR session.

JITTER in 31 of 31 turning seconds. Why: 28% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.58 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 695.44 s; 163.4 pictures, 90.0 pose reads, 121.7 camera writes a second
- turning 31 s, jitter 31 s

## Why

- 28% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.58 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_10-13-34.mp4`; the log starts 660.05 s into it (log file made).
- **OpenXR Simulator preview**: `begone_second_2026-12-28_10-24-59.mp4`; the log starts -25.33 s into it (log file made).
  - jitter 322-324s: 150 frames; on screen 20 pictures held, 15 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_10-36-10_openxr-openxr-simulator-runtime/jitter_322-324s_headset/` (sheet.jpg)
  - jitter 325-334s: 150 frames; on screen 41 pictures held, 34 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_10-36-10_openxr-openxr-simulator-runtime/jitter_325-334s_headset/` (sheet.jpg)
  - jitter 335-344s: 150 frames; on screen 44 pictures held, 24 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_10-36-10_openxr-openxr-simulator-runtime/jitter_335-344s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_10-13-34.mp4`; the log starts 660.05 s into it (log file made).
- **game window**: `begone_2026-12-28_10-24-59.mp4`; the log starts -25.33 s into it (log file made).
  - jitter 322-324s: 150 frames; on screen 33 pictures held, 10 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_10-36-10_openxr-openxr-simulator-runtime/jitter_322-324s_game/` (sheet.jpg)
  - jitter 325-334s: 150 frames; on screen 16 pictures held, 8 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_10-36-10_openxr-openxr-simulator-runtime/jitter_325-334s_game/` (sheet.jpg)
  - jitter 335-344s: 150 frames; on screen 12 pictures held, 9 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_10-36-10_openxr-openxr-simulator-runtime/jitter_335-344s_game/` (sheet.jpg)
