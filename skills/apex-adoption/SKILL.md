---
name: apex-adoption
description: Help users set up Apex Adoption — one Milestone per feature, one Adaptive Journey when they want letters (Nudge and/or Celebration), hours or days, unique Communications, and two stills. Use when they mention product adoption, activation letters, "people who haven't tried X", or feature adoption. A Milestone is NOT a Target.
---

# Apex Adoption (MCP)

Start with `get_authoring_brief`, `get_journey_funnel_coverage`, `list_adoption_milestones` and `get_adoption_milestone`. Reuse a matching finish. Verify it actually arrives for the right person or account. Do not create another Milestone just because its completion event is missing.

Adoption tracks whether each person has finished a Milestone. Every Milestone rides **one Adaptive Journey**:

```
Trigger: signed up (or the anchor)
  Wait until they finish
    on event    → Celebration Send → Exit   (or Exit if no letter)
    on deadline → Nudge Send → Exit         (or Exit if just-track)
```

Just-track (`scaffold: "none"`) is that same Adaptive Journey with no letters on it. Apex makes it as soon as the Milestone has a finish, so it shows up in `list_journeys` and in goal overlaps like any other. Add letters to it later; do not make a second one.

Do **not** clone two templates. Do **not** create a second live Adaptive Journey for the same Milestone.

## Words

- **Milestone** — they finished one thing. Not a Target (that is an aggregate number by a date).
- **Nudge** — the letter when they have not finished yet.
- **Celebration** — the letter when they finish.
- **Adaptive Journey** — the graph those letters ride.
- **Communication** — the letter on a Send.
- **Segment** — a saved Customers rule, only if they check save.
- **Not yet / Done** — picture labels, not objects.

Do not say reminder, congratulations, clock, or watch list as names they see.

## Core idea

- A Milestone is **This person** unless they set **Anyone here**. Absent `finish_when` = This person. Existing rows stay This person until they flip them.
- **This person** — only that person finishes. Their letters stay theirs.
- **Anyone here** — first person on the same **Account** (`identify({ account: { id } })`) finishes it for the company. Leftover Nudges stop for the others. **Only the person who did it gets the Celebration.** Trait finishes stay This person.
- Company facts (snippet live, SSO, billing) → Anyone here. Person skills (ran a report, invited a teammate) → This person.
- `update_adoption_milestone` can flip a live event Milestone. Flipping to Anyone here backfills leftover Nudges for Accounts that already have a doer. A teammate who joins later inherits Done.
- Hours or days from signup (or the anchor). `0` is right away. 1 hour is not right away.
- New Milestones default to **from now on** (`enroll_mode: "future"`). Do not publish a short clock on everyone already here (`enroll_mode: "all"`).
- Each Send gets its **own** Communication. Never reuse `comm-adoption-nudge` or `comm-adoption-celebration`.
- Extra Nudges are more hours or days on the deadline arm (duration Wait + Send). One lift for the protocol.
- Completing the Milestone stops leftover Nudges (exit rule on the done event).
- Celebration Send is holdout-exempt. Nudge honors holdout, opt-out, and the Nudge cap.
- Every Nudge on a Milestone journey is a setup reminder (Celebrations are not). People turn them all off with one switch (`setupRemindersOptOut`) from the Unsubscribe link, the hosted preferences page, or `apex.preferences.update`. Nothing to wire. Do not tell a merchant to build a per-Milestone unsubscribe.
- Already finished when the Wait starts → event arm. Do not sit to the deadline and Nudge.

Name live hosts (`list_workspace_environments` / `set_workspace_environments` or Foundations) before you trust Production numbers. Unmatched hosts stay Unclassified.

## When to Activate

- "Nudge people who signed up but never ran their first report."
- "Which features are people not finishing?"
- "Set up activation letters."

## Tool Map

| Tool | When to use |
|---|---|
| `list_adoption_milestones` | See the current Milestones |
| `get_adoption_milestone` | Inspect one |
| `create_adoption_milestone` | Define a Milestone (just-track unless they compose) |
| `compose_adoption_milestone` | Create a Milestone and stamp **one** Adaptive Journey |
| `update_adoption_milestone` | Change priority / order / hours or days / on-off / `finish_when` |
| `reorder_adoption_milestones` | Sequence for the Path funnel |
| `delete_adoption_milestone` | Remove a Milestone |
| `get_adoption_metrics` | Funnel + one lift number |
| `get_adoption_user_progress` | One person's Path (Not yet / Started / Done) |
| `get_adoption_account_progress` | One company's Path: who finished, how many are still Not yet |
| `attach_adoption_milestone_still` | Attach Not yet or Done |
| `list_adoption_milestone_stills` | List those two pictures |
| `recapture_adoption_milestone_stills` | Capture from public pages on a named host |
| `edit_communication` / `set_journey_send` | Write the letter on an existing Send |
| `publish_journey` | Go live after preview |
| `add_journey_step` | Hand-built Adaptive Journey only. Prefer compose. |

