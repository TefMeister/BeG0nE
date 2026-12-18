# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261218-145406.jl`, checked 2026-12-18 15:51. `[measured]`: one VR session.

JITTER in 58 of 65 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 43 of 58 jittery seconds the camera held about as often as the pose repeated; 67% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 3326.92 s; 63.8 pictures, 63.8 pose reads, 63.8 camera writes a second
- turning 65 s, jitter 58 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 43 of 58 jittery seconds the camera held about as often as the pose repeated
- 67% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 63.8 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 63.8 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-18_14-54-15.mp4`; the log starts -10.04 s into it (log clock).
  - jitter 235-237s: 150 frames; on screen 4 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_15-49-33_openxr/jitter_235-237s_headset/` (sheet.jpg)
  - jitter 244-255s: 150 frames; on screen 34 pictures held, 18 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_15-49-33_openxr/jitter_244-255s_headset/` (sheet.jpg)
  - jitter 285-286s: 90 frames; on screen 12 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_15-49-33_openxr/jitter_285-286s_headset/` (sheet.jpg)
  - smooth 233-234s: 90 frames; on screen 17 pictures held, 19 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_15-49-33_openxr/smooth_233-234s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-18_14-54-15.mp4`; the log starts -10.04 s into it (log clock).
  - jitter 235-237s: 150 frames; on screen 2 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_15-49-33_openxr/jitter_235-237s_game/` (sheet.jpg)
  - jitter 244-255s: 150 frames; on screen 31 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_15-49-33_openxr/jitter_244-255s_game/` (sheet.jpg)
  - jitter 285-286s: 90 frames; on screen 12 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_15-49-33_openxr/jitter_285-286s_game/` (sheet.jpg)
  - smooth 233-234s: 90 frames; on screen 11 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_15-49-33_openxr/smooth_233-234s_game/` (sheet.jpg)
