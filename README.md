# AI Lead Qualification + CRM Automation

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Airtable](https://img.shields.io/badge/Airtable-18BFFF?style=for-the-badge&logo=airtable&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

An automated lead intake system that scores inbound leads with AI, logs every one to a CRM, and alerts differently depending on whether the lead is actually worth pursuing.

## Problem it solves

Inbound leads from a contact form are noisy — vague inquiries, spam, and genuine opportunities all land in the same inbox, and busy founders/consultants either check every one manually or risk missing the good ones in the pile. This system pre-screens every lead automatically, logs all of them for a record, and only interrupts a human for the ones actually worth their time.

## Architecture

```
Web form submission
  → AI scores the lead 1-10 and returns structured JSON (score, qualified, reason)
  → Code node parses the AI response and re-attaches the lead's contact details
  → Every lead is logged to Airtable (qualified or not — nothing is discarded)
  → IF node branches on the "qualified" flag:
        true  → urgent Telegram alert
        false → low-key Telegram notice
```

## Tech stack

- **n8n** — workflow orchestration, including the built-in Form Trigger node
- **Google Gemini API** (gemini-2.5-flash) — lead scoring and qualification, returning structured JSON
- **Airtable API** — CRM-style record storage (Personal Access Token auth)
- **Telegram Bot API** — differentiated alerting (urgent vs. informational)
- **JavaScript (n8n Code nodes)** — parsing AI output and re-attaching source data

## Features

### AI-based lead scoring
Every submission is scored 1-10 by the model based on how specific and clear the request is and whether there's a budget signal. The model returns strict JSON (`{"score": 7, "qualified": true, "reason": "..."}`) so the result can be acted on programmatically, not just read.

### Full CRM logging
Every lead — qualified or not — is written to an Airtable base with name, email, company, stated need, score, qualified flag, and the AI's reasoning. Nothing is silently dropped, so there's always a complete record to review later.

### Differentiated alerting
Qualified leads (score 6+) trigger an immediate, urgent Telegram message. Unqualified leads still generate a message, just a calmer, lower-priority one — the goal is visibility without constant interruption.

## Setup

You'll need:
1. An n8n instance with the Form Trigger node enabled
2. A Google Gemini API key ([ai.google.dev](https://ai.google.dev))
3. An Airtable base with a `Leads` table (columns: Name, Email, Company, Need, Score, Qualified, Reason) and a Personal Access Token ([airtable.com/create/tokens](https://airtable.com/create/tokens))
4. A Telegram bot token (via [@BotFather](https://t.me/BotFather))

Import the workflow JSON, connect your own credentials in each node, publish the workflow, and share the form's public URL wherever leads should come from.

## Challenges & debugging

Two real bugs surfaced during development:

- **AI wrapping JSON in markdown fences:** despite an explicit "respond with ONLY valid JSON" instruction, the model consistently wrapped its output in a ` ```json ` code fence. Fixed by stripping fence markers with a regex before calling `JSON.parse()` — a defensive habit worth keeping any time a model's output needs to be parsed as data rather than read as text.
- **Silent wrong-data-source bug:** after inserting the Airtable node into the chain, both the IF node's condition and the downstream Telegram message used `{{ $json.qualified }}` / `{{ $json.name }}` — which, at that point in the workflow, was reading Airtable's API response rather than the original parsed data. Airtable nests fields under a `fields` key, capitalizes them differently, and even omits checkbox fields entirely when they're false — so every reference silently resolved to nothing. It surfaced as two seemingly different symptoms (wrong IF branch, then blank message text) before it was clear they shared one root cause. Fixed by referencing the original Code node directly (`$('Parse AI Response').item.json...`) instead of relying on whatever the immediately preceding node happened to output — the safer default whenever a node in the chain has an unpredictable or nested response shape.

## Possible next steps

- Swap Airtable for a full CRM (HubSpot, Pipedrive) for real sales-team use
- Auto-draft a reply email to qualified leads instead of just alerting internally
- Improve scoring with more signals (company domain lookup, past interaction history)

## Running cost

Telegram Bot API: free. Airtable: free tier covers this volume easily. Gemini 2.5 Flash: free at this usage level. n8n: free if self-hosted, or from $24/month on n8n Cloud after the trial period.

## Author

**Khoshaba Odeesho** — [github.com/Assyrian91](https://github.com/Assyrian91)
