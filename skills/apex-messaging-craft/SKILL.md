---
name: apex-messaging-craft
description: Write clear, human, brand-grounded copy for Apex across landing-page experiment variants, lifecycle emails, push and in-app notifications, and internal team sign-off walkthroughs. Use whenever authoring or editing customer-facing copy, A/B test headlines or CTAs, email or push drafts, or workspace walkthroughs for stakeholders.
---

# Apex Messaging Craft

Use `get_authoring_brief` in the confirmed workspace. For experiments, read `get_event_spec`, `list_key_events`, `list_belief_library`, `list_beliefs` and `plan_experiment` first. Name the real obstacle, the evidence for it and what one action would resolve it. A letter should be useful even if the experiment never wins.

## 1. Ground every word in the merchant's real world

Before writing a single headline, subject line, or notification:

1. **Read brand guardrails first — and offer to draft them if missing:** Check `.apex/brand-truth.md` (allowed facts and compliance boundaries), `.apex/brand-voice.md` (tone, idioms, phrasing rules), and `.apex/lexicon.md` (word rules) in the merchant's repo. If `.apex/brand-voice.md` or `.apex/brand-truth.md` does not exist yet, offer a quick, skippable upfront step before drafting the first email or experiment: synthesize a 1-page `.apex/brand-voice.md` and `.apex/brand-truth.md` right inside the merchant's Git repo from their codebase, live website, and top-performing synced social posts (`list_organic_posts({ sort: "views", limit: 20 })` or `sort: "engagement"`) for the owner to review and commit. Those 2 files are the minimum pair for messaging craft; if the merchant also wants to complete the workspace's **Set up experiment guardrails** checklist step, create all 5 files (`.apex/brand-truth.md`, `.apex/brand-voice.md`, `.apex/lexicon.md`, `.apex/experiment-rules.md`, and `.cursor/rules/apex-experiment-guardrails.mdc`) and run `record_guardrail_files({ repo_root })` after owner review. Keeping voice and truth in the merchant's repo stops both unverified claims and flat, robotic prose — with zero server-side compliance liability.
2. **Study the merchant's real voice via `list_organic_posts` + live site + repo:** Call `list_organic_posts({ sort: "views", limit: 20 })` (or `sort: "engagement"`) alongside inspecting the live website and repo. Real high-performing posts reveal the exact banter, customer stories, and phrasing that already resonate with their audience. Pull real offers, numbers, verified social proof, product screenshots/CDN imagery, and exact routes. Generic placeholder copy destroys trust.
3. **Universal privacy rule for social proof & named people (every vertical):** NEVER pull a real customer's name, email, location, purchase history, payout, or account details from private contact or event tables (`contacts`, `events`, `accounts`) into outbound marketing sent to *other* people. Only cite a real named person when that story is already publicly published by the merchant (`list_organic_posts`, public website testimonials, or explicitly approved entries in `.apex/brand-truth.md`) — and always keep drafts un-published and explicitly call out every named citation when asking the owner to review. Adapt social proof to the business's vertical:
   - **Gaming & Contests:** Public winner spotlights or monthly winner roundups sourced strictly from public social posts (`list_organic_posts`) plus aggregate verified play counts (never private player rows, never targeting losses).
   - **E-commerce & Marketplaces:** Aggregate bestseller counts, restock momentum, and verified public customer reviews.
   - **B2B SaaS, Finance & Healthcare:** Anonymized aggregate outcomes or explicitly approved public case studies only (zero customer names unless listed in `.apex/brand-truth.md`).
4. **Mirror the workspace's person noun:** Use the word the workspace uses (`Player`, `Customer`, `Member`, `Client`, `Lead`) instead of raw technical nouns like "end-user" or "contact."

## 2. Universal voice & persuasive craft rules

Write at a **7th–8th grade reading level**, the way a sharp founder or teammate explains something to a friend over coffee — staying strictly truthful without flattening into a cautious legal or SaaS memo:

- **Open in the customer's real moment, not a stiff template.** Lead with a vivid scene, feeling, or milestone from their world instead of robotic SaaS openers like `"Hi golfer, it looks like you..."` or `"Your account is ready."`
- **Use verified social proof and real outcomes.** Anchor persuasion in real, approved numbers, community stories, and proven angles from `.apex/brand-truth.md`, the live product, and top-performing `list_organic_posts` — never invent payouts, countdowns, or guarantees.
- **Test distinct emotional and identity hooks.** In A/B variants, contrast genuinely different human motivations (for example, friendly competition vs. quick personal win vs. social proof) while keeping the offer and facts honest.
- **Short, spoken sentences.** Read every line aloud. Aim for 15–20 words or fewer; split stacked clauses.
- **Use natural contractions.** `we'll`, `it's`, `don't`, `you're`, `that's`, `haven't`. Formal uncontracted prose feels stiff.
- **Concrete beats vague (only when verified in `.apex/brand-truth.md`).** Specific, true product details beat bland hype: `"2-click checkout"` beats `"seamless purchasing"`, and `"free to enter on your next par 3"` beats `"exciting rewards"` — never invent timing, payouts, KYC duration, or numbers that are not explicitly verified in `.apex/brand-truth.md` or the live product.
- **No AI-slop or marketing buzzwords.** Avoid `seamless`, `unlock`, `leverage`, `elevate`, `revolutionize`, `game-changer`, `holistic`, `robust`, `synergy`, `utilize`, and choppy em-dash fragments.
- **One clear goal per message.** Never ask the reader to do three unrelated things at once.

