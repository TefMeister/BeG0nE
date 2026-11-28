# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261129-005806.jl`, checked 2026-11-29 01:44. `[measured]`: one VR session.

JITTER in 38 of 737 turning seconds. Why: the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update).

- quality: **good**
- 2611.7 s; 69.8 pictures, 69.8 pose reads, 69.8 camera writes a second
- turning 737 s, jitter 38 s

## Why

- the camera held still on some pictures although it was written and the pose was fresh: the value written did not change, so look at what sits between the pose and the camera (a smoothing step, a rounding, a once-per-tick game update)

## Controllers (Occlusion Drift BeG0nE)

- left: 69.8 reads a second; untracked 78.2% of the time, longest 1356.93 s; 97% of the untracked reads came while the other controller was within 0.3 m
- right: 69.8 reads a second; untracked 77.4% of the time, longest 1037.96 s; 98% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- a recording is still running: once it stops, run `begone.py frames camera-jitter <run> attach`.
