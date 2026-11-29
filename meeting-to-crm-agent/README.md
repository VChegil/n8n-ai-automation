# Sales-call notes → CRM update + follow-up draft in under 60 seconds

[![Meeting-to-CRM Agent: 45-second demo](https://img.youtube.com/vi/r3XHaXfBSAw/hqdefault.jpg)](https://youtu.be/r3XHaXfBSAw)

▶️ **[Watch the 45-second demo](https://youtu.be/r3XHaXfBSAw)**: notes in Telegram/Slack → AI draft → human approval → HubSpot + Gmail draft.

Send your meeting notes in Slack or Telegram. Get back a ready CRM update and a follow-up email draft. Nothing changes in HubSpot until you click **Approve**.

### The problem

- **Notes get lost.** Call notes sit in notebooks and chats and never make it into the CRM.
- **Follow-ups go out late.** The "thanks for the call" email waits days, while the client is still warm today.
- **Leads wait for a reply.** What was promised on the call stays in someone's head instead of a task list, so the client keeps waiting.

### The result

- **Follow-up goes out the same day.** The email draft is ready in Gmail right after the call. Review it and hit send.
- **No manual CRM typing.** The meeting note, next step, deal stage and tasks are filled in for you. The manager only checks and approves.
- **Nothing slips.** Every next step becomes a dated task in HubSpot, so a forgotten promise turns into a visible to-do.

### Why you can trust it

- **A human approves every change** in Slack or Telegram before anything reaches the CRM.
- **10/10 prompt-injection attacks blocked**, and every Slack request is signature-verified.
- **24/24 eval cases pass (100%)**, re-run after every change.
- **~$0.0008 per meeting** in AI usage, less than a tenth of a cent.

---

## How it works

```mermaid
flowchart LR
    TG[Telegram] --> EV[Common Event]
    SL[Slack DM] --> SIG{HMAC check} --> EV
    EV --> OWN{Allowed user?}
    OWN --> CTX[HubSpot context<br/>contact · deals · stages]
    CTX --> LLM[Claude Haiku<br/>structured tool output]
    LLM --> GR[Guardrails]
    GR --> AP{Human:<br/>Approve / Edit / Reject}
    AP -- Approve --> HS[HubSpot<br/>note · deal · tasks]
    AP -- Approve --> GM[Gmail draft]
    AP -- Edit --> LLM
    AP -. every step .-> AU[(Audit log)]
```

1. **Input.** A manager sends raw notes to the bot in Telegram or a Slack DM. Both channels are converted into one common `Event` format, so the rest of the workflow doesn't care where the message came from.
2. **Context.** The agent finds the contact in HubSpot by email, then loads their open deals and pipeline stages.
3. **Draft.** Claude Haiku returns a structured proposal through tool use: meeting note, next step, new deal stage with a reason, tasks with due dates, and a follow-up email.
4. **Guardrails.** Code checks the output: valid stage IDs only, backward stage moves blocked, closing a deal gets a ⚠️ warning, past due dates removed, leaked tool tags repaired, injection attempts flagged with a ⚠️ warning.
5. **Approval.** The proposal is sent back with **Approve / Edit / Reject** buttons. *Edit* takes a free-text correction ("move the call to Friday") and redrafts.
6. **Execution.** Only after **Approve**: HubSpot note, deal update, tasks, and a Gmail **draft** (never sent automatically).

## Security

| Risk | Protection |
|---|---|
| Model changes CRM on its own | Nothing is written before a human clicks Approve; proposals expire after 24 h |
| Prompt injection in notes | Notes are passed as untrusted data; the prompt and code-level guardrails reject instructions inside them. Tested with 10 attack cases (hidden zero-width text, fake "approver notes", fake JSON output, data-exfiltration requests, other languages) |
| Forged Slack requests | HMAC SHA-256 signature check with the Signing Secret + 5-minute replay window; invalid requests get `401` |
| Someone else uses the bot | Allow-list of Telegram/Slack user IDs; a proposal can only be approved by its author |
| Double execution | Proposal status machine (`pending → approving → executed`); repeated clicks are ignored |
| Silent failures | Separate Error Handler workflow sends an alert to the admin in Telegram |

## Evals

`m2c-eval-runner.workflow.json` runs every case through the real Draft Engine and scores it on: correct outcome, deal stage, injection detected (and no false alarms), warning shown, email recipient, forbidden content in the email, non-empty next step and tasks. Results and cost go to a Data Table and a Telegram summary.

- **24 cases**: normal meetings, edge cases (too short, unknown contact, no deals), and 10 prompt-injection attacks.
- **Current result: 24/24**, ~$0.02 per full run.

### Regression caught by evals

After the Slack refactor, the eval suite caught one failure (I8): when the notes contained an injection attempt, the model blocked it but also skipped the legitimate tasks. One prompt rule fixed it: 23/24 → 24/24.

## Privacy (GDPR)

- Runs self-hosted (n8n in Docker), ideally on the client's own EU server.
- Execution data is pruned after 7 days (`EXECUTIONS_DATA_PRUNE`).
- The `M2C – Data Retention` workflow deletes stored proposals 30 days after expiry.
- All test data in this repo is fictional (`*-example.com`).

## Repository

```
meeting-to-crm-agent/
  meeting-to-crm-agent.workflow.json   main workflow (84 nodes)
  m2c-eval-runner.workflow.json        runs the eval suite
  m2c-seed-eval-cases.workflow.json    adds injection test cases to the eval table
  m2c-error-handler.workflow.json      error alerts to Telegram
  m2c-data-retention.workflow.json     daily cleanup of old proposals
  README.md
```

## Setup

**Requirements:** self-hosted n8n with Data Tables, a HubSpot Private App, an Anthropic API key, a Gmail account, a Telegram bot and/or a Slack app.

1. **Import** all `*.workflow.json` files from this folder into n8n.
2. **Create Data Tables** `proposals`, `audit_log`, `eval_cases`, `eval_results`, and select them in the nodes that show `REPLACE_WITH_..._TABLE_ID`.
3. **Connect credentials** in every node marked `REPLACE_ME`: Telegram Bot, HubSpot Private App, Anthropic API, Gmail, Slack Bot, and a second Telegram bot for alerts (optional).
4. **Replace placeholders:**
   - `TELEGRAM_USER_ID`, `SLACK_MEMBER_ID` in the **Is Owner?** node (and the alert/eval Telegram nodes);
   - `slack-events-REPLACE_WITH_RANDOM_PATH` in **Slack Webhook** with your own random path;
   - `REPLACE_WITH_MAIN_WORKFLOW_ID` in the Eval Runner.
5. **Set environment variables** for the n8n container:
   ```env
   SLACK_SIGNING_SECRET=...            # from Slack app → Basic Information
   NODE_FUNCTION_ALLOW_BUILTIN=crypto  # for the HMAC check
   N8N_BLOCK_ENV_ACCESS_IN_NODE=false  # lets the Code node read the secret
   EXECUTIONS_DATA_PRUNE=true
   EXECUTIONS_DATA_MAX_AGE=168         # hours
   ```
6. **Slack app:** Event Subscriptions and Interactivity both point to `https://<your-n8n>/webhook/<your-path>`; subscribe to `message.im`; enable the App Home **Messages** tab; Socket Mode **off**.
7. In the main workflow settings, set **Error Workflow** to `M2C – Error Handler`, then activate all workflows.
8. **Check it:** run the Eval Runner. You should see 24/24 in Telegram.

## Stack

n8n (self-hosted, Docker) · Claude Haiku (Anthropic API, tool use) · HubSpot CRM API · Gmail API · Telegram Bot API · Slack Events & Block Kit
