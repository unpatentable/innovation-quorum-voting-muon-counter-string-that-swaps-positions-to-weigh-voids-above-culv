# Quorum-Voting Muon Counter String That Swaps Positions to Weigh Voids Above Culvert Joints

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Structural Health Systems](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=structural-health-systems)

---

### Why We Invented This Technology
Docket: open problem #12519 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
A string of eight low-cost cosmic-ray muon counters is winched into a drainage culvert and left overnight under live track. More muons arrive where soil is missing. The counters sit at half the pipe-joint pitch and step along the pipe, so each joint and its neighbouring mid-segments are measured by exchanged detectors. A count ratio then cancels detector efficiency, cosmic-ray flux and linear changes in cover, leaving the missing mass over each joint. A quorum rule borrowed from bacteria declares a void only when crossing rays from different counters agree, and sends extra counting time to partial agreements. Tilt sensors watch for unsupported segments below. The result is a rateable void measurement without track closure.

## Background & Prior Work
Muon void-finding is established. Thompson et al. imaged UK railway tunnel overburden and flagged a cavity at [Alfreton Old Tunnel](https://link.aps.org/doi/10.1103/PhysRevResearch.2.023017). Emulsion films have been placed in a [box culvert beneath a Japanese levee](https://pos.sissa.it/444/540/pdf). Neither is claimed here. New here are the joint-pitched position exchange, its cancelling ratio, and quorum-controlled dwell.

The incumbent is scheduled visual inspection, which measures no hidden void; this design is expected to detect a 0.5 m-thick air void above a joint in one 16-hour stay.

*Basis:* the incumbent gives 0 kg/m² of missing-mass information (RIR-26-07, per the brief: visual methods missed the hazard). This design's estimated signal is 14.6% against 2.5% total uncertainty: 14.6 ÷ 2.5 = 5.8σ, above its 4.5σ alarm threshold.

## Competitive Landscape & Strategic Edge
CCTV and laser profiling show the pipe wall, not the soil. Electro-scan locates leaking joints but does not size voids. Ground-penetrating radar can image voids but fades in wet clay: at a recalled, illustrative 30 dB/m, a void 1.5 m away costs 90 dB two-way. Muons are not attenuated by clay conductivity. Specialist muon surveyors such as [Geoptic](https://www.worldconstructionnetwork.com/analysis/muon-sight-in-tunnels-10814921/) focus on tunnels, where cover is deep and structures are few. The missed opportunity is that a jointed culvert supplies its own controls: mid-segment positions repeat between joints. That regularity lets uncalibrated counters do comparative work, which suits thousands of small, shallow structures.

## Core Concept
**Hardware.** Each module is an open stainless frame holding two sealed plastic-scintillator paddles, 0.30 × 0.30 m and 10 mm thick, separated vertically by 0.40 m. Each paddle has three 0.10 m strips across the pipe axis, with wavelength-shifting fibre and silicon photomultiplier readout. A muon must fire both paddles within 50 ns, each above half a minimum-ionising signal. Strip pairs sort muons into five axial angles: 0°, ±14° and ±27°. Eight modules on an adjustable tether cover about 10 m beneath the track. The open frame floods freely, carries a 10 kg ballast plate and suits pipes of 0.6 m diameter and larger. Each module also carries a low-noise MEMS accelerometer/tilt sensor. A camera and line laser on the lead module map joint positions and visible gaps of about 5 mm or more. All parts are existing technology.

**Position exchange.** Let P be the joint pitch, for example 2.44 m. Modules are spaced P/2 apart, alternating between joints (J) and mid-segments (M). A battery winch advances the string by P/4 between four 4-hour dwells. Between dwells 1 and 3 the string moves P/2, so module *a* moves from joint J to mid-segment M⁺, while module *a−1* moves from M⁻ to J. For each angle bin, counts are N = ε·f·T: detector efficiency, flux multiplied by live time, and soil transmission. Compute:

R_J = (N_a,1 · N_a−1,3) / (N_a−1,1 · N_a,3) = T_J² / (T_M⁻ · T_M⁺)

Every ε and f cancels. ln R_J is a second spatial difference, so any linear change in embankment cover also cancels, while a void at J counts twice. A joint least-squares fit to all counts recovers the full transmission profile except a constant and a linear trend. Those come from a surveyed cover profile, which is essential for voids longer than about P/2, because these also raise the M readings. Rails, ties and crest curvature are modelled from the same survey.

**Expected signal (estimates).** For 2 m of cover at 1.9 t/m³, plus the pipe wall, a muon needs roughly 0.8 GeV to arrive. Using standard sea-level intensity (about 70 m⁻² s⁻¹ sr⁻¹) and a module acceptance of about 0.036 m² sr, each module records about 2 muons/s, of which 0.7/s are in the central bin. Transmission rises about 7.7% per metre of water equivalent removed.

- **Counting error:** each count in R_J is 0.7 × 14,400 s ≈ 10,080, so σ(ln R) = 2/√10,080 = 2.0%.
- **Natural fill variation:** an assumed 1.5%, giving a combined 2.5%.
- **0.5 m air void:** removes 0.95 m water equivalent; 2 × 7.3% = 14.6%, or 5.8σ.
- **0.3 m air void:** 8.8%, or 3.5σ. This triggers a longer stay.
- **0.7 m water-filled void:** 9.7%, or 3.9σ in 16 hours and about 5σ in 48 hours.

These figures assume the void fills the central viewing footprint, roughly 0.6 m along the pipe and 0.8 m across. Smaller voids are diluted in proportion.

**Quorum sensing.** Bacteria release a signal that builds up only where enough neighbours contribute, and crossing a threshold triggers collective action and further signal release. Here, the soil above the pipe is divided into 0.3 m cells:

1. After each four-dwell cycle, convert each ray bundle's excess to z = residual/σ, with σ including fill variation.
2. Each bundle "secretes" its z into every cell it crosses. The cell concentration is A = Σz/√n over n contributing bundles.
3. Declare a void only if A ≥ 4.5 **and** the votes include at least two modules and two ray angles, each with z ≥ 1.5. One faulty counter cannot form a quorum.
4. If 2 ≤ A < 4.5, positive feedback begins. The winch places central and ±27° bins under that cell for another cycle, up to a 48-hour total.
5. If A falls below 2, release the cell. If it remains between 2 and 4.5 at 48 hours, report "unresolved", never "clear".

This is also an attention mechanism: counting time, the scarce resource, goes where evidence converges. With about 190 cells and five looks, the purely statistical false-alarm chance is about 3.4×10⁻⁶ × 190 × 5 = 0.3% per culvert. Crossing rays also place the void in height, to roughly ±0.3 m.

**Trains and blind zones.** A loaded car briefly adds up to about 2–3 t/m² overhead, so the accelerometers trigger a common veto during train passage and while cars stand above. The same passages supply a second test. Muons arrive from above, so **voids below the invert are invisible to the counters**. During the quarter-point dwells, each module's three feet rest on a single pipe segment. A segment bridging a void should rotate relative to its neighbour under axle load: 0.1 mm across 2.44 m is 41 µrad. Averaging at least 20 trains targets that level. At least two modules and most passages must agree before "unsupported segment" is reported. For flank voids, a manually set cradle rolls the counters 40° sideways for an additional stay, with lower count rate and coarser resolution.

**Risk rating.** The report gives void thickness, axial span *s*, remaining roof cover *h*, joint gap and rocking. A provisional scale is: **red** for a quorum void with s/h ≥ 1, or a quorum void with confirmed rocking; **amber** for any other quorum void, rocking alone, or an unresolved cell; **green** for no finding within the stated detection limit. Geotechnical engineers must calibrate these boundaries before operational use.

## Physics & Logical Feasibility
Muons lose about 0.2 GeV per metre of water equivalent, so missing soil must raise the count; no signal is transmitted and no radiation source is used. All modules count simultaneously, so pressure and solar variations are common to the string and cancel. Accidental coincidences, assuming 300 counts/s per paddle, are about 2 × 300² × 50 ns = 0.009/s, or 0.4% of the muon rate.

Three assumptions are critical: fill variation averages to about 1.5%, efficiencies stay stable over 16 hours (temperature-compensated photomultiplier bias is needed), and surveyed cover is accurate. Deeper cover weakens the method: at 5 m, estimated stays lengthen to 2–3 days. Muons measure missing mass directly, not joint separation. Gaps below turbid water or behind debris are inferred only from the void or from rocking.

## Implementation Readiness & Key Constraints
A development path within the $100,000 ceiling (estimates) is:

- Two eight-module strings: $26,000
- Buried test pipe with removable foam void blocks: $14,000
- Electronics and firmware: $25,000
- Reconstruction software: $12,000
- Host-railway trials: $18,000

The total is $95,000. A small team could plausibly complete this in about 24 months: build and bench testing (6), blind trials with foam and water-filled voids (8), then live-track trials checked by coring or excavation (10).

The go/no-go gate is blind detection of a 0.5 m void with real fill variation present. Main dependencies are waterproofing, optical coupling stability, railway access agreements and dry-weather windows. Installation should be from the culvert ends without personnel entry, using a push-rod or small crawler to pass the winch line.

## Utility & Purpose
In the July 2024 Bordulac derailment, track collapsed over a void eroded at separated culvert segments, and 29 cars derailed. According to the brief's source, inspection frequency was sufficient but the methods and risk guidance were not. This tool gives inspectors a measured quantity where they now have only the look of the pipe interior. Beneficiaries include train crews, lineside communities exposed to hazardous cargo, and short-line railways that cannot afford repeated specialist surveys. The immediate use is overnight screening of older segmented concrete culverts with visible joint movement, infiltration, sediment, or surface dips, followed by systematic coverage of the remaining network.

## Potential Applications & Impact
The same string could assess highway culverts, storm drains, levee outlets and utility tunnels wherever joints or ribs repeat. Corrugated metal culverts can use an assumed 1.2 m module spacing referenced to seams. Repeat visits at identical positions would track missing-mass growth, separating stable old defects from active erosion.

The position-exchange ratio may be the more general enabling contribution. It lets inexpensive, imperfectly matched counters make comparative density measurements without laboratory calibration, which could widen access to muon imaging in civil engineering and archaeology. Over time, void measurements linked to excavation results would give railways an evidence base for culvert risk ratings, which the brief identifies as missing. Published designs would also allow local manufacture and repair.

## Market/Adoption Feasibility (If Applicable)
Estimated parts cost is $13,000 per string. One two-person crew rotating four strings could make four placements a day, or about 800 culverts across 200 working days; ten crews could cover about 8,000 a year. At an assumed $1,200 per crew-day, labour and vehicle cost is $300 per culvert, plus about $13 of equipment depreciation over five years. Extended stays, multiple tracks and remote travel will reduce throughput. Adoption is helped because work happens from the culvert ends, normally without occupying track. Barriers include unfamiliarity with muon methods, proof of performance and railway approval for unattended equipment.

## Risk & Counterarguments
The strongest objection is that natural fill variation, buried timber or old repairs could mimic voids; excavation or coring must confirm alarms. A plugged culvert may block insertion, and pipes smaller than 0.6 m need a shorter, less precise module. Storm flow could sweep equipment away or trap debris, so tethers, forecast limits and prompt retrieval are mandatory. The rocking test is less proven than muon counting and may miss a below-invert void if the segment remains supported. A green result is therefore not proof of safety. Imminent-danger signs such as fresh track settlement require immediate protection, never an overnight survey. Rights-of-way, confined-space and environmental permits still apply. Existing muon patents need a freedom-to-operate review.

## Open Questions & Future Research Directions
Field data are needed on real density variation in century-old embankments, since this sets the detection floor more firmly than counting time does. Trials should compare the 4.5 and 2 thresholds against excavated truth, including loosened but not yet empty soil. Other questions are how reliably segment rocking reveals below-invert loss, how debris affects module seating, and what s/h ratio precedes collapse under heavy axle loads. An optional extension is comparing wet- and dry-season counts to show whether a void fills through an open joint. Deliberate flooding should not be used, because it could accelerate erosion.

## Novelty Threshold Justification
**Medium Novelty.** Muon imaging from tunnels, muon detectors in a box culvert, portable networked counters and mobile surveys are all known, so none is claimed alone. Closest are the [levee box-culvert study](https://pos.sissa.it/444/540/pdf), [Thompson et al.](https://arxiv.org/pdf/1906.05814) and a [networked portable counter array](https://arxiv.org/pdf/2503.18800). Not found in the search excerpts were: spacing counters at half the joint pitch; exchanging adjacent counters so R_J cancels efficiency, flux and linear cover; and a two-module, two-angle quorum that redirects dwell. Combining this with train-triggered segment rocking to address the below-invert blind zone also appears new. Only excerpts were reviewed, so a full patent search remains necessary.

## References & Prior Art Checks
- RIR-26-07, Bordulac derailment report; facts taken from the brief, not independently checked.
- Thompson et al., [Muon tomography for railway tunnel imaging](https://link.aps.org/doi/10.1103/PhysRevResearch.2.023017), 2020.
- [PoS(ICRC2023)540](https://pos.sissa.it/444/540/pdf), levee box culvert.
- [Cosmic muon flux and tunnel overburden imaging](https://arxiv.org/pdf/2003.12376).
- [US12085689](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12085689), muon tunnel detection.
- Particle Data Group cosmic-ray review; Waters and Bassler, quorum sensing review, 2005 (both recalled).

**Prior art searched:**
1. "muon tomography muography culvert void detection railway embankment detector inside pipe subgrade cavity": the tool reported running a shortened version. Used [Thompson et al.](https://arxiv.org/pdf/1906.05814) and the [Geoptic profile](https://www.worldconstructionnetwork.com/analysis/muon-sight-in-tunnels-10814921/).
2. "patent cosmic ray muon detector array in pipeline or sewer or tunnel detecting soil cavity road collapse above pipe scintillator string": used the [portable array](https://arxiv.org/pdf/2503.18800), [US10451745B1](https://patents.google.com/patent/US10451745B1/en), a [listing](https://eureka.patsnap.com/topic-patents-muon-detector) describing a muon-based shield-tunnel void patent, and a [mobile overburden survey](https://www.issmge.org/uploads/publications/1/141/2395.pdf).
3. "cosmic-ray muon detectors inside sewer pipe or box culvert to find voids causing road cave-in, relative efficiency cancellation by swapping detector positions": used [PoS(ICRC2023)540](https://pos.sissa.it/444/540/pdf), [arXiv 2003.12376](https://arxiv.org/pdf/2003.12376), [US12085689](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12085689) and the [Grand Paris Express tunnelling study](https://www.researchgate.net/publication/379312938).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/quorum-voting-muon-counter-string-that-swaps-positions-to-weigh-voids-above-culvert-joints)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-quorum-voting-muon-counter-string-that-swaps-positions-to-weigh-voids-above-culvert-joints)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-quorum-voting-muon-counter-string-that-swaps-positions-to-weigh-voids-above-culvert-joints)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Quorum-Voting-Muon-Counter-String-That-Swaps-Positions-to-Weigh-Voids-Above-Culvert-Joints.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Quorum-Voting-Muon-Counter-String-That-Swaps-Positions-to-Weigh-Voids-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Quorum-Voting-Muon-Counter-String-That-Swaps-Positions-to-Weigh-Void.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/_xKKm97HTfZCG1Bv6nbtbFWpmE7TA9p7zo7xpw19lNA)
- [View Implementation Guide on Arweave](https://arweave.net/0BeMNCbBOohjQ23PEE67cwYkP446VxJdpdhOXmIEeXI)

**Suggested Citation:**
> Unpatentable.org (2026). *Quorum-Voting Muon Counter String That Swaps Positions to Weigh Voids Above Culvert Joints.* Defensive Publication Series.
> https://unpatentable.org/innovation/quorum-voting-muon-counter-string-that-swaps-positions-to-weigh-voids-above-culvert-joints

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Structural Health Systems",
  "published": "2026-12-30",
  "arweave_main_tx": "_xKKm97HTfZCG1Bv6nbtbFWpmE7TA9p7zo7xpw19lNA",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "0BeMNCbBOohjQ23PEE67cwYkP446VxJdpdhOXmIEeXI",
  "value_unlocked": "$1.25B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
