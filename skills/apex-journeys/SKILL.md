---
name: apex-journeys
description: Help users design, audit, and ship Adaptive Journeys — multi-step lifecycle sequences with waits, branches, and exit rules. Use whenever the user mentions journeys, cart abandonment, onboarding sequences, drip campaigns, or asks to add/remove an exit rule. Always run alongside apex-communications for any cart-recovery, lifecycle, or sequence work.
---

# Apex Journeys (MCP)

An Adaptive Journey is a path, not a stack of messages. Start with `get_authoring_brief`, `get_journey_funnel_coverage`, `list_journeys` and `get_journey` in the confirmed workspace. Name who starts, the outcome, what stops each follow-up and the evidence for the timing. Reuse the path already doing the job.

The single hardest thing about journeys is **knowing when to stop**. The vast majority of lifecycle programs that look broken to end users are journeys that fired a "you forgot something" message after the user already came back. This skill makes exit rules a first-class concern.

## Branch on delivery options and wait for the right action

- For `create_segment` and `update_segment`, use `{ "reachable_on": "mobile_push" }` inside a conditions group. In `add_journey_branch`, use `condition: { kind: "reachable_on", channel: "mobile_push" }`, choose `when_true_comm_id`, and optionally `when_false_comm_id`. Choose channels that match the letters. An available device and no channel refusal are not permission to ignore any send rule.
- For `add_journey_step`, set `kind: "wait"`, `mode: "until_event"`, `deadline_iso: "P3D"` and exactly one of `event_name`, `key_event_id` or `trigger_contract_id`. Use the Key Event when conditions matter, such as a paid entry rather than any entry. Don't change the entry trigger to create a Wait. Check the event and deadline paths in the draft before review.
- Only a named administrator can grant a designated tester a reversible exception with `set_person_qa_limits({ person_id, exempt: true })`. Confirm the exact profile and owner approval first. Restore with `exempt: false`. This only skips positive daily and weekly Journey limits. Zero limits, quiet hours, permission, suppression, self-exclusion, holdout, eligibility and Nudge limits still apply. Never grant an exception to make a test pass.

## When to Activate

- User says "journey", "sequence", "drip", "lifecycle program", "cart abandonment", "abandoned cart recovery"
- User wants to chain multiple messages with delays between them
- User is editing or auditing exit rules
- User mentions branching on subject state (cart contents, plan tier, lifecycle stage)
- User just created a marketing communication and you sense it should be part of a sequence

## Tool Map

| Tool | When to use |
|---|---|
| `list_journeys` | Browse all journeys with their exit-rule counts. Start here for any audit or "what do I have?" question. |
| `get_journey` | Read full configuration for a specific journey (steps, exit rules, goal). |
| `list_journey_exits` | Read only the exit rules for one journey. Use when the user asks "what triggers an exit for this?" |
| `add_journey_exit` | Add an exit rule to a journey draft. Use when the user (or you proactively) decides a journey needs a new exit trigger. |
| `remove_journey_exit` | Remove an exit rule from a journey draft. |
| `set_journey_trigger` | What starts the journey: one event (`event_name`), or reaching a key event (`key_event_id`). A key event start counts every event that reaches it, from publish on; people found later in their history never start it. |
| `set_journey_goal` | Set what the journey aims at: a key event (`key_event_id`, preferred) or one event (`event_name`), reached within `window_days` (default 14). Calibrated impact and the tests inside the journey are judged on it. See apex-integration-cookbook -> "Nurture leads until they qualify". |
| `add_journey_step` | Insert a `wait` (`duration` or `until_event`), `send`, or `experiment`. At a fork, pass `after_step_id`. For an experiment set `comm_id`, `goal_key_event_id` or `goal_event_name`, `belief_id`, `hypothesis`, `prediction`, `runtime_days` and `min_sample_per_arm` from the plan. |
| `set_journey_experiment` | Convert an existing draft `send` step into an `experiment` step (or update its arms, belief, hypothesis, and optimization goal). Materializes a linked Draft Experiment on `/dashboard/experiments?status=draft` immediately. |
| `add_journey_branch` | Split the flow on one condition and send a different letter to each side. The condition is an attribute, reachability (`reachable_on: "mobile_push"`), an event (fired / not fired in a window), a key event (`key_event_reached` / `key_event_not_reached` with `key_event_id`, optional `window_days` and `scope: "account"`), or how they responded to the letter the journey just sent (`letter_opened` / `letter_clicked`, waiting `wait_days`, default 3). |
| `get_journey_funnel_coverage` | The funnel, which gaps have a journey, and every goal overlap: two things aiming at the same goal. Read it before creating a journey or a Milestone. |
| `publish_journey` | Dry-run first. It names any goal overlap and will not publish over one until the owner says to run both (`confirm_goal_overlap`). |
| `audit_journey_exits` | Sweep across all published marketing journeys and find ones missing purchase exits. Run this proactively when a user mentions journeys, cart recovery, or marketing programs. |
| `get_contact_cart` | Inspect a contact's current cart state to debug cart-recovery journeys or branch.condition evaluations. |

