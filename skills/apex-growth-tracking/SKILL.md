---
name: apex-growth-tracking
description: Instrument products with Apex — event naming, identity stitching, snippet vs SDK, and what to measure across the growth loop. Use when the user adds forms, auth, onboarding, billing, notifications, or any funnel touchpoint.
---

# Apex growth tracking

Apex ingests **events** and **identities** so experiments, attribution, and intelligence layers have signal. This skill covers **what to track**, **how to name events**, and **how to keep identity consistent** across anonymous and logged-in users.

## Website to download

Check `get_link_domain` and `list_apex_links` in the same workspace. Point the website's download button to the verified Apex Link. The snippet carries allowed stored campaign fields on tap and preserves the button's own parameters and fragment. A short-lived handoff needs a verified browser. Never copy a visitor cookie, build a handoff token, or add a clipboard write. A tap, an app open and a first install are separate events.

## Surfaces

| Surface | Role |
|---------|------|
| **Web SDK** — snippet (`/api/apex-js`) | Marketing sites — automatic attribution helpers, heartbeat, snippet-mode experiments, `apex.track` / `apex.identify` |
| **Mobile SDK** — Capacitor plugin | iOS / Android apps — install attribution, in-app purchases, device-level identifiers |
| **Server Events API** — `POST /api/v1/events` | Backends — Stripe webhooks, CRM milestones, scheduled jobs; SDK helpers `sendServerEvent` / `sendServerEvents`, MCP tool `send_server_event` |
| **npm SDK** (`@apex-inc/sdk`) | Apps and backends — `init`, `track`, `identify`, `trackForm`; batches to `POST /api/events`. Also exports `sendServerEvent` for the Server Events API flow |
| **MCP** | `track_event` (browser-style ingest), `send_server_event` (Server Events API with idempotency), `identify_user` |

## Event naming

- Check `get_event_spec` with the business's actual vertical and producer first. Keep canonical names such as `page_view`, `user_signed_up`, `trial_started`, `notification_clicked`. Govern genuinely custom snake_case events, don't invent alternate spellings.
- Include **context** in properties, not in the event name explosion: `track("ui_action", { action: "click", name: "Start trial", location: "pricing" })` vs dozens of `pricing_start_trial_clicked` events.
- For experiments, include **`experimentId`** and **`variant`** when the event is relevant to that exposure.

## Canonical attributes (the Schema)

Apex keeps a per-workspace **Schema** (data dictionary) of the attributes you send via `identify()` and `track()`. Every workspace ships with a **canonical attribute registry** in snake_case (`first_name`, `last_name`, `postal_code`, `created_at`, `plan`, `lifetime_value`, …). Emitting canonical names keeps templates clean and resolvable.

- **Prefer canonical snake_case trait names.** `identify("u_1", { first_name: "Ada", postal_code: "94105", picture: user.photoURL })` — not `firstName` / `zip`. Pass `name` and `picture` (or `avatar_url` / `photoURL`) when available at login so real profile photos render across Live activity, Live people, Known people, and Customers.
- **Aliases still resolve.** Apex maps common aliases onto canonical names automatically (`firstName`→`first_name`, `zip`→`postal_code`, `fname`→`first_name`), both in the variable catalog and at send time, so `{{first_name}}` works even if the payload used an alias. But sending canonical names avoids the mapping step and the "needs mapping" state.
- **Wired vs not.** A variable shows **green (wired)** once Apex has observed it in a real payload, **red (not wired)** until then. There's no way to mark something wired without data flowing — fire a real (or test) `identify`/`track` to light it up.
- **Map non-canonical fields.** If a workspace already sends `firstName`, use the `map_attribute` MCP tool (or the Schema settings page) to point it at `first_name`. Inspect the current Schema with `get_schema`.

## Identity stitching

When a user was anonymous and then becomes known (signup, login, checkout email):

