---
name: apex-communications
description: Craft high-craft, bespoke Adaptive Journeys, Lifecycle Emails, and low-noise Adoption Milestones in Apex using the workspace's real codebase routes, product screenshots/images, brand logo, socials, and Communication Theme. Use when designing onboarding, trial/usage conversion, expansion, win-back, or product adoption emails and journeys.
---

# Craft High-Quality Journeys, Emails, and Adoption Milestones

Start with `get_authoring_brief({ goal })`. Identify the recipient, what just happened, the one next action, and when this message would no longer help. If the repo, brand facts or device evidence aren't accessible, ask for the missing evidence. Never claim a link or image worked by reading a URL.

## 1. Pull the industry Apex Spec, historical beliefs, brand identity, and funnel first
Before writing a single subject line:
1. **Pull the industry Apex Spec & workspace beliefs first:** Call `get_event_spec({ vertical })`, `list_key_events`, `list_belief_library`, and `list_beliefs` so every trigger, goal, and A/B test variant builds on canonical vertical events, canonical industry beliefs, and what this workspace has already learned from past experiments (never duplicate or ignore historical beliefs when adding variants to test).
2. Call `get_brand_settings` to verify `companyName`, `logoUrl`, `websiteUrl`, `appUrl`, brand colors, and `socialLinks` are filled in. If the repo has a logo, brand colors, or social links missing from Apex, offer to update them with `set_brand_settings` so every email header and footer automatically renders their real brand and socials. Also call `list_organic_posts({ sort: "views", limit: 20 })` (or `sort: "engagement"`) alongside the live website and repo for real brand tone and already-public customer stories (never pull private customer names or activity from contact/event tables into marketing sent to other people). If `.apex/brand-voice.md` or `.apex/brand-truth.md` is missing from the merchant's repo, offer a quick, skippable step to draft both in Git for founder review before writing the first email or push (and mention the full 5-file `record_guardrail_files` set when finishing experiment guardrails).
3. Check `list_communication_themes` (and any `themeDrift` warnings from `get_authoring_brief`). Every workspace inherits the Organization Default Theme unless a multi-workspace org explicitly creates a workspace theme. In single-workspace orgs, edit the shared brand theme directly (never mint workspace copies). In multi-workspace orgs, editing an inherited org theme requires either `scope: "org"` (updates every inheriting workspace) or explicit `fork_for_workspace: true`. Draft emails inherit edits to their linked Theme live while published emails stay pinned until published. Keep one consistent default Theme across lifecycle emails; only use per-email overrides or `apply_communication_theme` for an explicit request.
4. Call `get_journey_funnel_coverage`, `compare_segments`, and `preview_funnel_stage_bundle` to inspect where people drop off, which segments convert best, uncovered funnel stage gaps, and existing Adoption Milestones before drafting messages.
5. Call `get_link_domain` so every CTA button and push tap URL uses the workspace's active custom link domain (for example `https://play.brand.com/open-app?matchupId=...`) instead of fallback shared hosts, and confirm Apple Universal Links (`applinks:<host>`) / Android App Links are verified before promising direct in-app routing.
6. Inspect `get_schema` for observed traits. One profile is not a fill rate. Omit optional names or use a fallback such as `{{first_name ?? "there"}}`. Preview once without optional fields and again with safe example values. Keep personal data out of the handoff.

### Check push and inbox separately

Read `get_communication` before editing. Compare Control with each variant. Missing fields inherit; a blank is an explicit choice. With `edit_communication`, change only the requested `push_title`, `push_body`, `in_app_title` or `in_app_body`. Set `variant_key` only to change that variant. Set shared `push_tap_url` and `in_app_tap_url` on Control. Keep relative paths relative. Use `preview_communication` with `version: "draft"` and optional `merge_data` to check each channel's rendered copy, tap destination, and `bareTokenWarnings`. Never invent missing order or account IDs. Preview does not send or publish.

