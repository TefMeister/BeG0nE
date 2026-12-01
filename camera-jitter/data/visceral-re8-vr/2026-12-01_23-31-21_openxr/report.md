# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261201-231700.jl`, checked 2026-12-01 23:31. `[measured]`: one VR session.

JITTER in 34 of 334 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 860.27 s; 71.8 pictures, 71.8 pose reads, 71.8 camera writes a second
- turning 334 s, jitter 34 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 71.8 reads a second; untracked 78.6% of the time, longest 415.36 s; 99% of the untracked reads came while the other controller was within 0.3 m
- right: 71.8 reads a second; untracked 78.6% of the time, longest 415.1 s; 99% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-01_23-17-09.mp4`; the log starts -8.98 s into it (log clock).
  - jitter 9-13s: 150 frames; on screen 0 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-31-21_openxr/jitter_9-13s_headset/` (sheet.jpg)
  - jitter 14-16s: 150 frames; on screen 0 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-31-21_openxr/jitter_14-16s_headset/` (sheet.jpg)
  - jitter 20-23s: 150 frames; on screen 2 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-31-21_openxr/jitter_20-23s_headset/` (sheet.jpg)
  - smooth 26-27s: 90 frames; on screen 0 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-31-21_openxr/smooth_26-27s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-01_23-17-09.mp4`; the log starts -8.98 s into it (log clock).
  - jitter 9-13s: 150 frames; on screen 15 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-31-21_openxr/jitter_9-13s_game/` (sheet.jpg)
  - jitter 14-16s: 150 frames; on screen 19 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-31-21_openxr/jitter_14-16s_game/` (sheet.jpg)
  - jitter 20-23s: 150 frames; on screen 10 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-31-21_openxr/jitter_20-23s_game/` (sheet.jpg)
  - smooth 26-27s: 90 frames; on screen 8 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-31-21_openxr/smooth_26-27s_game/` (sheet.jpg)
