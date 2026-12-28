# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-143120.jl`, checked 2026-12-28 14:42. `[measured]`: one VR session.

JITTER in 8 of 8 turning seconds. Why: 66% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.60 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 637.25 s; 156.0 pictures, 89.9 pose reads, 155.4 camera writes a second
- turning 8 s, jitter 8 s

## Why

- 66% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.60 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 89.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 89.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_14-31-43.mp4`; the log starts -22.41 s into it (log file made).
  - jitter 164-172s: 150 frames; on screen 48 pictures held, 17 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_14-41-58_openxr-openxr-simulator-runtime/jitter_164-172s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_14-31-43.mp4`; the log starts -22.41 s into it (log file made).
  - jitter 164-172s: 150 frames; on screen 52 pictures held, 41 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_14-41-58_openxr-openxr-simulator-runtime/jitter_164-172s_game/` (sheet.jpg)
