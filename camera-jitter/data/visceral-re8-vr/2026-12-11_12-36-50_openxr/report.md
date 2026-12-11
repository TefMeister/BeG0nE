# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261211-120844.jl`, checked 2026-12-11 12:38. `[measured]`: one VR session.

JITTER in 3 of 3 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 3 of 3 jittery seconds the camera held about as often as the pose repeated; 68% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 1686.14 s; 67.5 pictures, 67.5 pose reads, 67.5 camera writes a second
- turning 3 s, jitter 3 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 3 of 3 jittery seconds the camera held about as often as the pose repeated
- 68% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 67.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 67.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-11_12-09-04.mp4`; the log starts -20.70 s into it (log clock).
  - jitter 986-989s: 150 frames; on screen 18 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-11_12-36-50_openxr/jitter_986-989s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-11_12-09-04.mp4`; the log starts -20.70 s into it (log clock).
  - jitter 986-989s: 150 frames; on screen 17 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-11_12-36-50_openxr/jitter_986-989s_game/` (sheet.jpg)
