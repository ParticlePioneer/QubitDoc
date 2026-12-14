# Rating rubric for the QubitDoc knowledge base

The knowledge base has three kinds of content. Keeping them apart is what makes it auditable.

| Kind | Examples | Where the justification lives |
|---|---|---|
| **Sourced facts** | which faults exist, what causes them, what symptoms they produce, which actions are used | `ref_ids` / `ref_id` columns, with the supported claim in `kb/SOURCES.md` |
| **Rubric ratings** | link strength, severity, action cost / downtime / risk / production impact, symptom thresholds | this file; the ordinal level is stored next to the number and the validator checks they agree |
| **Unavoidable judgement** | which ordinal level a given link or action receives | the `note` column (links) or `description` (actions), citing R044 |

No paper publishes "this symptom indicates this fault with weight 0.6". Those numbers cannot be sourced, so they are
derived from ordinal levels by the fixed rules below. The levels are expert ratings; the sensitivity analysis later shows
how much the conclusions depend on them.

## 1. Link strength (`links.csv`)

|weight| = 0.8 (high), 0.5 (medium), 0.25 (low). A negative sign is allowed only for `indicates` and means evidence against.

| Link type | high | medium | low |
|---|---|---|---|
| indicates | the source describes the symptom as a direct signature of the fault | the symptom commonly results from the fault but is not specific to it | weak or contextual hint |
| causedBy | the source names this as the dominant or identified mechanism | named contributing mechanism | suspected or possible mechanism |
| propagatesTo | documented causal effect | mechanism-supported effect | weak or indirect effect |
| resolvedBy | the source shows the action removing or avoiding the effect | partial or device-specific improvement, or a remedy listed as possible | temporary, indirect, or small effect |

## 2. Fault severity and harm rate (`faults.csv`)

| severity | meaning | harm_rate |
|---|---|---|
| low | affects individual qubits or gates; routine calibration recovers | 0.25 |
| medium | degrades coherence or gate fidelity on a region or the chip until a configuration or physical fix | 0.5 |
| high | chip-wide failure, or loss of the fridge's ability to hold operating temperature | 0.75 |
| critical | risk of hardware damage or hazard (not used yet) | 1.0 |

## 3. Action ratings (`actions.csv`)

Each level L in 1..5 becomes the score (L - 1) / 4, so 1 -> 0.0, 2 -> 0.25, 3 -> 0.5, 4 -> 0.75, 5 -> 1.0.
The numeric columns must equal the level columns (validator-enforced).

| Level | cost | downtime (band) | production impact | risk |
|---|---|---|---|---|
| 1 | automated or software only, no consumables | under 1 h | none (can run alongside) | software-only and reversible |
| 2 | staff time only | 1 to 4 h | one qubit or readout channel excluded | reversible change on live hardware settings |
| 3 | minor consumables or short hardware work | 4 to 24 h | QPU paused for hours | work on external hardware, or handling cryogen (liquid nitrogen) |
| 4 | specialist or significant parts | 1 to 3 days | QPU unavailable and fridge circulation disturbed | circulation stopped, hardware access |
| 5 | full intervention on the cryogenic system | over 3 days | full cooldown cycle | (not used) |

`risk` level 4 is also used for any thermal cycle or opening of the cryostat (thermal stress, loss of calibration state).

Downtime band when a duration is sourced: under 1 h = 1, up to 4 h = 2, up to 24 h = 3, up to 72 h = 4, above = 5
(`duration_hours` must fall in the band of `downtime_level`).

Sourced durations used:
- Full calibration maintenance: about 4 h per day on one processor (R014) -> 4 h.
- Pulse tube switched off for a test: about five minutes (R027) -> 0.1 h.
- Warm-up and re-cool: warm-up at most about a day plus preparation and cooldown between half a day and three days (R036),
  plus about 36 h of calibration bring-up (R014) -> 24 + 72 + 36 = 132 h (upper bounds). Service work on top is unsourced,
  so for service actions treat 132 h as a lower bound.

Actions with no sourced duration get their downtime band from the class of work (software-only calibration steps are
bounded by the 4 h figure above; hardware work outside the cryostat is band 3; anything needing a warm-up is band 5).
The description says "Duration class-based (rubric)" for these.

## 4. Symptom thresholds (`symptoms.csv`)

No source gives universal onset values, so metric symptoms are expressed as z-scores against the device's own baseline
(`unit = sigma_from_baseline`): onset = 2, full = 5 (negative for decreases; absolute for shifts). This is a statistical
convention, not a literature value. The graded match is

    m(z) = clip((|z| - 2) / 3, 0, 1)

The one exception is `calibration_age`: onset 24 h (the usual calibration cadence, R042), full 48 h (two missed cycles).

## 5. Known limitations (state these in the report)

- Link strengths, severities and action ratings are expert judgements made by rule, not measurements.
- Most sources are academic papers on specific devices; some were read only at abstract level (see SOURCES.md wording).
- Some sources are from other platforms: R015 uses trapped ions, R028 an electron-spin qubit, R030 a wet-fridge procedure.
- R031 is a presentation about a different (research) fridge, and its remedies were listed as possible solutions.
- There is no real maintenance history, so faults were not weighted by frequency of occurrence.
- A domain expert has not reviewed this knowledge base.

## 6. Inference parameters (engine/config.py)

These are modelling choices, not literature values. All are varied in the sensitivity analysis.

| Parameter | Default | Meaning | Basis |
|---|---|---|---|
| reliability r_s | manual 0.90, sensor 0.85, history 0.70, expert 0.70, operator 0.50 | trust in an evidence source | kb/source_reliability.yaml (assumed) |
| stale_decay_alpha | ln(2)/24 per hour | evidence loses half its weight after one 24 h calibration cycle | assumed, tied to R042 cadence |
| conflict_threshold | 0.30 | a fault is 'contested' when min(P, N) exceeds it | assumed |
| hypothesis_threshold | 0.20 | CF at or above which a fault counts as active | MYCIN's 0.2 convention, as far as I recall; not re-verified |
| absence_factor | 0.50 | a symptom that was checked and found absent counts against faults that predict it at half the link weight | assumed |
| cascade_gain | 1.00 | scales propagation strength p_ij | neutral default |
| abduction_gain | 1.00 | scales effect -> cause support: a visible effect makes its cause plausible | neutral default; added after the first evaluation (see docs/report_notes.md, section 18) |
| top_k_checks | 3 | hypotheses considered when proposing next checks | convenience |
| probe_source | sensor | evidence source assumed for a suggested check | convenience |

Presentation labels (not used in any decision): CF >= 0.7 'very likely', >= 0.5 'likely', >= 0.2 'possible', > 0 'weak'.