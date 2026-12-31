---
name: apex-integration-cookbook
description: Recipes for integrating Apex into products — SDK wiring, form tracking, auth/signup events, Stripe lifecycle, communication triggers, and event naming conventions. Use when the user is adding Apex tracking to their product or wiring events to communications and experiments.
---

# Apex integration cookbook (SDK)

Start with `get_authoring_brief` in the confirmed workspace. Use `get_event_spec` for the real industry, producer and field shapes. Read actual arrivals before writing new tracking. Use the focused playbooks for Segments, Attribution and Campaigns, Mobile Measurement, Partner Network, or revenue and economics. This cookbook connects them to the SDK.

## Existing website snippet

Confirm the workspace, then use `audit_workspace_adoption` for one read-only preflight. Use a verified Apex Link as a normal download anchor. The snippet handles allowed campaign attribution; do not read cookies or build a custom redirect. Keep website landings and store destinations separate.

For a code experiment on a plain site, call `await window.apex.getVariant("exp_signup")` after `apex:ready` (or immediately if the function already exists). Render the matching arm. Apex handles holdout and exposure automatically. Browser lookup cannot set the first HTML. For a server-rendered first paint, use server-side assignment.

## SDK setup

```typescript
import { init, track, identify, trackForm, shutdown } from "@apex-inc/sdk";

init({
  workspaceKey: "YOUR_WORKSPACE_KEY",
  apiUrl: "https://your-apex-url",  // optional, defaults to relative /api
  flushInterval: 10000,              // ms between batch sends (default: 10s)
  flushAt: 20,                       // batch size trigger (default: 20)
  debug: false                       // log events to console
});
```

Events are batched and sent to `POST /api/events` automatically. Call `flush()` before page unload if needed, or `shutdown()` to stop tracking.

## Recipe 1: Signup and authentication

```typescript
// On signup
track("user_signed_up", { method: "email", plan: "free" });
identify(user.id, {
  email: user.email,
  name: user.name,
  visitorId: getCookie("apex_vid")  // stitch to pre-signup browsing
});

// On login
track("login", { method: "google" });
identify(user.id, { email: user.email });
```

The `visitorId` trait links the anonymous marketing session to the authenticated user. Without it, pre-signup attribution is lost.

## Recipe 2: Onboarding funnel

```typescript
track("onboarding_step_completed", { step: "connect_data_source", stepNumber: 2, totalSteps: 5 });
track("onboarding_completed", { timeToComplete: elapsedMs });
```

Events like `onboarding_completed` automatically match to active tenant communications when the trigger system is wired.

## Recipe 3: Stripe subscription lifecycle (canonical `subscription_event`)

Use authenticated server events. The Spec also supports discrete subscription events; use one representation per business change. For the MRR envelope use `subscription_event` with `action` (`start`, `renew`, `upgrade`, `downgrade`, `cancel`, `reactivate`, `trial_convert`) and the recurring amount after the change plus `period_type` (`monthly`, `annual`, `quarterly`, `weekly`) for MRR-bearing actions.

```typescript
// In your Stripe webhook handler (server transport via sendServerEvent)
await sendServerEvent(
  { apiKey: process.env.APEX_API_KEY! }, // apex_sk_...
  {
    type: "subscription_event",
    email: customer.email,
    endUserId: customer.id,
    data: {
      product_id: "pro_monthly",
      action: "start",
      amount: 99,
      period_type: "monthly",
      currency: "USD",
      seat_count: 5,
    },
  },
  { idempotencyKey: stripeEvent.id },
);
```

For cancellation use `action: "cancel"` and the actual reason. Check `get_revenue_sources` before supplementing a connected billing feed. Never assume two reports are two charges.

## Recipe 4: Feature usage

```typescript
track("feature_used", { feature: "export_report", format: "csv" });
track("milestone_reached", { milestone: "first_experiment_completed" });
```

Use one event name with a `feature` property — not dozens of unique event names.

## Recipe 5: Form tracking (shortcut)

```typescript
trackForm({
  email: formData.email,
  formId: "contact-form",
  action: "demo_request",
  fields: { company: formData.company, role: formData.role }
});
```

`trackForm` fires `form_submit` + `identify` in one call.

## Recipe 6: Server-side events (Server Events API)

For backend events (webhooks, cron jobs, CRM milestones), use the **Server Events API**: `sendServerEvent` / `sendServerEvents` from `@apex-inc/sdk`. This is the canonical replacement for raw `fetch()` calls to `/api/events`.

```typescript
import { sendServerEvent, newIdempotencyKey } from "@apex-inc/sdk";

// Stripe / backend checkout webhook example (money truth = order_placed)
await sendServerEvent(
  { apiKey: process.env.APEX_API_KEY! }, // apex_sk_…
  {
    type: "order_placed",
    email: customer.email,
    visitorId: cookieJar.get("apex_vid"), // optional but improves stitching
    data: { value: invoice.amount_paid / 100, currency: "USD", order_id: invoice.id },
  },
  { idempotencyKey: stripeEvent.id }, // dedupe on retry
);
```

Why prefer the Server Events API over `fetch("/api/events")`:

- **Idempotency-key** — retries don't double-count.
- **clientType: "server"** — the Conversion Loop dashboard classifies events correctly.
- **Single endpoint** — `/api/v1/events` is the documented, OpenAPI'd integration surface.
- **Typed errors** — the wrapper throws on non-2xx with a clear `error.code` from the API.

For batches > 1 event, use `sendServerEvents(config, events, { idempotencyKey })`. Above 100 it splits into requests of 100 with a stable key for each. Give every event a stable `eventId` too, so a retry cut differently still counts once. Inside a sign-up or sign-in path pass `{ timeoutMs: 1500, throwOnError: false }` so Apex never fails the login. The SDK retries network errors, timeouts, Apex server errors and rate limits up to twice on its own, with the same key and inside `timeoutMs`; don't add a retry loop around it.

For agent-driven testing through MCP, use the **`send_server_event`** tool — same endpoint, exposed as a single-call MCP tool with the idempotency key generated for you.

## Event naming conventions