Read-only summary: `apex://adoption`.

## Compose

`compose_adoption_milestone` with `scaffold`:

- `both` (default) — Nudge + Celebration
- `nudge` — deadline letter only
- `celebration` — finish letter only
- `none` — just-track

Returns one `journey_id` (also `nudge_journey_id` for old callers) and each Send as `{ role, step_id, comm_id }`. `celebration_journey_id` is null on new rows. For `none`, `journey_id` is the just-track journey and `sends` is empty.

Params: `action_label`, `gap_hours` or `gap_days`, `nudge_clocks` (each hours or days), `save_not_yet_segment`, `save_done_segment`, `enroll_mode`, `finish_when` (`this_person` or `anyone_here`; event finishes only).

Always pass `active: false`, `enroll_mode: "future"` and an explicit `scaffold` on a new draft. Preview every letter, including each `variant_key`, and walk the finish, deadline and already-finished paths. A Nudge experiment is still a Nudge; a Celebration experiment is still a Celebration. When a Milestone owns a journey, **publishing that journey turns the Milestone on**. Never publish to preview. Review with `publish_journey` and `confirm_live: false`. Only with approval for those exact recipients and letters, repeat with `confirm_live: true` and `review_revision`. Existing people require their own explicit enrollment choice.

Do not `add_journey_step` send on a compose-built path. Point the existing Send with `set_journey_send`.

## Stills

Two pictures: **Not yet** (empty screen) and **Done** (finished). The owner or agent attaches. No Apex default stills. Apex cannot sign into their product.

**Public page** (anyone can open it):

- Capture on the card, or `recapture_adoption_milestone_stills` on a **named workspace host**. Not localhost. A login wall writes nothing.
- Or the CLI without a login file.

**Signed-in product** (almost every SaaS moment) — Playwright on THEIR machine:

1. Save a login file they already have from their tests, or:
   `npx playwright codegen --save-storage .apex/auth.json https://app.theirproduct.com`
2. Sit both screens:
   ```
   npx @apex-inc/mcp-server screenshot --milestone <id> --state not_yet --url https://app.theirproduct.com/reports --storage-state .apex/auth.json
   npx @apex-inc/mcp-server screenshot --milestone <id> --state done --url https://app.theirproduct.com/reports --storage-state .apex/auth.json
   ```
3. Do not send the login file to Apex. Only the picture uploads.
4. If they already have a PNG, `attach_adoption_milestone_still`.

Do not use hosted recapture for a login wall.

## Push Enabled

Check `get_event_spec` and the installed mobile plugin first. If the workspace supports `push_enabled`, use `adopted_when_kind: "event"`, `event_name: "push_enabled"`, `finish_when: "this_person"` and keep the Milestone off for review. The event means the person granted permission. It isn't permission to market to them. `push_permission_denied` is a refusal, not completion. The server's `has_push_token` means there's a current address for that build. Don't set it through identify, synthesize events on launch, or use address presence as consent. For a message, check `reachable_on` and keep all delivery rules.

## Hand-built Adaptive Journey

Only when they are not using compose:

1. `create_journey` → `set_journey_trigger`
2. `add_journey_step` `kind=wait` `mode=until_event` with `deadline_iso` and one of `event_name`, `key_event_id` or `trigger_contract_id`. This leaves the entry rule in place.
3. `add_journey_step` `kind=send` `arm=event` or `arm=deadline`
4. `set_journey_send` if the Send already exists

## Tool Invocation Order

### "Nudge people who haven't run their first report"
1. `list_adoption_milestones`
2. `compose_adoption_milestone` with `scaffold: "nudge"`, `enroll_mode: "future"`, hours or days. Leave `active` off.
3. Preview the Communication. Show the review link and stop. The approved journey publish turns on the Milestone.

### "Celebrate when they start their first experiment"
1. `compose_adoption_milestone` `scaffold: "celebration"` (or `both` if they also want a Nudge).
2. Preview and wait for approval. Do not scaffold a Celebration on an event that already has a published operator letter. Pass `scaffold: "nudge"`.

### "Just track — no letter"
1. `compose_adoption_milestone` `scaffold: "none"`.

