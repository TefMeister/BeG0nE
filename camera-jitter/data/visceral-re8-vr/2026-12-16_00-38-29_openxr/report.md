# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261216-001741.jl`, checked 2026-12-16 00:39. `[measured]`: one VR session.

JITTER in 30 of 31 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 21 of 30 jittery seconds the camera held about as often as the pose repeated; 74% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 1248.54 s; 73.7 pictures, 73.7 pose reads, 73.7 camera writes a second
- turning 31 s, jitter 30 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 21 of 30 jittery seconds the camera held about as often as the pose repeated
- 74% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 73.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 73.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-16_00-17-51.mp4`; the log starts -10.85 s into it (log clock).
  - jitter 12-13s: 90 frames; on screen 7 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-38-29_openxr/jitter_12-13s_headset/` (sheet.jpg)
  - jitter 256-258s: 150 frames; on screen 19 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-38-29_openxr/jitter_256-258s_headset/` (sheet.jpg)
  - jitter 271-274s: 150 frames; on screen 30 pictures held, 14 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-38-29_openxr/jitter_271-274s_headset/` (sheet.jpg)
  - smooth 1151-1152s: 90 frames; on screen 12 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-38-29_openxr/smooth_1151-1152s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-16_00-17-51.mp4`; the log starts -10.85 s into it (log clock).
  - jitter 12-13s: 90 frames; on screen 4 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-38-29_openxr/jitter_12-13s_game/` (sheet.jpg)
  - jitter 256-258s: 150 frames; on screen 19 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-38-29_openxr/jitter_256-258s_game/` (sheet.jpg)
  - jitter 271-274s: 150 frames; on screen 29 pictures held, 16 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-38-29_openxr/jitter_271-274s_game/` (sheet.jpg)
  - smooth 1151-1152s: 90 frames; on screen 14 pictures held, 11 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-38-29_openxr/smooth_1151-1152s_game/` (sheet.jpg)
