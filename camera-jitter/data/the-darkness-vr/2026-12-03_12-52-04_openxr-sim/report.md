# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261203-124216.jl`, checked 2026-12-03 12:52. `[measured]`: one VR session.

JITTER in 6 of 6 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 6 of 6 jittery seconds the camera held about as often as the pose repeated; 98% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame). Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 588.05 s; 57.7 pictures, 57.7 pose reads, 57.7 camera writes a second
- turning 6 s, jitter 6 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 6 of 6 jittery seconds the camera held about as often as the pose repeated
- 98% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 57.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 57.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-03_12-42-24.mp4`; the log starts -8.24 s into it (log clock).
  - jitter 124-125s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-03_12-52-04_openxr-sim/jitter_124-125s_headset/` (sheet.jpg)
  - jitter 147-148s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-03_12-52-04_openxr-sim/jitter_147-148s_headset/` (sheet.jpg)
  - jitter 255-256s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-03_12-52-04_openxr-sim/jitter_255-256s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-03_12-42-24.mp4`; the log starts -8.24 s into it (log clock).
  - jitter 124-125s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-03_12-52-04_openxr-sim/jitter_124-125s_game/` (sheet.jpg)
  - jitter 147-148s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-03_12-52-04_openxr-sim/jitter_147-148s_game/` (sheet.jpg)
  - jitter 255-256s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-03_12-52-04_openxr-sim/jitter_255-256s_game/` (sheet.jpg)
- ⚠️ the recording broke at 602 s of the log: game closed, so the recording was stopped (not restarted).
