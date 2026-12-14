# AI-Powered Lead Management & Follow-Up System

## 1. Project Overview — What the Project Does

The AI-Powered Lead Management & Follow-Up System is an automated lead-intake and initial follow-up workflow built with n8n, Google Gemini, Google Sheets, Telegram, and Gmail.

When a potential customer submits an enquiry through a form or another connected application, the workflow receives the lead details through an n8n Webhook. Google Gemini analyzes the information and produces a lead score, priority, intent assessment, budget assessment, timeline, recommended action, and a short summary.

The workflow then stores the lead and its AI-generated assessment in Google Sheets, sends a notification to the configured Telegram chat, and generates a personalized B2B email. Gmail sends that email to the address supplied with the lead.

**Current implemented scope:** lead capture, AI qualification, Google Sheets storage, Telegram notification, and one automatically generated initial email. Scheduled multi-step follow-ups, reply detection, and automatic cancellation of future follow-ups are not present in the supplied workflow export.

## 2. Business Problem — What It Solves

Businesses that receive enquiries through websites or online forms often need to perform several repetitive tasks:

- Review each enquiry and understand what the customer needs.
- Judge whether the lead appears ready to buy and how urgent it is.
- Record customer information in a spreadsheet or CRM.
- Inform the sales team that a new enquiry has arrived.
- Prepare a relevant, professional response for the customer.

When these activities are handled manually, responses can be delayed, information can be entered inconsistently, and sales teams may find it difficult to identify which enquiries need attention first.

This project automates the initial handling process. It organizes incoming lead information, provides an AI-generated assessment to support prioritization, alerts the sales channel, and prepares and sends an initial personalized email.

It is designed to support a sales team, not to replace human judgment. Staff should review AI assessments and decide how to handle important leads.

## 3. Technologies Used

| Technology | Role in the project |
|---|---|
| **n8n** | Connects the services and orchestrates the complete workflow. |
| **Webhook (HTTP POST)** | Receives lead information as JSON from a form or external application. |
| **Google Gemini** | Analyzes lead details and generates a personalized email. |
| **Basic LLM Chain** | Runs the lead-qualification and email-generation prompts. |
| **Structured Output Parser** | Validates the expected JSON structure from the AI chains. |
| **Google Sheets** | Stores lead details, qualification results, and initial tracking statuses. |
| **Telegram Bot API** | Sends the configured sales chat an instant lead notification. |
| **Gmail** | Sends the generated personalized email to the lead. |
| **JSON** | Carries structured lead data into the webhook and between workflow steps. |

## 4. How the Workflow Works

### Step 1 — Capture the lead

The n8n Webhook listens for a `POST` request at the configured `lead-capture` path. The incoming JSON contains:

- Name
- Email
- Phone number
- Company
- Service requested
- Budget
- Requirement

### Step 2 — Prepare the data

The **Edit Fields** node maps the incoming request into consistent field names so later nodes can use the lead information.

### Step 3 — Qualify the lead with AI

The first **Basic LLM Chain** sends the customer and enquiry details to the Google Gemini Chat Model.

Gemini evaluates the lead using:

1. Budget suitability
2. Clarity of the requirement
3. Buying intent
4. Project urgency

It returns structured fields:

| Field | Meaning |
|---|---|
| `lead_score` | Score from 0 to 100 |
| `priority` | High, Medium, or Low |
| `customer_intent` | Assessment of buying intent |
| `budget_assessment` | Assessment of the stated budget |
| `timeline` | Project timeline assessment |
| `recommended_action` | Suggested next action |
| `ai_summary` | Short lead summary |

The configured priority bands are **High: 70–100**, **Medium: 40–69**, and **Low: 0–39**. The Structured Output Parser checks the expected response structure.

### Step 4 — Save the lead in Google Sheets

The **Append row in sheet** node adds the lead details and AI assessment to the configured spreadsheet.

