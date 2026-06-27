AI Email Triage Agent

N8n workflow that automatically reads incoming emails, classifies them by intent using an LLM, and routes each one to the right action — Slack alert, CRM log, or support queue — with zero manual sorting.

The problem:

Inboxes mix urgent client requests, sales leads, support tickets, and spam into one undifferentiated stream. Manually triaging this costs time and causes delayed responses to the emails that matter most.

solution:

This workflow looks at a Gmail inbox, sends each new email to an AI model for classification and then draft a reply, then branches the email down one of four paths based on the result:

1. Urgent: Instant Slack alert with suggested reply
2. Sales Lead: logged to a Google Sheet (CRM)
3. Support: Routed to a dedicated Slack channel
4. Spam / Other: Safely ignored

Structure

```
Gmail Trigger
     │
     ▼
AI Classification (Claude) — returns category, priority, draft reply
     │
     ▼
   If (Urgent?) ─ true ─ Slack: urgent-emails
     │false
     ▼
   If (Sales Lead?) ─ true ─ Google Sheets: append row
     │false
     ▼
   If (Support?) ─ true ─ Slack: #support-queue
     │false
     ▼
   No Operation (spam / unclassified)
```

Skills demonstrated

API integration
Prompt engineering
Conditional logic
Error-aware design
Data logging

Tech stack:

n8n, Claude API, Gmail API, Slack API, Google Sheets API.



