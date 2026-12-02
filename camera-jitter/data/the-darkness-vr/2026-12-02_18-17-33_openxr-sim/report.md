# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261202-180912.jl`, checked 2026-12-02 18:18. `[measured]`: one VR session.

JITTER in 8 of 8 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 8 of 8 jittery seconds the camera held about as often as the pose repeated; 98% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame). Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 501.47 s; 72.7 pictures, 72.7 pose reads, 72.7 camera writes a second
- turning 8 s, jitter 8 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 8 of 8 jittery seconds the camera held about as often as the pose repeated
- 98% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 72.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 72.7 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-02_18-09-21.mp4`; the log starts -9.16 s into it (log clock).
  - jitter 68-69s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-17-33_openxr-sim/jitter_68-69s_headset/` (sheet.jpg)
  - jitter 204-205s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-17-33_openxr-sim/jitter_204-205s_headset/` (sheet.jpg)
  - jitter 233-234s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-17-33_openxr-sim/jitter_233-234s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-02_18-09-21.mp4`; the log starts -9.16 s into it (log clock).
  - jitter 68-69s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-17-33_openxr-sim/jitter_68-69s_game/` (sheet.jpg)
  - jitter 204-205s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-17-33_openxr-sim/jitter_204-205s_game/` (sheet.jpg)
  - jitter 233-234s: 90 frames; on screen 0 pictures held, 0 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_18-17-33_openxr-sim/jitter_233-234s_game/` (sheet.jpg)