### Scoped in-app Inbox notifications

Read `get_inbox_settings` before authoring multi-workspace or B2B in-app notifications, and update the workspace default with `set_inbox_settings` (`default_scope`: `"user"`, `"account"`, or `"sub_account"`, plus optional `scope_attribute_key`). Override individual letters with `inbox_scope` (`"inherit"`, `"user"`, `"account"`, or `"sub_account"`) on `create_communication` or `edit_communication`, and test scoped inbox or push delivery with `scope_id` on `send_test_communication`. Read and clear state is personal to each user; if a multi-workspace user receives a scoped alert without an explicit `scope_id`, Apex falls back to person-wide visibility and records a warning rather than guessing.

## 2. Pull real product visuals and context from the codebase and live site
Read the merchant's actual repo and live website so every message feels designed in-house:
- **Exact pricing & conversion motion:** Never write "7-day free trial ending" for a usage-based free tier, or "click Subscribe" for a sales-assisted enterprise workflow. Match the real model (`self-serve`, `hybrid`, `sales-assisted`, `transaction`, `two-sided`).
- **Real deep links & routes:** Use the exact routes from the app's router (for example `{{app_url}}/experiments`, `{{app_url}}/settings/billing`, `/contests`, `/pricing`) and active custom link domain URLs from `get_link_domain`. Never guess generic paths.
- **Visual asset mining & multi-image email rhythm:** Pull verified public HTTPS hero imagery AND mid-body product/app screenshots from the merchant's live site CDN, repo (`public/`, `assets/`), or uploaded brand assets (with descriptive `alt` text on every image). Pair 1 clear H1, scannable short blocks, 1 hero visual + optional mid-body product visual showing the exact screen the reader will land on, and 1 unmistakable primary CTA button.

## 3. Separate lifecycle stages from calm Adoption Milestones
- **Lifecycle stage moves** (`Signed up -> Activated -> Customer -> Expanded`, plus `Churn -> Customer`) belong to **Funnel Adaptive Journeys** (`apply_funnel_stage_bundle` or `create_journey_from_funnel_gap`) with automatic downstream exits wired so no customer ever gets nudged after they already converted.
- **Adoption Milestones stay calm and low-noise:**
  - Never blast new signups with 10+ blind `days_since_signup` nudges across pillars they haven't touched.
  - Default secondary pillars to **Track-Only** (powers Adoption Health and Sales cues with zero automated emails).
  - Use **intent-triggered (`event_not_fired`)** nudges only when a user started a workflow and paused midway (for example created an experiment without launching it, viewed a report without exporting it, or activated 14 days ago without inviting a teammate).

## 4. Draft first, review in Apex, publish only after explicit approval
- Edit each communication's subject, preheader, blocks, and real deep-link CTAs with `edit_communication` (or `create_communication`).
- **Draft experiments:** Read `plan_experiment` and set the journey goal first. Adding a variant to a letter on a never-published Send stages a linked draft experiment. The clone is not a meaningful variant until edited. Check `journeySync.issues`, `get_journey` and the linked draft before claiming success. Preview each `communication_id` and `variant_key` in both draft and published views. No differences on the chosen channel means no experiment to run. Removing all variants restores a plain Send except for channel and holdout experiments. For a published host, only with approval use `publish_communication` with the `communication_id` and `intent: "compete"`; activation is separate.
- Follow the **apex-messaging-craft** skill for voice, visual composition, and channel craft: 7th-8th grade spoken tone, contractions, zero AI-slop, real CDN imagery with `alt` text, merge-tag fallbacks on every personal token, plain-text-only `push_body`/`in_app_body`, active custom link domain CTAs, and mandatory `preview_communication` verification across every enabled channel.
- **Never auto-publish** any communication or journey (`publish_communication`, `publish_journey`). Hand the owner a crisp summary and the direct Apex UI link for every draft so they can inspect light/dark mode previews and approve before going live.
