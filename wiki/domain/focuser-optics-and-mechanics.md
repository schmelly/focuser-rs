---
type: Domain Concept
title: Focuser optics and mechanics (CFZ, Celestron focus, step arithmetic)
description: Critical focus zone values for the two target scopes (RASA 8 and EdgeHD 8), the EdgeHD 8 focal-shift relation, Celestron focusing guidance, knob turns, backlash concept and step-size arithmetic for 1600 steps per revolution.
tags: [optics, cfz, celestron, rasa, edgehd, backlash, steps]
sources:
  - id: motor-report
    resource: ../../wiki-sources/research/motor-optics.md
    title: 17HM08-1204S and Celestron focus mechanics report (2026-12-13)
  - id: rasa-report
    resource: ../../wiki-sources/research/rasa-focuser.md
    title: rasa_focuser analysis report (2026-12-13)
  - id: rasa-repo
    resource: https://github.com/schmelly/rasa_focuser
    title: schmelly/rasa_focuser upstream repository
  - id: scope-session
    resource: ../../wiki-sources/sessions/2026-12-21-telescope-scope.md
    title: Telescope scope decision, 2026-12-21
generated:
  by: "human:david"
  at: "2026-12-21T14:49:19Z"
status: draft
---

The target scopes are the Celestron **RASA 8** (f/2) and **EdgeHD 8** (f/10). The project covers these two only; other models are out of scope for now.[^scope-session] Both are focused by a knob that the motor will drive directly (see [the motor page](hardware/motor-17hm08-1204s.md)). The research report obtained all optical and mechanical values from web-search summaries only; vendor pages were not readable.[^motor-report] The single most important gap is the travel per knob revolution.

# Critical focus zone (CFZ)

Formula (standard, not from a Celestron source): CFZ = 4.88 x lambda x N^2 (total range); with lambda = 0.55 um this is 2.68 um x N^2.[^motor-report]

| Scope | f-number N | CFZ (total) |
|---|---|---|
| RASA 8 | f/2 | about 10.7 um |
| EdgeHD 8 | f/10 | about 268 um |

# EdgeHD 8: secondary magnification

The EdgeHD 8 is an SCT-type design with a moving primary mirror. For such designs the focal-plane shift is approximately m^2 x the primary-mirror shift, with opposite sign (source: telescope-optics.net; the report notes the exact formula text was garbled and not re-checked). For an f/10 SCT with an f/2 primary, m is about 5, so the factor is about 25 (1 mm of mirror travel gives about 25 mm focal shift, valid for a few mm). The EdgeHD 8's m was not found; about 5 is inferred from f/10 and an f/2 primary. The EdgeHD 8 CFZ of 268 um then corresponds to about 10.7 um of mirror travel.[^motor-report]

The RASA 8 is an f/2 prime-focus Schmidt without a secondary mirror, so about 1:1 between mirror and image-plane shift is expected; this is the report's own reasoning and is unverified.[^motor-report]

# Celestron focusing guidance

* Finish focusing with counterclockwise knob turns: this moves the mirror inward against gravity, reducing image shift and mirror flop. Reversing direction can make the focus tube rock on the baffle tube (Celestron knowledge-base article cited in the report).[^motor-report]
* Which knob rotation corresponds to ASCOM "inward/outward" for direct coupling is open: [knob rotation vs ASCOM direction](../open-questions/knob-rotation-vs-ascom-direction.md).

# Knob turns and travel

* RASA 8 manual: about 30 knob turns for the whole focus range (search summary). Not yet known for the EdgeHD 8.[^motor-report]
* Thread pitch or mm per knob revolution: **not found**. Celestron's own focus motor spec lists 1000 steps per knob revolution for its SCT, EdgeHD and RASA scopes.[^motor-report] Open: [travel per knob revolution](../open-questions/travel-per-knob-revolution.md).
* The previous firmware assumed a 0.75 mm focus thread pitch ("RASA/Celestron-style focuser"), unverified; it limited travel to 6 revolutions (9600 steps, 4.5 mm).[^rasa-report][^rasa-repo]

# Backlash concept

Mechanical play when the knob reverses direction; the focus tube can rock on the baffle tube if direction is reversed during final focus, which is why Celestron advises a consistent final approach direction.[^motor-report] The previous firmware had no backlash compensation.[^rasa-report]

# Step-size arithmetic (derived, not sourced as a whole)

* 0.9 deg full step = 400 steps/rev; 4x microstepping gives 1600 steps/rev (as used by the previous firmware).[^rasa-report]
* Step size = travel per rev / 1600. With the unverified 750 um/rev placeholder: 0.46875 um per step (the old firmware's reported StepSize).[^rasa-report]
* At that placeholder, the RASA 8 CFZ of 10.7 um is about 23 steps; the EdgeHD 8 CFZ equals about 10.7 um of mirror travel, also about 23 steps. These scale directly with the real um/rev.
* AS5600 encoder: 4096 counts/rev (see [AS5600](hardware/as5600.md)), so 1600 steps/rev is 2.56 counts per step; at the placeholder one count is about 0.18 um.
* The RASA 8's full end-to-end range at 30 turns is 48000 steps at 1600 steps/rev, versus the old firmware's 9600-step soft limit.

[^motor-report]: Motor and optics report; values from search summaries, see its "Unverified or not found" section.
[^rasa-report]: rasa_focuser analysis report, sections 1 and 3.
[^rasa-repo]: https://github.com/schmelly/rasa_focuser (the 0.75 mm pitch comes from its code).
[^scope-session]: Telescope scope decision, 2026-12-21
