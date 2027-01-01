---
name: apex-partner-network
description: Build, run, and grow an affiliate or referral program on the Apex Partner Network via MCP. Use when a merchant wants to draft a partner program, set CPA or RevShare terms (including Gaming & Contests rules), invite partners, adjust rates, review and approve payouts, inspect fees, or vouch for a partner.
---

# Apex Partner Network (MCP)

Merchants offer programs, and each partner can join several with one `@handle`, each carrying its own terms, links, and payout history. Always name the exact program before changing any agreement or inviting someone.

## Tool Map

| Tool | When to use |
|---|---|
| `list_partner_program_templates` | Start here when drafting a new program so you pull the workspace's vertical defaults. |
| `list_partner_programs` | Browse existing programs, statuses, and default commission structures. |
| `create_partner_program` | Draft a new program (`status: "paused"` by default, hidden from the marketplace). Always show the Marketplace card preview + Apex UI link before activation. |
| `update_partner_program` | Edit terms, visibility, auto-payout policy, or set `status: "active"` ONLY after explicit owner approval. |
| `list_partner_program_members` | Inspect each partner's membership, active commission source (`program_default`, `membership_override`, `invite_override`), and links/codes. |
| `list_partner_codes` | Read active promo/referral codes tied to a program or member. |
| `invite_partner` | Invite a partner to an active program (with optional negotiated `custom_rate`). Handles multi-program overlap checks. |
| `update_membership_rate` / `reset_membership_rate` | Set a sticky per-partner commission override (or reset back to program default). |
| `apply_program_default_to_members` | Push updated program defaults to members on `program_default` (preserves sticky overrides). |
| `list_pending_payouts` | Inspect pending conversions awaiting approval, held items, aging buckets, and the exact verified `awaitingApproval.fee`. |
| `approve_payouts` / `reject_payouts` | Approval requires the reviewed IDs, `expected_fee` and payout approval permission. Rejection takes `conversion_ids` and optional `reason`, reverses the sales and opens an audit case. Get explicit approval for either action. |
| `get_effective_fees` | Disclose exact workspace facilitation fees (`bps`, `flatUsd`, `isCustom`). |
| `vouch_for_partner` | Bump a trusted partner's tier for 60 days (requires explicit owner indemnity acknowledgement). |
| `get_embedded_referral_funnel` | Read the 6-stage embedded customer referral funnel (`Prompt viewed -> Enrolled -> Shared -> Clicked -> Converted -> Paid`) and accrued balances waiting on Stripe/email setup. |
| `remind_unconnected_referrers` | Preview (default) or send (`confirm: true`, 30-day cooldown) a friendly "Cash waiting" reminder to embedded referrers who earned commissions but haven't connected Stripe yet. |
| `get_signed_sign_ins` / `set_signed_sign_ins` | Read the workspace sign-in secret for zero-backend-route `userHash` auth or toggle Signed sign-ins enforcement (admin only; never put the secret in client code). |

## Core Rules (Never Skip)

1. **Draft first, show preview, activate only after approval.** `create_partner_program` creates a paused draft by default. Show the Marketplace card with the returned preview and direct edit link (`/dashboard/partners/programs/<id>/edit`). Only after approval use `update_partner_program({ program_id, updates: { status: "active" } })`. Read back the saved agreement. A template is a suggestion: verify the window, initial and renewal rates separately. Never promise extra renewal months, hybrid or tiered terms absent from the saved offer.
2. **Never infer a payment model from the vertical.** Ask the owner what counts (CPA vs. RevShare, percentage or flat USD, subscription vs. one-time purchase, commission window).
3. **Payout lifecycle and fees:** Approval starts the hold (by default, the full commission for 30 days) and locks the processing rate; approval does not transfer money immediately. Once cleared, Apex reserves funds from the merchant's funded payout balance and pays the partner via Stripe Express. The business pays Apex's facilitation fee on top, never out of the partner's earnings. Refunds reduce future commissions (never clawed from a partner's bank account). Ordinary approvals at different rates pay separately; one combined contest transfer uses each percentage on its share after prizes and refunds, with the lowest applicable flat fee once. No transfer means no fee. Never reprice a paid commission.

