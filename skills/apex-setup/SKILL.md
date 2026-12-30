---
name: apex-setup
description: Set up Apex in a repo from the editor. Sign in by browser approval, find or create the workspace this repo belongs to, name it, install and wire events, pick the conversion, work the Set up Apex checklist, stop for browser steps, and end on a first experiment or message. Use when someone says "set up Apex", "install Apex", "connect Apex", or runs /setup-apex.
---

# Set up Apex in this repo

The owner should be looking at live data a few minutes after asking. They only open a browser when a person has to sign in, pay, or own a console or DNS.

Four rules hold the whole way:

- **No tool marks a step done.** Steps finish when the real thing happens: the name is saved, events arrive, the domain verifies. If a step looks stuck, the thing it waits on has not happened.
- **The owner's "no" is theirs.** Record a skip or decline only after they say so, in their words.
- **Every setup reply names the workspace it wrote to** (`workspace`). If it is not this repo's workspace, stop and switch before the next write.
- **Compact mode:** If your client lists only core tools plus `find_apex_tools`, look up any tool named below with `find_apex_tools({ names: ["..."] })` and run it through `call_apex_read` or `call_apex_write`.

The same steps run as the `/setup-apex` prompt.

## 1. Sign in
Call get_setup_state. Hosted chat is already signed in: confirm the workspace with list_workspaces, skip editor login and hand off repository steps if you cannot see the code. In the local editor, if the reply carries an approval link, show it, call wait_for_apex_approval, then carry on. Never ask for, paste, or save an API key to set up. If a reply starts with APEX_WAITING_FOR_ACCESS, give the link it names and stop.

## 2. Which workspace is this repo
Read .apex/workspace.json. If it exists, switch_workspace to its workspace_key. If not, look for an Apex snippet or SDK workspace key in the code. If neither exists, ask the owner once: an existing workspace (list_orgs shows them by organization), a new one in an existing organization (create_workspace), or a separate company (create_organization). Confirm before creating either. Save the binding on approved setup work; commit only with permission. Every setup reply names the workspace it wrote to; if it is not this repo's workspace, stop and switch.

## 3. Name the workspace from the repo
If get_setup_state shows first-run incomplete, name the merchant before inventing events. Read the repo (package name, README, site config) and propose the organization name, workspace name, what the organization does, how people convert, and the website. Confirm with the owner, then save with update_organization and update_workspace. Set site_install to codebase when you install from this repo.

For paid contests, `update_workspace` accepts `restricted_paid_regions` (the complete list of ISO 3166-2 codes). Confirm the list with the operator, never guess it. Edits take priority over the processor per region. Filter every route into a paid offer with `paid_eligible` equal to boolean `true`. Apex uses verified identity (`kyc_verified` from a server or processor) and the last region at identification. A server identify or authenticated import can override that with an explicit boolean, never a browser. The filter selects a segment, not a universal send block. Review `paid_eligibility` warnings from `publish_journey` with the owner.

For Gaming & Contests workspaces:
- **Server evidence:** Use `send_server_event` with `test_mode: true` for an approved practice trace; never create live money or send a live settlement to light a setup indicator. Pass the business's `end_user_id` separately from `visitor_id` on player events. In the HTTP body that is top-level `endUserId`. Keep a stable `event_id` and a distinct `entry_id` for each rebuy. Give each prize its own `prize_id`.
- **Three separate steps:** `contest_completed` is one player's result. `contest_defined` with `status: "completed"` ends play. `contest_settled` compares an independent statement with the books. The last two describe the whole contest and need no player. A green event name, accepted request or QA result never proves live verification. Match the statement version and scope, review discrepancies, and require `verifiedForLive: true` in the server response. Approval and partner holds still apply.
- **Browser-only owner confirmations:** An organization owner must accept the Gaming & Contests Addendum in Apex in a browser before switching a workspace to Gaming & Contests (or connecting a contest processor), and must confirm each advertising platform's approval to advertise real-money contests in Apex before conversions or audiences turn on. Never try to confirm either via MCP or an API key.
- **Funnel:** `list_funnel_templates` includes `competitive-gaming` (Installed, Signed up, Verified, Entered play, Activated, Paid player as main goal, Regular player; 30-day quiet exit; Wallet deposit and Contest win counted beside the funnel). Preview with `preview_funnel_steps` before asking the owner to accept.
- **Starter segments & journeys:** Gaming workspaces get six vertical-scoped starter segments (identity pending, verified not played, playing free and eligible for paid play, winners, paid not yet winners, quiet 30 days) and five journey templates (`gaming-kyc-nudge`, `gaming-first-contest`, `gaming-free-to-paid`, `gaming-winner-momentum`, `gaming-winback-30d`). Paid-play pitches must filter on `paid_eligible` equal to boolean `true` and must never target losses. Always keep journeys in draft until the owner reviews them on the Apex canvas and says yes.

