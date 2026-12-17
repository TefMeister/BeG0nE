# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261217-113924.jl`, checked 2026-12-17 11:42. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 163.44 s; 60.1 pictures, 60.1 pose reads, 60.1 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 60.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 60.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-17_11-39-35.mp4`; the log starts -11.11 s into it (log clock).
- **game window**: `begone_2026-12-17_11-39-35.mp4`; the log starts -11.11 s into it (log clock).
- ⚠️ the recording broke at 177 s of the log: game closed, so the recording was stopped (not restarted).
