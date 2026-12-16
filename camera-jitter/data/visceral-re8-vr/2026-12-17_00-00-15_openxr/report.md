# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261216-234116.jl`, checked 2026-12-17 00:01. `[measured]`: one VR session.

JITTER in 30 of 334 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 21 of 30 jittery seconds the camera held about as often as the pose repeated; 24% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 1139.25 s; 71.0 pictures, 71.0 pose reads, 71.0 camera writes a second
- turning 334 s, jitter 30 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 21 of 30 jittery seconds the camera held about as often as the pose repeated
- 24% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 71.0 reads a second; untracked 79.5% of the time, longest 719.04 s; 100% of the untracked reads came while the other controller was within 0.3 m
- right: 71.0 reads a second; untracked 80.1% of the time, longest 717.3 s; 99% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-16_23-41-26.mp4`; the log starts -9.68 s into it (log clock).
  - jitter 12-16s: 150 frames; on screen 0 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_00-00-15_openxr/jitter_12-16s_headset/` (sheet.jpg)
  - jitter 69-70s: 90 frames; on screen 1 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_00-00-15_openxr/jitter_69-70s_headset/` (sheet.jpg)
  - jitter 119-120s: 90 frames; on screen 2 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_00-00-15_openxr/jitter_119-120s_headset/` (sheet.jpg)
  - smooth 16-17s: 90 frames; on screen 2 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_00-00-15_openxr/smooth_16-17s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-16_23-41-25.mp4`; the log starts -9.68 s into it (log clock).
  - jitter 12-16s: 150 frames; on screen 7 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_00-00-15_openxr/jitter_12-16s_game/` (sheet.jpg)
  - jitter 69-70s: 90 frames; on screen 3 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_00-00-15_openxr/jitter_69-70s_game/` (sheet.jpg)
  - jitter 119-120s: 90 frames; on screen 4 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_00-00-15_openxr/jitter_119-120s_game/` (sheet.jpg)
  - smooth 16-17s: 90 frames; on screen 6 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_00-00-15_openxr/smooth_16-17s_game/` (sheet.jpg)
