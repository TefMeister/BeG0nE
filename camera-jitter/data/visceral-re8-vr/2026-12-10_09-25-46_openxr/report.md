# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261210-091642.jl`, checked 2026-12-10 09:26. `[measured]`: one VR session.

JITTER in 35 of 35 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 29 of 35 jittery seconds the camera held about as often as the pose repeated; 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 543.88 s; 73.1 pictures, 73.1 pose reads, 73.1 camera writes a second
- turning 35 s, jitter 35 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 29 of 35 jittery seconds the camera held about as often as the pose repeated
- 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 73.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 73.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-10_09-16-52.mp4`; the log starts -9.64 s into it (log clock).
  - jitter 125-128s: 150 frames; on screen 18 pictures held, 24 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_09-25-46_openxr/jitter_125-128s_headset/` (sheet.jpg)
  - jitter 133-135s: 150 frames; on screen 27 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_09-25-46_openxr/jitter_133-135s_headset/` (sheet.jpg)
  - jitter 138-140s: 150 frames; on screen 22 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_09-25-46_openxr/jitter_138-140s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-10_09-16-52.mp4`; the log starts -9.64 s into it (log clock).
  - jitter 125-128s: 150 frames; on screen 13 pictures held, 17 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_09-25-46_openxr/jitter_125-128s_game/` (sheet.jpg)
  - jitter 133-135s: 150 frames; on screen 21 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_09-25-46_openxr/jitter_133-135s_game/` (sheet.jpg)
  - jitter 138-140s: 150 frames; on screen 14 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_09-25-46_openxr/jitter_138-140s_game/` (sheet.jpg)
