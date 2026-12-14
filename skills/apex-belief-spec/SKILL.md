---
name: apex-belief-spec
description: The Apex Belief Spec — canonical belief ontology, vertical belief library, typed graph edges, 3-axis evidence standard, and the pre-experiment epistemic workflow. Use before designing any experiment, recording a belief, or evaluating a product change.
---

# Apex Belief Spec: Pre-Experiment Epistemic Workflow

Apex standardizes four complementary intelligence layers: **Attributes** (who), **Events** (what happened), **Beliefs** (what we think will happen and why), and **Interventions** (what we deliberately change). Experiments connect these layers, and structured Evidence informs future decisions.

## Mandatory pre-experiment reasoning sequence

Before calling `create_experiment` or writing variant code, run this sequence:

1. **Inspect existing workspace memory first.**
   - Call `list_beliefs` to see what this workspace already believes, its direct vs. indirect evidence, and any canonical IDs already on file.
   - Read `apex://calibration` to know whether the workspace or agent has been overconfident.
2. **Query the Belief Spec & workspace library.**
   - Call `list_belief_library` (optionally scoped by `surface`, `mechanism`, or `readiness: "ready_today"`).
   - Prioritize high-epistemic-value items first: `resolve_contested` (conflicting past results), `compare_competing` (`contradicts` / `competes_with` pairs), `replicate_one_study`, and `cross_surface_transfer` (validated on web, untested on journeys or mobile).
   - If the merchant has a custom claim, call `reconcile_belief` to check whether it matches, contextualizes, refines, or contradicts a canonical belief. Never force a canonical classification when `kind === "novel"`.
3. **Adopt or link cleanly (never duplicate).**
   - Use `adopt_belief({ canonical_belief_id })` to bring a canonical belief (and its parent principle with a `refines` edge) into the workspace as **untested** (0.5 prior, zero evidence).
   - Use `link_beliefs` to record typed relationships (`refines`, `contradicts`, `competes_with`, `requires`, `relates_to`, `follow_up_of`) with honest `provenance` (`"inferred"` for agent-proposed links, `"empirical"` only when backed by a `source_experiment_id`).
   - Pass `canonical_belief_id` (or `belief_id`), optional `belief_links` (for multi-belief / competing tests), and an `intervention` snapshot (`mechanism`, `change_class`, `funnel_stage`, `control_summary`, `variant_summary`) into `create_experiment`.
4. **Ground copy & check safety gates.**
   - Verify every factual claim in variant copy against `.apex/brand-truth.md`.
   - Confirm required Apex Spec events are live (`list_metrics` / `get_wiring_status`) and guardrails are orthogonal to the primary metric.
   - Always call `check_live_tests` (full file contents) and `check_experiment_conflicts` before editing code or launching.

## Scientific integrity rules (enforced by backend services)

- **Direct vs. indirect evidence:** Child beliefs linked via `refines` contribute strictly `experimentId`-deduplicated indirect signal (`bounded_heuristic_v1`) to parent principles. Indirect evidence never independently flips a parent principle to `validated`.
- **Three-axis evidence:** Read `statisticalValidity` (`valid | underpowered | contaminated | invalid`), `evidentialDirection` (`supports | contradicts | neutral_powered | inconclusive_underpowered`), and `commercialDesirability` (`desirable | tradeoff_guardrail_harm | undesirable | neutral`) separately. A conversion win that breaches a refund or churn guardrail is scientifically informative, not commercially desirable.
- **No external-prior conflation:** Adopted canonical beliefs always enter as `untested`. Local workspace evidence is strictly separated from any future external Data Co-op priors.
- **Honest predictions:** Always commit your own `prediction_magnitude` on `create_experiment` (recorded as `agent` provenance) rather than relying on `system_default` placeholders.
