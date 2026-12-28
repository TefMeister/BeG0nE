# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-112146.jl`, checked 2026-12-28 11:26. `[measured]`: one VR session.

JITTER in 9 of 9 turning seconds. Why: 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.54 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 275.12 s; 171.4 pictures, 90.0 pose reads, 170.0 camera writes a second
- turning 9 s, jitter 9 s

## Why

- 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.54 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_11-21-53.mp4`; the log starts -7.90 s into it (log file made).
  - jitter 134-143s: 150 frames; on screen 24 pictures held, 9 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-26-21_openxr-openxr-simulator-runtime/jitter_134-143s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_11-21-53.mp4`; the log starts -7.90 s into it (log file made).
  - jitter 134-143s: 150 frames; on screen 15 pictures held, 0 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-26-21_openxr-openxr-simulator-runtime/jitter_134-143s_game/` (sheet.jpg)
