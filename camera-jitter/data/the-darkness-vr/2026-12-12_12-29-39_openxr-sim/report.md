# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261212-122855.jl`, checked 2026-12-12 12:30. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 44.32 s; 58.4 pictures, 58.4 pose reads, 58.4 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 58.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 58.4 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-12_12-29-02.mp4`; the log starts -7.29 s into it (log clock).
- **game window**: `begone_2026-12-12_12-29-02.mp4`; the log starts -7.29 s into it (log clock).
- ⚠️ the recording broke at 58 s of the log: game closed, so the recording was stopped (not restarted).