The mapped fields include the contact and enquiry details, lead score, priority, intent, budget assessment, timeline, recommended action, AI summary, lead status, follow-up status, and creation timestamp.

The current workflow initializes `Lead_Status` as `New` and `Followup_Status` as `Pending`.

### Step 5 — Notify the sales team through Telegram

The **Send a text message** node sends a Telegram notification to the configured chat. The message includes the lead's contact details and key AI qualification results so the sales team can see the new enquiry without first opening the spreadsheet.

### Step 6 — Generate a personalized email

The second **Basic LLM Chain** uses Google Gemini to generate an email based on the customer's name, company, requested service, budget, requirement, and assessed timeline.

The prompt requests a professional and friendly B2B tone, a personalized subject, an email body of approximately 100–150 words, and a clear call to action. It also instructs the model not to invent prices, commitments, or delivery guarantees.

A second Structured Output Parser expects two fields: `subject` and `email_body`.

### Step 7 — Prepare and send the email

The **Prepare Personalized Email** node maps the customer's email address, generated subject, and generated body into clear fields.

The **Send Personalized Email** Gmail node sends the email to the submitted customer address.

**Sending behavior:** The supplied workflow is configured to send the generated email automatically when execution reaches the Gmail node. Test this with an email address you control before using real customer addresses. A human approval step is recommended before production use.

## 5. Expected Business Results

The workflow is intended to improve the speed and consistency of initial lead handling.

| Business area | Expected benefit |
|---|---|
| Enquiry handling | New enquiries enter a consistent automated process. |
| Lead prioritization | AI-generated scores and priority labels help staff identify leads that may need earlier attention. |
| Record keeping | Lead information and qualification results are collected in one Google Sheet. |
| Team awareness | Telegram alerts make new enquiries visible to the configured sales team. |
| Initial customer response | A personalized email can be generated and sent without manually drafting every first response. |
| Process consistency | Each enquiry follows the same configured sequence of steps. |
| Manual administration | Repetitive copying, basic classification, notification, and initial email drafting are reduced. |

These are expected operational benefits, not measured results. Actual time savings, conversion improvements, response-time changes, and revenue impact have not been established by the workflow export. They should be measured during a pilot using real operational data.

## 6. Screenshots

Add genuine screenshots from your own n8n workflow and test executions to the repository. Suggested screenshots:

| Suggested filename | What to capture |
|---|---|
| `01-workflow-overview.png` | The complete n8n workflow showing all connected nodes. |
| `02-webhook-input.png` | A successful webhook test with sample lead input. Hide personal information. |
| `03-ai-lead-qualification.png` | Gemini output showing the score, priority, and assessment fields. |
| `04-google-sheets-crm.png` | The new spreadsheet row with sample or anonymized data. |
| `05-telegram-notification.png` | The resulting Telegram notification. Hide private chat details. |
| `06-personalized-email.png` | The generated email subject and body, or a test email received in your own inbox. |
| `07-successful-execution.png` | The n8n execution view showing successful completion of the workflow. |

Use test data or anonymize names, email addresses, phone numbers, chat IDs, and other private information before publishing screenshots.

### Suggested screenshots folder

```text
screenshots/
├── 01-workflow-overview.png
├── 02-webhook-input.png
├── 03-ai-lead-qualification.png
├── 04-google-sheets-crm.png
├── 05-telegram-notification.png
├── 06-personalized-email.png
└── 07-successful-execution.png
```

The filenames above are recommendations; add the screenshots after capturing them. No screenshots are embedded in this document yet.

## 7. Demo Instructions

### Before the demo

1. Import the workflow JSON into your n8n instance.
2. Connect your own Google Gemini, Google Sheets, Telegram, and Gmail credentials.
3. Select your own spreadsheet and confirm its column headers match the node mappings exactly.
4. Configure your Telegram bot and destination chat.
5. Confirm the Gmail node uses your own credential.
6. Use a test email address that you control.
7. Check that no API keys, OAuth tokens, bot tokens, private chat IDs, or customer information are exposed in the demo.

