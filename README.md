# MP-Grievance-Analytics
AI Based Grievance Analytics System
# Grievance Root-Cause Intelligence & Repeat-Complaint Prevention

An analytics and decision-support layer built for **Madhya Pradesh CM Helpline 181** and the **Public Service Management Department** to detect recurring grievance patterns, surface likely service-delivery root causes, flag low-quality closures, and recommend preventive interventions to department officers.

> **Core Shift:** Move from ticket-level classification to **root-cause clustering, repeat-location/service detection, resolution-quality scoring, and preventive intervention tracking**—reducing repeat complaints rather than merely speeding up ticket routing.

---

## 1. Context & Problem Statement

**CM Helpline 181** is an established citizen grievance redressal channel in Madhya Pradesh connecting residents with line departments across districts. While high-volume intake and ticket routing already exist, recurring complaints often point to underlying operational bottlenecks—such as unaddressed feeder overloads, recurring water supply interruptions in a specific ward, or tickets marked closed without fixing the root issue. *(Historical state reporting documents large-scale helpline usage; live baseline figures should be requested directly from the department during deployment.)*

This system helps officers answer three practical questions:
1. **Where are complaints repeating?** Identifying clusters across wards, blocks, services, and reopen chains.
2. **Why are they repeating?** Synthesizing multilingual Hindi/English/Hinglish grievance text, timestamps, reopen indicators, and service-delivery rules into explainable root-cause hypotheses.
3. **What preventive action stops the cycle?** Recommending concrete operational interventions and tracking officer review acceptance and action closure.

---

## 2. Key Capabilities

* **Multilingual NLP & Duplicate Detection:** Processes Hindi, Hinglish, and English grievance text, detects near-duplicate/repeat tickets, and groups related complaints into root-cause clusters.
* **Repeat-Location & Service Hotspot Detection:** Highlights wards, blocks, and service categories with elevated repeat or reopen rates.
* **Resolution-Quality Risk Signals:** Flags closure patterns associated with repeat complaints (e.g., rapid closures followed by reopens or recurring tickets at the same location).
* **Explainable Root-Cause Briefs & Preventive Actions:** Generates structured summaries grounded in ticket patterns and service standards, paired with an **Officer Feedback Loop** (*Accept / Reject / Modify* diagnosis and track preventive action status).
* **Geospatial & Trend Dashboard:** Interactive filtering by district, department, and time window with trend alerts and a live **PII Redaction & Intake Sandbox**.

---

## 3. Architecture

```text
[De-identified Grievances + Dept/Ward/SLA Metadata]
                       │
                       ▼
        ┌──────────────────────────────┐
        │   PII Redaction & Ingestion   │  (Masks phone, ID, sensitive text)
        └──────────────┬───────────────┘
                       │
       ┌───────────────┴───────────────┐
       ▼                               ▼
[Similarity & Repeat Engine]   [Gemini Root-Cause & Action Engine]
(Near-duplicate, ward/service   (Explainable root-cause brief,
 repeat & reopen signals)       preventive intervention ideas)
       │                               │
       └───────────────┬───────────────┘
                       ▼
        ┌──────────────────────────────┐
        │ Officer Review & Action Loop │  (Accept/reject cluster, track closure)
        └──────────────┬───────────────┘
                       │
                       ▼
        [FastAPI + Interactive Dashboard on Cloud Run]
