# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261216-224516.jl`, checked 2026-12-16 22:52. `[measured]`: one VR session.

JITTER in 6 of 119 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 5 of 6 jittery seconds the camera held about as often as the pose repeated; 28% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 377.92 s; 67.8 pictures, 67.8 pose reads, 67.8 camera writes a second
- turning 119 s, jitter 6 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 5 of 6 jittery seconds the camera held about as often as the pose repeated
- 28% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 67.8 reads a second; untracked 47.0% of the time, longest 127.92 s; 90% of the untracked reads came while the other controller was within 0.3 m
- right: 67.8 reads a second; untracked 46.1% of the time, longest 160.07 s; 91% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-16_22-45-28.mp4`; the log starts -12.06 s into it (log clock).
  - jitter 13-14s: 90 frames; on screen 0 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-51-34_openxr/jitter_13-14s_headset/` (sheet.jpg)
  - jitter 126-127s: 90 frames; on screen 1 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-51-34_openxr/jitter_126-127s_headset/` (sheet.jpg)
  - jitter 270-271s: 90 frames; on screen 0 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-51-34_openxr/jitter_270-271s_headset/` (sheet.jpg)
  - smooth 15-16s: 90 frames; on screen 0 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-51-34_openxr/smooth_15-16s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-16_22-45-28.mp4`; the log starts -12.06 s into it (log clock).
  - jitter 13-14s: 90 frames; on screen 6 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-51-34_openxr/jitter_13-14s_game/` (sheet.jpg)
  - jitter 126-127s: 90 frames; on screen 1 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-51-34_openxr/jitter_126-127s_game/` (sheet.jpg)
  - jitter 270-271s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-51-34_openxr/jitter_270-271s_game/` (sheet.jpg)
  - smooth 15-16s: 90 frames; on screen 9 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_22-51-34_openxr/smooth_15-16s_game/` (sheet.jpg)
