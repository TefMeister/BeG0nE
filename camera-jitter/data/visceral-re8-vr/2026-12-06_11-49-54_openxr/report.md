# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261206-112053.jl`, checked 2026-12-06 11:51. `[measured]`: one VR session.

JITTER in 53 of 53 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 53 of 53 jittery seconds the camera held about as often as the pose repeated; 57% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 1740.71 s; 58.8 pictures, 58.8 pose reads, 58.8 camera writes a second
- turning 53 s, jitter 53 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 53 of 53 jittery seconds the camera held about as often as the pose repeated
- 57% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 58.8 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 58.8 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-06_11-21-02.mp4`; the log starts -8.75 s into it (log clock).
  - jitter 1499-1501s: 150 frames; on screen 17 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_11-49-54_openxr/jitter_1499-1501s_headset/` (sheet.jpg)
  - jitter 1503-1509s: 150 frames; on screen 52 pictures held, 20 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_11-49-54_openxr/jitter_1503-1509s_headset/` (sheet.jpg)
  - jitter 1510-1512s: 150 frames; on screen 40 pictures held, 22 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_11-49-54_openxr/jitter_1510-1512s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-06_11-21-02.mp4`; the log starts -8.75 s into it (log clock).
  - jitter 1499-1501s: 150 frames; on screen 24 pictures held, 11 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_11-49-54_openxr/jitter_1499-1501s_game/` (sheet.jpg)
  - jitter 1503-1509s: 150 frames; on screen 45 pictures held, 14 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_11-49-54_openxr/jitter_1503-1509s_game/` (sheet.jpg)
  - jitter 1510-1512s: 150 frames; on screen 25 pictures held, 11 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_11-49-54_openxr/jitter_1510-1512s_game/` (sheet.jpg)
