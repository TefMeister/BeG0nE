# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20261201-012614.jl`, checked 2026-12-01 01:45. `[measured]`: one VR session.

JITTER in 23 of 456 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 1141.45 s; 56.7 pictures, 56.0 pose reads, 56.0 camera writes a second
- turning 456 s, jitter 23 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 56.0 reads a second; untracked 57.1% of the time, longest 293.27 s; 90% of the untracked reads came while the other controller was within 0.3 m
- right: 56.0 reads a second; untracked 56.5% of the time, longest 508.24 s; 91% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-01_01-26-24.mp4`; the log starts -10.46 s into it (log clock).
  - jitter 141-142s: 90 frames; on screen 23 pictures held, 24 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-45-15_openxr-headset/jitter_141-142s_headset/` (sheet.jpg)
  - jitter 328-329s: 90 frames; on screen 24 pictures held, 17 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-45-15_openxr-headset/jitter_328-329s_headset/` (sheet.jpg)
  - jitter 354-355s: 90 frames; on screen 20 pictures held, 20 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-45-15_openxr-headset/jitter_354-355s_headset/` (sheet.jpg)
  - smooth 17-18s: 90 frames; on screen 18 pictures held, 3 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-45-15_openxr-headset/smooth_17-18s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-01_01-26-24.mp4`; the log starts -10.46 s into it (log clock).
  - jitter 141-142s: 90 frames; on screen 12 pictures held, 3 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-45-15_openxr-headset/jitter_141-142s_game/` (sheet.jpg)
  - jitter 328-329s: 90 frames; on screen 10 pictures held, 12 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-45-15_openxr-headset/jitter_328-329s_game/` (sheet.jpg)
  - jitter 354-355s: 90 frames; on screen 13 pictures held, 10 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-45-15_openxr-headset/jitter_354-355s_game/` (sheet.jpg)
  - smooth 17-18s: 90 frames; on screen 16 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-45-15_openxr-headset/smooth_17-18s_game/` (sheet.jpg)