## 4. Install and wire events
Install the SDK or snippet the checklist names. Read get_event_spec before writing track calls, scan the code for what the site actually does, and report it with propose_wiring_plan. Wire those events. Do not invent event names to make a step look done. Then watch them arrive with apex_recent_events and get_wiring_status before moving on.

Mobile: audit iOS and Android separately. Inventory screens, buttons, links, tabs, toggles, modals, cards and scroll panels across WebView, app-native and embedded SDK surfaces. Keep working calls. Use one typed registry, public labels and stable object IDs. No raw input, identity details, balances, payment details or logs. Check installed SDK callbacks and analytics delegates. On Capacitor use `Apex.track({ type, data })`; autoTrackInteractions is opt-in and includes untagged window scroll milestones as well as tagged WebView elements. Choose one emitter per action across native and JS. Never infer taps or money.

An event name in get_wiring_status is not coverage. A website hit or another screen cannot verify a mobile control. With approval, match an apex_recent_events trace to the workspace, platform, release channel, app version, build number, action, screen, object and observed outcome. Keep test and production evidence separate. Report each control: observed on device, implemented but untested, missing, received but not displayed, or not exposed by provider. A provider with a confirmed outcome but no tap callback proves only the outcome. Never claim full coverage without the inventory and matching proof.

For example, a tap on Save in a product sheet is not the Save button on a list. Check the installed plugin before using `data-apex-event`, `data-apex-section` or `data-apex-scroll`. Verify each action in a short time window with `apex_recent_events`, then inspect a safe test `event_id`. A missing build number or an ambiguous trace means unverified. Do not turn on capture, trigger purchases or send ads to prove setup.

## 5. Check what the business counts
Read list_key_events and get_authoring_brief first. Check the conditions, scope and actual arrivals. Reuse the matching Key Event. Only with the owner's approval use create_key_event for a missing outcome or update_key_event to change the main one. Reporting never changes the main Key Event.

For Engagement, read `get_wiring_status` first. Show the owner what counts as active across surfaces (Web, Mobile, Server, MCP / AI editors), what counts as one-time activation, the Dormant and Churn day lines (defaults: 14d/30d SaaS/Gaming/Mobile/Other, 21d/45d Agency, 30d/60d Marketplace, 30d/90d E-commerce), and which Key Events are left out. Every vertical ships a zero-config **Reference Standard Engagement Blueprint** — if a workspace drifted (for example, counting only one-time setup milestones instead of recurring usage), offer `set_engagement_analytics({ apply_reference_blueprint: true })` or adjust `dormant_window_days` / `churn_window_days` / `qualifying_key_event_ids` / `activation_key_event_ids` after the owner agrees. Read `get_wiring_status` again. A saved selection isn't proof it's counted: if the reply says conditioned Key Events are left out, explain that. Never replace a condition with its bare event name.

In Gaming, a wallet deposit isn't a sale or a paid entry, even when the app calls it `deposit_made`. Ask for the server's actual entry and prize events. Don't treat client reports as verified money.

## 6. Work the checklist
Call get_setup_state after every write and work the next step with the tool it names. When the owner says a step or area is not for them, record it with skip_setup_step or decline_setup_area, in their words. Never record one to make progress look finished. No tool marks a step done; steps finish when the real thing happens.

### Preflight an existing workspace
Confirm the workspace, then run `audit_workspace_adoption` once as an administrator. This read does not repair settings, publish drafts or send anything. Show the owner the affected items and any checks that were unavailable. A platform missing from the recent sample is not proof it is unused.

