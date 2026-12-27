# Stob Core 1.14

Choose one setup method for your business. If you already use Stob, continue with your original installation. Your saved brief carries through checkout. Business access starts when Stob verifies payment.

## Install

### Claude on the web

1. In your private Claude account, add a custom connector named **Stob Core**. Use `https://api.stob.ai/mcp` as the connector URL. Choose **OAuth** and **Automatic registration (DCR)**.
2. Select **Connect**. Verify your work email on Stob and review the permissions before allowing Claude access. Keep the one-time code out of chat.
3. In a private Claude chat, ask “Use Stob to check my status and start or resume onboarding. Ask one question at a time and show me the full price before checkout.”

Open each private review link yourself in the same browser. You can review domains, inboxes, pricing and setup there. After checkout, return to Claude and ask Stob to check your status. Launch requires separate approval. Skip the terminal installation below.

### Terminal installation

Use a private Mac or Linux account with Node.js 20 or later, npm and npx. Run only the command for your app. If npm asks for confirmation, check the package name is `@stob/cli`.

| App | Command |
| --- | --- |
| Codex CLI | `npx @stob/cli@1.14.1 install --codex` |
| Claude Desktop on Mac | `npx @stob/cli@1.14.1 install` |
| Claude Code | `npx @stob/cli@1.14.1 install --code` |
| OpenClaw | `npx @stob/cli@1.14.1 install --openclaw` |

Use one operating system account and private assistant environment per business. For Claude Desktop, open the app once and fully quit before installation. For OpenClaw, install as the user running a private Gateway dedicated to this business. Other agents on the same Gateway may have access to its tools.

1. Enter your business email in Terminal. Enter the one-time code from your email there. Both entries are hidden.
2. Reopen your app or start a new private session. For Codex and Claude Code, check for `stob` in `/mcp`. For OpenClaw, check `openclaw mcp doctor stob`. This confirms installation. Business access follows verified payment.
3. Paste the message below into the private chat.

> Use Stob to onboard my business. Ask me one question at a time, configure my outreach strategy and show me my subscription price before requesting payment.

## Onboard and pay

Describe your ideal buyer, offer, exclusions, sender, reply owner and preferred campaign timing. Choose your approved messages or the Stob message bank. Confirm the brief and ask for the quote. Your confirmed answers are saved at `api.stob.ai`. To continue later, ask “Use Stob to resume my onboarding.”

Choose **1 to 20 sending inboxes**. We recommend 20 inboxes across four domains. Choose existing inboxes, new ones or a mix. For existing inboxes only, enter the exact number you will connect or leave the count blank to use your connected inboxes up to 20. Existing inboxes carry no additional setup charge. Each new domain supports one to five new inboxes, up to four domains. For example, six new inboxes need at least two domains.

Email software costs US$319 per month. Email with one LinkedIn sender costs US$399 per month. For managed setup, choose the domain names and review each new address and website redirect through your private Stob link or, for terminal installations, with `npx @stob/cli setup mailboxes`. Setup covers the first year of new domains and the first month of new inboxes. Check the itemised prices and approve the managed order terms separately. Ordering requires verified payment.

Ask “Use Stob to review this quote and request a private checkout link.” Check the business, first payment, monthly renewal and cancellation terms. A LIVE subscription checkout starts monthly billing. TEST makes no real charge. Use the private Stripe link yourself. Enter card details only on the checkout page.

Software discounts apply to software only. Check the setup costs separately. If any amount differs from your approved quote, stop and contact Stob.

After checkout, ask “Use Stob to check my payment and show my next step.” Stob checks Stripe independently. If verification is pending, wait and check again. Contact Stob before retrying a payment. Keep using the original installation and saved brief.

## After payment

Follow the checklist for sender access, LinkedIn, CRM and any optional permissions. Sign in to external accounts yourself. Check the business, approved wording, prices and sender list before approving preparation of inactive campaign drafts. Stob connection, supplier approvals and campaign launch are separate decisions.

