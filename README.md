## ITSM Ticket Lifecycle & SLA Analytics

## Project Overview
This project simulates a high-volume Enterprise IT Support environment. The data used in this project is a simulated dataset modeled after enterprise-grade ITSM environments. Using a dataset modeled after real-world service desk operations, I developed a comprehensive reporting dashboard to monitor ticket lifecycles, identify SLA breaches, and manage Tier 3 escalations. 

This lab demonstrates the ability to transform raw ITSM data into actionable insights for **Continuous Service Improvement (CSIP)** and **Workload Management**.

## Key Requirements Addressed
* **Ticket Lifecycle Management:** Monitoring from ingestion to resolution.
* **SLA Compliance:** Identifying and analyzing breaches in P1-P4 incidents.
* **Proactive Reporting:** Visualizing intake channels (Tech Bar, Slack, Portal) to optimize staffing.
* **Root Cause Analysis (RCA):** Documenting escalations to Tier 3 for technical direction.

---

## The Dashboard (Tableau Public)

![<img width="619" height="801" alt="Screenshot 2026-05-29 at 15 45 08" src="https://github.com/user-attachments/assets/ff4ec3fb-dafa-4df0-8061-f64552945cb5" />
]

### 1. SLA Performance (Incident Resolution)
* **Metric:** Percentage of tickets meeting vs. breaching SLA targets.
* **Insight:** Identified specific bottlenecks in P2 (High Priority) incidents, often linked to MFA and VPN connectivity issues.
* **Goal:** Maintains transparency for stakeholders on support performance against corporate baseline.

### 2. Intake Channel Distribution
* **Metric:** Ticket volume by source (Slack, Onsite Tech Bar, ITSM Portal).
* **Insight:** A significant portion of 'P3 Service Requests' originate from the **Onsite Tech Bar**, indicating a high demand for in-person hardware support and "Face of IT" engagement.

### 3. Tier 3 Escalation Tracker (Audit & RCA)
* **Metric:** Detailed log of Breached tickets requiring Senior Engineering intervention.
* **Evidence:** Includes specific Root Cause Analysis (RCA) notes for issues like global VPN timeouts and Azure AD sync failures, ensuring knowledge sharing across the wider team.

---

* **Data Source:** CSV-based ITSM Export (`(https://github.com/user-attachments/files/28399174/trainline_itsm_dump.csv)`).
* **Analytics Platform:** **Tableau Public** (macOS native environment).
* **Skills:** Data Cleaning, Measure Aggregation, KPI Visualization, and Incident Life-cycle Reporting.

## How to Reproduce
1. Download the `trainline_itsm_dump.csv` from this repository.
2. Open **Tableau Public** on macOS or Windows.
3. Import the CSV and replicate the sheets for SLA Status, Channel Volume, and RCA Table.
4. Combine into a single dashboard for an Executive Workplace Technology view
