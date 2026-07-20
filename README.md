# Matrytech n8n Workflows

Free, production-ready n8n automation workflows — 
lead qualification, inbox triage, meeting summaries, and more.

## ⭐ Workflows

| # | Workflow | Description | Status |
|---|----------|-------------|--------|
| 01 | [AI Lead Qualification Bot](01-lead-qualification-bot) | Score inbound leads on budget/intent/fit, route to CRM/Sheet | ✅ Built |
| 02 | [Gmail AI Auto-Reply / Inbox Triage](02-gmail-ai-autoreply) | Categorize incoming emails + draft AI reply | 🚧 Coming soon |
| 03 | [Meeting Summary & Action Items](03-meeting-summary-action-items) | Zoom/Meet transcript → AI summary + action items in Slack/Notion | 🚧 Coming soon |
| 04 | [LinkedIn Lead Scraper → Google Sheets](04-linkedin-lead-scraper) | Pull + enrich LinkedIn profile data into Sheets | 🚧 Coming soon |
| 05 | [Website Contact Form → Slack + CRM](05-website-contact-form-to-slack-crm) | Instant Slack notification + auto-log to CRM | 🚧 Coming soon |
| 06 | [Resume Parser & Ranking](06-resume-parser-ranking) | AI extracts + scores resumes against job criteria | 🚧 Coming soon |
| 07 | [Invoice Generator & Reminder](07-invoice-generator-reminder) | Generate invoices + auto-remind on due dates | 🚧 Coming soon |
| 08 | [Apollo → Google Sheets → Outreach Sequence](08-apollo-outreach-sequence) | Enrich leads + queue into outreach sequence | 🚧 Coming soon |
| 09 | [AI Customer Support Ticket Triage](09-support-ticket-triage) | Categorize + auto-suggest responses (Slack/Zendesk) | 🚧 Coming soon |
| 10 | [Social Media Content Repurposer](10-social-content-repurposer) | Turn blog/video content into LinkedIn + Twitter posts | 🚧 Coming soon |

## ⚡ How to Use
1. Import workflow.json into your n8n instance
2. Add your credentials
3. Activate

> ⚠️ **Security note:** These `workflow.json` files are templates — credentials are referenced by name only (never by key/secret), and any account-specific values (spreadsheet IDs, email addresses, etc.) are left as `REPLACE_WITH_...` placeholders. Never commit real API keys, credential IDs, or sheet/document IDs to this repo.

## 🛠 Built With
n8n, OpenAI/Claude API, [other tools per workflow]

## ❤️ Maintained by Matrytech
We build production AI apps and automation for startups.
📅 Book a free consultation: https://calendly.com/matrytech-info/30min
🌐 Website: matrytech.com
💼 LinkedIn: https://www.linkedin.com/company/87437068/
✉️ Email: info@matrytech.com
