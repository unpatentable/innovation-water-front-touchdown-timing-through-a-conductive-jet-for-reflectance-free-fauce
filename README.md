# Water-Front Touchdown Timing Through a Conductive Jet for Reflectance-Free Faucet Activation

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Sensor Fusion](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=sensor-fusion)

---

### Why We Invented This Technology
People using public restrooms in airports, hospitals, schools, malls and offices routinely wave their hands under touchless faucets, soap dispensers and towel dispensers that fail to see them, shut off mid-rinse, or fire at nothing. These fixtures mostly rely on a single cheap infrared reflectance sensor, which is known to struggle with darker skin tones, wet or soapy hands, reflective sinks and bright ambient light. My rough, unverified estimate is that several hundred million to over a billion people meet such fixtures on a given day and lose 5-15 seconds per failure; the depth is small per person, but if nothing changes the cost is shortened or abandoned handwashing in exactly the places where hygiene matters most (hospitals, food service), a persistent inequity for dark-skinned users, and wasted water from false triggers.

### The Innovation
## Abstract
Touchless faucets miss hands because one infrared reflectance threshold must reject basin clutter while still catching dark, wet or off-axis hands. This concept inverts the sequence: on the faintest cue the faucet releases a 10–15 mL probe discharge (estimate) and lets the advancing water front do the sensing. A ring electrode in an insulating laminar outlet measures jet admittance. The delay until the conductive touchdown step, and the step's size, give two independent ranges to the first object the water meets. Early touchdown means a hand, and flow simply continues. Because a false alarm now costs millilitres, the optical trigger can sit at its noise floor.

