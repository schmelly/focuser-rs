---
type: Open Question
title: no_std (alloc-only) TOML parser availability
description: It is unknown whether a suitable TOML parser exists that works in no_std with only alloc, as needed for the runtime-writable configuration file.
tags: [config, toml, no-std]
sources:
  - id: setup-session
    resource: ../../wiki-sources/sessions/2026-12-13-setup-elicitation.md
    title: Setup elicitation session 2026-12-13
generated:
  by: "human:david"
  at: "2026-12-13T12:42:11Z"
status: draft
---

# Question

Is there a maintained TOML parser crate usable on esp-hal (`no_std`, `alloc` only) that fits the project's dependency rules, or must a minimal parser be written?

# Why it matters

The owner decided on a runtime-writable TOML configuration file with profiles stored in a raw flash partition.[^setup-session] No research source covers parser availability, so this is entirely unresearched.

# How to resolve

Survey crates (no_std plus alloc support, size, error handling, compatibility with the dependency allowlist); prototype parsing of the profile schema on the host and on target; otherwise specify a restricted TOML subset and write a small parser.

# Blocks

The future configuration design pages (not yet written); see [IFocuserV4](../domain/ifocuser-v4.md) only for context on exposed settings.

[^setup-session]: Setup elicitation session, Q8 item 5, Q17 and Q27.
