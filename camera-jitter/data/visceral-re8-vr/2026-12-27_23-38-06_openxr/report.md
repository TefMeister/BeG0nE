# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261227-230015.jl`, checked 2026-12-27 23:40. `[measured]`: one VR session.

JITTER in 51 of 840 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 38 of 51 jittery seconds the camera held about as often as the pose repeated; 23% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 2270.99 s; 69.8 pictures, 69.8 pose reads, 69.8 camera writes a second
- turning 840 s, jitter 51 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 38 of 51 jittery seconds the camera held about as often as the pose repeated
- 23% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 69.8 reads a second; untracked 32.6% of the time, longest 169.74 s; 79% of the untracked reads came while the other controller was within 0.3 m
- right: 69.8 reads a second; untracked 26.6% of the time, longest 168.22 s; 96% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-27_23-00-47.mp4`; the log starts -32.40 s into it (log clock).
  - jitter 42-43s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-27_23-38-06_openxr/jitter_42-43s_headset/` (sheet.jpg)
  - jitter 136-137s: 90 frames; on screen 2 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-27_23-38-06_openxr/jitter_136-137s_headset/` (sheet.jpg)
  - jitter 166-167s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-27_23-38-06_openxr/jitter_166-167s_headset/` (sheet.jpg)
  - smooth 33-34s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-27_23-38-06_openxr/smooth_33-34s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-27_23-00-47.mp4`; the log starts -32.40 s into it (log clock).
  - jitter 42-43s: 90 frames; on screen 7 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-27_23-38-06_openxr/jitter_42-43s_game/` (sheet.jpg)
  - jitter 136-137s: 90 frames; on screen 9 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-27_23-38-06_openxr/jitter_136-137s_game/` (sheet.jpg)
  - jitter 166-167s: 90 frames; on screen 3 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-27_23-38-06_openxr/jitter_166-167s_game/` (sheet.jpg)
  - smooth 33-34s: 90 frames; on screen 7 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-27_23-38-06_openxr/smooth_33-34s_game/` (sheet.jpg)