## Background & Prior Work
Commercial sensor faucets use active-infrared intensity thresholds, triangulation or time-of-flight modules, ultrasonic echo ([US 4,788,998](https://patents.google.com/patent/US4788998)) or capacitive spout electrodes. Adaptive optical controllers subtract a water-stream baseline and bridge dropouts with roughly two-second run-on timers ([US 5,566,702](https://patents.google.com/patent/US5566702)).

Using the flowing stream as an electrical path to the user's hand is published. Philipp's time-domain capacitive detector tracks continued hand presence through the stream after the valve opens ([US 5,730,165](https://patents.google.com/patent/US5730165A/en)). Masco distinguishes hands-in-stream from proximity states ([US 8,944,105](https://www.freepatentsonline.com/8944105.html)). [US 8,376,313](https://patents.google.com/patent/US8376313) notes that earth-grounded supply water degrades stream-coupled electrodes.

In all of these, a separate sensor must first decide with confidence to open the valve; stream sensing only modifies or maintains flow. None uses a deliberately short discharge as a ranging probe, times the water front, or uses jet resistance as a length measure.

## Competitive Landscape & Strategic Edge
Sloan, Kohler, TOTO, Zurn, Moen and Delta compete on better "see-before-flow" sensors: adaptive infrared, time-of-flight, dual-beam and capacitive fields. Each still needs a conservative trigger threshold, because a false trigger costs a full minimum run. The blind spot is treating the actuator as output only. Here the dispensed medium is the measuring instrument, so the detection zone is the delivery zone by construction, with no aiming or basin-reflection tuning. The added hardware is one electrode ring, one wire and one resistor. Grounded supply water, a nuisance in prior capacitive designs, becomes the ratiometric reference arm. Open publication keeps this "commit-then-verify" architecture available to every manufacturer.

## Core Concept
**Inversion.** Conventional logic is sense, be certain, then dispense. Here it is dispense a little, then let the water report what it hit. In Bayes-risk terms the trigger threshold on the likelihood ratio is Λ* = (C_FA/C_miss)·(P0/P1). A false alarm today costs a minimum run of about 60 mL (2 s at 1.9 L/min). Cutting C_FA to a 10–15 mL probe (estimate, including valve-closing tail) lowers Λ* about four- to six-fold. The existing infrared sensor can then trigger on any ~3σ deviation from its adaptive baseline, in either direction. The assembly-automation analogues are vacuum-confirmed pick-and-place, where the working medium verifies its own result, and touch-trigger probing with fixture teach-in.

**Hardware.** A polymer laminar (non-aerating) outlet insert has an insulating bore of Ø8 mm × 30 mm ending in a Ø6 mm exit orifice. Two wetted rings are moulded in, of 316L stainless or carbon-filled polymer:
- **E0**, at the bore inlet, tied to circuit reference and to the faucet body and plumbing.
- **E1**, at the exit, the sense electrode.

E1 is driven through R_ref = 22 kΩ with a capacitor-coupled sine of 100 kHz at ≤1 V rms and zero DC bias. The microcontroller demodulates E1 voltage in quadrature (I/Q) at a 1 kHz update rate, giving complex admittance Y with 1 ms time resolution. The valve is a fast latching solenoid; its dead time is learned.

**Jet circuit model.** Before touchdown, Y0 = 1/R_back, with R_back = L_i/(σA_i) the water plug between E1 and E0. After touchdown, Y = 1/R_back + 1/(R_jet(L) + Z_b), where Z_b is the user's coupling to building ground (about 20–150 pF). A falling jet thins as it accelerates, so

R_jet(L) = [(v0² + 2gL)^(3/2) − v0³] / (3gσQ).

The normalised step s = |ΔY|/Y0 = R_back/|R_jet + Z_b| is independent of water conductivity σ when Z_b is small. That makes the plug a built-in reference.

Worked values for Q = 1.9 L/min, v0 = 1.1 m/s, σ = 300 µS/cm (calculated, not measured):

| Target | Jet length | R_jet | Step s |
|---|---|---|---|
| Hand | 5 cm | 68 kΩ | 0.29 |
| Hand | 7 cm | 101 kΩ | 0.20 |
| Hand | 12 cm | 193 kΩ | 0.10 |
| Grounded steel basin | 18–25 cm | 321–493 kΩ | 0.06–0.04 |
| Insulating porcelain basin | n/a | n/a | essentially none |

R_back is 20 kΩ in this case. In the worst case considered (800 µS/cm, 20 pF coupling), s ≈ 0.08 with a strongly capacitive phase, still separable from a resistive basin return.

**Water-front timing.** Touchdown delay after flow start is t(L) = (√(v0² + 2gL) − v0)/g. That gives 39 ms at 5 cm and 80 ms at 12 cm, against 110–140 ms for a basin at 18–25 cm. Each probe therefore yields two physically independent range estimates from one electrode: a kinematic one (L_t from delay) and a resistive one (L_R from s). A phase angle separates capacitive bodies from galvanic basins.

**Algorithm.**
1. **Idle.** Sample the existing infrared channel at 8–10 Hz. Raise a cue when |x − μ| > 3σ_n in either direction; the photodiode's ambient DC level may serve as a second cue.
2. **Probe.** Open the valve, start the lock-in, and record Y0 during valve dead time.
3. **Detect touchdown** as the first step with s ≥ 0.02; log t_td, s and phase.
4. **Classify as hand** if t_td < t_b − 25 ms, or s > s_b + 0.03, or the phase is capacitive beyond the learned basin phase. Here (t_b, s_b) is the taught empty-basin signature; for insulating basins any step qualifies.
5. **If hand,** keep flowing with no added latency, since the probe is the start of flow. Hold while the stream-contact signature persists, or while conventional strong infrared presence persists (an OR fallback for insulating objects). Close 0.3 s after loss, subject to the usual maximum-run timeout.
6. **If not,** close at t_b + 20 ms (default 180 ms).

**Self-teaching and budget.** At installation the unit fires three probes into the empty basin to learn (t_b, s_b, valve delay). Every later unconfirmed probe updates these by exponential averaging, which tracks supply-pressure and conductivity drift. A token bucket caps probes at six per minute and raises the cue multiplier if more than 80% of the last 50 probes were unconfirmed. Closing 0.3 s after hands leave, instead of a ~2 s run-on, saves about 54 mL per use at 1.9 L/min (calculated). That offsets roughly four false probes per genuine wash.

## Physics & Logical Feasibility
Tap water at 50–800 µS/cm gives jet resistances of tens to hundreds of kΩ, readily measured by a lock-in at 100 kHz. A Ø6 mm laminar jet at 1.1 m/s has Weber number ≈ 100. Rayleigh-regime break-up length (about 12–19·d·√We) is an estimated 0.7–1.1 m for an ideal nozzle, well beyond basin depth, so electrical continuity to touchdown is plausible. Needle-spray and heavily aerated outlets do not qualify.

Body current is at most about 20 µA rms at 100 kHz. That is far below the ~0.5 mA perception threshold at power frequency (IEC 60479), and zero DC bias avoids net electrolysis. Delay separation (≥30 ms) exceeds 1 ms sampling plus an estimated ±10 ms valve jitter.

Critical assumptions:
- A coherent jet from the outlet to the hand.
- User coupling of at least ~20 pF to fixture reference.
- A wire routed to the outlet.
- At least a weak cue to launch the probe.

## Implementation Readiness & Key Constraints
- **Months 0–3.** Bench rig measuring s and t_td against target height, conductivity, flow rate and basin material (porcelain, grounded and floating stainless, solid surface), with gloved and soapy hands.
- **Months 3–9.** Firmware on an existing sensor-faucet platform; moulded insert with rings; valve-jitter characterisation; scale and biofilm ageing of electrodes.
- **Months 9–18.** Restroom pilot logging probe counts and water use; certification to ASME A112.18.1/CSA B125.1 and NSF/ANSI/CAN 61 and 372.

All parts are commodity items. The main dependencies are a sufficiently fast valve, wire routing in the spout (trivial for tip-sensor designs, harder for base-sensor retrofits), and a laminar insert that keeps the jet coherent at 1.3–1.9 L/min. No performance data exist yet, and every figure here is calculated or estimated.

## Utility & Purpose
The design removes the hand-waving loop at public sinks. Skin reflectance, wetness, lighting and basin finish no longer enter the confirm-and-hold decision. They affect only whether a noise-floor cue occurs, a far weaker requirement than crossing a clutter-safe threshold. Water arrives where the hands are, stays on exactly while they are in the stream, and stops within 0.3 s. Beneficiaries include restroom users (especially darker-skinned users, whom reflectance thresholds are reported to serve worst), facility operators, infection-control teams who want complete handwashing, and water utilities. Immediate uses are airports, schools, hospitals, food service and transit facilities.

## Potential Applications & Impact
Beyond lavatory faucets, the method suits surgical scrub sinks, bottle and pet-bowl fillers (range to the receiving surface), bidet and shower spray confirmation, and laboratory wash stations.

Liquid soap is ionically conductive, so a soap dispenser could verify stream-to-hand contact and meter by it; this extension is untested. Paper-towel dispensers have no conductive medium. Only the cost-inversion logic (a cheap, reversible partial actuation before commitment) transfers there, and that is outside this disclosure's core.

More broadly, "actuator medium as ranging probe" suggests low-cost verification in agricultural spraying, dosing and dispensing robotics. The measured R_back also gives a free conductivity reading per use, a possible water-quality or stagnation indicator for building management.

## Market/Adoption Feasibility (If Applicable)
The added bill of materials (two rings, a wire, a resistor and a coupling capacitor) is estimated at under US$1 at volume. No new optics, radio or regulatory category is involved. The design reuses existing controllers, solenoids and standard outlet-insert formats, so manufacturers can ship it as a firmware-plus-insert revision. Barriers are spout wiring for retrofits, validation across water chemistries, and operator acceptance of occasional brief probe squirts. Enablers are the laminar outlets already favoured in healthcare specifications, common microcontroller ADC and timer peripherals, and water savings that can be audited from logged probe and run times.

## Risk & Counterarguments
- **No cue at all.** If the optical channel produces no deviation, no probe launches. The design eliminates threshold-driven misses, not zero-signal ones.
- **Cue-rich sites.** Flicker or heavy traffic may exhaust the probe budget and raise thresholds.
- **Electrical ambiguity.** Hands held at basin-floor height above grounded steel are ambiguous in timing; phase and infrared fallback must carry them.
- **Fouling.** Scale or biofilm on the rings, and droplet bridges across the outlet face, can perturb Y0.
- **Jet break-up.** Low pressure or a damaged insert may break the jet, preventing confirmation.
- **Poor coupling.** Battery units on all-plastic plumbing may have weak ground coupling.
- **Acceptance and compliance.** Users may dislike probe squirts. Electrical contact with users through water requires documented compliance with appliance leakage-current limits.

## Open Questions & Future Research Directions
- Measured jet coherence and impedance noise for commercial laminar inserts across 100–550 kPa supply pressure.
- Real valve jitter and closing-tail volumes.
- Distributions of body coupling capacitance in restrooms with plastic plumbing.
- Empirical cue rates at 3σ thresholds, and the resulting probe water budget.
- Whether an idle E1 can serve as a short-range capacitive cue, removing optics entirely.
- Glove, prosthesis and child-hand performance.
- Whether moderate aeration is tolerable using an effective-conductivity correction.
- Conductive soap-stream verification.
- Using learned t_b drift as a supply-pressure and leak diagnostic across fixture fleets.

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis whose central mechanism was not found in the prior art identified. The closest art is [US 5,730,165](https://patents.google.com/patent/US5730165A/en) and [US 8,944,105](https://www.freepatentsonline.com/8944105.html), which already sense hands through the water stream; that element is not claimed as new. Three things are new relative to them:
- A deliberately truncated probe discharge launched on sub-threshold evidence.
- Ranging by water-front touchdown delay against a self-taught basin delay.
- A ratiometric jet-resistance length estimate that uses the grounded supply plug as reference, which is the condition [US 8,376,313](https://patents.google.com/patent/US8376313) treats as a defect.

Three searches surfaced none of these. That is not proof of absence.

## References & Prior Art Checks
- Philipp, [US 5,730,165](https://patents.google.com/patent/US5730165A/en), time-domain capacitive field detector.
- Masco, [US 8,944,105](https://www.freepatentsonline.com/8944105.html); [US 8,376,313](https://patents.google.com/patent/US8376313); [US 2019/0264429](https://patents.google.com/patent/US20190264429A1/en).
- [US 5,566,702](https://patents.google.com/patent/US5566702); [US 4,788,998](https://patents.google.com/patent/US4788998); [WO 2011/133665](https://patents.google.com/patent/WO2011133665A1).
- From recall: Eggers & Villermaux, "Physics of liquid jets," Rep. Prog. Phys. 71 (2008); IEC 60479; ASME A112.18.1/CSA B125.1.

**Prior art searched:**
1. "faucet patent capacitive sensing detect user's hands in water stream electrode coupled to water stream keep valve open". Used: US 8,944,105; US 8,376,313; US 8,561,626; US 2019/0264429.
2. "automatic faucet patent brief water pulse to verify hand presence electrical conductivity of water jet contact detection time of arrival". Used: US 5,730,165; US 4,788,998; US 10,009,025.
3. "faucet patent short test discharge of water on tentative detection, measure time from valve opening until water stream contacts hand or basin, impedance of water stream length". Used: US 5,566,702; WO 2011/133665; US 11,078,652. No direct hit.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/water-front-touchdown-timing-through-a-conductive-jet-for-reflectance-free-faucet-activation)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-water-front-touchdown-timing-through-a-conductive-jet-for-reflectance-free-faucet-activation)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-water-front-touchdown-timing-through-a-conductive-jet-for-reflectance-free-faucet-activation)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Water-Front-Touchdown-Timing-Through-a-Conductive-Jet-for-Reflectance-Free-Faucet-Activation.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Water-Front-Touchdown-Timing-Through-a-Conductive-Jet-for-Reflectance-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Water-Front-Touchdown-Timing-Through-a-Conductive-Jet-for-Reflectanc.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/bLZN6Ps4wtGDs0V0sOFNFOqEEWi2igGo7IBx8Ew_xnw)
- [View Implementation Guide on Arweave](https://arweave.net/U-Bm8dYCWN4yrx6weB3FmSXjbl_mYM8SNRvrx5Pewwk)

**Suggested Citation:**
> Unpatentable.org (2026). *Water-Front Touchdown Timing Through a Conductive Jet for Reflectance-Free Faucet Activation.* Defensive Publication Series.
> https://unpatentable.org/innovation/water-front-touchdown-timing-through-a-conductive-jet-for-reflectance-free-faucet-activation

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Sensor Fusion",
  "published": "2026-12-02",
  "arweave_main_tx": "bLZN6Ps4wtGDs0V0sOFNFOqEEWi2igGo7IBx8Ew_xnw",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "U-Bm8dYCWN4yrx6weB3FmSXjbl_mYM8SNRvrx5Pewwk",
  "value_unlocked": "$16B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
