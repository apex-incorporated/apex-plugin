---
name: apex-spec
description: Audits and wires Apex tracking using the canonical event vocabulary for the business. Use before instrumenting signup, engagement, checkout, subscriptions, contests, CRM or mobile workflows.
---

# Apex Spec — scan-first instrumentation

The Apex Spec is ONE vocabulary for the merchant's whole business.
`order_placed` is `order_placed` whether it fires from the website,
the mobile app, or the backend — a data source is WHERE an event
fires, never a separate plan. Your job when wiring a codebase is to
find where each business truth already lives and instrument it there.

## The method (always in this order)

Confirm the workspace first. `get_authoring_brief` summarizes known industry events and actual arrivals separately. Use `get_event_spec` with its vertical and the real producer surface. Check `list_key_events` for existing conditions and account scope. A recommended event is not evidence that it arrived. For experiments consult apex-belief-spec before proposing a change.

1. **Scan before asking.** Never ask the merchant to enumerate their
   events. Audit the codebase for Spec opportunities:
   - auth / signup flows → `apex.identify(email, first_name, last_name)` + `user_signed_up`
   - login flows → `identify` (cross-device stitching). If the auth provider exposes a profile photo (OIDC `picture` claim, Firebase `photoURL`), map it to the canonical `avatar_url` trait so the Customer gets a photo across Apex — Customers list, detail, Live Customers widget.
   - checkout flow begun → `checkout_started` (client)
   - checkout / payment success paths → `order_placed` (server, money-truth) and/or `checkout_completed` (client mirror)
   - in-app purchase / StoreKit / Play Billing → `in_app_purchase` (store-verified)
   - subscription create / renew / cancel webhooks → `subscription_started` / `subscription_renewed` / `subscription_canceled` (discrete) or `subscription_event` (action-driven)
   - lead/contact forms → `form_submit`
   - cart mutations → `add_to_cart`, `remove_from_cart`
   - search, share, content views → `search`, `share`, `content_view`
   Fetch the authoritative schema with the `get_event_spec` tool (or
   `GET /api/spec/events`) before inventing names.

   Report your scan in THREE sections — this exact shape, every time:
   - **Already wired** — events the repo already instruments. Brownfield
     repos often have many. Check the SDK is actually configured with a
     workspace key: wired events with no key never reach Apex, and
     fixing the config may be the highest-value change in the plan.
   - **Gaps to wire** — the work you propose, each with the file you'll
     touch.
   - **Won't wire + why** — opportunities you're deliberately skipping
     (a server event with no backend; a form that already fires a
     richer dedicated event and would double-count).

2. **Propose the plan.** Call the `propose_wiring_plan` tool with the
   already-wired events (mark them `wired: true`) AND the gaps (event
   name, surface, where you found it). This populates pending lights on
   the merchant's setup page — they watch your work land in real time;
   already-wired events show as "wired — awaiting first event". If the
   tool is missing (older MCP server), POST the same payload —
   `{ "events": [{ "name", "surface", "note", "wired" }], "summary" }`
   — to `POST /api/workspaces/<workspaceKey>/wiring-plan` with the
   `x-api-key` header. Then ask the merchant to confirm or trim the
   plan before editing.

