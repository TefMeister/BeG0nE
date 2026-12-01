# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261201-212351.jl`, checked 2026-12-01 21:38. `[measured]`: one VR session.

JITTER in 27 of 541 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 865.28 s; 69.6 pictures, 69.6 pose reads, 69.6 camera writes a second
- turning 541 s, jitter 27 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 69.6 reads a second; untracked 6.4% of the time, longest 21.54 s; 92% of the untracked reads came while the other controller was within 0.3 m
- right: 69.6 reads a second; untracked 7.8% of the time, longest 23.42 s; 76% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-01_21-23-58.mp4`; the log starts -7.50 s into it (log clock).
  - jitter 8-11s: 150 frames; on screen 3 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-38-16_openxr/jitter_8-11s_headset/` (sheet.jpg)
  - jitter 68-69s: 90 frames; on screen 1 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-38-16_openxr/jitter_68-69s_headset/` (sheet.jpg)
  - jitter 77-78s: 90 frames; on screen 2 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-38-16_openxr/jitter_77-78s_headset/` (sheet.jpg)
  - smooth 11-12s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-38-16_openxr/smooth_11-12s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-01_21-23-58.mp4`; the log starts -7.50 s into it (log clock).
  - jitter 8-11s: 150 frames; on screen 5 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-38-16_openxr/jitter_8-11s_game/` (sheet.jpg)
  - jitter 68-69s: 90 frames; on screen 1 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-38-16_openxr/jitter_68-69s_game/` (sheet.jpg)
  - jitter 77-78s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-38-16_openxr/jitter_77-78s_game/` (sheet.jpg)
  - smooth 11-12s: 90 frames; on screen 8 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-38-16_openxr/smooth_11-12s_game/` (sheet.jpg)
