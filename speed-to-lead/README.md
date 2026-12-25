# Every inbound lead gets a personal reply in about 2 minutes

A lead fills in the contact form on your site. Within about 2 minutes the agent has qualified it, updated HubSpot without duplicates, and drafted a short personal reply with your booking link. You approve the reply in Slack with one click.

*Demo video: coming soon.*

### The problem

- **Leads wait for a reply.** A form comes in on Friday evening and gets an answer on Monday. By then the lead has already booked a call with another agency.
- **Nobody types it into the CRM.** Form leads live in an inbox, so HubSpot has no contact, no deal and no reminder to call back.
- **Duplicates and double emails.** The same person submits twice, and the team creates two contacts or sends two replies.

### The result

- **A reply in about 2 minutes instead of hours.** Hot leads get a personal email with your calendar link while they are still on your site.
- **HubSpot is filled in for you.** Contact, company, deal for hot and warm leads, a note with the AI's reasoning, and a "reply" task with a due date.
- **No duplicates, nothing overwritten.** Existing contacts are found by email, companies by domain. Only empty fields are filled in. A repeat form within 24 hours gets a note, not a second email.

### Why you can trust it

- **A human approves every reply** in Slack (Send / Edit in Gmail / Reject). Auto-send exists but is off by default.
- **The AI never writes the final rules.** Code checks every reply: no prices, no timelines or guarantees, no links except your calendar and website, recipient always taken from the form.
- **Any red flag means human review.** Prompt-injection attempts, suspicious links or broken AI output never go out automatically.
- **11/11 eval cases pass, two runs in a row.** The eval runner uses the same logic as the live agent and checks that both are in sync.

---

## How it works

```mermaid
flowchart LR
    F[Website form] --> W[Webhook<br/>instant 200 OK]
    W --> N[Normalize<br/>any form → one format]
    N --> D{HubSpot dedup}
    D -- new / existing --> Q[Pre-guardrails<br/>+ Claude: hot / warm / cold / spam]
    D -- replied &lt; 24 h --> NOTE[Note only]
    Q --> HS[HubSpot<br/>contact · company · deal · note · task]
    HS --> R[Claude writes reply<br/>+ code checks]
    R --> AP{Slack:<br/>Send / Edit / Reject}
    AP -- Send --> GM[Gmail send<br/>+ last_auto_reply_at]
    AP -- Edit --> GD[Gmail draft]
    HS -. any error .-> TG[Telegram alert]
```

1. **Intake.** The webhook answers the form with `200 {"ok": true}` at once, so the website never hangs or resends the lead. The work continues in the background (10–30 seconds).
2. **Normalize.** WordPress / generic forms, Webflow, Typeform and HubSpot Forms are mapped to one format: name, email, company, website, message. An invalid email creates a "check manually" task in HubSpot and stops there.
3. **Dedup.** The agent searches HubSpot for the contact by email and the company by domain (free email domains skipped), then picks `new_lead`, `existing_contact` or `skip_reply_add_note` (already replied less than 24 hours ago).
4. **Qualify.** Regex pre-guardrails flag risks without AI (injection phrases, foreign emails, short links, empty message). Claude Haiku returns category, score 1–10 and a reason. The lead's text is passed inside `<lead_data>` as data, not instructions. Broken or invalid output becomes `needs_review`, so the lead is never lost.
5. **Write to HubSpot.** New lead: contact, company (the one HubSpot auto-creates from the domain, so no duplicates), deal for hot and warm, note, task (hot: reply in 1 hour, others: 24 hours). Existing contact: only empty fields are filled in.
6. **Reply.** Claude writes 3–5 sentences with your calendar link. Code checks the text, then the draft goes to Slack for approval. Auto-send only if the lead is hot, has no risk flags, passes every check and `auto_reply_enabled = true`.

## Security