## Core Concepts to Convey

### A journey is just steps with edges

Follow the edges from the trigger through each `send`, `experiment`, `wait`, `branch`, `webhook` and `exit`. Duration waits use `duration_iso`. An event Wait can resume immediately for someone who already finished. Don't assume a webhook delays a message.

### Canonical journey architectures (never stack back-to-back sends)

Design every multi-channel journey so one person never receives an email and a push in the exact same millisecond:

1. **Onboarding Activation (linear with exit):**
   Trigger on signup, set the goal and its Exit Rule, then send a welcome. Wait until the Key Event (deadline P2D). Completion goes to Exit. Put a follow-up only on `arm: "deadline"` for someone still eligible. Base the deadline on stage velocity; do not invent urgency.
2. **Push-First Channel Fork (mobile apps):**
   Use `add_journey_branch` BEFORE sending, with `condition: {kind: "reachable_on", channel: "mobile_push"}`, `when_true_comm_id`, `when_false_comm_id`, `when_true_channels: ["mobile_push"]` and `when_false_channels: ["email"]`. Check permission and email availability separately. Use each returned `when_true_step_id` or `when_false_step_id` as the `step_id` for `set_journey_experiment`. Then insert the Wait with `after_step_id` set to the exact message ID. Use the new Wait's ID for its follow-up. Read back both paths.
   - True branch (push-reachable): `Push Experiment (mobile_push) -> Wait (P1D) -> Email Fallback Experiment (email) -> Exit`
   - False branch (no push token): `Email Experiment (email) -> Wait (P3D) -> Follow-up Email -> Exit`
   Putting `Send Email -> Branch (reachable_on: "mobile_push") -> Send Push` with zero `Wait` blasts push-enabled people on two channels at once and triggers the `back_to_back_sends` warning on `publish_journey` dry-run.
3. **Automatic draft `Send -> Experiment` upgrade:**
   Set the journey goal **before** adding variants. Adding one to a letter already on a never-published Send stages an Experiment. The new column starts as a copy: edit it, compare what the selected channel renders, check `journeySync.issues` and read back the linked draft ID. If the letter already had variants before attaching it, use an Experiment step explicitly. Clearing all variants restores the Send except for channel and holdout experiments. A running, paused or archived journey is not rewritten. For an already published host, follow the separate compete workflow in apex-experimentation.
