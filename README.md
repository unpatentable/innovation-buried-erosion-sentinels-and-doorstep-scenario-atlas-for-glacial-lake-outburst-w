# Buried Erosion Sentinels and Doorstep Scenario Atlas for Glacial Lake Outburst Warning

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Disaster Prediction](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=disaster-prediction)

---

### Why We Invented This Technology
About 15 million people live downstream of glacial lakes worldwide, most of them in High Mountain Asia and the Andes (2023 Nature Communications estimate, recalled from memory, not re-checked). An outburst flood can wipe out villages, hydropower plants and bridges within minutes, and almost none of the thousands of dangerous lakes has a working real-time alert. The key new finding is from Guan et al. in Water Resources Research (2026, reported by phys.org in December 2026; read from search snippets only). Their simulations show 30-60 minutes of warning would cut worst-case deaths by 50-99% at Nepal's Imja Tsho and Lower Barun lakes, against modelled no-warning ceilings of 996 and 1,825 deaths. Cheap detection tools matured in the same year: distributed acoustic sensing on already-installed fibre tracked slope disturbance through a super typhoon (npj Natural Hazards, February 2026), and multimodal satellite forecasters such as IceWatch appeared (arXiv, January 2026). Yet my searches found no operational system validated on a real outburst, so if nothing changes, each new flood will keep killing dozens to hundreds of people and destroying hydropower assets worth hundreds of millions of dollars.

### The Innovation
## Abstract
This concept detects a moraine-dam breach from the dam's own erosion instead of from downstream water level. Dormant, buoyant radio "sentinels" are buried at graded depths along the outlet channel. Each stays silent for up to two decades and wakes only when flow exhumes and tumbles it. The order and timing of wake-ups track headcut migration and incision rate, giving a predicted time-to-breakthrough and a magnitude class. A ten-byte message hops down-valley through sealed, primary-cell relays to doorstep units. Each unit holds a pre-authored scenario atlas, built from a 360° virtual tour of the valley, and renders a household-specific spoken countdown and escape bearing. No solar panels, cellular service or lake-side mains power are needed.

