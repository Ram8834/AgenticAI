# Enterprise Agentic AI Blueprint: Healthcare Navigation, Radiology Scheduling & CloudOps Remediation

A collection of production-oriented **Agentic AI** implementations demonstrating **Probabilistic LLM Reasoning + Deterministic Tool Execution + Compliance & Safety Guardrails** across regulated healthcare operations and autonomous cloud infrastructure remediation[cite: 2, 3].

---

## Repository Contents

| Notebook | Domain | LLM Backend | Core Pattern |
| :--- | :--- | :--- | :--- |
| **`ImagingSlotOptimizationAgent_Colab.ipynb`** | Diagnostic Radiology RIS Capacity & Scheduling | OpenAI (`gpt-4o-mini`, `temp=0`) | Tool-Calling Agent + 3-Tier Bin-Packing + Pre-Booking Safety Gate[cite: 3] |
| **`Virtual_Nurse_Navigator_Agent_LangChain.ipynb`** | Mid-Pathway Clinical Care Coordination | OpenAI (`gpt-4o-mini`, `temp=0`) | Goal-Oriented Multi-Tool Agent + Non-Clinical Circuit Breaker[cite: 3] |
| **`CloudOps_Storage_Agent.ipynb`** | Autonomous SRE & Cloud Infrastructure Remediation | Hugging Face Open-Weights (`GPT-oss`) | Event-Driven Telemetry Parsing + Policy-Gated Volume Expansion[cite: 3] |

---

## Architectural Pillars

All three agents share a unified **Defense-in-Depth Enterprise Agentic Architecture**[cite: 3]:

1. **Probabilistic Reasoning + Deterministic Tools:** LLMs handle intent classification, multi-step planning, and natural-language synthesis, while all state mutations and domain calculations live inside typed Python `@tool` functions[cite: 3].
2. **Hard Compliance & Safety Guardrails:** Prompt-level behavioral boundaries are reinforced with code-level validation gates (`ready_to_book` checks, `eGFR < 30` contrast holds, and symptom detection) that fail closed and trigger immediate human-in-the-loop (HITL) escalation[cite: 3].
3. **Model-Agnostic Execution (Commercial + Open-Weights):** Combines commercial tool-calling APIs (`gpt-4o-mini`) with self-hosted / VPC-compatible open-weights endpoints (`HuggingFaceEndpoint`) for strict data-residency environments[cite: 3].
4. **Built-In Operational Telemetry:** Tracks real-time business KPIs (prevented scan cancellations, `STAT` preemptions, stretcher dispatches, and automated incident resolutions)[cite: 3].

---

## Agent Workflows & Tooling

### 1. Imaging Slot Optimization Agent (`ImagingSlotOptimizationAgent_Colab.ipynb`)
Automates Radiology Information System (RIS) scheduling across `MRI_1` and `CT_1` modalities while preventing late cancellations and contrast safety incidents[cite: 3].
* **`verify_imaging_readiness`:** Mandatory pre-booking gate checking renal labs (`eGFR < 30` contrast hold), MRI metal implant screening, and prior authorization status[cite: 3].
* **`find_and_allocate_slot`:** 3-tier bin-packing scheduler—(1) exact duration match to eliminate idle scanner gaps, (2) any open slot $\ge$ required duration, (3) `ED_STAT` preemption of routine outpatient slots[cite: 3].
* **`coordinate_transport_and_prep`:** Dispatches inpatient/ED stretcher transport (20 minutes prior) + IV line alerts, or sends automated outpatient prep instructions[cite: 3].
* **`escalate_scheduling_conflict`:** Routes contraindications or capacity bottlenecks to the Radiology Coordinator and Referring MD[cite: 3].

### 2. Virtual Nurse Navigator Agent (`Virtual_Nurse_Navigator_Agent_LangChain.ipynb`)
Acts as a mid-pathway patient care coordinator under a strict non-clinical boundary (*"Coordinate, explain, remind, and guide — never diagnose, prescribe, or alter clinical decisions"*)[cite: 3].
* **`get_care_pathway`:** Retrieves standardized diagnostic and treatment milestones by condition[cite: 3].
* **`get_appointment_schedule`:** Fetches upcoming scheduled visits, dates, times, and clinic locations[cite: 3].
* **`pre_visit_instructions`:** Delivers procedure-specific preparation rules (Lab fasting, MRI metal screening, Surgical NPO)[cite: 3].
* **`send_reminder`:** Dispatches automated SMS/portal appointment reminders[cite: 3].
* **`escalate_to_human`:** Safety circuit breaker that immediately hands off acute symptoms (fever, chest pain) or medication dosing questions to an on-call triage nurse[cite: 3].

### 3. CloudOps Storage Remediation Agent (`CloudOps_Storage_Agent.ipynb`)
Event-driven Site Reliability Engineering (SRE) agent powered by **LangChain** and **Hugging Face (`GPT-oss`)** for autonomous disk-threshold remediation[cite: 3].
* **Telemetry Log Ingestion & Entity Extraction:** Parses structured and unstructured CloudWatch/Syslog alerts to extract Instance ID, EBS Volume ID, Mount Point, Current Utilization %, and Severity[cite: 3].
* **Automated EBS Volume Expansion Tool:** Evaluates capacity thresholds (`>85%` utilization) and executes policy-compliant storage expansion[cite: 3].
* **Stakeholder Audit Notification Tool:** Dispatches structured incident resolution emails with before/after volume metrics to CloudOps SRE teams[cite: 3].

---

## Quickstart (Google Colab or Local Jupyter)

1. **Open in Google Colab:** Upload any `.ipynb` file from this repository into [Google Colab](https://colab.research.google.com/) (CPU runtime is sufficient for all three notebooks).
2. **Configure API Keys:** Add your credentials via Colab Secrets (`userdata`) or environment variables:
   ```bash
   export OPENAI_API_KEY="your-openai-api-key"
   export HUGGINGFACEHUB_API_TOKEN="your-huggingface-token"
