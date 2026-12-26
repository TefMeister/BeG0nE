# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261226-183509.jl`, checked 2026-12-26 18:42. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 411.35 s; 73.3 pictures, 28.1 pose reads, 28.1 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 28.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 28.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-26_18-35-16.mp4`; the log starts -7.43 s into it (log clock).
- **game window**: `begone_2026-12-26_18-35-16.mp4`; the log starts -7.43 s into it (log clock).
- ⚠️ the recording broke at 427 s of the log: game closed, so the recording was stopped (not restarted).
