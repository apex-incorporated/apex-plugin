---
name: apex-partner-network
description: Build, run, and grow an affiliate / referral program on the Apex Partner Network. Use when a merchant wants to pay partners a commission for driving installs / purchases / subscriptions, manage a roster of affiliates, or invite specific people to promote their product. The SDK wraps programs, memberships, invitations, payouts, fee disclosure, and merchant vouching.
---

# Apex Partner Network

Merchants offer programs. A partner can join several, each with its own terms, links and payment history. Name the program before changing an agreement.

This skill covers the **merchant-facing management SDK** — programmatic access from a Node.js backend using an `apex_sk_*` service key. Partner-facing flows (self-signup, dashboard, Stripe Connect OAuth consent) happen in the hosted portal at `partners.apex.inc`.

## Core mental model

| Concept | What it is |
|---|---|
| **Program** | A merchant-owned commission offer (CPA or RevShare). Merchants can run multiple. |
| **Membership** | One partner × one program. Carries the partner's current commission (and its audit history). |
| **Conversion** | A tracked install/purchase/subscription credited to a partner via their Apex link. |
| **HoldbackEntry** | The commission hold and the workspace processing rate saved at approval. |
| **MerchantPayoutBatch** | A group of released commissions for one partner. Contests settle separately per program. |

## Payout lifecycle and fees

The organization funds its payout balance at Apex. Approval starts the hold (by default, the full commission for 30 days) and locks the processing rate. Approval doesn't send money. Once eligible, Apex reserves the transfer and fee from the cleared balance. The partner receives the amount due through Stripe Express. The business pays the fee on top, never out of the partner's earnings.

Refunds reduce the commission. When the commission has already been paid, the deduction comes from future earnings, not the partner's bank account. Charge the percentage on the money actually sent. Ordinary approvals at different rates pay separately. One combined contest transfer uses each percentage on its share after prizes and refunds, with the lowest applicable flat fee once. No transfer means no fee.

Only older approvals without either saved fee component use the current rate until reserved. A saved zero is a real rate. Retrying a reserved payment doesn't change its amount or fee. Never reprice a paid commission.

## SDK bootstrap

```typescript
import { createManagementClient } from "@apex-inc/sdk";

const apex = createManagementClient({
  workspaceKey: "your-workspace-key",
  apiKey: process.env.APEX_API_KEY!,
  apiUrl: "https://app.apex.inc", // omit for local dev
});
```

All calls below go through this client. Under the hood, requests attach `x-api-key` + `x-apex-workspace` headers to every `/api/mobile/affiliates/*` route.

`listPrograms()` returns `{ programs }`. `listProgramMembers(programId)` returns `{ members, program }`. Read `row.membership`, `row.currentCommission` and `row.code` for each member. The editor tools are `list_partner_programs` and `list_partner_program_members({ program_id })`.

## Creating your first program

```typescript
const { program } = await apex.createProgram({
  name: "Partner Program",
  description: "Refer a customer, earn 20% for 12 months.",
  vertical: "saas",
  commissionStructure: {
    type: "revshare",
    percentage: 20,
    appliesTo: "subscription",
  },
  status: "paused",       // draft; get the owner's approval before activation
  visibility: "public",   // discoverable after activation
  approvalMode: "manual", // review each applicant
});
```

Show the offer to the owner before activation. Only after approval, call `apex.updateProgram(program.id, { status: "active" })`. Pausing a program stops applications. It doesn't cancel earnings.

## Contest agreements

Draft with `create_partner_program`. Show the card and editor link. Get the owner's approval before using `update_partner_program` to activate. Never infer a payment model from the vertical. Ordinary purchases can keep their existing terms.

```typescript
const { program: league } = await apex.createProgram({
  name: "League partners", vertical: "gaming", status: "paused", visibility: "private",
  commissionStructure: {
    type: "revshare", appliesTo: "purchase", percentage: 10,
    basis: "net", scope: "contests", secondPaidEntryBountyUsd: 10,
  },
  commissionWindow: { mode: "time_window", days: 30 },
  carryForward: false,
});
```

Use the same SDK fields in `updateProgram`. `basis: "sale"` on banked contests requires `confirmEntryFees: true` after explicit approval. A bounty alone uses `{type: "cpa", appliesTo: "purchase", amountUsd: 10, qualification: "second_paid_entry"}`. `first_contest` only limits the percentage. The editor uses snake_case:

