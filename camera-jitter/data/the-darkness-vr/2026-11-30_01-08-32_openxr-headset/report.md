# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20261130-005128.jl`, checked 2026-11-30 01:09. `[measured]`: one VR session.

JITTER in 7 of 559 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 1024.14 s; 59.9 pictures, 52.6 pose reads, 52.6 camera writes a second
- turning 559 s, jitter 7 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 52.6 reads a second; untracked 11.4% of the time, longest 41.38 s; 56% of the untracked reads came while the other controller was within 0.3 m
- right: 52.6 reads a second; untracked 9.8% of the time, longest 26.16 s; 65% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-11-30_00-51-51.mp4`; the log starts -23.05 s into it (log clock).
  - jitter 66-67s: 90 frames; on screen 4 pictures held, 5 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-30_01-08-32_openxr-headset/jitter_66-67s_headset/` (sheet.jpg)
  - jitter 197-198s: 90 frames; on screen 21 pictures held, 16 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-30_01-08-32_openxr-headset/jitter_197-198s_headset/` (sheet.jpg)
  - jitter 260-261s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-30_01-08-32_openxr-headset/jitter_260-261s_headset/` (sheet.jpg)
  - smooth 25-26s: 90 frames; on screen 18 pictures held, 14 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-30_01-08-32_openxr-headset/smooth_25-26s_headset/` (sheet.jpg)
- **game window**: `begone_2026-11-30_00-51-51.mp4`; the log starts -23.05 s into it (log clock).
  - jitter 66-67s: 90 frames; on screen 1 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-30_01-08-32_openxr-headset/jitter_66-67s_game/` (sheet.jpg)
  - jitter 197-198s: 90 frames; on screen 4 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-30_01-08-32_openxr-headset/jitter_197-198s_game/` (sheet.jpg)
  - jitter 260-261s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-30_01-08-32_openxr-headset/jitter_260-261s_game/` (sheet.jpg)
  - smooth 25-26s: 90 frames; on screen 20 pictures held, 7 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-30_01-08-32_openxr-headset/smooth_25-26s_game/` (sheet.jpg)
- ⚠️ the recording broke at 23 s of the log: OBS showed "OBS has crashed!" (restarted).