- **snake_case**: `user_signed_up`, `feature_used`, `invoice_paid`
- Context in **properties**: `track("ui_action", { action: "click", name: "Start trial", location: "pricing" })`
- For experiments, include `experimentId` and `variant` in properties
- One primary metric per experiment; secondary metrics as properties

## Identity stitching checklist

1. Call `identify(userId, { email, visitorId })` when the user becomes known
2. `visitorId` = value of the browser `apex_vid` cookie
3. Server-side: pass `traits.visitorId` to link to the browser session
4. Without stitching, pre-signup attribution is lost

## Partner Network patterns

### Credit a partner for a self-serve signup

Use the partner's own Apex Link or code for the intended program. A partner can have several agreements. Don't infer the agreement from a handle or invent campaign tags. A sale needs qualifying terms and unambiguous credit.

Use `list_partner_program_members({ program_id })` to see who's earning. If `invite_partner` reports overlap, show the programs before asking for confirmation. Only pass the returned `confirm_overlap` after the owner's explicit approval. A queued email isn't confirmed delivery.

### Run a manual-approval program + vet applicants in a script

```typescript
import { createManagementClient } from "@apex-inc/sdk";
const apex = createManagementClient({ workspaceKey, apiKey, apiUrl: "https://app.apex.inc" });

// Draft the program. Activate only after the owner approves the terms.
const { program } = await apex.createProgram({
  name: "Vetted Partners",
  status: "paused",
  vertical: "saas",
  commissionStructure: { type: "revshare", percentage: 25, appliesTo: "subscription" },
  visibility: "public",
  approvalMode: "manual", // every applicant needs review
});

// Review applications in the Partner Network dashboard after activation.
const { programs } = await apex.listPrograms();
const { members, program: offer } = await apex.listProgramMembers(program.id);
```

### Batch-approve the week's partner sales

```typescript
const queue = await apex.listPendingPayouts();
const weekAgo = Date.now() - 7 * 24 * 60 * 60 * 1000;
const lastWeek = queue.awaitingApproval.items.filter(c => Date.parse(c.occurredAt) >= weekAgo);
const fee = queue.awaitingApproval.fee;
if (!fee) throw new Error("Refresh the queue before approving.");
// Show lastWeek and the fee. Only call this after the owner approves the selection.
const approveReviewed = (selectedIds: string[]) => apex.approvePayouts(selectedIds, fee);
```

Approval locks the processing rate and starts the hold (full commission for 30 days by default). It doesn't transfer money. In the editor, show `list_pending_payouts` → `awaitingApproval.fee` and pass the approved values to `approve_payouts` as `expected_fee: { bps, flat_usd }`. On `fee_changed`, refresh and ask again. Report failed and skipped commissions separately. Pay now reviews all workspaces in the organization.

### Give an enterprise partner a custom rate

```typescript
await apex.updateMembershipRate("prof_acme", {
  programId: program.id, event: "subscription",
  commissionStructure: { type: "revshare", percentage: 35, appliesTo: "subscription" },
  reason: "Enterprise negotiation - Q4 contract",
});
```

Overrides are sticky. Updating the program default later won't overwrite this partner's rate (only `applyProgramDefaultToMembers` can mass-update, and it respects sticky overrides).

### Disclose fees accurately in your UI

```typescript
const { fees } = await apex.getEffectiveFees();
// Show merchants what they're charged per fee kind.
// source: "merchant_override" means they have a custom (enterprise) rate.
```

## Recipe — Mobile build sources (TestFlight vs App Store)

Apex auto-detects which build a mobile event came from and routes accordingly. Use the same `workspaceKey` everywhere — there's no separate sandbox key to provision.

### Detection (no SDK code required)

iOS uses StoreKit 2's `appStoreReceiptURL` to distinguish `app-store`, `testflight`, and `xcode-debug`. Android uses `PackageManager.getInstallSourceInfo()` (API 30+) to distinguish `play-production`, `play-internal`, and `sideloaded`, with `BuildConfig.DEBUG` overriding to `xcode-debug` for local builds.

```typescript
import { Apex } from "@apex-inc/capacitor-plugin";

await Apex.initialize({ workspaceKey: "wsk_..." });
// That's it. The next event includes `releaseChannel` + `releaseChannelSource`.
```

### Override for Android closed-test tracks

iOS overrides are ignored (the receipt always wins). On Android, `getInstallerPackageName()` can't distinguish Play production from closed-test tracks, so you can supply a hint at init time:

```typescript
import { Apex } from "@apex-inc/capacitor-plugin";
import { ApexChannel } from "./build-config"; // BuildConfig.APEX_CHANNEL

await Apex.initialize({
  workspaceKey: "wsk_...",
  releaseChannel: ApexChannel, // "play-internal" for closed-test variant
});
```

Use Gradle `buildConfigField` to inject the channel per build variant so the value is wired at compile time, not runtime.

### Billing implications

Every environment bills — Dev, Beta, Production, and Unclassified. The monthly-reset free tier is the relief valve, not an environment exemption. `testMode` is a dry-run flag, not a free TestFlight bucket.

### QA and test-event hygiene

Mark QA leads and smoke tests at ingest so they never enter production funnels, key events, or ad platform sends:

- **Client / snippet / mobile SDK**: turn on test mode (`Apex.setTestMode({ enabled: true })`) or pass `testMode: true` on `POST /api/events`.
- **Server Events API (`POST /api/v1/events`)**: pass `testMode: true` (or `test: true` / `is_test: true`) in the body or send header `x-apex-test: true`. From MCP, call `send_server_event` with `test_mode: true`.
- **Retroactive cleanup**: if QA traffic already landed in production, inspect the IDs via `apex_recent_events` (or Debug Events) and call `mark_events_as_test({ event_ids: [...], mode: "test" })` (or `mode: "delete"`), `apex.events.markAsTest(eventIds)`, or `POST /api/events/mark-test`. Apex moves them out of live views, reconciles affected profiles' key-event stamps, and cleans the S3/Athena archive in the background.

Naming a site reclassifies events from that hostname immediately. Stored identity is not rewritten. Do not set `environment: production` to "fix" Unclassified money.

### Name live sites before you trust Production

Call `list_workspace_environments` (it also returns `unclassified_hosts_seen`) then `set_workspace_environments` with `production_hosts` and optional `beta_hosts`. Apex will not guess `staging.`. Naming reclassifies events from those sites at read time. Stripe / server purchase recipes must not set `environment: production` to "fix" Unclassified money.

