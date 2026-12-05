# mad-max-vr (openxr-virtualdesktopxr, real headset)

Log `mad-max-vr_20261205-184706.jl`, checked 2026-12-05 19:02. `[measured]`: one VR session.

JITTER in 503 of 503 turning seconds. Why: the pose is read 0.51 times per picture: less often than pictures are drawn.

- quality: **good**
- 880.07 s; 174.4 pictures, 89.9 pose reads, 144.0 camera writes a second
- turning 503 s, jitter 503 s

## Why

- the pose is read 0.51 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 89.9 reads a second; untracked 84.5% of the time, longest 233.18 s; 100% of the untracked reads came while the other controller was within 0.3 m
- right: 89.9 reads a second; untracked 92.1% of the time, longest 615.08 s; 92% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-05_18-47-17.mp4`; the log starts -11.57 s into it (log file made).
  - jitter 16-19s: 150 frames; on screen 36 pictures held, 36 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-05_19-01-46_openxr-virtualdesktopxr/jitter_16-19s_headset/` (sheet.jpg)
  - jitter 26-28s: 150 frames; on screen 5 pictures held, 2 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-05_19-01-46_openxr-virtualdesktopxr/jitter_26-28s_headset/` (sheet.jpg)
  - jitter 56-58s: 150 frames; on screen 6 pictures held, 2 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-05_19-01-46_openxr-virtualdesktopxr/jitter_56-58s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-05_18-47-17.mp4`; the log starts -11.57 s into it (log file made).
  - jitter 16-19s: 150 frames; on screen 62 pictures held, 54 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-05_19-01-46_openxr-virtualdesktopxr/jitter_16-19s_game/` (sheet.jpg)
  - jitter 26-28s: 150 frames; on screen 4 pictures held, 0 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-05_19-01-46_openxr-virtualdesktopxr/jitter_26-28s_game/` (sheet.jpg)
  - jitter 56-58s: 150 frames; on screen 4 pictures held, 0 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-05_19-01-46_openxr-virtualdesktopxr/jitter_56-58s_game/` (sheet.jpg)
