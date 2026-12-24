# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261224-232542.jl`, checked 2026-12-24 23:27. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 65.7 s; 85.0 pictures, 84.5 pose reads, 84.5 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 84.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 84.5 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-24_23-25-51.mp4`; the log starts -8.77 s into it (log clock).
- **game window**: `begone_2026-12-24_23-25-51.mp4`; the log starts -8.77 s into it (log clock).
- ⚠️ the recording broke at 81 s of the log: game closed, so the recording was stopped (not restarted).
