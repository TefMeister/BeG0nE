# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261214-002124.jl`, checked 2026-12-14 00:31. `[measured]`: one VR session.

JITTER in 13 of 15 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 8 of 13 jittery seconds the camera held about as often as the pose repeated; 73% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 554.21 s; 80.5 pictures, 80.5 pose reads, 80.5 camera writes a second
- turning 15 s, jitter 13 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 8 of 13 jittery seconds the camera held about as often as the pose repeated
- 73% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 80.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 80.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-14_00-21-34.mp4`; the log starts -9.93 s into it (log clock).
  - jitter 109-110s: 90 frames; on screen 8 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-30-38_openxr/jitter_109-110s_headset/` (sheet.jpg)
  - jitter 113-115s: 150 frames; on screen 12 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-30-38_openxr/jitter_113-115s_headset/` (sheet.jpg)
  - jitter 162-163s: 90 frames; on screen 7 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-30-38_openxr/jitter_162-163s_headset/` (sheet.jpg)
  - smooth 110-111s: 90 frames; on screen 13 pictures held, 18 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-30-38_openxr/smooth_110-111s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-14_00-21-34.mp4`; the log starts -9.93 s into it (log clock).
  - jitter 109-110s: 90 frames; on screen 4 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-30-38_openxr/jitter_109-110s_game/` (sheet.jpg)
  - jitter 113-115s: 150 frames; on screen 11 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-30-38_openxr/jitter_113-115s_game/` (sheet.jpg)
  - jitter 162-163s: 90 frames; on screen 3 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-30-38_openxr/jitter_162-163s_game/` (sheet.jpg)
  - smooth 110-111s: 90 frames; on screen 8 pictures held, 16 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-30-38_openxr/smooth_110-111s_game/` (sheet.jpg)
