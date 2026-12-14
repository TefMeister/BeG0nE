# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261214-134511.jl`, checked 2026-12-14 14:16. `[measured]`: one VR session.

JITTER in 61 of 72 turning seconds. Why: 71% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 1814.42 s; 78.8 pictures, 78.8 pose reads, 78.8 camera writes a second
- turning 72 s, jitter 61 s

## Why

- 71% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 78.8 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 78.8 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-14_13-45-18.mp4`; the log starts -6.77 s into it (log clock).
  - jitter 22-23s: 90 frames; on screen 29 pictures held, 26 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_14-15-25_openxr/jitter_22-23s_headset/` (sheet.jpg)
  - jitter 40-42s: 150 frames; on screen 11 pictures held, 16 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_14-15-25_openxr/jitter_40-42s_headset/` (sheet.jpg)
  - jitter 94-95s: 90 frames; on screen 8 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_14-15-25_openxr/jitter_94-95s_headset/` (sheet.jpg)
  - smooth 90-91s: 90 frames; on screen 14 pictures held, 23 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_14-15-25_openxr/smooth_90-91s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-14_13-45-17.mp4`; the log starts -6.77 s into it (log clock).
  - jitter 22-23s: 90 frames; on screen 24 pictures held, 25 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_14-15-25_openxr/jitter_22-23s_game/` (sheet.jpg)
  - jitter 40-42s: 150 frames; on screen 13 pictures held, 14 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_14-15-25_openxr/jitter_40-42s_game/` (sheet.jpg)
  - jitter 94-95s: 90 frames; on screen 9 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_14-15-25_openxr/jitter_94-95s_game/` (sheet.jpg)
  - smooth 90-91s: 90 frames; on screen 5 pictures held, 14 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-14_14-15-25_openxr/smooth_90-91s_game/` (sheet.jpg)
