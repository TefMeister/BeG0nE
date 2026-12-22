# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261222-120849.jl`, checked 2026-12-22 12:11. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 111.2 s; 52.4 pictures, 52.4 pose reads, 52.4 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 52.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 52.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-22_12-08-59.mp4`; the log starts -10.13 s into it (log clock).
- **game window**: `begone_2026-12-22_12-08-59.mp4`; the log starts -10.13 s into it (log clock).
- ⚠️ the recording broke at 128 s of the log: game closed, so the recording was stopped (not restarted).
