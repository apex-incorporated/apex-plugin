---
name: apex-segments
description: Designs and checks Apex Segments, exclusions, channel reach and enrollment. Use for eligibility, targeting, paid play, company versus person scope, imported lists or a journey that may contact the wrong people.
---

# Who should hear from you?

Start read-only. Confirm the workspace, its word for a person, the intended environment and the reason to contact someone. Use `get_authoring_brief`, `list_segments`, `get_segment`, `get_schema`, `list_key_events` and `get_messaging_guardrails`. Inspect an existing rule before proposing a new one. An unavailable count is not zero.

## Design one rule the owner can explain

1. Describe **who enters**, **why now**, **who must stay out** and **what stops the messages**. Include a positive case, a near miss and someone who already finished. Use `get_key_event` to check conditions, not only the event's name.
2. Use a rules Segment for changing membership. A static list is a snapshot, not proof of continued eligibility. Don't import people, change consent or call an ad platform for a comparison.
3. Each `create_segment` or `update_segment` conditions group has `match` and `conditions`. Use the actual advertised fields. For a known mobile address and channel preference, the leaf is `{"reachable_on":"mobile_push"}`. A device address alone is not marketing consent. Leave suppression, opt-out, quiet hours, holdout, frequency limits and fresh opt-in checks in force.
4. For a company outcome, `{"verb":"has","key_event_id":"<id>","scope":"account"}` needs real linked accounts. A company reaching a Key Event is not every colleague taking the action. A different Segment does not stop a running journey. Check an account-scoped branch before each follow-up when a colleague's action should stop it.
5. Use `compare_segments` for descriptive differences. Report overlap, denominators, window and unknown inputs. Do not present a difference between members as an experiment result.

## Cash-play example

For a free player moving to a first paid entry, inspect paid eligibility and the workspace's actual **Paid entry** Key Event. A free entry does not qualify. Require the boolean `paid_eligible == true` on **every** route into a paid offer. A state exclusion, an imported list, a push token or a verification event alone is not sufficient. Never infer legal authorization to play. Never target losses. Do not send offers to self-excluded players or infer a fresh opt-in after a break.

Before a paid offer, check the entry Segment and the latest eligibility branch. Cover missing eligibility, false, a server override, prior completion, an opt-out and self-exclusion. Stop if the intended restriction cannot be expressed or demonstrated. Identity help and a required receipt are not a cash-play promotion.

## Check the saved result

- Read back the exact rule, membership evidence and environment. `simulate_inbox` with `include_drafts: true` checks possible paths, not actual device delivery. Walk each side of each branch, including people who leave during a Wait.
- `publish_journey` with `confirm_live: false` reviews a draft. An overlap or an eligibility warning deserves a decision, not a confirmation flag issued by the agent. An imported or historical match is not a live trigger.
- Default to future entrants. `start_people_already_in_segment` without confirmation previews an existing group. Only after the owner approves that specific count and scope may enrollment start. A Milestone's own enrollment choice is separate.
- Return the Segment and journey review links, counts checked, exclusions, unknowns and the proposed change. No automatic publication, ad audience sync or enrollment.
