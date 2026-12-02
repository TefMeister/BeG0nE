# the-darkness-vr (openxr-headset, real headset)

Log `the-darkness-vr_20261202-230401.jl`, checked 2026-12-02 23:18. `[measured]`: one VR session.

JITTER in 16 of 432 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 15 of 16 jittery seconds the camera held about as often as the pose repeated; 21% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 802.47 s; 51.1 pictures, 50.6 pose reads, 50.6 camera writes a second
- turning 432 s, jitter 16 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 15 of 16 jittery seconds the camera held about as often as the pose repeated
- 21% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 50.6 reads a second; untracked 2.0% of the time, longest 5.11 s; 51% of the untracked reads came while the other controller was within 0.3 m
- right: 50.6 reads a second; untracked 1.0% of the time, longest 4.1 s; 100% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-02_23-04-14.mp4`; the log starts -12.62 s into it (log clock).
  - jitter 55-56s: 90 frames; on screen 40 pictures held, 31 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_23-17-23_openxr-headset/jitter_55-56s_headset/` (sheet.jpg)
  - jitter 81-82s: 90 frames; on screen 31 pictures held, 21 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_23-17-23_openxr-headset/jitter_81-82s_headset/` (sheet.jpg)
  - jitter 84-85s: 90 frames; on screen 39 pictures held, 28 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_23-17-23_openxr-headset/jitter_84-85s_headset/` (sheet.jpg)
  - smooth 13-14s: 90 frames; on screen 19 pictures held, 2 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_23-17-23_openxr-headset/smooth_13-14s_headset/` (sheet.jpg)
- **game window**: `begone_2026-12-02_23-04-13.mp4`; the log starts -12.62 s into it (log clock).
  - jitter 55-56s: 90 frames; on screen 35 pictures held, 20 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_23-17-23_openxr-headset/jitter_55-56s_game/` (sheet.jpg)
  - jitter 81-82s: 90 frames; on screen 19 pictures held, 9 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_23-17-23_openxr-headset/jitter_81-82s_game/` (sheet.jpg)
  - jitter 84-85s: 90 frames; on screen 17 pictures held, 12 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_23-17-23_openxr-headset/jitter_84-85s_game/` (sheet.jpg)
  - smooth 13-14s: 90 frames; on screen 30 pictures held, 20 jumped, in `<recordings>/the-darkness-vr/begone-frames/2026-12-02_23-17-23_openxr-headset/smooth_13-14s_game/` (sheet.jpg)
- ⚠️ the recording broke at 820 s of the log: game closed, so the recording was stopped (not restarted).
