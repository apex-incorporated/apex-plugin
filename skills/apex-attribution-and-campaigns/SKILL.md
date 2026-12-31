---
name: apex-attribution-and-campaigns
description: Measures Attribution, Apex Links and Campaigns, organic social posts and ad platforms. Use when creating or backfilling Apex Links, tagging social posts, comparing channels, setting up eligible conversion sends or buyer lists, or checking Apple Ads installs and spend.
---

# Apex Attribution, Campaigns, Links, and Ads (MCP)

Apex attributes revenue, Key Events, and people on one shared ruler across paid ads, organic social posts, Apex Links, partner codes, and owned channels. Always pull the workspace's Key Events (`list_key_events`) and active credit model before interpreting performance or proposing changes.

## Tool Map

| Area | Tools |
|---|---|
| Attribution & Efforts | `get_efforts`, `get_source_performance`, `get_funnel`, `get_channel_economics`, `list_next_moves`, `set_attribution_model` |
| Apex Links & Domains | `create_apex_link`, `create_apex_links_for_content`, `list_apex_links`, `update_apex_link`, `archive_apex_link`, `set_apex_link_post`, `get_link_domain`, `set_link_domain`, `check_link_domain` |
| Apex Campaigns | `list_apex_campaigns`, `create_apex_campaign`, `update_apex_campaign`, `add_apex_campaign_member`, `remove_apex_campaign_member`, `delete_apex_campaign`, `set_campaign_steps`, `list_site_pages`, `get_campaign_journey`, `update_campaign_journey`, `get_campaign_funnel`, `get_campaign_content`, `rename_campaign_content`, `sync_campaign_platform_tests`, `create_campaign_follow_up_journey` |
| Organic Social | `get_network_performance`, `list_organic_posts`, `get_organic_post`, `list_organic_followers`, `link_organic_post`, `decline_organic_post_suggestion` |
| Paid Ad Sends & MMP | `get_conversion_source_of_truth`, `set_conversion_source_of_truth`, `recheck_ad_senders`, `preview_ad_platform_send`, `add_ad_platform_send`, `list_ad_platform_sends`, `remove_ad_platform_send`, `create_google_purchase_conversion`, `get_mmp_migration` |
| Buyer Lists (Audiences) | `list_audience_goals`, `add_audience`, `list_audiences`, `update_audience`, `remove_audience`, `list_audience_removals`, `retry_audience_removals` |

## 1. Reading Attribution and Comparing Credit Rules

1. Call `list_key_events` first so you lead with the workspace's real main goal (never guess which event matters).
2. Call `get_efforts({ grain: "campaign" })` (or `channel`, `ad`, `link`, `post`) for spend, people, Key Event reaches, and cost per result. Drill into a campaign's ads with `get_efforts({ grain: "ad", parent_grain: "campaign", parent_ref: "<ref>" })`, or inspect who a row brought with `people_of: "<ref>"`.
3. Quote missing spend as not recorded, never `$0`. Never divide organic results by ad spend. Treat `"Platform ROAS"` as the ad network's own claim and never add it to Apex's people or revenue.
4. Try alternative attribution rules read-only (`get_efforts({ grain: "channel", credit_model: "linear" })`) before changing the workspace setting. Only call `set_attribution_model` after explicit owner approval (it re-credits historical views).
5. Before recommending a budget cut or scale move, call `list_next_moves({ grain: "campaign", ref: "<ref>" })`. When Apex holds advice back due to small sample size, repeat `whatWouldChange` instead of advising on 1-2 conversions.
6. `get_channel_economics` distinguishes revenue LTV:CAC from gross profit LTGP:CAC. Show the named metric. Use `get_growth_reality` for the overall global holdout, not to prove that one ad caused a sale. See apex-revenue-and-economics.

## 2. Apex Links and Custom Link Domains

After ads are connected, create a paid Apex Link before inventing manual UTMs:

1. Check `get_link_domain` first. One custom link domain per workspace is free with no card required. To put links on the merchant's own host (for example `get.brand.com`), ask the owner for the host, call `set_link_domain({ host })`, hand them the exact DNS record (`short_name` and `full_name` with host-specific warnings), then verify with `check_link_domain`.
2. **Tag every social post and ad with `campaign_name` + `variant` (never stuff them only into `slug` or `name`):**
   - `campaign_name` = the launch, offer, or content series (for example `john-daly`, `tutorials`, `winners`, `spring-launch`).
   - `variant` = the specific post, video, or creative (for example `believe-in-yourself`, `founder-story`), identical across every platform so Apex rolls up one piece of content across networks and compares organic vs. paid side by side.
   - Omit `slug` unless the owner wants a specific short path; Apex auto-names cleanly from campaign + platform (`john-daly-instagram`) and reuses identical links (`reused: true`). Never put `facebook-` / `instagram-` in the slug to identify the platform, because Apex tracks the platform from `platform`.