### When NOT to recommend a separate workspace

Some MMP vendors require two workspace keys (sandbox + live). Apex does not. If a merchant asks "should I use a different workspace for beta?" or "do I need a sandbox key?", the answer is **no**: point to `/docs/mobile/test-vs-production` and walk them through Foundations -> Tell Apex which hosts are live.

## Recipe: register and read Data Sources

Each producer that sends events into a workspace is a **Data Source** (Website, iOS, Android, Backend). They auto-register on the first event; pre-register one (e.g. Backend) before wiring the Server Events API, and read the unified breakdown — via MCP tools or the SDK management client:

- MCP: `create_data_source { kind: "server", name: "Backend API" }`, then `list_data_sources` / `get_analytics_sources` to audit coverage and volume.
- SDK: `apex.dataSources.create(...)`, `apex.analytics.sources({ days: 30 })`.

`dataSourceId` + `hostname` ride on every event as reporting-only dimensions (the `?source=` / `?platform=` / `?hostname=` analytics filters map to them). Never gate billing or access on a source.

## Related

- Event tracking fundamentals: see **apex-growth-tracking** skill
- Canonical events by industry: see **apex-spec** skill
- Experiment design: see **apex-experimentation** skill
- Communication setup: see **apex-communications** skill
- Attribution, Campaigns, Links, Paid Ads, and Buyer Lists: see **apex-attribution-and-campaigns** skill
- Affiliate / partner programs: see **apex-partner-network** skill

## Recipe: Vertical instrumentation (Vertical Widget Packs, 2026-07)

Each launch vertical has a canonical event set that unlocks its
industry-specific dashboard pack. Wire the vertical's set and the
matching widgets + read APIs light up automatically.

Every pack read API accepts a relative window (`days` for event-based
reports, `months` for month-grain MRR reports) OR an explicit
`start` + `end` (YYYY-MM-DD, both together — explicit bounds win).
Month-grain reports map the range to the UTC calendar months it covers.

### B2B SaaS — recurring revenue

```typescript
// Server only. Give each real occurrence its own stable id, including renewals.
await sendServerEvent({ apiKey: process.env.APEX_API_KEY! }, {
  type: "subscription_event", eventId: billingEvent.id, endUserId: user.id,
  data: { product_id: "pro_annual", action: "start", amount: 299,
    period_type: "annual", currency: "USD", seat_count: 25 },
}, { idempotencyKey: billingEvent.id });
// At verified sign-in, use the actual company id and identify traits:
identify(user.id, { email: user.email, account: { id: account.id, plan: "pro", mrr: 24.92, seat_count: 25 } });
```

Unlocks: MRR waterfall, NRR/GRR, expansion & seats
(`GET /api/saas/recurring-revenue`, `/api/saas/expansion` —
`getSaasRecurringRevenue()` / `getSaasExpansion()` in the SDK,
`get_saas_recurring_revenue` / `get_saas_expansion` via MCP).
Connecting Stripe replaces manual events per account (Stripe wins).

### E-commerce — product sales + returns

```typescript
track("product_view", { product_id: "sku_a", product_name: "Trail Runner", category: "footwear", value: 129.99 });
track("add_to_cart", { product_id: "sku_a", value: 129.99, quantity: 1 });
// Money truth from the server:
await sendServerEvent({ apiKey: process.env.APEX_API_KEY! }, {
  type: "order_placed", endUserId: buyer.id, eventId: orderEvent.id,
  data: { order_id: order.id, product_id: "sku_a", value: 129.99, currency: "USD" },
}, { idempotencyKey: orderEvent.id });
// Returns are GOODS BACK; refunds are MONEY BACK — separate events, separate rates:
// At the refund webhook, separate from return_requested and return_completed:
await sendServerEvent({ apiKey: process.env.APEX_API_KEY! }, {
  type: "purchase_refunded", endUserId: buyer.id, eventId: refundEvent.id,
  data: { order_id: order.id, product_id: "sku_a", value: refund.amount, currency: "USD" },
}, { idempotencyKey: refundEvent.id });
```

Unlocks: per-product funnel, returns & reasons, AOV/repeat
(`GET /api/ecommerce/product-sales`, `/api/ecommerce/returns` —
`getEcommerceProductSales()` / `getEcommerceReturns()` in the SDK,
`get_ecommerce_product_sales` / `get_ecommerce_returns` via MCP).

### Marketplace — two-sided lifecycle

```typescript
// Supply side (server recommended):
track("seller_signup", { seller_id: "sel_1", store_name: "Atlas Outfitters" });
track("listing_created", { listing_id: "lst_9", price: 120, currency: "USD" });
// Demand side:
track("search", { query: "trail runner", results_count: 24 });  // results_count powers zero-result-search rate
track("offer_submitted", { listing_id: "lst_9", amount: 110 });
// The transaction (SERVER — carries BOTH parties + the take):
await sendServerEvent({ apiKey: process.env.APEX_API_KEY! }, {
  type: "transaction_completed", eventId: transaction.id, endUserId: buyer.id,
  data: { transaction_id: transaction.id, buyer_id: buyer.id, seller_id: seller.id,
    listing_id: listing.id, amount: 120, fee_amount: 14.4, currency: "USD" },
}, { idempotencyKey: transaction.id }); // 120 of volume, 14.40 of platform revenue
// Tag sides via identify so segments work: marketplace_side / is_seller / store_name / payout_method (enum: stripe|paypal|bank_transfer|other)
identify(user.id, { marketplace_side: "seller", is_seller: true, store_name: "Atlas Outfitters", payout_method: "stripe" });
```

Unlocks: liquidity, supply & demand, economics (GMV vs take), trust,
concentration (`GET /api/marketplace/metrics`, sliceable by
category/geo/price_band).

### Agency — client portfolio

No new events: each client is a LINKED WORKSPACE. Connect the client's
ad accounts + Stripe in their workspace; per-client spend/revenue/ROI
and the transparent at-risk rule roll up on the agency org
(`GET /api/agency/clients` — org owner/admin sessions only; it is a
financial boundary with no API-key lane).