- Ask what counts. For a percentage use `commission_structure: {type: "revshare", applies_to: "purchase", percentage: 10, basis: "net", scope: "contests"}`. `contests_and_sales` also covers other one-time purchases, not subscriptions. A pooled entry earns on the fee only. Net subtracts funded prizes, including promotions. A 10% share on a $10 entry and $50 prize is $1 less $5. The run closes at $0. Only set `carry_forward: true` by request. That $4 can then reduce this partner's next Net share in this program only.
- For a bounty alone use `{type: "cpa", applies_to: "purchase", qualification: "second_paid_entry", amount_usd: 10}`. For both add `second_paid_entry_bounty_usd: 10` to the Net rate. Never add a separate payout key event. Pay once after two distinct unrefunded paid entries, including rebuys and paid pooled entries with no fee. Losses never reduce the bounty.
- Ask for `commission_window`: `{mode: "first_contest"}` includes a free first contest and its rebuys. It limits the share only. The bounty can qualify in another contest. For merchandise or a standalone bounty choose `{mode: "time_window", days: 30}` or `{mode: "lifetime"}`. Entry date qualifies. A day-29 entry includes its day-35 prize. Wait for the contest result and all related holds.
- `basis: "sale"` pays on entry revenue before prizes. For banked contests require the owner's explicit agreement before passing `confirm_entry_fees: true`. After payment, late prizes count at the original rate next run. Recover a refunded entry's actual commission and any disqualified bounty only from future earnings in this program, even with loss carry off.
- In Gaming, `wallet_deposited` and `deposit_made` aren't sales. Only an explicitly fixed bounty on a wallet-only non-Revenue Key Event can pay on a deposit. A mixed Key Event waits for a qualifying sale.

## Inviting a partner

```typescript
// After the owner approves the invitation to an active program:
const invitation = await apex.invitePartner({
  email: "sarah@example.com",
  programId: program.id,
  inviterName: "Alice from Acme",
  inviterMessage: "I'd love to partner with you. Here's the rate we discussed.",
  customRate: {
    event: "subscription",
    commissionStructure: {
      type: "revshare",
      percentage: 30, // negotiated higher rate
      appliesTo: "subscription",
    },
  },
});
```

If `invite_partner` reports overlap, no invitation was sent. Show the named programs and statuses. Wait for the owner's explicit approval before repeating the unchanged offer with the exact `confirm_overlap` value. The SDK throws `ApexPartnerOverlapError` with `overlap.programs` and `overlap.confirmation`; pass the latter as `confirmOverlap` only after review. Never retry automatically. A changed offer needs new confirmation.

`delivery: "queued"` isn't confirmed delivery. `emailSent: false` means the invitation was saved but no email went out. Report `suppressed` or the delivery warning. Don't resend a suppressed invitation. Only the latest link for that program works. The partner joins when they accept.

**Handle rule**: one `@sarah` works across every merchant program she joins. She doesn't need a separate account per merchant.

## Adjusting commission rates

Three commission sources are possible:
- `program_default` — set by the program; member has never been individually adjusted
- `membership_override` — explicit override set on this membership (sticky; survives program default updates)
- `invite_override` — set at invite time (sticky same as membership_override)

```typescript
// Bump this specific partner to 35%
await apex.updateMembershipRate("prof_sarah", {
  programId: program.id, event: "subscription",
  commissionStructure: {
    type: "revshare",
    percentage: 35,
    appliesTo: "subscription",
  },
  reason: "Volume performer — Q3 bump",
});

// ...later, reset them back to program default
await apex.resetMembershipRate("prof_sarah", { programId: program.id, reason: "Q3 promo ended" });
```

In the editor, pass `program_id` to `update_membership_rate` and `reset_membership_rate`. Use `event: "subscription_renewal"` to change renewals separately from signups. A custom edit changes one unambiguous event. Reset restores the full default agreement. Updating the program doesn't reprice existing members. `apply_program_default_to_members` (`applyProgramDefaultToMembers` in the SDK) skips overrides and agreements with no recorded source.

## Approving payouts

Commissions sit as `pending` until approved. The full batch flow:

