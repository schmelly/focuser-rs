---
type: Open Question
title: Travel per knob revolution for RASA 8 and EdgeHD 8
description: The focus travel in micrometres per knob revolution is unknown for the owner's RASA 8 and EdgeHD 8.
tags: [optics, calibration, celestron]
sources:
  - id: motor-report
    resource: ../../wiki-sources/research/motor-optics.md
    title: 17HM08-1204S and Celestron focus mechanics report (2026-12-13)
  - id: rasa-report
    resource: ../../wiki-sources/research/rasa-focuser.md
    title: rasa_focuser analysis report (2026-12-13)
  - id: setup-session
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session 2026-12-13
generated:
  by: "human:david"
  at: "2026-12-21T14:49:19Z"
status: draft
---

# Question

How many micrometres does the focus move per knob revolution on the RASA 8 and on the EdgeHD 8 (mirror travel, and image-plane shift where relevant)?

# Why it matters

Step size, CFZ expressed in steps, hold-slip tolerance and the StepSize value all scale with it. Research found no mm-per-revolution value; only Celestron's focus motor spec of 1000 steps per knob revolution and about 30 turns end to end for the RASA 8; the EdgeHD 8 figure is unknown. The previous firmware assumed 0.75 mm, and the project currently uses 750 um/rev only as an unverified placeholder.[^motor-report][^rasa-report][^setup-session]

# How to resolve

Measure: turn the knob a known number of revolutions while observing the mirror or focuser travel with a dial indicator, or measure total travel and divide by the counted end-to-end turns; or calibrate with the AS5600 plus an image-based focus curve (V-curve). Do it for both scopes.

# Blocks

[Focuser optics and mechanics](../domain/focuser-optics-and-mechanics.md).

[^motor-report]: Motor and optics report, section 3.
[^rasa-report]: rasa_focuser analysis report, section 1 (0.75 mm pitch assumption).
[^setup-session]: Setup elicitation session, Q26: 750 um/rev placeholder.
