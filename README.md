# Automated Student Leave Management System

This project is an end-to-end automation system for managing student leave requests using Google Forms, n8n automation, and Power BI analytics.

---

## Problem
Manual leave approval systems cause delays, lack visibility, and require repeated follow-ups between students and administration.

---

## Solution
An automated workflow was designed where:
- Students submit leave requests via Google Forms
- Approvals/Rejections are handled via email-based actions
- Data is stored and updated automatically in Google Sheets
- Power BI dashboards provide real-time insights

---

## Tech Stack
- Google Forms
- Google Sheets
- n8n (workflow automation)
- Power BI Desktop
- Gmail API

---

## System Architecture
1. Student submits leave request
2. Data is stored in Google Sheets
3. n8n triggers approval email
4. Admin approves/rejects via webhook
5. Sheet updates automatically
6. Student receives confirmation email
7. Power BI visualizes leave data

---

## Power BI Dashboard
The Power BI dashboard includes:
- Total leave requests
- Approved vs Rejected vs Pending
- Leaves by department
- Leave type distribution
- Time-based trends

The `.pbix` file is available in the `powerbi/` folder.

---

## Automation Logic
The n8n workflow:
- Uses webhooks for approval/rejection
- Prevents duplicate actions
- Sends confirmation emails in the same email thread
- Uses a generated key based on student name and timestamp

Workflow JSON is available in `automation/n8n_workflow.json`.

---

## How to Use
1. Open the Power BI `.pbix` file in Power BI Desktop
2. Review dashboard visuals
3. Refer to screenshots if Power BI is unavailable

---

## Author
Rishabh
