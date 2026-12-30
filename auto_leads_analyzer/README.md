# CRM Leads Analyzer

![leads_analyzer.json](screenshot/CRM.png)

An automated [n8n](https://n8n.io/) workflow that captures incoming CRM leads, analyzes and scores them, and routes actionable insights directly to your team—eliminating manual lead qualification.

## Features

- **Automated Lead Ingestion:** Triggers whenever a new lead is added or updated in your CRM (e.g., HubSpot, Pipedrive, Salesforce, or Google Sheets).
- **Lead Analysis & Scoring:** Evaluates lead details (company size, intent, source, message content) to determine priority and fit.
- **Structured Output:** Categorizes leads (e.g., Hot / Warm / Cold) and generates concise summaries or recommended next steps.
- **Real-Time Notifications:** Sends formatted alerts to Slack, Email, or back to the CRM so sales reps can follow up immediately.
- **Error Handling & Logging:** Tracks processed leads to prevent duplicates and surface failed runs.

## How It Works

1. **Trigger:** Captures a new lead event from your CRM or webhook.
2. **Data Normalization:** Cleans and standardizes fields (email, company, role, notes).
3. **Analysis / Enrichment:** Runs scoring logic or an LLM prompt to assess lead quality and extract key signals.
4. **Routing:** Branches based on the lead score or category.
5. **Action:** Updates the CRM record and notifies the appropriate owner/channel.

## Prerequisites

- A running [n8n](https://n8n.io/) instance (Cloud or self-hosted).
- API credentials for your **CRM** (e.g., HubSpot, Salesforce, Airtable, etc.).
- API credentials for any **AI/Enrichment node** (if used, e.g., OpenAI, Gemini).
- Credentials for your **notification channel** (e.g., Slack, Gmail, SMTP).

## Installation & Setup

1. **Download the workflow:** Save `leads_analyzer.json` from this folder.
2. **Import into n8n:**
   - Open your n8n dashboard.
   - Click **Add workflow** → **⋯** (top-right menu) → **Import from File**.
   - Select `leads_analyzer.json`.
3. **Configure Credentials:** Open each highlighted node and connect your CRM, AI, and notification accounts.
4. **Update Parameters:**
   - Adjust the lead-scoring criteria or prompt inside the analyzer node.
   - Set your target Slack channel / email address / CRM pipeline stage.
5. **Test & Activate:** Run the workflow with a sample lead, verify the output, and toggle **Active** in the top-right corner.

## Configuration

| Variable / Field | Description | Example |
| :--- | :--- | :--- |
| `CRM Source` | Where leads originate | HubSpot / Webhook |
| `Score Threshold` | Minimum score for high-priority alerts | `75 / 100` |
| `Notification Channel` | Destination for analyzed lead alerts | `#sales-leads` |

## Example Output

```json
{
  "lead_name": "Jane Doe",
  "company": "Acme Corp",
  "score": 88,
  "priority": "Hot",
  "summary": "Enterprise inquiry with immediate timeline and budget confirmed.",
  "next_step": "Schedule discovery call within 24 hours."
}
