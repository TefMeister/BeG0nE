# What the numbers say about jittery and smooth VR cameras

Rebuilt 2027-01-02 16:48 from 740 sessions boiled down to 90 patterns. A pattern is one way a mod behaved; sessions that behaved the same way count as one. A pattern is grouped as jittery or smooth by the checker's own verdict, unless the person wearing the headset said otherwise with `file_jitter.py label`, which outranks it. Every line is `[measured]` on our own mods.

## Across every game, headset simulator

20 patterns: 20 jittery, 0 smooth, 0 contradictory, 20 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## mad-max-vr, headset simulator

13 patterns: 13 jittery, 0 smooth, 0 contradictory, 13 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## the-darkness-vr, headset simulator

7 patterns: 7 jittery, 0 smooth, 0 contradictory, 7 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## Across every game, real headset

10 patterns: 10 jittery, 0 smooth, 0 contradictory, 10 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## mad-max-vr, real headset

1 patterns: 1 jittery, 0 smooth, 0 contradictory, 1 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## the-darkness-vr, real headset

9 patterns: 9 jittery, 0 smooth, 0 contradictory, 9 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## Across every game, VR, headset or simulator not recorded

60 patterns: 60 jittery, 0 smooth, 0 contradictory, 60 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## alan-wake-vr, VR, headset or simulator not recorded

1 patterns: 1 jittery, 0 smooth, 0 contradictory, 1 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## alice-madness-returns-vr, VR, headset or simulator not recorded

1 patterns: 1 jittery, 0 smooth, 0 contradictory, 1 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## hard-reset-vr, VR, headset or simulator not recorded

13 patterns: 13 jittery, 0 smooth, 0 contradictory, 13 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## prototype-vr, VR, headset or simulator not recorded

3 patterns: 3 jittery, 0 smooth, 0 contradictory, 3 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## psychonauts-vr, VR, headset or simulator not recorded

3 patterns: 3 jittery, 0 smooth, 0 contradictory, 3 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## visceral-re8-vr, VR, headset or simulator not recorded

39 patterns: 39 jittery, 0 smooth, 0 contradictory, 39 unlabelled.

Nothing to compare yet: it needs at least one labelled jittery and one labelled smooth pattern.

## Every pattern

