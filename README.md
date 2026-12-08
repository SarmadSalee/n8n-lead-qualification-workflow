# AI Lead Qualification (n8n)

An n8n workflow that receives new leads by webhook, scores them with AI, saves them to your CRM, and alerts the sales team about hot leads.

## How it works

```
Lead Webhook
  → Normalize Lead Data
  → AI Score Lead (OpenAI)
  → Parse Qualification
  → Is Hot Lead?
      ├─ Yes → Save Hot Lead to CRM → Alert Sales Team (Slack)
      └─ No  → Save Lead to CRM → Send Auto-Reply → Draft Follow-Up Email (AI) → Send Follow-Up Email
```

1. **Lead Webhook** — accepts `POST /webhook/lead-intake` with name, email, phone, company, message, source, budget
2. **Normalize Lead Data** — validates the payload (email or phone required) and standardises fields
3. **AI Score Lead** — sends the lead to OpenAI (`gpt-4o-mini`) and returns a 0–100 score plus `hot` / `warm` / `cold` classification
4. **Is Hot Lead?** — branches on classification
5. **Hot leads** — created in HubSpot, then a rich Slack alert is posted to the sales channel
6. **Other leads** — created in HubSpot, an auto-reply goes out, and an AI-drafted follow-up email is sent

## Import

1. Open n8n → **Workflows → Import from File**
2. Select `workflow.json`
3. Set environment variables (below)
4. Activate the workflow
5. Point your form / CRM at the webhook URL:
   - Test: `http://localhost:5678/webhook-test/lead-intake`
   - Prod: `http://localhost:5678/webhook/lead-intake`

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | OpenAI API key for lead scoring and email drafting |
| `HUBSPOT_API_KEY` | Yes | HubSpot private app token (CRM write access) |
| `SLACK_BOT_TOKEN` | Yes | Slack bot token with `chat:write` scope |
| `SLACK_SALES_CHANNEL` | No | Slack channel ID (default `#sales-leads`) |
| `FROM_EMAIL` | No | From address for auto-replies (default `leads@yourcompany.com`) |

## Example payload

```json
{
  "name": "Ali Khan",
  "email": "ali@example.com",
  "phone": "+92 300 1234567",
  "company": "Acme Corp",
  "message": "We need a booking system for our clinic",
  "source": "website-contact-form",
  "budget": "5000"
}
```

## Tech stack

- n8n (workflow engine)
- OpenAI Chat Completions API
- HubSpot CRM Contacts API
- Slack Web API
- Resend (email delivery)

## License

MIT
