# prototype-vr (openxr, VR, headset or simulator not recorded)

Log `prototype-vr_20261224-182314.jl`, checked 2026-12-24 18:26. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 140.05 s; 71.9 pictures, 71.9 pose reads, 431.1 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 71.9 reads a second; untracked 25.5% of the time, longest 35.76 s; 100% of the untracked reads came while the other controller was within 0.3 m
- right: 71.9 reads a second; untracked 25.5% of the time, longest 35.76 s; 100% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-24_18-23-35.mp4`; the log starts -20.66 s into it (log file made).
- **game window**: `begone_2026-12-24_18-23-35.mp4`; the log starts -20.66 s into it (log file made).
