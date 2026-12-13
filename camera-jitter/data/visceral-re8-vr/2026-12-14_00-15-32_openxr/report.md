# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261214-000750.jl`, checked 2026-12-14 00:16. `[measured]`: one VR session.

JITTER in 16 of 18 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 11 of 16 jittery seconds the camera held about as often as the pose repeated; 75% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 461.94 s; 79.5 pictures, 79.5 pose reads, 79.5 camera writes a second
- turning 18 s, jitter 16 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 11 of 16 jittery seconds the camera held about as often as the pose repeated
- 75% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 79.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 79.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-14_00-08-00.mp4`; the log starts -9.88 s into it (log clock).
  - jitter 19-20s: 90 frames; on screen 5 pictures held, 11 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-15-32_openxr/jitter_19-20s_headset/` (sheet.jpg)
  - jitter 22-23s: 90 frames; on screen 4 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-15-32_openxr/jitter_22-23s_headset/` (sheet.jpg)
  - jitter 26-29s: 150 frames; on screen 12 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-15-32_openxr/jitter_26-29s_headset/` (sheet.jpg)
  - smooth 20-21s: 90 frames; on screen 10 pictures held, 24 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-15-32_openxr/smooth_20-21s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-14_00-08-00.mp4`; the log starts -9.88 s into it (log clock).
  - jitter 19-20s: 90 frames; on screen 4 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-15-32_openxr/jitter_19-20s_game/` (sheet.jpg)
  - jitter 22-23s: 90 frames; on screen 4 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-15-32_openxr/jitter_22-23s_game/` (sheet.jpg)
  - jitter 26-29s: 150 frames; on screen 8 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-15-32_openxr/jitter_26-29s_game/` (sheet.jpg)
  - smooth 20-21s: 90 frames; on screen 7 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-15-32_openxr/smooth_20-21s_game/` (sheet.jpg)