```typescript
// 1. What needs approving, and what's owed
const queue = await apex.listPendingPayouts();
// {
//   awaitingApproval: { items: [...], count: 4, usd: 600.00 },  // pending sales
//   heldForReview: { count: 1, usd: 40.00 },                     // Apex is reviewing
//   buckets: { "0_30": [...], "30_60": [...], "60_plus": [...] }, // approved, unpaid
//   totals: { "0_30": 1450.00, ... },
//   effectivePolicy: { policy: "manual", source: "workspace", capUsd: undefined },
//   caps: { daily: undefined }
// }

// 2. Show the pending commissions and rate. Wait for approval of these IDs and this rate.
const rate = queue.awaitingApproval.fee;
if (!rate) throw new Error("No verified rate. Refresh the queue.");
const approveReviewed = (reviewedConversionIds: string[]) => apex.approvePayouts(reviewedConversionIds, rate);
// { approved: [{ id, heldbackAmountUsd }], skipped: [...], failed: [...] }
```

In the editor, call `list_pending_payouts`. Show the owner the sales and `awaitingApproval.fee` (bps divided by 100 gives the percentage, plus `flatUsd` per transfer). Only after approval, call `approve_payouts` with `conversion_ids` and `expected_fee: { bps, flat_usd }` copied from that review. Don't guess a fee. If a fee changed, refresh the list and ask again. Report approved, skipped and failed sales separately. A missing hold needs review, not payment.

## Fee disclosure

Merchants should always know what Apex charges them:

```typescript
const { fees } = await apex.getEffectiveFees();
const { bps, flatUsd, isCustom } = fees.facilitation_payout;
```

Custom rates show `isCustom: true` with `source: "merchant_override"`. Use `get_effective_fees` for current workspace rates. The public fee table shows standard rates only. Check Pay now for actual charges on older approvals. Monthly active-account charges apply to partners paid that month. Inactive partners are free. Apex covers identity verification. Optional instant payout fees belong to the partner.

## Vouching for a partner

A merchant who knows a partner outside Apex can vouch for them — bumping their trust tier one level for 60 days. This unlocks higher payout caps for the partner immediately. It's NOT free: the merchant takes on indemnity.

```typescript
await apex.vouchForPartner("prof_sarah", {
  indemnityAcknowledged: true, // MUST be literally true
  reason: "10-year professional relationship, verified off-platform",
});
```

**Important**: if the partner commits fraud during the 60-day vouched window, the merchant's account is liable for clawbacks the reserve can't cover. Use sparingly.

## What happens when things fail

A payment waiting for review, weekly room or tax details is different from a short balance. If the business's payout balance is short, scheduled payments retry nightly. Owners and admins get reminders on days 1, 3 and 7. Staff get a case on day 7. On day 14, partners are notified that payment is late. Don't describe a funding delay as fraud.

## Reading auto-payout policy

Set per workspace or program. A program's setting replaces the workspace's for that program's sales. Pay now requires an owner or admin to review every workspace in the organization. Don't call the retired direct payout URL.

```typescript
await apex.updateProgram(programId, {
  autoPayoutPolicy: "auto_under_cap", // auto-pay up to cap, manual above
  autoPayoutCapUsd: 1000,
});
```

Policies:
- `"manual"`: review and confirm Pay now.
- `"auto"`: daily.
- `"auto_under_cap"`: monthly by default, or twice a month. Payments over the cap wait for Pay now. Scheduled amounts below $25 carry forward. Pay now waives the minimum, not the funding or account checks.

## What this SDK does NOT cover

- **Partner-facing flows** (self-signup at `/apply`, portal dashboard, Stripe Connect Express onboarding) — these happen in the hosted portal + require Cognito auth, not API key auth.
- **Admin / Fraud Ops** (case queue, appeal decisions, ban list, fee policy edits) — admin Cognito flow, different tooling.
- **Webhooks** (Stripe Connect events, identity verification status) — those are inbound from Stripe, not outbound from the SDK.
- **Real-time Stripe transfers** — transfers fire on the merchant's schedule via the platform's payout orchestrator, not synchronously from the SDK.

## See also

- `apex-integration-cookbook` — end-to-end patterns combining partner network + communications + experiments
- MCP tools: `list_partner_programs`, `create_partner_program`, `invite_partner`, `approve_payouts`, `vouch_for_partner`, `get_effective_fees`
- Connecting Stripe for sales is separate from funding partner payouts. Use `start_integration_install` with `type: "stripe"` for sales. Legal acknowledgements stay on the opened page.
- Docs: `/docs/partner-network/` for concept walkthroughs + integration guides
