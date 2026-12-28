# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-141545.jl`, checked 2026-12-28 14:22. `[measured]`: one VR session.

JITTER in 4 of 4 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 4 of 4 jittery seconds the camera held about as often as the pose repeated; 74% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.71 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 327.18 s; 126.6 pictures, 89.6 pose reads, 125.2 camera writes a second
- turning 4 s, jitter 4 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 4 of 4 jittery seconds the camera held about as often as the pose repeated
- 74% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.71 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 89.6 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 89.6 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_14-16-30.mp4`; the log starts -45.29 s into it (log file made).
  - jitter 240-244s: 150 frames; on screen 15 pictures held, 8 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_14-21-12_openxr-openxr-simulator-runtime/jitter_240-244s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_14-16-30.mp4`; the log starts -45.29 s into it (log file made).
  - jitter 240-244s: 150 frames; on screen 41 pictures held, 24 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_14-21-12_openxr-openxr-simulator-runtime/jitter_240-244s_game/` (sheet.jpg)
