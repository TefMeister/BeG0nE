# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261210-093213.jl`, checked 2026-12-10 10:27. `[measured]`: one VR session.

JITTER in 41 of 41 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 41 of 41 jittery seconds the camera held about as often as the pose repeated; 80% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 3096.38 s; 72.1 pictures, 72.1 pose reads, 72.1 camera writes a second
- turning 41 s, jitter 41 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 41 of 41 jittery seconds the camera held about as often as the pose repeated
- 80% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 72.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 72.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-10_09-32-21.mp4`; the log starts -8.15 s into it (log clock).
  - jitter 1982-1983s: 90 frames; on screen 23 pictures held, 6 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_10-23-49_openxr/jitter_1982-1983s_headset/` (sheet.jpg)
  - jitter 1984-1985s: 90 frames; on screen 37 pictures held, 17 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_10-23-49_openxr/jitter_1984-1985s_headset/` (sheet.jpg)
  - jitter 1988-1992s: 150 frames; on screen 18 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_10-23-49_openxr/jitter_1988-1992s_headset/` (sheet.jpg)
- **OpenXR Simulator preview**: `tefa-solid-spheres_second_2026-12-10_10-07-07.mp4`; the log starts -2094.22 s into it (log clock).
  - jitter 2104-2108s: ffmpeg cut nothing: Error opening input files: No such file or directory
  - jitter 2109-2118s: ffmpeg cut nothing: Error opening input files: No such file or directory
- **game window**: `begone_2026-12-10_09-32-21.mp4`; the log starts -8.15 s into it (log clock).
  - jitter 1982-1983s: 90 frames; on screen 15 pictures held, 8 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_10-23-49_openxr/jitter_1982-1983s_game/` (sheet.jpg)
  - jitter 1984-1985s: 90 frames; on screen 32 pictures held, 16 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_10-23-49_openxr/jitter_1984-1985s_game/` (sheet.jpg)
  - jitter 1988-1992s: 150 frames; on screen 11 pictures held, 3 jumped, in `<recordings>/visceral-re8-vr/begone-frames/2026-12-10_10-23-49_openxr/jitter_1988-1992s_game/` (sheet.jpg)
- **game window**: `tefa-solid-spheres_2026-12-10_10-07-07.mp4`; the log starts -2094.22 s into it (log clock).
  - jitter 2104-2108s: ffmpeg cut nothing: Error opening input files: No such file or directory
  - jitter 2109-2118s: ffmpeg cut nothing: Error opening input files: No such file or directory
