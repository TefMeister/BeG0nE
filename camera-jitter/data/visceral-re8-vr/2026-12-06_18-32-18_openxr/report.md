# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261206-181920.jl`, checked 2026-12-06 18:32. `[measured]`: one VR session.

JITTER in 42 of 56 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 28 of 42 jittery seconds the camera held about as often as the pose repeated; 74% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 778.42 s; 76.5 pictures, 76.5 pose reads, 76.5 camera writes a second
- turning 56 s, jitter 42 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 28 of 42 jittery seconds the camera held about as often as the pose repeated
- 74% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 76.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 76.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-06_18-20-17.mp4`; the log starts -56.82 s into it (log clock).
  - jitter 162-163s: 90 frames; on screen 19 pictures held, 9 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-32-18_openxr/jitter_162-163s_headset/` (sheet.jpg)
  - jitter 171-172s: 90 frames; on screen 2 pictures held, 7 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-32-18_openxr/jitter_171-172s_headset/` (sheet.jpg)
  - jitter 192-193s: 90 frames; on screen 15 pictures held, 4 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-32-18_openxr/jitter_192-193s_headset/` (sheet.jpg)
  - smooth 184-185s: 90 frames; on screen 4 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-32-18_openxr/smooth_184-185s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-06_18-20-16.mp4`; the log starts -56.82 s into it (log clock).
  - jitter 162-163s: 90 frames; on screen 19 pictures held, 11 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-32-18_openxr/jitter_162-163s_game/` (sheet.jpg)
  - jitter 171-172s: 90 frames; on screen 3 pictures held, 10 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-32-18_openxr/jitter_171-172s_game/` (sheet.jpg)
  - jitter 192-193s: 90 frames; on screen 15 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-32-18_openxr/jitter_192-193s_game/` (sheet.jpg)
  - smooth 184-185s: 90 frames; on screen 2 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-06_18-32-18_openxr/smooth_184-185s_game/` (sheet.jpg)