Ask Stob to check your setup or run `npx @stob/cli setup status` in a private terminal. Each new email inbox needs 14 full days of warm-up. The earliest you could see email results is week 3 from the start of warm-up. Results are not guaranteed. Keep winning messages stable and test one change at a time. We recommend changing campaign structure at most twice a month.

## Optional billing

If checkout is enabled and your agent cannot display confirmation forms, run the commands below yourself in a private terminal. Check the business name, plan, first payment and renewal terms. **TEST** makes no real charge. **A LIVE subscription checkout starts a monthly subscription that renews automatically.** Billing can start before inboxes are ready. Each inbox warms up for 14 full days before email outreach can begin. The earliest you could see email results is week 3 from the start of warm-up. Results are not guaranteed.

Use your existing launcher path. The commands below show a new installation.

If you requested new domains, review the mailbox list in your private terminal, then review each domain and one-time price. A managed order can proceed after payment verification. Read the ownership and warm-up terms. Skip this command if you only use existing domains.

```sh
node ~/.stob-cli/bin/stob-cli.cjs billing approve-domains
```

To review the quote and request a private checkout link, run this separately. Requesting a link makes no charge.

```sh
node ~/.stob-cli/bin/stob-cli.cjs billing checkout
```

Read each confirmation before typing `YES`. A paid plan confirmation covers the first and recurring charges and any five-day cancellation deadline shown for a new business. Confirm only if you agree to all the displayed terms. Press Return to cancel. Keep the link private. Before entering payment details, check that the page uses HTTPS, its domain matches the link from your terminal exactly and the amounts match your quote. If anything differs, close the page and contact Stob.

After checkout, ask **“Use Stob to check my payment status.”** If Stob confirms the software discount and requests a separate supplier payment, run the checkout command again to review the setup total. If verification is pending, contact Stob before retrying. These tools cannot start a campaign.

## Check or cancel in Terminal

Use the same private terminal and operating system account that runs Stob. Versions 1.5.0, 1.6.0, 1.6.1, 1.7.0, 1.8.0, 1.8.1, 1.9.0, 1.10.0, 1.11.0, 1.13.0 and 1.14.0 support these commands. Run them yourself. An agent should never type your consent. If your installation or account cannot use these commands, contact Stob billing support promptly. You can request cancellation or withdraw future payment permission directly through support.

Check the monthly price, renewal and paid-through dates without changing billing. For upgraded installs, use the existing launcher path.

```sh
node ~/.stob-cli/bin/stob-cli.cjs billing subscription
```

For new businesses whose quote includes five-day notice, the deadline is 120 hours before automatic renewal, measured in UTC. Check the exact date and time and set a reminder in advance. Existing agreements keep their original terms.

Open a private cancellation review.

```sh
node ~/.stob-cli/bin/stob-cli.cjs billing cancel
```

- Type `END` when offered to keep access through your paid period and end without another payment.
- Type `WITHDRAW` to stop future automatic charges now, even after the deadline. Access ends at the paid-through date and Stob reviews any remaining agreement separately.
- After the deadline, type `FINAL` only if you wish to review one final renewal of US$319 or US$399 according to the plan shown. Confirm the price, renewal date and end date. Enter the exact payment confirmation shown at the second prompt to authorise that amount. A generic `YES` cannot authorise a final payment. With payment, you receive one more month of access. There is no later renewal.
- If one final payment has already been scheduled, the review offers to withdraw future payment permission before collection. Confirm with `YES` to withdraw.

Press Return without typing to leave the review unchanged. Cancellation carries no extra fee or immediate charge. Read the result and check your end date. If you see **pending** or an unclear result, check your subscription or contact Stob before retrying. Removing Stob or losing access does not cancel billing.


## Review setup in Terminal