### "First person at the company finishes it for everyone"
1. Event finish only. Pass `finish_when: "anyone_here"` on compose, or `update_adoption_milestone` on a live row.
2. Company facts (snippet, SSO, billing) — not person skills.
3. A flip on a live row backfills leftover Nudges. Use `get_adoption_account_progress` for the company report.

### "Save not-yet as a Segment"
Pass `save_not_yet_segment: true` (and/or `save_done_segment`) on compose. Names: `Not yet: {name}` / `Done: {name}`. Completing drops them from not-yet. The Adaptive Journey watch list stays private if they do not check this.

### "Put pictures on a Milestone"
Public page → `recapture_adoption_milestone_stills`. Signed-in page → CLI with `--storage-state` (recipe under Stills). Already have a PNG → `attach_adoption_milestone_still`.

## Funnel Adaptive Journey vs. Adoption Milestone (choose the right object)

Before creating an Adoption Milestone, pull the industry Apex Spec (`get_event_spec({ vertical })`, `list_key_events`) and workspace beliefs (`list_beliefs`, `list_belief_library`) so every milestone tracks canonical vertical habit events rather than ad-hoc names, and draw the clean boundary between core funnel progression and feature/habit adoption:

- **Funnel stage moves** (for example `Signed up -> Verified -> First paid entry`, or `Trial -> Paid`) belong to a **Funnel Adaptive Journey** (`create_journey_from_funnel_gap` or `apply_funnel_stage_bundle`) with `experiment` steps and goal exit rules.
- **Feature and habit adoption** (for example `Push enabled`, `First invite sent`, `Connected first integration`, `Ran first report`) belongs to **`compose_adoption_milestone`**.
- **Default secondary pillars to Track-Only (`scaffold: "none"`):** Track every meaningful habit so Adoption Health and Sales/operator cues stay accurate, without blasting new signups with overlapping automated nudges across pillars they have not touched yet. Turn on a Nudge only for the 1-2 highest-leverage habits, or use intent-triggered nudges when someone started a workflow and stalled.

## Is the finish already covered?

Before you add a Milestone, check that nothing else already aims at its finish. Two things waiting on the same event both write to the same person.

- An **Adaptive Journey already aims at it** (`milestone_and_journey`). A journey whose goal is that event, or a key event that event reaches, is already working on it. A Milestone with a Nudge on top means two letters about one thing.
- **It is already a step in the funnel** (`milestone_is_funnel_step`). The funnel owns the main path: signed up, activated, paid. Moving someone to a funnel step is the job of an Adaptive Journey from the step before it. Milestones are for things worth a Nudge that are not funnel steps: ran a report, invited a teammate, turned on SSO.
- **Another Milestone finishes on it** (`same_goal`). Reuse that row.

`create_adoption_milestone` and `compose_adoption_milestone` return these as `warnings`, and `update_adoption_milestone` returns them as `goalOverlaps` when you change the finish or turn it on. `get_journey_funnel_coverage` lists every overlap in the workspace. Read them before you go on. Tell the owner which two aim at the same thing and let them pick: keep one, or run both on purpose. Do not turn a Milestone on over a warning they have not seen.

### A finish that is a funnel step is not made

Apex does more than warn about this one. `create_adoption_milestone` and `compose_adoption_milestone` make nothing, and `update_adoption_milestone` changes nothing when it would set such a finish or turn such a Milestone on. The reply starts "Not created" or "Not changed" and hands you the Adaptive Journey for that step:

- **One already covers it.** The reply gives its id. Read it with `get_journey` and tell the owner it is already doing this job.
- **None does yet.** The reply gives the `create_journey_from_funnel_gap` call, with `from_key_event_id` (the step before) and `to_key_event_id` (the step). It builds a draft.
- **It is the first step in the funnel.** Nothing leads to it, so there is no journey to offer.

Take the journey unless the owner wants the Milestone as well. Ask them. If they do, call again with `confirm_funnel_step: true`. Never pass it on your own: a Milestone that repeats a funnel step is a second thing nudging people toward a step the funnel already counts.

## Guardrails

- Milestones start OFF.
- Never call a Milestone a Target or a goal.
- Unique Communications. Never reuse the shared catalog letter ids.
- Do not publish a short clock on everyone already here.
- Do not publish Website is talking / Send from your own domain / Started your first experiment / Connected your first integration unless they ask — those are Apex's own product drafts.
- Capture fail never writes a still.

## Your funnel

Adoption Milestones sit inside the steps of **Your funnel** (`get_funnel_steps`). Read each step's one-sentence `definition` before attaching a milestone or wiring a key event to a step, and always preview (`preview_funnel_steps`) and get the owner's yes before saving funnel changes.
