---
title: "Event 2"
date: 2026-12-05
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---
# Summary Report: “AWS re:Invent Watch and Build Party & Overview of the AI SDLC Era with Kiro”

### Event Details

- **Event Name:** AWS re:Invent Watch and Build Party & Overview of the AI SDLC Era with Kiro
- **Date & Time:** 09:00 – 12:00, Saturday, December 5, 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward (former District 1), Ho Chi Minh City
- **Role:** Attendee & Builder (Mini Hackathon)

---

### Event Objectives

- Share key highlights from **AWS re:Invent 2026**, focusing on the paradigm shift from traditional software development to the **AI SDLC (AI Software Development Life Cycle)**.
- Provide a deep dive into **Kiro** (including **Kiro CLI** and **Kiro Bot**) and the **Model Harness (HIS)** architecture for orchestrating AI models, managing context windows, and switching seamlessly across underlying LLMs.
- Host a hands-on **Mini Hackathon** where participants build and deploy a complete Full-stack application on AWS Free Tier under strict resource constraints (**50 free credits**).
- Foster community networking and practice end-to-end project delivery (GitHub Repository + IaC + community post on LinkedIn / AWS Builder Center).

---

### Speakers

- **Tinh** – AWS Community Builder
- **AWS Study Group Organizers** – Mini Hackathon Facilitation & Technical Guidance

---

### Key Highlights

#### 1. From Traditional SDLC to the AI SDLC Era

- **Limitations of Traditional SDLC:** Sequential stages (*Planning → Requirement Analysis → Design → Implementation → Testing → Deployment → Maintenance*) often take months to years and demand large engineering teams.
- **AWS AI SDLC Workflow:** Humans focus on defining requirements and reviewing/approving (**Approve**) plans, while AI proposes structured **Plans/Tasks** and executes (**Code/Deploy**) in rapid iterative loops—dramatically compressing time-to-market.

#### 2. Essence of Kiro & the Model Harness (HIS) Concept

- A standalone LLM (Claude, ChatGPT, Amazon Models, etc.) is merely a "brain" that cannot execute real-world engineering tasks without surrounding tooling.
- **Harness (HIS):** The orchestration layer and toolset wrapping the AI model. Kiro acts as a unified routing harness, enabling developers to preserve workflow continuity and context even when swapping underlying models/tools (e.g., switching to Claude Code, Fable, or local Open Code models when credits run low) **without re-prompting from scratch**.

#### 3. Solving the Context Window Bottleneck with Kiro Bot

Unlike standard AI chat sessions that auto-compact around ~70% context capacity (risking lost details and wasted tokens re-reading old context), **Kiro Bot** operates as a *Personal Digital Assistant (PDA)* / *Project Manager*:

- **Isolated Sub-sessions:** Automatically delegates sub-tasks (such as web research or documentation lookup) to independent sub-sessions and synthesizes results back to the main thread, keeping the primary context clean and token-efficient.
- **Memory & Lesson Learned:** Accumulates project takeaways over time with a growing *confidence score* (from `0%` to `100%`), improving reliability across subsequent builds.

#### 4. Hands-on Kiro Configuration & MCP Integration

- **Setup & Credits:** Installed Kiro CLI, launched `kiro` from the terminal, and authenticated with Google/Gmail to receive **50 free credits**.
- **Workspace & Operating Modes:** Scoped AI access to a specific project directory and switched across three operational modes:
  - **Normal:** Standard interactive step-by-step collaboration.
  - **Read Only:** Safe inspection mode for auditing code without unintended edits.
  - **YOLO:** High-speed autonomous execution mode for rapid prototyping and command runs.
- **MCP (Model Context Protocol) Integration:** Connected Kiro to external tools such as **Figma** via natural-language prompts (e.g., *"Connect MCP to Figma to read the design"*), letting Kiro guide and configure the integration automatically.

#### 5. Resource-Constrained Mini Hackathon Challenge

- **The Challenge:** Build and deploy a Full-stack application (Front-end, Back-end, core APIs, deployed on **AWS Free Tier**) using only **50 Kiro credits**.
- **Two Mandatory Deliverables (Artifacts):**
  1. **GitHub Repository:** Complete Front-end and Back-end source code, **Infrastructure as Code (IaC)** for AWS deployment, integrated Markdown/Skills workflows from event QR resources, and proper project naming.
  2. **Community Post (LinkedIn / AWS Builder Center):** Concise, engaging project summary accompanied by a team selfie or architecture diagram and the official hashtag `#AWSreinvent2026watchandbuildpartyHồChíMinhCity`.
- **Evaluation & Engagement:** Organizers evaluated projects based on the final commit of the day and hosted an interactive **Duck Race** lucky draw for teams completing the submission form.

---

### Key Takeaways

#### Building AI Products Under Resource Constraints

- **Resource-aware engineering:** As emphasized by the AWS Study Group organizers, the real challenge isn't having unlimited credits—it's making smart architectural and model-selection trade-offs within a strict **50-credit** budget to deliver a reliable product.
- **Engineer as Orchestrator:** Under AI SDLC, a developer's core value shifts toward system architecture, task decomposition, clear specifications, and rigorous output verification.

#### AI Orchestration & Software Engineering Skills

- Understood how a **Model Harness** and **sub-session delegation** prevent context degradation as project complexity scales.
- Learned how **MCP (Model Context Protocol)** bridges design tools like Figma directly into code and IaC workflows.
- Adopted the habit of documenting **Lesson Learned** and reusable Markdown/Skills assets inside repositories for future projects.

---

### Applying to Work & Internship Project

- **Accelerating my internship project (*Multi-Channel Automated Customer Feedback Analysis Pipeline*):**
  - Apply the **AI SDLC** loop (Human Approve → AI Execute) to speed up technical documentation, test generation, and IaC (Terraform/CDK) refinement for AWS deployments.
  - Use strict **Workspace** scoping and **Read Only** inspection patterns when auditing IAM policies and infrastructure configurations before applying live changes.
- **Token & Context Efficiency:** Break complex tasks into isolated sub-queries when working with AI coding assistants to keep context focused and reduce unnecessary token consumption.

---

### Event Experience

The **AWS re:Invent Watch and Build Party** delivered an energizing Saturday morning at the AWS Bitexco office, blending forward-looking AI engineering talks with an intense, hands-on Mini Hackathon:

- **Memorable mental models from the speaker:** **Tinh (AWS Community Builder)** compared Kiro Bot to a *Project Manager* delegating work to sub-session "employees" and building *Lesson Learned* confidence from `0%` to `100%`, making agentic AI workflows immediately intuitive.
- **Building under the 50-credit clock:** Setting up Kiro CLI, balancing *Normal / Read Only / YOLO* modes, packaging a GitHub repo with IaC, and publishing the LinkedIn post within a tight timeframe sharpened my end-to-end delivery speed.
- **Community spirit:** Watching the **Duck Race** lucky draw together after pushing our final commits created a fun, memorable closing moment with the AWS Study Group community.

#### Some event photos
![Event 2 Photo](/images/4-EventParticipated/4.2-Event2/image.png)

> Overall, the **AWS re:Invent Watch and Build Party** gave me early hands-on exposure to **AI SDLC** and **Kiro**, while reinforcing disciplined resource optimization and rapid Cloud/AI product delivery.
