# FollowUpFlow – Automated Payment Reminder System

## Overview

FollowUpFlow is an automated customer payment reminder system built using n8n, Gmail, and Google Sheets.

The workflow automatically checks pending customer balances from Google Sheets, matches customer contact details, and sends professional payment reminder emails at scheduled intervals.

This system helps businesses automate receivable follow-ups, reduce manual collection efforts, and improve payment recovery efficiency.

---

# Tech Stack

- n8n Workflow Automation
- Gmail API
- Google Sheets API
- Scheduled Automation
- Email Automation
- Customer Ledger Tracking

---

# System Workflow

```mermaid
flowchart TD

A[Schedule Trigger] --> B[Fetch Follow Up Sheet]
A --> C[Fetch Customer Roster]

B --> D[Merge Customer Data]
C --> D

D --> E{Email Available?}

E -->|Yes| F[Loop Through Customers]
E -->|No| G[Skip Entry]

F --> H[Generate Payment Reminder]
H --> I[Send Gmail Reminder]

I --> J[Continue Next Customer]
```

---

# Core Features

## 1. Automated Scheduled Execution
- Runs automatically every 3 days
- No manual intervention required
- Continuous receivable follow-up process

---

## 2. Google Sheets Integration
Reads data from:
- Follow Up Sheet
- Customer Roster
- Outstanding Payment Records

---

## 3. Customer Data Enrichment
- Merges payment records with customer contact details
- Automatically maps customer email IDs
- Creates personalized reminder messages

---

## 4. Intelligent Email Validation
- Checks whether customer email exists
- Skips invalid or empty email records
- Prevents failed email attempts

---

## 5. Automated Payment Reminder Emails
Sends professional payment reminder emails containing:
- Customer Name
- Order Date
- Invoice Number
- Bill Amount
- Outstanding Balance
- Company Contact Details

---

## 6. Batch Processing Logic
- Processes customers one-by-one
- Prevents workflow overload
- Supports scalable follow-up operations

---

# Business Impact

## Operational Benefits
- Reduced manual payment follow-ups
- Faster receivable collection
- Improved customer communication
- Automated outstanding balance reminders
- Increased operational efficiency

---

# Automation Logic

## Schedule Trigger

```javascript
Runs every 3 days at 1 PM automatically
```

---

## Email Validation Logic

```javascript
if ($json['E-mail ID'] !== "") {
  return true;
}
```

---

## Dynamic Email Generation

```html
Dear {{ $json.Party_Name }},

This is a friendly reminder regarding your outstanding payment.

Invoice Number: {{ $json['Invoice Number'] }}
Outstanding Balance: {{ $json['Outstanding Balence'] }}
```

---

# Folder Structure

```txt
followupflow/
│
├── workflows/
│   └── follow-up-automation.json
│
├── docs/
│   ├── architecture.png
│   ├── workflow-diagram.png
│   └── README.md
│
└── templates/
    └── payment-reminder-template.html
```

---

# Use Cases

- Accounts Receivable Automation
- Customer Payment Reminder System
- Invoice Collection Automation
- Finance Follow-up Workflow
- SME Finance Operations

---

# Resume Description

Built an automated payment reminder system using n8n, Gmail API, and Google Sheets to streamline customer follow-ups, automate receivable tracking, and improve payment collection workflows through scheduled email automation.

---

# Future Enhancements

- WhatsApp Reminder Integration
- SMS Notification System
- AI-Based Payment Prediction
- Escalation Workflow Automation
- Multi-language Reminder Templates
- CRM Integration

---

# Conclusion

FollowUpFlow automates the entire payment reminder process by combining scheduled workflows, customer data management, and automated email communication into a scalable receivable management solution.
