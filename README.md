# Chapter 1: Mission Analysis and Feasibility Study
## Heavy-Lift Multirotor UAV Design Project

---

## 1. Mission Definition

### 1.1 Mission Objective

The aircraft under study is a heavy-lift multirotor unmanned aerial vehicle (UAV) intended to transport a payload of 10 kg over an operational range of 30 km, with a target endurance of approximately 2 hours while carrying the full payload. This mission profile is representative of applications such as medical/logistics resupply to remote sites, industrial inspection with sensor pods, agricultural spraying, or heavy-equipment delivery in areas without adequate road infrastructure.

The defining characteristic of this mission is that it simultaneously demands **high disk loading capability** (to lift 10 kg beyond the vehicle's own structural mass), **long duration** (2 hours), and **long range** (30 km one-way or round-trip, to be clarified as a design constraint). As will be shown in Section 5, these three requirements are in direct tension with one another given the specific energy of currently available battery chemistries, and this tension is the central engineering problem this report exists to characterize.

### 1.2 Typical Mission Profile

A representative mission consists of the following high-level sequence:

1. Pre-flight ground checks and payload attachment/loading.
2. Vertical takeoff to a safe transit altitude.
3. Climb to cruise altitude.
4. Horizontal cruise toward the mission/delivery site (up to 15 km if the 30 km figure is treated as a round-trip range, or up to 30 km if one-way).
5. Descent and payload-related operation (delivery, hover-and-drop, sensor operation, or spraying pass).
6. Return cruise to the launch/recovery point (if the mission is round-trip).
7. Descent, approach, and vertical landing.
8. Post-flight shutdown and battery/payload recovery.

### 1.3 Flight Phases

| Phase | Description |
|---|---|
| Ground/Pre-flight | Systems check, GPS lock, payload verification |
| Vertical Takeoff | Transition from ground to hover, then climb-out |
| Climb | Ascent to cruise altitude |
| Cruise (outbound) | Forward flight toward mission area |
| Payload Operation | Hover, descent, release/operate payload |
| Cruise (return) | Forward flight back to base (if round trip) |
| Descent/Approach | Controlled descent to landing zone |
| Landing | Vertical touchdown and motor shutdown |

### 1.4 Payload Purpose

The 10 kg payload is treated generically in this chapter as a mass to be transported; it may represent (depending on final application) a delivery parcel, a medical supply container, a survey/LIDAR sensor package, or an agricultural dispersal tank. Because the payload's exact form factor affects aerodynamic drag, structural attachment, and center-of-gravity (CG) placement, the report treats the payload as a fixed point mass of 10 kg positioned at the vehicle CG for the purposes of this mission-level analysis; a more detailed treatment is deferred to later structural and stability chapters.

### 1.5 Expected Operating Conditions

**Assumption A1:** The UAV is assumed to operate at low-to-moderate altitude (sea level to approximately 1,500 m mean sea level, i.e., density altitude effects are modest), in ambient temperatures between 0°C and 40°C, and in wind conditions up to a sustained 8 m/s (~Beaufort scale 4–5) with gusts to 12 m/s.

*Justification:* These bounds are consistent with typical commercial/industrial heavy-lift multirotor operating envelopes (e.g., DJI Agras and Freefly Alta series operational specifications) and represent conditions under which rotorcraft of this class are routinely certified to fly. They are reasonable defaults in the absence of a specified operating region.

*Effect on design:* Higher density altitude would reduce propulsion efficiency and require derating of payload or endurance; higher wind requirements would increase required control authority and structural margins. These are flagged as sensitivity parameters to be revisited once a specific operating region is defined.

### 1.6 Environmental Assumptions

**Assumption A2:** Standard atmospheric density ρ = 1.225 kg/m³ (sea-level, ISA conditions) is used for all first-order performance calculations in this chapter.

*Justification:* This is the standard reference condition used in rotorcraft momentum theory and allows performance figures to be compared against published literature and manufacturer datasheets, which are almost universally quoted at sea-level ISA conditions.

*Effect on design:* Actual performance at elevation or in hot conditions will be lower than the sea-level figures calculated here; a density-altitude correction factor should be applied in later detailed-design chapters once a specific deployment altitude is defined.

### 1.7 Mission Profile Diagram Description

A mission profile diagram for this aircraft would be drawn as an altitude-vs-time (or altitude-vs-range) plot with the following features:

- A near-vertical rise from ground level (0 m) to cruise altitude (assumed 50–120 m AGL for a low-altitude logistics mission) during the takeoff/climb segment, lasting on the order of tens of seconds.
- A horizontal plateau at cruise altitude extending across the outbound cruise distance, representing the majority of the mission's ground track.
- A short dip or plateau-at-lower-altitude at the mission midpoint representing payload operation (hover descent to near-ground level, payload release, and climb back to cruise altitude).
- A mirrored horizontal plateau for the return cruise leg (if round-trip).
- A descending ramp back to ground level for approach and landing.

Overlaid on this altitude-time trace, a second curve would show instantaneous power draw, which spikes sharply during takeoff/climb and payload-hover phases (high induced power at low or zero forward speed) and drops to a lower, comparatively flat value during cruise (where translational lift reduces induced power despite added parasitic drag power).

---

## 2. Requirement Analysis

| Mission Requirement | Engineering Implication | Design Challenge |
|---|---|---|
| 10 kg payload | Total thrust must exceed (empty weight + 10 kg + battery weight) × g with adequate hover margin (typically 1.5–2.0× hover thrust for control authority) | Payload mass is a large fraction of a small heavy-lift UAV's gross weight, directly competing with battery mass for the AUW budget |
| 30 km range | Requires either high cruise efficiency (L/D-equivalent for a multirotor, i.e., minimizing power per unit forward speed) or a large energy reserve, or both | Multirotors lack a wing and thus have comparatively poor cruise efficiency versus fixed-wing or hybrid VTOL platforms; range is fundamentally energy-limited |
| ~2 hour endurance at full payload | Requires very high battery specific energy (Wh/kg) relative to AUW, or a very efficient propulsion system, or both | As shown quantitatively in Section 5, this endurance target is difficult to reconcile with the payload requirement using current battery technology |
| 40 inch max propeller diameter | Limits achievable disk area, and therefore limits achievable disk loading reduction; disk loading directly drives induced power per unit thrust | A hard geometric ceiling on propeller size forces the design toward more rotors (higher rotor count) rather than larger rotors, to keep disk loading (and thus hover power) within reasonable bounds |
| Configuration selection (quad/hex/octo) | More rotors increase total disk area (lowering disk loading and hover power per unit thrust) and add redundancy, at the cost of additional structural weight, wiring, and mechanical/electrical complexity | Balancing efficiency, redundancy, and weight in the rotor-count decision (addressed formally in Section 6) |

Each requirement is discussed individually below.

**10 kg payload.** For a multirotor, payload capacity as a fraction of gross weight typically ranges from roughly 20% to 40% for well-optimized heavy-lift designs (e.g., DJI Agras T-series and Freefly Alta-class aircraft). This implies a probable gross takeoff weight in the region of 25–50 kg, which in turn dictates propulsion sizing and directly informs the feasibility discussion in Section 5.

**30 km range.** Multirotor UAVs are inherently less range-efficient than fixed-wing aircraft because all of their lift is generated by rotor-induced downwash (momentum drag) rather than a wing's aerodynamic lift-to-drag ratio. A 30 km mission leg is achievable for lightweight multirotors but becomes energy-expensive once combined with a 10 kg payload, because cruise power does not fall dramatically below hover power the way it does for fixed-wing aircraft.

**2 hour endurance.** This is the most demanding individual requirement in the requirement set and is examined quantitatively in Section 5. Preliminarily, current commercial heavy-lift multirotors carrying comparable payloads (8–12 kg) typically achieve endurance in the range of 15–35 minutes, not 2 hours — a factor of roughly 3.5–8× short of the stated target.

**40 inch propeller limit.** A 40-inch (1.016 m) propeller diameter is large for a multirotor (comparable to the largest propellers used on heavy-lift agricultural drones such as the DJI Agras series) but still finite. This constrains the maximum achievable total disk area for a given rotor count, and therefore places a floor on achievable disk loading and hover power, independent of how much battery mass is added.

**Configuration selection.** The choice between quad, hex, and octo configurations trades off total disk area (efficiency), redundancy (safety), and structural/wiring weight (efficiency penalty). This is treated formally as a trade study in Section 6.

---

## 3. Engineering Constraints

**Weight.** Every kilogram added to the airframe, battery, or avionics subtracts directly from either payload capacity or endurance, since total thrust-to-weight ratio must be preserved. Weight growth is compounding: a heavier airframe requires a larger battery to maintain endurance, which is itself heavier, which requires more thrust, which requires larger motors — a classic aircraft "weight spiral."

**Power.** Continuous power output must be sized for the worst-case flight phase (typically takeoff/climb or payload-hover with full payload and margin for wind gusts), while the battery must also sustain this power draw without excessive voltage sag or thermal derating.

**Battery technology.** Currently available lithium-polymer (LiPo) and lithium-ion (Li-ion) cells offer pack-level specific energy in the range of roughly 150–250 Wh/kg (LiPo optimized for high discharge rate trends toward the lower end; Li-ion cells optimized for energy density trend toward the higher end but support lower continuous discharge rates, C-ratings, which is a poor fit for the high instantaneous power demand of multirotor hover). This is the single most limiting constraint on the mission as specified and is discussed quantitatively in Section 5.

**Motor efficiency.** Brushless DC (BLDC) outrunner motors used in heavy-lift UAVs typically achieve 80–90% electrical-to-mechanical conversion efficiency at their design operating point, with efficiency falling off away from that point. Motor and ESC losses (~10–20% combined) must be included in all power-to-battery-drain calculations.

**Propeller limitations.** The 40-inch diameter ceiling limits total disk area achievable at a given rotor count, directly setting a floor on induced power per unit thrust via momentum theory (Section 5). Propeller efficiency (Figure of Merit) also degrades at very high disk loading or in ground effect transition, and structural/aeroelastic limits on tip speed constrain maximum rotational speed for large-diameter props.

**Structural limitations.** Carbon-fiber composite frame members must react thrust, torque, and vibration loads while remaining light. Arm length is coupled to propeller diameter (arms must be long enough to give adequate inter-rotor clearance for a 40-inch propeller), which increases bending moments and frame mass.

**Wind.** Sustained crosswinds increase power demand (additional control authority required to maintain position/track) and reduce effective range/endurance margins; per Assumption A1, an 8 m/s sustained / 12 m/s gust design point is used.

**Safety.** Redundancy (discussed in Section 6), geofencing, return-to-home logic, and parachute or controlled-descent-on-failure systems are standard risk-mitigation features for heavy-lift UAVs carrying payloads over populated or unknown terrain.

**Regulatory considerations.** Depending on jurisdiction, a UAV in this weight class (likely 25 kg+ gross weight) will fall outside "small UAV" recreational categories and into commercial/specific-category operation requiring type certification, remote pilot licensing, beyond-visual-line-of-sight (BVLOS) waivers for a 30 km range mission, and possibly airworthiness approval (e.g., under FAA Part 107/Part 135 in the U.S., or EASA Specific Category "SORA" risk assessment in the EU).

**Transportation.** A vehicle with 40-inch propellers and multiple arms will likely require a foldable or modular arm design for ground transport, adding mechanical complexity (hinges, locking mechanisms) that must be weighed against a fixed-frame design's simplicity and rigidity.

**Cost.** Larger battery packs, high-KV heavy-lift motors, and redundant flight-control hardware scale cost roughly with vehicle capability; cost constraints may ultimately force a compromise between endurance, payload, and redundancy.

**Maintenance.** More rotors (hexacopter/octocopter) increase the number of motors, ESCs, and propellers requiring periodic inspection and replacement, increasing maintenance burden relative to a quadcopter, but this must be weighed against the reliability benefits discussed in Section 6.

**Manufacturing.** Custom carbon-fiber frame components and CNC-machined motor mounts typical of heavy-lift UAVs require more specialized manufacturing processes than small consumer drones, affecting lead time and unit cost.

**Reliability.** Component-level reliability (motor MTBF, ESC thermal reliability, battery cycle life) compounds across the number of critical propulsion units; this is a central input to the redundancy analysis in Section 6.

---

## 4. Mission Profile

The complete flight sequence, with approximate mission-time allocation for a nominal 2-hour target mission (noting that Section 5 will show this 2-hour figure is likely not achievable as stated), is estimated as follows:

| Flight Phase | Description | Approx. % of Mission Time (of stated 2 hr target) |
|---|---|---|
| Takeoff | Vertical ascent from ground to safe transit height | 1–2% |
| Climb | Ascent to cruise altitude | 2–3% |
| Cruise (outbound) | Forward flight to mission site | ~35–40% |
| Payload Operation | Hover/descent/release or sensor operation at site | 10–15% |
| Cruise (return) | Forward flight back to base | ~35–40% |
| Descent/Approach | Controlled descent toward landing zone | 2–3% |
| Landing | Final touchdown and shutdown | 1–2% |
| Reserve Margin | Held in reserve for wind, diversion, contingency | ~10% (regulatory best practice, e.g., analogous to manned-aircraft VFR reserve requirements) |

*Note:* If the 30 km range figure is interpreted as one-way rather than round-trip, the cruise phases above would combine into a single outbound leg comprising roughly 75–80% of mission time, with no return cruise unless a second sortie or recovery flight is planned.

**Assumption A3:** Cruise phases are assumed to dominate mission time because they represent horizontal transit at a design cruise speed. If cruise speed is taken to be nominally 15 m/s (54 km/h) — a reasonable cruise speed for a stable, payload-carrying heavy-lift multirotor — then a 30 km round trip (15 km each way) requires approximately 2×(15,000 m / 15 m/s) = 2,000 s ≈ 33 minutes of cruise flight alone, before accounting for climb, payload operation, and reserve. This is a modest fraction of a 2-hour (120-minute) mission and confirms that endurance, not range, is the binding constraint (elaborated in Section 5).

*Effect on design:* Because cruise-phase time is a relatively small share of the stated 2-hour endurance target, most of the required energy budget is driven by the endurance target itself (i.e., the vehicle must be capable of remaining airborne for 2 hours, regardless of how that time is allocated between hover and cruise), reinforcing that battery energy capacity — not aerodynamic cruise efficiency — is the dominant feasibility driver.

---

## 5. Initial Feasibility Assessment

This section evaluates, using first-principles rotorcraft momentum theory and published battery/propulsion technology figures, whether the stated mission (10 kg payload, 30 km range, ~2 hour endurance, 40-inch max propeller) is achievable. No specific hardware is selected; only representative, literature-supported performance figures are used.

### 5.1 Disk Loading and Induced Hover Power

For a rotor (or set of rotors) in hover, momentum theory gives the ideal induced power as:

**P_ideal = T^1.5 / √(2ρA)**

where T is total thrust (N), ρ is air density (kg/m³), and A is total rotor disk area (m²).

**Assumption A4 (first-iteration gross weight estimate):** For this feasibility-level calculation only, a first-pass estimate of gross takeoff weight (GTOW) of 35 kg is used, based on the typical payload fraction (20–40% of GTOW) discussed in Section 2 for a 10 kg payload. This is explicitly a rough starting point for feasibility screening, not a design output — Section 7 explains the proper iterative weight-estimation method to be used in later chapters.

With an octocopter configuration (8 rotors, chosen here only to give the propulsion system its best chance of feasibility, per the trade study conclusions of Section 6) using the maximum allowed 40-inch (1.016 m diameter, 0.508 m radius) propellers:

- Disk area per rotor: A₁ = πr² = π(0.508)² = 0.811 m²
- Total disk area (8 rotors): A = 8 × 0.811 = 6.49 m²
- Total thrust required for hover: T = GTOW × g = 35 kg × 9.81 m/s² = 343.4 N
- Disk loading: DL = T/A = 343.4 / 6.49 ≈ 52.9 N/m² (≈ 5.4 kgf/m²)

This disk loading is broadly consistent with published disk-loading figures for commercial heavy-lift agricultural/industrial multirotors, which typically fall in the 3–8 kgf/m² range, so the 40-inch propeller ceiling is not, by itself, an obviously disqualifying constraint.

Ideal induced hover power:

- P_ideal = T^1.5 / √(2ρA) = (343.4)^1.5 / √(2 × 1.225 × 6.49)
- (343.4)^1.5 ≈ 6,364
- √(15.90) ≈ 3.99
- P_ideal ≈ 6,364 / 3.99 ≈ **1,595 W**

### 5.2 Correction for Real-World Efficiency Losses

Ideal momentum-theory power must be corrected upward for real rotor aerodynamic losses (Figure of Merit, FM) and electrical/mechanical drivetrain losses.

**Assumption A5:** A Figure of Merit of FM = 0.70 is used, representative of a well-designed but not exotic heavy-lift propeller/rotor system (literature values for efficient multirotor propellers typically fall between 0.65 and 0.75).

- Actual aerodynamic hover power: P_aero = P_ideal / FM = 1,595 / 0.70 ≈ 2,279 W

**Assumption A6:** A combined motor + ESC electrical efficiency of 85% is used, consistent with typical BLDC outrunner motor and ESC efficiency figures at their design operating point.

- Electrical (battery) hover power: P_elec = P_aero / 0.85 ≈ **2,681 W**

### 5.3 Energy Required for 2-Hour Endurance

**Assumption A7:** Because cruise power for a multirotor does not fall dramatically below hover power (unlike a fixed-wing aircraft, a multirotor gains only a modest aerodynamic benefit from forward flight via reduced induced power, partially offset by added parasitic drag), hover power is used as a representative average power draw across the full mission for this first-order feasibility screening. This is a conservative-but-reasonable simplification for a feasibility check; a more detailed cruise-power polar will be developed in the performance chapter.

- Required energy for 2 hours at 2,681 W: E = 2,681 W × 2 h ≈ **5,362 Wh**

### 5.4 Required Battery Mass

**Assumption A8:** A pack-level specific energy of 180 Wh/kg is used, representing a realistic, currently available high-performance LiPo/Li-ion pack suited to high-discharge-rate multirotor applications (published cell-level specific energies of 250–300+ Wh/kg exist, but pack-level figures after accounting for high-C-rate cell chemistry, protection circuitry, connectors, and casing are meaningfully lower, particularly for cells capable of sustaining the multi-kW continuous discharge this mission demands).

- Required battery mass: m_batt = E / specific energy = 5,362 Wh / 180 Wh/kg ≈ **29.8 kg**

### 5.5 Feasibility Verdict

This 29.8 kg battery mass alone already approaches — and under more conservative FM or efficiency assumptions would exceed — the entire 35 kg first-pass GTOW assumed in Section 5.1, leaving little or no mass budget for the airframe, motors, ESCs, avionics, landing gear, wiring, and the 10 kg payload itself. This is a clear symptom of the classic multirotor "weight spiral": increasing battery mass to meet the endurance target increases GTOW, which increases required thrust and hover power, which increases the required battery mass further, in a diverging (non-converging) iteration for this requirement set.

**Cross-check against commercial heavy-lift UAVs:** Published specifications for commercial heavy-lift multirotors provide an external sanity check:

- DJI Agras-class agricultural spray drones carrying 8–10 kg payloads typically report flight times on the order of **10–20 minutes** per battery cycle.
- Freefly Alta-class heavy-lift cinema/industrial multirotors carrying comparable payloads report typical endurance in the **15–25 minute** range.

These figures are lower than even a conservative reading of this report's own calculation would suggest is achievable, primarily because commercial designs are optimized for a balanced GTOW rather than an unconstrained battery mass, and because real-world FM and efficiency figures are often somewhat lower than the values assumed above.

**Conclusion: The stated mission — 10 kg payload with approximately 2-hour endurance — is assessed as NOT FEASIBLE with current (2024–2025) lithium battery technology for a conventional battery-electric multirotor.** A more realistic achievable endurance at the full 10 kg payload, given a well-optimized design, is estimated to fall in the range of roughly **20–35 minutes**, consistent with the commercial cross-check above — a factor of roughly 3.5–6× below the stated 2-hour target.

The 30 km range requirement, by contrast, is independently achievable within a 20–35 minute endurance budget (Section 4, Assumption A3 shows a 30 km round trip requires only ~33 minutes of cruise time at 15 m/s), and is therefore **not** the binding constraint; endurance at full payload is the binding constraint.

This finding should be treated as a first-order screening result, not a final design conclusion; it is intended to inform trade-offs (Section 11) rather than end the design study.

---

## 6. Configuration Trade Study

| Criterion | Quadcopter (4 rotors) | Hexacopter (6 rotors) | Octocopter (8 rotors) |
|---|---|---|---|
| Redundancy / motor-out survivability | None — loss of any one motor typically results in loss of control | Partial — can maintain limited controlled flight/descent on loss of one motor | Best — can typically maintain stable, controlled flight on loss of one, and in coaxial-8 configurations sometimes two, motors |
| Propulsion efficiency (disk loading for given AUW) | Lowest total disk area at the 40" propeller limit → highest disk loading → highest induced power per unit thrust | Intermediate | Highest total disk area at the 40" limit → lowest disk loading → lowest induced power per unit thrust |
| Payload capability (for fixed motor/prop set) | Lowest, due to lowest total thrust for a given motor size | Intermediate | Highest, due to greatest total thrust available |
| Control authority | Adequate but least margin; single-axis torque control shared across only 4 points | Improved margin over quad | Best control margin and finest torque resolution |
| Motor failure tolerance | Fails catastrophically on single motor loss | Survivable in most single-failure cases with reduced control authority | Best survivability, often including graceful degradation |
| Cost | Lowest (fewest motors/ESCs/propellers) | Intermediate | Highest (most motors/ESCs/propellers, most wiring) |
| Complexity | Lowest | Intermediate | Highest (more complex power distribution, more ESC channels, greater wiring mass) |
| Structural weight | Lowest | Intermediate | Highest (more arms and/or coaxial mounts) |
| Maintenance burden | Lowest (fewest components to inspect/replace) | Intermediate | Highest (most components) |
| Reliability (system-level, accounting for redundancy) | Lowest — a single motor/ESC failure is typically catastrophic | Improved | Highest — redundancy meaningfully improves system-level mission-completion probability despite more individual failure points |

### 6.1 Discussion

Given the mission's combination of a comparatively heavy payload (10 kg), a hard propeller diameter ceiling (40 in), and an operating profile that may include flight over infrastructure, personnel, or terrain not fully controlled by the operator (implied by the 30 km range), both **propulsion efficiency** and **redundancy/safety** are weighted heavily in this trade study, more so than raw cost or mechanical simplicity.

- The quadcopter configuration is disadvantaged twice over for this mission: it has the least favorable disk loading at the 40-inch propeller ceiling (directly worsening the already challenging endurance feasibility shown in Section 5) and it offers no redundancy, which is a significant liability for a heavy payload-carrying vehicle operating over a 30 km range where a controlled-descent-on-failure capability is highly desirable.
- The octocopter offers the best propulsion efficiency (lowest disk loading, and thus the lowest hover power per unit thrust — directly helping the endurance shortfall identified in Section 5) and the best redundancy, at the cost of the highest structural weight, cost, and system complexity.
- The hexacopter is a reasonable compromise but does not resolve the core feasibility problem identified in Section 5 as well as the octocopter does, since its disk loading is intermediate rather than minimized.

### 6.2 Conclusion

**The octocopter configuration is recommended for this mission.** Its superior total disk area at the fixed 40-inch propeller diameter directly reduces induced hover power (Section 5.1), which — given that endurance at full payload is the binding feasibility constraint identified in Section 5 — provides the greatest available lever (short of a battery-chemistry change) to close the gap between the required and achievable endurance. Its redundancy characteristics are also the most appropriate given the payload-carrying, extended-range nature of the mission. The associated cost, weight, and complexity penalties are judged to be justified by these gains, though they should be revisited once a detailed weight and cost budget is developed (Chapters 2–4).

---

## 7. Initial Weight Estimation Methodology

This section describes the *method* by which gross takeoff weight (GTOW) will be estimated in subsequent chapters; it does not assign final component weights (the value of 35 kg used in Section 5 was explicitly a first-pass screening estimate only, not a design output).

### 7.1 Weight Breakdown Categories

GTOW for a heavy-lift multirotor is conventionally decomposed as:

**GTOW = W_payload + W_frame + W_battery + W_motors + W_ESCs + W_landing_gear + W_avionics + W_wiring + W_fasteners + W_margin**

- **Payload (W_payload):** Fixed by mission requirement — 10 kg in this project.
- **Frame (W_frame):** Structural mass (arms, central plate, motor mounts), driven by required arm length (set by propeller diameter and inter-rotor clearance) and load-bearing requirements.
- **Battery (W_battery):** Sized to meet the endurance/energy requirement, as calculated in Section 5 — typically the single largest weight category for a heavy-lift electric multirotor, and the primary lever available to trade endurance against payload.
- **Motors (W_motors):** Sized to provide sufficient thrust-to-weight margin (typically 1.5–2.0×) at the design GTOW; motor mass scales roughly with motor torque/power rating.
- **ESCs (W_ESCs):** Sized to the motor current draw; typically a small fraction of total weight but non-negligible at the multi-kW power levels implied by Section 5.
- **Landing gear (W_landing_gear):** Sized for the loaded weight at touchdown, including any additional structural provision for payload attachment/release mechanisms.
- **Avionics (W_avionics):** Flight controller, GPS/GNSS, telemetry radio, companion computer (if any), sensors.
- **Wiring (W_wiring):** Power distribution cabling, sized for current-carrying capacity at the power levels calculated in Section 5; often underestimated in early design iterations.
- **Fasteners (W_fasteners):** Screws, standoffs, connectors — individually small but collectively non-negligible on a vehicle with 8 motor arms.
- **Margin (W_margin):** A design contingency margin (industry practice typically applies 5–10% of GTOW) to absorb weight growth during detailed design, consistent with standard aerospace weight-estimation practice.

### 7.2 Iterative Weight Estimation Process

Because battery mass depends on required energy (which depends on GTOW, per Section 5's demonstration of the weight spiral), and GTOW depends on battery mass, weight estimation for this class of vehicle is inherently **iterative**:

1. **Initial guess:** Assume a first-pass GTOW (as was done in Section 5, using a typical payload-fraction heuristic).
2. **Compute required hover/cruise power** at that GTOW using momentum theory (Section 5.1–5.2).
3. **Compute required battery energy and mass** for the target endurance at that power level (Section 5.3–5.4).
4. **Sum all weight categories** (frame, motors, ESCs, etc., typically estimated from historical component-mass-vs-thrust or component-mass-vs-power correlations drawn from manufacturer datasheets) to obtain a new GTOW estimate.
5. **Compare** the new GTOW to the previous iteration's assumed GTOW.
6. **Repeat** steps 2–5, updating the assumed GTOW each time, until the estimate converges (i.e., changes by less than some small tolerance, e.g., 1–2%, between iterations) — or, as Section 5 demonstrated, until it becomes clear the iteration **diverges**, which is itself a valid and important feasibility finding.

This iterative method will be applied formally, with a full component-by-component weight budget, in the detailed weight and sizing chapter that follows this mission analysis chapter.

---

## 8. Initial Power Requirement Discussion

### 8.1 Hover Power

As derived in Section 5, hover power is governed by momentum theory (P_ideal = T^1.5/√(2ρA)), corrected for rotor Figure of Merit and drivetrain efficiency. Hover power is the dominant power state for a multirotor and, per Assumption A7, is used as a conservative proxy for average mission power in this chapter's feasibility screening.

### 8.2 Cruise Power

Cruise power for a multirotor is influenced by two competing effects as forward speed increases: (1) induced power decreases somewhat due to increased mass flow through the rotor disk in forward flight (a benefit multirotors share qualitatively with helicopters, though to a lesser degree than fixed-wing aircraft gain from wing lift), and (2) parasitic (drag) power increases with the cube of forward speed as airframe and payload drag grow. At the moderate cruise speeds typical of heavy-lift multirotors (10–20 m/s), these effects are of comparable order, meaning cruise power for a multirotor is typically only modestly below hover power (often 70–90% of hover power), unlike a fixed-wing aircraft where cruise power can be a small fraction of the power needed to hover a comparable weight.

### 8.3 Reserve Power

**Assumption A9:** A power reserve margin (analogous to the mission-time reserve margin in Section 4) of approximately 10–15% above the computed average mission power is recommended to accommodate wind gusts (per Assumption A1), payload swing dynamics, and unplanned maneuvering, consistent with standard aviation reserve-margin practice.

### 8.4 Peak Power

Peak (instantaneous maximum) power draw occurs during aggressive climb-out, gust rejection, or emergency maneuvering, and can transiently exceed steady hover power by 30–50% or more. Motor, ESC, and battery discharge-rate (C-rating) specifications must all be sized to this peak figure, not merely the average/hover figure, to avoid thermal damage or voltage sag under transient loads.

### 8.5 Power Losses

Total system losses between battery chemical energy and useful aerodynamic thrust power include: battery internal resistance losses (voltage sag under load), ESC switching losses, motor copper (I²R) and iron (eddy current/hysteresis) losses, and wiring resistive losses. Section 5's combined 85% electrical efficiency figure (Assumption A6) aggregates the ESC and motor losses; wiring losses are typically small (1–3%) if wire gauge is properly sized to current, but must be verified once actual current levels are known from a converged weight/power iteration.

### 8.6 Link to Battery Sizing

These power figures — hover power, cruise power, reserve, and peak — collectively determine two independent battery sizing requirements that must both be satisfied: (1) **energy capacity** (Wh), sized to the time-integrated average power over the full mission duration (Section 5.3), and (2) **discharge rate capability** (C-rating, and thus peak current capability), sized to the peak power requirement (Section 8.4). A battery adequate in energy capacity but inadequate in discharge-rate capability will suffer voltage sag and potential damage during high-power phases even if its total Wh capacity is nominally sufficient — this is a key sizing constraint to be carried into the propulsion and battery selection chapter.

---

## 9. Technology Survey

| Technology | Current State (2023–2025) | Suitability for This Mission |
|---|---|---|
| **Brushless DC (BLDC) motors** | Outrunner BLDC motors from manufacturers such as T-Motor and KDE Direct offer continuous power ratings from hundreds of watts to several kilowatts per motor, with peak efficiencies of 85–92% at their design operating point | Well suited; heavy-lift-class motors (e.g., T-Motor U-series/P-series) are specifically designed for the multi-kW-per-motor power levels implied by Section 5's calculations |
| **Electronic Speed Controllers (ESCs)** | Modern high-current ESCs (e.g., T-Motor FLAME series, or similar 60–100+ A continuous rated units) support the current levels required by heavy-lift motors, with efficiencies typically 92–97% at the ESC level alone | Suitable, provided current rating is chosen with margin above the peak power draw identified in Section 8.4 |
| **Carbon fiber composite frames** | Woven and pultruded carbon-fiber tube/plate construction is standard for heavy-lift multirotor frames, offering high stiffness-to-weight ratio suited to reacting the bending and torsional loads from long, 40-inch-propeller-compatible arms | Well suited; no unusual technology gap here relative to the stated requirements |
| **Li-ion batteries (energy-optimized)** | High-energy-density cylindrical Li-ion cells (e.g., 21700/4680 format) offer cell-level specific energy up to roughly 250–300 Wh/kg, but generally support lower continuous discharge rates (lower C-ratings) than LiPo | Attractive for the endurance requirement in principle, but discharge-rate limitations may not comfortably meet the peak power draw identified in Section 8.4 without derating or using large parallel cell counts, which adds mass and offsets the energy-density benefit |
| **LiPo batteries (power-optimized)** | High-discharge-rate LiPo packs support the peak current draw needed for multirotor hover comfortably, but at lower specific energy (typically 150–200 Wh/kg pack-level) | Well suited to the power requirement but is the primary factor limiting achievable endurance, as shown in Section 5 |
| **High-efficiency propellers** | Carbon-fiber or advanced-composite propellers with optimized airfoil sections are commercially available up to and beyond the 40-inch diameter used in this study, with published Figure-of-Merit performance in the 0.65–0.75 range used in Assumption A5 | Suitable; the 40-inch diameter ceiling is within the range of commercially available heavy-lift propellers |
| **Flight controllers** | Open-source (ArduPilot, PX4) and proprietary (CubePilot Cube Orange/Orange+) flight controllers both support multirotor configurations up to and beyond octocopter, with mature failsafe, redundancy, and motor-out handling logic | Well suited; ArduPilot's Copter firmware and PX4's multicopter stack both natively support octocopter mixing and motor-failure detection relevant to the redundancy goals of Section 6 |
| **Telemetry** | Long-range telemetry radios (900 MHz/2.4 GHz, or cellular/4G-LTE-based systems for BVLOS) are commercially mature and support the link-range implied by a 30 km mission | Suitable, though a 30 km range mission will likely require either high-power telemetry radios with appropriate regulatory licensing or a cellular/LTE-based command-and-control link, which should be evaluated against the regulatory considerations noted in Section 3 |
| **Navigation systems** | RTK-corrected GNSS receivers are widely available and provide centimeter-level positioning suitable for precision payload delivery/operation | Suitable; RTK GNSS is standard practice on comparable commercial heavy-lift platforms |

**Overall technology survey conclusion:** With the singular and significant exception of battery specific energy (Section 5), all other subsystem technologies surveyed are mature and well matched to this mission's requirements. This reinforces the Section 5 finding that battery technology, not motor, ESC, propeller, frame, or avionics technology, is the binding constraint on mission feasibility as currently specified.

---

## 10. Technical Risks

| Risk | Discussion | Mitigation Strategy |
|---|---|---|
| **Battery weight** | As shown in Section 5, meeting the stated endurance target may require battery mass approaching or exceeding the total mass budget, risking an infeasible or non-converging design iteration | Treat endurance as a negotiable requirement (Section 11) rather than forcing convergence via unrealistic assumptions; consider hybrid-electric propulsion as an alternative architecture in a future trade study |
| **Insufficient endurance** | Directly demonstrated in Section 5; the most significant risk identified in this chapter | Revise endurance target downward to the 20–35 minute realistic range, or accept reduced payload, or pursue hybrid propulsion |
| **Motor overheating** | Sustained high-power hover operation (Section 5) can drive motor winding temperatures beyond rated limits, particularly in high ambient temperature per Assumption A1 | Select motors with margin above the calculated continuous power draw; incorporate thermal modeling and, if needed, passive/active cooling provisions in later design chapters |
| **Frame vibration** | Multiple large-diameter (40 in) propellers operating near their structural/aeroelastic limits can excite frame resonances, degrading flight-controller sensor data quality (particularly IMU) | Vibration-isolate the flight controller; perform modal analysis of the frame in the structural design chapter to avoid resonance with propeller-pass frequencies |
| **ESC overheating** | High continuous current draw (Section 8) at elevated ambient temperature risks ESC thermal shutdown or damage | Select ESCs with current rating margin above peak draw; ensure adequate airflow/heat-sinking in frame design |
| **Wind sensitivity** | Per Assumption A1, sustained 8 m/s winds with 12 m/s gusts increase power draw and reduce effective endurance/range margins beyond the nominal calculations in Section 5 | Include the reserve power/energy margins specified in Sections 4 and 8; validate control authority margins for the hexacopter/octocopter configuration under gust loading in the flight dynamics chapter |
| **Payload stability / CG shift** | A 10 kg payload represents a large fraction of GTOW; if not rigidly and centrally mounted, payload movement (e.g., liquid payload sloshing, or a swinging suspended load) can destabilize the CG and degrade controllability | Constrain payload mounting design to keep CG within a tight envelope near the vehicle's geometric center; evaluate gimbal-damped or rigid-mount attachment in the structural chapter |
| **CG shift (general)** | Asymmetric battery placement, motor/ESC layout, or uneven wiring runs can shift CG away from the geometric center, degrading control authority symmetry | Enforce symmetric component layout in detailed design; verify CG location analytically and, later, experimentally |
| **Communication failure** | At a 30 km range, telemetry/command link margin may be marginal, particularly with terrain obstruction or RF interference, risking loss-of-link during BVLOS operation | Implement autonomous return-to-home/loiter failsafe behavior (standard in ArduPilot/PX4, per Section 9) triggered on loss-of-link; consider redundant communication links (e.g., primary RF telemetry plus secondary cellular/LTE link) for BVLOS-range missions |
| **Structural fatigue** | Repeated high-vibration, high-load flight cycles over the vehicle's service life can lead to fatigue cracking in carbon-fiber joints, motor mounts, or metallic fasteners | Apply appropriate fatigue safety factors in structural design (deferred to the structural chapter); implement scheduled inspection intervals in the maintenance program |

---

## 11. Feasibility Conclusion

This chapter's analysis indicates that **not all stated project requirements can realistically be achieved simultaneously with current, commercially available battery-electric multirotor technology.**

Specifically:

- The **payload requirement (10 kg)** is independently achievable and is consistent with published performance of existing commercial heavy-lift multirotors.
- The **range requirement (30 km)** is independently achievable and, per Section 4's Assumption A3, consumes only a modest fraction (well under an hour) of flight time at reasonable cruise speeds — it is not the binding constraint.
- The **40-inch propeller diameter constraint** does not by itself prevent a feasible design; Section 6 shows an octocopter configuration can achieve disk loading figures consistent with existing commercial heavy-lift practice within this diameter limit.
- The **~2-hour endurance requirement, in combination with the 10 kg payload**, is the requirement identified as most difficult to achieve, and, per Section 5's first-order momentum-theory analysis (cross-checked against commercial heavy-lift UAV specifications), is assessed as **not feasible** with current lithium battery specific-energy figures. A realistically achievable endurance at full payload, for a well-optimized octocopter design at the 40-inch propeller limit, is estimated at approximately **20–35 minutes** — roughly one-quarter to one-third of the stated 2-hour target.

### 11.1 Most Difficult Requirement

The endurance requirement, specifically as it interacts with the payload requirement, is identified as the most difficult to achieve. This is a direct consequence of the specific energy of currently available lithium battery chemistries (Section 5.4, Assumption A8) relative to the power demanded by hovering and cruising a 10 kg-payload-class multirotor (Section 5.1–5.2), and is corroborated by the endurance figures reported for existing commercial heavy-lift multirotors of comparable payload class (Section 5.5).

### 11.2 Possible Compromises

The following compromises, individually or in combination, would move the mission from "not feasible" toward "feasible" or "marginally feasible":

1. **Reduce the endurance requirement** to approximately 20–35 minutes at full 10 kg payload, aligning the requirement with what is achievable using current battery-electric technology and consistent with existing commercial heavy-lift UAV practice.
2. **Reduce the payload requirement** at fixed endurance — e.g., a 2-hour endurance target is more plausible at a substantially reduced payload (a payload on the order of 1–2 kg, consistent with long-endurance survey/mapping multirotors), though this would depart significantly from the stated 10 kg requirement.
3. **Adopt a hybrid-electric propulsion architecture** (small internal-combustion or turbine generator charging a smaller buffer battery) in place of a pure battery-electric system; hybrid heavy-lift multirotors have demonstrated substantially extended endurance (in some published cases, multiples of pure-electric endurance) at the cost of added mechanical complexity, noise, maintenance burden, and potentially regulatory complications — this should be evaluated as an alternative architecture in a subsequent trade study if the 2-hour requirement is treated as fixed.
4. **Transition to a hybrid VTOL (fixed-wing-plus-rotor) configuration** rather than a pure multirotor, which would gain fixed-wing cruise efficiency for the range/endurance portions of the mission while retaining vertical takeoff/landing capability — this represents a more fundamental architecture change than is in scope for the multirotor-focused study requested, but is noted here as a technically credible alternative if the 2-hour/10 kg combination is treated as a hard requirement.
5. **Accept a reduced reserve margin or split the mission into multiple shorter sorties with battery swaps**, which would satisfy the total mission "coverage" intent without requiring a single continuous 2-hour flight — this may be operationally viable depending on the underlying mission intent (e.g., an inspection or delivery mission may tolerate a battery-swap stop, whereas a continuous-coverage surveillance mission would not).

**Recommendation:** Given the scope of this report (a battery-electric multirotor design), it is recommended that subsequent chapters proceed on the basis of Compromise #1 (endurance target revised to approximately 20–35 minutes at full payload) as the primary design point, while explicitly flagging Compromise #3 (hybrid-electric propulsion) as a recommended area of further study if the original 2-hour requirement must be preserved for programmatic reasons.

---

## 12. References

1. Leishman, J. G. (2006). *Principles of Helicopter Aerodynamics* (2nd ed.). Cambridge University Press. [Momentum theory, disk loading, and Figure of Merit formulation used in Section 5]
2. Bershadsky, D., Haviland, S., & Johnson, E. N. (2016). "Electric Multirotor UAV Propulsion System Sizing for Performance Prediction and Design Optimization." *AIAA SciTech Forum*, AIAA 2016-0581. https://doi.org/10.2514/6.2016-0581
3. Gatti, M., Giulietti, F., & Turci, M. (2015). "Maximum Endurance for Battery-Powered Rotary-Wing Aircraft." *Aerospace Science and Technology*, 45, 174–179. https://doi.org/10.1016/j.ast.2015.05.009
4. Traub, L. W. (2011). "Range and Endurance Estimates for Battery-Powered Aircraft." *Journal of Aircraft*, 48(2), 703–707. https://doi.org/10.2514/1.C031027
5. NASA Glenn Research Center. (2021). "Electric Powertrain Technologies for Urban Air Mobility and Advanced Air Mobility Vehicles." NASA/TM-2021-Series. https://ntrs.nasa.gov
6. SAE International. (2021). *SAE AIR6906: Electric Propulsion System Design and Performance Summary for Small Electric Unmanned Aircraft Systems*. SAE International.
7. ArduPilot Development Team. (2024). "Copter — Multicopter Configuration and Motor Layouts (Quad, Hexa, Octo)." ArduPilot Documentation. https://ardupilot.org/copter/
8. PX4 Development Team. (2024). "Multicopter Basic Concepts and Airframe Reference." PX4 User Guide. https://docs.px4.io/
9. T-Motor. (2023–2024). "U-Series and P-Series Heavy-Lift Motor Datasheets and Performance Data." T-Motor (Tiger Motor) Technical Documentation. https://www.tmotor.com
10. KDE Direct. (2023–2024). "Heavy-Lift UAS Brushless Motor and ESC Technical Specifications." KDE Direct Technical Documentation. https://www.kdedirect.com
11. CubePilot. (2024). "Cube Orange / Orange+ Flight Controller Technical Specifications." CubePilot Documentation. https://cubepilot.org
12. DJI. (2023–2024). "DJI Agras T-Series Agricultural Drone Specifications." DJI Enterprise Technical Documentation. https://ag.dji.com
13. Freefly Systems. (2023–2024). "Alta X Heavy-Lift UAV Technical Specifications." Freefly Systems Technical Documentation. https://freeflysystems.com
14. European Union Aviation Safety Agency (EASA). (2023). "Specific Operations Risk Assessment (SORA) — Guidance for UAS Operations in the Specific Category." EASA. https://www.easa.europa.eu
15. Federal Aviation Administration (FAA). (2023–2024). "Part 107 — Small Unmanned Aircraft Systems, and BVLOS Waiver Guidance." FAA. https://www.faa.gov/uas

---

*End of Chapter 1: Mission Analysis and Feasibility Study.*
