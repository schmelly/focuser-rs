---
type: Open Question
title: Which knob rotation equals ASCOM inward/outward
description: For a motor coupled directly to a Celestron focus knob it is not established which rotation sense corresponds to ASCOM inward or outward motion.
tags: [celestron, direction, backlash]
sources:
  - id: motor-report
    resource: ../../wiki-sources/research/motor-optics.md
    title: 17HM08-1204S and Celestron focus mechanics report (2026-12-13)
  - id: setup-session
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session 2026-12-13
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

With direct coupling, which knob rotation (clockwise or counterclockwise, seen from where) increases ASCOM Position, and which direction is "inward" in the community sense?

# Why it matters

Celestron advises finishing focus with counterclockwise knob turns, which moves the mirror inward against gravity and reduces mirror flop.[^motor-report] Backlash compensation needs the final approach direction mapped to motor direction; the owner chose the terms inward/outward with a profile comment mapping them to knob cw/ccw.[^setup-session]

# How to resolve

Check on the actual RASA 8 and EdgeHD 8: observe knob versus mirror movement and the focus position increasing or decreasing; decide the sign convention and record it in the profiles (motor direction and encoder direction inversion).

# Blocks

[Focuser optics and mechanics](../domain/focuser-optics-and-mechanics.md), [IFocuserV4](../domain/ifocuser-v4.md).

[^motor-report]: Motor and optics report, section 3 (Celestron final-focus guidance).
[^setup-session]: Setup elicitation session, Q18 and Q31.