## Gaming & Contests Partner Agreements

For Gaming & Contests programs (`scope: "contests"` or `"contests_and_sales"`):
- **RevShare:** Specify both basis and scope. Example: `commission_structure: { type: "revshare", applies_to: "purchase", percentage: 10, basis: "net", scope: "contests" }`. Pooled entries earn on `fee_amount` only; Net subtracts funded prizes (including promotions). Negative runs close at `$0` unless the owner explicitly requests `carry_forward: true`.
- **Entry-fee RevShare (`basis: "sale"`):** Pays on entry revenue before prizes. On banked contests, require explicit owner agreement before passing `confirm_entry_fees: true`.
- **Second-paid-entry bounty:** Standalone bounty uses `{ type: "cpa", applies_to: "purchase", qualification: "second_paid_entry", amount_usd: 10 }`, or add `second_paid_entry_bounty_usd: 10` alongside Net RevShare. Pays once after two distinct unrefunded paid entries (losses never reduce the bounty).
- **Commission window:** `first_contest` limits a contests-only percentage, including a free first contest and rebuys. It never limits the second-entry bounty. For a standalone bounty or `contests_and_sales`, choose `{ mode: "time_window", days: 30 }` or `{ mode: "lifetime" }`. Entry date qualifies; wait for contest settlement and related holds.
- **Deposits are not sales:** In Gaming, `wallet_deposited` and `deposit_made` are not sales. Only an explicitly fixed bounty on a wallet-only non-Revenue Key Event can pay on a deposit.

## Inviting Partners and Adjusting Rates

1. **Overlap protection:** If `invite_partner` reports an overlap with another program, no email was sent. Show the named programs and statuses, wait for explicit owner approval, and only then re-send the identical offer with the returned `confirm_overlap` token. Never retry automatically.
2. **Delivery honesty:** `delivery: "queued"` is not confirmed delivery. If `emailSent: false` or `suppressed`, report the warning and do not resend a suppressed invite.
3. **Sticky overrides:** Pass `program_id` on `update_membership_rate` and `reset_membership_rate` (`event: "subscription_renewal"` edits renewals separately from signups). Updating program defaults does not overwrite `membership_override` or `invite_override` rates. Reset restores the whole default agreement. Explain partner notifications before individual or bulk changes. A manual payout policy still requires Pay now.

## Approving Payouts and Disclosing Fees

1. Call `list_pending_payouts` and show the owner the specific pending conversions, totals, and exact verified `awaitingApproval.fee` (`bps / 100`% + `flatUsd` per transfer). Never guess a fee.
2. Only after explicit owner sign-off, call `approve_payouts` passing the exact `conversion_ids` and `expected_fee: { bps, flat_usd }`. If `fee_changed` comes back, refresh and ask again. Report approved, skipped, and failed rows separately.
3. Always explain funding delays honestly: a short payout balance retries nightly with reminders on days 1, 3, and 7 (partner notice day 14). Never describe a funding delay as fraud.
4. Call `get_effective_fees` whenever the owner asks what Apex charges (`isCustom: true` means a custom negotiated rate). Connecting Stripe for sales (`start_integration_install({ type: "stripe" })`) is separate from funding partner payouts.
5. **Vouching indemnity:** `vouch_for_partner` bumps a partner's trust tier for 60 days and makes the merchant liable for fraud clawbacks the reserve cannot cover. Explain that risk clearly and pass `indemnity_acknowledged: true` only after explicit owner approval.

## Programmatic Backend Access (SDK)

For Node.js backends using an `apex_sk_*` key via `createManagementClient({ workspaceKey, apiKey, apiUrl: "https://app.apex.inc" })`:

