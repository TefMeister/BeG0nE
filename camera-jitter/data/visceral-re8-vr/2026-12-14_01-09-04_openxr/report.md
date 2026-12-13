# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261214-003142.jl`, checked 2026-12-14 01:11. `[measured]`: one VR session.

JITTER in 10 of 10 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 10 of 10 jittery seconds the camera held about as often as the pose repeated; 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 2242.03 s; 73.5 pictures, 73.5 pose reads, 73.5 camera writes a second
- turning 10 s, jitter 10 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 10 of 10 jittery seconds the camera held about as often as the pose repeated
- 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 73.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 73.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-14_00-31-48.mp4`; the log starts -6.57 s into it (log clock).
  - jitter 124-129s: 150 frames; on screen 42 pictures held, 17 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_01-09-04_openxr/jitter_124-129s_headset/` (sheet.jpg)
  - jitter 131-132s: 90 frames; on screen 5 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_01-09-04_openxr/jitter_131-132s_headset/` (sheet.jpg)
  - jitter 134-137s: 150 frames; on screen 39 pictures held, 17 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_01-09-04_openxr/jitter_134-137s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-14_00-31-48.mp4`; the log starts -6.57 s into it (log clock).
  - jitter 124-129s: 150 frames; on screen 36 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_01-09-04_openxr/jitter_124-129s_game/` (sheet.jpg)
  - jitter 131-132s: 90 frames; on screen 5 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_01-09-04_openxr/jitter_131-132s_game/` (sheet.jpg)
  - jitter 134-137s: 150 frames; on screen 37 pictures held, 19 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_01-09-04_openxr/jitter_134-137s_game/` (sheet.jpg)
