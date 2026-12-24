---
name: apex-growth-intelligence
description: Apex's scientific growth loop — beliefs, hypotheses, predictions, outcomes, calibration, and organizational learning velocity. Use when the user asks about growth strategy, wants to track what they've learned, needs prediction calibration, or is building a data-driven decision process.
---

# Apex growth intelligence

Apex models organizational learning as a scientific loop. Every growth decision produces evidence that updates the company's belief system, improves prediction accuracy, and compounds into a measurable **Growth Intelligence Score**.

## The scientific loop

```
Belief → Hypothesis → Prediction → Experiment → Outcome → Updated Belief
```

1. **Belief** — a stated assumption about the business (`"Free trial users who complete onboarding in <24h convert at 2x the rate"`). Has a confidence score (0–1) and evidence arrays (supporting + contradicting).
2. **Hypothesis** — a testable claim linked to a belief (`"Adding a progress bar to onboarding will increase 24h completion rate"`).
3. **Prediction** — a quantified expectation: metric, direction, expected change %, confidence, time horizon. Logged *before* the experiment runs.
4. **Experiment**: code, visual editor, letter, journey step or ad holdout. Match the intervention to a belief, hypothesis and prediction. Check `get_authoring_brief`, `plan_experiment` and `get_experiment_results` before recommending a follow-up.
5. **Outcome** — classifies the result as `supports`, `contradicts`, or `inconclusive`. Records metric delta and statistical significance.
6. **Belief update** — Bayesian-style confidence adjustment based on the outcome. Evidence appended. Parent beliefs receive dampened updates (0.3x propagation). A decision ledger entry records the full chain.

## MCP tools for the loop

