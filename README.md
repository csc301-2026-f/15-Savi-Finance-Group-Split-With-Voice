# Savi Finance — Group Split with Voice

Savi Finance users can split a purchase with one or more people, divide a group expense by receipt item, and see who owes what. This repository contains Team 15's CSC301 D5 handoff. The mobile app, API, release configuration, and implementation PRs live in [Savi's private monorepo](https://github.com/cheapreats/ce).

[D5 demo video](#d5-demo-video) · [Access and rollout](#access-and-rollout) · [User guide](#user-guide) · [Developer setup](#developer-setup) · [Testing and evidence](#testing-and-evidence) · [Implementation status](#implementation-status) · [Remaining work](#remaining-work)

## D5 demo video

[Watch the Savi Finance Group Split demo](https://youtu.be/-rDH_iDTsiw)

**Permission: Teaching team only**

<details>
<summary>Team members’ verbal consent for Athena sharing</summary>

- "I agree", Sambhav Athreya, December 7, 2026.
- "I agree", Pranay Chopra, December 7, 2026.
- "I agree", David Daniliuc, December 7, 2026.
- "I agree", Shaun Danny, December 7, 2026.
- "I agree", Sumedh Gadepalli, December 7, 2026.
- "I agree", Shahmeer Khan, December 7, 2026.
- "I agree", Praneeth Suryadevara, December 7, 2026.

</details>

## Access and rollout

Ask a Savi maintainer for access to `cheapreats/ce` and to the internal development build or approved test environment. Ralph Maamari is the Savi partner contact for this handoff. Course reviewers with repository access can open the implementation PRs for screenshots, recordings, and checks. New contributors can run both the mobile client and API locally using the instructions below.

Savi owns the mobile builds, backend deployments, and feature rollout. The production API runs on Railway, where Savi keeps the deployment configuration for `main`. Local development uses the Docker stack.

For a partner walkthrough, use a development build and compatible API from the same revision. For a release, use Savi's [Expo/EAS profiles](https://github.com/cheapreats/ce/blob/main/sba-mobile/eas.json), [development build workflow](https://github.com/cheapreats/ce/blob/main/.github/workflows/expo_build_mobile_dev.yaml), and [iOS build workflow](https://github.com/cheapreats/ce/blob/main/.github/workflows/expo_build_ios.yaml). Confirm the installed build, deployed API, and effective flags before sharing it with users. Public app-store availability was outside the handoff verification. [Railway configuration](https://github.com/cheapreats/ce/blob/main/.railway/README.md)

### Configure the features

- **Groups and the Splits card.** Use **Account → Diagnostics → View All Flags** in a development build. Enable `group_card` for Groups and `mobile_split_balances` for the Overview card; both are app-side overrides that the server does not return, so they are off unless set there. `mobile_one_off_splits` (returned by the server, off by default with an empty trusted-user list) gates the mobile one-off split editor.
- **Confirmed one-off splits and guest invites.** Set `EXPO_PUBLIC_EXPENSE_SPLIT_WRITES=true` in `sba-mobile/.env.local` and `EXPENSE_SPLITS_ENABLED=true` in the local API's ignored `sf1/api/.env`. Use an approved non-production API origin and restart Metro and the API after changes. The identity editor uses the development persistence path. Before distributing a build with guest invitations, verify the claim link opens the installed client and works after sign-in. [Mobile configuration](https://github.com/cheapreats/ce/blob/main/sba-mobile/README.md#development-identity-split-editor) · [Guest invitation guide](https://github.com/cheapreats/ce/blob/main/sba-mobile/docs/split-guest-invitations.md)
- **Email.** `GROUP_SPLIT_EMAIL_NOTIFICATIONS_ENABLED=true` enables group emails for events such as new shares, settlements, removals and invitations. One-off participant email uses `EXPENSE_SPLIT_EMAIL_NOTIFICATIONS_ENABLED=true` together with `EXPENSE_SPLITS_ENABLED=true`. Set the applicable flags before creating test events. Use the local Mailpit inbox at [localhost:8025](http://localhost:8025) with `MAIL_DRIVER=smtp` to inspect messages. In hosted environments, Savi manages the mail provider and investigates exhausted delivery attempts. [Email events, recipients and retry behavior](https://github.com/cheapreats/ce/blob/main/sf1/api/expensesplit/README.md#split-email-notifications). 
- **Voice reminders.** `GROUP_SPLIT_VOICE_FOLLOWUPS_ENABLED=true` enables the group runner and exposes `group_split_voice_followups` to the client ([#9012](https://github.com/cheapreats/ce/pull/9012)); `ONE_OFF_SPLIT_VOICE_FOLLOWUPS_ENABLED=true` does the same for one-off splits (`one_off_split_voice_followups`). The MCP tool `start_follow_up_call` ([#9077](https://github.com/cheapreats/ce/pull/9077)) schedules a call on demand under the same flags. A call also needs Savi's Ask Savi voice-call service (`ASK_SAVI_VOICE_CALLS_ENABLED`, the LiveKit settings and a SIP trunk), the voice worker from current `main` ([#9109](https://github.com/cheapreats/ce/pull/9109) fixed how it joins calls) running with `LIVEKIT_*`, `DEEPGRAM_API_KEY`, `ELEVEN_API_KEY`, the voice ID and `OPEN_ROUTER_API_KEY` (`dev.sh up` does not start it), a payer who is allowed to use Ask Savi calls (`ASK_SAVI_VOICE_CALL_USER_ALLOWLIST`), and an opted-in recipient with a verified callable number. Use the runner tests to verify consent, calling windows and the attempt cap. Savi can pause the runner by turning the backend flag off. [Runner and policy](https://github.com/cheapreats/ce/tree/main/sf1/api/groupsplitvoicefollowups) · [Voice worker configuration](https://github.com/cheapreats/ce/blob/main/sf1/voice-agent/worker/README.md)
- **Splits through an AI assistant (MCP).** Savi's hosted MCP server (`sf1/hosted-mcp`) runs the split handlers inside its own process, so the flags that apply to the API must also be set on hosted-mcp: `EXPENSE_SPLITS_ENABLED`, `EXPENSE_SPLIT_EMAIL_NOTIFICATIONS_ENABLED`, `GROUP_SPLIT_EMAIL_NOTIFICATIONS_ENABLED`, `GROUP_SPLIT_VOICE_FOLLOWUPS_ENABLED` and `ONE_OFF_SPLIT_VOICE_FOLLOWUPS_ENABLED`. `dev.sh up --ci` and the hermetic workflow set them for both services. For deployed environments, Savi sets them in the Railway variables for the sf1/api and hosted-mcp services. The tool list is published at [financesavi.com/developers/mcp](https://financesavi.com/developers/mcp). [Server notes](https://github.com/cheapreats/ce/blob/main/sf1/hosted-mcp/AGENTS.md)

## User guide

Splits record who paid and who owes a share. Repayments happen outside Savi. The app can record a repayment after it happens.

### Split a receipt by item

1. Open **Overview → Add transaction → Expense** and tap the receipt camera button. Take a photo, select one from Photos, or tap **Enter manually**.
2. On the preview, use **Edit receipt** to correct item names, quantities, prices, tax and tip. The receipt menu also supports discounts and tax-inclusive prices. If extraction fails, retry or enter the receipt manually.
3. Tap **Split receipt → Assign items manually**, select your group, check the people who shared the expense on **Who's splitting?**, and tap **Continue**. The picker needs a group with at least one other accepted member.
4. On **Split items**, tap the people who shared each item. **Everyone** shares that item with all selected people. In **Assign by text**, try “I had the burger, Alex had the pasta, we shared the nachos and drinks.” **Assign by voice** is available when enabled. Review the resulting assignments before continuing. **Ask Savi** opens chat with receipt context.
5. Tap **Review split → Use split in transaction**. Confirm the transaction name and your funding account, then tap **Create** to save the payment and shares. Open the group's **History** for the receipt and debts, or **Summary** for outstanding balances.

Shared items divide evenly. Tax and tip follow the participants' item subtotals, and the review reconciles the shares to the receipt total. Use **Don't split** to return the full amount to the transaction draft. [Receipt implementation and walkthrough](https://github.com/cheapreats/ce/pull/6761)

### Split an expense with a group

1. From **Overview → Groups**, create or open a group. In group settings, use **Invite member**. The recipient accepts from **Notifications → Join**. Only the payer needs a funding account.
2. In the group, tap **New Transaction**. Enter a description and total, choose your funding account, and select the accepted members who shared the expense. You can tap the group name to switch groups. The expense details stay in the draft, and you choose participants again for the new group.
3. Choose **Even**, **Amounts**, or **Percentages**. If the same people split an expense together in this group recently, tap **Split like last time** to reuse that ratio. The suggestion only changes the shares when you select it.
4. Check the preview and tap **Create**. Review the saved shares in **History**. Once someone repays you, use **Summary → Mark [person] settled** to mark that person's full share as settled.

Current group members can see the group's expenses and shares. Pending invitees and former members cannot participate in new group splits. If someone leaves, their existing share remains visible to current members and the payer can still mark it settled. To split with a non-member, use a one-off expense with a guest. [Group split integration](https://github.com/cheapreats/ce/pull/6761) · [Membership cases](https://github.com/cheapreats/ce/pull/8892) · [Remembered group ratios](https://github.com/cheapreats/ce/pull/8937) · [Group picker](https://github.com/cheapreats/ce/pull/9034)

### Split a one-off expense

1. In the development build with confirmed split writes enabled, open **Add transaction → Expense**. Enter the expense and choose an account owned by your personal profile.
2. Tap **Split → Total with Others**. Search for someone with an accepted connection through a household, group or organization, or select or create a guest. The picker can suggest eligible people from recent splits. **Split like last time** can reuse the ratio for the same set of people.
3. Choose **Equal**, **Amount**, or **Percentage**, check each person's share, and tap **Apply → Create**. In the manual name-based split editor, an eligible amount row can show how much it would add or subtract to reconcile a remainder. Tap that control to apply the difference to the chosen row.
4. Reopen the transaction and choose **Edit → Manage split** to change the allocation. To remove the split, remove the other participants, choose **Remove split**, and save. Wallet shows the full payment. Spending counts the payer's share of a confirmed split.
5. To invite a guest to claim their shares, open **Share invite** on their row and share the link through the phone's share sheet. The link expires after 24 hours. The recipient signs in with the matching verified email. If they install the app first, they should then reopen the original invitation.

For confirmed one-off balances, open **Account → Split balances**. The payer can record repayments and review or undo recorded events. Active repayment or waiver events lock the split against editing or deletion until those events are undone. [One-off editor and saving](https://github.com/cheapreats/ce/pull/6768) · [Mobile recommendations](https://github.com/cheapreats/ce/pull/8918) · [Amount remainder](https://github.com/cheapreats/ce/pull/9034) · [One-off repayments](https://github.com/cheapreats/ce/pull/9010)

### Check balances on Overview

Open **Overview → Splits** and tap **Owed to you** or **You owe**. Open a person to see the expenses included in their balance. The card groups one-off and group balances and lists other currencies separately.

Use **Resolve** to hide a person's outstanding balances in that group from the card totals. **Resolved → Undo** reopens a locally resolved balance. This preference is stored per signed-in account on the device. To settle a share on the server, use the group's **Summary** or the one-off **Account → Split balances** workflow. [Splits card](https://github.com/cheapreats/ce/pull/6770)

### Manage group follow-up calls

When the feature is enabled, the notice after joining a group offers **Allow calls** or **No calls**. You can change your choice any time under **Notification Settings → Shared expenses** or ask Savi to stop during a call. Savi can call an opted-in person about outstanding shares up to three times per expense, within scheduled daytime windows. The call asks about the repayment. The payer records a completed payment in Savi. [Group voice follow-ups](https://github.com/cheapreats/ce/pull/9012)

### Use splits from an AI assistant (MCP)

Savi's MCP server lets an AI assistant such as Claude work with your splits on your behalf. Connect the assistant to `https://mcp.financesavi.com/mcp` and sign in with your Savi account. You approve access, and the assistant acts as you. It is limited to 300 requests a minute.

You can ask in plain language, for example:

- “Split a $90 dinner equally between me and Alex from my checking account.”
- “List my one-off splits.”
- “Alex paid me $10 on the dinner split.”
- “Ask Savi to call Alex about the groceries split.”

| Area | Tools |
|---|---|
| One-off splits | `create_one_off_split`, `list_one_off_splits`, `update_one_off_split`, `record_one_off_split_payment`, `cancel_one_off_split` |
| People | `search_split_people`, `list_split_contacts`, `read_split_contact` (no phone or email shown) |
| Groups | `list_groups`, `read_group` (no emails or join link), `list_group_invitations`, `waive_group_split_share`, `leave_group` |
| Calls | `start_follow_up_call` |

How they behave:

- **Confirmation.** Cancelling a split, leaving a group and requesting a follow-up call each need an explicit confirmation before they run.
- **Safe retries.** Creating a split and recording a payment take a caller-supplied retry key, so a repeated request is recorded once.
- **Balances.** `list_one_off_splits` returns each person's share, what has been paid, and the IDs needed to record a payment or request a call.
- **Follow-up calls.** `start_follow_up_call` works for group and one-off splits. Only the payer can use it, the other person must have agreed to calls (a guest on a one-off split can be called until their invitation expires), and Savi calls at most once a day. The tool schedules the call and replies that it was requested. The API runner places the call, within the consent, calling-window and three-attempt rules above. A split that used its three attempts can be reopened for one more call. Settled, waived, opted-out or deleted shares cannot be restarted.
- **Not included in this release.** Further group tools are being built in a separate pull request by a Savi developer and were not merged at the time of this handoff. Changing call consent and accepting a group invitation are done in the app, not through MCP. People can be edited or removed on a one-off split with `update_one_off_split` and `cancel_one_off_split`. Groups can also be created through the API's `createGroup` call, which is how the local test setup creates them.

## Developer setup

Follow Savi's [backend guide](https://github.com/cheapreats/ce/blob/main/dev/README.md) and [mobile guide](https://github.com/cheapreats/ce/blob/main/sba-mobile/README.md) for the versions of Docker, Go/Bazel, Node/npm and native tools supported by your checkout. Use macOS and Xcode for the iOS simulator or Android development tools for Android. Savi's native modules require an Expo development client.

1. Clone the private monorepo with your Savi GitHub account and check out `main`. To reproduce the documented source, use [`4b085d628d`](https://github.com/cheapreats/ce/commit/4b085d628d0654cb35eeff5a50c665e49518ec72). Run both the API and mobile client from that checkout.

   ```sh
   git clone https://github.com/cheapreats/ce.git
   cd ce
   git switch main
   ```

2. Start Docker and run `make dev-up` from the repository root in a dedicated terminal. It starts the local services and prepares missing environment files. Check startup from another terminal with `make dev-status` or open the [API health endpoint](http://localhost:8080/healthz).
3. Follow the mobile guide to trust the local development CA on the simulator or device, then run `make dev-mobile` from the root to configure the local HTTPS API and authentication. Check the client's API origin before signing in.
4. From `sba-mobile/`, install dependencies and build the development client for your simulator. Use `npm run android` in place of `npm run ios` for Android. If the native build already started Metro, connect to that instance. Otherwise start Metro separately.

   ```sh
   cd sba-mobile
   npm ci
   npm run ios
   # If Metro is not already running
   npx expo start --dev-client --clear
   ```

5. Use the seeded local identities, such as `alextest1@financesavi.com` and `sarahtest2@financesavi.com`, with the local sign-in flow. The seeded development stack defaults to code `123456` for these local test identities. Create a group, accept the invitation on the second account, and select a payer-owned funding account. Save a small synthetic expense and confirm that it appears in **History**. Manual expense demos need no live banking connection.

### Receipt providers and troubleshooting

- **Local receipt tests:** The backend stack has fake providers for repeatable tests. For deterministic receipt API tests, set `OPEN_ROUTER_FAKE_MODE=hermetic` in `sf1/api/.env` and run `make dev-restart-api` from the repository root.
- **Live receipt extraction:** Put a Savi-approved `OPEN_ROUTER_API_KEY` in the ignored backend environment, clear `OPEN_ROUTER_FAKE_MODE`, and restart the API. The receipt handler routes OCR through OpenRouter. The client uses the local API, which handles provider credentials. Manual entry and typed assignment work without an OCR key. [Backend environment template](https://github.com/cheapreats/ce/blob/main/sf1/api/.env.example)
- **Client cannot connect:** Check `make dev-status`, the configured API origin, certificate trust and the Metro terminal. Restart Metro after changing the app environment and rebuild the development client after native dependency changes. If the default Metro port is occupied, use `--port 8082` and connect the client to that port.
- **One-off split will not save:** Check the local API origin and both write flags, then restart Metro and run `make dev-restart-api`. If the people picker is empty, confirm the other test user has accepted a group invitation or use a saved guest.
- **Groups or participants are missing:** Verify `group_card`, accept the invitation on the second account and refresh the group. For extraction failures, check `dev/.logs/sf1-api.log` for the provider error or enter the receipt manually.
- **Stop local services:** `make dev-down` stops the stack and preserves local data. `make dev-reset` deletes local data and reseeds. Check the backend guide before tearing down an isolated stack, where teardown removes that stack's volumes.

### Run and test the MCP server locally

1. Set `EXPENSE_SPLITS_ENABLED`, `EXPENSE_SPLIT_EMAIL_NOTIFICATIONS_ENABLED`, `GROUP_SPLIT_EMAIL_NOTIFICATIONS_ENABLED`, `GROUP_SPLIT_VOICE_FOLLOWUPS_ENABLED` and `ONE_OFF_SPLIT_VOICE_FOLLOWUPS_ENABLED` to `true` for hosted-mcp. `./dev/dev.sh up --ci` does this; otherwise add them to `sf1/hosted-mcp/.env` (from `dev/env/hosted-mcp.env`).
2. Start the stack and copy the auth token printed for a seeded user such as `alice@local.dev`. The server listens on port 47832 (48832 with `DEV_PORT_OFFSET=1000`).
3. Connect an MCP client, for example Claude Code from a separate directory:

   ```sh
   claude mcp add --transport http --scope local savi-local http://localhost:47832/mcp --header "Authorization: Bearer <token>"
   ```

   If the token is rejected, set `MCP_ACCEPT_SF1_BEARER=true` in `sf1/hosted-mcp/.env` and restart.
4. Create a group and invite a second seeded user on the API, accept as that user, then ask the assistant to split an expense with them. Mailpit shows the email.

### Where to make changes

- **Receipt and group screens:** [`sba-mobile/screens/groups/`](https://github.com/cheapreats/ce/tree/main/sba-mobile/screens/groups), [shared receipt controls](https://github.com/cheapreats/ce/tree/main/sba-mobile/components/groups), and [the receipt draft slice](https://github.com/cheapreats/ce/blob/main/sba-mobile/redux/slices/receiptSplitSlice.ts). Both save flows use [`create_group_transaction`](https://github.com/cheapreats/ce/tree/main/sf1/api/rpc/handlers/create_group_transaction). Preserve the retry key for unchanged submissions and reconcile shares in integer cents.
- **One-off splits and recommendations:** [Mobile editor](https://github.com/cheapreats/ce/blob/main/sba-mobile/components/transactions/ExpenseSplitEditorContent.tsx), [participant RPC](https://github.com/cheapreats/ce/tree/main/sf1/api/rpc/handlers/manage_expense_split_participants), and [`sf1/api/expensesplit/`](https://github.com/cheapreats/ce/tree/main/sf1/api/expensesplit). Recommendations use eligible people and recent saved history. Group suggestions exclude in-progress saves. Weekday matching honors the caller's device time zone for timed expenses and preserves the stored calendar day for date-only bank rows.
- **Balances, calls and email:** [Overview balances hook](https://github.com/cheapreats/ce/tree/main/sba-mobile/hooks/split-balances), [group follow-up runner](https://github.com/cheapreats/ce/tree/main/sf1/api/groupsplitvoicefollowups), and [shared Go mail templates](https://github.com/cheapreats/ce/tree/main/sf1/mail). The shared email layout owns the QR card styling; the layout regression test covers it.

## Testing and evidence

Run focused tests before opening a PR in Savi's monorepo. Include the relevant simulator or device reproduction and test results. Savi's [required checks](https://github.com/cheapreats/ce/blob/main/.github/workflows/required-checks.yaml) and [hermetic workflow](https://github.com/cheapreats/ce/blob/main/.github/workflows/hermetic_tests.yaml) provide CI evidence by revision. Use `make presubmit` from the monorepo root for broader checks.

### Mobile and backend checks

From `sba-mobile/` after `npm ci`:

```sh
npx jest --runInBand --runTestsByPath \
  screens/groups/receiptSplitAllocation.spec.ts \
  screens/groups/receiptSplitDraft.spec.ts \
  screens/groups/ReceiptSplitAssignmentScreen.spec.tsx \
  screens/groups/CreateGroupTransactionScreen.spec.tsx \
  screens/groups/CreateReceiptSplitScreen.spec.tsx \
  components/transactions/TransactionForm.spec.tsx \
  components/transactions/expenseSplitEditor.spec.ts \
  components/transactions/confirmedExpenseSplit.spec.ts \
  components/transactions/GuestSplitInviteControls.spec.tsx \
  services/confirmedExpenseSplitService.spec.ts \
  screens/transaction/ClaimSplitInviteScreen.spec.tsx \
  components/transactions/ExpenseSplitEditorSheet.spec.tsx \
  components/home-widgets/SplitBalancesWidget.spec.tsx
```

From `sf1/`:

```sh
bazel test --jobs=2 \
  //api/rpc/handlers/create_group_transaction:create_group_transaction_test \
  //api/rpc/handlers/update_group_transaction:update_group_transaction_test \
  //api/rpc/handlers/get_transaction_info_by_receipt:get_transaction_info_by_receipt_test \
  //api/expensesplit:expensesplit_test \
  //api/groupsplitvoicefollowups:groupsplitvoicefollowups_test \
  //mail:mail_test
```

For deterministic API coverage, start the local API and database with fake providers, then run from the monorepo root:

```sh
cd smoke-tests/hermetic
npm ci
npm run test:hermetic:filter -- 'createGroupTransaction|getTransactionInfoByReceipt|uploadFile|expense split recommendations|group split recommendations'
```

For one-off API checks, start the local API with `EXPENSE_SPLITS_ENABLED=true` and add `EXPENSE_SPLIT_EMAIL_NOTIFICATIONS_ENABLED=true` for the email cases. From `smoke-tests/hermetic/`, run `npm run test:hermetic:filter -- 'expense split'`.

To render a synthetic split email and inspect the shared QR card, run from `sf1/`:

```sh
bazel run //mail:preview -- --template expense-split-added --output /tmp/split-added.html
```

### Smoke test after setup

Run these checks in a development or staging environment after changing the app build, API, or feature flags.

- **Receipt and persistence.** Use a synthetic receipt with Burger $18, Pasta $16, Nachos $12, Drinks $8, tax $7.02 and tip $8.10. Assign the burger to the payer and pasta to the other participant, then share the nachos and drinks. Review the $69.12 total, $35.84 payer share and $33.28 debt. Save, reopen History, and confirm that the other account sees its share. [Receipt workflow evidence](https://github.com/cheapreats/ce/pull/6761)
- **One-off saving and spending.** Save a $42 expense split $12 for the payer and $30 for the participant. Check that Wallet shows −$42 and **Insights → Spending** shows $12. Reopen **Edit → Manage split**, then check that the guest invitation opens the claim screen on the other device. [One-off implementation and evidence](https://github.com/cheapreats/ce/pull/6768)
- **Membership, retries and privacy.** Verify that a pending invitee is unavailable, a former member's saved share remains on the expense, and an unchanged retry creates only one payment and debt set. The server checks accepted membership and account ownership and keeps signed receipt URLs out of group-visible snapshots. [Membership regression tests](https://github.com/cheapreats/ce/pull/8892) · [Save and retry tests](https://github.com/cheapreats/ce/blob/main/smoke-tests/hermetic/definitions/createGroupTransaction-rpc.hermetic.ts) · [Snapshot test](https://github.com/cheapreats/ce/blob/main/sf1/api/models/group_transaction_test.go)
- **Suggestions and balances.** Save an uneven split and create a new one with the same people to verify reuse. Changing the group or member set should remove the prior suggestion. Check a timed expense near midnight and a date-only bank expense for weekday matching. On Overview, check currency separation and Resolve/Undo. [Suggestion cases](https://github.com/cheapreats/ce/pull/9031) · [Weekday cases](https://github.com/cheapreats/ce/pull/9032) · [Widget verification](https://github.com/cheapreats/ce/pull/6770)
- **Notifications.** With the group email flag enabled, save a new group expense and check Mailpit for the recipient’s share and the rounded QR card. Use the follow-up runner tests to check consent, time windows, and the attempt cap. [Group email events](https://github.com/cheapreats/ce/pull/9026) · [QR layout regression](https://github.com/cheapreats/ce/pull/9045) · [Follow-up verification](https://github.com/cheapreats/ce/pull/9012)
- **Accessibility.** In the receipt editor, correct a negative tax and confirm the field error clears. On **Split items**, check that assistive technology announces the item, participant and selected state. Increase system text size and verify the editor and review layout. [Receipt editor](https://github.com/cheapreats/ce/blob/main/sba-mobile/screens/groups/ReceiptSplitEditor.tsx) · [Assignment tests](https://github.com/cheapreats/ce/blob/main/sba-mobile/screens/groups/ReceiptSplitAssignmentScreen.spec.tsx)

### Prior verification

D4 verified the four-item example with a live photo-library upload in the iOS simulator. A separate 90-second recording shows a $35 manual receipt with $17.50 shares. [Receipt integration PR](https://github.com/cheapreats/ce/pull/6761)

The D4 focused mobile run passed 159 tests across eight suites at [`cf82059587`](https://github.com/cheapreats/ce/commit/cf820595874c484475ddd8f95f51ed5af08cf2e3). The merged integration PR's recorded CI included a [failed static-gates check](https://github.com/cheapreats/ce/actions/runs/45752249854/job/139682635833). The one-off editor's [recorded checks](https://github.com/cheapreats/ce/pull/6768/checks) include a passing [mobile test job](https://github.com/cheapreats/ce/actions/runs/46091756207/job/140819105850) and a failing [mobile PR job](https://github.com/cheapreats/ce/actions/runs/46091756207/job/140819105936) at final head [`ad7a2402d2`](https://github.com/cheapreats/ce/commit/ad7a2402d22ae047e8391800da6912417d33ba1e). Use the commands above to verify the build you plan to use.

## Implementation status

Verified on Savi's `main` at [`4b085d628d`](https://github.com/cheapreats/ce/commit/4b085d628d0654cb35eeff5a50c665e49518ec72) on December 7, 2026. Release availability follows Savi's build, backend and flag configuration.

- **Group and receipt integration:** [#6761](https://github.com/cheapreats/ce/pull/6761) merged both flows. [#6759](https://github.com/cheapreats/ce/pull/6759) and [#6760](https://github.com/cheapreats/ce/pull/6760) preserve the original receipt and transaction-split work.
- **One-off splits:** [#6768](https://github.com/cheapreats/ce/pull/6768) merged the mobile editor, confirmed saving, own-share spending and guest-invitation code at [`e663f4ebbc`](https://github.com/cheapreats/ce/commit/e663f4ebbc6eec9ffa488d8c2a1cc10017edcbd0). The backend foundation merged in [#6605](https://github.com/cheapreats/ce/pull/6605), [#6606](https://github.com/cheapreats/ce/pull/6606), [#6607](https://github.com/cheapreats/ce/pull/6607), [#6608](https://github.com/cheapreats/ce/pull/6608) and [#6609](https://github.com/cheapreats/ce/pull/6609). [#6769](https://github.com/cheapreats/ce/pull/6769) and [#7452](https://github.com/cheapreats/ce/pull/7452) retain the earlier spending and invitation review context.
- **Overview and membership:** [#6770](https://github.com/cheapreats/ce/pull/6770) merged the Splits card. [#8892](https://github.com/cheapreats/ce/pull/8892) added regression coverage for outsiders, pending invitees and former members.
- **Split suggestions:** [#8893](https://github.com/cheapreats/ce/pull/8893) added the recommendation API. [#9031](https://github.com/cheapreats/ce/pull/9031) excluded unsaved group expenses, and [#9032](https://github.com/cheapreats/ce/pull/9032) corrected local weekday matching.
- **Follow-ups and allocation:** [#9012](https://github.com/cheapreats/ce/pull/9012) added opt-in group follow-up calls. [#9034](https://github.com/cheapreats/ce/pull/9034) streamlined remainder assignment and the group expense picker. [#9109](https://github.com/cheapreats/ce/pull/9109) made the voice worker report availability and send its identity to LiveKit, which outbound calls need.
- **Email:** [#9026](https://github.com/cheapreats/ce/pull/9026) added group event emails. [#9045](https://github.com/cheapreats/ce/pull/9045) restored the rounded QR card in the shared email layout.
- **MCP tools:** [#9077](https://github.com/cheapreats/ce/pull/9077) exposed 14 split, group and follow-up call tools in the hosted MCP server. [#9082](https://github.com/cheapreats/ce/pull/9082) made `list_one_off_splits` work by creating the balance indexes when hosted-mcp starts, set the split flags on hosted-mcp in dev and CI.

## Remaining work

- **Flags to turn on.** In production, set `EXPENSE_SPLITS_ENABLED`, `EXPENSE_SPLIT_EMAIL_NOTIFICATIONS_ENABLED`, `GROUP_SPLIT_EMAIL_NOTIFICATIONS_ENABLED`, `GROUP_SPLIT_VOICE_FOLLOWUPS_ENABLED` and `ONE_OFF_SPLIT_VOICE_FOLLOWUPS_ENABLED` on both the sf1/api and hosted-mcp services, and set `MAIL_DRIVER` to a real provider. Add `mobile_one_off_splits` users to its trusted list. Deploy the voice worker from current `main` for calls.
- **MCP tools.** The remaining group tools are in a separate pull request by a Savi developer. Creating and deleting groups are not yet available as MCP tools. Clients that request no scope currently get full read and write access, and hosted-mcp does not filter results by household visibility. Both should be tightened before wider release.
- **UI updates.** Changes to the split screens, group flows and Splits card follow Savi's mobile release process. They ship as Savi updates the app build and the flags above.

## Previous Deliverables

Earlier submissions and recordings are retained for contribution and product-evolution evidence. The current workflows above take precedence over historical screen layouts.

<details>
<summary>Course deliverables, walkthroughs and team context</summary>

### Feature attribution from D4

- One-off expense splitting — David and Shaun
- Receipt item splitting — Praneeth and Shahmeer
- Group transaction splitting — Sumedh and Pranay
- Overview Splits card — Sambhav

The PRs under [Implementation status](#implementation-status) record later changes and their authors.

### Deliverable 3

- [Product evolution and retrospective](deliverables/D3/product-evolution.md)
- [Individual contributions](deliverables/D3/Individual_Contributions_Deliverable3.md)

### D3 improvement and walkthroughs

**What changed since D2:** After D2, a receipt split could be built but not saved, so it never became a real group expense. In D3, receipt splitting saves through the shared group-expense flow: one person scans a receipt, assigns items to group members (by tapping, or by typing a sentence), and saves it; the other person then sees what they owe on their own account and in the group's history.

**What changed since D2 (one-off splits):** After D2, the one-off editor was a read-only preview, and saving and own-share spending were still drafts. In D3, a one-off split can be saved, reopened, edited and removed. Spending counts only your share while Wallet keeps the full payment, and failed creates and deletes can now be retried safely. For current merge status, see [Implementation Status](#implementation-status); the recordings below show the D3 development state.

**Walkthrough video (3:30):** [Receipt split, end to end](https://drive.google.com/file/d/1_RcoIVwYVeFO3oh8SeUBXMU0YUKbhP6R/view?usp=sharing). Recorded on the iOS Simulator against a local Savi backend running the integration branch ([#6761](https://github.com/cheapreats/ce/pull/6761)), with two test accounts. Alex scans a receipt (Burger $20, Nachos $12, tax $4, tip $4), assigns items by typing *"Sarah had the burger, we shared the nachos"*, and saves; Sarah then sees that she owes $32.50. The scan step waits about 15 seconds for the AI response.

**Walkthrough video (2:17):** [One-off split, Wallet and Spending](https://drive.google.com/file/d/1KaMqoWcxLLfajq9Pm_DCc2pHlZnHNevy/view?usp=sharing). Recorded on the iOS Simulator against a local Savi backend running the one-off stack. A $42 expense is split $12 / $30 and saved: Wallet shows the full −$42 payment, and Spending shows the payer's $12 share. A short [Android recording (0:08)](https://drive.google.com/file/d/145_8mzCBMKQLj8w-mCyeg4eo_Anwdo8s/view?usp=sharing) shows the same result, and screenshots are in [#6769](https://github.com/cheapreats/ce/pull/6769).

**Screenshots (D3):** D2 "before" screenshots are in the description of [#6759](https://github.com/cheapreats/ce/pull/6759).

| Receipt read by Savi's AI | Items assigned from a typed sentence | Sarah sees she owes $32.50 | Sarah's group history |
|---|---|---|---|
| ![Receipt read by Savi's AI](deliverables/D3/screenshots/receipt-scanned.jpg) | ![Items assigned, with each person's total](deliverables/D3/screenshots/after-items-assigned.jpg) | ![Sarah's group shows she owes $32.50](deliverables/D3/screenshots/after-sarah-owes.jpg) | ![Sarah's group history with receipt items and her debt](deliverables/D3/screenshots/after-sarah-history.jpg) |

### Deliverable 2

- [Iteration review and retrospective](deliverables/D2/iteration-02-review.md)
- [Individual contributions](deliverables/D2/Individual_Contributions_Deliverable2.md)
- Group split integration checkpoint: [`3f5caef7b`](https://github.com/cheapreats/ce/commit/3f5caef7b2d047ecd64b25c4c9849c700fd67c10), linked through [integration PR #6761](https://github.com/cheapreats/ce/pull/6761). The other feature PRs provide their own implementation and verification details.

### Deliverable 1

- [Planning document](deliverables/D1/planning.md)
- [Mockup instructions](deliverables/D1/mockup.md)
- Team information: `deliverables/team/`

### Course and meeting context

- Official CSC301 group number: **15**. Team name in the tutorial schedule: **Team 12**.
- Tutorial: **Thursdays, 7:00-7:30pm Toronto time**, with mentor TA **Rayan El Ghazzi**. [Tutorial schedule](https://q.utoronto.ca/courses/441425/pages/tutorial-schedule).
- Recurring partner meeting: **Wednesdays, 6:00-6:20pm Toronto time**, on [Google Meet](https://meet.google.com/ogv-qkay-sxa), organized by **ralphpalxyz@gmail.com**.
- Mentor TA contact: **rayan.el.ghazzi@mail.utoronto.ca**. [Course syllabus](https://q.utoronto.ca/courses/441425/assignments/syllabus).

</details>

## License

Our contributions will follow Savi Finance's existing licensing and confidentiality requirements, since we are developing directly within their privately-owned codebase. We will not apply a separate open-source license unless the partner requests.

The code is intended for use within Savi's product and will not be publicly redistributed without permission.
