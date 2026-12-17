# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261217-213135.jl`, checked 2026-12-17 21:35. `[measured]`: one VR session.

JITTER in 2 of 2 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 2 of 2 jittery seconds the camera held about as often as the pose repeated; 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 201.97 s; 71.3 pictures, 71.3 pose reads, 71.3 camera writes a second
- turning 2 s, jitter 2 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 2 of 2 jittery seconds the camera held about as often as the pose repeated
- 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 71.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 71.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-17_21-31-45.mp4`; the log starts -9.95 s into it (log clock).
  - jitter 168-169s: 90 frames; on screen 15 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_21-34-57_openxr/jitter_168-169s_headset/` (sheet.jpg)
  - jitter 185-186s: 90 frames; on screen 13 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_21-34-57_openxr/jitter_185-186s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-17_21-31-45.mp4`; the log starts -9.95 s into it (log clock).
  - jitter 168-169s: 90 frames; on screen 15 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_21-34-57_openxr/jitter_168-169s_game/` (sheet.jpg)
  - jitter 185-186s: 90 frames; on screen 13 pictures held, 5 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-17_21-34-57_openxr/jitter_185-186s_game/` (sheet.jpg)
