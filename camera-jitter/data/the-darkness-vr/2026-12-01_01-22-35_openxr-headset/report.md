# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20261201-011747.jl`, checked 2026-12-01 01:22. `[measured]`: one VR session.

JITTER in 10 of 158 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 288.37 s; 50.6 pictures, 50.1 pose reads, 50.1 camera writes a second
- turning 158 s, jitter 10 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 50.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 50.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-01_01-17-56.mp4`; the log starts -7.66 s into it (log clock).
  - jitter 30-31s: 90 frames; on screen 27 pictures held, 20 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-22-35_openxr-headset/jitter_30-31s_headset/` (sheet.jpg)
  - jitter 69-70s: 90 frames; on screen 18 pictures held, 15 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-22-35_openxr-headset/jitter_69-70s_headset/` (sheet.jpg)
  - jitter 76-77s: 90 frames; on screen 2 pictures held, 4 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-22-35_openxr-headset/jitter_76-77s_headset/` (sheet.jpg)
  - smooth 9-10s: 90 frames; on screen 35 pictures held, 18 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-22-35_openxr-headset/smooth_9-10s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-01_01-17-54.mp4`; the log starts -7.66 s into it (log clock).
  - jitter 30-31s: 90 frames; on screen 21 pictures held, 5 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-22-35_openxr-headset/jitter_30-31s_game/` (sheet.jpg)
  - jitter 69-70s: 90 frames; on screen 6 pictures held, 1 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-22-35_openxr-headset/jitter_69-70s_game/` (sheet.jpg)
  - jitter 76-77s: 90 frames; on screen 1 pictures held, 5 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-22-35_openxr-headset/jitter_76-77s_game/` (sheet.jpg)
  - smooth 9-10s: 90 frames; on screen 29 pictures held, 16 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-01_01-22-35_openxr-headset/smooth_9-10s_game/` (sheet.jpg)