1. Compare `list_workspace_environments` with the platforms the business actually ships. A working banner or Universal Link does not prove the App Store listing is set. Confirm the listing and platforms before changing either. Adding a store listing does not rewrite existing links.
2. Read `get_link_domain` and `list_apex_links`. Test the website landing separately from the app download. For an existing link, `update_apex_link` accepts `store_routing: false` for the website or `true` for configured stores. Explicit `ios_url` / `android_url` values win; `null` clears one. On iPhone, web-only links are excluded automatically. For future landings, `set_app_links` accepts literal `ios_web_path_prefixes` such as `["/news/", "/web-"]`. Apple may cache changes for 24–48 hours or longer.
3. Review old shared-domain links in Settings → Links. Let the owner choose the letters to update. Only drafts change. Check both the live and draft versions, push and inbox copy, destinations and all variants with `get_communication` and `preview_communication`. Verify that inactive Milestones are intentional. For Gaming & Contests, product costs apply to separate goods, not contest payouts.
4. Confirm that a code experiment has a real assignment call on its intended page. A loaded snippet alone is not proof. Use `window.apex.getVariant` on plain websites. Never claim the browser can choose the first HTML.
5. During an AppsFlyer comparison, read `get_mmp_migration`. Use its verified SKAN host. While AppsFlyer manages Apple's conversion values, set `autoTrackInstall: true, autoConversionValues: false` when initializing Apex. Check the observed values, build and time, not defaults. Missing and mixed evidence require verification. Preview each network with `set_conversion_source_of_truth({ network: "meta-ads", mode: "apex_exclusive", dry_run: true })`. Keep the current reporter until the owner has reviewed the holds, disabled the corresponding external sender and expressly approved switching.

## 7. Browser steps
When the next step needs a person (payment, an ad or app store console, DNS, legal acknowledgements), give the link and the reason from the checklist and wait. Use start_integration_install for GitHub, Stripe, ad platforms, and Google Analytics; it polls until connected. After ads are connected, make a paid Apex Link before inventing UTMs. Checklist links open a focused single-step screen in Apex and tell the owner when to return to the editor. Apex sends nothing to an ad platform until someone says whether another tool already sends there. Read get_conversion_source_of_truth first: Apex has already checked the website's tags, Tag Manager, and what each connected platform receives, and each finding names the other senders, how to turn each off, what Apex couldn't see, and a suggested answer. Check the repo for AppsFlyer, Adjust, Branch or Singular, show the owner the suggestion, and record their pick with set_conversion_source_of_truth. A suggestion is not an answer. After they turn a sender off, run recheck_ad_senders. If the app already uses AppsFlyer, record AppsFlyer as the sender for its networks before wiring ad sends, then follow get_mmp_migration: keep AppsFlyer in the app until its remove step, and use the event names and SKAN report address it gives.

## 8. First value
Show actual arrivals with apex_recent_events and its live stream link. Read the industry event and belief Spec with get_event_spec and list_belief_library. Compare list_key_events, list_beliefs and plan_experiment against past tests, calibration and reachable volume. Library ideas are not evidence. Propose one feasible experiment or use recommend_communications for a draft message. Explain why. Get approval before creating drafts, and separate approval before publishing.

Before drafting the first customer-facing email, push, or experiment copy, check whether `.apex/brand-voice.md` and `.apex/brand-truth.md` exist in the repo. If not, offer a quick, skippable step to draft both in the merchant's repo from their live site, codebase, and top-performing `list_organic_posts({ sort: "views", limit: 20 })` for owner review so future messaging sounds authentically like the brand without inventing unapproved claims or leaking private contact data (named customer stories must come only from public merchant sources or `.apex/brand-truth.md`). To complete the workspace's **Set up experiment guardrails** checklist step, create all 5 guardrail files (`.apex/brand-truth.md`, `.apex/brand-voice.md`, `.apex/lexicon.md`, `.apex/experiment-rules.md`, `.cursor/rules/apex-experiment-guardrails.mdc`) and run `record_guardrail_files({ repo_root })` after owner review.

## Handing off drafts to a team or client
Follow **apex-messaging-craft**. Separate existing live programs from proposed improvements and saved drafts. Link to the actual workspace. Never claim everything is off without checking. Before new work read the relevant guide via `get_apex_skill` for Segments, mobile measurement, revenue and economics, or Attribution and Campaigns.

