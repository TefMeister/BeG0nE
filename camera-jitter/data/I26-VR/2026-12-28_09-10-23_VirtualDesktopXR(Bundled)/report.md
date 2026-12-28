# I26-VR (VirtualDesktopXR(Bundled), real headset)

Log `I26-VR_20261228-090712.jl`, checked 2026-12-28 09:10. `[measured]`: one VR session.

JITTER in 41 of 41 turning seconds. Why: the camera is written 0.00 times per picture: it is renewed less often than pictures are drawn, so some pictures reuse the previous camera (the rate fault).

- quality: **good**
- 191.41 s; 68.7 pictures, 68.7 pose reads, 0.0 camera writes a second
- turning 41 s, jitter 41 s

## Why

- the camera is written 0.00 times per picture: it is renewed less often than pictures are drawn, so some pictures reuse the previous camera (the rate fault)

## Marks the mod left

- 0.0 s: session begun
- 0.34 s: session visible, not focused
- 0.34 s: session focused

![chart](chart.png)

## On the recording

- a recording is still running: once it stops, run `begone.py frames camera-jitter <run> attach`.
