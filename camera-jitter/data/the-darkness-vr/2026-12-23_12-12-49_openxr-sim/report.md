# the-darkness-vr (openxr-sim, headset simulator)

Log `the-darkness-vr_20261223-120942.jl`, checked 2026-12-23 12:13. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 187.53 s; 26.3 pictures, 26.3 pose reads, 26.3 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 26.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 26.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-23_12-09-51.mp4`; the log starts -9.35 s into it (log clock).
- **game window**: `begone_2026-12-23_12-09-51.mp4`; the log starts -9.35 s into it (log clock).
- ⚠️ the recording broke at 205 s of the log: game closed, so the recording was stopped (not restarted).
