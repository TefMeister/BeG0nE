# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261217-233355.jl`, checked 2026-12-17 23:39. `[measured]`: one VR session.

JITTER in 4 of 4 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 4 of 4 jittery seconds the camera held about as often as the pose repeated; 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 284.08 s; 75.8 pictures, 75.8 pose reads, 75.8 camera writes a second
- turning 4 s, jitter 4 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 4 of 4 jittery seconds the camera held about as often as the pose repeated
- 70% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 75.8 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 75.8 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-17_23-34-03.mp4`; the log starts -7.65 s into it (log clock).
  - jitter 219-220s: 90 frames; on screen 19 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_23-38-39_openxr/jitter_219-220s_headset/` (sheet.jpg)
  - jitter 248-249s: 90 frames; on screen 16 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_23-38-39_openxr/jitter_248-249s_headset/` (sheet.jpg)
  - jitter 257-258s: 90 frames; on screen 11 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_23-38-39_openxr/jitter_257-258s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-17_23-34-03.mp4`; the log starts -7.65 s into it (log clock).
  - jitter 219-220s: 90 frames; on screen 18 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_23-38-39_openxr/jitter_219-220s_game/` (sheet.jpg)
  - jitter 248-249s: 90 frames; on screen 16 pictures held, 12 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_23-38-39_openxr/jitter_248-249s_game/` (sheet.jpg)
  - jitter 257-258s: 90 frames; on screen 8 pictures held, 1 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_23-38-39_openxr/jitter_257-258s_game/` (sheet.jpg)
