# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261216-220708.jl`, checked 2026-12-16 22:29. `[measured]`: one VR session.

JITTER in 25 of 348 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 14 of 25 jittery seconds the camera held about as often as the pose repeated; 20% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 1298.1 s; 69.8 pictures, 69.8 pose reads, 69.8 camera writes a second
- turning 348 s, jitter 25 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 14 of 25 jittery seconds the camera held about as often as the pose repeated
- 20% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 69.8 reads a second; untracked 72.5% of the time, longest 465.05 s; 96% of the untracked reads came while the other controller was within 0.3 m
- right: 69.8 reads a second; untracked 71.2% of the time, longest 449.47 s; 98% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-16_22-07-21.mp4`; the log starts -13.49 s into it (log clock).
  - jitter 14-15s: 90 frames; on screen 1 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-28-46_openxr/jitter_14-15s_headset/` (sheet.jpg)
  - jitter 17-18s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-28-46_openxr/jitter_17-18s_headset/` (sheet.jpg)
  - jitter 78-80s: 150 frames; on screen 2 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-28-46_openxr/jitter_78-80s_headset/` (sheet.jpg)
  - smooth 22-23s: 90 frames; on screen 1 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-28-46_openxr/smooth_22-23s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-16_22-07-21.mp4`; the log starts -13.49 s into it (log clock).
  - jitter 14-15s: 90 frames; on screen 3 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-28-46_openxr/jitter_14-15s_game/` (sheet.jpg)
  - jitter 17-18s: 90 frames; on screen 4 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-28-46_openxr/jitter_17-18s_game/` (sheet.jpg)
  - jitter 78-80s: 150 frames; on screen 3 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-28-46_openxr/jitter_78-80s_game/` (sheet.jpg)
  - smooth 22-23s: 90 frames; on screen 5 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-28-46_openxr/smooth_22-23s_game/` (sheet.jpg)
