# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-114955.jl`, checked 2026-12-28 11:53. `[measured]`: one VR session.

JITTER in 12 of 12 turning seconds. Why: 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.54 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 164.91 s; 170.0 pictures, 90.0 pose reads, 167.7 camera writes a second
- turning 12 s, jitter 12 s

## Why

- 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.54 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_11-50-02.mp4`; the log starts -7.57 s into it (log file made).
  - jitter 60-69s: 150 frames; on screen 33 pictures held, 26 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-52-40_openxr-openxr-simulator-runtime/jitter_60-69s_headset/` (sheet.jpg)
  - jitter 70-73s: 150 frames; on screen 29 pictures held, 21 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-52-40_openxr-openxr-simulator-runtime/jitter_70-73s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_11-50-02.mp4`; the log starts -7.57 s into it (log file made).
  - jitter 60-69s: 150 frames; on screen 17 pictures held, 15 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-52-40_openxr-openxr-simulator-runtime/jitter_60-69s_game/` (sheet.jpg)
  - jitter 70-73s: 150 frames; on screen 12 pictures held, 10 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-52-40_openxr-openxr-simulator-runtime/jitter_70-73s_game/` (sheet.jpg)
