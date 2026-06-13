# AI Support Triage Agent

An n8n workflow that automatically triages customer support messages using AI — classifying urgency, routing alerts, and logging tickets without any human intervention.

## Live Demo

[Watch the workflow in action](https://drive.google.com/file/d/1t3KqqenaAiLtQ0FcXTGYiPu7jUGtb4gz/view?usp=sharing)

## What It Does

1. Receives a customer support message via webhook
2. Extracts customer name, email, and message from the request
3. Sends the message to GPT-4o-mini for AI-powered classification
4. Parses the AI response to extract category, urgency, sentiment, summary, and suggested action
5. Routes **high urgency** tickets to an immediate Gmail alert
6. Routes **medium/low urgency** tickets to a Slack channel notification
7. Logs every ticket to a PostgreSQL database
8. Returns a structured JSON response back to the caller

## Workflow Architecture

![Workflow Architecture](workflow.png)

```
Webhook → Edit Fields → OpenAI (GPT-4o-mini) → Code (parse) → IF (urgency check)
                                                                    ↓           ↓
                                                              High Urgency   Low/Medium
                                                                    ↓           ↓
                                                               Gmail Alert  Slack Message
                                                                                ↓
                                                                          PostgreSQL Log
                                                                                ↓
                                                                       Respond to Webhook
```

## Real-World Use Cases

**E-commerce** — Automatically flags urgent delivery and payment failure complaints for immediate human attention while routing general queries to the standard support queue.

**Fintech and Banking** — Detects fraud-related messages and account lockout complaints, escalating them instantly to the on-call team before the customer escalates further.

**SaaS Companies** — Identifies critical API failures and outage reports from developer customers, paging the engineering team on Slack immediately.

**Healthcare Portals** — Distinguishes between appointment booking queries and urgent medical access issues, routing them to the appropriate team in real time.

**EdTech Platforms** — Catches exam access emergencies from students and escalates them immediately rather than letting them sit in a general queue.

**HR and IT Helpdesks** — Separates urgent pre-meeting laptop failures from routine requests, ensuring time-sensitive issues never get missed.

## Webhook Endpoint

```
POST /webhook/support-triage
Content-Type: application/json
```

## Example Input

```json
{
  "customer_name": "John Doe",
  "email": "john@example.com",
  "message": "My payment failed three times and I cannot access my account at all"
}
```

## Example Output

```json
{
  "status": "success",
  "ticket_id": "42",
  "category": "billing",
  "urgency": "high",
  "message": "Your request has been received and routed to our team",
  "summary": "Customer experiencing repeated payment failures and account lockout"
}
```

## AI Classification Fields

| Field | Possible Values |
|-------|----------------|
| category | billing / technical / account / general |
| urgency | high / medium / low |
| sentiment | frustrated / neutral / positive |
| summary | One sentence summary of the issue |
| suggested_action | What the support team should do |

## Tech Stack

- **n8n** — workflow orchestration and node-based automation
- **OpenAI GPT-4o-mini** — AI classification and sentiment analysis
- **PostgreSQL** — persistent ticket logging and history
- **Slack** — team notifications for medium/low urgency tickets
- **Gmail** — immediate alerts for high urgency tickets

## Database Schema

```sql
CREATE TABLE support_tickets (
  id SERIAL PRIMARY KEY,
  customer_name TEXT,
  email TEXT,
  message TEXT,
  category TEXT,
  urgency TEXT,
  sentiment TEXT,
  summary TEXT,
  suggested_action TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

## Setup Instructions

### Prerequisites
- n8n instance (local or cloud)
- OpenAI API key
- PostgreSQL database
- Slack workspace with a bot token
- Gmail account with OAuth configured in n8n

### Steps

1. Clone this repository
2. Import `task1.json` into your n8n instance via **Import Workflow**
3. Create the database table using the SQL above
4. In n8n, configure the following credentials:
   - **OpenAI** — add your OpenAI API key
   - **PostgreSQL** — add your database connection details
   - **Slack** — connect your Slack bot and invite it to your channel with `/invite @your-bot-name`
   - **Gmail** — authenticate with OAuth
5. Update the Gmail node with your alert recipient email
6. Update the Slack node with your target channel
7. Click **Publish** to activate the workflow

### Testing with Postman

```
Method: POST
URL: http://localhost:5678/webhook/support-triage
Headers: Content-Type: application/json

Body:
{
  "customer_name": "Test User",
  "email": "test@example.com",
  "message": "My payment failed three times and I cannot access my account"
}
```

## Security Note

Credentials are stored securely in n8n and are not included in the exported workflow JSON. You will need to reconnect your own credentials after importing.