## Recipe: Set up Apex from this repo

The full flow lives in the `apex-setup` skill and the `/setup-apex` prompt: sign in, which workspace this repo is, name it, install, watch events arrive, conversion, checklist, browser steps, first value.

If get_setup_state shows first-run incomplete, name the merchant before inventing events.

After ads are connected, make a paid Apex Link before inventing UTMs. Do not stamp conversion ack. `create_apex_link` writes the paid medium by default; pass `placement: "social-post"` (or `social-bio`, `other`) for a free post so it never lands in paid reporting. For `social-post` and `paid-ad`, pass `campaign_name` (the launch or content series, e.g. `john-daly`, `tutorials`) and `variant` (the specific post/video, e.g. `believe-in-yourself`) so Apex groups the same piece of content across networks and compares organic vs. paid; never encode platform, series, and video only inside `slug` or `name`. `other` needs `source` naming the site, show, or community (e.g. `indie-hackers`) so signups credit it by name. Leave `slug` out and Apex names the link from its campaign and platform (`spring-instagram`, or just `instagram` for a bio link); when the workspace already has a link with the same destination and tags, Apex hands that one back with `reused: true` instead of making a twin. Pass `slug` only when the owner wants a specific name. Use `update_apex_link` to backfill `campaign_name`, `variant`, or `post_url` onto existing links without changing their slug. `archive_apex_link` retires a link and keeps its totals; check its clicks with `list_apex_links` and ask first if it has any. A link shows its landing page's card when pasted into Slack, iMessage, LinkedIn, or X; pass `preview_title`, `preview_description`, or `preview_image_url` only when that link should look different. `set_ad_measurement_events` chooses which sales to forward and returns a URL if the legal sentence is still open. `set_conversion_source_of_truth` records whether another tool already sends the sale; Apex holds everything for each ad platform until it is answered. `get_conversion_source_of_truth` shows what Apex found (a Meta pixel that only sends page views is fine; one that sends Purchase is a second sender) and the answer it suggests, and `recheck_ad_senders` reads it again after the owner turns something off. The rail finishes when those things exist — there is no mark-complete tool.

## Recipe: one launch across several ad platforms (Apex Campaigns)

When the same launch runs on Meta, Google, LinkedIn and TikTok, each platform has its own campaign with its own id. An **Apex Campaign** puts them under one name so spend, clicks and results read side by side under Attribution → Campaigns.

1. `create_apex_link` for each ad version and platform, all with the same `campaign_name`.
2. `create_apex_campaign({ name })` with that same name. Pass `members: [{ platform, platform_campaign_id }]` if the ads already exist.
3. Once the ads are live and synced, `list_apex_campaigns` shows `unlinked_platform_campaigns`; link them with `add_apex_campaign_member({ campaign_id, members })`.

Each platform keeps its own attribution, so the columns are not added into one cost per result unless the owner turns that on in the dashboard. Do not make a second Apex Campaign with the same name; `create_apex_campaign` refuses it.

## Recipe: one piece of content, organic and paid side by side

A piece of content is the variant its links carry (`utm_content`). When the same post goes out as an Instagram post, a LinkedIn post and a Meta ad, give every place the same campaign and the same variant, and Apex shows that content once with what its organic posts and its ads each brought.