Use the same account and machine that ran the installer. Confirm only your own business. New 1.14 businesses review provider access and approve setup after payment. Legacy agreements and internal pilots may have different readiness steps. Always follow the current checklist.

| Command | Use |
| --- | --- |
| `npx @stob/cli setup status` | See the next step or a hold. |
| `npx @stob/cli setup domains` | Get available domains and request pricing for the quote. |
| `npx @stob/cli setup mailboxes` | Check each proposed sender, inbox and redirect for a new-domain quote. |
| `npx @stob/cli setup linkedin` | Sign in to the dedicated workspace yourself and confirm your verified LinkedIn profile. |
| `npx @stob/cli setup crm` | Select the pipeline, stage and owner after granting consent in the private browser window. |
| `npx @stob/cli setup research` | Review the schedule and any resource charges before enabling optional research. |
| `npx @stob/cli setup withdraw-research` | Remove optional research before approving setup. |
| `npx @stob/cli setup automation` | Choose permissions, including monitoring and warm-up. Warm-up may send provider emails. |
| `npx @stob/cli setup approve` | Confirm the reviewed setup and inactive drafts. Check all permissions and pricing first. |

For an external CRM, ask Stob for a private connection link after business access is active. Check that the link starts with `https://api.stob.ai/connect/start`. Authorise only the correct business and account. Confirm the connection and sync status separately. Stop and contact Stob if the available permissions differ from those you approved.

## Standard project controls

Use a connected terminal installation for these controls. Availability depends on your account and server version. Check the business name, keep your screen private and enter each decision yourself. Never send a confirmation phrase or screen contents to an agent. Press Return on a blank line to cancel a prompt.

Use these controls in a private terminal on standard projects with client and server version 1.11 or later where enabled. Check the business shown first. Keep personal details, invitations and confirmation prompts out of chat.

| When | Command | What to check |
| --- | --- | --- |
| After selecting new domains | `npx @stob/cli setup mailboxes` | Review each sender, address and website redirect. Approve the exact list for your quote before checkout. Prices and payment are separate. The supplier may start warm-up after provisioning. |
| Connect LinkedIn | `npx @stob/cli setup linkedin` | Run this in your own terminal. Approve a workspace request if prompted. Open the private link, sign in with HeyReach and connect your profile in LinkedIn Accounts. The command checks for up to three minutes. Confirm only your own profile. Run the same command to resume. |
| Before reactivating previous contacts | `npx @stob/cli setup history` | Review the source, sample, permissions and exclusions. Enter a private evidence reference. Each contact still needs eligibility and timing checks. |
| After setup, with monitoring enabled | `npx @stob/cli setup tasks` | Review project assignments and follow-ups. Acknowledging one task closes it without sending a message. |
| When a reply needs a match | `npx @stob/cli setup replies` | Review the original thread in Instantly. Recheck after correcting the match. Mark handled only after reviewing the reply and applying any opt-out. Existing contact holds remain. |

Campaign launch requires separate approval. Keep monitoring earlier mailbox conversations until all legacy replies are accounted for.

**Before setup approval** run `npx @stob/cli setup automation`. Choose all the permissions you want to keep or add, using the displayed numbers separated by commas. Type `NONE` to clear all permissions. Confirm the replacement selection after reviewing every setting. Changing the selection requires a new setup approval. These choices lock at setup approval.

- Monitoring reads and records campaign activity and replies. It is required for customer launch, qualification and imports.
- Qualification allows explicit requests for a quote or meeting to become opportunities. Your approved CRM can receive qualified deals if configured.
- Imports may add approved eligible leads to inactive email drafts.
- Warm-up can start provider warm-up emails after payment. Newly purchased inboxes may warm up automatically under the supplier terms. Each inbox still needs 14 full days of verified warm-up before email outreach.

