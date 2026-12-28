# I26-VR (VirtualDesktopXR(Bundled), real headset)

Log `I26-VR_20261228-091026.jl`, checked 2026-12-28 09:12. `[measured]`: one VR session.

JITTER in 37 of 37 turning seconds. Why: the camera is written 0.00 times per picture: it is renewed less often than pictures are drawn, so some pictures reuse the previous camera (the rate fault).

- quality: **good**
- 106.16 s; 69.8 pictures, 69.8 pose reads, 0.0 camera writes a second
- turning 37 s, jitter 37 s

## Why

- the camera is written 0.00 times per picture: it is renewed less often than pictures are drawn, so some pictures reuse the previous camera (the rate fault)

## Marks the mod left

- 0.0 s: session begun
- 0.17 s: session visible, not focused
- 0.17 s: session focused

![chart](chart.png)

## On the recording

- a recording is still running: once it stops, run `begone.py frames camera-jitter <run> attach`.
