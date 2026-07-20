# AI Lead Qualification Bot

**Status:** ✅ Built

Scores inbound website/form leads with Claude on budget fit, buying intent, and ICP fit, then automatically routes them: hot leads go to a "Hot Leads" sheet + instant Gmail alert to sales, everyone else lands in a "Nurture Leads" sheet.

## How it works

`Webhook → Normalize Lead Data → Qualify Lead (Claude) → Is Hot Lead? → Save + Notify`

1. **Website Lead Webhook** — receives a `POST` with the lead's form data (name, email, company, budget, message).
2. **Normalize Lead Data** — pulls the fields out of the payload safely (works whether data arrives nested under `body` or flat).
3. **Qualify Lead** — an AI Agent (Claude Sonnet, via the Anthropic Chat Model) scores the lead 0-100 and returns structured JSON: `score`, `budgetFit`, `intentFit`, `reasoning`.
4. **Is Hot Lead?** — routes on `score >= 70`.
   - **True →** append/update a row in the **Hot Leads** Google Sheet tab, then send a Gmail alert to your sales inbox.
   - **False →** append/update a row in the **Nurture Leads** Google Sheet tab.

## Setup

1. Import `workflow.json` into your n8n instance.
2. **Credentials** — attach your own:
   - Anthropic API credential on the **Anthropic Model** node
   - Google Sheets OAuth2 credential on **Save Hot Lead** and **Save Nurture Lead**
   - Gmail OAuth2 credential on **Notify Sales Team**
3. **Google Sheet** — create a spreadsheet with two tabs, `Hot Leads` and `Nurture Leads`, each with header row: `Name | Email | Company | Budget | Message | Score | Budget Fit | Intent Fit | Reasoning | Submitted At`. Copy the spreadsheet ID (from its URL) into the `documentId` field on both Google Sheets nodes (replace `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID`).
4. **Sales email** — set the real recipient address on the **Notify Sales Team** node (replace `REPLACE_WITH_SALES_TEAM_EMAIL`).
5. **Webhook URL** — activate the workflow, copy the production webhook URL, and point your website's contact/lead form to `POST` there with JSON fields `name`, `email`, `company`, `budget`, `message`.
6. (Optional) Tune the hot-lead threshold by editing the `70` in the **Is Hot Lead?** node.

## Files
- `workflow.json` — importable n8n workflow
