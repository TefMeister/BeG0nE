# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261214-122450.jl`, checked 2026-12-14 13:08. `[measured]`: one VR session.

JITTER in 20 of 20 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 20 of 20 jittery seconds the camera held about as often as the pose repeated; 74% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 2492.43 s; 79.7 pictures, 79.7 pose reads, 79.7 camera writes a second
- turning 20 s, jitter 20 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 20 of 20 jittery seconds the camera held about as often as the pose repeated
- 74% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 79.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 79.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-14_12-25-01.mp4`; the log starts -10.60 s into it (log clock).
  - jitter 239-241s: 150 frames; on screen 13 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-06-23_openxr/jitter_239-241s_headset/` (sheet.jpg)
  - jitter 1713-1714s: 90 frames; on screen 12 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-06-23_openxr/jitter_1713-1714s_headset/` (sheet.jpg)
  - jitter 1717-1719s: 150 frames; on screen 54 pictures held, 22 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-06-23_openxr/jitter_1717-1719s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-14_12-25-01.mp4`; the log starts -10.60 s into it (log clock).
  - jitter 239-241s: 150 frames; on screen 10 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-06-23_openxr/jitter_239-241s_game/` (sheet.jpg)
  - jitter 1713-1714s: 90 frames; on screen 5 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-06-23_openxr/jitter_1713-1714s_game/` (sheet.jpg)
  - jitter 1717-1719s: 150 frames; on screen 44 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-06-23_openxr/jitter_1717-1719s_game/` (sheet.jpg)
