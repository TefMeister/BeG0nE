# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-115343.jl`, checked 2026-12-28 11:57. `[measured]`: one VR session.

JITTER in 58 of 58 turning seconds. Why: 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.52 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 185.29 s; 169.1 pictures, 90.0 pose reads, 166.8 camera writes a second
- turning 58 s, jitter 58 s

## Why

- 64% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.52 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_11-53-52.mp4`; the log starts -8.98 s into it (log file made).
  - jitter 61-82s: 150 frames; on screen 28 pictures held, 21 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-56-49_openxr-openxr-simulator-runtime/jitter_61-82s_headset/` (sheet.jpg)
  - jitter 83-86s: 150 frames; on screen 43 pictures held, 40 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-56-49_openxr-openxr-simulator-runtime/jitter_83-86s_headset/` (sheet.jpg)
  - jitter 87-95s: 150 frames; on screen 39 pictures held, 39 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-56-49_openxr-openxr-simulator-runtime/jitter_87-95s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_11-53-52.mp4`; the log starts -8.98 s into it (log file made).
  - jitter 61-82s: 150 frames; on screen 20 pictures held, 8 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-56-49_openxr-openxr-simulator-runtime/jitter_61-82s_game/` (sheet.jpg)
  - jitter 83-86s: 150 frames; on screen 28 pictures held, 40 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-56-49_openxr-openxr-simulator-runtime/jitter_83-86s_game/` (sheet.jpg)
  - jitter 87-95s: 150 frames; on screen 19 pictures held, 34 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-56-49_openxr-openxr-simulator-runtime/jitter_87-95s_game/` (sheet.jpg)