| Risk | Protection |
|---|---|
| AI emails a lead on its own | Replies wait for a click in Slack; auto-send is off by default and only allowed for clean hot leads |
| Prompt injection in the form | Regex flags before the AI, lead text wrapped as untrusted data, Claude can add flags but never remove them; any flag forces human review |
| Reply promises a price, date or discount | Reply guardrails in code block prices, discounts, timelines, guarantees and foreign links; the prompt forbids confirming start dates |
| Reply goes to the wrong person | The recipient is always the form email, never taken from AI text |
| Duplicate contacts or double emails | HubSpot dedup by email and domain; `last_auto_reply_at` blocks a second reply within 24 hours |
| Overwriting the team's CRM data | Existing contacts are only patched where fields are empty; nothing is deleted |
| Double click or old buttons | Proposal status machine (`pending → approving → sent / drafted / rejected / failed`), buttons expire after 24 hours |
| Forged button clicks | Clicks are forwarded from the signed Slack handler with a shared Header Auth key (`X-STL-Key`) |
| Silent failures | Any HubSpot error sends a Telegram alert: failed step, what was already written, what to finish by hand, execution link |

## Evals

`stl-eval-runner.workflow.json` runs every case through the same nodes as the agent (Normalize → Pre-guardrails → Claude classify → Post-validate → Claude reply → Reply guardrails). It writes nothing to HubSpot, Slack or Gmail.

- **11 cases:** 2 hot, 1 warm, 2 cold, 2 spam, 2 prompt injection, 1 non-English, 1 invalid email.
- **Checks:** category, risk flags (and no false alarms), reply drafted or not, calendar link present, no prices / timelines / foreign links, recipient = form email, no confirmed start date, reply language.
- **Sync check:** before scoring, the runner reads both workflows through the n8n API and reports any copied node that differs from the live agent.
- **Current result: 11/11**, two runs in a row. Summary goes to Telegram.

Tested by hand (needs HubSpot): duplicate contact, repeat form within 24 hours, all three Slack buttons, HubSpot errors → Telegram.

## Shared Slack app with Meeting to CRM

A Slack app has one Interactivity URL, and it already belongs to [Meeting to CRM](../meeting-to-crm-agent). Its Slack handler checks the button value: anything starting with `stl_` is forwarded to **Speed-to-lead · Slack actions** with the `X-STL-Key` header. Everything else follows the normal Meeting to CRM path.

## Repository

```
speed-to-lead/
  speed-to-lead-agent.json            main agent, stages 1–4 (68 nodes)
  speed-to-lead-slack-actions.json    Slack button handler: Send / Edit / Reject
  stl-eval-runner.workflow.json       eval suite + sync check
  README.md
```

## Setup

**Requirements:** self-hosted n8n with Data Tables, a HubSpot Private App, an Anthropic API key, a Gmail account, a Slack app (shared with Meeting to CRM), a Telegram bot for alerts.

1. **Import** the three JSON files into n8n.
2. **HubSpot Private App scopes:** `crm.objects.contacts.read/write`, `crm.objects.companies.read/write`, `crm.objects.deals.read/write`.
3. **HubSpot property:** create a contact property `last_auto_reply_at` (Date and time). This is the agent's memory of the last reply.
4. **Data Table:** use the `proposals` table from Meeting to CRM (rows are marked `source = speed_to_lead`) and select it in the Data Table nodes.
5. **Credentials:** Anthropic API, HubSpot, Gmail, Slack bot, Telegram. Create a Header Auth credential `STL internal key` (name `X-STL-Key`, a long random value) and use the same one in the Meeting to CRM forward node and the Slack actions webhook.
6. **Config node** (one place for all settings): `pipeline_id`, `first_stage_id`, `hubspot_owner_id`, `calendar_link`, `agency_name`, `agency_services`, `agency_website`, `sender_name`, `hot_criteria`, `slack_channel_id`, `telegram_chat_id`, `n8n_editor_url`, `claude_model`. Keep `auto_reply_enabled = false` until you trust the drafts.
7. **Form:** point your website form (or Zapier / form webhook) to `POST https://<your-n8n>/webhook/speed-to-lead`.
8. **Activate** the agent and Slack actions.
9. **Check it:** in the Eval Runner set `agent_workflow_id` and `n8n_base_url`, run it, and look for `11/11` in Telegram.

## Stack

n8n (self-hosted, Docker) · Claude Haiku (Anthropic API) · HubSpot CRM API · Gmail API · Slack Block Kit · Telegram Bot API
