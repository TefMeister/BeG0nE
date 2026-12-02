# visceral-re8-vr (openxr, VR, headset or simulator not recorded)

Log `visceral-re8-vr_20261202-233719.jl`, checked 2026-12-02 23:52. `[measured]`: one VR session.

JITTER in 30 of 378 turning seconds. Why: the pose itself stepped (the runtime or the head input, not the game): in 17 of 30 jittery seconds the camera held about as often as the pose repeated; 20% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame).

- quality: **good**
- 888.6 s; 68.9 pictures, 68.9 pose reads, 68.9 camera writes a second
- turning 378 s, jitter 30 s

## Why

- the pose itself stepped (the runtime or the head input, not the game): in 17 of 30 jittery seconds the camera held about as often as the pose repeated
- 20% of pose reads returned the same pose as the read before while the head was turning: the runtime handed a stale pose (the pose is read at the wrong moment, or from a cached copy, not once per frame after waiting for the frame)

## Controllers (Occlusion Drift BeG0nE)

- left: 68.9 reads a second; untracked 8.6% of the time, longest 15.67 s; 100% of the untracked reads came while the other controller was within 0.3 m
- right: 68.9 reads a second; untracked 22.6% of the time, longest 65.44 s; 38% of the untracked reads came while the other controller was within 0.3 m

## Marks the mod left

- 0.0 s: rebuild2 off=[] scriptbody_off=0

![chart](chart.png)

## On the recording

- a recording is still running: once it stops, run `begone.py frames camera-jitter <run> attach`.
