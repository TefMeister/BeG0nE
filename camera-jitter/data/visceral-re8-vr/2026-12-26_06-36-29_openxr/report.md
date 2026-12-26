# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261226-063110.jl`, checked 2026-12-26 06:36. `[measured]`: one VR session.

JITTER in 3 of 3 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 3 of 3 jittery seconds the camera held about as often as the pose repeated; 75% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 318.28 s; 59.7 pictures, 59.7 pose reads, 59.7 camera writes a second
- turning 3 s, jitter 3 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 3 of 3 jittery seconds the camera held about as often as the pose repeated
- 75% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 59.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 59.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-26_06-31-20.mp4`; the log starts -9.62 s into it (log clock).
  - jitter 190-191s: 90 frames; on screen 19 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-36-29_openxr/jitter_190-191s_headset/` (sheet.jpg)
  - jitter 199-201s: 150 frames; on screen 15 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-36-29_openxr/jitter_199-201s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-26_06-31-19.mp4`; the log starts -9.62 s into it (log clock).
  - jitter 190-191s: 90 frames; on screen 18 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-36-29_openxr/jitter_190-191s_game/` (sheet.jpg)
  - jitter 199-201s: 150 frames; on screen 16 pictures held, 11 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-36-29_openxr/jitter_199-201s_game/` (sheet.jpg)
