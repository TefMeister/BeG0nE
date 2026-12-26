# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20261226-163837.jl`, checked 2026-12-26 16:52. `[measured]`: one VR session.

JITTER in 31 of 495 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 30 of 31 jittery seconds the camera held about as often as the pose repeated; 21% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 817.46 s; 47.9 pictures, 47.2 pose reads, 47.2 camera writes a second
- turning 495 s, jitter 31 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 30 of 31 jittery seconds the camera held about as often as the pose repeated
- 21% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 47.2 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 47.2 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-26_16-38-47.mp4`; the log starts -10.24 s into it (log clock).
  - jitter 201-202s: 90 frames; on screen 35 pictures held, 28 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-26_16-52-14_openxr-headset/jitter_201-202s_headset/` (sheet.jpg)
  - jitter 242-243s: 90 frames; on screen 23 pictures held, 14 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-26_16-52-14_openxr-headset/jitter_242-243s_headset/` (sheet.jpg)
  - jitter 244-245s: 90 frames; on screen 29 pictures held, 21 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-26_16-52-14_openxr-headset/jitter_244-245s_headset/` (sheet.jpg)
  - smooth 11-12s: 90 frames; on screen 16 pictures held, 12 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-26_16-52-14_openxr-headset/smooth_11-12s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-26_16-38-47.mp4`; the log starts -10.24 s into it (log clock).
  - jitter 201-202s: 90 frames; on screen 33 pictures held, 25 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-26_16-52-14_openxr-headset/jitter_201-202s_game/` (sheet.jpg)
  - jitter 242-243s: 90 frames; on screen 3 pictures held, 3 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-26_16-52-14_openxr-headset/jitter_242-243s_game/` (sheet.jpg)
  - jitter 244-245s: 90 frames; on screen 13 pictures held, 6 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-26_16-52-14_openxr-headset/jitter_244-245s_game/` (sheet.jpg)
  - smooth 11-12s: 90 frames; on screen 14 pictures held, 10 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-26_16-52-14_openxr-headset/smooth_11-12s_game/` (sheet.jpg)
