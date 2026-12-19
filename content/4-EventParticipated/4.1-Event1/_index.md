---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: “CMC Global Buildrathon Kickoff – Code the Future with CMC Global”

### Event Details

- **Event Name:** CMC Global Buildrathon Kickoff – Code the Future with CMC Global (part of FCAJ Buildrathon 2026 - Season 01)
- **Date & Time:** 09:00 – 12:00, Saturday, September 26, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward (former District 1), Ho Chi Minh City
- **Role:** Attendee (First Cloud AI Journey Intern)

---

### Event Objectives

- Officially kick off the 6-month Cloud & AI product-building journey under **FCAJ Buildrathon 2026 - Season 01** (the first 3 months dedicated to Cloud/AI foundations and community activities at the AWS Office; the following 3 months focused on team-based real-world product development and technical evaluation).
- Share practical engineering insights from CMC Global on applying Generative AI to internal enterprise operations.
- Walk through the end-to-end architecture and deployment steps of an **AI Support Chatbot** powered by **Claude**, covering context environment setup, conversation memory, response filtering (guardrails), and role-based access control (RBAC).
- Connect interns with program mentors, tech leads, and the broader Cloud/AI engineering community.

---

### Speakers

- **Thien Lu** – Program Manager, First Cloud AI Journey (FCAJ)
- **Truong Bui** – Tech Lead, CMC Global
- **Phong Pham** – Program Manager, First Cloud AI Journey (FCAJ)

---

### Key Highlights

#### 1. FCAJ Buildrathon 2026 Roadmap & Product-First Mindset
- **Phase 1 (First 3 Months):** Build a solid foundation in AWS Cloud, system architecture, and AI/GenAI while participating in technical workshops, mentoring, and networking sessions at the AWS Office (Bitexco).
- **Phase 2 (Next 3 Months):** Form project teams to tackle real-world enterprise problem statements, deliver an end-to-end production-ready solution, and defend it before the technical review panel.

#### 2. Real-World Use Case: Internal AI Chatbot for Bug Triage & Support
- **Business Challenge:** Non-technical departments (Sales, Operations, Customer Support, Finance) frequently report system issues or request technical assistance across fragmented channels with unstructured descriptions, overloading Support teams and forcing developers to spend excessive time reproducing bugs.
- **CMC Global's Solution:** Deploy an **AI Support Chatbot** as an intelligent frontline assistant:
  - Ingests natural-language bug reports from employees across departments.
  - Proactively asks follow-up questions to gather missing context (affected screen, timestamp, error logs, or screenshots).
  - Performs preliminary root-cause triage, assigns severity/priority, and **automatically drafts structured developer cases/tickets** (Steps to Reproduce, Expected vs. Actual Result, Suggested Component) ready for engineering action.

#### 3. Architecture & Deployment Steps with Claude
Tech Lead **Truong Bui** broke down the essential layers required to take a Claude-powered chatbot from a simple prototype to a reliable internal enterprise tool:

- **Step 1 – Context Environment Setup:**
  - Design a clear **System Prompt** defining the assistant's persona (IT Support Assistant), communication tone, and strict structured output schemas (JSON/Markdown templates for dev tickets).
  - Integrate internal knowledge bases (SOPs, API documentation, known-issue runbooks) via **RAG (Retrieval-Augmented Generation)** so Claude grounds its responses in verified company data rather than guessing.
- **Step 2 – Memory Management:**
  - **Short-term Memory:** Maintain conversation history within the active session (using sliding windows or rolling summaries) so the chatbot retains context as employees provide incremental bug details.
  - **Long-term Memory:** Persist user profiles, department metadata, and recurring incident patterns across sessions to personalize support and minimize repetitive input.
- **Step 3 – Response Filtering & Guardrails:**
  - Enforce input/output filtering layers to prevent sensitive data leakage (PII, credentials, internal API keys).
  - Mitigate **hallucinations** by constraining answers to retrieved internal documentation and gracefully declining out-of-scope queries.
- **Step 4 – Authorization & Access Control (RBAC):**
  - Integrate employee identity authentication mapped to department and role permissions (Role-Based Access Control).
  - Ensure users can only query knowledge bases or create tickets within their authorized system boundaries, separating privileges across general staff, Support Leads, and Developers.

---

### Key Takeaways

#### Enterprise AI Product Mindset
- **Production AI goes far beyond LLM API calls:** Building a trustworthy enterprise chatbot requires disciplined engineering around context grounding, memory management, output guardrails, and access control.
- **Bridging business and engineering:** Translating unstructured employee reports into standardized developer tickets demonstrates immediate, measurable ROI for internal GenAI adoption.

#### Technical Insights
- Learned how to structure **Claude** workflows for **structured output generation** so responses integrate cleanly with downstream issue-tracking systems.
- Understood the distinction between **Context Window**, **Short-term Memory**, and **Long-term Memory**, along with token optimization strategies to balance conversational continuity and cost.
- Gained practical principles for designing **Guardrails** and **RBAC** in multi-department internal AI assistants.

---

### Applying to Work & Internship Project

- **Direct application to my internship project (*Multi-Channel Automated Customer Feedback Analysis Pipeline*):**
  - Adapt the automated triage and structured ticket-drafting pattern to classify urgency (`HIGH` / `NEGATIVE`) and summarize root causes using LLMs (Amazon Bedrock / Claude).
  - Apply **Guardrails & Schema Validation** principles to sanitize inputs and guarantee strict JSON output before persisting records to Amazon DynamoDB or triggering alerts via Amazon EventBridge.
- **6-Month Execution Plan:** Mapped out a structured 3-month AWS & GenAI learning roadmap to prepare for the team product-building and evaluation phase.

---

### Event Experience

Attending the Kickoff event set an energizing tone for the **FCAJ Buildrathon 2026** journey and gave me a realistic look into how engineering teams build production GenAI tools:

- **Welcoming & inspiring atmosphere:** Program Managers (Thien Lu and Phong Pham) clearly outlined expectations for the 6-month journey and encouraged interns to make full use of mentoring and networking at the AWS Bitexco office.
- **Practical engineering depth:** Truong Bui's session shifted my perspective from "prompting in a web chat" to understanding the full backend architecture—context, memory, filtering, and permissions—needed for real enterprise adoption.
- **Community networking:** Connected with fellow interns in the cohort, exchanged ideas on upcoming project tracks, and learned how to prepare for the final evaluation milestone.

#### Some event photos

> Overall, the **CMC Global Buildrathon Kickoff** provided both a clear roadmap for the 6-month FCAJ Buildrathon 2026 program and practical architectural insights into building secure, context-aware AI chatbots with Claude.
