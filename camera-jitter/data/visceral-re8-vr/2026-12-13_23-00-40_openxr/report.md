# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261213-215834.jl`, checked 2026-12-13 23:04. `[measured]`: one VR session.

JITTER in 104 of 115 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 74 of 104 jittery seconds the camera held about as often as the pose repeated; 68% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 3726.66 s; 59.0 pictures, 59.0 pose reads, 59.0 camera writes a second
- turning 115 s, jitter 104 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 74 of 104 jittery seconds the camera held about as often as the pose repeated
- 68% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 59.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 59.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-13_21-58-42.mp4`; the log starts -9.07 s into it (log clock).
  - jitter 72-73s: 90 frames; on screen 6 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-13_23-00-40_openxr/jitter_72-73s_headset/` (sheet.jpg)
  - jitter 78-80s: 150 frames; on screen 10 pictures held, 20 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-13_23-00-40_openxr/jitter_78-80s_headset/` (sheet.jpg)
  - jitter 83-86s: 150 frames; on screen 9 pictures held, 16 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-13_23-00-40_openxr/jitter_83-86s_headset/` (sheet.jpg)
  - smooth 75-76s: 90 frames; on screen 5 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-13_23-00-40_openxr/smooth_75-76s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-13_21-58-42.mp4`; the log starts -9.07 s into it (log clock).
  - jitter 72-73s: 90 frames; on screen 6 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-13_23-00-40_openxr/jitter_72-73s_game/` (sheet.jpg)
  - jitter 78-80s: 150 frames; on screen 8 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-13_23-00-40_openxr/jitter_78-80s_game/` (sheet.jpg)
  - jitter 83-86s: 150 frames; on screen 9 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-13_23-00-40_openxr/jitter_83-86s_game/` (sheet.jpg)
  - smooth 75-76s: 90 frames; on screen 5 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-13_23-00-40_openxr/smooth_75-76s_game/` (sheet.jpg)
