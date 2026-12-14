# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261214-115035.jl`, checked 2026-12-14 12:02. `[measured]`: one VR session.

JITTER in 16 of 16 turning seconds. Why: 80% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 684.79 s; 81.7 pictures, 81.7 pose reads, 81.7 camera writes a second
- turning 16 s, jitter 16 s

## Why

- 80% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 81.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 81.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-14_11-50-46.mp4`; the log starts -10.94 s into it (log clock).
  - jitter 14-17s: 150 frames; on screen 20 pictures held, 24 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_12-02-00_openxr/jitter_14-17s_headset/` (sheet.jpg)
  - jitter 19-20s: 90 frames; on screen 18 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_12-02-00_openxr/jitter_19-20s_headset/` (sheet.jpg)
  - jitter 27-29s: 150 frames; on screen 29 pictures held, 25 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_12-02-00_openxr/jitter_27-29s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-14_11-50-46.mp4`; the log starts -10.94 s into it (log clock).
  - jitter 14-17s: 150 frames; on screen 14 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_12-02-00_openxr/jitter_14-17s_game/` (sheet.jpg)
  - jitter 19-20s: 90 frames; on screen 11 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_12-02-00_openxr/jitter_19-20s_game/` (sheet.jpg)
  - jitter 27-29s: 150 frames; on screen 18 pictures held, 18 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_12-02-00_openxr/jitter_27-29s_game/` (sheet.jpg)
