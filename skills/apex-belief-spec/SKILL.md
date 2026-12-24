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

## Conditioned & first-time goals (for example Gaming Paid entry)

One Spec event can cover distinct moments (for example, `contest_entered` fires on both free practice rounds with `value: 0` and paid contests with `value > 0`).

The lifetime-first instructions below apply to experiments that support `primary_metric_occurrence_scope`. An Adaptive Journey's message experiment does not. For that path, put the paid condition on the goal and exit, check for no previous qualified entry and positive eligibility before the offer, and report the outcome as a windowed measure. Don't claim it proves the lifetime-first effect.

- **Use the resolved Key Event, never bare `contest_entered`, when `prefill.primaryMetricKeyEventId` is returned:** Pass `primary_metric_key_event_id` (such as the workspace's `Paid entry` Key Event, `contest_entered` with `value > 0`) into `create_experiment` or `update_experiment` instead of bare `primary_metric_event: "contest_entered"`. A free practice entry alone never qualifies as payment.
- **Honor `first_ever` for first-occurrence Key Event claims (and follow people by default):** When `prefill.primaryMetricOccurrenceScope === "first_ever"` (such as `gaming.monetization.preset_entry_tiers` on `Paid entry`), pass `primary_metric_occurrence_scope: "first_ever"` alongside `primary_metric_key_event_id` so only one person's first qualifying reach of that Key Event counts (non-qualifying events, duplicates, and repeat reaches are excluded). On create, the server automatically defaults `randomization_unit` to `"person"` for `first_ever` goals unless the creator explicitly chooses another unit; editing an existing draft to `first_ever` also switches it to `"person"` only when the draft has zero exposures and no creator-chosen unit. If the creator explicitly chooses a browser/visitor unit, that choice wins and the reply notes that people who had already reached the Key Event cannot be left out of a test that follows browsers.
- **Understand the `first_ever` conversion-rate denominator (frozen at first exposure) and safety checks:** For goals pinned `first_ever`, Apex decides once at first exposure whether it already knew that person had reached the Key Event (exposure recorded under `person:<id>` with `firstAt < exposedAt`) and stores that write-once decision on the exposure row. That stored stamp always wins over client-clock event timestamps, later identity merges (`A -> B` or `B -> A`), and late-arriving backdated events. People who had already reached the Key Event stay out of the primary first-occurrence rate while remaining in guardrail safety checks (and SRM), and results (`excludedAlreadyReached`), the people list, and `get_results` report how many people who had already reached that Key Event were left out of each version. Anonymous visitors and returning users who were anonymous at first exposure stay in the denominator (and count if they later identify and reach the Key Event for the first time), and non-`first_ever` tests are untouched.
- **Respect `missing_events` honestly:** If `list_belief_library` marks a conditioned or first-time belief `missing_events` (for example free-only entries, deposits only, or no identified first-time paid reach yet), report `prefill.goalWiringNote` to the owner instead of falling back to bare `contest_entered`.
- **Keep ordinary participation and live/concluded tests distinct:** Leave ordinary contest participation and repeat-play beliefs (such as `gaming.journey.winner_momentum_next_contest`) on their independent goal, and never reinterpret a live or concluded experiment.
