# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261129-232201.jl`, checked 2026-11-29 23:31. `[measured]`: one VR session.

JITTER in 23 of 262 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 538.92 s; 70.4 pictures, 70.4 pose reads, 70.4 camera writes a second
- turning 262 s, jitter 23 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 70.4 reads a second; untracked 44.0% of the time, longest 104.65 s; 93% of the untracked reads came while the other controller was within 0.3 m
- right: 70.4 reads a second; untracked 40.9% of the time, longest 105.35 s; 100% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-11-29_23-22-12.mp4`; the log starts -10.47 s into it (log clock).
  - jitter 18-20s: 150 frames; on screen 1 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_23-31-00_openxr/jitter_18-20s_headset/` (sheet.jpg)
  - jitter 21-22s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_23-31-00_openxr/jitter_21-22s_headset/` (sheet.jpg)
  - jitter 23-25s: 150 frames; on screen 1 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_23-31-00_openxr/jitter_23-25s_headset/` (sheet.jpg)
  - smooth 46-47s: 90 frames; on screen 2 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_23-31-00_openxr/smooth_46-47s_headset/` (sheet.jpg)
- **game window**: `begone_2026-11-29_23-22-12.mp4`; the log starts -10.47 s into it (log clock).
  - jitter 18-20s: 150 frames; on screen 13 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_23-31-00_openxr/jitter_18-20s_game/` (sheet.jpg)
  - jitter 21-22s: 90 frames; on screen 12 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_23-31-00_openxr/jitter_21-22s_game/` (sheet.jpg)
  - jitter 23-25s: 150 frames; on screen 14 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_23-31-00_openxr/jitter_23-25s_game/` (sheet.jpg)
  - smooth 46-47s: 90 frames; on screen 9 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-11-29_23-31-00_openxr/smooth_46-47s_game/` (sheet.jpg)
