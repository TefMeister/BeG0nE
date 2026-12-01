# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261201-225142.jl`, checked 2026-12-01 23:05. `[measured]`: one VR session.

JITTER in 36 of 309 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 770.37 s; 71.8 pictures, 71.8 pose reads, 71.8 camera writes a second
- turning 309 s, jitter 36 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 71.8 reads a second; untracked 58.1% of the time, longest 177.64 s; 94% of the untracked reads came while the other controller was within 0.3 m
- right: 71.8 reads a second; untracked 56.5% of the time, longest 113.34 s; 97% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-01_22-51-52.mp4`; the log starts -10.59 s into it (log clock).
  - jitter 12-15s: 150 frames; on screen 1 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-04-32_openxr/jitter_12-15s_headset/` (sheet.jpg)
  - jitter 87-88s: 90 frames; on screen 0 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-04-32_openxr/jitter_87-88s_headset/` (sheet.jpg)
  - jitter 92-93s: 90 frames; on screen 0 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-04-32_openxr/jitter_92-93s_headset/` (sheet.jpg)
  - smooth 30-31s: 90 frames; on screen 0 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-04-32_openxr/smooth_30-31s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-01_22-51-52.mp4`; the log starts -10.59 s into it (log clock).
  - jitter 12-15s: 150 frames; on screen 18 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-04-32_openxr/jitter_12-15s_game/` (sheet.jpg)
  - jitter 87-88s: 90 frames; on screen 9 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-04-32_openxr/jitter_87-88s_game/` (sheet.jpg)
  - jitter 92-93s: 90 frames; on screen 0 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-04-32_openxr/jitter_92-93s_game/` (sheet.jpg)
  - smooth 30-31s: 90 frames; on screen 2 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-01_23-04-32_openxr/smooth_30-31s_game/` (sheet.jpg)
