# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261129-014141.jl`, checked 2026-11-29 01:48. `[measured]`: one VR session.

JITTER in 7 of 228 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 373.65 s; 71.6 pictures, 71.6 pose reads, 71.6 camera writes a second
- turning 228 s, jitter 7 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 71.6 reads a second; untracked 6.5% of the time, longest 24.19 s; 99% of the untracked reads came while the other controller was within 0.3 m
- right: 71.6 reads a second; untracked 6.6% of the time, longest 24.68 s; 97% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-11-29_00-58-18.mp4`; the log starts 2604.13 s into it (log clock).
  - jitter 358-359s: 90 frames; on screen 0 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_01-47-55_openxr/jitter_358-359s_headset/` (sheet.jpg)
  - jitter 360-362s: 150 frames; on screen 0 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_01-47-55_openxr/jitter_360-362s_headset/` (sheet.jpg)
  - jitter 363-364s: 90 frames; on screen 0 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_01-47-55_openxr/jitter_363-364s_headset/` (sheet.jpg)
  - smooth 3-4s: 90 frames; on screen 0 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_01-47-55_openxr/smooth_3-4s_headset/` (sheet.jpg)
- **game window**: `begone_2026-11-29_00-58-17.mp4`; the log starts 2604.13 s into it (log clock).
  - jitter 358-359s: 90 frames; on screen 12 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_01-47-55_openxr/jitter_358-359s_game/` (sheet.jpg)
  - jitter 360-362s: 150 frames; on screen 10 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_01-47-55_openxr/jitter_360-362s_game/` (sheet.jpg)
  - jitter 363-364s: 90 frames; on screen 7 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_01-47-55_openxr/jitter_363-364s_game/` (sheet.jpg)
  - smooth 3-4s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_01-47-55_openxr/smooth_3-4s_game/` (sheet.jpg)
