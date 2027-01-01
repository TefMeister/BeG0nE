# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20270101-205936.jl`, checked 2027-01-01 21:37. `[measured]`: one VR session.

JITTER in 21 of 677 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 2187.07 s; 66.4 pictures, 66.4 pose reads, 66.4 camera writes a second
- turning 677 s, jitter 21 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 66.4 reads a second; untracked 67.4% of the time, longest 757.65 s; 37% of the untracked reads came while the other controller was within 0.3 m
- right: 66.4 reads a second; untracked 24.9% of the time, longest 80.53 s; 100% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2027-01-01_20-59-46.mp4`; the log starts -10.09 s into it (log clock).
  - jitter 71-76s: 150 frames; on screen 3 pictures held, 12 jumped, in `<recordings>/the-darkness-vr/begone-frames/2027-01-01_21-36-03_openxr-headset/jitter_71-76s_headset/` (sheet.jpg)
  - jitter 133-134s: 90 frames; on screen 16 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2027-01-01_21-36-03_openxr-headset/jitter_133-134s_headset/` (sheet.jpg)
  - jitter 138-139s: 90 frames; on screen 2 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2027-01-01_21-36-03_openxr-headset/jitter_138-139s_headset/` (sheet.jpg)
  - smooth 15-16s: 90 frames; on screen 5 pictures held, 3 jumped, in `<recordings>/the-darkness-vr/begone-frames/2027-01-01_21-36-03_openxr-headset/smooth_15-16s_headset/` (sheet.jpg)
- **game window**: `begone_2027-01-01_20-59-45.mp4`; the log starts -10.09 s into it (log clock).
  - jitter 71-76s: 150 frames; on screen 3 pictures held, 1 jumped, in `<recordings>/the-darkness-vr/begone-frames/2027-01-01_21-36-03_openxr-headset/jitter_71-76s_game/` (sheet.jpg)
  - jitter 133-134s: 90 frames; on screen 19 pictures held, 1 jumped, in `<recordings>/the-darkness-vr/begone-frames/2027-01-01_21-36-03_openxr-headset/jitter_133-134s_game/` (sheet.jpg)
  - jitter 138-139s: 90 frames; on screen 3 pictures held, 1 jumped, in `<recordings>/the-darkness-vr/begone-frames/2027-01-01_21-36-03_openxr-headset/jitter_138-139s_game/` (sheet.jpg)
  - smooth 15-16s: 90 frames; on screen 11 pictures held, 5 jumped, in `<recordings>/the-darkness-vr/begone-frames/2027-01-01_21-36-03_openxr-headset/smooth_15-16s_game/` (sheet.jpg)
- ⚠️ the recording broke at 2202 s of the log: game closed, so the recording was stopped (not restarted).