3. **Wire each event where the truth lives.** Checkout on the site,
   IAP in the app, `order_placed` on the backend. Server truth beats
   client truth when both exist (ad blockers can't touch it). Make the
   smallest change that works; never commit; never enable test mode in
   production paths.

   **Transport is in the spec, not a guess.** Each event declares a
   `recommendedTransport` (`server` | `client` | `either`) and revenue
   events a `revenueRole` (`primary` | `client_mirror` | `iap`) — read
   them from `get_event_spec`. The rule: fire money-truth events
   (`order_placed` = primary, `in_app_purchase` = iap, all `payment_*` /
   `invoice_*` / `subscription_*`) from the **server/store**; fire intent
   and engagement events (`checkout_started`, `add_to_cart`, `page_view`,
   `checkout_completed` = client_mirror) from the **client**. Never make
   `checkout_completed` the dollar source of record when `order_placed`
   exists — it's the client mirror and can duplicate. Key Events whose
   underlying Apex Spec or governed event declares `recommendedTransport: "server"`
   show a quiet warning when recent arrivals come only from the browser
   (clearing automatically once server events arrive). Published custom
   governed events with `primaryMetric: true` that are not yet covered by a
   Key Event automatically appear as a suggestion in `suggest_key_events`.

4. **Verify your own work.** Call `get_wiring_status` after wiring. A
   `detected` name proves an arrival, not every call site. Verify the
   specific actions below; report gaps instead of manufacturing traffic.

## Surfaces

- `web` — apex.js snippet (`apex.track`, `apex.identify`); `page_view` is automatic.
- `mobile` — Detect iOS, Android, React Native, Flutter or Capacitor from the repo. Check installed lifecycle hooks before adding `app_open`: browser preview, cold launch and foreground return differ. Capacitor ≥ 2.2.2 can send `screen_view` from History changes unless `autoTrackScreenViews: false`. Use the installed SDK's router helper for missing screens only.
- `server` — `POST /api/v1/events` with the workspace's `apex_sk_` key; the ground-truth lane for money events.

### Verify each mobile control

Inventory visible screens, components, buttons, links, tabs, toggles, modals, cards and scroll panels per platform. Separate app-owned WebView, app-native and embedded SDK surfaces. Keep existing calls. Give each action one owner in a typed registry: JS, native bridge or documented provider callback. Never send raw text, input, balances, identity or payment details, URLs with parameters, or native logs. Use stable object IDs and public labels.

- Capacitor: `await Apex.track({ type: "ui_action", data: { action: "click", name: "Save", control_id: "save_item", location: "details", element_type: "button" } })`. Keep other SDK signatures. On supported WebViews, `autoTrackInteractions` is opt-in and includes untagged window scroll milestones. Check for manual scroll tracking before opting in. Use `data-apex-event`, `data-apex-section` and `data-apex-scroll` only for actions without manual tracking. Check the installed version before relying on named panels, Ionic scrollers or sheet lifecycle support.
- A tab tap is not a switch. On real selection send `tab_switched` with `surface`, `tab_id` and `previous_tab_id`. On actual presentation or dismissal send `modal_opened` or `modal_closed` with `modal_id` and its trigger or outcome. Check native analytics delegates on each platform. A confirmed provider outcome with no tap callback proves only that outcome. Never infer a tap, a payment or success.
- With approval, use `apex_recent_events` in the matching environment and a short time window. Inspect a safe test `event_id` to match workspace, platform, release channel, app version, build number, screen, action, object ID and observed outcome. A web event, a different screen, test row or a missing build cannot prove production coverage. Separate QA and production. Report each item as observed on device, implemented but untested, missing, received but not displayed, or not exposed by provider. Do not claim coverage without matching evidence for the inventory.

## Hard rules

- Identifiers: send raw values only into `identify` / event payloads —
  Apex hashes (SHA-256) before any third-party egress. Never log them.
- Custom events are allowed (`apex.track` accepts any snake_case
  name) but prefer canonical Spec names — they unlock journeys,
  funnels, and metric chips automatically.
- When a merchant's event has no canonical equivalent and matters to
  their business, GOVERN it instead of leaving it loose: propose a
  schema from the observed payloads (`get_schema`) + the codebase,
  confirm with the merchant, then call `define_event` (snake_case name,
  typed fields, scope). A governed event behaves like a canonical one:
  trigger/goal-selectable, token-resolvable, validated, versioned
  (SchemaVer), and its declared scalar fields automatically surface on
  each Customer's Activity timeline (with inline brand logos for
  recognized IDEs and integrations). It can never shadow a canonical
  Spec name.
- Revenue events MUST carry `value` + `currency`, and a stable
  external id when one exists (order id, invoice id) — dedupe depends
  on it.
- Do **not** invent one event per button or widget. Use the canonical
  Apex Spec 1.8.0 behavioral events with structured properties so every
  action reads as plain English on Live Activity and Person Timelines:
  - **Automatic web capture (zero code, default on in `apex.js`)**:
    `scroll_milestone_reached` (`25/50/75/100`), `form_started`,
    `outbound_link_clicked`, `file_downloaded`, `content_copied` (length
    only, never copied text), `page_left`, and `web_vitals_measured`.
    Add `data-apex-section="<id>"` to any section for automatic
    `section_viewed`, or `data-apex-event="<name>"` on clickable controls
    for zero-JS declarative tracking.
  - **Marketing & demo intent (`marketing_intent` pack)**: `cta_clicked`,
    `demo_interacted`, `pricing_interacted`, `comparison_viewed`,
    `faq_toggled`, `section_viewed`.
  - **Product UI & workspace chrome (`product_ui_depth` pack)**:
    `navigation_clicked`, `menu_opened`, `filter_applied`, `sort_changed`,
    `date_range_changed`, `tab_switched`, `modal_opened`, `modal_closed`,
    `drawer_opened`, `drawer_closed`, `theme_changed`,
    `notifications_opened`, `notification_clicked`,
    `notifications_marked_read`, `notifications_cleared`, `banner_clicked`,
    `banner_dismissed`, `setting_updated`, `data_exported`,
    `entity_viewed`, `environment_switched`.
  - **Dashboard & widget customization (`dashboard_widgets` pack)**:
    `widget_moved`, `widget_resized`, `widget_added`, `widget_closed`,
    `widget_expanded`, `widget_collapsed`, `widget_interacted`.
  - **Storefront browse & media (`commerce_browse` + `video_and_support`)**:
    `product_selected`, `product_option_selected`, `product_media_viewed`,
    `promotion_viewed`, `search_results_viewed`, `video_started`,
    `video_progressed`, `video_completed`, `support_chat_started`,
    `support_chat_ended`.
  - Use `ui_action` only as a catch-all when no specific canonical event
    fits, and prefer `outbound_link_clicked` over legacy `click`.

