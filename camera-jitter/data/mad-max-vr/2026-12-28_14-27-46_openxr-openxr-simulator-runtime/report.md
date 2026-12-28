# mad-max-vr (openxr-openxr-simulator-runtime, headset simulator)

Log `mad-max-vr_20261228-142132.jl`, checked 2026-12-28 14:28. `[measured]`: one VR session.

The head hardly turned, so this log cannot show jitter. Turn the head slowly and smoothly for a few seconds.

- quality: **no-movement**
- 373.83 s; 111.3 pictures, 89.3 pose reads, 110.0 camera writes a second
- turning 0 s, jitter 0 s

## Controllers (Occlusion Drift BeG0nE)

- left: 89.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m
- right: 89.3 reads a second; untracked 0.0% of the time, longest 0.0 s; 0% of the untracked reads came while the other controller was within 0.3 m

![chart](chart.png)

## On the recording

- **OpenXR Simulator preview**: `begone_second_2026-12-28_14-16-30.mp4`; the log starts 301.89 s into it (log file made).
- **OpenXR Simulator preview**: `begone_second_2026-12-28_14-22-12.mp4`; the log starts -39.88 s into it (log file made).
- **game window**: `begone_2026-12-28_14-16-30.mp4`; the log starts 301.89 s into it (log file made).
- **game window**: `begone_2026-12-28_14-22-12.mp4`; the log starts -39.88 s into it (log file made).
- ⚠️ the recording broke at 391 s of the log: game closed, so the recording was stopped (not restarted).
