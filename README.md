# Support Triage Agent — n8n Workflow

An n8n automation that receives a customer support message via webhook, 
classifies it (category + urgency), routes it based on urgency, and 
returns a structured JSON response.

## Flow
Webhook → Normalize Input → AI Classification → Route by Urgency → 
[Slack / Email / Sheet] → Respond to Webhook

## File
`support-triage-agent-mocked.json` — importable n8n workflow. 
This version uses keyword-matching as a stand-in for a real AI call, 
so it runs end-to-end with no API keys or external accounts required.

## How to test
1. Import the JSON into n8n (Workflows → Import from File)
2. Open the Webhook node, click "Listen for test event"
3. POST a JSON body like:
\`\`\`json
{"customer_name":"Riya Shah","email":"riya@example.com","message":"My payment failed and I was charged twice, urgent please fix"}
\`\`\`
4. Watch the execution trace across the canvas
