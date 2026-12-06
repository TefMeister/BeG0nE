# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261206-175447.jl`, checked 2026-12-06 18:19. `[measured]`: one VR session.

JITTER in 20 of 26 turning seconds. Why: 76% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 1424.47 s; 75.0 pictures, 75.0 pose reads, 75.0 camera writes a second
- turning 26 s, jitter 20 s

## Why

- 76% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 75.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 75.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-06_18-05-17.mp4`; the log starts -630.81 s into it (log clock).
  - jitter 1070-1073s: 150 frames; on screen 16 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-18-34_openxr/jitter_1070-1073s_headset/` (sheet.jpg)
  - jitter 1074-1075s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-18-34_openxr/jitter_1074-1075s_headset/` (sheet.jpg)
  - jitter 1080-1083s: 150 frames; on screen 6 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-18-34_openxr/jitter_1080-1083s_headset/` (sheet.jpg)
  - smooth 1075-1076s: 90 frames; on screen 11 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-18-34_openxr/smooth_1075-1076s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-06_18-05-17.mp4`; the log starts -630.81 s into it (log clock).
  - jitter 1070-1073s: 150 frames; on screen 16 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-18-34_openxr/jitter_1070-1073s_game/` (sheet.jpg)
  - jitter 1074-1075s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-18-34_openxr/jitter_1074-1075s_game/` (sheet.jpg)
  - jitter 1080-1083s: 150 frames; on screen 2 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-18-34_openxr/jitter_1080-1083s_game/` (sheet.jpg)
  - smooth 1075-1076s: 90 frames; on screen 7 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-18-34_openxr/smooth_1075-1076s_game/` (sheet.jpg)
