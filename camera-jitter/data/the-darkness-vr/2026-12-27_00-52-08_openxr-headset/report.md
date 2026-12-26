# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20261227-002549.jl`, checked 2026-12-27 00:53. `[measured]`: one VR session.

JITTER in 69 of 959 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 1578.06 s; 43.6 pictures, 41.6 pose reads, 41.6 camera writes a second
- turning 959 s, jitter 69 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 41.6 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 41.6 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-27_00-26-01.mp4`; the log starts -11.40 s into it (log clock).
  - jitter 137-138s: 90 frames; on screen 6 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_00-52-08_openxr-headset/jitter_137-138s_headset/` (sheet.jpg)
  - jitter 140-141s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_00-52-08_openxr-headset/jitter_140-141s_headset/` (sheet.jpg)
  - jitter 320-321s: 90 frames; on screen 16 pictures held, 5 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_00-52-08_openxr-headset/jitter_320-321s_headset/` (sheet.jpg)
  - smooth 12-13s: 90 frames; on screen 42 pictures held, 35 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_00-52-08_openxr-headset/smooth_12-13s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-27_00-26-00.mp4`; the log starts -11.40 s into it (log clock).
  - jitter 137-138s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_00-52-08_openxr-headset/jitter_137-138s_game/` (sheet.jpg)
  - jitter 140-141s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_00-52-08_openxr-headset/jitter_140-141s_game/` (sheet.jpg)
  - jitter 320-321s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_00-52-08_openxr-headset/jitter_320-321s_game/` (sheet.jpg)
  - smooth 12-13s: 90 frames; on screen 32 pictures held, 16 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-27_00-52-08_openxr-headset/smooth_12-13s_game/` (sheet.jpg)