4. **Regulated / real-money gaming gating:**
   Require boolean `paid_eligible == true` on every route into paid offers. Use a positive entry Segment, recheck before delayed offers, and keep self-exclusion and consent in force. Geography or verification alone is insufficient. No offers aimed at losses. See apex-segments.
   For a first paid entry use a conditioned Paid entry Key Event, not an unfiltered contest entry. Require no prior qualified reach at entry and exit on a qualified reach. `plan_experiment` can assess a `first_ever` claim, but journey goals and message experiments count qualifying events in the window. Targeting first-time players is not a lifetime-first metric. If that distinction matters, report the limitation before drafting.

### Mandatory pre-authoring & pre-handoff checklist (before asking the owner to publish)

**Before drafting steps or experiments:**
- **Pull the industry Apex Spec first:** Call `get_event_spec({ vertical })`, `list_key_events`, and `list_belief_library`. Check actual arrivals and conditions. A library belief is an untested candidate, not evidence. Don't use a bare event that includes free activity to judge paid entries.
- **Pull workspace historical beliefs before creating any Experiment step:** Call `list_beliefs` and `plan_experiment` to inspect what this workspace has already tested or proven (`sameClaimOnFile`, `relatedBeliefs`, `pastTests`, statistical `feasibility`), then attach the matching `belief_id` (or `adopt_belief`) to every `experiment` step.

**Before handing any draft to the owner for sign-off:**
1. **Dry-run first:** `publish_journey({ journey_id, confirm_live: false })` returns warnings and a `review_revision` when valid. Explain blockers separately from `back_to_back_sends`, `send_step_has_variants`, `missing_goal_exit_rule`, `bare_personal_token`, `identical_variant`, unheard events and goal overlaps. Don't publish a letter to clear a blocker without approval. Re-run after edits. Pass the exact reviewed revision with `confirm_live: true` only after separate launch approval. A changed revision needs a fresh review.
2. **Exit rules on every multi-step journey:** Confirm `list_journey_exits` includes the goal Key Event (and purchase/self-exclusion/cleared-cart exits where relevant) so early converters stop receiving follow-ups.
3. **Guardrails verified:** Call `get_messaging_guardrails` and confirm active daily/weekly caps, quiet hours, and global holdout.
4. **Every letter previewed:** `preview_communication({ communication_id, variant_key, version: "draft" })` for Control and every variant. Check each enabled channel and destinations. Repeat with missing optional fields. Use `{{first_name ?? "there"}}` or omit the name.
5. **14-day walkthrough:** Run `simulate_inbox` with `include_drafts: true` on each reachable and unreachable path, early completion, opt-out and holdout. This models possible paths, not every arm or proof of delivery. Check the saved graph and preview every arm separately.

### Exit Events are journey-level, not step-level

Exit Rules apply across the journey. A Milestone's own completion stops Nudges but allows its Celebration. Other exits and opt-outs still apply. Don't add a second completion exit that stops the Celebration.

Use `list_key_events` for the exact purchase outcome, then `add_journey_exit({ journey_id, key_event_id, label: "Purchased" })`. For a single event, resolve its ID with `list_trigger_contracts` and pass `trigger_contract_id` instead. The tool accepts neither an event name nor a custom guard. Never add an unconditional `cart_snapshot` exit: it would also stop on an item added. Use a verified cleared-cart outcome, or review the template's existing conditional rule.

When teaching users, this is the mental model:

> "A journey starts because something happened. An exit fires when the reason for the journey no longer exists."

### Branching on how they responded to a letter

"If they clicked the welcome letter, send the next step; if not, send a reminder" is one call:

```
add_journey_branch({ journey_id, after_step_id: "<the welcome send>",
  condition: { kind: "letter_clicked", wait_days: 2 },
  when_true_comm_id: "<next step letter>", when_false_comm_id: "<reminder>" })
```

