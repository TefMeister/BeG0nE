# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261206-183301.jl`, checked 2026-12-06 18:49. `[measured]`: one VR session.

JITTER in 31 of 35 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 16 of 31 jittery seconds the camera held about as often as the pose repeated; 71% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 955.28 s; 70.5 pictures, 70.5 pose reads, 70.5 camera writes a second
- turning 35 s, jitter 31 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 16 of 31 jittery seconds the camera held about as often as the pose repeated
- 71% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 70.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 70.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-06_18-33-20.mp4`; the log starts -18.43 s into it (log clock).
  - jitter 109-110s: 90 frames; on screen 2 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-48-57_openxr/jitter_109-110s_headset/` (sheet.jpg)
  - jitter 165-167s: 150 frames; on screen 16 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-48-57_openxr/jitter_165-167s_headset/` (sheet.jpg)
  - jitter 169-170s: 90 frames; on screen 8 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-48-57_openxr/jitter_169-170s_headset/` (sheet.jpg)
  - smooth 707-708s: 90 frames; on screen 14 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-48-57_openxr/smooth_707-708s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-06_18-33-19.mp4`; the log starts -18.43 s into it (log clock).
  - jitter 109-110s: 90 frames; on screen 0 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-48-57_openxr/jitter_109-110s_game/` (sheet.jpg)
  - jitter 165-167s: 150 frames; on screen 14 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-48-57_openxr/jitter_165-167s_game/` (sheet.jpg)
  - jitter 169-170s: 90 frames; on screen 5 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-48-57_openxr/jitter_169-170s_game/` (sheet.jpg)
  - smooth 707-708s: 90 frames; on screen 10 pictures held, 11 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-48-57_openxr/smooth_707-708s_game/` (sheet.jpg)