- Call **`identify`** with a stable `userId` and pass **`traits.email`** when applicable.
- **Capacitor / Mobile apps**: call **`await Apex.identify({ email, userId })`** from `@apex-inc/capacitor-plugin` (or `@apex-inc/react-native`) where login succeeds and where an existing session restores on launch. If a shared web/Capacitor frontend loads `apex.js` alongside `@apex-inc/capacitor-plugin`, the latest `apex.js` automatically yields duplicate WebView auto-tracking and bridges `window.apex.track()` / `window.apex.identify()` onto the native plugin. Always run `npx cap sync` and verify on `/dashboard/debug/events` (Builds: `Beta` or `All`) that native `ios`/`android` events — not `in-app-webview` — are arriving. **Never** gate `Apex.initialize()`, `Apex.track()`, or `Apex.setConsent()` on Apple's ATT prompt (`requestTrackingAuthorization`) and **never** add `app.apex.inc` to `NSPrivacyTrackingDomains` (only `track.apex.inc` belongs there) — the plugin already handles ATT automatically and keeps first-party analytics flowing when Tracking is off. To verify `app_install` on TestFlight, delete and cleanly reinstall the app (updating over an existing install >7 days old intentionally suppresses `app_install`).
- **Server-side** `identify` (webhooks, API routes): pass **`traits.visitorId`** = value of the browser **`apex_vid`** cookie so the stitch links to the real marketing session. Without it, Apex may create a synthetic visitor disconnected from prior events.
- **Declined cookies, then sent a form or signed up**: the snippet, and under `requireConsent` the SDK's `trackForm` and `identify` with an email (plus `identify` in the React Native and Capacitor apps), still make them a person with the answers they gave. No browsing is joined, no ad click id is kept, and advertising is recorded as denied, so no ad platform hears about them. Do not build a workaround to "recover" those visits. See `/docs/concepts/consent`.
- **Sign-out**: call **`reset()`** from `@apex-inc/sdk` (or `window.apex.reset()` on snippet-only sites) in every logout handler. It starts the browser as a fresh anonymous visitor, so a shared computer does not credit the next person's visits to the last one. Without it, Apex still never merges two signed-in people; anonymous visits go to whoever signed in on that browser most recently.

## B2B accounts + groups (model the company, not just the seat)

For B2B, revenue belongs to the **account** (company), not the individual. Add a nested `account` object to the SAME `identify` you already call at login/signup:

```ts
identify(user.id, {
  email: user.email,
  account: { id: "acct_acme", name: "Acme Inc", plan: "enterprise", seat_count: 25 },
});
```

Apex upserts the Account, links the user as a member, and rolls every member's revenue into one account LTV (no double counting). `account.id` is required — Apex never infers the company from a shared email domain.

If your product has an intermediate org-unit layer (workspaces / teams / projects), assert it with `groups[]` on the same identify — the "model a team/workspace layer" recipe:

```ts
identify(user.id, {
  account: { id: "acct_acme", name: "Acme Inc" },
  groups: [
    { id: "ws_prod", name: "Production", kind: "workspace", role: "admin" },
    { id: "team_growth", name: "Growth Team", kind: "team", parent_id: "acct_acme" },
  ],
});
```

Each group becomes a sub-account of `parent_id` (defaults to `account.id`) and the user is linked to it. Read it back with `apex.accounts.list()` / `.subaccounts(id)` / `.people(id)` / `.contactGroups(contactId)` (SDK) or `list_accounts` / `list_sub_accounts` / `get_contact_groups` (MCP). Revenue lands on the billed account; a parent's LTV is its own counters, not the sum of children.

## What to measure by loop phase

- **Acquisition**: landing views, campaign params (UTM already captured by snippet where configured), signup started.
- **Activation**: key "aha" actions, onboarding step completion, time-to-value milestones.
- **Retention**: return sessions, habit metrics, feature usage depth.
- **Revenue**: checkout started, subscription created, invoice paid (often from server webhooks + `track`).

Prefer **one primary metric** per experiment or initiative; track secondary metrics as properties.

## Common mistakes

- **Too many unique event names** — hard to analyze and dashboard.
- **No identify** at conversion — cannot tie anonymous funnel to customer.
- **Missing visitorId** on server identify — breaks stitch to snippet session.
- **PII in event names** — never put email or names in the event string; use properties and follow privacy policy.

## SDK quick reference

```typescript
import { init, track, identify, trackForm } from "@apex-inc/sdk";

init({ workspaceKey: "your-workspace-key", apiUrl: "https://your-apex-host.com" });
track("step_completed", { step: 2, flow: "onboarding" });
identify("user_123", { email: "u@example.com", visitorId: req.cookies.get("apex_vid") });
```

**Signed sign-ins.** A browser or app `identify()` can't change an existing person unless the server signs it. In the sign-in handler: `const userHash = await signSignIn(process.env.APEX_SIGN_IN_SECRET!, email)` (secret from Settings → Workspace → Signed sign-ins), then pass `userHash` in the client's identify traits (snippet: third argument `{ userHash }`). Never put the secret, a server key, or a personal key in client or mobile code; apps use an app key (`apex_pk_…`). See `/docs/identity/signed-sign-ins`.

