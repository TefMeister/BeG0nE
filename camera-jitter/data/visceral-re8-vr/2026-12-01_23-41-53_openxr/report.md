# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261201-233711.jl`, checked 2026-12-01 23:42. `[measured]`: one VR session.

JITTER in 14 of 102 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 282.04 s; 71.5 pictures, 71.5 pose reads, 71.5 camera writes a second
- turning 102 s, jitter 14 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 71.5 reads a second; untracked 76.6% of the time, longest 142.66 s; 94% of the untracked reads came while the other controller was within 0.3 m
- right: 71.5 reads a second; untracked 75.0% of the time, longest 133.2 s; 96% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-01_23-37-19.mp4`; the log starts -8.25 s into it (log clock).
  - jitter 10-11s: 90 frames; on screen 1 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-41-53_openxr/jitter_10-11s_headset/` (sheet.jpg)
  - jitter 12-14s: 150 frames; on screen 1 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-41-53_openxr/jitter_12-14s_headset/` (sheet.jpg)
  - jitter 15-16s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-41-53_openxr/jitter_15-16s_headset/` (sheet.jpg)
  - smooth 41-42s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-41-53_openxr/smooth_41-42s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-01_23-37-19.mp4`; the log starts -8.25 s into it (log clock).
  - jitter 10-11s: 90 frames; on screen 8 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-41-53_openxr/jitter_10-11s_game/` (sheet.jpg)
  - jitter 12-14s: 150 frames; on screen 14 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-41-53_openxr/jitter_12-14s_game/` (sheet.jpg)
  - jitter 15-16s: 90 frames; on screen 8 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-41-53_openxr/jitter_15-16s_game/` (sheet.jpg)
  - smooth 41-42s: 90 frames; on screen 6 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-41-53_openxr/smooth_41-42s_game/` (sheet.jpg)