3. Call `create_apex_link` (paid medium by default; pass `placement: "social-post"`, `"social-bio"`, or `"other"` with `source` for unpaid placements so organic traffic never lands in paid reporting). Never reuse an organic post link in a boosted or paid ad; create a separate `paid-ad` link with the same `campaign_name` and `variant`. On Instagram and TikTok (where captions aren't clickable), use `social-bio` for the profile link and `social-post` for story stickers, link hubs, DMs, or comments.
4. For one piece of content going to several networks (organic + paid, including backfilling already-published posts), call `create_apex_links_for_content({ campaign_id, variant, destination, places: [{ placement, platform, post_url }] })` (or pass `campaign` for a series name when there is no saved Apex Campaign). You can also attach or update live post URLs later with `set_apex_link_post({ slug, post_url })` so YouTube, TikTok, and X covers populate automatically.
5. Edit or backfill existing links without losing their slug or clicks via `update_apex_link`: it accepts `campaign_name`, `variant`, `post_url`, `name`, `destination_url`, `ios_url`, `android_url`, and `store_routing` (`false` for web-only pages, `true` for configured App Store / Play Store routing). When backfilling organic social links, always match on `post_url` or the synced post's caption/content first (`list_organic_posts`) rather than parsing tags from the slug alone — different posts on Facebook, Instagram, or TikTok frequently share or reuse similar slugs. Check clicks via `list_apex_links` and ask before calling `archive_apex_link` on a link with traffic.

## 3. Cross-Platform Apex Campaigns (Seen to Bought)

An **Apex Campaign** groups Meta, Google, LinkedIn, and TikTok campaigns, Apex Links, organic posts, landing pages, and follow-up Adaptive Journeys under one name:

1. `create_apex_campaign({ name })` and attach ad platform campaigns via `add_apex_campaign_member` (check `unlinked_platform_campaigns` from `list_apex_campaigns`). Never create a duplicate campaign with the same name.
2. Inspect the full customer path (`Seen -> Clicked -> Landed -> Acted -> Followed up -> Bought`) with `get_campaign_journey({ campaign_id })`, add seen landing pages via `list_site_pages` + `update_campaign_journey`, or import Meta/Google native ad tests with `sync_campaign_platform_tests({ campaign_id })`.
3. Read the non-increasing funnel, cost, cohort LTV/LTGP, CAC payback, sample traces, and top Next Moves with `get_campaign_funnel({ campaign_id, start, end })` (or `compare: "previous_period"` / `compare_campaign_id`). Never call an ad a "winner" from `verdict` (`lowest_cost_per_customer` is observational comparison, not a randomized test); only say "winner" when a test's `call.state === "winner"`.
4. Launch follow-ups cleanly with `create_campaign_follow_up_journey({ campaign_id })` (drafts a `brought_by_campaign` segment, email, wait, and goal/churn auto-exits, returning a review link before publishing).

## 4. Organic Social Posts

Connect organic social accounts separately from ad accounts via `start_integration_install` (`meta-organic`, `instagram-organic`, `tiktok-organic`, `youtube-organic`, `threads-organic`, `linkedin-pages`). Read results with `get_network_performance`, `list_organic_posts`, `get_organic_post`, and `list_organic_followers`. When `get_organic_post` returns a `suggestion` matching an Apex Link, ask the owner before calling `link_organic_post` or `decline_organic_post_suggestion`.

## 5. Paid Ad Conversion Sends (CAPI / Offline Conversions) and MMP Migration

Apex never sends conversions to an ad platform until the owner confirms whether another pixel, Tag Manager tag, or MMP already sends them:

1. Read `get_conversion_source_of_truth` and check existing reporters. Before asking for approval, explain that switching a network to `apex_exclusive` can send up to seven days of held sales and installs immediately; `external_owner` drops held sends. This is not a reporting preference. Only apply the owner's exact choice with `set_conversion_source_of_truth`. Use `recheck_ad_senders` after an old sender is off. Apple Ads measurement is not a conversion forwarding destination.
2. During an AppsFlyer migration, read `get_mmp_migration`, keep AppsFlyer active until its remove step, preview each network with `set_conversion_source_of_truth({ network, mode: "apex_exclusive", dry_run: true })`, and switch only after explicit owner approval.
3. Before enabling any conversion send, call `preview_ad_platform_send` (with `key_event_id` or `event_name` + meaning). Show the owner which platforms will receive it, the mapped event names, 30-day volume, estimated monthly send cost, and any open legal acknowledgement links. Only call `add_ad_platform_send({ ..., confirm: true })` after explicit owner approval.
4. For Google Ads accounts without an "Import from clicks" conversion, offer `create_google_purchase_conversion({ confirm: true })` after owner approval. In Gaming & Contests workspaces, paid entry sends are opt-in and a prize (`contest_won`) can never be sent as a purchase.

## 6. Buyer Lists (Ad Platform Audiences)

A Buyer List syncs a workspace Segment to eligible Meta, Google, LinkedIn or TikTok accounts:

1. Call `list_audience_goals` (`win_back`, `stop_paying`, `interested`, `lookalike`) and `list_audiences` to see what already exists and which networks are eligible.
2. Tell the owner who enters and where. `add_audience` defaults to immediate sync and all eligible platforms. Specify only approved platforms, with `confirm: true` after approval. A value-based lookalike is Meta-only.
3. `update_audience` can preview `would_delete_from` before `confirm_delete: true`. Full removal has no preview: inspect `list_audiences` and its reached platforms before asking for explicit, irreversible removal via `remove_audience` with `confirm: true`. Never edit an Ad holdout's list here.
4. Monitor privacy removals with `list_audience_removals` and `retry_audience_removals` so anyone who opted out or requested deletion is removed from every ad list cleanly.