```typescript
const { program } = await apex.createProgram({
  name: "Partner Program",
  vertical: "saas",
  commissionStructure: { type: "revshare", percentage: 20, appliesTo: "subscription" },
  status: "paused", // activate with apex.updateProgram(program.id, { status: "active" }) after owner approval
  visibility: "public",
  approvalMode: "manual",
});

const queue = await apex.listPendingPayouts();
// Show awaitingApproval.items and awaitingApproval.fee, then approve with that exact fee:
// await apex.approvePayouts(reviewedIds, queue.awaitingApproval.fee!);
```

SDK parity methods: `listPrograms`, `listProgramMembers`, `createProgram`, `updateProgram`, `invitePartner` (catches `ApexPartnerOverlapError` -> `confirmOverlap`), `updateMembershipRate`, `resetMembershipRate`, `applyProgramDefaultToMembers`, `listPendingPayouts`, `approvePayouts`, `getEffectiveFees`, and `vouchForPartner` (`indemnityAcknowledged: true`). Partner self-signup and Stripe Connect Express onboarding happen in the hosted Partner Portal (`partners.apex.inc`).

## Embedded Customer Referrals (1-Tap In-App / Web Share Tab)

Turn signed-in customers into active referrers inside your app or website with zero password wall and zero upfront Stripe KYC:

1. **Draft the embedded program over MCP:**
   Call `create_partner_program` (or `update_partner_program`) with `visibility: "private"`, `embedded_enrollment: { enabled: true, allowed_return_url_prefixes: ["myapp://"], existing_partner_behavior: "enroll_in_this_program", promo_precedence: "promo_wins", share_headline, share_subtitle, terms_summary }`, and optionally `coupon_codes_enabled: true`, `coupon_discount_label`. Activate (`status: "active"`) after owner preview approval.
   - **Optional server-side Segment eligibility gating (VIP / Paid / Verified tiers):** To restrict 1-tap enrollment to a specific group (for example, paying customers, repeat buyers, or verified members) with zero app code changes or App Store releases, call `list_segments` to pick a starter or custom Segment ID, then pass `embedded_enrollment.eligibility_segment_id` (and `eligibility_segment_name`) to `create_partner_program` / `update_partner_program`. Apex enforces it server-side on both `status` and `enroll` (returning `blockedReason: "ineligible_segment"`, which `<ApexPartnerShare />` hides automatically while `useApexPartner()` exposes it for custom unlock prompts). Already-enrolled partners keep read access to their existing QR and earnings.
   - **Automatic Bonus Tiers on one program (same link & QR forever within that program):** Pass `bonus_tiers` on `create_partner_program` or `update_partner_program` (`[{ name, milestone_referrals: 10, commission_structure: { type: "cpa", amount_usd: 1.2, applies_to: "install" }, teaser_text, show_teaser: true, upgrade_notification: { mode: "partner_network_default" } }]` or `segment_id: "starter-active-paying"` / any workspace Segment). Apex auto-provisions milestone Segments, applies the single highest matching dollar rate across in-app Share, auto-crediting, and Partner Portal, and NEVER suppresses merchant emails silently (`mode: "merchant_journey"` suppresses Partner Network email ONLY while that linked journey is `published`).
   - **Partner Network vs. merchant communications & 30-day calendar:** Toggling 1-tap referrals never auto-creates draft journeys or Experiments. Use `simulate_inbox({ include_partner_network_emails: true })` to inspect Apex Partner Network system emails (Welcome, Reward Earned, Cash Waiting, Payout Receipt, Rate Upgraded) alongside the merchant's own journeys on one calendar.
   - **Zero-real-money Test Mode (Dev / Beta):** Xcode (`debug: true` in `@apex-inc/capacitor-plugin`, or `dev` build) and TestFlight (`beta` build) referred installs/conversions credit with `isTest: true` and stay strictly isolated from real balances, Partner Portal cash, payout queues, Stripe transfers, 1099-NEC totals, live emails, and Production Bonus Tiers. Call `get_embedded_referral_funnel` to inspect `test_summary`, `create_test_partner_payout` to simulate a $0 payout, and append `?_apex_preview_handoff=1` to any Apex Link to preview the branded Get the App screen on desktop or TestFlight without inflating live click counts.
