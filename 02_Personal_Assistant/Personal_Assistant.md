# NEXUS AI – Personal Assistant

An AI-powered personal assistant built with **n8n**, **Google Gemini**, and Google Workspace integrations. NEXUS AI accepts natural-language requests through a webhook, identifies the user's intent, selects an appropriate connected tool, and returns a response.

The workflow brings everyday productivity tasks—searching for information, managing calendar events and emails, organizing tasks and notes, and tracking expenses—into one assistant workflow.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Workflow Architecture](#workflow-architecture)
- [How It Works](#how-it-works)
- [Webhook Input](#webhook-input)
- [Integrations and Tools](#integrations-and-tools)
- [Setup Guide](#setup-guide)
- [Testing the Workflow](#testing-the-workflow)
- [Example Requests](#example-requests)
- [Security and Privacy](#security-and-privacy)
- [Limitations and Future Improvements](#limitations-and-future-improvements)

---

## Overview

NEXUS AI is designed to act as a reliable, action-oriented personal assistant. Instead of using separate applications and workflows for routine tasks, a user can send a message to one webhook endpoint.

The n8n AI Agent interprets the message and can use connected tools to perform the relevant operation. The workflow uses Google Gemini as its language model and Simple Memory to retain a limited amount of conversation context for each session.

**Example:** A user can ask, “Create a meeting tomorrow at 3 PM,” “Summarize my recent emails,” or “Add ₹500 for travel to my expenses.” The agent selects the relevant connected tool, subject to the configured integrations and permissions.

## Key Features

### 1. AI-powered request handling
- Understands natural-language instructions.
- Routes requests to the relevant connected tool.
- Uses Google Gemini through the n8n AI Agent.
- Returns the agent's response through the webhook response node.

### 2. Information lookup
- Uses Google Search through SerpApi for current or external information.
- Search configuration specifies India (`gl: in`) as the geographic setting.

### 3. Calendar management
- Create Google Calendar events.
- Retrieve one event.
- Retrieve multiple events, such as a day's or week's schedule.

### 4. Gmail management
- Retrieve a single email by message ID.
- Retrieve multiple emails.
- Send a new email or reply using the configured Gmail integration.
- Summarize email content through the AI Agent.

### 5. Task management
- Create Google Tasks.
- Retrieve one task or multiple tasks.
- Delete tasks when explicitly requested or when the configured instructions determine that deletion is appropriate.

### 6. Notes management
- Create a Google Docs notes document.
- Read existing notes.
- Append information to an existing document.

### 7. Expense tracking
- Add expense records to Google Sheets.
- Retrieve expense records.
- Use the Calculator tool for arithmetic, totals, and summaries.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and tool orchestration |
| Google Gemini | Language model used by the AI Agent |
| n8n AI Agent | Understands requests and selects tools |
| Simple Memory | Maintains session-based conversation context |
| SerpApi / Google Search | External information lookup |
| Google Calendar | Calendar event operations |
| Gmail | Email retrieval and sending |
| Google Tasks | To-do and task operations |
| Google Docs | Notes creation, reading, and updates |
| Google Sheets | Expense storage and retrieval |
| Calculator tool | Arithmetic and expense calculations |
| Webhook | Receives requests from a frontend or API client |

## Workflow Architecture

```text
User / Frontend
      |
      v
n8n Webhook (POST)
      |
      v
Wait Node
      |
      v
AI Agent <----- Google Gemini Chat Model
      |   <----- Simple Memory (session-based)
      |
      +-------- Google Search (SerpApi)
      +-------- Google Calendar tools
      +-------- Gmail tools
      +-------- Google Tasks tools
      +-------- Google Docs tools
      +-------- Google Sheets expense tools
      +-------- Calculator
      |
      v
Respond to Webhook
      |
      v
Response to User / Frontend
```

The connected integrations are exposed to the AI Agent as tools. The agent's instructions emphasize selecting the appropriate tool, asking for missing required information, avoiding fabricated actions, and handling destructive actions cautiously.

## How It Works

1. **Receive request:** The Webhook receives an HTTP `POST` request containing a message and a session ID.
2. **Wait:** The request passes through the configured Wait node.
3. **Understand intent:** The AI Agent reads the message and determines what the user wants.
4. **Use the appropriate tool:** The agent can call the connected search, calendar, Gmail, task, notes, expense, or calculator tool.
5. **Maintain context:** Simple Memory uses the supplied session ID as its custom session key. Its configured context window length is 15.
6. **Return response:** The workflow passes the AI Agent's result to the Respond to Webhook node.

## Webhook Input

The workflow is configured to receive a `POST` request. The agent reads the user's message from `body.message`, while `body.sessionId` is used as the memory session key.

### Example JSON body

```json
{
  "message": "What meetings do I have today?",
  "sessionId": "demo-session-001"
}
```

Use the **Webhook Test URL** while testing in n8n and the **Production URL** after activating the workflow. Copy the URL from your own n8n instance; do not publish a private webhook URL in this repository.

### Example request using Python

```python
import requests

webhook_url = "YOUR_N8N_WEBHOOK_URL"

payload = {
    "message": "What meetings do I have today?",
    "sessionId": "demo-session-001"
}

response = requests.post(webhook_url, json=payload, timeout=60)

print("Status:", response.status_code)
print("Response:", response.text)
```

Replace `YOUR_N8N_WEBHOOK_URL` with the webhook URL from your own n8n workflow.

## Integrations and Tools

| Area | Connected operations |
|---|---|
| Search | Google Search through SerpApi |
| Calendar | Create an event, get one event, get multiple events |
| Gmail | Get one message, get multiple messages, send/reply |
| Tasks | Create, get one, get multiple, delete |
| Notes | Create a Google Docs file, read notes, append/update notes |
| Expenses | Add an expense to Google Sheets, retrieve expenses |
| Calculations | Calculator for arithmetic and summaries |

### Expense sheet

The workflow uses a Google Sheets document for expense tracking. The configured expense fields include:

- ID
- Date
- Expense_Category
- Expenses
- Remarks

Make sure the destination spreadsheet and its column names match the configuration in your imported workflow.

## Setup Guide

### Prerequisites

- An n8n instance (cloud or self-hosted).
- A Google Gemini API credential.
- A SerpApi account and API credential.
- Google account access and OAuth credentials for the Google services used by the workflow.
- A Google Sheet for expense records.
- Appropriate access permissions for Calendar, Gmail, Google Tasks, Google Docs, and Google Sheets.

### Import and configure

1. Export or download the workflow JSON from this repository.
2. In n8n, choose **Import from File** and select the workflow JSON.
3. Open the Google Gemini Chat Model node and connect your own Gemini API credential.
4. Open the SerpApi search node and connect your own SerpApi credential.
5. Reconnect the Google Calendar, Gmail, Google Tasks, Google Docs, and Google Sheets nodes using your own Google account credentials.
6. Select your own calendar, task list, documents, and expense spreadsheet where required.
7. Confirm that the expense spreadsheet contains the expected columns.
8. Review the Webhook and Respond to Webhook nodes.
9. Test each integration individually, then test the full workflow using the webhook.
10. Activate the workflow and use its Production URL when it is ready.

**Important:** Imported n8n credential references are specific to the original n8n environment. They do not transfer usable credentials to another account. Reconnect every credential and verify each resource selection after importing.

## Testing the Workflow

Try the following requests one at a time after configuring the relevant credentials:

| Feature | Example request |
|---|---|
| Search | `Search for the latest developments in generative AI.` |
| Calendar | `What meetings do I have today?` |
| Create event | `Create a calendar event for a project review tomorrow at 3 PM.` |
| Gmail | `Summarize my recent emails.` |
| Send email | `Send an email to the address I provide with the subject Project Update.` |
| Tasks | `Create a task to review my project documentation.` |
| Notes | `Create a note titled Project Ideas.` |
| Expenses | `Add an expense of 500 for travel with the remark cab fare.` |
| Expense summary | `Calculate the total of my recorded expenses.` |

Use real dates, recipient addresses, event details, and other required values when testing. The agent may ask for missing information before using a tool.

## Security and Privacy

- Never commit API keys, OAuth tokens, passwords, or credential files.
- Do not publish private webhook URLs, account identifiers, document IDs, calendar IDs, or task-list IDs.
- Use your own credentials and resources when importing the workflow.
- Restrict access to the webhook and protect any frontend that calls it.
- Avoid using real personal emails, calendar details, or financial records in public demonstrations.
- Review Google OAuth scopes and grant only the permissions required by the workflow.
- Keep workflow exports sanitized before uploading them to GitHub.

## Limitations and Future Improvements

The current workflow provides the integrations listed above, subject to valid credentials, permissions, and resource configuration. Its behavior depends on the connected services and the instructions configured in the AI Agent.

Possible future improvements include:

- Add a dedicated frontend dashboard for chat and activity history.
- Add authentication and user-specific session management.
- Add structured error handling, retries, and clearer failure messages.
- Add confirmation steps for sensitive actions such as sending emails or deleting tasks.
- Add reporting dashboards for expense trends.
- Add automated tests and execution logging.
- Add deployment documentation and a short demo video.

These are suggested enhancements and should not be considered implemented features unless they are added to the workflow.

---

## Project Status

**Project:** NEXUS AI – Personal Assistant  
**Category:** AI Assistant / Workflow Automation  
**Automation Platform:** n8n  
**AI Model:** Google Gemini  
**Interface:** Webhook API (can be connected to a frontend)

---

Built as an automation portfolio project to demonstrate practical AI-agent orchestration and integrations with everyday productivity tools.
