# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-115922.jl`, checked 2026-12-28 12:01. `[measured]`: one VR session.

JITTER in 11 of 11 turning seconds. Why: 67% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.62 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 109.35 s; 151.9 pictures, 89.9 pose reads, 145.0 camera writes a second
- turning 11 s, jitter 11 s

## Why

- 67% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.62 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 89.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 89.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_11-59-32.mp4`; the log starts -10.64 s into it (log file made).
  - jitter 95-97s: 150 frames; on screen 34 pictures held, 31 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_12-01-11_openxr-openxr-simulator-runtime/jitter_95-97s_headset/` (sheet.jpg)
  - jitter 98-107s: 150 frames; on screen 45 pictures held, 56 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_12-01-11_openxr-openxr-simulator-runtime/jitter_98-107s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_11-59-32.mp4`; the log starts -10.64 s into it (log file made).
  - jitter 95-97s: 150 frames; on screen 28 pictures held, 30 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_12-01-11_openxr-openxr-simulator-runtime/jitter_95-97s_game/` (sheet.jpg)
  - jitter 98-107s: 150 frames; on screen 46 pictures held, 54 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_12-01-11_openxr-openxr-simulator-runtime/jitter_98-107s_game/` (sheet.jpg)