## Server Events API quick reference (MMP-085)

When the event originates server-side (webhooks, cron, CRM), prefer `sendServerEvent` over `init` + `track`:

```typescript
import { sendServerEvent, newIdempotencyKey } from "@apex-inc/sdk";

await sendServerEvent(
  { apiKey: process.env.APEX_API_KEY! }, // apex_sk_…
  { type: "order_placed", eventId: stripeEvent.id, email, country: order.country,
    data: { order_id: order.id, value: 99, currency: "USD", products: order.products } },
  { idempotencyKey: stripeEvent.id },
);
```

Or via MCP for agent-driven test calls:

```
send_server_event({
  type: "order_placed",
  email: "user@example.com",
  country: "US",
  data: { order_id: "sample-order-1", value: 99, currency: "USD" },
  test_mode: true,
  idempotency_key: "test-run-001"
})
```

## Contest money: entries in, prizes out

Apex records contest money only from a server key or a connected contest processor. Events from an app or browser count as activity, not money. Use `test_mode: true` for test calls. Never send the examples below as real entries or prizes.

- **An entry.** `contest_entered` with a `value` above 0 books a sale. When players fund the prizes and the operator keeps a fee, send the fee as `fee_amount`: the fee is the revenue. Without it the whole entry is. Either way `value` is **Handle**, what players paid, which is volume and never revenue. Send `contest_id` and `entry_id`: an entry is counted once however often it is sent, and a re-buy is a new `entry_id` with `is_rebuy: true`. A free entry (`value: 0`) books nothing and still counts as an entry.
- **A prize.** `contest_won` with `funded_by: "operator"` books a **player payout**, which lowers revenue. `"promotion"` is a promotional payout. A pool or sponsor prize costs the operator nothing. A prize that isn't cash (`prize_kind` other than `cash`) books only what it cost, sent as `reward_cost`. Without a cost the win is counted and its cost stays unknown. Give each award a stable `prize_id` as well as its delivery `event_id`.
- **A deposit.** `wallet_deposited` is the player's own money and is never revenue. Never put it, or `contest_won`, on a Revenue key event.
- **Net can be below zero.** A player who wins more than they paid has negative Net. Only the conversion and audience values Apex sends to ad platforms are floored at zero.
- **Attribution.** `get_efforts` splits lifetime Net Handle (buy-ins less refunds) and Net (revenue after refunds and player payouts) for players first known in the period under the chosen credit rule. `get_channel_economics` uses their acquisition channel. Payback is the first month cumulative Net per paying player covers CAC. Prizes won by free players reduce the return, not the payer count. `GET /api/revenue/summary` instead measures money moving during the period and includes `payoutsUsd`, `promoPayoutsUsd`, `handleUsd`, `grossHandleUsd` and `refundedHandleUsd`.
- **Words.** Prizes are **Player payouts**. Commission is **Partner payouts**. Never a bare "payouts" in a workspace that has both.
- **Ad platforms.** Paid entry sends are opt-in. With `send_value` enabled and a currency, the purchase value is the pooled `fee_amount` (even zero), otherwise the banked buy-in. Show the owner the preview before starting. A prize is never a purchase.

```
send_server_event({
  type: "contest_entered",
  end_user_id: "player-7",
  email: "player@example.com",
  test_mode: true,
  event_id: "c42-e7",
  data: { contest_id: "c42", entry_id: "e7", value: 10, currency: "USD" }
})
send_server_event({
  type: "contest_won",
  end_user_id: "player-7",
  email: "player@example.com",
  test_mode: true,
  event_id: "c42-prize-e7",
  data: { contest_id: "c42", entry_id: "e7", prize_id: "prize-42-1", value: 50, currency: "USD", funded_by: "operator", prize_kind: "cash" }
})
```

The test calls don't affect revenue. For real entries and prizes, those amounts would give $10 of Handle and -$40 of Net.

Confirm the final entries, refunds and prizes with an independent `contest_settled` statement. One player's `contest_completed` never settles the contest. Do not treat an accepted statement as proof of a partner transfer.

