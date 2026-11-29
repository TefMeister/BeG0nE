# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261130-000232.jl`, checked 2026-11-30 00:11. `[measured]`: one VR session.

JITTER in 6 of 181 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 499.58 s; 70.7 pictures, 70.7 pose reads, 70.7 camera writes a second
- turning 181 s, jitter 6 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 70.7 reads a second; untracked 35.2% of the time, longest 179.88 s; 88% of the untracked reads came while the other controller was within 0.3 m
- right: 70.7 reads a second; untracked 32.6% of the time, longest 128.25 s; 95% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-11-30_00-00-25.mp4`; the log starts 127.31 s into it (log clock).
  - jitter 0-2s: 150 frames; on screen 1 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-30_00-10-52_openxr/jitter_0-2s_headset/` (sheet.jpg)
  - jitter 29-30s: 90 frames; on screen 0 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-30_00-10-52_openxr/jitter_29-30s_headset/` (sheet.jpg)
  - jitter 358-359s: 90 frames; on screen 1 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-30_00-10-52_openxr/jitter_358-359s_headset/` (sheet.jpg)
  - smooth 2-3s: 90 frames; on screen 1 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-30_00-10-52_openxr/smooth_2-3s_headset/` (sheet.jpg)
- **game window**: `begone_2026-11-30_00-00-25.mp4`; the log starts 127.31 s into it (log clock).
  - jitter 0-2s: 150 frames; on screen 20 pictures held, 18 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-30_00-10-52_openxr/jitter_0-2s_game/` (sheet.jpg)
  - jitter 29-30s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-30_00-10-52_openxr/jitter_29-30s_game/` (sheet.jpg)
  - jitter 358-359s: 90 frames; on screen 11 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-30_00-10-52_openxr/jitter_358-359s_game/` (sheet.jpg)
  - smooth 2-3s: 90 frames; on screen 9 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-30_00-10-52_openxr/smooth_2-3s_game/` (sheet.jpg)