## Vertical onboarding and starter bundles
- Before guessing vertical, pixels, or mobile apps on a new workspace, call `check_website({ url })` to inspect the live homepage for analytics tags, CMS, iOS/Android App Store links (`recommendMobileMeasurement`), and a suggested vertical.
- Once the Key Event funnel is accepted, call `preview_funnel_stage_bundle` (and `apply_funnel_stage_bundle` after approval) to draft stage journeys, emails, and non-overlapping Adoption Milestones in one step. Then follow the `apex-communications` skill to customize each draft with the workspace's Communication Theme, brand logo/socials, real codebase routes, and product visuals before publishing.
- When launching a Partner Program, call `list_partner_program_templates` first so you start from the same vertical defaults shown in Set up Apex (including the **Customer referrals (embedded)** template for 1-tap in-app referrals).
- For **Embedded Customer Referrals**, pass `embedded_enrollment: { enabled: true, allowed_return_url_prefixes: ["myapp://"], share_headline, share_subtitle }` on `create_partner_program` or `update_partner_program`. Mint 15-minute `embedToken`s server-side via `POST /api/v1/tokens/end-user` with `capabilities: ["partner:embed"]` (or use signed `userHash`), mount `<ApexPartnerShare />` or `useApexPartner()` from `@apex-inc/react`, and wire `Apex.shareReferral()` + `Apex.openPartnerPortal()` from `@apex-inc/capacitor-plugin` (or `@apex-inc/react-native`). Partners enroll in 1 tap with zero password/Cognito friction and verify via a 6-digit email code when connecting Stripe payouts.

## Visual approvals in the editor
Use the returned marketplace card when available. For letters, Adaptive Journeys and Smart Banners give the direct Apex preview or editor link. Nothing goes live until the owner sees how it looks and explicitly says yes:

- **Draft first, publish after approval.** `create_partner_program` creates a paused draft by default (`status: "paused"`, hidden from the marketplace). `create_journey_from_template` and `edit_communication` keep letters in draft until `publish_journey` / `publish_communication`. `set_smart_banner` accepts `dry_run: true` to review proposed copy before turning it on. Never set a partner program live (`update_partner_program` with `status: "active"`), publish an email/journey, or turn on a Smart Banner without the owner's approval first.
- **Partner program cards inline + Apex UI link for everything else.**
  - **Partner programs:** Show the Marketplace card and Terms and codes preview, or embed the returned `preview_image_path`. Also include the returned edit link (`/dashboard/partners/programs/<id>/edit`). Pass `updates: { status: "active" }` only on approval.
  - **Emails, Adaptive Journeys, and Smart Banners:** Do not try to redraw these in chat. Apex already renders light/dark mode, email client previews, the visual journey canvas, and Smart Banner settings (plus live dev-site rendering). Give a crisp summary and hand the owner the direct Apex UI link returned by the tool.

## Things that look done and are not