## Background & Prior Work
Bespoke glacial lake outburst flood (GLOF) systems (Tsho Rolpa, Imja, Bhutan's Punakha valley) use lake-level or stage gauges, solar telemetry and siren towers. They cost too much per lake to replicate and have a record of theft and neglect. Community systems, such as ICIMOD's community-based flood early warning units, sense stage downstream and depend on caretakers and phones. A 2026 modelling study reports that 30–60 minutes of warning cuts worst-case deaths by 50–99% (Guan et al., Water Resources Research, via Phys.org).

Three mechanisms sit closest to this one:
- **Float-out scour devices:** buoyant transmitters buried beside bridge piers that surface when scour reaches them (FHWA HEC, 2001).
- **Smart boulders:** LoRaWAN motion tags in landslide boulders in Nepal, with early warning named only as a prospect (Dini et al., 2021).
- **Buried LoRa nodes in an earth dam:** used to monitor seepage, not erosion.

None instruments the erodible sill of a moraine dam, infers breach progression from exhumation order, or couples that to scenario-indexed household rendering.

## Competitive Landscape & Strategic Edge
Current suppliers and programmes include Geopraevent, Campbell Scientific integrators, national hydromet services and ICIMOD. They all measure water (level, stage, radar, cameras) and all need a continuously powered, exposed station at 4,500–5,500 m. That has two consequences: false alarms from waves and ice force a human into the confirmation loop, and solar hardware invites theft and snow burial. The blind spot is that a moraine breach is an erosion process with a formation phase that is physically unambiguous. Sensing exhumation requires metres of dam material to be removed, so the trigger is specific enough for automatic alerting. Because the sentinels and relays are sealed, panel-free and identical, trained local trekking crews can install them without bespoke engineering at each lake.

## Core Concept
**Sentinel.** Each sentinel is a 110–130 mm sphere with an HDPE or polyurethane shell and syntactic-foam fill, at a bulk density of 0.6–0.8 g/cm³. It contains:
- a three-axis MEMS accelerometer in wake-on-motion mode (sub-microamp class);
- a microcontroller in deep sleep;
- a sub-GHz LoRa transceiver (433 or 865–868 MHz as licensed regionally) at +20 dBm;
- an AA lithium-thionyl-chloride cell (about 2.4 Ah) buffered by a hybrid-layer capacitor for cold-pulse delivery.

Design sleep current is 2 µA or less, which is about 350 mAh over 20 years (estimate). The radio is off until the gravity vector rotates more than 30° from the stored burial orientation. The unit then classifies itself as "disturbed" (rotation only) or "entrained" (three or more gravity-vector reversals within 10 s). It transmits its ID, tier, state and elapsed time about 40 times over 10 minutes.

**Erosion ladder.** Crews bury 12–24 sentinels at stations every 10–25 m along the outlet-channel thalweg, from the downstream toe (x = 0) to the lake rim (x = L), and at the lowest crest saddle. Each station has two tiers: tier 1 at 0.3 m and tier 2 at 0.8–1.2 m. Overtopping breaches typically incise by a headcut that retreats upstream until it reaches the lake. Exhumation order therefore measures the formation phase before the main release.

**Crag node.** A sealed node is bolted to bedrock with line of sight to the dam and down-valley. It performs LoRa channel-activity detection every 2 s (SF9, 125 kHz). At about 5 mA for about 10 ms per sample this averages about 25 µA, or about 220 mAh per year from a 19 Ah D-cell (estimate). It applies the following logic:
1. **S1 (surge):** two or more tier-1 sentinels entrained within 10 minutes and no tier-2. This selects class C1, an overtopping wave without breach.
2. **S2 (headcut advancing):** tier-2 sentinels entrained at two or more stations in upstream order.
   - Headcut speed: v_h = (x_j − x_i)/(t_j − t_i).
   - Time to breakthrough: T_b = (L − x_j)/v_h.
   - Incision rate: ε = (d₂ − d₁)/(t₂ − t₁) at a station.
   - Class: C3 (full breach) by default; C2 (partial) if ε stays below 0.01 m/min for 20 minutes. This threshold is an initial value to be calibrated.
3. **S3 (breakthrough):** the rim-station tier-2 sentinel is entrained. T_b is set to 0.

The classes map to pre-run scenarios. Peak discharge for each scenario is seeded with Froehlich's regression Q_p = 0.607·V^0.295·h^1.24, using surveyed lake volume V (m³) and breach depth h (m). A single "disturbed" sentinel raises only a maintenance flag.

**Message and relay.** The alert is ten bytes:

| Field | Bits |
|---|---|
| Lake ID | 12 |
| Event counter | 8 |
| Stage/class | 4 |
| T_b in minutes | 8 |
| Age in 2 s units | 12 |
| Truncated AES-CMAC over the immutable fields | 32 |

Relays are the same sealed hardware as the crag node. They are fixed to trail suspension bridges, chortens and lodge walls every 1–2 km. They use preamble sampling: senders prepend a 512-symbol preamble (2.1 s), so a receiver that samples every 2 s cannot miss it. Each relay adds its own holding time to the age field and rebroadcasts once per (lake, counter, stage) tuple after a random 0–1 s backoff. At about 3 s per hop, 30 hops take about 90 s. No clocks, GNSS or gateways are required.

**Doorstep unit and scenario atlas.** Every household gets a unit with the same radio, four AA lithium-iron-disulfide cells (about 10-year life at about 25 µA, estimate), a piezo sounder of about 100 dB(A) at 1 m, a speaker and an LED arrow. It stores a table giving, per lake and class, the modelled local arrival delay τ, an in-or-out-of-inundation flag and a safe-waypoint bearing. On receipt it computes countdown = T_b + τ − age. It then sounds the siren and speaks, in the local language, "flood from [lake], [n] minutes, go [waypoint]", and lights the arrow. It also rebroadcasts once after a 0–8 s backoff to reach outlying homesteads.

This borrows the virtual-tour principle of sending a tiny scene index while the client renders the stored scene. The network carries 80 bits and each doorstep supplies the local meaning.

**Virtual-tour authoring.** Installation crews shoot geotagged 360° panoramas at every sentinel pit, relay and doorstep. These are stitched into a walkable tour of the valley. Remote hydrologists overlay the modelled flood surface in the tour and pick each household's waypoint. They then author table rows and audit burial depths without travelling. The same tour serves as a village VR evacuation drill. It can also be published as a "virtual trek" showing monthly sentinel heartbeats, with sponsorship directed to maintenance.

**Optional embodiment.** Entrained sentinels float and keep transmitting, so a relay that hears a sentinel ID directly has a fix on the flood front and can correct the countdown. The risk is that sentinel survival in bouldery flow is unproven.

**Non-moraine lakes.** For ice- or bedrock-dammed lakes, the same sentinels are pinned beneath boulders in the first gorge. Boulder size is chosen by the Shields criterion so that only flows far above the annual peak move them. This variant gives no headcut lead time.

## Physics & Logical Feasibility
- **Energy.** Budgets close with large margins. An alarm burst costs each sentinel about 3 mAh, and both lithium chemistries are rated to −40 °C or below.
- **Radio link.** SF9 at +20 dBm gives a link budget of about 150 dB, against about 85 dB free-space loss at 1 km and 433 MHz. That leaves margin for splash, shallow submergence and antenna detuning (estimate).
- **Radio speed.** Radio outruns the flood by orders of magnitude.
- **Lead time.** Flood fronts typically travel a few metres per second, so a settlement 20 km downstream gets roughly 30–110 minutes. Settlements within about 10 km cannot be promised a full hour. The headcut stage is what buys them extra minutes.
- **Trigger specificity.** Exhuming a tier-2 sentinel needs about 1 m of incision, which normal melt flows over an armoured sill do not produce.

Critical assumptions:
- breaches follow the instrumented low path;
- monthly heartbeats can penetrate up to 1.2 m of coarse moraine;
- frost heave does not rotate units past 30°.

## Implementation Readiness & Key Constraints
All components are commodity parts, so development is integration and validation:
1. **Year 1:** flume and embankment-breach tests of wake discrimination and headcut inference, plus through-moraine attenuation measurements.
2. **Year 2:** pilots at 5–10 lakes with existing gauges for cross-validation.
3. **Years 3–5:** atlas-authoring toolchain, crew training and basin-scale roll-out.

Key constraints:
- **Digging.** Hand-digging 1 m pits in bouldery moraine at altitude is hard. The fallback is under-boulder placement.
- **Modelling.** Each lake needs volume and breach-depth estimates and three hydrodynamic runs.
- **Spectrum.** Sub-GHz rules and alarm-burst duty cycles need national clearance.
- **Keys.** Message-authentication keys must be provisioned per valley.

Estimated development cost is under $10 million. A staged roll-out to a few thousand lake-valleys at an estimated $15,000–30,000 each stays near the $100 million ceiling only at the lower bound.

## Utility & Purpose
The system gives automatic, human-independent warning from breach initiation to every doorstep in about two minutes plus breach-formation time. It serves valleys with no grid, no mobile coverage and no technicians. The main beneficiaries are downstream households, trekking lodges, porters, hydropower construction camps and road users below moraine-dammed lakes in the Himalaya, Karakoram, Andes and Central Asia. Immediate use cases are the unmonitored lakes ranked dangerous in national inventories. The Guan et al. study names priority municipalities that lack coverage. Authorities gain a magnitude class and a predicted breakthrough time, not just a binary alarm.

## Potential Applications & Impact
The erosion-ladder principle could transfer to:
- landslide-dam lakes, where breach formation takes hours to days and rapid deployment matters;
- tailings and small earthen embankments;
- levee overtopping sections;
- coastal barrier breaching.

The preamble-sampled, panel-free relay chain is a general alerting backbone for debris-flow and flash-flood valleys. The doorstep atlas format could carry any pre-modelled hazard.

Scientifically, each event would yield the first in-situ record of headcut speed and incision rate on a natural moraine dam, which would improve breach models. The 360° as-built tours create an auditable public record of installations. They also give communities a rehearsal tool and a small revenue channel, which addresses the decay of systems that sit idle for decades.

## Market/Adoption Feasibility (If Applicable)
Estimated bill-of-materials costs are $30–50 per sentinel, $80–150 per relay and $25–40 per doorstep unit. Trekking labour and modelling dominate the installed cost. Adoption channels are national hydromet and disaster agencies, multilateral climate-adaptation funds and hydropower developers with downstream liability. Enablers are mature LoRa silicon, long-life lithium cells, consumer 360° cameras and open hydrodynamic codes. Barriers are spectrum licensing, institutional attachment to gauges and sirens, and the need for governments to legally endorse automatic alarms. Open publication allows local manufacture and removes vendor lock-in.

## Risk & Counterarguments
- **Missed breach path.** A breach may bypass the instrumented path through piping exits, lateral moraine failure or a new low point. Instrumenting saddles and adding gorge surge sentinels mitigates this.
- **False triggers.** Frost heave, bedload or curious visitors could wake sentinels. Tiered, ordered voting limits this but needs field evidence.
- **Undetected dead units.** A dormant sentinel that has failed is invisible if heartbeats do not penetrate the moraine. This is a known weakness of float-out devices.
- **Flooding collisions.** Rebroadcast collisions in dense villages must be tested.
- **Wrong atlas.** Hydrodynamic errors could misdirect people, so tables must be conservative.
- **Spoofing and trust.** Spoofed or replayed messages and false alarms erode trust. Automatic evacuation orders also raise liability questions.

## Open Questions & Future Research Directions
- How consistently do natural moraine breaches follow headcut retreat, and what fraction of historical failures would a sill ladder have caught?
- What station spacing and tier depths minimise both misses and false wakes?
- Can magnetic or low-frequency interrogation verify buried units?
- Do drifting sentinels survive long enough to track the flood front?
- Can countdown uncertainty be communicated honestly by voice?
- Would satellite direct-to-device broadcast or GNSS emergency messaging give a redundant doorstep path?
- Can the atlas be regenerated automatically when lakes grow?
- How should ice-dammed lakes with subglacial drainage, which offer no erodible sill, be handled?

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis. The closest prior art:
- FHWA [float-out scour devices](https://rosap.ntl.bts.gov/view/dot/57156/dot_57156_DS1.pdf) give a single-depth threshold at bridge piers.
- [Dini et al. 2021](https://esurf.copernicus.org/articles/9/295/2021/) put LoRaWAN motion tags on landslide boulders.
- [US 11645900](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11645900) screens icefall-triggered moraine-lake outbursts from lake and dam geometry.

The searches found no use of exhumation sensors on moraine dams. Three things are new relative to that art:
1. a longitudinal, two-tier sentinel ladder in a moraine sill, whose ordered wake sequence yields headcut speed, time-to-breakthrough and scenario class;
2. an age-accumulating ten-byte alert over clockless preamble-sampled relays;
3. doorstep rendering from an atlas authored in a 360° virtual tour.

## References & Prior Art Checks
From search:
- [FHWA Hydraulic Engineering Circular, NHI 01-003 (2001)](https://rosap.ntl.bts.gov/view/dot/57156/dot_57156_DS1.pdf)
- [Dini et al., Earth Surface Dynamics 9:295 (2021)](https://esurf.copernicus.org/articles/9/295/2021/)
- [US 11645900](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11645900)
- [Wireless tracer scour monitoring, HR Wallingford eprints](https://eprints.hrwallingford.com/1155/1/PA_5_41-Su-C.pdf)
- [Underground LoRa sensors in an earth dam](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10143715/)
- [Guan et al. 2026, via Phys.org](https://phys.org/news/2026-12-himalayan-lakes-hundreds-hour-avert.html)

From recall:
- Froehlich (1995), peak outflow from breached embankment dams, J. Water Resources Planning and Management.
- Taylor et al. (2023), Nature Communications, on global GLOF exposure.

**Prior art searched:**
1. `"float-out" buried transmitter scour device applied to embankment OR moraine dam breach detection early warning` — used the FHWA circular, the HR Wallingford tracer study and the earth-dam seepage paper. No dam or moraine application was found.
2. `"smart boulders" OR "smart rocks" LoRa motion-activated sensors moraine dam glacial lake outburst flood early warning erosion` — used Dini et al. 2021 and US 11645900. No moraine-dam deployment was found.
3. `glacial lake outburst flood early warning low-cost system unmonitored lakes warning time fatalities study 2025 2026` — used the Phys.org coverage of Guan et al. 2026.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/buried-erosion-sentinels-and-doorstep-scenario-atlas-for-glacial-lake-outburst-warning)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-buried-erosion-sentinels-and-doorstep-scenario-atlas-for-glacial-lake-outburst-warning)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-buried-erosion-sentinels-and-doorstep-scenario-atlas-for-glacial-lake-outburst-warning)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Buried-Erosion-Sentinels-and-Doorstep-Scenario-Atlas-for-Glacial-Lake-Outburst-Warning.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Buried-Erosion-Sentinels-and-Doorstep-Scenario-Atlas-for-Glacial-Lake-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Buried-Erosion-Sentinels-and-Doorstep-Scenario-Atlas-for-Glacial-Lak.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/VtgWBQxkoD59OK-xUFCbzqS7ao5FyHofsPqdLlIDsG4)
- [View Implementation Guide on Arweave](https://arweave.net/GnJqaQQ3ORpeT9LNom6SR2W8fTFTeln6TBnJq6PPVTE)

**Suggested Citation:**
> Unpatentable.org (2026). *Buried Erosion Sentinels and Doorstep Scenario Atlas for Glacial Lake Outburst Warning.* Defensive Publication Series.
> https://unpatentable.org/innovation/buried-erosion-sentinels-and-doorstep-scenario-atlas-for-glacial-lake-outburst-warning

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Disaster Prediction",
  "published": "2026-12-05",
  "arweave_main_tx": "VtgWBQxkoD59OK-xUFCbzqS7ao5FyHofsPqdLlIDsG4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "GnJqaQQ3ORpeT9LNom6SR2W8fTFTeln6TBnJq6PPVTE",
  "value_unlocked": "$32B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