## Maintainability: typed event wrapper + editor rule

When wiring a codebase (especially a SaaS app or multi-page marketing site),
do **not** scatter raw `apex.track("...", { ... })` strings across components.
Instead:

1. Call `get_event_spec({ vertical, site_kind, surface })` (or a specific
   `pack`) so you scan against the workspace's exact packs.
2. Create ONE thin typed helper module in the merchant's repo (for example
   `src/lib/analytics/apex-events.ts`) exporting small typed functions
   (`trackNavigationClick`, `trackFilterApplied`, `trackWidgetResized`,
   `trackCtaClicked`, `trackDemoInteracted`, etc.) that validate shapes and
   delegate to `apex.track(...)` / `Apex.track(...)`.
3. Add a short project rule (`.cursor/rules/apex-event-registry.mdc` or
   matching editor rule) instructing future edits to wire every new button,
   modal, drawer, filter, tab, widget, or form through that registry using
   canonical Apex Spec names.
4. Run `get_wiring_status` after exercising the flows and verify the
   **Behavioral pack coverage** section shows every expected pack lighting up.

## Migrating from GA4, Segment, Amplitude, or Mixpanel

Common competitor spellings resolve cleanly through built-in Apex Spec aliases
(`form_start -> form_started`, `file_download -> file_downloaded`,
`video_start -> video_started`, `video_progress -> video_progressed`,
`video_complete -> video_completed`, `view_promotion -> promotion_viewed`,
`select_item -> product_selected`, `view_search_results -> search_results_viewed`,
`purchase -> order_placed`, `tutorial_complete -> onboarding_completed`,
`trial_ended -> trial_expired`). Always author new calls with the canonical
`thing_past_verb` Apex Spec name.

## Vertical event sets (Vertical Widget Packs, 2026-07)

Scan-first additions per vertical — wire where the truth lives:

- **SaaS**: subscription webhooks → `subscription_event` with a CLOSED
  action enum (start/renew/upgrade/downgrade/cancel/reactivate/
  trial_convert). MRR-bearing actions REQUIRE `amount` + `period_type`
  (monthly|annual|quarterly|weekly) — quarantined for MRR otherwise.
  `seat_count` unlocks seat growth. Account traits: `account_id`,
  `plan`, `mrr`, `arr`, `seat_count` (typed via ApexAccountTraits).
  For account-level rollup (B2B): send a nested `account` object on
  `identify` — `identify(user.id, { account: { id, name, plan,
  seat_count } })` — so revenue rolls up to the company, not the seat.
  For an intermediate org-unit layer (workspaces / teams / projects),
  add `groups[]` on the SAME identify: `groups: [{ id, name, kind,
  parent_id?, role? }]`. Each group becomes a sub-account of `parent_id`
  (defaults to `account.id`) and the user is linked to it. snake_case
  sub-keys; a group only attaches under an account the user is already
  anchored to. Read back via MCP `list_accounts` / `list_sub_accounts`
  / `get_contact_groups`.
- **Sales-led (B2B, agencies, services)**: when a lead's stage changes
  in the CRM, send `lead_qualified` (with `lead_id`, `stage`, optional
  `value` + `currency`) or `lead_lost` (with `lead_id`, `stage`,
  `reason`) from the SERVER, carrying `account_id` so a company-level
  key event can count the company. Never fire them from the browser.
  Make them key events with `create_key_event` (category
  `qualified_lead` for qualified).
- **E-commerce**: returns pipeline → `return_requested` / `return_completed`
  (goods back) alongside `purchase_refunded` (money back — now carries
  optional `product_id` for per-SKU attribution). Never conflate the two.