2. **Merchant-owned placement (NEVER stack duplicate QR codes):**
   - **Always inspect the app's existing navigation and Share / Invite screens BEFORE editing any screen.**
   - **NEVER stack `<ApexPartnerShare />` (or a second QR code) on top of an existing Share UI.**
   - **Always ask the owner where referrals belong:**
     - If an existing Share / Invite screen exists: ask whether to **replace** it with Apex Embedded Referrals or place it in a dedicated **Earn Cash / Invite Friends** section.
     - If no Share tab exists: offer clean options — an **Account / Menu row**, a **post-win / post-purchase celebration banner**, or a **modal triggered from the header/profile** — and confirm before writing UI code.
3. **Choose client auth (zero dashboard clicks over MCP):**
   - **Zero-backend-route `userHash`:** Call `get_signed_sign_ins` to read the workspace signing secret (keep server-side in `APEX_SIGN_IN_SECRET`; compute `userHash = signSignIn(secret, email)` in your auth session response). Never pass client-editable emails when using `userHash` — Apex resolves the server-vouched Contact email.
   - **15-minute `embedToken`:** Call `create_server_key` (`apex_sk_*`), then on your backend call `createManagementClient({ workspaceKey, apiKey }).partners.mintEmbedToken({ endUserId, email, emailVerified: true, programId })` (mints a `partner:embed` token via `POST /api/v1/tokens/end-user`). Always pass `onRefreshAuth` to `<ApexPartnerShare />` / `useApexPartner()` (`@apex-inc/react` >= 0.8.1) so 15-minute tokens refresh silently on 401 without showing an expired-token error banner.
4. **Wire React + Capacitor / React Native (or drop-in `<ApexPartnerShare />` / `window.apex.partner.open()`):**

```typescript
import { useApexPartner } from "@apex-inc/react";
import { Apex } from "@apex-inc/capacitor-plugin";

const {
  enrolled, blockedReason, program, partner, offlineQr,
  enroll, openPortal, provisionPromoCode, share,
} = useApexPartner({
  auth: { workspaceKey, endUserId: playerId, userHash }, // or { token: embedToken }
  programId,
  surface: "app_share_tab",
  onShare: async ({ shareUrl, text, title, qrSvg, programId: pid }) => {
    await Apex.shareReferral({ shareUrl, title, text, qrSvg, programId: pid, cacheKey: `${workspaceKey}:${playerId}` });
  },
  onOpenPortal: async (url) => {
    await Apex.openPartnerPortal({ url, programId, surface: "app_share_tab" });
  },
});
// Self-excluded players return `blockedReason === "self_excluded"`.
// Render `(partner?.qrSvg ?? offlineQr?.qrSvg)` for offline frame-1 QR scanning,
// `openPortal({ returnUrl: "myapp://share" })` for 60s single-use SFSafariViewController handoff,
// and `provisionPromoCode()` for lazy Stripe/Shopify code reveal.
```

4. **Monitor & nudge over MCP:** Use `get_embedded_referral_funnel` to inspect `Prompt viewed -> Enrolled -> Shared -> Clicked -> Converted -> Paid` plus accrued balances waiting on Stripe, and `remind_unconnected_referrers({ confirm: true })` (after owner approval) to send 30-day-capped friendly cash-waiting nudges.
5. **Spoken Partner Vanity URLs (`brand.com/creator` & `get.brand.com/creator`):** Use `list_partner_vanity_links` and `set_partner_vanity_link` to grant merchant-owned single-segment spoken paths (case-insensitive, reserved-route protected, optional paired promo code, optional 1-click Shopify URL Redirect sync, clean homepage 302 sunset or branded 410 Offer Ended page, and explicit `fallback_program_id` when a program expires). For Next.js root domains (`brand.com/markrober`), wire `apexVanityLinkMiddleware` + `resolveApexVanityOffer` from `@apex-inc/next` (>= 0.3.0).
