# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261214-121236.jl`, checked 2026-12-14 12:19. `[measured]`: one VR session.

JITTER in 5 of 5 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 5 of 5 jittery seconds the camera held about as often as the pose repeated; 72% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 391.84 s; 78.2 pictures, 78.2 pose reads, 78.2 camera writes a second
- turning 5 s, jitter 5 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 5 of 5 jittery seconds the camera held about as often as the pose repeated
- 72% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 78.2 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 78.2 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-14_12-12-48.mp4`; the log starts -11.71 s into it (log clock).
  - jitter 88-93s: 150 frames; on screen 22 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_12-19-08_openxr/jitter_88-93s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-14_12-12-48.mp4`; the log starts -11.71 s into it (log clock).
  - jitter 88-93s: 150 frames; on screen 14 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_12-19-08_openxr/jitter_88-93s_game/` (sheet.jpg)