1. `create_apex_links_for_content({ campaign_id, variant, destination, places: [{ placement: "social-post", platform: "instagram", post_url: "https://..." }, { placement: "social-post", platform: "linkedin" }, { placement: "paid-ad", platform: "meta" }] })` makes one link per place in one call, with optional `post_url` per place when posts are already published. Use `campaign` (a series or campaign name) when there is no saved Apex Campaign. All or nothing: one bad place makes no links.
2. Once a post is up (if `post_url` wasn't passed on create), `set_apex_link_post({ slug, post_url })` or `update_apex_link({ slug, post_url, campaign_name, variant })` saves where the link went and lets you backfill tags without changing the slug. Always verify against `post_url` or the post's caption (`list_organic_posts`) before trusting a link slug — two distinct posts across Facebook and Instagram often share a similar slug. YouTube, TikTok and X posts show their cover and title.
3. `get_campaign_content({ campaign_id })` answers "which post worked, and did it work better organic or paid?": one row per variant with organic, paid and total. Organic never carries spend, so never divide organic results by ad spend. `rename_campaign_content` gives a variant the owner's name ("Founder story").
4. `get_network_performance()` answers "what did each social network bring?": organic, paid, `ad_or_post` (a Meta click with no tag, which may be either) and total per network, each person counted once. Visits with no tag count for the network that sent them, so organic shows up even without Apex Links.
5. For the posts themselves, connect the accounts the shop posts from: `start_integration_install({ type: "meta-organic" })` for Facebook Page Posts, `instagram-organic` for Instagram Posts, `start_integration_install({ type: "tiktok-organic" })` for TikTok Posts, `youtube-organic` for YouTube Posts, `threads-organic` for Threads Posts, `linkedin-pages` for LinkedIn Page Posts. These are separate from the ads connections on the same networks. One sign-in can share several Pages or accounts, so after it the owner ticks the ones that belong to this workspace on the connection's page, and Apex reads only those. Then `list_organic_posts()` answers "which of my posts worked?" and `list_organic_followers({ days: 30 })` answers "are my accounts growing?" (the change counts from the day the account was connected). A post Meta also ran as an ad shows once, marked boosted, with the ad's spend; the boosted mark needs Meta Ads connected too. A post with no Apex Link can come back from `get_organic_post` with a `suggestion`: the campaign version it looks like, because another post carrying that version's link has the same picture or nearly the same caption. Ask the owner. Yes is `link_organic_post({ postId, apexLinkSlug: suggestion.linkRef })`; no is `decline_organic_post_suggestion` with the same link, and Apex stops suggesting it for that post.

## Recipe: define your key events

A key event is an action that matters to the business: Lead captured, Qualified, Revenue realized. Attribution, campaign steps and ad platform sends all count the same ones. Ask the owner what counts before you make one; never guess from event names alone.

1. `list_key_events` first. If one already means what the owner wants, change it with `update_key_event` instead of making a twin.
2. `create_key_event({ name: "Lead captured", category: "lead", sources: [{ type: "custom_event", event_name: "application_submitted" }, { type: "custom_event", event_name: "audit_booked", where: [{ field_path: "plan", operator: "equals", value: "pro" }] }] })`. Any one source reaches it; every condition on a source must hold. Outside experiments Apex counts named events and form submissions (`form_submit`, optionally `selector: "#id"` and `target_url`), not clicks or page views.
3. B2B: `entity_scope: "account"` makes a company reach it when its first person does. Send `lead_qualified` and `lead_lost` from the server with `account_id`.
4. Changing sources, conditions or `entity_scope` makes a new version. Say so to the owner: people already counted keep the version they reached, and running tests keep the one they started on. A rename keeps the version.
5. `get_key_event_reached({ key_event_id })` answers "who got there?". Rows say whether Apex saw it happen or found it later in history. History never goes to ad platforms, journeys or emails, so do not promise a send for those people.
6. `update_key_event({ key_event_id, is_current_goal: true })` makes it the workspace's main goal: the one key event Home and Attribution count when no other is picked. A workspace has one. Tests, journeys and segments name their own.

## Recipe: review the key events Apex suggests

Apex reads the events a workspace sends and suggests how they add up: two events that mean the same moment (a sign-up sent from the web and from the server), a single standard outcome with no key event yet, an event that belongs on a key event the owner already has, or two key events that count the same thing. High-confidence groupings for new key events can be set up automatically by Apex when an admin opens Key events — every automatic setup is labeled "Set up by Apex" and can be undone. Start here before making a key event by hand.

1. `suggest_key_events`. Shows open suggestions (with why and how sure Apex is), any key events Apex already set up automatically, and previously declined suggestions. An empty answer is normal: Apex waits until it has heard enough, and stays quiet when it isn't sure.
2. Show the owner each suggestion with its reasons, in their words. Never accept one on your own. These change what the business counts.
3. Before a merge or an add, `get_key_event_usage({ key_event_id })` and tell the owner which journeys, segments and tests follow that key event.
4. Yes: `accept_key_event_suggestion({ suggestion_id })`. `name` calls it something else. `events` keeps only some of the suggested events; pass `keep_rest_open: true` to answer one event at a time without rejecting the rest. For a merge, `keep_key_event_id` picks which key event keeps its name (nothing is deleted; the merged key event stays hidden and keeps counting for anything that still names it).
5. No: `dismiss_key_event_suggestion({ suggestion_id })`. Pass `events` on an add-to-key-event suggestion to say no to only those events while leaving the rest open. Apex won't offer a declined item again, and the answer makes future suggestions better.
6. Undo any answer (including a key event Apex set up automatically or a previous no): `undo_key_event_suggestion({ suggestion_id })`. Turns it back into an open question and stops Apex from auto-setting it up again. Refuses if the key event is currently used by a journey, segment, active test, or ad platform send.
7. Nothing suggested, and the owner knows what counts: `create_key_event` (recipe above).

## Recipe: nurture leads until they qualify

A lead business wants to keep writing to new leads and stop the day one qualifies. That is two key events (Lead captured, Qualified; make them with the recipe above) and one journey.

1. `list_key_events` for both ids.
2. `create_journey`, then `set_journey_trigger({ journey_id, key_event_id: "<Lead captured>" })`. Every event that reaches Lead captured starts it, from when it is published. People who were already leads, and people Apex later finds in their history, don't start it.
3. `add_journey_exit({ journey_id, key_event_id: "<Qualified>" })`. The journey stops for anyone who qualifies, however they got there, and skips their pending sends.
4. `set_journey_goal({ journey_id, key_event_id: "<Qualified>", window_days: 30 })`. The journey's calibrated impact and any test inside it are judged on qualifying, not on opens.
5. Optional: `add_journey_branch` with `condition: { kind: "key_event_reached", key_event_id: "<a middle key event>" }` to send the further along leads a different letter.
6. `create_segment({ name: "Leads not yet qualified", conditions: { match: "all", groups: [{ match: "all", conditions: [{ verb: "has", key_event_id: "<Lead captured>" }, { verb: "hasnt", key_event_id: "<Qualified>" }] }] } })` gives the owner the same people as a list to look at or send a one-off to.
7. For B2B, `scope: "account"` on a Segment affects membership, not in-flight executions. Check an account-scoped `key_event_not_reached` branch before each follow-up. Verify with two colleagues, then dry-run `publish_journey` and ask for approval before publishing.

## Recipe: send qualified leads to Meta

Once a business has a `Qualified` key event (whether it counts one CRM event or several forms and server events), Apex can send it to Meta, Google, and LinkedIn as a single conversion so ad bidding optimizes for real qualified leads instead of raw form fills.

1. `list_key_events` to find the `Qualified` key event's id (category `qualified_lead`).
2. `preview_ad_platform_send({ key_event_id: "<Qualified>" })`. Show the owner:
   - Which underlying events count toward it (`events`), all sent as ONE conversion
   - What each ad platform will hear (Meta: `QualifiedLead` / `Lead`, Google Ads: Qualified Lead, LinkedIn: Qualified Lead)
   - The 30-day count and estimated monthly send cost
   - Whether any platform still needs conversion source-of-truth answered (`unanswered` → ask the owner and record with `set_conversion_source_of_truth`)
3. Only after the owner says yes, call `add_ad_platform_send({ key_event_id: "<Qualified>", confirm: true })`.
4. Live events go out from that moment on. Historical backfill never sends to ad platforms, and each person is sent at most once per key event across 90 days even if they trigger a second event on the same key event. Post-acquisition key events (expansion, referral, completion, retention, advocacy, churn) are refused.
5. Optional: `get_key_event_timing({ from_key_event_id: "<Qualified>" })` shows how long qualified leads take to reach revenue overall and per campaign, so the owner can verify ad bidding is bringing faster-closing leads.

## Recipe: start the people already in a segment

A journey that starts when someone joins a segment starts only people who join after it went live. Editing the segment's rules, changing a key event, or importing people adds them to the segment but starts nobody.

1. `start_people_already_in_segment({ journey_id })` without `confirm` counts who would start. Tell the owner the number.
2. Only after they say yes, call it again with `confirm: true`. Each person starts once, within a minute. Nobody the journey ran for in the last 90 days starts again.
3. On a draft, `publish_journey({ journey_id, confirm_live: true, who_starts: "everyone_already_in" })` does both. The default is from now on; ask first.

## Recipe: which effort is bringing my key event

The owner asks "which campaign is getting me signups?" or "is the podcast worth it?". `get_efforts` answers on one ruler for every kind of effort.

1. `list_key_events` shows what each outcome counts. For another outcome pass `key_event_ids` to `get_efforts`. Never change the workspace's main Key Event to answer a report.
2. `get_efforts({ grain: "campaign" })` lists each campaign with spend, people, how many reached each key event and the cost of each. Rows marked `›` open: `get_efforts({ grain: "ad", parent_grain: "campaign", parent_ref: "<ref>" })` lists that campaign's ads. Use `grain: "link"` or `"post"` for Apex Links and posts. Ad and post rows carry a link to their page in Apex; hand that to the owner instead of describing where to click.
3. `compare: "previous"` adds each row's earlier figures. `people_of: "<ref>"` lists who a row brought, with the key events they reached and the path they came by, 50 at a time. The reply says when there are more; pass `people_offset` (and `people_limit`) for the next page.
4. A campaign whose people go through their own steps (a webinar: registered, attended, booked a call) can be judged on them: `set_campaign_steps({ campaign_id, key_event_ids: [...] })`, first step first, ids from `list_key_events`. Its row then lists the steps. An empty list goes back to the goal.
5. Quote spend of "—" as not recorded, never $0. A partner, podcast or post with no spend has no cost per result; do not divide. When a channel's LTGP:CAC says what it needs, give the owner the link it names rather than a guess.
   When the owner asks about one ad platform ("how are my Meta ads?"), pass `integrations: ["meta-ads"]` with `grain: "ad"`. The All line still counts every platform; say so if you quote it. "platform says … Platform ROAS" is the ad platform's own claim; never add it to Apex's people or revenue.
6. Before telling the owner to move money, `list_next_moves({ grain: "campaign", ref: "<ref>" })`. When Apex holds advice back, it says what would change the call; repeat that instead of advising on a small count.

## Recipe: break down the funnel by a custom event property

The owner asks "how does my funnel convert by `source_group`?" or "compare `plan_tier` from signup to purchase".

1. `get_funnel({ breakdown_by: "source_group", start: "2026-11-01", end: "2026-11-28" })` slices the workspace's Key Events funnel by each person's earliest seen value for that property in the window, carrying it across downstream steps (including Stripe/Shopify purchases) with top 20 values plus `Other` and `(not set)`.
2. For an ad-hoc step sequence, pass `steps: ["page_view", "quiz_started", "purchase"]` (event names or key event ids from `list_key_events`).
3. Call `get_funnel({})` with no `breakdown_by` to see the workspace's schema property suggestions in `availableProperties`.

## Recipe: compare credit rules

The owner asks "would LinkedIn look better under linear?". Credit is worked out when read, so a rule can be tried without changing anything.

1. `get_efforts({ grain: "channel" })` reads under the workspace's rule; the reply names it.
2. `get_efforts({ grain: "channel", credit_model: "linear" })` reads the same people under the other rule. Compare the two rows for the channel.
3. Only if the owner wants the change everywhere, `set_attribution_model({ attribution_model: "linear" })`. Attribution (including By channel) re-credits everyone, including people who signed up before.

## Recipe: Apex Links for app installs (Mobile Measurement)

An Apex Link is a short URL that routes to the App Store / Play Store when the app is not installed and carries the click through to the first open (deferred deep link). Apex credits the install to the link's campaign and sends it back to the ad network the click came from.

```typescript
import { createManagementClient } from "@apex-inc/sdk";
const apex = createManagementClient({ apiKey, workspaceKey, apiUrl });

// One link per campaign. Apex writes the tags and names it /spring-bows-meta.
// Calling it again with the same answers returns that link (reused: true).
const link = await apex.links.create({
  destinationUrl: "https://www.example.com/spring",
  placement: "paid-ad",
  platform: "meta",
  campaign: "spring-bows",
});
// Put link.url in the ad.

const live = await apex.links.list({ enabled: true });
```

To put links on the merchant's own domain (`get.theirbrand.com`), ask the owner which host, then `set_link_domain({ host })`. The reply names the one DNS record to add and a `next` line to read back. After they add it, `check_link_domain`. `get_link_domain` reads where it stands. One custom domain per workspace is free with no card required (if `turning_on_needs` is ever set because the add-on has a price, say so rather than retrying).

Experiments live under `apex.experiments.*` (`list`, `get`, `getResults`, `activate`, `promote`, `assignVariant`, `checkConflicts`, `checkLiveTests`). `apex.mobile` is reserved for install attribution and SKAN values.

## Recipe: Buyer lists on ad platforms (MCP)

A buyer list uses a Segment. Check `list_audience_goals` for eligible networks in this workspace and `list_audiences` for actual delivery. An ad account that can report a sale is not automatically approved to receive a buyer list. Show the owner the exact Segment, destinations, holdout and any refusal before changing anything.

1. `list_audiences` shows each list, its segment, the goal it was made for, the platforms it goes to, the platforms it actually reached, and how many people it holds back.
2. `update_audience` changes where a list goes (`platforms`) or how many people are held back (`holdout_percent`: 0, 5, 10 or 20). 0 stops holding anyone back. Dropping a platform the list already reached deletes the list there, which cannot be undone. Without `confirm_delete: true` the tool changes nothing and lists those platforms in `would_delete_from`; ask the owner, then call again with it. A platform that refuses the delete comes back in `refused`.
3. `remove_audience` takes the list off every platform it reached. It cannot be undone and any ad set using it stops using it, so ask the owner first and pass `confirm: true` only after they say yes. A platform that refuses comes back in `refused`; tell the owner to delete it there by hand.

A held-back list that belongs to an Ad holdout experiment is the experiment's. These tools refuse it; pause or archive the experiment instead.

When someone asks to be deleted or opts out of ads, Apex takes them off every list right away. If a platform refuses or isn't connected, they stay on it, and `list_audience_removals` shows them: how many each list still owes per platform, why, and what the platform said. Apex retries every day for 30 days, then stops (`stopped_retrying`) and waits for the owner. Tell the owner plainly that people who asked to be removed are still being shown ads there. If `why` is `not_connected`, the owner reconnects the platform; then call `retry_audience_removals` with the list's id, which also tries the ones Apex stopped on. Its `still_owed` says who is left.

`list_audience_goals` reports `win_back` (lapsed buyers), `stop_paying` (exclude buyers from prospecting), `interested` (recent cart or checkout activity without a purchase) and `lookalike` (Meta value-based lookalike only). Read `window_days`, `locked`, `networks` and existing `lists`. Reuse a match. `add_audience` creates a Segment and sends immediately unless `send_now: false`. Use only approved `platforms` and pass `confirm: true` only after approval. Check `sent` and any refusal. Never promise spend-based matching on Google, LinkedIn or TikTok.

Before sending one of the workspace's own events (a trial start, a booked demo) to its ad platforms, call `preview_ad_platform_send` with the event name and what it means (`purchase`, `lead`, `signup`, `subscription`, `add_to_cart`, or `something_else`). Show the owner which platforms would hear it, under what name, and which can't and why, plus the `estimate`: how often it happened in the last 30 days and what a month of sends costs at the workspace's price. It saves and sends nothing.

When the owner says yes, call `add_ad_platform_send` with the same event and meaning and `confirm: true`. It saves the send on the workspace's Conversion for that event, so experiments and goals count the same thing. If that Conversion already means something else, the tool is refused; change the meaning on Conversions first rather than picking a different meaning to get around it. For `something_else`, Apex makes the custom conversion on Meta itself so campaigns can optimize for it, and a rule on LinkedIn. If `couldnt_make` comes back, tell the owner that platform's reason. A platform showing `not_agreed` only hears it after the owner agrees on Attribution → Ad platforms; the tool never agrees for them. If `without_consent_answer` is `not_sent`, only events that carry a yes go out. `list_ad_platform_sends` shows what is being sent, and `remove_ad_platform_send` stops one and keeps the Conversion.

Google requires an "Import from clicks" conversion for these sales. If it is missing, propose the exact account and ask permission before `create_google_purchase_conversion` with `confirm: true`. If `primary` is false, the conversion is secondary to avoid counting purchases twice. If `email_matching` is false, only sales with a Google ad click qualify until the owner enables enhanced conversions for leads. If `saved` is false, the conversion was made but the owner still needs to sign in or agree on the Google Ads page.

## Recipe: Reconcile a contest from the business's server

Use `send_server_event` with `test_mode: true` during approved testing. On each participant event, send the business's `end_user_id` separately from the device's `visitor_id`. Record two $10 entries with distinct `entry_id` values, replay the second, refund it with `contest_entry_refunded`, then record one $4 operator-funded prize with a stable `prize_id`. The expected real-money result is $20 gross Handle, $10 refunded, $10 Handle, $4 Player payouts and $6 Net. A refunded rebuy does not earn the second-entry bonus. Check `get_wiring_status` or `GET /api/contests/evidence` to confirm per-metric evidence and durable distinct players, and see `/docs/guides/gaming-and-contests-quickstart` for the full processor-free walkthrough.

Report a player's finish with `contest_completed`, then end play with `contest_defined` and `status: "completed"`. The independent `contest_settled` statement would say `entry_count: 2`, `refunded_entry_count: 1`, `prize_count: 1`. Omit the player on these two contest-wide events. Always report the returned scope, version, discrepancies and next step. Never submit a fabricated live statement or claim partner payment from the financial check. Inspect workspace or contest-level GGR, Hold %, NGR, Take Rate, 3-tier variable costs, Contribution, player health, or one player's Player vs. Operator economics with `get_gaming_metrics` (or SDK `contests.{economics, list, get, playerHealth, playerEconomics}`).

## Recipe: Revenue key events & billing deduplication

Before adding a tracked event (like `donation_made`, `deposit_made`, `deal_won`, `quote_accepted`, or a custom payment event) to a Revenue (`purchase` / `subscribe`) key event:

1. Call `get_revenue_sources` to see which billing or CRM tools (Stripe, Shopify, QuickBooks, HubSpot) are connected and which source is counting as primary right now.
2. Connected billing tools (Stripe, Shopify, QuickBooks) stay primary over tracked server/browser events by default (`revenue_stream: "dedupe_with_billing"`), so adding a tracked event never silently replaces or double-counts billing.
3. Only set `revenue_stream: "additive"` on a source if those dollars never pass through the connected billing tool (for example, offline wire deals or cash/check donations alongside Stripe). Changing or setting `revenue_stream: "additive"` is organization-owner-only (admins and server keys get 403); hand the owner the Settings > Key Events link if your connection is not an owner. Always pass a stable `order_id`, `invoice_id`, `deal_id`, `donation_id`, or `deposit_id` so exact deduplication protects against accidental overlap.
4. In Gaming & Contests, never propose a deposit as Revenue. Send `wallet_deposited` from the server instead of `deposit_made`. Use `contest_entered` with `value > 0` for a paid entry and `play_started` / `play_submitted` for attempts, not `game_started` / `game_completed`. Outside Gaming, confirm the business keeps a `deposit_made` as earned income before counting it.
5. To switch which source is the workspace's primary revenue source of truth, call `set_revenue_source_of_truth` without `confirm` first to preview the restatement impact and receive a short-lived `preview_token`, show the owner the before/after totals, and only call again with `confirm: true` and that `preview_token` after they agree.

Contest money is separate from store sales. Read `get_revenue_sources` first. One reporting source needs no choice. For a real conflict, preview `set_revenue_source_of_truth` with `contest_revenue_source` from that list and the chosen `contest_environment` (`live`, `beta`, `dev`), not `source_of_truth`. Compare Net, Net Handle, payouts, transactions that start or stop counting and affected players across all dates. The 30-day comparison is not the historical preview. An owner marking play ended is not financial confirmation. Already confirmed live contests keep their original source; past partner payouts do not change. If totals are unavailable, stop and recheck. Only an organization owner using their own connection can apply the same selection with `confirm: true` after explicit approval.

## Recipe: Build a campaign journey (Seen to Bought)

A campaign in Apex shows every step a person takes through it — posts and ads (`Seen`), Apex Links (`Clicked`), landing pages (`Landed`), key events (`Acted`), follow-up Adaptive Journeys (`Followed up`), and revenue (`Bought`) — plus a strictly non-increasing person funnel with cost, earnings, lifetime payback, and ranked Next Moves.

1. Create the campaign and link any ad platform campaigns (`create_apex_campaign`, `add_apex_campaign_member`). Unlink an ad campaign anytime with `remove_apex_campaign_member`, or remove the grouping with `delete_apex_campaign` (underlying ads and links stay untouched).
2. Create one Apex Link per placement pointing at the landing page (`create_apex_links_for_content` or `create_apex_link`). Apex automatically infers those landing pages into `Landed`.
3. Browse the site's seen pages with `list_site_pages({ search: "pricing" })` and pin any extra page, key event, or custom stage with `update_campaign_journey({ campaign_id, edits: [{ op: "add_piece", stage_id: "landed", piece: { type: "page", id: "example.com/spring" } }] })`.
4. Read the full derived journey (with any live page, ad, or message tests attached beside their pieces) using `get_campaign_journey({ campaign_id })`. Pull native Meta Ads A/B tests and Google Ads experiments on demand with `sync_campaign_platform_tests({ campaign_id })` (Apex also syncs them automatically during daily ad syncs). Read a test's result from its `call`: say "winner" only when `call.state` is `winner`. `leading` is the side that is ahead while the test still runs, with its chance to win, and is not a winner. A test Apex has no numbers for (one that runs inside Meta or Google) reads `running` or `ended`, so say Apex can't tell who won it. Each test's `arms` lists every version with only the numbers Apex counted for it: a version with no count has none, so never work one out from `trafficPercent`. A follow-up or a letter piece carries `message` (`commId`, `commVersion`, `variantKey`): the message it sends, which `get_communication` reads.
5. Follow up with people brought by the campaign in one call using `create_campaign_follow_up_journey({ campaign_id })` — it creates a `brought_by_campaign` segment, drafts a starter email, wires Trigger → Wait 1 day → Send → Exit with goal and churn auto-exits, and returns a `review_url` for the owner to review before publishing. (For custom multi-branch journeys, create the segment with `{ kind: "brought_by_campaign", campaign_id }` via `create_segment` and wire the journey manually. Historical backfills join segments quietly and respect Who Counts as New so they never fire surprise emails.)
6. Read the full campaign picture with `get_campaign_funnel({ campaign_id, start, end })` — including deduplicated reach, step timing, Churn & Reactivation, cost (ads + manual + partner commissions), revenue, gross profit, cohort LTV/LTGP, CAC payback curve & days, per-piece live metrics, cohort slices, sample person traces, inline health warnings, top-3 ranked Next Moves, and daily replay frames. Pass `compare: "previous_period"` for period-over-period comparison or `compare_campaign_id` to compare two campaigns side by side. On an ad, `verdict` says what was measured next to the campaign's other ads (`lowest_cost_per_customer`, `highest_cost_per_customer` or `highest_click_rate`) and `verdictReason` gives the figures. No test ran between the ads, so never call an ad a winner from it.

## Recipe: Your funnel (read, preview, accept, edit, audit)

A workspace has one funnel (`funnel_id: "main"`). Steps say where a Person or Account stands; key events are the moments that move someone into a step, into **They left**, or stay **Counted, not a step**. Always read before you change, preview before you save, and never accept or save a funnel without the owner's explicit yes.

1. **Show my funnel**: call `get_funnel_steps`. Read each step's one-sentence `definition` and its key events before wiring any event to a step. If `applying` is present, report progress and wait before saving another edit.
2. **Start from a starting funnel**: call `list_funnel_templates` to see all eleven starting funnels and which ones are offered for the workspace's growth model. Call `get_funnel_steps({ template_id })` to inspect a specific proposal and what is `not_set_up` yet.
3. **Add or edit steps (preview first)**: call `preview_funnel_steps({ steps, goal_step_id, left_key_event_ids })`. It moves no one and returns `preview_id` (valid 15 minutes), `people_moving`, step-to-step moves with sample people, and `segments_using_steps`. Show this preview to the owner and link them to `/dashboard/key-events?tab=funnel`.
4. **Edit a Key Event safely**: renames and funnel order save immediately with no version change. When changing `sources` or `entity_scope` on an actively used Key Event, `update_key_event` previews every affected surface first and returns a `preview_token`; ask the owner whether to `keep_prior_versions` (default) or `recheck_against_new_rule`, then call `update_key_event` again with `confirm: true` and `preview_token`.
5. **Accept or save after owner approval**: call `accept_funnel_proposal({ preview_id, confirm_people_moving, ... })` for the first accept, or `save_funnel_steps({ expected_version, preview_id, confirm_people_moving, ... })` for later edits. Rename or definition-only edits move zero people and need no preview. A refused save changes nothing.
6. **Why did this number change?**: call `list_funnel_changes` to inspect the **Funnel changed** log (who changed it, confirmed vs. moved counts, anyone left behind), or pass `change_id` to list the exact people moved by that change.
7. **Judge a campaign on a different step**: call `update_campaign_journey({ campaign_id, goal_step_id, hidden_step_ids })`. The goal step cannot be hidden, and hiding a step only hides it on that campaign.
8. **See which campaigns a person entered**: call `get_person({ person_id })` to read their `funnelPosition` and their `campaigns` trail (including arrival link/page, steps reached with dates, and tests shown).

## Recipe: Compare groups on Engagement (descriptive, not causal)

Use `compare_segments` (or SDK `compareSegments` / `/dashboard/engagement/compare`) to compare up to 5 segments (with exact pairwise overlap) or 1 contact trait (up to 10 values) on Activation, D7/D30 Retention, Churn, and (in workspaces with payouts or contests) Handle and Net per person (with an explicit `time_basis`: `all_time` or `window`). Groups below `MIN_ELIGIBLE_N` (10) omit noisy percentages and carry a small-sample badge. Always explain that group comparison is descriptive observation of current membership, not a causal test, and recommend `plan_experiment` when the owner wants to test cause and effect.
