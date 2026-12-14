# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261214-131615.jl`, checked 2026-12-14 13:32. `[measured]`: one VR session.

JITTER in 24 of 24 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 23 of 24 jittery seconds the camera held about as often as the pose repeated; 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 964.58 s; 77.2 pictures, 77.2 pose reads, 77.2 camera writes a second
- turning 24 s, jitter 24 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 23 of 24 jittery seconds the camera held about as often as the pose repeated
- 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 77.2 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 77.2 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-14_13-16-22.mp4`; the log starts -8.16 s into it (log clock).
  - jitter 155-156s: 90 frames; on screen 9 pictures held, 11 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-32-19_openxr/jitter_155-156s_headset/` (sheet.jpg)
  - jitter 166-168s: 150 frames; on screen 17 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-32-19_openxr/jitter_166-168s_headset/` (sheet.jpg)
  - jitter 190-192s: 150 frames; on screen 58 pictures held, 22 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-32-19_openxr/jitter_190-192s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-14_13-16-22.mp4`; the log starts -8.16 s into it (log clock).
  - jitter 155-156s: 90 frames; on screen 5 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-32-19_openxr/jitter_155-156s_game/` (sheet.jpg)
  - jitter 166-168s: 150 frames; on screen 18 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-32-19_openxr/jitter_166-168s_game/` (sheet.jpg)
  - jitter 190-192s: 150 frames; on screen 48 pictures held, 18 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_13-32-19_openxr/jitter_190-192s_game/` (sheet.jpg)