- Name Production (and optional Beta) sites with `list_workspace_environments` / `set_workspace_environments` before you trust the Production numbers.
- The owner's own visits count as people until `set_team_traffic` runs. Call it once during setup; it adds the address the editor is on. On a cloud machine, pass `add_my_address: false` and give the owner the team link it returns. For synthetic QA tests, Playwright suites, and monitoring canaries, pass `exclude_id_patterns` (wildcards like `*@mail.grokbot.com`, `*+qa*@example.com`, or `qa_*`) on `set_team_traffic` so test accounts are stamped as team traffic at ingest and kept out of Funnel, Engagement, Live Leads, Contacts, and ad sends without blocking the owner's own IP.
- `apex.js` automatically captures scroll milestones (25/50/75/100%), public form starts, outbound links, file downloads, copy metadata (never copied text), page exits, and Core Web Vitals once installed. Adjust any switch with `set_snippet_capture`. After wiring core outcomes and behavioral packs (`get_event_spec({ vertical, site_kind, surface })`), verify the **Behavioral pack coverage** section in `get_wiring_status`.
- Consent answers (`set_consent_posture`) are not a tap on the live site. The owner still taps Allow there.
- Saving consent answers does not finish the consent step. Whether Apex may send people to ad networks is the owner's own sign-off. Give them the link `set_consent_posture` returns.
- Experiment guardrails finish when the files are in the repo. Write them, have the owner read them, then call `record_guardrail_files` with the repo root.
- A GitHub install can come back waiting for approval. An owner of that account has to approve the Apex app first. Run `start_integration_install` again after they do.
- Sender-domain records issued are not verified. Poll `get_sender_domain` until it is.
- Check `get_sender_domain` first. A verified domain still needs a From address for this workspace. Ask the owner, save it with `set_sender_identity`, then confirm `sender_identity.using_own_domain: true`. A paused domain can't send.
- For a first-party domain ("Count Safari Private visitors"), start with `get_first_party_domain`. Only set a new host with the owner's approval. `set_first_party_domain` returns the validation records. After the owner adds them, `check_first_party_domain` returns the connecting record. Leave both in DNS. `active` means the domain is ready, not that the website uses it. Never install on an expired certificate or restart a failed setup automatically. After checking live tests, replace the old tag with `install_tag` exactly as given. Don't add a second tag. After deployment, look for `website_seen_at` from a real production page view. Only then is setup complete.
- A `[test]` line in `apex_recent_events` is a test send: yours from `apex_test_event`, or an app or site with test mode on. It does not prove the site or app is installed. Wait for a line without the tag.
- Legal acknowledgements stay on the page `start_integration_install` opens. You cannot click the ad consoles or the DNS registrar for them.

## Mobile push notifications (iOS & Android)

When setting up or debugging mobile push in a Capacitor / mobile repo, do the checks yourself instead of handing the developer a manual checklist:

1. **Check the SDK + iOS bridge in the repo first:** verify `@apex-inc/capacitor-plugin >= 2.12.2` (runs automatic Capacitor token capture and stamps build numbers), verify `AppDelegate.swift` forwards `didRegisterForRemoteNotificationsWithDeviceToken` to `Notification.Name.capacitorDidRegisterForRemoteNotifications` (or `ApexCapacitor.didRegisterForRemoteNotifications`), and verify the app calls `registerForPushNotifications()` + `Apex.identify(...)` on login.
2. **Store keys with `set_push_credentials`:** pass `environment: "production"` (default — covers both App Store and TestFlight, plus Xcode when using a Team-scoped Sandbox & Production key), plus an optional `environment: "sandbox"` call if the team uses Apple's separate Sandbox / Topic-specific key for Xcode debug. `key_id` is auto-parsed from `AuthKey_<ID>.p8` and `team_id` + `bundle_id` inherit from existing mobile config.
3. **Validate on a confirmed test phone with `get_push_status` and `send_test_push`:** call `get_push_status` to check keys, registered devices per build channel (`TestFlight`, `Xcode`, `App Store`), and any automatic 0-token diagnosis. Once the owner opens the build on their phone with notifications allowed, ask them to confirm the exact phone and build channel from `registered_ios_devices`, then validate delivery with `send_test_push({ registration_id, visitor_id, bundle_id, release_channel, confirmed: true })` (`"testflight"` or `"xcode-debug"`, never guessing a workspace phone or touching App Store users).

## The repo binding file

`.apex/workspace.json` is committed with the repo:

```json
{
  "workspace_key": "atlas-provisions-x1",
  "workspace_name": "Atlas Provisions",
  "org_name": "Acme Co"
}
```

The workspace key is not a secret; it already ships in the site's snippet. One editor install serves every workspace the person can reach, and each repo's file decides which one it is. `create_workspace` and `create_organization` return this file's contents in `repo_binding`.

## Example: two companies, one person

Noah is signed in with his personal workspace. He opens his company's repo and says "set up Apex in this repo." There is no binding file and no snippet, so the agent asks which workspace. He picks "a separate company". The agent creates the "Acme Co" organization, switches to its workspace, writes `.apex/workspace.json`, and runs setup. Back in his personal repo, that repo's file sends the agent to his personal workspace with no question asked.

## Keys are for servers

An API key is for a server or CI job that cannot do browser approval (`/apex-keys`). Never put one in a committed file. Receipt keys and server keys go in the host's secret store.