- It goes right after the send it is about. Without `after_step_id` it goes after the step that leads into the exit, which has to be that send.
- The journey waits up to `wait_days` for the click, then takes the other side. Both sides then continue where the flow went before.
- Prefer `letter_clicked`. Mail apps preload images, so opens overcount and someone who never read it can take the "opened" side.
- Push reports opens and dismissals, not clicks, so `letter_clicked` after a push is refused.
- A branch on whether they did something on the site (booked, paid) is `event_fired` / `event_not_fired`, not a letter branch. If doing it should end the journey, that's an exit rule instead.
- When the thing they did is one of the workspace's key events (`list_key_events`), branch on `key_event_reached` with its `key_event_id` instead of the raw event name. It counts the same people Attribution counts, with the key event's conditions applied. `scope: "account"` asks whether anyone at their company reached it. The same condition works in `create_segment`.

### Send-time gate is authoritative

Send and Experiment steps check received exit events before delivery. A late or missing event cannot stop a letter already sent. Confirm event timing, identity and the actual exit in History before claiming suppression.

### Two things aiming at the same goal

Two journeys can start differently and still aim at a deposit. One can start at sign-up and the other after a free contest. That doesn't prove the same person will get two letters. A tracking-only Adoption Milestone adds none.

Apex compares goals by the events behind them, so a journey that aims at a key event matches one that names the same event. It reports three kinds:

- `same_goal`: two Adaptive Journeys (or two Adoption Milestones) aim at the same thing.
- `milestone_and_journey`: an Adoption Milestone finishes on what an Adaptive Journey aims at.
- `milestone_is_funnel_step`: an Adoption Milestone finishes on a step of the funnel. A funnel step is the job of a journey from the step before it (`create_journey_from_funnel_gap`), not a Milestone.

Where you see them:

- `get_journey_funnel_coverage` lists every overlap in the workspace, with the journey and Milestone ids.
- `publish_journey` names the overlaps of the journey you are publishing on its dry-run.
- `create_adoption_milestone` and `compose_adoption_milestone` return them as `warnings`.

A Milestone on a funnel step is turned around, not only warned about. `create_adoption_milestone`, `compose_adoption_milestone` and `update_adoption_milestone` refuse it and reply with the journey for that step: the id of the one that already covers it, or the `create_journey_from_funnel_gap` call that builds it. Use the journey. Pass `confirm_funnel_step: true` only after the owner said they want the Milestone too.

An overlap is the owner's call, never yours. Tell them which two aim at the same thing and ask: keep one (pause or archive the other), or run both on purpose. A live `publish_journey` over an overlap is refused until you pass `confirm_goal_overlap: true`, and you only pass that after they said to run both.

Sharing a start is different and usually fine: several Adoption Milestones start on sign-up and each watches a different finish.

### Preview the next 14 days together

`simulate_inbox` is read-only. Start with `{}` for the workspace's funnel presets, available letters and schedules. Then try `events: [{event_name: "user_signed_up", day_offset: 0}, {event_name: "order_placed", day_offset: 1}]` with optional `properties`, `traits`, `minute_offset` and `include_drafts`. A real profile (`contact_id`) needs workspace admin access. Example profiles default to all channels reachable; pass `available_channels` (e.g. `{ mobile_push: false }`), `opted_out_channels`, `marketing_opt_out`, or `in_global_holdout` to test unreachable channels, opt-outs, and global holdout on example profiles.

`proposals: [{communication_id: "receipt", on_event: "order_placed", day_offset: 0}]` means the app would request that receipt when the order arrives. Omit `on_event` for a proposed one-off. A template alone isn't proof of a send. A Milestone and its journey count once.

Distinguish confirmed history, scheduled sends, conditional letters and proposals. Name any channel that would wait or skip, its reason and retry time, and the assumptions in `notes`. The owner can open **Communications → Preview 14 days**.

The preview compares eligible marketing letters with each other and with confirmed sends from before activation. Shared goals never stop or delay delivery. The warning window is 48 hours by default. `set_messaging_guardrails` accepts `goal_warning_hours` (1 to 336, or null for off). Receipts and unconfirmed attempts don't create a warning.

### When someone has self-excluded

