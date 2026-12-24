# prototype-vr (openxr, VR, headset or simulator not recorded)

Log `prototype-vr_20261224-185304.jl`, checked 2026-12-24 18:54. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 88.78 s; 71.8 pictures, 71.8 pose reads, 373.7 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 71.8 reads a second; untracked 7.0% of the time, longest 6.37 s; 100% of the untracked reads came while the other controller was within 0.3 m
- right: 71.8 reads a second; untracked 7.0% of the time, longest 6.37 s; 100% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-24_18-53-24.mp4`; the log starts -20.08 s into it (log file made).
- **game window**: `begone_2026-12-24_18-53-24.mp4`; the log starts -20.08 s into it (log file made).
