# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261218-132542.jl`, checked 2026-12-18 14:03. `[measured]`: one VR session.

JITTER in 55 of 63 turning seconds. Why: 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 2211.9 s; 80.9 pictures, 80.9 pose reads, 80.9 camera writes a second
- turning 63 s, jitter 55 s

## Why

- 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 80.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 80.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-18_13-25-53.mp4`; the log starts -11.45 s into it (log clock).
  - jitter 725-727s: 150 frames; on screen 35 pictures held, 33 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_14-02-33_openxr/jitter_725-727s_headset/` (sheet.jpg)
  - jitter 738-740s: 150 frames; on screen 15 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_14-02-33_openxr/jitter_738-740s_headset/` (sheet.jpg)
  - jitter 1352-1356s: 150 frames; on screen 15 pictures held, 21 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_14-02-33_openxr/jitter_1352-1356s_headset/` (sheet.jpg)
  - smooth 1350-1351s: 90 frames; on screen 13 pictures held, 20 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_14-02-33_openxr/smooth_1350-1351s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-18_13-25-53.mp4`; the log starts -11.45 s into it (log clock).
  - jitter 725-727s: 150 frames; on screen 26 pictures held, 26 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_14-02-33_openxr/jitter_725-727s_game/` (sheet.jpg)
  - jitter 738-740s: 150 frames; on screen 9 pictures held, 2 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_14-02-33_openxr/jitter_738-740s_game/` (sheet.jpg)
  - jitter 1352-1356s: 150 frames; on screen 10 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_14-02-33_openxr/jitter_1352-1356s_game/` (sheet.jpg)
  - smooth 1350-1351s: 90 frames; on screen 11 pictures held, 15 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-18_14-02-33_openxr/smooth_1350-1351s_game/` (sheet.jpg)