- **Reading Gaming & Contests economics:** Call `get_gaming_metrics` (views: `economics`, `contests`, `contest`, `player_health`, `player`) or SDK `contests.{economics, list, get, playerHealth, playerEconomics}`. Apex reports four canonical metrics: **GGR** (before promos & taxes), **Hold %** (`GGR ÷ Settled Net Handle`), **NGR** (`GGR − Promos − Taxes`, matching Home/Attribution `Revenue` / `Net`), and **Take Rate** (`Operator Fee Revenue ÷ Settled Net Handle`). Variable costs follow 3-tier non-double-counting priority: actual per-transaction fees/taxes/partner commissions win; optional owner-configured per-source schedules (`Settings → Attribution → Variable Cost Schedules`) fill gaps labeled `Estimated`; unknown costs are omitted rather than guessed. On individual players, **Player economics** (Handle, Prizes won, Net player result) stays separate from **Operator economics** (Attributed vs. Direct cashflow waterfall).
- **Changing Key Events safely:** Renaming or reordering a Key Event saves in one step with zero version change. Changing what reaches an actively used Key Event (`sources` or `entity_scope`) returns a non-mutating blast-radius preview from `update_key_event` (or SDK `keyEvents.previewChange`) showing every connected Journey, Segment, Experiment, Partner Program, Ad Send, and Accepted Funnel step plus prior-version stamp counts. Confirm with `confirm: true`, `preview_token`, and `historical_stamps: "keep_prior_versions"` (default — keeps earlier counts with a subtle version footnote) or `"recheck_against_new_rule"` (re-evaluates readable event history against the new rule).

## People Read — `GET /api/v1/people/{id}` (CPPE-008)

When an agent needs to inspect one human's identity across web visits, mobile installs, and contact records, call the People Read API. It returns the unified Person graph or `data: null` if the target is unknown.

```bash
curl "https://app.apex.inc/api/v1/people/$(printf %s 'user@example.com' | jq -rR @uri)" \
  -H "x-api-key: $APEX_API_KEY"
```

- Requires the `people:read` scope on the API key.
- Returns 200 with `data: null` (not 404) on unknown targets.
- Every successful read is audited as `person_read_v1`.
- Pair with `/dashboard/people/{personId}` in the Apex web app for a UI view of the same graph.

## Environment separation — same key everywhere

Use the **same `workspaceKey`** in Xcode, TestFlight, and the store. The phone files the build. Do not guess `staging.` / `qa.` / `dev.` hosts and do not set `environment` from `NODE_ENV`.

Four buckets:

- **Production** — hosts the merchant named live, plus App Store / Play production.
- **Beta** — TestFlight, Play closed tracks, vendor preview hosts Apex can prove, plus hosts they named as Beta.
- **Dev** — Xcode Run, Gradle DEBUG, sideloaded, localhost.
- **Unclassified** — we could not prove a bucket. This is never Production.

Every environment bills. Client-sent `environment` never makes money Production. On `send_server_event`, `environment: beta` or `dev` keeps the event out of revenue and ad platforms, and `consent: denied` keeps it from being forwarded. Pass `country` (ISO two-letter, from the order's address or the signup request's edge country): a backend sends from its own location, so Apex never guesses one, and under "ask only where the law requires it" a signup or lead with no country is held back from ad platforms (a sale with no country still goes). Do not create a second workspace. Name live hosts with `list_workspace_environments` / `set_workspace_environments` (or Foundations) before you trust the Production slice. Unmatched merchant hosts stay Unclassified. To clear the Unclassified Notice, name the host — do not add a second key and do not set `environment: production` on a server purchase to "fix" dollars. See `/docs/mobile/test-vs-production`.

Server events may send `environment` / `release_channel`. Missing stays Unclassified. Required for honesty, not required to ingest.

## SKAN conversion values (iOS)

Apple's SKAdNetwork postbacks carry a fine value 0–63 and a coarse value low / medium / high. Apex holds the workspace's meaning for those numbers on the iOS app as a **SKAN schema**, and the Capacitor plugin reads it on the device (`/api/mobile/skan/schema/resolve`, cached a day) and sets the conversion value for you as events fire. The workspace never types a 0–63 value in the normal path.

