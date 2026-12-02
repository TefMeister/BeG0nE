# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261202-181932.jl`, checked 2026-12-02 18:24. `[measured]`: one VR session.

JITTER in 4 of 4 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 4 of 4 jittery seconds the camera held about as often as the pose repeated; 98% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame). Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 299.05 s; 73.4 pictures, 73.4 pose reads, 73.4 camera writes a second
- turning 4 s, jitter 4 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 4 of 4 jittery seconds the camera held about as often as the pose repeated
- 98% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 73.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 73.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-02_18-19-39.mp4`; the log starts -6.76 s into it (log clock).
  - jitter 35-36s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-24-31_openxr-sim/jitter_35-36s_headset/` (sheet.jpg)
  - jitter 50-51s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-24-31_openxr-sim/jitter_50-51s_headset/` (sheet.jpg)
  - jitter 225-226s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-24-31_openxr-sim/jitter_225-226s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-02_18-19-39.mp4`; the log starts -6.76 s into it (log clock).
  - jitter 35-36s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-24-31_openxr-sim/jitter_35-36s_game/` (sheet.jpg)
  - jitter 50-51s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-24-31_openxr-sim/jitter_50-51s_game/` (sheet.jpg)
  - jitter 225-226s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-24-31_openxr-sim/jitter_225-226s_game/` (sheet.jpg)
