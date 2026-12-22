<!-- Raw research source. Produced 2026-12-13 by a research sub-agent (claude-code/claude-sonnet-5-5) for this project. Analysed: Web search result summaries (vendor sites blocked); see report for per-value sources. Immutable: do not edit; supersede with a new dated report. -->

# 17HM08-1204S and Celestron focus mechanics

Access: WebFetch to omc-stepperonline.com and iceinspace.com.au was refused (ECONNREFUSED, firewall). All data below comes from WebSearch result summaries only. No primary datasheet PDF was read.

## 1. Motor specs
| Item | Value | Source / status |
|---|---|---|
| Step angle | 0.9 deg (400 steps/rev) | OMC listing title (search) - verified |
| Rated current | 1.2 A/phase | OMC + Oyostepper listing - verified |
| Rated voltage | 3.6 V (= 1.2 A x 3.0 ohm) | Oyostepper title; consistent - verified |
| Phase resistance | 3.0 ohm | OMC listing - verified (secondhand) |
| Inductance | 3 mH +/-20% @1 kHz | OMC listing - verified (secondhand) |
| Holding torque | 11 N.cm (15.6 oz.in) | OMC + Oyostepper - verified |
| Detent torque | NOT FOUND | unverified |
| Rotor inertia | NOT FOUND | unverified |
| Body length | 21 mm (42x42x21) | OMC title, Oyostepper - verified |
| Shaft diameter | 5 mm, shaft length 17 mm | Oyostepper - single source (shaft type, D-cut or round, not confirmed) |
| Leads | 4 (bipolar) | both - verified |
| Weight | ~150 g motor (Oyostepper); 0.25 kg gross incl. packaging (OMC) | single source for 150 g |

## 2. Derivations (TMC2209, Rsense 0.1 ohm, VM = 5 V)
Assumptions: R = 3.0 ohm, L = 3 mH, 100 rotor teeth (0.9 deg), T_hold = 0.11 N.m with the datasheet's two-phase-on convention at 1.2 A. Usable bridge voltage about 4.7 V after driver drops.

Current setting (TMC2209 datasheet formula, quoted from memory, not re-checked online): Irms = (CS+1)/32 x Vfs/(Rs+0.02) x 0.707. With Rs = 0.1 ohm, Vfs = 0.325 V (vsense=0) the maximum is 1.9 A. For 400 mA use CS about 6 (0.42 A). For 100 mA use vsense=1 (0.18 V, max 1.06 A) with CS=2 (about 0.10 A).

### (a) Is 5 V enough?
- DC rated drive needs 1.2 x 3 = 3.6 V.
- Sine microstepping at 1.2 A RMS has a peak of 1.7 A and needs 5.1 V at standstill, which is more than 5 V. So the motor cannot reach full rated current on 5 V. It does not need to at 100 to 400 mA.
- Torque constant per phase: Kt = 0.11/(sqrt2 x 1.2) = 0.0648 N.m/A. Peak back-EMF = Kt x w_mech = 0.407 V per rev/s.
- Electrical frequency = 100 x rev/s. At 1 rev/s, wL = 2pi x 100 x 3 mH = 1.885 ohm.
- Voltage requirement (back-EMF in phase with current, inductive drop in quadrature): V^2 = (Ipk R + Ke n)^2 + (Ipk wL n)^2, with n in rev/s.
- At 400 mA RMS (Ipk 0.566 A): at 1 rev/s V = sqrt(2.10^2 + 1.07^2) = 2.4 V, which is fine. Setting V = 4.7 V gives a corner of about 3.3 rev/s (about 200 rpm, about 1340 full steps/s).
- At 100 mA RMS (Ipk 0.141 A): corner of about 8.9 rev/s.
- Conservative L/R corner (wL = R): f = R/(2 pi L) = 159 Hz electrical = 1.6 rev/s. Torque starts to roll off from about there.
- Conclusion: 5 V is sufficient for about 1 rev/s at 100 to 400 mA, and for a focuser (well below 1 rev/s) with large margin. TMC2209 VM minimum is 4.75 V (from memory), so a 5 V rail must not sag.