- **Read** it with `get_skan_schema`. `schema: null` means the workspace has not named its values; send them to Set up Apex → Mobile → "Say what Apple's numbers mean" (one question: which event means an install was worth it).
- **Write** it with `set_skan_schema` only when the owner asked for specific values. Nested keys are snake_case: `windows[].values[].{key_event_id, event_name, fine_value, coarse_value, lock_window}`. Prefer `key_event_id` from `list_key_events` on non-base rungs so Apple's taxonomy never couples to raw mobile event names (Apex resolves `key_event_id` to raw mobile events server-side on `/api/mobile/skan/schema/resolve`). Fine 0 is `app_install` and 1 is `app_open` — reserved. One value per key event or event per window; Apex returns `problems` with a path per fault on a bad schema.
- The setup step turns green when the schema maps the worth-it event. Do not mark it complete yourself.
- The SKAN page headline (`/dashboard/mobile/skan`) reads the schema back in the owner's words: "<n> iPhone installs Apple told us about · <n> were worth it". Postbacks on values you have not named show as one amber sentence, not a to-do list.

## Apple Ads installs (iOS)

Apple tells an iPhone app which Apple Ads campaign, ad group and keyword brought each install (Apple's AdServices token). The Apex app SDK reads it on first launch and Apex credits the install to Apple Ads (source `apple_ads`). This needs no Apple Ads connection and no tracking permission, so Apple Ads installs are already counted for any iPhone app on the SDK.

Connecting Apple Ads adds what the install record can't carry: campaign and keyword names, and daily spend per campaign, which makes cost per install real.

- **Who it's for.** Only workspaces with an iPhone app. Don't offer Apple Ads to a website-only or Android-only workspace.
- **Connect** with `connect_apple_ads`, in two calls. With no ids it returns Apex's public key. The owner pastes it into Apple Ads (Account Settings, then API) for an API user with the API Account Read Only role or higher, and Apple shows a client id, team id and key id. Call again with those three. Apex checks them live and returns yesterday's spend per campaign. If the API user sees more than one ad account, nothing is saved and `ad_accounts` lists them: ask the owner which, then call again with `ad_account_id`. Never invent ids. The private key never leaves Apex; don't ask the owner for one.
- **Read** installs per campaign and keyword with `get_source_performance` (`scope: "all"`, or `scope: "source", ref: "apple_ads"`). Not connected, campaigns and keywords show as Apple's numbers ("campaign 542370539") with no spend. Connected, they show names, spend and cost per install. These installs come from the app, not from clicks, so they sit beside the click counts rather than inside them.
- **Spend** syncs hourly into Attribution under the Apple Ads channel, like Meta and Google. Hand-entered Apple Ads spend stops counting once the connection is live, so nothing is counted twice.

## Data Sources & unified analytics

Apex tags every event with the **producer** it came from — a **Data Source** — derived server-side from `platform` + `surface` + (mobile) `bundleId` + `hostname`. The kinds: **Website** (one source; subdomains are a `hostname` dimension), **iOS** / **Android** (one per app), **Backend** (the Server Events API). `dataSourceId` + `hostname` are **reporting-only** dimensions — filter by them, never gate on them.

When the user asks "where does my data come from?", "which sources are live?", "web vs mobile split", or "which hostnames are busiest?", use the MCP tools:

- `list_data_sources` — registry + live status (live / listening / stalled / not-started).
- `create_data_source` — register a source before events arrive (e.g. Backend).
- `get_data_source_health` — diagnose a silent source.
- `get_analytics_sources` — per-source / per-platform / per-hostname breakdown over a range.
- `get_analytics_hostnames` — the hostname catalog.

The `apex://data-sources` resource exposes the same breakdown as a read-only snapshot.

## Ads, links and the people they bring

When the owner asks "what did this link bring me?", "which ad got me sign-ups?", or "how is LinkedIn doing?", call `get_source_performance`:

- `scope: "link", ref: "<slug>"` (or `handle/slug` for a partner's link), `scope: "campaign", ref: "<utm_campaign>"`, `scope: "source", ref: "linkedin"`, or `scope: "all"`.
- Add `compare: "previous"` for a before-and-after, `include_people: true` for who they are.
- A breakdown leaves out a figure it can't know (device and country are per click, ads have no Apex-side visitors). Don't read a missing figure as zero.

How a person is tied to an ad, strongest first:

1. **The exact ad on the click.** Each platform fills `apex_ad` with the ad's id when the owner adds one line to their ads. It is optional: one Apex Link per ad already credits each ad (point 3), so suggest the line only when two ads share a link. Apex does not show it in the dashboard. The line, by platform:
   - LinkedIn: `apex_ad={{AD_ID}}`, as a URL tracking parameter on the ad account or campaign.
   - Meta: `apex_ad={{ad.id}}`, in each ad's URL parameters.
   - Google Ads: `apex_ad={creative}`, in the account's Final URL suffix.
   - TikTok: `apex_ad=__CID__` (`__ADID_V2__` for Smart+). `__AID__` is the ad group, not the ad.
   - Microsoft Advertising: `apex_ad={AdId}`, in the account's Final URL suffix.
2. **LinkedIn `utm_content`**, when it holds an ad id Apex has synced.
3. **The link a single ad lands on.** Apex syncs each ad's landing URL and points the Apex Link at it (`list_apex_links` shows them as `platformAds`). When exactly one ad of one platform lands on a link, people who came through that link are credited to that ad.

An Apex Link with no tags still credits the people who came through it — recording the sending social network when tapped from a social app (including mobile in-app browsers that strip referrers), or `"Apex Link"` when there is no social sender. Never invent UTMs to make that work. For exact per-post numbers, still use one link per post per platform (or `create_apex_links_for_content`); when one link is reused across several posts, Apex separates networks at the tap, steps expired 24-hour Stories aside, and splits active same-network posts by daily activity (labeled `Estimated · shared link`) instead of double-counting.

## Related

- Experiments and variants: **apex-experimentation** skill.
- Programmatic experiment management: `@apex-inc/sdk` management client (`createManagementClient`) where available. Grouped by surface: `apex.experiments.*`, `apex.links.*`, `apex.keyEvents.*`, `apex.funnel.*`, `apex.conversions.*`, `apex.adoption.*`, `apex.communications.*`, `apex.partners.*`, `apex.mobile.skan.*`.

## Embedded Partner Referrals measurement

When a merchant embeds customer referrals inside their app or website (`<ApexPartnerShare />`, `useApexPartner`, `window.apex.partner.open()`, or `Apex.shareReferral()`):

- Track the 4 canonical Apex Spec events: `partner_prompt_viewed`, `partner_enrolled`, `partner_link_shared`, and `partner_portal_opened`.
- Embedded referral conversions are stamped `attributionSource: "embedded_customer_referral"` so Attribution and Beliefs separate customer referrals from creator/affiliate programs, paid ads, and organic social.
- Monitor the 6-stage funnel (`Prompt viewed -> Enrolled -> Shared -> Clicked -> Converted -> Paid`) and any **Accrued, waiting on Stripe** balances on `/dashboard/partners`.

## Your funnel

Events feed Key Events, and Key Events move each Person or Account through **Your funnel** (`get_funnel_steps`, `list_funnel_templates`). Never edit or accept a funnel without calling `preview_funnel_steps` first and waiting for the owner's explicit yes. Inspect past edits and who moved via `list_funnel_changes`.

Engagement is a separate definition. Check `get_wiring_status` before and after `set_engagement_analytics`. Use the owner's chosen Key Events for `qualifying_key_event_ids` and `activation_key_event_ids`. If Apex leaves one out, say why. Never drop a condition to count more activity.

## Multi-source commerce & product economics

When a workspace connects more than one billing or commerce platform (Shopify, Stripe, QuickBooks):

- Call `get_revenue_sources` first to inspect connected tools, detected overlap vs. separate-stream dollar evidence, QuickBooks Cash/Accrual basis, and per-SKU system-of-record ownership.
- Store sales and contest money count separately. A business with no billing connector may still have paid entries from its server. Check the reporting sources for the selected environment. A connection alone is not a second report. To preview a change, pass `contest_revenue_source` and `contest_environment` (`live`, `beta` or `dev`) to `set_revenue_source_of_truth` without `source_of_truth` or `confirm`. Show the totals and affected players. Only the organization owner can approve and apply it; never infer approval from an admin's preview.
- Use `set_connector_revenue_role` (always preview first, apply only with `confirm: true` after owner approval) to mark a secondary platform as `separate_stream` (e.g. Stripe memberships/wholesale alongside Shopify storefront — overlapping Shopify payments auto-dedupe) or `processor_mirror` (e.g. Stripe as Shopify's payment gateway or QuickBooks as an accounting mirror).
- Product sync is one-way pull from Shopify/Stripe. Use `list_product_costs` and `get_product_detail` to inspect Total COGS, Gross profit ($), Gross margin (%), price & cost history, buyers, and refunds. Direct current Shopify cost updates to Shopify Admin; use `set_product_cost` for Stripe SKUs (Stripe has no COGS field), off-platform SKUs, or historical effective-dated overrides.
- Prefer the order's actual `unit_cost`. Ask for cost per unit, never a guess. A standing cost fills gaps only. Don't backdate `effective_from` without evidence of the earlier price.
