# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261206-211758.jl`, checked 2026-12-06 21:19. `[measured]`: one VR session.

JITTER in 2 of 2 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 2 of 2 jittery seconds the camera held about as often as the pose repeated; 86% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame). Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 41.42 s; 51.2 pictures, 51.2 pose reads, 51.2 camera writes a second
- turning 2 s, jitter 2 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 2 of 2 jittery seconds the camera held about as often as the pose repeated
- 86% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 51.2 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 51.2 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-06_21-18-04.mp4`; the log starts -7.15 s into it (log clock).
  - jitter 20-21s: 90 frames; on screen 8 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-06_21-18-39_openxr-sim/jitter_20-21s_headset/` (sheet.jpg)
  - jitter 24-25s: 90 frames; on screen 7 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-06_21-18-39_openxr-sim/jitter_24-25s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-06_21-18-04.mp4`; the log starts -7.15 s into it (log clock).
  - jitter 20-21s: 90 frames; on screen 4 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-06_21-18-39_openxr-sim/jitter_20-21s_game/` (sheet.jpg)
  - jitter 24-25s: 90 frames; on screen 6 pictures held, 3 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-06_21-18-39_openxr-sim/jitter_24-25s_game/` (sheet.jpg)
