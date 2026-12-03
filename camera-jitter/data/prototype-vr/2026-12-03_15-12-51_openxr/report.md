# prototype-vr (openxr, VR, headset or simulator not recorded)

Log `prototype-vr_20261203-151123.jl`, checked 2026-12-03 15:13. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 87.64 s; 90.0 pictures, 90.0 pose reads, 416.1 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 90.0 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-03_15-11-30.mp4`; the log starts -7.47 s into it (log file made).
- **game window**: `begone_2026-12-03_15-11-30.mp4`; the log starts -7.47 s into it (log file made).
- ⚠️ the recording broke at 102 s of the log: game closed, so the recording was stopped (not restarted).
