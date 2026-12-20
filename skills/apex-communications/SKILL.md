---
name: apex-communications
description: Craft high-craft, bespoke Adaptive Journeys, Lifecycle Emails, and low-noise Adoption Milestones in Apex using the workspace's real codebase routes, product screenshots/images, brand logo, socials, and Communication Theme. Use when designing onboarding, trial/usage conversion, expansion, win-back, or product adoption emails and journeys.
---

# Craft High-Quality Journeys, Emails, and Adoption Milestones

Generic SaaS drip templates ("7 days left in your trial!", broken `/app` links, text-only walls) destroy trust. Because you can read both the merchant's repository AND their Apex workspace via MCP, every letter and journey you draft should look like it was crafted in-house by their best designer and founder.

## 1. Audit brand identity, theme, and funnel first
Before writing a single subject line:
1. Call `get_brand_settings` to verify `companyName`, `logoUrl`, `websiteUrl`, `appUrl`, brand colors, and `socialLinks` are filled in. If the repo has a logo, brand colors, or social links missing from Apex, offer to update them with `set_brand_settings` so every email header and footer automatically renders their real brand and socials.
2. Call `list_communication_themes` to check the workspace's active Communication Theme (`theme_compact`, `theme_editorial`, or custom). Apply a consistent Theme across every email in a journey (`apply_communication_theme`) rather than hand-styling each letter separately.
3. Call `get_journey_funnel_coverage` and `preview_funnel_stage_bundle` to inspect the full Integrative Lifecycle Canvas (`Events -> Key Events -> Funnel Stages -> Stage Velocity -> Adaptive Journeys -> Inline Comms -> At-Risk Early Save & Advocacy Loops`), uncovered stage gaps, and existing Adoption Milestones. Use `get_journey_funnel_coverage`'s Events → Key Events wiring and stage velocity readouts to diagnose where people stall before drafting messages.

### Check push and inbox separately

Read `get_communication` before editing. Compare Control with each variant. Missing fields inherit; a blank is an explicit choice. With `edit_communication`, change only the requested `push_title`, `push_body`, `in_app_title` or `in_app_body`. Set `variant_key` only to change that variant. Set shared `push_tap_url` and `in_app_tap_url` on Control. Keep relative paths relative. Use `preview_communication` with `version: "draft"` and optional `merge_data` to check each channel's rendered copy and tap destination. Never invent missing order or account IDs. Preview does not send or publish.

## 2. Pull real product context from the codebase
Read the merchant's actual repo and live website so every message is grounded in reality:
- **Exact pricing & conversion motion:** Never write "7-day free trial ending" for a usage-based free tier, or "click Subscribe" for a sales-assisted enterprise workflow. Match the real model (`self-serve`, `hybrid`, `sales-assisted`, `transaction`, `two-sided`).
- **Real deep links & routes:** Use the exact routes from the app's router (e.g. `{{app_url}}/experiments`, `{{app_url}}/settings/billing`, `/contests`, `/pricing`) — never guess generic paths.
- **Product visuals & screenshots:** Look for real product visuals, illustrations, or marketing screenshots in the repo (`public/`, `assets/`, OpenGraph/demo visuals) or help the owner generate crisp product imagery and upload it into the email image block so each key lifecycle email has one strong, on-brand visual focal point.

## 3. Separate lifecycle stages from calm Adoption Milestones
- **Lifecycle stage moves** (`Signed up -> Activated -> Customer -> Expanded`, plus `Churn -> Customer`) belong to **Funnel Adaptive Journeys** (`apply_funnel_stage_bundle` or `create_journey_from_funnel_gap`) with automatic downstream exits wired so no customer ever gets nudged after they already converted.
- **Adoption Milestones stay calm and low-noise:**
  - Never blast new signups with 10+ blind `days_since_signup` nudges across pillars they haven't touched.
  - Default secondary pillars to **Track-Only** (powers Adoption Health and Sales cues with zero automated emails).
  - Use **intent-triggered (`event_not_fired`)** nudges only when a user started a workflow and paused midway (e.g. created an experiment without launching it, viewed a report without exporting it, or activated 14 days ago without inviting a teammate).

## 4. Draft first, review in Apex, publish only after explicit approval
- Edit each communication's subject, preheader, blocks, and real deep-link CTAs with `edit_communication` (or `create_communication`).
- Follow the **apex-messaging-craft** skill for voice, visual composition, and channel craft: 7th–8th grade spoken tone, contractions, zero AI-slop, real CDN imagery with `alt` text, plain-text-only `push_body`/`in_app_body`, active custom link domain CTAs, and mandatory `preview_communication` verification across every enabled channel.
- **Never auto-publish** any communication or journey (`publish_communication`, `publish_journey`). Hand the owner a crisp summary and the direct Apex UI link for every draft so they can inspect light/dark mode previews and approve before going live.
