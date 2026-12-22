<!-- Raw source: owner decision recorded on 2026-12-22 by claude-code/claude-opus-5-5. Immutable. Amends Q19 and the slip-detection item of the 2026-12-13 session. -->

# Encoder deviations are warnings, 2026-12-22

- During normal operation, encoder deviations shall not raise hard faults that stop an imaging session. This covers both post-move verification and slip while holding. A focuser one tiny step out of tolerance must not block motion.
- Logging warnings is fine.
- An alerting feature, which notifies the user of such warnings, may come later. It is deferred.
