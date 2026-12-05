# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261205-225925.jl`, checked 2026-12-05 23:14. `[measured]`: one VR session.

JITTER in 41 of 41 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 41 of 41 jittery seconds the camera held about as often as the pose repeated; 72% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 845.71 s; 57.7 pictures, 57.7 pose reads, 57.7 camera writes a second
- turning 41 s, jitter 41 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 41 of 41 jittery seconds the camera held about as often as the pose repeated
- 72% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 57.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 57.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-05_22-59-35.mp4`; the log starts -10.61 s into it (log clock).
  - jitter 184-186s: 150 frames; on screen 15 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-05_23-13-31_openxr/jitter_184-186s_headset/` (sheet.jpg)
  - jitter 187-188s: 90 frames; on screen 11 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-05_23-13-31_openxr/jitter_187-188s_headset/` (sheet.jpg)
  - jitter 189-192s: 150 frames; on screen 35 pictures held, 27 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-05_23-13-31_openxr/jitter_189-192s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-05_22-59-35.mp4`; the log starts -10.61 s into it (log clock).
  - jitter 184-186s: 150 frames; on screen 17 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-05_23-13-31_openxr/jitter_184-186s_game/` (sheet.jpg)
  - jitter 187-188s: 90 frames; on screen 14 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-05_23-13-31_openxr/jitter_187-188s_game/` (sheet.jpg)
  - jitter 189-192s: 150 frames; on screen 30 pictures held, 22 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-05_23-13-31_openxr/jitter_189-192s_game/` (sheet.jpg)