Use `simulate_inbox` with `events: [{event_name: "player_self_excluded", day_offset: 0}, {event_name: "player_reinstated", day_offset: 2}]`. Check a promotion and a required receipt during that break. This is a preview, not permission to change the person's choices.

`self_excluded` stops marketing across channels, including broadcasts. A genuine transactional receipt can still arrive. Never relabel an offer or infer a return from a resubscribe, import, false trait or date. Only a verified server return or an explicit workspace-admin action ends the break. Other opt-outs stand. Check **Consent** on the profile for pending ad-list removal.

### Send limits a workspace starts with

Before publishing, read `get_messaging_guardrails` and explain the active limits, holdout and optional quiet hours. A copy over a limit is skipped, not sent later. Receipts and password resets bypass marketing limits.

In a new workspace, channel and Nudge limits start off. `suggestedLimits` names the suggestions the owner hasn't accepted. The preview warns about these numbers without changing delivery:

- 2 emails and 2 pushes a day per person, and 7 of each a week. In-app is 5 a day and 20 a week.
- 1 Milestone Nudge a day per person, across every Adoption Milestone.

Only after the owner explicitly chooses a limit, send `confirm_limits: true` together with `channel_limits_enabled: true`, `nudge_cap_per_day`, or both. Copying `defaults`, resetting other fields or completing setup isn't approval. A review refusal is not permission to retry as confirmed. Existing workspaces keep their settings.

Quiet hours are optional. In a new workspace they run from 9 PM to 8 AM for email and push. Apex uses the recipient's time when known, otherwise the configured fallback (initially `America/New_York`). `quiet_hours: {enabled: false}` turns the window off.

If any reachable channel is quiet, the whole marketing letter waits, including its Inbox copy. The same step checks stop rules, opt-outs, limits and the holdout again at opening time. A `send.held` in History or `send_held` in a dry run gives the time and zone, not a skipped or failed send.

Explain the timing before publishing: a receipt due alongside an offer goes out once, even when the offer waits. Apex never jumps over a Wait, Branch or webhook. A one-hour Wait after an offer held until 8 AM puts the receipt at 9 AM. Never treat a skipped letter as ignored: its Engagement Branch ends as `not_sent`. A missing send record means Apex couldn't verify the send.

With `countEachChannel: true`, a full email allowance doesn't stop an in-app copy. Mobile and web share the push allowance; if just one fits, the first eligible push on the letter goes out. Older workspaces keep their own numbers and original counting: only the first reachable channel is checked. Inbox uses the email limit and browser push uses the in-app limit.

Show the difference between the active rules and `defaults` before using `set_messaging_guardrails`. Only change what the owner approves. `channel_limits_enabled: false` pauses channel limits without erasing the numbers. `nudge_cap_per_day: null` turns off the separate Nudge limit. `reset_to_defaults` applies recommendations but never switches counting. Pass `confirm_per_channel_counting: true` only when the owner has reviewed how deliveries could change and explicitly agreed to switch.

Recent entries and History show the decision, including partial sends. The audit's `skippedChannels` says why: `daily_cap_exceeded`, `frequency_cap_exceeded` (the weekly limit) or `nudge_cap_exceeded`.

### Counters that prove it works

`/api/journeys/[id]/calibrated-impact` exposes:

- `triggered_exposed_exited_before_send` counts exits before the first message. Zero can mean no one qualified, no event arrived or the rule missed them.
- `converted_exposed_messaged` counts conversions among people sent a message. It is not a denominator.
- `messagedLift` describes the messaged subset, which can differ from people who never got the message.

For incremental impact use the assigned groups including non-recipients, with uncertainty, sample size and holdout coverage. A messaged-only comparison cannot establish causality.

## Tool Invocation Order

### "Set up cart abandonment recovery"

This is the canonical journey-skill workflow. **Always involve apex-communications** for the payloads.

