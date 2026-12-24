# prototype-vr (openxr, VR, headset or simulator not recorded)

Log `prototype-vr_20261224-180920.jl`, checked 2026-12-24 18:17. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 434.32 s; 72.0 pictures, 72.0 pose reads, 406.4 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 72.0 reads a second; untracked 75.7% of the time, longest 328.58 s; 100% of the untracked reads came while the other controller was within 0.3 m
- right: 72.0 reads a second; untracked 75.7% of the time, longest 328.58 s; 100% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR headset view (OBS Mirror)**: `begone_second_2026-12-24_18-09-38.mp4`; the log starts -17.65 s into it (log file made).
- **game window**: `begone_2026-12-24_18-09-37.mp4`; the log starts -17.65 s into it (log file made).
