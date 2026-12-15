# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261215-235246.jl`, checked 2026-12-15 23:55. `[measured]`: one VR session.

JITTER in 22 of 22 turning seconds. Why: 67% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 163.08 s; 69.3 pictures, 69.3 pose reads, 69.3 camera writes a second
- turning 22 s, jitter 22 s

## Why

- 67% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 69.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 69.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-15_23-52-59.mp4`; the log starts -13.26 s into it (log clock).
  - jitter 18-22s: 150 frames; on screen 15 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-15_23-55-29_openxr/jitter_18-22s_headset/` (sheet.jpg)
  - jitter 30-33s: 150 frames; on screen 31 pictures held, 13 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-15_23-55-29_openxr/jitter_30-33s_headset/` (sheet.jpg)
  - jitter 34-35s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-15_23-55-29_openxr/jitter_34-35s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-15_23-52-59.mp4`; the log starts -13.26 s into it (log clock).
  - jitter 18-22s: 150 frames; on screen 7 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-15_23-55-29_openxr/jitter_18-22s_game/` (sheet.jpg)
  - jitter 30-33s: 150 frames; on screen 27 pictures held, 19 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-15_23-55-29_openxr/jitter_30-33s_game/` (sheet.jpg)
  - jitter 34-35s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-15_23-55-29_openxr/jitter_34-35s_game/` (sheet.jpg)
