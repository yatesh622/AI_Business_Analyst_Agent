# AI Business Analyst Agent

## Project Overview

The AI Business Analyst Agent is an end-to-end business intelligence automation solution built using n8n Cloud, PostgreSQL (Supabase), Groq LLM, Google Sheets, Google Slides, Gmail, and Slack.

The system automatically extracts business transaction data, computes KPIs, detects anomalies, identifies root causes, generates AI-powered business insights, and distributes executive reports through email, Slack, Google Sheets, and PowerPoint presentations.

---

## Business Problem

Business stakeholders often spend significant time collecting data, calculating KPIs, identifying trends, and preparing management reports.

This project automates the complete reporting lifecycle by:

* Extracting business data from PostgreSQL
* Computing key business KPIs
* Detecting anomalies automatically
* Identifying potential root causes
* Generating AI-powered business insights
* Creating executive PowerPoint reports
* Distributing reports through Gmail and Slack

---

## Solution Architecture

User Form → n8n Workflow → PostgreSQL (Supabase) → KPI Computation → Anomaly Detection → Root Cause Analysis → Groq AI Analysis → Google Sheets Logging → Google Slides Generation → Gmail Report → Slack Notification

---

## Technology Stack

* n8n Cloud
* PostgreSQL (Supabase)
* Groq LLM
* Google Sheets API
* Google Slides API
* Gmail API
* Slack API

---

## Data Sources

### Transactions

Contains sales and transaction information.

### Customers

Contains customer demographic information.

### Prod_cat_info

Contains product category and subcategory information.

### Relationships

* Transactions → Customers
* Transactions → Prod_cat_info

The joined dataset is used for KPI computation, customer intelligence, product intelligence, anomaly detection, and AI-driven business reporting.

---

## KPI Metrics Generated

The system automatically computes:

* Revenue
* Revenue Change %
* Total Transactions
* Transaction Change %
* Active Customers
* Customer Change %
* Quantity Sold
* Quantity Change %
* Average Order Value (AOV)
* AOV Change %
* Return Amount
* Return Amount Change %

---

## Customer & Product Intelligence

### Customer Insights

* Top Gender Segment
* Top Revenue City
* Top Revenue Age Group
* Average Customer Age
* Female Revenue Contribution %
* Male Revenue Contribution %

### Product Insights

* Top Product Category
* Top Product Subcategory
* Highest Return Category

---

## Anomaly Detection Rules

The following rules are applied automatically:

* Revenue Drop > 10%
* Transaction Drop > 10%
* Customer Drop > 10%
* Quantity Sold Drop > 10%
* AOV Drop > 10% (when transactions ≥ 5)
* Return Amount Increase > 20%

---

## AI Business Analysis

The Groq LLM automatically generates:

* Executive Summary
* Key Insights
* Business Risks
* Recommended Actions

---

## Generated Outputs

### Google Sheets Repository

Stores historical KPI reports for future analysis and tracking.

### Executive PowerPoint Presentation

Automatically generated management presentation containing:

* KPI Summary
* Customer & Product Performance Analysis
* Detected Anomalies
* Root Causes
* Executive Summary
* Key Insights
* Business Risks
* Recommended Actions

### Gmail Report

Business report sent directly to the user email provided in the form.

### Slack Notification

Executive business summary posted automatically to Slack.

---

## Project Resources

### GitHub Repository

https://github.com/yatesh622/AI_Business_Analyst_Agent

### Web Form

https://yatesh622.app.n8n.cloud/form/5b6785e2-6b28-41bc-93d7-a300ae0cc529

### PowerPoint Template

https://docs.google.com/presentation/d/14eJS2KbgHa0Qq7XqyiIjqexzguSmqUUyKSWqQRr3zlk/edit?usp=sharing

### KPI Repository

https://docs.google.com/spreadsheets/d/1xmk7OE0LDZ595XNr0CKhMY9NP0_JT1rdVIQercF-TUo/edit?usp=sharing

---

## Repository Contents

```text
README.md
AI Business Analyst Agent.json
AI_Business_Analyst_Agent_User_Guide.pdf
```

---

## Author

Yatesh Kumar

Email: [yateshkumar622@gmail.com](mailto:yateshkumar622@gmail.com)

---

## Project Deliverables

* Automated KPI Computation
* Anomaly Detection
* Root Cause Analysis
* AI-Generated Business Insights
* Customer Intelligence Analysis
* Product Intelligence Analysis
* Historical KPI Repository
* Executive PowerPoint Reporting
* Gmail Distribution
* Slack Distribution

---

## Conclusion

The AI Business Analyst Agent automates the complete business reporting lifecycle by integrating data extraction, KPI computation, anomaly detection, root cause analysis, AI-powered insight generation, report distribution, and executive presentation creation into a single automated workflow.

The solution enables faster, data-driven decision-making while significantly reducing manual reporting effort.