```
1. list_journeys → check if a cart-recovery journey already exists
2. Inspect funnel gaps and the workspace's purchase Key Event. Reuse existing coverage.
3. With approval, draft the path and letters using apex-communications. Verify each cart destination.
4. Stop on a qualified purchase or a verified empty cart. Never treat checkout started as paid.
5. list_journey_exits to confirm. Simulate added, cleared, purchased and still open carts.
6. Check the installed tracking helpers and actual item counts before proposing new wiring.
```

### "Send new installers a first letter" (mobile-install-nudge)

The first install letter is a seeded template, not a journey to author from scratch. It starts on `app_install`, waits 24 hours, leaves the moment the person signs up, and sends one letter over push and email with an Apex Link back into the app.

```
1. get_setup_state → the Mobile Measurement step "first-letter" says whether the workspace can reach installers at all
   (push keys or a verified sender). If neither: stop and send them to Set up Apex. publish_journey refuses
   a letter it cannot deliver; do not work around that.
2. list_journeys → is a mobile-install-nudge journey already there? Turning it on twice sends two letters.
3. create_journey_from_template({ template_id: "mobile-install-nudge" }) → a draft with the trigger, wait,
   exit and send already in place. Do not add_journey_step; review with get_journey.
4. An install does not prove current permission, a usable token, email or marketing consent. Check each.
5. Validate with confirm_live: false. After check_live_tests and owner approval, use the reviewed
   review_revision to publish. Sends bill the communications meter.
```

The setup step in the dashboard does steps 1–5 in one click with a reach preview; prefer sending the owner there when they are not in the editor.

### "Start the people already in the segment too"

A journey that starts when someone joins a segment starts only people who join from now on. Editing the segment's rules, changing a key event, or importing people adds them to the segment but starts nobody.

```
1. start_people_already_in_segment({ journey_id }) without confirm → the count of who would start.
   Tell the owner that number in plain words.
2. Only after they say yes: start_people_already_in_segment({ journey_id, confirm: true }).
   They start within a minute, once each. Nobody the journey ran for in the last 90 days starts again.
3. On an approved draft, publish_journey({ journey_id, confirm_live: true, review_revision, who_starts: "everyone_already_in" }) does
   both at once. Ask first; the default is from now on.
4. A Milestone's journey refuses: the Milestone's own "Who starts" choice decides.
```

### "Clean up journeys we don't use"

```
1. list_journeys → name each journey and whether it is live, paused, or a draft. Ask which to retire.
2. archive_journey({ journey_id }) for each one they picked. It stops new people from starting;
   people already in it finish. History is kept and it can be restored from the Journeys page.
   If it is live or a test is measuring it, the tool stops and asks. Do not pass
   confirm_live_journey unless they picked an out.
3. A draft that was never published cannot be archived. Only pass delete_draft:true if they said
   delete it.
4. Letters nothing sends any more: archive_communication({ communication_id }) for each one they
   picked. If a published journey still sends it, the tool names the journey and stops. Archive
   or repoint that journey first. Only pass confirm_journey_refs:true if they said archive anyway.
```

### "Audit my journeys for missing exits"

```
1. audit_journey_exits(active_only=true)
2. For each missing_purchase_exit row: walk the user through add_journey_exit
3. Re-run audit_journey_exits to confirm all journeys are green
```

### "Why didn't this user get my cart-recovery push?"

```
1. get_contact_cart(contact_id=...) → check current cart state (itemCount, lastEventId)
2. If cart.itemCount === 0, check History for the exit. An empty cart alone is not proof.
3. If cart still has items, get_journey(journey_id) and verify the wait duration + exit rules
4. Check calibrated-impact for triggered_exposed_exited_before_send count
```

### "Add a new exit condition to onboarding"

```
1. list_journeys → find the onboarding journey id
2. list_journey_exits(journey_id) → see what already exits
3. Find the matching Key Event with list_key_events; otherwise resolve a single event with list_trigger_contracts.
4. After draft approval: add_journey_exit({ journey_id, key_event_id, label: "Finished setup" })
```

