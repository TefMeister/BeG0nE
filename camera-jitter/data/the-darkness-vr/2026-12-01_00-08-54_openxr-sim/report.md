# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261201-000739.jl`, checked 2026-12-01 00:09. `[measured]`: one VR session.

JITTER in 2 of 2 turning seconds. Why: 98% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 75.63 s; 62.0 pictures, 62.0 pose reads, 62.0 camera writes a second
- turning 2 s, jitter 2 s

## Why

- 98% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 62.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 62.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-01_00-07-50.mp4`; the log starts -11.34 s into it (log clock).
  - jitter 22-23s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_00-08-54_openxr-sim/jitter_22-23s_headset/` (sheet.jpg)
  - jitter 60-61s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_00-08-54_openxr-sim/jitter_60-61s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-01_00-07-50.mp4`; the log starts -11.34 s into it (log clock).
  - jitter 22-23s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_00-08-54_openxr-sim/jitter_22-23s_game/` (sheet.jpg)
  - jitter 60-61s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_00-08-54_openxr-sim/jitter_60-61s_game/` (sheet.jpg)
