# prototype-vr (openxr, VR, headset or simulator not recorded)

Log `prototype-vr_20261205-184205.jl`, checked 2026-12-05 18:45. `[measured]`: one VR session.

JITTER in 51 of 64 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 152.94 s; 89.8 pictures, 89.8 pose reads, 409.3 camera writes a second
- turning 64 s, jitter 51 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 89.8 reads a second; untracked 59.8% of the time, longest 56.26 s; 100% of the untracked reads came while the other controller was within 0.3 m
- right: 89.8 reads a second; untracked 100.0% of the time, longest 152.85 s; 60% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **game window**: `begone_2026-12-05_18-42-17.mp4`; the log starts -12.02 s into it (log file made).
  - jitter 13-18s: 150 frames; on screen 8 pictures held, 0 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-05_18-44-38_openxr/jitter_13-18s_game/` (sheet.jpg)
  - jitter 19-28s: 150 frames; on screen 7 pictures held, 7 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-05_18-44-38_openxr/jitter_19-28s_game/` (sheet.jpg)
  - jitter 32-40s: 150 frames; on screen 10 pictures held, 3 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-05_18-44-38_openxr/jitter_32-40s_game/` (sheet.jpg)
  - smooth 80-81s: 90 frames; on screen 3 pictures held, 6 jumped, in `<recordings>/prototype-vr/begone-frames/2026-12-05_18-44-38_openxr/smooth_80-81s_game/` (sheet.jpg)
