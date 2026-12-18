
# AutoLead – Car Enquiry Management Automation

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853)
![Google Forms](https://img.shields.io/badge/Google-Forms-7248B9)
![Gmail](https://img.shields.io/badge/Gmail-Integration-EA4335)
![No Code](https://img.shields.io/badge/Development-No%20Code-blue)

## Project Overview

AutoLead is a no-code business process automation solution designed for automobile dealerships to streamline customer enquiry management, lead prioritization and sales communication.

The system automatically collects, validates, categorizes and stores customer enquiries while sending notifications to customers and the sales team.

## Business Problem

Automobile dealerships often face challenges such as:

- Manual customer enquiry management.
- Delayed customer responses.
- Repetitive data entry.
- Inconsistent customer information.
- Inefficient lead prioritization.
- Missed sales opportunities.

AutoLead addresses these challenges through an automated and centralized workflow.

## Project Objectives

- Automate customer enquiry collection.
- Validate customer information.
- Categorize leads based on purchasing urgency.
- Maintain a centralized customer database.
- Automate customer acknowledgement.
- Notify the sales team.
- Improve operational efficiency.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n Cloud | Workflow automation |
| Google Forms | Customer enquiry collection |
| Google Sheets | Data storage and management |
| Gmail | Automated email communication |
| OAuth 2.0 | Google service authentication |
| Regular Expressions | Customer information validation |
| n8n Expressions | Dynamic data mapping |

## System Workflow

1. Customer submits an enquiry through Google Forms.
2. Google Sheets records the form response.
3. The n8n workflow detects the new enquiry.
4. Customer information is validated using an IF node.
5. Valid enquiries are categorized using a Switch node.
6. Lead priority and enquiry status are assigned.
7. Processed enquiries are stored in Google Sheets.
8. An acknowledgement email is sent to the customer.
9. The sales team receives a detailed notification.

## Workflow Architecture

```mermaid
flowchart TD
    A[Customer Enquiry - Google Forms] --> B[Google Sheets Trigger]
    B --> C{Validate Customer Details}
    C -->|Invalid| D[Stop Processing]
    C -->|Valid| E{Categorize Customer}
    E --> F[High Priority]
    E --> G[Medium Priority]
    E --> H[Low Priority]
    F --> I[Store Customer Enquiry]
    G --> I
    H --> I
    I --> J[Send Customer Acknowledgement]
    J --> K[Notify Sales Team]
```

## Lead Prioritization

| Purchase Timeline | Lead Category | Priority |
|---|---|---|
| Within 7 days | Hot | High |
| Within 8–30 days | Warm | Medium |
| After 30 days | Cold | Low |
| Just exploring | Cold | Low |

## Key Features

- Automated enquiry detection.
- Email and phone number validation.
- Rule-based lead classification.
- Centralized customer database.
- Personalized acknowledgement emails.
- Automated sales team notifications.
- No-code workflow implementation.

## Database Structure

The processed customer enquiry database contains:

- Enquiry ID
- Date & Time
- Customer Name
- Email
- Phone Number
- Car Model
- Budget
- Purchase Timeline
- Test Drive
- Lead Priority
- Status

## Business Process Analysis

| AS-IS Process | TO-BE Process |
|---|---|
| Manual enquiry collection | Digital enquiry collection |
| Manual data verification | Automated validation |
| Manual lead classification | Rule-based prioritization |
| Manual data entry | Automated record storage |
| Manual customer acknowledgement | Automated acknowledgement |
| Manual sales communication | Automated sales notifications |

## Expected Business Value

- Reduced manual workload.
- Improved customer response time.
- Better customer data accuracy.
- Improved sales lead management.
- Reduced risk of missed enquiries.
- Improved operational efficiency.
- Better customer experience.

These benefits represent expected business outcomes and have not yet been measured in a live dealership environment.

## Business Analysis and Learning Outcomes

This project demonstrates practical understanding of:

- Business problem identification.
- Requirement analysis.
- Business process mapping.
- AS-IS and TO-BE analysis.
- Business rule definition.
- Workflow automation.
- Customer relationship management.
- Lead management and prioritization.
- Third-party service integration.

## Setup Instructions

1. Create an n8n Cloud account.
2. Create a Google Form for customer enquiries.
3. Connect Google Forms to Google Sheets.
4. Import the workflow JSON into n8n.
5. Configure Google Sheets and Gmail credentials.
6. Update spreadsheet references and email recipients.
7. Test the workflow using sample customer enquiries.
8. Activate or publish the workflow.

## Current Limitations

- Lead classification is rule-based.
- Duplicate enquiry detection is not implemented.
- Invalid enquiries require manual review.
- Phone number validation is designed for Indian mobile numbers.
- Workflow execution depends on connected Google services.

## Future Enhancements

- CRM integration.
- Duplicate enquiry detection.
- WhatsApp and SMS notifications.
- Automated sales follow-up reminders.
- Test drive scheduling.
- AI-based lead scoring.
- Sales analytics dashboard.
- Improved error handling and retry mechanisms.

## Conclusion

AutoLead demonstrates how no-code automation can transform repetitive business processes into efficient digital workflows.

The project bridges business requirements and technical implementation, highlighting the role of automation in improving customer management and dealership operations.

## Author

**Shubhankar Srivastava**

GitHub: [shubhank7379](https://github.com/shubhank7379/)