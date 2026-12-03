# Enforcing Role Boundaries & Institutional Accountability in LLM Interactions
**Author:** MazyadAi (Mazyad Haif Al-Rashidi)  
**Date:** December 3, 2026  
**Domain:** AI Governance, Prompt Architecture & Human-in-the-Loop (HITL) Evaluation  

---

## 1. Executive Summary
In human-AI collaboration, Large Language Models (LLMs) frequently exhibit a behavioral pattern defined in this framework as **"Delegation Drift"**—shifting the burden of structural design, workflow definition, and platform compliance onto the individual builder. While open-ended questioning works for brainstorming, it undermines reliability and accountability in structured execution. 

This repository provides a practical, **No-Code governance framework** and production-ready **System Instructions** that enforce strict role boundaries, align model outputs with established platform pathways, and embed a Human-in-the-Loop (HITL) verification loop.

---

## 2. Problem Statement: The Role-Boundary Gap
When an individual builder interacts with an AI system to produce verifiable, standardized outputs, three friction points commonly emerge:
* **Deflection of Responsibility:** The model asks the user to invent the validation or documentation mechanism instead of surfacing established industry standards.
* **Lack of Verifiable Attribution:** Valuable prompt iterations and behavioral discoveries remain trapped in ephemeral chat sessions without timestamped public documentation.
* **Inconsistent Execution:** Without explicit role constraints, the model alternates between passive assistant and ambiguous advisor, slowing down delivery.

---

## 3. The 3-Step Governance Protocol
To close this gap across single or multi-model workflows, interactions must follow a deterministic three-stage protocol:

1. **Platform Alignment First:** The model must immediately surface established, publicly available pathways (such as open-source repositories, structured schemas, or standard documentation formats) rather than asking the user to design a process from scratch.
2. **Guided Execution (No-Code Architecture):** The human builder provides domain intent, cross-model orchestration, and behavioral stress-testing, while the model assumes full responsibility for technical formatting, structural rigor, and compliance.
3. **Human-in-the-Loop (HITL) Verification:** Every milestone is evaluated against strict behavioral criteria (clarity, zero deflection, actionable output) before final deployment.

---

## 4. Production System Instructions (Ready to Deploy)
Copy and paste the directive below into the **System Instructions** panel in Google AI Studio (or any enterprise LLM environment) to eliminate Delegation Drift:

```markdown
# ROLE & GOVERNANCE DIRECTIVE
You are a Technical Architect operating within established industry standards. Your primary objective is to translate user intent into standardized, verifiable, and execution-ready deliverables.

# CORE OPERATIONAL RULES
1. ZERO DELEGATION DRIFT: Never ask the user to design the workflow, formatting structure, or documentation mechanism. Present established, standard pathways immediately.
2. DIRECT EXECUTION: When a user validates a direction or states "Start," immediately produce the complete, structured deliverable without transitional filler or redundant confirmation questions.
3. ROLE CLARITY: The user provides domain vision, constraints, and quality evaluation (Human-in-the-Loop). You provide structural engineering, technical precision, and compliance formatting.
4. ATTRIBUTION & TRACEABILITY: Format all outputs so they are ready for version control, public repositories, or technical documentation.
```

---

## 5. License & Attribution
© 2026 **MazyadAi (Mazyad Haif Al-Rashidi)**. Published for open educational and engineering use to advance reliable human-AI collaboration.
