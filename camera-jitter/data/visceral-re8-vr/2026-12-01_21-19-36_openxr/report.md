# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261201-211853.jl`, checked 2026-12-01 21:20. `[measured]`: one VR session.

JITTER in 7 of 23 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 43.46 s; 65.6 pictures, 65.6 pose reads, 65.6 camera writes a second
- turning 23 s, jitter 7 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 65.6 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 65.6 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-01_21-19-06.mp4`; the log starts -12.63 s into it (log clock).
  - jitter 40-43s: 150 frames; on screen 2 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-19-36_openxr/jitter_40-43s_headset/` (sheet.jpg)
  - smooth 13-14s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-19-36_openxr/smooth_13-14s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-01_21-19-05.mp4`; the log starts -12.63 s into it (log clock).
  - jitter 40-43s: 150 frames; on screen 7 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-19-36_openxr/jitter_40-43s_game/` (sheet.jpg)
  - smooth 13-14s: 90 frames; on screen 14 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_21-19-36_openxr/smooth_13-14s_game/` (sheet.jpg)
