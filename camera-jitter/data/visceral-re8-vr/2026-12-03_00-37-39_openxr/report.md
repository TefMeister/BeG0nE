# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261202-235211.jl`, checked 2026-12-03 00:39. `[measured]`: one VR session.

JITTER in 25 of 275 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 2727.62 s; 71.9 pictures, 71.9 pose reads, 71.9 camera writes a second
- turning 275 s, jitter 25 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 71.9 reads a second; untracked 79.8% of the time, longest 1895.18 s; 100% of the untracked reads came while the other controller was within 0.3 m
- right: 71.9 reads a second; untracked 90.4% of the time, longest 1955.94 s; 88% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-02_23-37-29.mp4`; the log starts 881.98 s into it (log clock).
  - jitter 7-9s: 150 frames; on screen 0 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-03_00-37-39_openxr/jitter_7-9s_headset/` (sheet.jpg)
  - jitter 65-71s: 150 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-03_00-37-39_openxr/jitter_65-71s_headset/` (sheet.jpg)
  - jitter 75-78s: 150 frames; on screen 0 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-03_00-37-39_openxr/jitter_75-78s_headset/` (sheet.jpg)
  - smooth 3-4s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-03_00-37-39_openxr/smooth_3-4s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-02_23-37-29.mp4`; the log starts 881.98 s into it (log clock).
  - jitter 7-9s: 150 frames; on screen 5 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-03_00-37-39_openxr/jitter_7-9s_game/` (sheet.jpg)
  - jitter 65-71s: 150 frames; on screen 10 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-03_00-37-39_openxr/jitter_65-71s_game/` (sheet.jpg)
  - jitter 75-78s: 150 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-03_00-37-39_openxr/jitter_75-78s_game/` (sheet.jpg)
  - smooth 3-4s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-03_00-37-39_openxr/smooth_3-4s_game/` (sheet.jpg)
