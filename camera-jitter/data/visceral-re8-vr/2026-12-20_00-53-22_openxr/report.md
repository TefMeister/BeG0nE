# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261220-003500.jl`, checked 2026-12-20 00:54. `[measured]`: one VR session.

JITTER in 17 of 414 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 1101.96 s; 69.4 pictures, 69.4 pose reads, 69.4 camera writes a second
- turning 414 s, jitter 17 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 69.4 reads a second; untracked 50.0% of the time, longest 230.84 s; 96% of the untracked reads came while the other controller was within 0.3 m
- right: 69.4 reads a second; untracked 47.9% of the time, longest 196.43 s; 100% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-20_00-35-09.mp4`; the log starts -9.07 s into it (log clock).
  - jitter 150-151s: 90 frames; on screen 12 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-20_00-53-22_openxr/jitter_150-151s_headset/` (sheet.jpg)
  - jitter 154-155s: 90 frames; on screen 0 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-20_00-53-22_openxr/jitter_154-155s_headset/` (sheet.jpg)
  - jitter 213-214s: 90 frames; on screen 1 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-20_00-53-22_openxr/jitter_213-214s_headset/` (sheet.jpg)
  - smooth 13-14s: 90 frames; on screen 2 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-20_00-53-22_openxr/smooth_13-14s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-20_00-35-09.mp4`; the log starts -9.07 s into it (log clock).
  - jitter 150-151s: 90 frames; on screen 10 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-20_00-53-22_openxr/jitter_150-151s_game/` (sheet.jpg)
  - jitter 154-155s: 90 frames; on screen 2 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-20_00-53-22_openxr/jitter_154-155s_game/` (sheet.jpg)
  - jitter 213-214s: 90 frames; on screen 4 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-20_00-53-22_openxr/jitter_213-214s_game/` (sheet.jpg)
  - smooth 13-14s: 90 frames; on screen 17 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-20_00-53-22_openxr/smooth_13-14s_game/` (sheet.jpg)
