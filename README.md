# AI Automation Portfolio | n8n & Gemini

**Building practical, zero-friction automation for local businesses and agencies.**

This repository contains production-ready AI automation workflows built in **n8n**. My focus is on solving real business problems—like manual debt tracking, lead routing, and email triage—using a mix of AI (Google Gemini) and exact logic (JavaScript/Regex).



## Featured Projects

### 1. Shop Debt Tracker (Kenya MVP)
* **The Problem:** Local shopkeepers waste hours manually tracking customer debts (deni) in paper notebooks. When payments come via M-Pesa, they have to manually cross-reference the payment against the debt.
* **The Solution:** A dual-input Telegram bot. The shopkeeper can either type a message ("Akinyi 250") or send a voice note. The workflow extracts the name and amount, checks a Google Sheet to see if the customer exists, calculates the new debt balance (or subtracts payments), and updates the sheet automatically.
* **Tech Stack:** n8n, Telegram API, Google Gemini (Audio & Text), Google Sheets API, JavaScript.

<table>
  <tr>
    <td width="50%">
      <strong>n8n Canvas (The Logic)</strong><br>
      <img src="shop_automation/screenshot/p1.png" alt="Shop Tracker Workflow">
    </td>
    <td width="50%">
      <strong>The Result (Google Sheets)</strong><br>
      <img src="shop_automation/screenshot/sheets.png" alt="Shop Tracker Result">
    </td>
  </tr>
</table>

---

### 2. AI Leads Analyzer
* **The Problem:** Sales teams waste time manually reading through messy web forms to figure out which leads are actually high-value.
* **The Solution:** An automated pipeline that captures form submissions, uses Gemini to extract customer intent, budget, and urgency, logs the clean data to Google Sheets, and instantly alerts the sales team on Telegram if the lead is "High Priority."
* **Tech Stack:** n8n, Webhooks, Google Gemini, Google Sheets, Telegram.

<table>
  <tr>
    <td width="50%">
      <strong>n8n Canvas</strong><br>
      <img src="auto_leads_analyzer/screenshot/CRM.png" alt="Leads Analyzer Workflow">
    </td>
    <td width="50%">
      <strong>Telegram Alert</strong><br>
      <img src="auto_leads_analyzer/screenshot/tele.jpeg" alt="Leads Analyzer Result">
    </td>
  </tr>
</table>

---

### 3. Gmail Auto-Responder Agent
* **The Problem:** Answering repetitive customer emails takes up hours of the day.
* **The Solution:** An AI Agent that monitors a Gmail inbox. When a new email arrives, it reads the context, drafts a personalized reply, and saves it as a draft in Gmail (Human-in-the-Loop). It then sends a Telegram notification to the user: "Draft ready for review."
* **Tech Stack:** n8n, Gmail API, Google Gemini (AI Agent), Telegram.

<table>
  <tr>
    <td width="50%">
      <strong>n8n Canvas</strong><br>
      <img src="gmail_auto_responder/screenshots/p1.png" alt="Gmail Agent Workflow">
    </td>
 


##  Technical Stack Used
* **Orchestration:** n8n (Self-hosted)
* **AI Models:** Google Gemini (Chat, Vision/Audio)
* **Integrations:** Telegram Bot API, Gmail, Google Sheets, Webhooks
* **Custom Logic:** JavaScript (Node.js), Regular Expressions (Regex) for M-Pesa SMS parsing.

---

##  How to Use These Workflows

1. Navigate to the `/workflows` folder in this repository.
2. Download the `.json` file for the workflow you want to use.
3. In your n8n instance, go to **Workflows** -> **Add Workflow** -> **Import from File**.
4. **Important:** Once imported, the workflow will show missing credentials. You will need to connect your own Telegram Bot Token, Google Gemini API Key, and Google Sheets OAuth credentials.
5. Open the nodes to ensure the Google Sheet IDs match your own spreadsheets.

---

## Contact & Consulting

I build custom automation systems that save businesses time and money. If you need a specific workflow built, or want to integrate AI into your current operations, feel free to reach out:

* **Email:** gitauduncan333@gmail.com
* **Upwork:** https://www.upwork.com/freelancers/~01c095159d0ef69730?mp_source=share
* **fiver**:** https://www.fiverr.com/users/danteozio
* **LinkedIn:** www.linkedin.com/in/duncangitau
