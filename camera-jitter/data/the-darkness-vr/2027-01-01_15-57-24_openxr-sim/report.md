# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20270101-155224.jl`, checked 2027-01-01 15:57. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 300.01 s; 75.1 pictures, 75.1 pose reads, 75.1 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 75.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 75.1 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2027-01-01_15-52-39.mp4`; the log starts -14.78 s into it (log clock).
- **game window**: `begone_2027-01-01_15-52-39.mp4`; the log starts -14.78 s into it (log clock).
- ⚠️ the recording broke at 318 s of the log: game closed, so the recording was stopped (not restarted).
