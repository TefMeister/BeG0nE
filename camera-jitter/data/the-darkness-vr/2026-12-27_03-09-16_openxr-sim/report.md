# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261227-030746.jl`, checked 2026-12-27 03:09. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 89.79 s; 61.9 pictures, 61.9 pose reads, 61.9 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 61.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 61.9 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-27_03-07-56.mp4`; the log starts -10.70 s into it (log clock).
- **game window**: `begone_2026-12-27_03-07-56.mp4`; the log starts -10.70 s into it (log clock).
- ⚠️ the recording broke at 105 s of the log: game closed, so the recording was stopped (not restarted).