| id | label | where | seen | games | camera writes per picture | pose reads per picture | pictures that went out with an unchanged camera | pose reads identical to the one before | pictures whose camera was written from the pose before the newest one | age of the pose when the camera was written (ms) | pictures a second | checker said |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `bf52fd0b10` | unlabelled | VR, headset or simulator not recorded | 14 | visceral-re8-vr | 1 | 1 | 0 | 0 | 0.3 | 0 | 70 | JITTER |
| `96a5808884` | unlabelled | VR, headset or simulator not recorded | 10 | visceral-re8-vr | 1 | 1 | 0.05 | 0.05 | 0.3 | 0 | 70 | JITTER |
| `6c1a63c27b` | unlabelled | VR, headset or simulator not recorded | 5 | visceral-re8-vr | 1 | 1 | 0 | 0 | 0.2 | 0 | 70 | JITTER |
| `27fb069e4c` | unlabelled | headset simulator | 3 | the-darkness-vr | 1 | 1 | 1 | 1 | 0 | 0 | 60 | JITTER |
| `4418af7891` | unlabelled | headset simulator | 3 | mad-max-vr | 1 | 0.55 | 0.8 | 0.65 | 0 | 6 | 170 | JITTER |
| `36b17cb6a5` | unlabelled | real headset | 2 | the-darkness-vr | 1 | 1 | 0 | 0 | 0.3 | 0 | 60 | JITTER |
| `7567440f0f` | unlabelled | VR, headset or simulator not recorded | 2 | visceral-re8-vr | 1 | 1 | 0.05 | 0 | 0.3 | 0 | 70 | JITTER |
| `8512cfa996` | unlabelled | headset simulator | 2 | the-darkness-vr | 1 | 1 | 1 | 1 | 0 | 0 | 75 | JITTER |
| `a59d640404` | unlabelled | real headset | 2 | the-darkness-vr | 1 | 1 | 0.05 | 0.05 | 0.3 | 0 | 50 | JITTER |
| `c5d0fc3461` | unlabelled | real headset | 2 | the-darkness-vr | 1 | 1 | 0 | 0 | 0.3 | 0 | 55 | JITTER |
| `e17ec53b18` | unlabelled | VR, headset or simulator not recorded | 2 | visceral-re8-vr | 1 | 1 | 0.7 | 0.7 | 0 | 0 | 75 | JITTER |
| `012de31e61` | unlabelled | real headset | 1 | the-darkness-vr | 1 | 1 | 0.05 | 0.05 | 0.3 | 0 | 45 | JITTER |
| `0c2dc55fb9` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 0.55 | 0.8 | 0.6 | 0 | 4 | 170 | JITTER |
| `1355201647` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 1.15 | 1 | 1 | 0 | 2 | 55 | JITTER |
| `13603247e5` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 1.05 | 1 | 1 | 0 | 2 | 60 | JITTER |
| `14fbae90c7` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 1.45 | 1 | 0.75 | 0.75 | 0 | 8 | 60 | JITTER |
| `1546ff9939` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 1.8 | 1 | 0.15 | 0 | 0.9 | 8 | 70 | JITTER |
| `16936dbe2f` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.7 | 0.7 | 0.2 | 0 | 60 | JITTER |
| `17b4368519` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.5 | 0.7 | 0.1 | 0 | 70 | JITTER |
| `18262295fb` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 0.7 | 0.8 | 0.75 | 0 | 6 | 125 | JITTER |
| `186ceaffd1` | unlabelled | headset simulator | 1 | the-darkness-vr | 1 | 1 | 0.85 | 0.85 | 0 | 0 | 50 | JITTER |
| `18732c3fcd` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 1.9 | 1 | 0.1 | 0.05 | 0 | 12 | 65 | JITTER |
| `1b8757d98b` | unlabelled | real headset | 1 | the-darkness-vr | 1 | 1 | 0.1 | 0.1 | 0.3 | 0 | 55 | JITTER |
| `1c8918554c` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 2 | 1 | 0.1 | 0.05 | 0 | 16 | 60 | JITTER |
| `2d7c615537` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.55 | 0.7 | 0.1 | 0 | 80 | JITTER |
| `2e0380094f` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.65 | 0.65 | 0.1 | 0 | 70 | JITTER |
| `33a9744571` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 1 | 0 | 0 | 0 | 4 | 60 | JITTER |
| `33ce525ad0` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 1 | 0 | 0.4 | 0 | 70 | JITTER |
| `357161c1f2` | unlabelled | headset simulator | 1 | the-darkness-vr | 1 | 1 | 1 | 1 | 0 | 0 | 90 | JITTER |
| `39f13681e4` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.7 | 0.7 | 0.1 | 0 | 60 | JITTER |
| `3d087f7651` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.65 | 0.7 | 0.1 | 0 | 75 | JITTER |
| `3e083d692f` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 1.7 | 1 | 1 | 1 | 0.5 | 6 | 90 | JITTER |
| `41852d3efc` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 1 | 0.65 | 0.2 | 0 | 70 | JITTER |
| `4196cf8b40` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.7 | 0.7 | 0.1 | 0 | 75 | JITTER |
| `47388223ab` | unlabelled | real headset | 1 | the-darkness-vr | 1 | 1 | 0.05 | 0.05 | 0.3 | 0 | 55 | JITTER |
| `473fdc76de` | unlabelled | real headset | 1 | the-darkness-vr | 1 | 1 | 0.1 | 0.1 | 0.3 | 0 | 50 | JITTER |
| `4cc8daff62` | unlabelled | headset simulator | 1 | mad-max-vr | 1.05 | 0.6 | 0.6 | 0.3 | 0 | 6 | 165 | JITTER |
| `4f5cab0f86` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 1 | 0.8 | 0.1 | 0 | 80 | JITTER |
| `4f81456260` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.6 | 0.7 | 0 | 0 | 75 | JITTER |
| `4fd84f808f` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 2 | 1 | 1 | 1 | 0 | 4 | 60 | JITTER |
| `53feda5d6f` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.05 | 0 | 0.2 | 0 | 70 | JITTER |
| `597cc4eefd` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.05 | 0.05 | 0.2 | 0 | 70 | JITTER |
| `5afdb64b9c` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.1 | 0 | 0.1 | 0 | 70 | JITTER |
| `5b070ac22c` | unlabelled | VR, headset or simulator not recorded | 1 | prototype-vr | 4.85 | 1 | 0.25 | 0 | 0.5 | 6 | 90 | JITTER |
| `5ceaaf1dc1` | unlabelled | real headset | 1 | mad-max-vr | 1.05 | 0.5 | 0.5 | 0 | 0.1 | 6 | 175 | JITTER |
| `5fa6000ffd` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.7 | 0.7 | 0.1 | 0 | 55 | JITTER |
| `63aaaa6bac` | unlabelled | headset simulator | 1 | the-darkness-vr | 1 | 1 | 0.85 | 0.85 | 0 | 0 | 60 | JITTER |
| `67e91faa8f` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.55 | 0.65 | 0.1 | 0 | 60 | JITTER |
| `6bb0d4b2f5` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.8 | 0.8 | 0 | 0 | 70 | JITTER |
| `6d791b41c4` | unlabelled | VR, headset or simulator not recorded | 1 | prototype-vr | 5.4 | 1 | 0.25 | 0 | 0.4 | 6 | 90 | JITTER |
| `713b086c74` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.55 | 0.55 | 0 | 0 | 60 | JITTER |
| `71a4382280` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 1.6 | 1 | 1 | 1 | 0 | 6 | 90 | JITTER |
| `744cf4bd1f` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.4 | 0.75 | 0.1 | 0 | 75 | JITTER |
| `7edfd2257f` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 2 | 1 | 0.05 | 0.05 | 0 | 4 | 60 | JITTER |
| `80cf90494e` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.6 | 0.7 | 0.1 | 0 | 80 | JITTER |
| `8ebb906ef1` | unlabelled | VR, headset or simulator not recorded | 1 | psychonauts-vr | 1 | 1 | 1 | 1 | 0.5 | 8 | 60 | JITTER |
| `90897fb697` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0 | 0 | 0.3 | 0 | 65 | JITTER |
| `9b651f93fc` | unlabelled | VR, headset or simulator not recorded | 1 | alice-madness-returns-vr | 0.25 | 1 | 1 | 1 | 0 | 10 | 60 | JITTER |
| `a2fb63286a` | unlabelled | real headset | 1 | the-darkness-vr | 1 | 1 | 0.05 | 0.05 | 0.3 | 0 | 65 | JITTER |
| `aaf3ac4854` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.75 | 0.75 | 0.2 | 0 | 60 | JITTER |
| `aed938105b` | unlabelled | headset simulator | 1 | the-darkness-vr | 1 | 1 | 0.8 | 0.8 | 0 | 0 | 55 | JITTER |
| `b0523ef79f` | unlabelled | real headset | 1 | the-darkness-vr | 1 | 1 | 0 | 0 | 0.3 | 0 | 65 | JITTER |
| `b065be38bf` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 0.5 | 0.8 | 0.65 | 0 | 6 | 170 | JITTER |
| `b0e3cb5b83` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.6 | 0.75 | 0.1 | 0 | 75 | JITTER |
| `b1ccdd93ca` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.65 | 0.65 | 0.2 | 0 | 70 | JITTER |
| `b1f4639a8b` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.7 | 0.7 | 0 | 0 | 70 | JITTER |
| `b655c84ef4` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.75 | 0.75 | 0.1 | 0 | 80 | JITTER |
| `b67ba95fc1` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 0.6 | 0.8 | 0.65 | 0 | 6 | 155 | JITTER |
| `bcc465654e` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.7 | 0.75 | 0.1 | 0 | 80 | JITTER |
| `bdbaf5b39c` | unlabelled | VR, headset or simulator not recorded | 1 | alan-wake-vr | 1.15 | 1 | 0.2 | 0 | 0.5 | 8 | 70 | JITTER |
| `c3ea40007b` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.5 | 0.7 | 0.2 | 0 | 70 | JITTER |
| `c716d3133a` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 0.6 | 0.8 | 0.65 | 0 | 6 | 150 | JITTER |
| `cbc801048d` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.7 | 0.7 | 0.1 | 0 | 80 | JITTER |
| `cc0583d319` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 1.15 | 1 | 1 | 1 | 1 | 8 | 60 | JITTER |
| `cd363d8de5` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 1.05 | 1 | 1 | 0 | 2 | 55 | JITTER |
| `cdf605f801` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 0.5 | 1 | 1 | 0.5 | 6 | 175 | JITTER |
| `d395760696` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.65 | 0.75 | 0.1 | 0 | 75 | JITTER |
| `d515c8cfa3` | unlabelled | headset simulator | 1 | the-darkness-vr | 1 | 1 | 0.6 | 0.6 | 0 | 0 | 65 | JITTER |
| `da8645791e` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 2 | 1 | 0.15 | 0 | 0.8 | 8 | 70 | JITTER |
| `db933ed768` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.05 | 0 | 0.3 | 0 | 65 | JITTER |
| `de5015242c` | unlabelled | VR, headset or simulator not recorded | 1 | psychonauts-vr | 1 | 1 | 1 | 1 | 0 | 10 | 60 | JITTER |
| `e2783611d1` | unlabelled | headset simulator | 1 | mad-max-vr | 1 | 0.55 | 0.8 | 0.65 | 0 | 6 | 165 | JITTER |
| `e3a9fa3444` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.6 | 0.65 | 0 | 0 | 65 | JITTER |
| `e5a43b867f` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 1.4 | 1 | 0.8 | 0.8 | 0.9 | 6 | 60 | JITTER |
| `ebc1c2cca2` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0.45 | 0.7 | 0.1 | 0 | 80 | JITTER |
| `f273af45fa` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 1.6 | 1 | 0.2 | 0.1 | 0 | 10 | 65 | JITTER |
| `f3f41c5656` | unlabelled | VR, headset or simulator not recorded | 1 | hard-reset-vr | 189 | 1 | 0.15 | 0 | 0.1 | 8 | 70 | JITTER |
| `f5df67747d` | unlabelled | VR, headset or simulator not recorded | 1 | visceral-re8-vr | 1 | 1 | 0 | 0 | 0.4 | 0 | 70 | JITTER |
| `f93b5e5b35` | unlabelled | VR, headset or simulator not recorded | 1 | prototype-vr | 6.6 | 1 | 1 | 1 | 0.1 | 6 | 90 | JITTER |
| `fd3a0cb673` | unlabelled | VR, headset or simulator not recorded | 1 | psychonauts-vr | 0.9 | 1 | 1 | 1 | 0.5 | 8 | 60 | JITTER |
