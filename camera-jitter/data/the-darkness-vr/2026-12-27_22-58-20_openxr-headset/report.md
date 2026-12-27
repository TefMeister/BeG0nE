# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20261227-222146.jl`, checked 2026-12-27 23:00. `[measured]`: one VR session.

JITTER in 60 of 750 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 57 of 60 jittery seconds the camera held about as often as the pose repeated; 22% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 2194.21 s; 52.6 pictures, 52.2 pose reads, 52.2 camera writes a second
- turning 750 s, jitter 60 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 57 of 60 jittery seconds the camera held about as often as the pose repeated
- 22% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 52.2 reads a second; untracked 49.2% of the time, longest 278.34 s; 83% of the untracked reads came while the other controller was within 0.3 m
- right: 52.2 reads a second; untracked 42.9% of the time, longest 284.61 s; 95% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-27_22-22-00.mp4`; the log starts -14.84 s into it (log clock).
  - jitter 75-76s: 90 frames; on screen 21 pictures held, 13 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_22-58-20_openxr-headset/jitter_75-76s_headset/` (sheet.jpg)
  - jitter 87-88s: 90 frames; on screen 22 pictures held, 13 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_22-58-20_openxr-headset/jitter_87-88s_headset/` (sheet.jpg)
  - jitter 160-161s: 90 frames; on screen 8 pictures held, 11 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_22-58-20_openxr-headset/jitter_160-161s_headset/` (sheet.jpg)
  - smooth 15-16s: 90 frames; on screen 25 pictures held, 12 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_22-58-20_openxr-headset/smooth_15-16s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-27_22-22-00.mp4`; the log starts -14.84 s into it (log clock).
  - jitter 75-76s: 90 frames; on screen 11 pictures held, 7 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_22-58-20_openxr-headset/jitter_75-76s_game/` (sheet.jpg)
  - jitter 87-88s: 90 frames; on screen 20 pictures held, 8 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_22-58-20_openxr-headset/jitter_87-88s_game/` (sheet.jpg)
  - jitter 160-161s: 90 frames; on screen 6 pictures held, 4 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_22-58-20_openxr-headset/jitter_160-161s_game/` (sheet.jpg)
  - smooth 15-16s: 90 frames; on screen 15 pictures held, 15 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_22-58-20_openxr-headset/smooth_15-16s_game/` (sheet.jpg)
- ⚠️ the recording broke at 2212 s of the log: game closed, so the recording was stopped (not restarted).
