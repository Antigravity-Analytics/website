# Research Log — Antigravity Analytics

> Lab data teaches clean examples. Real jobs teach the work. Working technical notes on the Physical Work Episode schema, commercial variance, deterministic human-in-the-loop approval gates, and commercial dataset licensing boundaries. Last updated: Dec 2026.

## NOTE 01 // ID: PWE-01 (Working Specification · Dec 2026)
### Why Clean Lab Datasets Break Under Commercial Variance

Public egocentric and robotic manipulation datasets have accelerated embodied AI research, yet models trained primarily on academic corpora fail rapidly when exposed to live commercial operations. The gap is not merely visual domain shift—it is structural.

Lab and crowd-collected recordings are designed around isolated, researcher-prompted tasks ("slice tomato," "pick up wrench") under stationary conditions. Commercial physical work operates under three coupled dynamics that rarely appear in secondary datasets:

1. **The Three-Number Divergence:** In a real commercial kitchen, volume prepped, volume sold through the POS, and volume lost to trim, over-portioning, or spoilage are three distinct quantities. Conventional enterprise software records only sales and supplier invoices, leaving physical execution invisible.
2. **Interrupt-Driven Sequencing:** Skilled operators rarely execute a task linearly from start to finish. Shifts are governed by concurrent queues, mid-task interruptions, ingredient substitutions during stockouts, and live recovery from prep or equipment faults.
3. **Unlinked Economic Outcomes:** A researcher label confirms whether an object moved from point A to point B. It does not record whether the resulting output passed inspection, met grammage tolerances, generated revenue, or triggered costly rework.

To bridge this gap without rebuilding data pipelines for every trade, Antigravity is specifying a unified internal representation—the **Physical Work Episode (PWE v0.1)**. Each episode binds four synchronized layers into one auditable record: **Observation (obs)**, **Operational Trigger (trigger)**, **Deterministic State Delta (bom_delta)**, and **Commercial Outcome (outcome)**.

*Scope note: PWE v0.1 is an active working schema. Capture hardware remains in R&D, and no trained general-purpose physical model is claimed at this stage.*

## NOTE 02 // ID: HITL-02 (Active in Deployments · Dec 2026)
### Deterministic Approval Gates: Keeping Humans in Command

Unconstrained autonomous agents fail quickly in thin-margin physical businesses. In foodservice, construction, or vehicle repair, a single hallucinated unit conversion, misread invoice line, or premature supplier order translates directly into spoiled inventory, halted jobs, and eroded operator trust.

Across both Mise and our custom field deployments, Antigravity enforces a strict architectural separation between **computation** and **commitment**:

- **Deterministic Core, Zero Silent Guesswork:** Grammage-based recipe bills of materials (BOMs), unit conversions, stock depletion math, and shift variance audits execute through explicit, deterministic logic—never silent probabilistic estimation. If an input is missing or anomalous, the system flags the gap rather than interpolating an answer.
- **Evidence-Bound Proposals:** Whenever inventory crosses a reorder threshold or a shift variance breaches tolerance, the system compiles the full calculation lineage (verified POS sales × recipe BOM − physical stock count = proposed order quantity) and presents it as a structured draft.
- **Single-Tap Commit Gate:** No external side effect—sending a vendor purchase order, approving a work package, or committing a ledger adjustment—executes without explicit human sign-off.
- **Human Overrides as High-Value Signal:** Operators routinely possess context invisible to software: an incoming storm, a nearby event, an unreliable supplier batch, or an equipment issue. When an operator edits or rejects a proposal, the delta is logged alongside its context—turning daily governance into structured training signal on real-world judgment.

Software earns its place inside a physical business by removing arithmetic drudgery while leaving accountability unambiguously with the operator.

## NOTE 03 // ID: GOV-03 (Active Policy · Dec 2026)
### Commercial Dataset Licensing Gates & Validation Thresholds

Embodied AI programs frequently treat public research corpora as a single interchangeable pool. In practice, licensing terms vary sharply across major egocentric and manipulation benchmarks: several widely cited datasets carry non-commercial (CC BY-NC), academic-only, or provisional license restrictions that create downstream legal contamination if mixed indiscriminately into commercial training pipelines.

- **Secondary (Public) Data Gate:** Every external dataset undergoes a documented license audit before download or preprocessing. Non-commercial corpora are strictly segregated from commercial model weights and used only within permitted evaluation or comparative benchmarking boundaries.
- **Primary (Field) Consent Provenance:** Any future field capture deployed through partner operations is governed from day one by explicit customer and worker consent agreements structured for both operational diagnostics and commercial model training, preserving clean IP provenance from Episode 001.

## Comparative Matrix: Secondary Benchmarks vs. Primary Field Work

| Dimension | Secondary / Lab Datasets | Primary Commercial Field Data |
| --- | --- | --- |
| Task Scope | Isolated activity prompted and filmed to be studied. | Full commercial job with prep, interruptions, and customers waiting. |
| Sequence | Clean, linear steps executed in tidy order. | Real-world order including stockouts, waiting, substitutions, and rework. |
| Failure Modes | Rare, and frequently trimmed or discarded before release. | Faults, spoilage, equipment hiccups, and the exact operator recovery. |
| Outcome Label | Post-hoc classification assigned by an annotator. | Sold, accepted, paid, wasted, or redone—pulled from the business ledger. |
| Hands & Tools | Visually present; rarely captured with synchronized kinematics. | Gloves, tools, and material consumption measured together by design. |
| Rights & IP | Governed by academic licenses that may bar commercial use. | Explicit partner and worker agreements structured for commercial training. |

## Working Specification: Physical Work Episode (PWE v0.1) Reference Structure

```json
{
  "schema": "antigravity.pwe.v0.1",
  "episode_id": "pwe_2026_12_07_004082",
  "trade": "commercial_kitchen",
  "clock_sync": { "protocol": "PTP", "max_drift_ms": 2.0 },
  "trigger": {
    "source": "pos_ledger",
    "reference_id": "POS-4082",
    "timestamp_utc": "2026-12-07T08:14:22.104Z"
  },
  "observation": {
    "egocentric_rgb_fps": 60,
    "hand_kinematics_hz": 60,
    "room_context_cams": 2,
    "interruptions_logged": 1
  },
  "deterministic_bom": {
    "recipe_version": "v2.4",
    "material_deltas": [
      { "sku": "MILK-WHOLE-325", "delta_ml": -480, "method": "exact_bom" },
      { "sku": "TEA-LEAF-ASSAM", "delta_g": -36, "method": "exact_bom" }
    ],
    "variance_flag_pct": -2.4
  },
  "commit_gate": {
    "proposed_action": "DRAFT_PO_1042",
    "human_signoff_required": true,
    "operator_decision": "APPROVED_1TAP",
    "override_delta": null
  }
}
```

## Experimental Planning Model: Validation Thresholds

Internal planning milestones used to design our validation experiments—not a dataset volume claimed today.

- **100 Episodes · Phase A:** Validate PWE v0.1 schema integrity, sensor-to-POS clock sync, and end-to-end ingestion reliability.
- **1,000 Episodes · Phase B:** Quantify the empirical distribution gap between clean secondary benchmarks and live commercial variance, trade by trade.
- **10,000 Episodes · Phase C:** Evaluate cross-site skill transfer and error-recovery robustness across distinct physical sites and operator styles.
