# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261221-233524.jl`, checked 2026-12-22 00:48. `[measured]`: one VR session.

JITTER in 71 of 72 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 65 of 71 jittery seconds the camera held about as often as the pose repeated; 67% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 4052.73 s; 70.4 pictures, 70.4 pose reads, 70.4 camera writes a second
- turning 72 s, jitter 71 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 65 of 71 jittery seconds the camera held about as often as the pose repeated
- 67% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 70.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 70.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-21_23-35-35.mp4`; the log starts -11.47 s into it (log clock).
  - jitter 1719-1720s: 90 frames; on screen 6 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-22_00-42-57_openxr/jitter_1719-1720s_headset/` (sheet.jpg)
  - jitter 1726-1728s: 150 frames; on screen 37 pictures held, 24 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-22_00-42-57_openxr/jitter_1726-1728s_headset/` (sheet.jpg)
  - jitter 1733-1734s: 90 frames; on screen 18 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-22_00-42-57_openxr/jitter_1733-1734s_headset/` (sheet.jpg)
  - smooth 2600-2601s: 90 frames; on screen 12 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-22_00-42-57_openxr/smooth_2600-2601s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-21_23-35-35.mp4`; the log starts -11.47 s into it (log clock).
  - jitter 1719-1720s: 90 frames; on screen 8 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-22_00-42-57_openxr/jitter_1719-1720s_game/` (sheet.jpg)
  - jitter 1726-1728s: 150 frames; on screen 28 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-22_00-42-57_openxr/jitter_1726-1728s_game/` (sheet.jpg)
  - jitter 1733-1734s: 90 frames; on screen 14 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-22_00-42-57_openxr/jitter_1733-1734s_game/` (sheet.jpg)
  - smooth 2600-2601s: 90 frames; on screen 10 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-22_00-42-57_openxr/smooth_2600-2601s_game/` (sheet.jpg)
