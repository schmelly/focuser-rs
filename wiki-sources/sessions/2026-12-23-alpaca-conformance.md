<!-- Raw source: owner decisions recorded on 2026-12-23 by claude-code/claude-opus-5-6. Immutable. Amends Q8 items 2 and 5, Q26 and Q27/Q29/Q30 of the 2026-12-13 session. -->

# Alpaca conformance decisions, 2026-12-23

Context: research on the official ASCOM sources, ConformU and INDI's `indi_alpaca_focuser` (`research/ascom-alpaca-spec.md`, `research/indi-alpaca-focuser.md`) showed conflicts with the draft requirements. The assistant made five recommendations and the owner answered each.

1. **Move limits.** Recommended: a move beyond the limits stops at the limit without an error and logs a warning; `MaxIncrement` always equals `MaxStep`, and `max_increment` is removed from the configuration.
   - Owner: "ok but we have to ensure to stop at a 'soft limit' since I do not want to run into a Celestron focuser's mechanical limits. I don't have a strong opinion if we achieve that through max_increment or MaxStep".
   - The assistant chose `MaxStep`, because `MaxIncrement` only limits a single move and repeated moves could still pass any point.
2. **Halt.** Recommended: decelerate, and answer `Halt` only once the motor has stopped. Owner: "seems ok, I'll double check the requirement after the update".
3. **PUT parameter names.** Recommended: exact casing for PUT, case-insensitive for GET. Owner: ok.
4. **Setup page.** Recommended: a small static page in v1; editing settings there stays deferred. Owner: ok.
5. **Device number.** Recommended: fixed at 0, no longer configurable. Owner: ok.

Proposed by the assistant while updating the requirements, and confirmed by the owner the same day ("ok as written"):

- The motor itself never leaves `0..=MaxStep`. The backlash overshoot is shortened at a limit.
- `max_step` must be smaller than the mechanical travel, and the position reset must be done far enough from both mechanical ends.
- The configuration is rejected if stopping from full speed takes longer than 0.5 s.