### Run a test

1. Open the Webhook node in n8n.
2. Choose **Listen for test event** or the equivalent test-listening action.
3. Submit a sample `POST` request to the Webhook Test URL.
4. Inspect the execution and confirm that the Edit Fields node maps the input correctly.
5. Open the first Gemini chain's output and inspect the lead score and assessment.
6. Check that Google Sheets contains the new test row.
7. Check that Telegram receives the notification.
8. Inspect the generated email subject and body.
9. Confirm that Gmail sends the message to your own test inbox.
10. Review the execution for errors and verify the data at each stage.

### Example test payload

```json
{
  "name": "Rahul Sharma",
  "email": "your-test-email@example.com",
  "phone": "+91 98765 43210",
  "company": "ABC Technologies",
  "service": "AI Chatbot Development",
  "budget": 50000,
  "requirement": "We need an AI chatbot to handle common customer support questions."
}
```

Replace `your-test-email@example.com` with an inbox you control before running the test.

### Test URL and Production URL

- **Test URL:** Use it while the workflow is listening for a test event. In n8n, the test listener may need to be started again for another test request.
- **Production URL:** Use it after activating the workflow. Keep the production URL private and do not publish it in a public README or demo video.

### Demo video outline

A short portfolio demo can follow this order:

1. Introduce the business problem and the purpose of the project.
2. Show the complete n8n workflow.
3. Submit one sample lead through the webhook.
4. Show the Gemini lead qualification result.
5. Show the new row in Google Sheets.
6. Show the Telegram notification.
7. Show the personalized email received in the test inbox.
8. End with the business benefits and a note about planned enhancements.

Keep the demo focused on one complete successful test. Use sample data and avoid showing credentials or private account information.

## 8. Setup and Production Notes

- Ensure the Google Sheets column headers match the mappings exactly. The supplied workflow export contains references to `Email ` and `\tAI_Summary` with whitespace characters; clean the actual headers and refresh the Google Sheets node mappings if necessary.
- Confirm that the Telegram message expressions reference the exact column names returned by the Sheets node.
- The webhook should validate required fields and reject malformed requests before AI processing.
- Add error handling and monitoring for failed Gemini, Sheets, Telegram, or Gmail operations.
- Consider duplicate-lead detection and a human approval step before customer emails are sent.
- Protect customer data and follow applicable privacy and email communication requirements.

## 9. Future Enhancements

The following are possible next development phases, not features implemented in the supplied workflow:

- Schedule multi-step follow-up emails.
- Detect customer replies and stop pending follow-ups.
- Update lead and follow-up statuses automatically.
- Add human approval and sales-owner assignment.
- Detect duplicate leads.
- Create a dashboard for lead volume, priority distribution, and follow-up tracking.

## 10. Suggested Repository Structure

```text
AI-Lead-Management-System/
├── README.md
├── workflow/
│   └── ai-lead-management-workflow.json
├── screenshots/
│   ├── 01-workflow-overview.png
│   ├── 02-webhook-input.png
│   ├── 03-ai-lead-qualification.png
│   ├── 04-google-sheets-crm.png
│   ├── 05-telegram-notification.png
│   ├── 06-personalized-email.png
│   └── 07-successful-execution.png
└── demo/
    └── demo-video-link.txt
```

Before committing an exported workflow, remove or replace private identifiers and credential references as appropriate. Never commit API keys, access tokens, bot tokens, private chat IDs, or real customer records.

## 11. Conclusion

The AI-Powered Lead Management & Follow-Up System demonstrates how n8n and generative AI can automate important parts of an initial sales-enquiry process. It captures lead information, generates an AI-assisted qualification, records the results, notifies the sales team, and sends a personalized initial email. It provides a practical foundation that can later be extended with reply-aware follow-ups, approval controls, and reporting.
