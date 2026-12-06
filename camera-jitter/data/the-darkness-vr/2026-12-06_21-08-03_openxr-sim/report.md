# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261206-210549.jl`, checked 2026-12-06 21:08. `[measured]`: one VR session.

JITTER in 2 of 2 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 2 of 2 jittery seconds the camera held about as often as the pose repeated; 85% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame). Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 134.24 s; 59.4 pictures, 59.4 pose reads, 59.4 camera writes a second
- turning 2 s, jitter 2 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 2 of 2 jittery seconds the camera held about as often as the pose repeated
- 85% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 59.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 59.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-06_21-06-01.mp4`; the log starts -11.76 s into it (log clock).
  - jitter 18-19s: 90 frames; on screen 9 pictures held, 3 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-06_21-08-03_openxr-sim/jitter_18-19s_headset/` (sheet.jpg)
  - jitter 29-30s: 90 frames; on screen 5 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-06_21-08-03_openxr-sim/jitter_29-30s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-06_21-06-01.mp4`; the log starts -11.76 s into it (log clock).
  - jitter 18-19s: 90 frames; on screen 7 pictures held, 3 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-06_21-08-03_openxr-sim/jitter_18-19s_game/` (sheet.jpg)
  - jitter 29-30s: 90 frames; on screen 4 pictures held, 1 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-06_21-08-03_openxr-sim/jitter_29-30s_game/` (sheet.jpg)
