# prototype-vr (openxr, VR, headset or simulator not recorded)

Log `prototype-vr_20261205-210532.jl`, checked 2026-12-05 21:12. `[measured]`: one VR session.

JITTER in 155 of 210 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 370.2 s; 89.8 pictures, 89.8 pose reads, 373.8 camera writes a second
- turning 210 s, jitter 155 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 89.8 reads a second; untracked 95.5% of the time, longest 328.98 s; 97% of the untracked reads came while the other controller was within 0.3 m
- right: 89.8 reads a second; untracked 92.5% of the time, longest 330.07 s; 100% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **game window**: `begone_2026-12-05_21-05-42.mp4`; the log starts -10.23 s into it (log file made).
  - jitter 12-14s: 150 frames; on screen 8 pictures held, 15 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-05_21-11-42_openxr/jitter_12-14s_game/` (sheet.jpg)
  - jitter 16-24s: 150 frames; on screen 9 pictures held, 8 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-05_21-11-42_openxr/jitter_16-24s_game/` (sheet.jpg)
  - jitter 25-26s: 90 frames; on screen 5 pictures held, 2 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-05_21-11-42_openxr/jitter_25-26s_game/` (sheet.jpg)
  - smooth 40-41s: 90 frames; on screen 10 pictures held, 4 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-05_21-11-42_openxr/smooth_40-41s_game/` (sheet.jpg)
