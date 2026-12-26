# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261226-043307.jl`, checked 2026-12-26 06:29. `[measured]`: one VR session.

JITTER in 20 of 20 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 20 of 20 jittery seconds the camera held about as often as the pose repeated; 68% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 6257.39 s; 55.3 pictures, 55.3 pose reads, 55.3 camera writes a second
- turning 20 s, jitter 20 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 20 of 20 jittery seconds the camera held about as often as the pose repeated
- 68% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 55.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 55.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-26_04-33-14.mp4`; the log starts -6.80 s into it (log clock).
  - jitter 2519-2528s: 150 frames; on screen 21 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-17-25_openxr/jitter_2519-2528s_headset/` (sheet.jpg)
  - jitter 2529-2530s: 90 frames; on screen 12 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-17-25_openxr/jitter_2529-2530s_headset/` (sheet.jpg)
  - jitter 2534-2536s: 150 frames; on screen 17 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-17-25_openxr/jitter_2534-2536s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-26_04-33-14.mp4`; the log starts -6.80 s into it (log clock).
  - jitter 2519-2528s: 150 frames; on screen 19 pictures held, 14 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-17-25_openxr/jitter_2519-2528s_game/` (sheet.jpg)
  - jitter 2529-2530s: 90 frames; on screen 18 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-17-25_openxr/jitter_2529-2530s_game/` (sheet.jpg)
  - jitter 2534-2536s: 150 frames; on screen 19 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-26_06-17-25_openxr/jitter_2534-2536s_game/` (sheet.jpg)