## Proactive Behavior

### When the user creates a marketing or lifecycle communication

After helping a user generate a single communication, ask whether it's part of a sequence:

> "This 'cart abandoned' push is a single send. Most cart-recovery programs are a sequence: push at 30 min → email at 2 hr → final reminder at 24 hr. Want me to wire this as a journey so it doesn't fire for users who already bought?"

### When the user mentions a wait, delay, or "after X hours"

For each delayed follow-up, identify what would make that message stale. A Wait that leads only to Exit needs no extra rule.

> "I set up the journey with a 1-hour wait before the next message. Before we publish, let me add exit rules so we stop messaging anyone whose cart is purchased or cleared during that hour."

### When auditing existing programs

Run `audit_journey_exits` proactively at the start of any conversation about journeys, marketing programs, or cart abandonment. If anything returns missing, surface it before doing anything else.

### When staging a messaging A/B test on a draft journey

Never publish a letter or Adaptive Journey to make a draft test visible. Follow the never-published workflow above, verify the step and linked draft on `/dashboard/experiments?status=draft`, and resolve any `journeySync.issues` before handing off.

### When the user asks "should I send this?"

If the answer involves a wait, the real question is "what should stop this from sending?" Reframe the conversation toward exit rules.

## Common Mistakes to Catch

| Mistake | What to say |
|---|---|
| Cart-recovery journey with no exit on purchase | "Use the shop's qualified purchase Key Event. Otherwise a buyer may get another reminder." |
| `wait.fixed` for cart abandonment | "Use `wait.until_event` with a deadline. That way the wait ends as soon as the user comes back, not on a fixed timer." |
| Unconditional exit on `cart_snapshot` | "This stops on any cart change. Verify the empty-cart rule before publishing." |
| Same exit rule on multiple journeys, hand-managed | "Apex doesn't share exit rules across journeys, but the underlying event matches the same. Each journey gets its own copy — that's fine." |
| Disabling all exit rules to "always send" | "If you want to always send, remove the wait. Don't disable exits and keep the wait — you'll re-create the original problem." |
| A second journey or Milestone with the same goal | "Both aim at a deposit. You can run both. Let's preview what one player would get before publishing." |
| Passing `confirm_goal_overlap` to get a publish through | "Publish stopped because another journey aims at the same goal. That is the owner's decision, so ask before publishing both." |

## Glossary

- **AdaptiveJourney**: A draft/published journey with steps and exit rules.
- **ExitEventRule**: One rule on `journey.exitEvents`. Has `eventName`, optional `guard` predicate, `description`, `enabled`.
- **JourneyExecutionPointer**: Server-side record of an in-flight execution for one contact.
- **wait.until_event**: A wait step that ends when a named event fires (or a deadline expires).
- **branch.condition**: A step that routes execution based on a predicate over subject attributes (e.g., `cart.itemCount >= 2`).
- **Send-time gate**: The authoritative re-check that runs immediately before any send step.

## Parameter casing

All Apex tool parameters are **snake_case** (`journey_id`, `trigger_contract_id`,
`rule_id`, `when_true_comm_id`, `field_path`) — the same convention as event
names and traits. Discover trigger-contract ids with `list_trigger_contracts`
before calling `set_journey_trigger`. (camelCase is also accepted as a fallback,
but snake_case is canonical and what the schemas advertise.)

## Resources

- `list_journeys` and `get_journey` show the saved graph and exit rules. `apex://skills/apex-journeys` contains this guide.

## See Also

- **apex-communications** — for the per-message payloads (subject, body, channel) the journey fires
- **apex-growth-tracking** — for the `apex.trackCart` SDK helpers that emit the events journeys consume and exit on
- **apex-experimentation** — to A/B test variants within a journey step
