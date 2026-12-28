# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-101311.jl`, checked 2026-12-28 10:25. `[measured]`: one VR session.

JITTER in 19 of 19 turning seconds. Why: 61% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.53 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 669.35 s; 171.5 pictures, 90.0 pose reads, 127.8 camera writes a second
- turning 19 s, jitter 19 s

## Why

- 61% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.53 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_10-13-34.mp4`; the log starts -22.93 s into it (log file made).
  - jitter 226-245s: 150 frames; on screen 36 pictures held, 30 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_10-24-20_openxr-openxr-simulator-runtime/jitter_226-245s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_10-13-34.mp4`; the log starts -22.93 s into it (log file made).
  - jitter 226-245s: 150 frames; on screen 30 pictures held, 11 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_10-24-20_openxr-openxr-simulator-runtime/jitter_226-245s_game/` (sheet.jpg)
