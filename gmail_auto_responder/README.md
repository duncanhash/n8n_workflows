# AI Workflow Automation — Gmail Auto-Responder

An automated [n8n](https://n8n.io/) workflow that uses AI to handle incoming Gmail messages and send intelligent auto-responses, alongside Telegram integration for workflow notifications/control.

## Screenshots

![Telegram workflow](screenshots/p1.png)

![Gmail auto-responder workflow](screenshots/p2.png)

## Features

- **Automated Email Monitoring:** Triggers automatically when new emails arrive in Gmail.
- **AI-Powered Responses:** Analyzes incoming email content and generates context-aware replies.
- **Telegram Integration:** Connects with Telegram for real-time updates, approvals, or notifications.

## Prerequisites

Before importing and running these workflows, make sure you have:

- An active **n8n** instance (self-hosted or n8n Cloud)
- A **Google Cloud / Gmail** account with OAuth2 credentials configured in n8n
- A **Telegram Bot** token (created via `@BotFather`) if using the Telegram workflow
- An **AI / LLM API key** (e.g., OpenAI, Gemini, or Anthropic) configured in your n8n credentials

## Setup & Usage

1. **Clone or download** this repository.
2. Open your **n8n** dashboard.
3. Click **Workflows → Import from File** and select the workflow `.json` file from this folder.
4. Configure the required credentials for:
   - Gmail Trigger / Gmail Send nodes
   - AI / LLM node
   - Telegram node
5. Adjust any prompt instructions, filters, or labels to match your inbox setup.
6. Toggle the workflow to **Active**.

## Repository Structure

```text
gmail_auto_responder/
├── README.md
└── screenshots/
    ├── p1.png
    └── p2.png
