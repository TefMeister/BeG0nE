# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-113603.jl`, checked 2026-12-28 11:50. `[measured]`: one VR session.

JITTER in 39 of 39 turning seconds. Why: 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.53 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 772.05 s; 170.4 pictures, 90.0 pose reads, 168.8 camera writes a second
- turning 39 s, jitter 39 s

## Why

- 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.53 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_11-36-13.mp4`; the log starts -11.02 s into it (log file made).
  - jitter 69-75s: 150 frames; on screen 24 pictures held, 23 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-48-55_openxr-openxr-simulator-runtime/jitter_69-75s_headset/` (sheet.jpg)
  - jitter 79-87s: 150 frames; on screen 22 pictures held, 31 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-48-55_openxr-openxr-simulator-runtime/jitter_79-87s_headset/` (sheet.jpg)
  - jitter 290-300s: 150 frames; on screen 25 pictures held, 29 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-48-55_openxr-openxr-simulator-runtime/jitter_290-300s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_11-36-13.mp4`; the log starts -11.02 s into it (log file made).
  - jitter 69-75s: 150 frames; on screen 12 pictures held, 22 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-48-55_openxr-openxr-simulator-runtime/jitter_69-75s_game/` (sheet.jpg)
  - jitter 79-87s: 150 frames; on screen 15 pictures held, 22 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-48-55_openxr-openxr-simulator-runtime/jitter_79-87s_game/` (sheet.jpg)
  - jitter 290-300s: 150 frames; on screen 12 pictures held, 16 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-48-55_openxr-openxr-simulator-runtime/jitter_290-300s_game/` (sheet.jpg)
