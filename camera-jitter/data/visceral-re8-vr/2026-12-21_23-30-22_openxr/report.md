# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261221-224716.jl`, checked 2026-12-21 23:32. `[measured]`: one VR session.

JITTER in 66 of 67 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 49 of 66 jittery seconds the camera held about as often as the pose repeated; 71% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 2586.25 s; 75.5 pictures, 75.5 pose reads, 75.5 camera writes a second
- turning 67 s, jitter 66 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 49 of 66 jittery seconds the camera held about as often as the pose repeated
- 71% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 75.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 75.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-21_22-47-27.mp4`; the log starts -11.13 s into it (log clock).
  - jitter 722-725s: 150 frames; on screen 34 pictures held, 27 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-21_23-30-22_openxr/jitter_722-725s_headset/` (sheet.jpg)
  - jitter 848-857s: 150 frames; on screen 16 pictures held, 14 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-21_23-30-22_openxr/jitter_848-857s_headset/` (sheet.jpg)
  - jitter 858-861s: 150 frames; on screen 20 pictures held, 32 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-21_23-30-22_openxr/jitter_858-861s_headset/` (sheet.jpg)
  - smooth 857-858s: 90 frames; on screen 16 pictures held, 25 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-21_23-30-22_openxr/smooth_857-858s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-21_22-47-27.mp4`; the log starts -11.13 s into it (log clock).
  - jitter 722-725s: 150 frames; on screen 26 pictures held, 17 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-21_23-30-22_openxr/jitter_722-725s_game/` (sheet.jpg)
  - jitter 848-857s: 150 frames; on screen 7 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-21_23-30-22_openxr/jitter_848-857s_game/` (sheet.jpg)
  - jitter 858-861s: 150 frames; on screen 20 pictures held, 18 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-21_23-30-22_openxr/jitter_858-861s_game/` (sheet.jpg)
  - smooth 857-858s: 90 frames; on screen 11 pictures held, 17 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-21_23-30-22_openxr/smooth_857-858s_game/` (sheet.jpg)
