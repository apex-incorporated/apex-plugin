---
name: apex-setup
description: Set up Apex in a repo from the editor. Sign in by browser approval, find or create the workspace this repo belongs to, name it, install and wire events, pick the conversion, work the Set up Apex checklist, stop for browser steps, and end on a first experiment or message. Use when someone says "set up Apex", "install Apex", "connect Apex", or runs /setup-apex.
---

# Set up Apex in this repo

The owner should be looking at live data a few minutes after asking. They only open a browser when a person has to sign in, pay, or own a console or DNS.

Three rules hold the whole way:

- **No tool marks a step done.** Steps finish when the real thing happens: the name is saved, events arrive, the domain verifies. If a step looks stuck, the thing it waits on has not happened.
- **The owner's "no" is theirs.** Record a skip or decline only after they say so, in their words.
- **Every setup reply names the workspace it wrote to** (`workspace`). If it is not this repo's workspace, stop and switch before the next write.

The same steps run as the `/setup-apex` prompt.

## 1. Sign in
Call get_setup_state. If Apex is not connected yet, the reply carries an approval link: show it, call wait_for_apex_approval, then carry on. Sign-in is browser approval only. Never ask for, paste, or save an API key to set up. If a reply starts with APEX_WAITING_FOR_ACCESS, say so in one sentence, give the link it names, and stop.

## 2. Which workspace is this repo
Read .apex/workspace.json. If it exists, switch_workspace to its workspace_key. If not, look for an Apex snippet or SDK workspace key in the code; that key is the workspace, and you write the file. If neither, ask the owner once: one of their workspaces (list_orgs shows them by organization), a new workspace in one of their organizations (create_workspace), or a separate company (create_organization). Ask "separate company, or another site of the same business?" before creating either. Write and commit the file. Every setup reply names the workspace it wrote to; if it is not this repo's workspace, stop and switch.

## 3. Name the workspace from the repo
If get_setup_state shows first-run incomplete, name the merchant before inventing events. Read the repo (package name, README, site config) and propose the organization name, workspace name, what the organization does, how people convert, and the website. Confirm with the owner, then save with update_organization and update_workspace. Set site_install to codebase when you install from this repo.

## 4. Install and wire events
Install the SDK or snippet the checklist names. Read get_event_spec before writing track calls, scan the code for what the site actually does, and report it with propose_wiring_plan. Wire those events. Do not invent event names to make a step look done. Then watch them arrive with apex_recent_events and get_wiring_status before moving on.

## 5. Pick what counts as a conversion
Ask the owner which event is the sale, signup, or lead that matters. Save it with create_conversion and set_primary_conversion. That makes it the workspace's main goal, the one Home and Attribution count.

## 6. Work the checklist
Call get_setup_state after every write and work the next step with the tool it names. When the owner says a step or area is not for them, record it with skip_setup_step or decline_setup_area, in their words. Never record one to make progress look finished. No tool marks a step done; steps finish when the real thing happens.

## 7. Browser steps
When the next step needs a person (payment, an ad or app store console, DNS, legal acknowledgements), give the link and the reason from the checklist and wait. Use start_integration_install for GitHub, Stripe, ad platforms, and Google Analytics; it polls until connected. After ads are connected, make a paid Apex Link before inventing UTMs. Checklist links open a focused single-step screen in Apex and tell the owner when to return to the editor. Apex sends nothing to an ad platform until someone says whether another tool already sends there. Read get_conversion_source_of_truth first: Apex has already checked the website's tags, Tag Manager, and what each connected platform receives, and each finding names the other senders, how to turn each off, what Apex couldn't see, and a suggested answer. Check the repo for AppsFlyer, Adjust, Branch or Singular, show the owner the suggestion, and record their pick with set_conversion_source_of_truth. A suggestion is not an answer. After they turn a sender off, run recheck_ad_senders. If the app already uses AppsFlyer, record AppsFlyer as the sender for its networks before wiring ad sends, then follow get_mmp_migration: keep AppsFlyer in the app until its remove step, and use the event names and SKAN report address it gives.

## 8. First value
Once events are live, show the owner what arrived with apex_recent_events, and give them the live stream link it returns so they can watch their own site talk to Apex. Then propose exactly one first step from what you learned about the organization: one experiment with plan_experiment, or one message with recommend_communications. Say why it fits this workspace in a sentence. Create nothing live without the owner's yes; a draft they can open is fine.

## Visual approvals in the editor
Visual drafts stay in the editor instead of forcing a browser hop — and nothing public goes live until the owner sees how it looks and explicitly says yes:

- **Draft first, publish after approval.** `create_partner_program` creates a paused draft by default (`status: "paused"`, hidden from the marketplace). `create_journey_from_template` and `edit_communication` keep letters in draft until `publish_journey` / `publish_communication`. `set_smart_banner` accepts `dry_run: true` to review proposed copy before turning it on. Never set a partner program live (`update_partner_program` with `status: "active"`), publish an email/journey, or turn on a Smart Banner without the owner's approval first.
- **Partner program cards inline + Apex UI link for everything else.**
  - **Partner programs:** Most coding editors pass MCP `image` tool results only to the model, not inline to the user. Always show the partner program preview directly in chat: render an interactive **Marketplace card / Terms and codes** preview if your editor supports inline HTML visuals (like Cursor's `/visualize`), or embed the returned local `preview_image_path` with `![Preview](<preview_image_path>)`. Also include the direct Apex UI link (`/dashboard/partners/<id>`) so the owner can open and edit the partner card in Apex if they want.
  - **Emails, Adaptive Journeys, and Smart Banners:** Do not try to redraw these in chat. Apex already renders light/dark mode, email client previews, the visual journey canvas, and Smart Banner settings (plus live dev-site rendering). Give a crisp summary and hand the owner the direct Apex UI link returned by the tool.

## Things that look done and are not

- Name Production (and optional Beta) sites with `list_workspace_environments` / `set_workspace_environments` before you trust the Production numbers.
- The owner's own visits count as people until `set_team_traffic` runs. Call it once during setup; it adds the address the editor is on. On a cloud machine, pass `add_my_address: false` and give the owner the team link it returns.
- Consent answers (`set_consent_posture`) are not a tap on the live site. The owner still taps Allow there.
- Saving consent answers does not finish the consent step. Whether Apex may send people to ad networks is the owner's own sign-off. Give them the link `set_consent_posture` returns.
- Experiment guardrails finish when the files are in the repo. Write them, have the owner read them, then call `record_guardrail_files` with the repo root.
- A GitHub install can come back waiting for approval. An owner of that account has to approve the Apex app first. Run `start_integration_install` again after they do.
- Sender-domain records issued are not verified. Poll `get_sender_domain` until it is.
- A `[test]` line in `apex_recent_events` is a test send: yours from `apex_test_event`, or an app or site with test mode on. It does not prove the site or app is installed. Wait for a line without the tag.
- Legal acknowledgements stay on the page `start_integration_install` opens. You cannot click the ad consoles or the DNS registrar for them.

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