- **Marketplace**: supply (`seller_signup`, `listing_created`,
  `payout_sent`), demand (`search` WITH `results_count`,
  `listing_viewed`, `seller_viewed`, `item_saved`, `inquiry_started`,
  `offer_submitted`, `match_created`), outcome
  (`transaction_completed` — SERVER, with `amount` (GMV), `fee_amount`
  (the take — the ONLY field credited as revenue), `buyer_id`,
  `seller_id`, `listing_id`, and `category`/`geo`/`price_band` slices),
  trust (`transaction_canceled`, `dispute_opened`, `review_submitted`
  with `rating`). Legacy vocabularies (`supply_signup`,
  `demand_signup`, `first_transaction`, `marketplace_*`) resolve via
  built-in aliases — never wire them as new names.
  Identify traits: `marketplace_side`, `is_buyer`, `is_seller`,
  `store_name`, `seller_id`, `payout_method` (ENUM
  stripe|paypal|bank_transfer|other — never instrument details).
  Roles are event-derived and append-only; dual-hat users carry both.
- **Gaming & contests** (skill gaming, real-money tournaments, fantasy,
  sweepstakes, venue contests; Apex Spec 1.7.0). Money moves both ways
  here: a player pays an entry and can win a prize, and revenue is what
  the operator keeps. Use the gaming events below instead of the commerce
  event `deposit_made` and the ordinary game events `game_started` and
  `game_completed`. Keep earlier events on record. Don't send both names.
  - Identity: `kyc_started` (app), `kyc_verified` (SERVER, once per
    player).
  - Wallet: `wallet_deposited` (SERVER, `value` + `currency`). A deposit
    is the player's own money. It is never revenue: do not put it on a
    Revenue key event.
  - Entries: `contest_entered` with `contest_id`, `entry_id` and `value`
    (what the player paid; send 0 for a free entry). A buy-back is a NEW
    entry with its own `entry_id` and `is_rebuy: true`. When players fund
    the prizes and the operator keeps a fee, send the fee as
    `fee_amount`: the fee is the revenue and `value` is volume. Send
    anything paid from the SERVER.
  - Attempts: `play_started` and `play_submitted` (app, `play_id` on
    submit), then `play_verified` when the attempt is accepted or
    `play_rejected` when it is refused (`reason` required, `rejected_by`
    review|automatic). Submitted and verified are two moments: only
    `play_verified` is the player's activation.
  - Results: `contest_completed` once per participant (`entry_id`,
    `entry_type`, `rank`, `score`) and `contest_won` per prize (SERVER;
    stable `prize_id`, `value`, `funded_by` operator|promotion|pool|sponsor,
    `prize_kind`: `cash` for money, and for any
    other prize send what it cost as `reward_cost`). Only a prize the
    operator paid for lowers revenue.
  - Money and close: use the business's server. Pass `end_user_id` to
    `send_server_event` for a player; use top-level `endUserId` in HTTP.
    `contest_entry_refunded` reverses an entry; `contest_canceled` cancels
    the whole contest. Retry `contest_cancellation_pending` after
    `Retry-After` with the same request and IDs.
    End play with `contest_defined` and `status: "completed"`. Confirm
    the books separately with `contest_settled`: `contest_id`, `entry_count`
    (free, rebuy and refunded entries included), `refunded_entry_count`,
    `prize_count`, `statement_version` and `final: true`. Neither needs
    a player. Read `data.contestSettlements`, not just `received`. A
    matching live statement is not proof a partner was paid.
  - Self-exclusion: `player_self_excluded` or identify with `self_excluded: true`
    stops marketing and ad targeting, not required notices. `until` is informational.
    Only an explicit workspace-admin action or `player_reinstated` from the
    shop's verified server ends the break. Don't infer a return from a false trait.
  Never send `contest_entered` or `contest_won` from an app or a browser
  and expect money: they count as money only from the workspace's server
  key or a connected contest processor.
  Key events Apex names for these (each a noun for the moment): "Verified
  identity" (`kyc_verified`, sign-up), "Contest entry" (`contest_entered`,
  engagement), "Verified play" (`play_verified`, activation), "Finished
  contest" (`contest_completed`, completion), "Contest win" (`contest_won`,
  retention), "Identity check" (`kyc_started`, engagement). The
  usual main goal is "Paid entry": `create_key_event` with `category:
  "purchase"` and `sources: [{ type: "custom_event", event_name:
  "contest_entered", where: [{ field_path: "value", operator: "gt",
  value: 0 }] }]`. A key event that hears `contest_won` can never mean a
  purchase, and Apex refuses to send one to an ad platform as a purchase.

## Your funnel

Before wiring an event to a funnel step, call `get_funnel_steps` (or `list_funnel_templates` while proposed) and read each step's one-sentence `definition` alongside the Apex Spec event description. Key events move a person forward along steps, into **They left**, or stay **Counted, not a step**. Always run `preview_funnel_steps` and wait for the owner's yes before accepting or saving a funnel change.
