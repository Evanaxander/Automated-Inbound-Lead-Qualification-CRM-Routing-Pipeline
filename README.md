<img width="1474" height="770" alt="image" src="https://github.com/user-attachments/assets/7316a33b-1d49-4604-9b25-2fa254bf00df" />


# Automated Inbound Lead Qualification & CRM Routing Pipeline

Demo Video : https://youtu.be/gaLHRCBx5nY?si=pwMG4MtrEc0DhRou

## Overview

This project automates the end-to-end processing of inbound leads generated from a web-based ROI calculator. Built using **Make.com**, the pipeline eliminates manual lead triaging by enriching, scoring, and routing leads to the appropriate CRM channels in real-time.

## The Problem

Deskflow's ROI calculator generates 40-60 leads per day. Previously, sales reps spent the first hour of every day manually reviewing submissions. This process was:

* **Slow:** Leads waited up to 24 hours for a response.
* **Inconsistent:** Manual scoring led to human error.
* **Unscalable:** Growth in lead volume directly increased administrative overhead.

## The Solution

An automated pipeline that processes every submission instantly without human intervention.

### Key Features

* **Real-time Processing:** Triggered via Webhooks.
* **Data Enrichment:** Integrates with enrichment APIs (e.g., Clearbit/Apollo) via HTTP modules.
* **Dynamic Scoring Logic:** Leads are scored based on team size, ROI value, and industry vertical.
* **Fail-safe Architecture:** Includes error handling (Resume modules) to ensure no lead is lost if third-party APIs fail.
* **Automated Routing:** Multi-branch routing for Hot, Warm, and Disqualified leads.

## Architecture & Scoring Logic

The pipeline uses a custom scoring algorithm to determine lead quality:

| Criteria | Logic | Points |
| --- | --- | --- |
| **Email Domain** | Generic (Gmail/Yahoo) | Immediate Disqualification |
| **Team Size** | 50+ members | 25 points |
| **ROI Value** | $50k+ | 25 points |
| **Industry** | SaaS, FinTech, Healthcare | 25 points |

### Routing Thresholds

* **Hot Lead (80+):** Added to CRM + Instant Gmail notification to Sales.
* **Warm Lead (40-79):** Added to CRM + Nurture sequence.
* **Disqualified (<40):** Logged to audit sheet with rejection reason.

## Demo & Testing

The repository includes a test suite to simulate different lead profiles using PowerShell.

```powershell
# Example: Testing a Hot Lead
Invoke-WebRequest -Uri "YOUR_WEBHOOK_URL" -Method POST -ContentType "application/json" -Body '{"name":"John Smith","email":"john@techcorp.com","company":"TechCorp","team_size":200,"roi_value":120000}'

```

## Tools Used

* **Make.com** (Automation Engine)
* **Google Sheets** (CRM & Audit Logs)
* **Gmail** (Notifications)
* **Beeceptor** (API Mocking)
* **PowerShell** (Testing/Simulation)

---

