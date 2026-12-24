# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261224-211550.jl`, checked 2026-12-24 21:19. `[measured]`: one VR session.

JITTER in 5 of 5 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 5 of 5 jittery seconds the camera held about as often as the pose repeated; 81% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame). Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 169.68 s; 54.5 pictures, 54.5 pose reads, 54.5 camera writes a second
- turning 5 s, jitter 5 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 5 of 5 jittery seconds the camera held about as often as the pose repeated
- 81% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 54.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 54.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-24_21-16-04.mp4`; the log starts -14.25 s into it (log clock).
  - jitter 32-35s: 150 frames; on screen 25 pictures held, 11 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-24_21-18-40_openxr-sim/jitter_32-35s_headset/` (sheet.jpg)
  - jitter 36-37s: 90 frames; on screen 4 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-24_21-18-40_openxr-sim/jitter_36-37s_headset/` (sheet.jpg)
  - jitter 38-39s: 90 frames; on screen 3 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-24_21-18-40_openxr-sim/jitter_38-39s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-24_21-16-04.mp4`; the log starts -14.25 s into it (log clock).
  - jitter 32-35s: 150 frames; on screen 15 pictures held, 3 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-24_21-18-40_openxr-sim/jitter_32-35s_game/` (sheet.jpg)
  - jitter 36-37s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-24_21-18-40_openxr-sim/jitter_36-37s_game/` (sheet.jpg)
  - jitter 38-39s: 90 frames; on screen 1 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-24_21-18-40_openxr-sim/jitter_38-39s_game/` (sheet.jpg)
- ⚠️ the recording broke at 184 s of the log: game closed, so the recording was stopped (not restarted).
