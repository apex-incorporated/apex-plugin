---
name: apex-spec
description: The Apex Spec — one event vocabulary for a whole business — and the scan-first wiring method. Use whenever you are instrumenting a merchant's codebase with Apex tracking: audit the code for Spec opportunities FIRST, propose the plan, wire each event where the truth lives, then verify your own work.
---

# Apex Spec — scan-first instrumentation

The Apex Spec is ONE vocabulary for the merchant's whole business.
`order_placed` is `order_placed` whether it fires from the website,
the mobile app, or the backend — a data source is WHERE an event
fires, never a separate plan. Your job when wiring a codebase is to
find where each business truth already lives and instrument it there.

## The method (always in this order)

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

4. **Verify your own work.** Call `get_wiring_status` after wiring and
   iterate until every event you proposed reports `detected`. The
   merchant's page celebrates each first arrival — your verification
   loop is their receipt.

## Surfaces

- `web` — apex.js snippet (`apex.track`, `apex.identify`); `page_view` is automatic.
- `mobile` — Apex SDK (iOS/Android/React Native/Flutter/Capacitor); `app_open` auto-fires on `initialize()`. `screen_view` auto-fires on `@apex-inc/capacitor-plugin` ≥ 2.2.2 (History API instrumentation, URL-path screen names, opt out with `autoTrackScreenViews: false`); on other SDKs/older versions wire the `trackScreenView` helper into the router. Detect the platform from the repo — never ask.
- `server` — `POST /api/v1/events` with the workspace's `apex_sk_` key; the ground-truth lane for money events.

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
  typed fields, scope). A governed event behaves like a canonical one —
  trigger/goal-selectable, token-resolvable, validated, versioned
  (SchemaVer). It can never shadow a canonical Spec name.
- Revenue events MUST carry `value` + `currency`, and a stable
  external id when one exists (order id, invoice id) — dedupe depends
  on it.
- Do **not** invent one event per button. In-product chrome (named
  buttons, widget close/minimize/move, nav picks) is `ui_action` with
  `action` + `name` + optional `location`. Outcomes stay semantic:
  `integration_selected`, `setup_step_continued`, `integration_connected`.
  `click` is the snippet's outbound-link auto-event; do not use it for
  dashboard buttons.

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
