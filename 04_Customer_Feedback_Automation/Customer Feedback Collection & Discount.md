# Customer Feedback Collection & Discount Automation

## Project Overview

The **Customer Feedback Collection & Discount Automation** is an n8n workflow designed to collect customer feedback, evaluate customer sentiment through predefined conditions, and automatically determine discount eligibility.

Customers submit their details and product feedback through an online form. The workflow checks the feedback response:

- **Positive Feedback:** The customer is marked as eligible for a discount (`Give_Discount = Yes`).
- **Neutral Feedback:** The customer is marked as not eligible (`Give_Discount = No`).
- **Negative Feedback:** The customer is marked as not eligible (`Give_Discount = No`).

Finally, all customer information and discount eligibility results are stored in Google Sheets.

## Business Problem

Businesses need a simple and organized way to collect customer feedback and identify satisfied customers.

Manually collecting responses, checking feedback, deciding discount eligibility, and maintaining customer records can consume time and lead to inconsistent data.

This workflow automates these steps using n8n.

## Solution

This automation provides a structured feedback collection process:

1. Customers submit feedback using an n8n form.
2. The workflow receives the submitted information.
3. An IF node checks whether the feedback is Positive.
4. The appropriate branch assigns discount eligibility.
5. Google Sheets automatically stores the customer information.

## Technology Stack

- **n8n:** Workflow automation and conditional logic.
- **n8n Form Trigger:** Customer feedback collection.
- **IF Node:** Feedback condition checking.
- **Edit Fields (Set Node):** Assigning discount eligibility.
- **Google Sheets:** Customer data storage.

## Workflow Architecture

```text
Customer Feedback Form
          |
          v
    Form Submission
          |
          v
       IF Node
          |
     +----+----+
     |         |
 Positive   Other Feedback
     |         |
     v         v
Discount_Yes Discount_No
     |         |
     +----+----+
          |
          v
  Google Sheets
          |
          v
 Customer Records
```

## Form Fields

The customer feedback form collects:

| Field | Input Type | Required |
|---|---|---|
| Email id | Email | Yes |
| Name | Text | Yes |
| Age | Number | Yes |
| Feedback | Dropdown | Yes |

Available feedback options:

- Positive
- Neutral
- Negative

## Business Logic

The workflow uses an IF node to evaluate the submitted feedback.

| Customer Feedback | Give_Discount |
|---|---|
| Positive | Yes |
| Neutral | No |
| Negative | No |

The `Discount_Yes` node assigns the value `Yes`, while the `Discount_No` node assigns `No`.

Both branches connect to the same Google Sheets node.

## Google Sheets Integration

Customer information is automatically appended to a Google spreadsheet.

The workflow stores these columns:

- Name
- Email ID
- Age
- Feedback
- Give_Discount

This creates a centralized customer feedback record that can be used for further analysis and customer management.

## Expected Business Benefits

- Reduces manual feedback processing.
- Automatically identifies positive customer responses.
- Simplifies discount eligibility decisions.
- Maintains organized customer records.
- Improves the efficiency of feedback collection.
- Creates a foundation for future customer engagement automation.

## How to Set Up

1. Import the workflow JSON into your n8n instance.
2. Configure the n8n Form Trigger.
3. Connect your Google Sheets account.
4. Select the correct Google Spreadsheet and worksheet.
5. Verify that the spreadsheet contains the required column headers.
6. Test the workflow using Positive, Neutral, and Negative feedback.
7. Activate the workflow when testing is complete.

## Testing Scenarios

| Test Case | Feedback | Expected Result |
|---|---|---|
| Test 1 | Positive | Give_Discount = Yes |
| Test 2 | Neutral | Give_Discount = No |
| Test 3 | Negative | Give_Discount = No |

## Future Enhancements

Possible improvements for future versions:

- Send automatic thank-you emails to customers.
- Send discount coupon codes to eligible customers.
- Generate AI-powered feedback summaries.
- Create customer sentiment reports.
- Build a Power BI or Streamlit feedback dashboard.
- Send notifications for negative customer feedback.

## Project Objective

The objective of this project is to demonstrate how workflow automation can simplify customer feedback management, implement conditional business rules, and maintain structured customer records.

**Built with n8n | Workflow Automation | Google Sheets**