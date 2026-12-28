# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-112857.jl`, checked 2026-12-28 11:35. `[measured]`: one VR session.

JITTER in 31 of 31 turning seconds. Why: 65% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame); the pose is read 0.56 times per picture: less often than pictures are drawn. Simulator, not judged as a headset result: its set-angle head moves are single jumps, so check it on the headset before changing the mod.

- quality: **good**
- 361.77 s; 166.2 pictures, 90.0 pose reads, 164.2 camera writes a second
- turning 31 s, jitter 31 s

## Why

- 65% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)
- the pose is read 0.56 times per picture: less often than pictures are drawn

## Controllers (Occlusion Drift BeG0nE)

- left: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_11-29-07.mp4`; the log starts -10.43 s into it (log file made).
  - jitter 79-87s: 150 frames; on screen 31 pictures held, 30 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-34-59_openxr-openxr-simulator-runtime/jitter_79-87s_headset/` (sheet.jpg)
  - jitter 90-98s: 150 frames; on screen 31 pictures held, 12 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-34-59_openxr-openxr-simulator-runtime/jitter_90-98s_headset/` (sheet.jpg)
  - jitter 111-112s: 90 frames; on screen 8 pictures held, 8 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-34-59_openxr-openxr-simulator-runtime/jitter_111-112s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-28_11-29-07.mp4`; the log starts -10.43 s into it (log file made).
  - jitter 79-87s: 150 frames; on screen 15 pictures held, 19 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-34-59_openxr-openxr-simulator-runtime/jitter_79-87s_game/` (sheet.jpg)
  - jitter 90-98s: 150 frames; on screen 15 pictures held, 6 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-34-59_openxr-openxr-simulator-runtime/jitter_90-98s_game/` (sheet.jpg)
  - jitter 111-112s: 90 frames; on screen 7 pictures held, 4 jumped, in `<recordings>/mad-max-vr/begone-frames/2026-12-28_11-34-59_openxr-openxr-simulator-runtime/jitter_111-112s_game/` (sheet.jpg)
- ⚠️ the recording broke at 377 s of the log: game closed, so the recording was stopped (not restarted).
