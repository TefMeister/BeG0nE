# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20261129-225934.jl`, checked 2026-11-29 23:11. `[measured]`: one VR session.

JITTER in 7 of 322 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 654.79 s; 57.4 pictures, 48.1 pose reads, 48.1 camera writes a second
- turning 322 s, jitter 7 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 48.1 reads a second; untracked 8.7% of the time, longest 33.83 s; 66% of the untracked reads came while the other controller was within 0.3 m
- right: 48.1 reads a second; untracked 8.2% of the time, longest 25.42 s; 70% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-11-29_22-59-55.mp4`; the log starts -20.78 s into it (log clock).
  - jitter 37-38s: 90 frames; on screen 35 pictures held, 27 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-29_23-10-29_openxr-headset/jitter_37-38s_headset/` (sheet.jpg)
  - jitter 44-45s: 90 frames; on screen 29 pictures held, 17 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-29_23-10-29_openxr-headset/jitter_44-45s_headset/` (sheet.jpg)
  - jitter 70-71s: 90 frames; on screen 5 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-29_23-10-29_openxr-headset/jitter_70-71s_headset/` (sheet.jpg)
  - smooth 23-24s: 90 frames; on screen 26 pictures held, 7 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-29_23-10-29_openxr-headset/smooth_23-24s_headset/` (sheet.jpg)
- **game window**: `begone_2026-11-29_22-59-55.mp4`; the log starts -20.78 s into it (log clock).
  - jitter 37-38s: 90 frames; on screen 33 pictures held, 24 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-29_23-10-29_openxr-headset/jitter_37-38s_game/` (sheet.jpg)
  - jitter 44-45s: 90 frames; on screen 29 pictures held, 15 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-29_23-10-29_openxr-headset/jitter_44-45s_game/` (sheet.jpg)
  - jitter 70-71s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-29_23-10-29_openxr-headset/jitter_70-71s_game/` (sheet.jpg)
  - smooth 23-24s: 90 frames; on screen 28 pictures held, 10 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-11-29_23-10-29_openxr-headset/smooth_23-24s_game/` (sheet.jpg)
- ⚠️ the recording broke at 21 s of the log: OBS showed "OBS has crashed!" (restarted).