**Apollo prospecting** is available to eligible paid accounts through `npx @stob/cli setup prospect`. Choose monitoring and imports before setup approval. After payment, select an approved Apollo email route. Enter job titles, locations or company domains and choose a page to preview up to ten candidates. Review the selected candidates and the estimated credit reservation before typing the exact confirmation. Apollo may use credits even without a usable address. The local reservation cannot guarantee supplier charges. Eligible addresses are staged for review. Importing and launching require separate approval. If the result is uncertain, ask Stob to reconcile it before trying again.

**Campaign results** in version 1.11 or later require a connected project with reporting enabled. Ask “Use Stob to check this month’s email results for my connected project” or run `npx @stob/cli setup results`. Choose email or LinkedIn. The lifetime view uses provider totals for the project’s linked campaigns. The monthly view counts monitored events during the displayed UTC interval. Coverage may start late. An unavailable metric has no verified value. Results require current monitoring and verified campaign ownership.

Use one private device account and agent environment per business. The read-only `campaign_results` tool takes just a channel and time period. You cannot choose a different project, workspace or campaign by supplying an ID. If the connection changes, restart the app with the correct business and begin a new private conversation.

**Your campaigns.** A confirmed sender enables campaign preparation. Complete the remaining setup review after payment. Stob prepares one inactive draft per selected channel and route. It never launches from a LinkedIn sign-in. In a combined campaign you can supply separate LinkedIn wording. Give Stob the exact invitation, first message, optional follow-up and plain alternatives for personalised steps. Keep credentials and sign-in links out of chat.

**Review LinkedIn profiles** in version 1.11 or later using `npx @stob/cli setup linkedin-audience` where enabled. In a private terminal, choose a paid LinkedIn route, check the listed profiles and confirm only if every profile is approved for that inactive draft. Press Return to cancel. When processed, HeyReach receives the selected LinkedIn URLs, work emails, names, companies and job titles. Verify the list before a separate launch decision. Keep recipient details out of chat.

**Review leads** with `npx @stob/cli setup leads` in a private terminal after payment and draft setup. This requires installer 1.8.1 or later and a service with lead review enabled. Choose an email route and page to see up to ten eligible work addresses from website research or Apollo. Enter the numbers you want in ascending order, separated by commas. Check the business, addresses, contact history, exclusions and permission before typing the exact confirmation shown. Press Return to cancel. Keep the list out of chat and shared logs.

Approval allows the selected rows to enter the inactive draft. Launch requires separate approval. If the result is unclear or the list changes, refresh the review before deciding whether to try again.

**After verified payment** run `npx @stob/cli setup launch` to see available routes and their states. Review the exact sender, recipients, exclusions, contact permission, schedule and message copy in the provider account first. If you cannot independently verify that route and its audience, cancel.

Select the matching route and enter the verified recipient count. The review applies to that one campaign and audience for up to five minutes. **Typing the full confirmation shown in the terminal can start or resume real outreach.** An approval queues the request. Check provider activity before assuming that messages have been sent.

To request a stop for a queued, active or uncertain campaign, run the same command, select the campaign and confirm the stop request. Check again until the campaign is held or back in draft, then confirm its actual status in the provider. Contact support if it remains uncertain. Never repeat a launch or a paid action to resolve an unconfirmed response.

## Recovery and privacy

Run the same installer after an interrupted registration. Keep the original computer account and use the original email. A lost verification response can require a new email code. To register a second app for the same business, use its install command and confirm reuse. Each business requires a separate user account and agent environment.

An existing installation can use `npx @stob/cli update` to update the runtime without changing the account. A previous local planner stays local until you choose to install and verify your email. If the updater reports an unexpected file, conflict or recovery directory, keep it and contact Stob. Never send support the contents of the installation folder.

The installer registers `stob` using absolute paths. Its private device credential is stored in a plain owner-only file under `~/.stob-cli` or the existing installation folder. Programs running as that account can read it. Use a separate computer account for each business. Keep passwords, one-time codes, private links, API keys and payment details out of chat and support messages.