### (b) Holding torque
With the 1.2 A rating treated as RMS, torque scales as T = 11 N.cm x Irms/1.2 (linear, no saturation, which is reasonable at these currents):
- 400 mA RMS: about 3.7 N.cm (0.037 N.m).
- 100 mA RMS: about 0.92 N.cm.
- If 1.2 A is read strictly as the DC per-phase current, the same ratio gives the same result.

### (c) Coil dissipation, both phases: P = 2 x Irms^2 x R
- 100 mA: 2 x 0.01 x 3 = 0.06 W.
- 400 mA: 2 x 0.16 x 3 = 0.96 W (about 1.15 W with a hot copper R, +20%).
- Driver RDS(on) and sense resistor losses at 400 mA add about 0.14 W (2 x 0.16 x ~0.44 ohm).

### (d) 5 V supply current
- Hold at 100 mA: 0.06 W / 5 V = 12 mA, plus driver quiescent of a few mA, so about 20 mA.
- Hold at 400 mA: about (0.96 + 0.14) W / 5 V = about 0.22 A.
- Moving at 1 rev/s (400 mA): unloaded, about the same, 0.22 to 0.25 A. Mechanical power at 1 rev/s, fully loaded to hold torque, would be T x w = 0.037 x 6.28 = 0.23 W, so the worst case is about 1.35 W, i.e. about 0.27 A. A real focuser load is far smaller.
- Moving at 1 rev/s (100 mA): about 0.03 A.
- These are averages. Chopper peaks are higher, so use a bulk capacitor. Using IHOLD (standstill current reduction) cuts the hold values further.

## 3. Celestron focus mechanics
- Knob turns end to end: the Celestron RASA 8 manual says about 30 turns for the whole focus range (from a search summary). An iceinspace forum user reported just over 42 turns stop to stop, probably for a standard SCT (the scope was not clearly identified). Not verified for RASA 11 or EdgeHD.
- Thread pitch / mm per knob rev: NOT FOUND. Celestron's own focus motor spec lists 1000 steps per knob rev for SCT/EdgeHD/RASA.
- Final focus direction: Celestron's knowledge base article ("My image shifts when I'm focusing my SCT...") says to finish focusing with counterclockwise knob turns, which moves the mirror inward against gravity and reduces image shift and mirror flop. Reversing direction can make the focus tube rock on the baffle tube.
- SCT secondary magnification: focal-plane shift is approximately m^2 x primary-mirror shift, in the opposite sign. Source: telescope-optics.net. The exact formula text was garbled and not re-checked. For an f/10 SCT with an f/2 primary, m is about 5, so the factor is about 25 (1 mm of mirror travel gives about 25 mm of focal shift, valid for a few mm). I did not find explicit m values for EdgeHD 8 and 11; both are f/10 with about f/2 primaries, so about 5 by inference.
- RASA is an f/2 prime-focus Schmidt with no secondary mirror. The expected factor is about 1:1 between mirror and image-plane shift. This is my reasoning and unverified.
- Critical focus zone (not from a Celestron source; standard formula): CFZ = 4.88 x lambda x N^2 (total range, lambda = 0.55 um gives 2.68 um x N^2).
  - RASA 8 (f/2): about 10.7 um.
  - RASA 11 (f/2.2): about 13 um (the real f-number is about 2.22, so about 13.2 um).
  - EdgeHD 8 and 11 (f/10): about 268 um.
- Using the factor of about 25, the f/10 CFZ of 268 um corresponds to about 10.7 um of mirror travel. Per knob rev this depends on the unknown mm/rev, which is the main gap for the user to measure.

## Unverified or not found
Detent torque, rotor inertia, shaft type, knob pitch (mm/rev), RASA 11 and EdgeHD end-to-end turns, and the TMC2209 formula and VM minimum (from memory). The motor values rest on the OMC and Oyostepper search summaries, not a datasheet PDF.
