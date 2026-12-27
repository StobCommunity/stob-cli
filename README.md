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
| Codex CLI | `npx @stob/cli@1.14.0 install --codex` |
| Claude Desktop on Mac | `npx @stob/cli@1.14.0 install` |
| Claude Code | `npx @stob/cli@1.14.0 install --code` |
| OpenClaw | `npx @stob/cli@1.14.0 install --openclaw` |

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

## Billing and privacy

Ask Stob to show your subscription or review cancellation. If your quote includes a five-day notice period, check the exact UTC deadline. You can withdraw permission for future automatic payments even after that deadline. Removing the app does not cancel a subscription. Contact Stob billing support if you lose access.

All Stob apps under the same computer account share one business. Only confirm reuse for the same business. A private device credential stays in an owner-only file. Other programs running as you can read that file. Never share its contents, the email code, passwords, payment links or contact lists in chat. Your AI app may retain your conversation.

If installation is interrupted, run the same command again on the same computer account. Use the same email if prompted. To update an existing installation without changing its account or enrolling a legacy local planner, run `npx @stob/cli update`. Existing customer agreements are unchanged. See the [private terminal guide](./SETUP.md) for setup, billing confirmations and troubleshooting.

## Check or cancel your subscription

In a private conversation ask **“Use Stob to check my subscription.”** This only reads your status. Review the exact UTC date and time of the next renewal, the monthly price and how long your payment covers. If the feature is unavailable or access has expired, contact Stob billing support promptly to cancel or withdraw permission for future automatic charges. You can contact support without updating your installation.

**For new business subscriptions with the five-day terms**, cancel at least five days (120 hours) before renewal to keep access through the current paid period without another payment. Set a reminder ahead of the deadline. Existing agreements retain their original terms. Installing an update never changes your agreement.

When you’re ready, ask **“Use Stob to review cancellation.”** In apps with interactive forms you can complete cancellation within that conversation. Type your choice only in the private form. Check the exact dates and amounts. Decline or leave the form without submitting to keep billing unchanged.

| Your choice | What happens |
| --- | --- |
| `END` when shown | Cancel at the end of the current paid period with no further automatic payment. |
| `WITHDRAW` | Withdraw permission for future automatic charges immediately, even after the deadline. Access continues through the paid period. Stob reviews any remaining agreement separately. |
| `FINAL` after the deadline | Review one final monthly renewal at the displayed price, US$319 or US$399. The second form asks you to type the payment confirmation matching that exact amount. Decline to leave the subscription unchanged. If paid, access continues for that final month. There is no later renewal. |

Cancellation carries no extra fee. A cancellation request makes no immediate charge. You can withdraw permission for a previously approved final renewal before it is collected. Open the cancellation review again and confirm withdrawal.

Check the returned status and end date. **Pending** means Stob is still checking the request. If the result is unclear, check your subscription or contact Stob before trying again. Closing the app, removing Stob or letting access expire does not cancel a subscription.

If your app cannot show the form, follow the [private terminal instructions](./SETUP.md#check-or-cancel-in-terminal) or contact Stob billing support.


## Update a terminal installation

Finish any pending actions before updating. Use the same operating system account and run `npx @stob/cli update` to preserve an existing registration. Start a new private conversation after updating. If you previously installed only the local planner, the update leaves it local. Run the install command for your app when ready to verify email and begin saved onboarding. The previous local chat stays private.

## Check the npm package

For a terminal installation, use the official [@stob/cli 1.14.0 release on npm](https://www.npmjs.com/package/@stob/cli/v/1.14.0). To check the published version and integrity value, run this command.

```sh
npm view @stob/cli@1.14.0 version dist.integrity
```

Confirm the version is `1.14.0`, then follow the [installation steps](#install) for your app.
