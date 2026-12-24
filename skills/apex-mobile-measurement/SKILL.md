---
name: apex-mobile-measurement
description: Checks Apex mobile setup on iOS and Android, push notifications, deep links, native SDK events, install attribution, SKAN and MMP migrations. Use for missing installs, missing device events, notification taps and app experiments.
---

# Follow one person from a tap to a verified outcome

Start with `get_setup_state`, `list_workspace_environments`, `get_wiring_status` and the mobile and server parts of `get_event_spec`. Verify the workspace, actual shipped platforms and installed SDK versions. Separate **Production**, **Beta**, **Dev** and **Unclassified**. A real device running a Beta build isn't Production. A test event isn't proof of a live integration.

## Where the evidence comes from

1. Inventory the actual app router, screens, visible controls, modal and tab transitions and embedded provider screens. Assign each action to one emitter: app, native bridge, WebView or documented provider callback. A dismissal isn't proof of completion. A provider that supplies only results can't prove taps.
2. Check startup, sign-in, restored session, sign-out and account switching. Preserve consent and environment boundaries across offline retries. Use a stable account identifier; never place a server key in an app. A fresh install, an update, a foreground return and an app open are different observations.
3. With permission, use `apex_recent_events` on the intended build. Match event ID, platform, release channel, app version, build number, screen, control and observed outcome. Check that the action arrived once. Distinguish observed, implemented but unverified, unsupported and missing. Omit raw identifiers, input text, balances, device addresses and private logs.

## Push and Inbox

- `get_push_status` reports configuration and registrations. A key on file, a device address, OS permission, channel preference and actual delivery are separate checks. An old imported token may not prove the current owner or app build.
- `push_enabled` is a real change to granted permission, not a launch or a token registration. Use a personal Adoption Milestone with `finish_when: "this_person"`; keep it off pending review. Don't synthesize events or set `has_push_token` through identify.
- Use `reachable_on` with `mobile_push` before a push-only experiment. Preview each arm's plain-text title, body and tap destination with and without optional fields. A push can be refused even with a valid token. Never send a test to an arbitrary phone. Only use `send_test_push` after the owner identifies and confirms the exact supported test device and build.
- For a mobile code experiment use `surface: "mobile"` and the installed SDK's actual API. Capacitor returns `{ variant, eligible }` from `Apex.getVariant({ experimentId })`. Show Control when ineligible. Confirm both variants on device in an authorized debug build. Live assignments follow approved activation, never a draft.

## Links and attribution

Use `get_link_domain`, `list_apex_links` and the real app routes. A verified DNS record does not prove that a signed build handles that host. Check Apple's associated domains and the Android app association, a web-only landing and a store destination separately. Do not invent paths, IDs or a provider's ability to open one specific contest.

For each important link or notification tap, verify closed app, warm app, sign-in continuation, offline retry and unavailable content. Preserve the destination through login. Record successful arrival only after the intended screen or item is visible. A tap, redirect, first install, app open and successful arrival are five different claims.

Read `get_skan_schema`, `get_mmp_migration`, `get_conversion_source_of_truth` and `list_ad_platform_sends` before changing measurement. Compare Apple's reported values against their configured meaning. Keep the current reporter until the owner approves migration. Switching a network to Apex can release up to seven days of held conversions. No change during an audit.

Hand off a short evidence list by platform and build, exact gaps, owner-only console steps, and one next verification per gap. Don't promise a fix is on devices until the signed candidate is checked.
