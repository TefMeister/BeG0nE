# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261215-235602.jl`, checked 2026-12-16 00:13. `[measured]`: one VR session.

JITTER in 2 of 2 turning seconds. Why: 68% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 994.16 s; 71.3 pictures, 71.3 pose reads, 71.3 camera writes a second
- turning 2 s, jitter 2 s

## Why

- 68% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 71.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 71.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-15_23-56-23.mp4`; the log starts -21.66 s into it (log clock).
  - jitter 30-32s: 150 frames; on screen 19 pictures held, 27 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-12-36_openxr/jitter_30-32s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-15_23-56-23.mp4`; the log starts -21.66 s into it (log clock).
  - jitter 30-32s: 150 frames; on screen 13 pictures held, 24 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-16_00-12-36_openxr/jitter_30-32s_game/` (sheet.jpg)
