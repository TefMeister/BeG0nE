# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261202-204123.jl`, checked 2026-12-02 20:48. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 388.42 s; 55.6 pictures, 55.6 pose reads, 55.6 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 55.6 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 55.6 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-02_20-41-29.mp4`; the log starts -6.86 s into it (log clock).
- **game window**: `begone_2026-12-02_20-41-29.mp4`; the log starts -6.86 s into it (log clock).
- ⚠️ the recording broke at 402 s of the log: game closed, so the recording was stopped (not restarted).