## 3. Craft standards by surface

### Landing-page experiment variants (`apex-experimentation`)
- **Test distinct angles, not synonyms.** Contrast a concrete, specific customer moment (e.g. `"Play for cash on your next par 3"`) against a broad claim (`"Win money playing golf"`). Skip timid `"Sign up"` vs. `"Get started"` swaps unless a belief specifically targets button copy.
- **Change one variable cleanly.** Preserve the page's existing typography, visual hierarchy, and brand tokens so the test measures the message rather than broken styling.
- **Verify both arms visually** using `?_apex_preview=control&_apex_exp=<id>` and `?_apex_preview=variant_a&_apex_exp=<id>` before asking the owner to launch.

### Lifecycle emails (`apex-communications`)
- **Use real visuals with visual rhythm.** Pair the workspace's active Communication Theme (`list_communication_themes`, `apply_communication_theme`) with verified public HTTPS hero imagery and mid-body app/product screenshots (`alt` text required) so key emails feel crafted in-house rather than plain-text drips.
- **Scannable hierarchy:** Clear subject -> hero visual -> one plain H1 -> 2-3 short paragraphs or a crisp 3-step list (with an optional mid-body product screenshot) -> one unmistakable primary CTA button.
- **Personalization:** `get_schema` establishes that a trait has arrived, not that everyone has it. Prefer no name in a short title. Test the missing case as well as the filled case. Use `{{first_name ?? "there"}}` only where the sentence still sounds natural.
- **Use the workspace's active custom link domain** (for example `https://play.brand.com/open-app` from `get_link_domain`) instead of legacy shared fallback hosts, and check Universal Link verification before promising direct app deep links.
- **Inspect `preview_communication({ communication_id, variant_key, version: "draft" })`** for each arm. Check missing links, `bareTokenWarnings`, contrast and the image list. A URL is not proof the image loads. Ask for an actual client check if the image or layout can't be inspected.

### Mobile push & in-app notifications (`apex-communications`, `apex-journeys`)
- **Plain text only.** Never paste HTML tags (`<p>`, `<strong>`) into `push_title`, `push_body`, `in_app_title`, or `in_app_body`.
- **Mobile-first length:** Keep titles under ~45 characters and bodies under ~110 characters so lock-screen banners never truncate the payoff.
- **Never use bare `{{first_name}}` in a short push title.** Either skip the name token or write an explicit fallback (`{{first_name ?? "Golfer"}}`) so blank profiles never read `"Your par-3 round starts now, !"`.
- **Contrast clean motivations in A/B tests:** Pair two distinct framings (for example utility/speed vs. live urgency/reward) and isolate push-only experiments on a `reachable_on: "mobile_push"` branch BEFORE sending email (never back-to-back with zero wait) so unreachable users don't dilute results.
- **Check every channel separately with `preview_communication`** so blank inbox rows, bare tokens, or missing tap URLs (`push_tap_url` / `in_app_tap_url`) are caught before review.

### Before asking for sign-off

For each message, write one sentence: "After [observed action], [who] gets [help] until [stop condition]." Then show Control and the proposed difference in the Apex review link. If changing the subject, hold the offer, audience and body fixed. If changing a push motivation, keep the destination and timing fixed. If changing channels, hold the creative fixed.

For identity verification, explain what is needed and where to resume. Do not promise timing, approval, prizes or paid access without proof. A service explanation is not permission to advertise a cash contest. Check the actual audience with apex-segments.

### Internal team & client sign-off walkthroughs (`apex-setup`)
When summarizing a newly built workspace for non-technical co-founders, creative directors, or clients:
- **Lead with actual status:** Separate existing live, paused, off, proposed and newly drafted items. Say what changed and what did not. Never claim an entire workspace is in draft without checking it.
- **Tell one chronological customer story**, not a dump of tool calls: discovery link → site experience/test → signup → automated follow-ups → repeat conversion → safety rails (holdout, quiet hours, daily caps).
- **Link every step to its real verified Apex screen** (appending `?workspace=<workspace_key>`) and live `_apex_preview` links so stakeholders can self-serve.
- **Close with role-specific review asks** (e.g. brand/creative checks on visuals and copy vs. founder sign-off on flows and go-live).

## 4. Pre-delivery gate

Before handing any draft to the owner:
1. Every factual claim matches the merchant's real site, repo, or `.apex/brand-truth.md`.
2. Copy reads naturally aloud at a 7th–8th grade level with zero banned AI-slop.
3. Every edited email, push, and inbox channel has been checked with `preview_communication` (or live `_apex_preview` on web).
4. Every communication, journey, milestone, and experiment stays in **draft** until the owner explicitly approves publishing.
