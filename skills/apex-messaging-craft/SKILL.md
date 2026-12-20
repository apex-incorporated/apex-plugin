---
name: apex-messaging-craft
description: Write clear, human, brand-grounded copy for Apex across landing-page experiment variants, lifecycle emails, push and in-app notifications, and internal team sign-off walkthroughs. Use whenever authoring or editing customer-facing copy, A/B test headlines or CTAs, email or push drafts, or workspace walkthroughs for stakeholders.
---

# Apex Messaging Craft

An experiment is only as strong as the copy inside its variants, and an Adaptive Journey only converts when its messages sound like a sharp human who understands the customer's world. Apply these standards before authoring copy for any Apex surface.

## 1. Ground every word in the merchant's real world

Before writing a single headline, subject line, or notification:

1. **Read brand guardrails first** when present: `.apex/brand-truth.md` (allowed facts), `.apex/brand-voice.md` (tone), `.apex/lexicon.md` (word rules). Never invent discounts, shipping promises, guarantees, or dates that aren't backed by the business.
2. **Mine the repo and live website:** Pull real offers, numbers, customer proof, pricing mechanics, product screenshots/CDN imagery, and exact routes. Generic placeholder copy destroys trust.
3. **Mirror the workspace's person noun:** Use the word the workspace uses (`Player`, `Customer`, `Member`, `Client`, `Lead`) instead of raw technical nouns like "end-user" or "contact."

## 2. Universal voice rules

Write at a **7th–8th grade reading level**, the way a sharp founder or teammate explains something to a friend over coffee:

- **Short, spoken sentences.** Read every line aloud. Aim for 15–20 words or fewer; split stacked clauses.
- **Use natural contractions.** `we'll`, `it's`, `don't`, `you're`, `that's`, `haven't`. Formal uncontracted prose feels stiff.
- **Concrete beats vague.** `"60-second ID check"` beats `"quick onboarding verification"`. `"$500 payout"` beats `"exciting rewards"`.
- **No AI-slop or marketing buzzwords.** Avoid `seamless`, `unlock`, `leverage`, `elevate`, `revolutionize`, `game-changer`, `holistic`, `robust`, `synergy`, `utilize`, and choppy em-dash fragments.
- **One clear goal per message.** Never ask the reader to do three unrelated things at once.

## 3. Craft standards by surface

### Landing-page experiment variants (`apex-experimentation`)
- **Test distinct angles, not synonyms.** Contrast a concrete, specific customer moment (e.g. `"Play for cash on your next par 3"`) against a broad claim (`"Win money playing golf"`). Skip timid `"Sign up"` vs. `"Get started"` swaps unless a belief specifically targets button copy.
- **Change one variable cleanly.** Preserve the page's existing typography, visual hierarchy, and brand tokens so the test measures the message rather than broken styling.
- **Verify both arms visually** using `?_apex_preview=control&_apex_exp=<id>` and `?_apex_preview=variant_a&_apex_exp=<id>` before asking the owner to launch.

### Lifecycle emails (`apex-communications`)
- **Use real visuals.** Pair the workspace's active Communication Theme (`list_communication_themes`) with verified public HTTPS site or product imagery (`alt` text required) so key emails feel crafted in-house rather than plain-text drips.
- **Scannable hierarchy:** Clear subject → hero visual → one plain H1 → 2–3 short paragraphs or a crisp 3-step list → one primary CTA button.
- **Use the workspace's active custom link domain** (e.g. `https://play.brand.com/open-app` from `get_link_domain`) instead of legacy shared fallback hosts.
- **Always inspect with `preview_communication({ version: "draft" })`** to confirm zero unresolved `{{tokens}}`, clean brand contrast, and loaded images.

### Mobile push & in-app notifications (`apex-communications`, `apex-journeys`)
- **Plain text only.** Never paste HTML tags (`<p>`, `<strong>`) into `push_title`, `push_body`, `in_app_title`, or `in_app_body`.
- **Mobile-first length:** Keep titles under ~45 characters and bodies under ~110 characters so lock-screen banners never truncate the payoff.
- **Contrast clean motivations in A/B tests:** Pair two distinct framings (e.g. utility/speed vs. live urgency/reward) and isolate push-only experiments on a `reachable_on: "mobile_push"` branch so unreachable users don't dilute results.
- **Check every channel separately with `preview_communication`** so blank inbox rows or missing tap URLs (`push_tap_url` / `in_app_tap_url`) are caught before review.

### Internal team & client sign-off walkthroughs (`apex-setup`)
When summarizing a newly built workspace for non-technical co-founders, creative directors, or clients:
- **Lead with safety:** State clearly in the opening lines that **everything is in draft mode and nothing is live yet**.
- **Tell one chronological customer story**, not a dump of tool calls: discovery link → site experience/test → signup → automated follow-ups → repeat conversion → safety rails (holdout, quiet hours, daily caps).
- **Link every step to its real verified Apex screen** (appending `?workspace=<workspace_key>`) and live `_apex_preview` links so stakeholders can self-serve.
- **Close with role-specific review asks** (e.g. brand/creative checks on visuals and copy vs. founder sign-off on flows and go-live).

## 4. Pre-delivery gate

Before handing any draft to the owner:
1. Every factual claim matches the merchant's real site, repo, or `.apex/brand-truth.md`.
2. Copy reads naturally aloud at a 7th–8th grade level with zero banned AI-slop.
3. Every edited email, push, and inbox channel has been checked with `preview_communication` (or live `_apex_preview` on web).
4. Every communication, journey, milestone, and experiment stays in **draft** until the owner explicitly approves publishing.