| Tool | When to use |
|------|-------------|
| `create_belief` | User has a growth assumption worth tracking. Refused if the same or a related claim is on file, until you link that one or pass `new_because` |
| `start_reasoning` | Guided flow: creates belief + hypothesis + prediction in one step. Same check as `create_belief` |
| `merge_beliefs` | Two beliefs say the same thing. Folds one into the other with every test, prediction and result; the old id still resolves |
| `log_prediction` | Record a quantified expectation before running an experiment |
| `record_outcome` | Only for an explicitly requested manual outcome not already recorded by Apex. Never count a result twice. |
| `predict_impact` | Before building something — searches past experiments and beliefs for similar changes |
| `evaluate_feature` | Pre-build decision: should we invest in this? Uses beliefs + experiment history |
| `list_next_moves` | "What should I do next?" — the one ranked list Home, Attribution and Channels show; names any source or check it couldn't read |
| `get_efforts` | "Which campaign, ad or link brings my key events?" — the Attribution table at any grain, under the workspace's credit rule or another; `people_of` pages through who a row brought |
| `list_key_events` | "What does each key event count?" — the funnel in order, the goal, and which form or named event each one counts |
| `set_campaign_steps` | A campaign judged on its own steps (registered, attended, booked) instead of the goal |
| `get_campaign_journey` | Read a campaign as the customer's journey (Seen → Clicked → Landed → Acted → Followed up → Bought) with attached tests and separate Churn / Reactivation |
| `update_campaign_journey` | Add/rename/remove/reorder stages or add/hide/move pieces on a campaign's journey |
| `get_campaign_funnel` | Strictly non-increasing funnel for the people a campaign brought, plus cost (ads + manual + partner commissions), earnings, cohort LTV/LTGP, CAC payback, per-piece metrics (an ad's `verdict` is what was measured next to the other ads, never a winner), sample traces, Next Moves, replay frames, and period or campaign-vs-campaign compare |
| `create_campaign_follow_up_journey` | One-call pre-wired draft lifecycle Adaptive Journey for people brought by a campaign (`brought_by_campaign` segment + draft email + goal & churn auto-exits); returns a review link before publishing |
| `sync_campaign_platform_tests` | Import native Meta Ads A/B tests and Google Ads experiments into a campaign's Seen stage on demand (also runs automatically during daily ad syncs) |
| `remove_apex_campaign_member` / `delete_apex_campaign` | Unlink an ad platform campaign from an Apex Campaign or remove the campaign grouping (underlying ads and links stay untouched) |
| `list_site_pages` | Real pages seen on the site with titles and preview images, for picking a campaign landing page |
| `get_channel_economics` | Revenue LTV:CAC, gross profit LTGP:CAC when costs exist, payback and CAC by acquisition channel |
| `get_growth_reality` | "Is our growth real?" — per-goal lift vs the do-nothing global holdout, with 95% CIs |
| `create_experiment` (`surface: "paid_channel"`) + `attach_ad_exclusion` + `verify_ad_exclusion` | "Do these ads cause installs?": an Ad holdout on Meta ad sets or Google campaigns; the causal read for a paid channel. On Meta, Apex puts the list on the ad sets itself after the owner has seen the before/after. On Google, the owner adds it as a campaign exclusion and Apex checks it |
| `get_belief_spec` / `list_belief_library` / `adopt_belief` | Browse the canonical Belief Spec ontology and adopt wiring-ready canonical beliefs as untested |
| `link_beliefs` / `unlink_beliefs` / `reconcile_belief` | Manage typed cycle-checked belief edges (`refines`, `contradicts`, `competes_with`, `requires`, `relates_to`, `follow_up_of`) and classify custom beliefs with explicit uncertainty |
| `list_belief_suggestions` + `accept_belief_suggestion` | "What did that test teach us?" — a settled experiment worth writing down as one belief. Statistical gate only; the owner edits the sentence, Apex keeps the numbers |

## MCP resources

| Resource | What it returns |
|----------|----------------|
| `apex://beliefs` | All beliefs with confidence and evidence |
| `apex://ledger` | Decision ledger — full audit trail of belief updates |
| `apex://intelligence` | Growth Intelligence Score + Learning Velocity |
| `apex://calibration` | Prediction accuracy metrics — Brier score, bias, reliability buckets |

## Before you write a belief

Look at what the workspace already believes first. `plan_experiment` returns `sameClaimOnFile`, `relatedBeliefs` (with the tests behind each) and the tests already on this page. `create_belief`, `start_reasoning` and `create_experiment` with `belief_statement` run the same check and refuse a match (`duplicate_belief` or `similar_beliefs`), naming the beliefs on file.

- **Same claim on file:** link it (`belief_id`). Do not write it again.
- **Related claim:** link it if the new test tests that claim. If yours really is different (another audience, another vertical, the opposite claim), pass `new_because` with one sentence saying how. It is kept on the belief.
- **Starting confidence is 50%** unless you name the evidence behind a different number. Do not pick one to sound sure.
- **Duplicates already on file:** `merge_beliefs({ belief_id, into })` folds one into the other. Ask the owner which one survives. Merging is for the same claim, not a related one.

## Beliefs from outcomes — "worth writing down"

A settled experiment is evidence, not yet a belief. Apex offers to write it down only when the result is clean: decisive; for an Ad holdout, the do-not-show list attached the whole window; no sample-ratio mismatch; no guardrail breached; both arms over the events floor. No model in the path — the sentence is a template filled from the numbers (audience, ad sets or page, metric, lift with its interval, window, people).

- `list_belief_suggestions()` is the rail: every settled experiment not yet written down. `list_belief_suggestions({ experiment_id })` for one; when nothing is offered, `blocker` says why in one word and the tool says it in the owner's words. Repeat that reason; do not argue around it.
- Show the owner the sentence. They may edit it. Then `accept_belief_suggestion({ experiment_id, statement? })` writes one Belief with the experiment as its evidence and `generatedFromExperimentId` set. Its evidence state is **one study** — one experiment, nothing against it, below the validated bar. A second test that agrees moves it to **validated**; one that disagrees makes it **contested**.
- Writing it twice returns the existing belief. Do not `create_belief` the same verdict by hand — that loses the evidence link and the self-confirmation guard (a belief written from an experiment does not count that experiment again as fresh support).
- Never phrase "one study" as settled truth. "One test says…" is the honest sentence until the second test lands.

## Two scoring systems

Apex has two distinct scores. Don't conflate them.

| Score | What it measures | API |
|-------|-----------------|-----|
| **Lead Score** | Individual contact quality (ICP fit, intent, engagement) | Computed by `scorer.ts` per contact |
| **Growth Intelligence Score** | Organizational learning maturity (validated beliefs, completed experiments, prediction accuracy, revenue attribution) | `GET /api/intelligence` |

### Scoring rules (what this workspace says makes a good lead)

The person score splits 100 points across five dimensions (intent, icp_fit, account, engagement, risk). Built-in signals fill each dimension; the workspace's own **rules** add to it. Set both with `set_scoring_weights({ weights, rules })`; it saves a new model, makes it active and re-scores everyone. Omitting `rules` keeps the active ones; `rules: []` removes them. Omitting `bucket_thresholds` keeps the workspace's cutoffs; the owner sets those on the Scoring page, so pass them only when they ask to move one. `get_scoring_model` shows what is active.

A rule is one thing a person did or said, worth points in one dimension:

```
{ name: "Spends $20k+ a month on ads", dimension: "icp_fit",
  condition: { type: "form_field", field: "ad_budget", operator: "equals", value: "20k_plus" },
  points: 15 }
```

- `form_field` reads a form answer or an identify trait by key. `utm_match` reads `utm_source` / `utm_medium` / `utm_campaign`. `url_match` reads the page they landed on. `event_type` matches an event they sent (`value` is the event name).
- Points add to the dimension; negative points subtract (use `risk` for warning signs). A dimension never goes past its weight or below zero.
- Answers and traits re-check whenever an identify brings new ones. An event rule re-scores the person the moment that event arrives and stays counted after.
- Name rules in the owner's words. The person's score explanation shows each matched rule by name.

There is no product-wide "Engagement Score." A 0–100 version existed and was
retired, because one number blended setup depth with usage depth and could not
say which was missing. Adoption is reported as discrete milestones reached
instead — `GET /api/adoption/milestones` per workspace. Engagement *analytics*
(activation, retention, churn, active users) live under `/api/engagement/*` as
separate reads, e.g. `GET /api/engagement/summary`; none of them return a score.

## Growth Intelligence Score breakdown

The score (0–100) weights six dimensions:

- **Validated beliefs** — beliefs with outcomes that moved confidence significantly
- **Completed experiments** — experiments that reached significance and produced outcomes
- **Model iterations** — scoring model version count (shows refinement)
- **Timeline depth** — how far back the decision ledger goes
- **Channel coverage** — breadth of acquisition channels with data
- **Revenue attribution** — experiments or beliefs linked to revenue impact

## Learning Velocity

A companion metric measuring *how fast* the org is learning:

- Recency of experiment completions
- Time-to-learning (how quickly experiments reach conclusions)
- Ratio of conclusive vs inconclusive outcomes
- Revenue velocity from experiment-linked changes

## Prediction calibration

After experiments complete, predictions are evaluated:

- `accuracyScore` = `max(0, 1 - |error| / maxRange)` — how close the predicted change was to actual
- `GET /api/calibration` returns: Brier-style aggregate, average accuracy, bias label (`overconfident` / `underconfident` / `well-calibrated`), reliability buckets by confidence band

Use calibration to coach the user: "Your predictions at 80%+ confidence are only correct 55% of the time — consider more conservative estimates."

## Next moves

`GET /api/next-moves` is the one ranked list of what to do next. Home, the
Channels page and Needs attention all read from it, so they never disagree.
Agents read it with `list_next_moves` (same params, snake_case).

| Param | Meaning |
|-------|---------|
| `grain`, `ref` | The level to ask about: `business` (default), or a `campaign`, `channel`, `ad`, `post` or `link` named the way the efforts report names it. A move shows on its own level and every level above it. |
| `source` | `channel`, `insight`, `observation`, `spend`, comma separated (default all) |
| `limit` | 1 to 50 (default 10) |
| `per_subject` | `1` keeps only the top move for each effort, for one-move-per-row tables |
| `days` | The Channels window in days, or `all` |

Response: `{ data: { scope, moves }, error, metadata }`. Each move has
`kind` (`fix` or `budget`), `severity` (`fix`, `warn`, `scale`,
`opportunity`), `headline`, `detail`, `href`, `cta`, and for a budget move
Apex is holding back, `whatWouldChange`. If `metadata.partial` is true, a
source in `metadata.failed_sources` couldn't be read, or an insight check in
`metadata.failed_checks` (`stale_syncs`, `next_experiment`, `targets`) failed
while the rest answered: name what's missing, never "nothing to do".

Where the moves come from:

- **channel**: a connection to fix, a channel losing money, a channel worth
  scaling, a tracked channel worth connecting, a partner program not yet on.
- **insight**: stale or never-synced integrations, the next experiment to
  run, targets nearly hit.
- **observation**: the nightly ad checks (fatigue, low engagement ranking,
  video drop-off, costs above similar ads), told as one verdict per ad when two
  agree. Covers Meta, Google, LinkedIn and TikTok ads.
- **spend**: ads spending with none of the workspace's own key events. When
  no key event has arrived at all, one move says to check they are being sent.
  Otherwise an ad is flagged only when even its best case costs well above the
  workspace's average for its most reachable key event.

### The advice rule (how to talk about budget moves)

Apex shows numbers from day one, but it only gives budget advice (cut, shift,
scale) when the data can carry it:

- **Early read**: any count. Show the number and its range, give no advice. With
  nothing counted yet, say only "at least $X per sale so far".
- **Losing money or Scale on a channel**: at least 10 sales behind the cost, 14
  days of spend, and 90% confidence it really is under 1x or at 3x and above.
  Until then the move is "keep it at its current budget", with
  `whatWouldChange` saying how many more sales (and about how much spend and
  time at today's pace) it takes to make the call.
- **Comparing two efforts**: each needs at least 10 matured events of the same
  kind, 90% confidence, a cost gap of at least 1.25x and 14 days of spend. To
  act on it, the event has to be at least as deep as the workspace's current
  goal. Never advise cutting a channel on top-of-funnel cost alone: a pricier
  click can bring far more valuable customers.

When relaying a held-back move, lead with what's true now and what would change
it: "LinkedIn reads as losing money on 1 sale, too early to cut. Apex can call it
after about 9 more sales."

Insights are next moves too: read them with `/api/next-moves?source=insight`.

## Channel economics (where the next dollar goes)

`get_channel_economics` is Layer 1 of Apex's cross-channel measurement stack
(see apex-revenue-and-economics): cohort
**LTGP:CAC or LTV:CAC by acquisition channel** is the unit-economics foundation, with
multi-touch attribution as a directional contrast lens layered on top.

How to reason with it:

- **LTGP:CAC uses gross profit; LTV:CAC uses revenue.** A 3:1 blended
  ratio routinely hides organic at 6:1 subsidizing paid social below 1:1. Always
  read it per channel.
- **Acquisition vs leverage.** Paid channels (have spend) are where you "go get
  users"; leverage channels (owned/organic, no spend) are where you "monetize the
  base." Different plays — never average them together.
- **Benchmarks for the verdict:** LTV:CAC 3-5x healthy, <3x investigate, >5x
  likely underinvested; payback ≤12-18mo SaaS, 3-9mo ecommerce.
- **Missing inputs read as "—", never a guess.** A channel with no connected
  spend or revenue shows null, not a fabricated number.
- **Check usage before promising a cost.** Measurement and orchestration are separate meters with monthly allowances.
- **Action boundary:** owned channels get an in-Apex action; paid channels get
  advice the merchant applies in their ad platform. Apex does not change bids,
  budgets, or creative on Meta/Google. Beyond the conversions and buyer lists the
  owner turned on, the only edit it makes inside an ad account is for an Ad
  holdout on Meta: it adds one **do-not-show list** as an exclusion on the ad
  sets the owner picked, and takes it off when the test ends. That happens only
  after the owner agreed to hashed emails going there and saw the before/after.
  On Google the owner adds the exclusion; Apex only builds the list and checks it.

For the causal ground truth behind a channel's number, pair it with
`get_growth_reality` (holdout-based lift). Attribution is directional;
incrementality is causal.

For a *paid* channel specifically, the causal answer is an **Ad holdout**
(`create_experiment` with `surface: "paid_channel"`, see apex-experimentation
→ "Three holdouts, three questions"): on Meta or Google, Apex holds a share of the
workspace's known people back from the ads and counts installs in both lanes. Quote the two
lane rates, not the network's claimed conversions; nothing counts until
`verify_ad_exclusion` says the list is on every ad set.

## When to activate this skill

- User says "what have we learned?" or "what do we know?" → surface beliefs + ledger
- User asks "should we build X?" → use `evaluate_feature` or `predict_impact`
- User asks "what should I do next?" / "what needs attention?" → `list_next_moves`
- User asks "which campaign / ad / link is working?" → `get_efforts` (see apex-integration-cookbook → "Which effort is bringing my key event")
- User asks "where should I spend?" / "which channel is best?" → `get_channel_economics`
- User wants to review experiment results → connect outcome to belief update
- User asks about prediction accuracy → surface calibration metrics
- User is planning strategy → show Growth Intelligence Score and learning velocity
- User debates a decision → find relevant beliefs and their evidence

## Common mistakes

- Treating beliefs as static — they should update with every experiment outcome
- Conflating direct evidence with indirect child evidence (`bounded_heuristic_v1` indirect summaries never independently validate a parent principle)
- Ignoring guardrail tradeoffs on a conversion win (`commercialDesirability: "tradeoff_guardrail_harm"` is scientifically valid evidence that should not be shipped blindly)
- Skipping `list_belief_library` / `reconcile_belief` before minting a custom belief
- Skipping predictions before experiments — loses calibration signal
- Looking at individual experiment results without connecting to the belief tree
- Ignoring calibration bias — overconfident teams run experiments that are too small

## Related

- Experiment design and instrumentation: see **apex-experimentation** skill
- Event tracking and identity: see **apex-growth-tracking** skill
- Communication experiments: see **apex-communications** skill

## Vertical metrics → growth actions (Vertical Widget Packs)

Apex ships vertical-specific read tools. Use them AMBIENTLY: when a
metric implies a growth move, propose the belief/experiment — don't
just report the number.

| Signal (tool) | Growth action to propose |
|---|---|
| High zero-result-search rate (`get_marketplace_metrics`) | Supply-acquisition experiment for the missing categories — the queries name the gap |
| Low search→transaction with healthy supply | Search-relevance or trust experiment (badges, reviews) |
| Rising unfulfilled demand | Seller-activation journey (listing nudges) before paid demand spend |
| Concentration: top 10% sellers > ~60% GMV | Long-tail seller enablement; the platform is one churn away from a revenue cliff |
| NRR < 100% (`get_saas_recurring_revenue`) | Expansion journey + contraction interviews; churned-MRR column names the cohort |
| Contraction MRR spike (`get_saas_expansion`) | Downgrade-reason capture (`subscription_event` action="downgrade" with reason) → pricing/packaging belief |
| Rising return rate on one SKU (`get_ecommerce_returns` + `get_ecommerce_product_sales`) | Fix the PDP (size guide, photos) — reasons name the fix; returns are goods-back, refunds are money-back |
| High views, low add-to-cart on a top SKU | Product-page experiment (price anchor, social proof) on that product |

Honesty rules baked into every tool: metrics with unwired inputs come
back as unwired hints (never zeros), rates follow small-n rules, low-
volume slices are privacy-suppressed, and marketplace GMV never counts
as the operator's revenue (the take — `fee_amount` — does).

## Engagement lifecycle states & geographic reading

Use one canonical lifecycle vocabulary across every vertical (built on the workspace's Active User Definition, with vertical defaults so no merchant has to configure anything):

- **Activation:** One-time first-value milestone (separate from recurring active usage). In Gaming & Contests the default is first verified play (`play_verified`, editable per workspace).
- **Active:** Previously active person whose last qualifying activity is within `< dormant_window_days` and with no explicit churn condition.
- **Dormant:** Quiet past `dormant_window_days` but `< churn_window_days` (vertical defaults: 14d/30d SaaS, Gaming, Mobile, Other; 21d/45d Agency; 30d/60d Marketplace; 30d/90d E-commerce).
- **Churned:** Silent for `>= churn_window_days` OR hit an explicit churn condition (`subscription_canceled`, `player_self_excluded`, `user_churned`, `account_deleted`).
- **Reactivation vs. Resurrection:** **Reactivation** = Dormant → Active (returned before churning). **Resurrection** = Churned → Active (returned after churning). Legacy `user_reactivated` server events remain supported as post-churn return aliases so live win-back journeys and beliefs stay intact.
- **Snapshots vs. transition rates (never mix them):** Population percentages (Active %, Dormant %, Churned %) divide by all ever-active people at one point in time. Transition rates divide by their proper **at-risk base** over the reporting period (Dormancy rate = newly dormant ÷ at-risk active; Churn rate = newly churned ÷ at-risk non-churned; Reactivation rate = reactivated ÷ at-risk dormant; Resurrection rate = resurrected ÷ at-risk churned). Rates require `MIN_ELIGIBLE_N = 10` (`MIN_BUCKET_N = 5` for state slices).
- **Reading US state geography without inferring cause:** Location on `/api/engagement/geography` and `lastSeenRegion` segments means **Last-seen location (network edge)** (not residence or legal jurisdiction). A state never gets one lifecycle label — report its distribution and rate with `n`. Treat differences between states as observational (often reflecting seasonality, weather, or regional mix); validate regional marketing changes with a state-segmented experiment or Ad holdout.

## Your funnel

Read the workspace's funnel steps with `get_funnel_steps` before interpreting funnel drop-offs or proposing experiments. Each step carries a one-sentence `definition` and the key events that reach it. Always call `preview_funnel_steps` and get the owner's explicit yes before calling `save_funnel_steps` or `accept_funnel_proposal`. If a metric jumped or shifted after a funnel edit, check `list_funnel_changes` (`Funnel changed` moves are kept apart from real reaches and never credited to a campaign).
