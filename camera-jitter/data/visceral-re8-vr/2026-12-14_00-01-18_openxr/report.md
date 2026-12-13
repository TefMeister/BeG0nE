# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261213-230645.jl`, checked 2026-12-14 00:04. `[measured]`: one VR session.

JITTER in 18 of 18 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 17 of 18 jittery seconds the camera held about as often as the pose repeated; 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 3272.5 s; 60.9 pictures, 60.9 pose reads, 60.9 camera writes a second
- turning 18 s, jitter 18 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 17 of 18 jittery seconds the camera held about as often as the pose repeated
- 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 60.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 60.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-13_23-06-54.mp4`; the log starts -8.46 s into it (log clock).
  - jitter 17-18s: 90 frames; on screen 10 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-01-18_openxr/jitter_17-18s_headset/` (sheet.jpg)
  - jitter 105-106s: 90 frames; on screen 29 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-01-18_openxr/jitter_105-106s_headset/` (sheet.jpg)
  - jitter 181-185s: 150 frames; on screen 33 pictures held, 17 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-01-18_openxr/jitter_181-185s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-13_23-06-53.mp4`; the log starts -8.46 s into it (log clock).
  - jitter 17-18s: 90 frames; on screen 10 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-01-18_openxr/jitter_17-18s_game/` (sheet.jpg)
  - jitter 105-106s: 90 frames; on screen 12 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-01-18_openxr/jitter_105-106s_game/` (sheet.jpg)
  - jitter 181-185s: 150 frames; on screen 30 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_00-01-18_openxr/jitter_181-185s_game/` (sheet.jpg)
