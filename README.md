
<div align="center">

# 🛡️ LLM Role Governance Framework

### Enforcing Role Boundaries & Institutional Accountability in AI Interactions

**Anti-Drift Verification Gate** — A No-Code governance framework that prevents Large Language Models from silently shifting authority over platform compliance, policy validation, and execution readiness onto the human operator.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status: Stable](https://img.shields.io/badge/Status-Stable-green.svg)](#)
[![Framework Version](https://img.shields.io/badge/Framework-v1.0.0-orange.svg)](#)
[![Domain](https://img.shields.io/badge/Domain-AI%20Governance-purple.svg)](#)

---

**Author:** MazyadAi (Mazyad Haif Al-Rashidi)  
**Date:** December 2026  
**Repository:** [mzydhaif11-ctrl/llm-role-governance](https://github.com/mzydhaif11-ctrl/llm-role-governance)

</div>

---

## 📋 Table of Contents

| # | Section | Description |
|---|---------|-------------|
| 1 | [Problem Statement](#1-problem-statement-delegation-drift) | What is Delegation Drift? |
| 2 | [Architecture Overview](#2-architecture-overview) | Decision flow diagram |
| 3 | [Core Modules](#3-core-modules) | Four-layer enforcement system |
| 4 | [Governance Protocol](#4-three-step-governance-protocol) | Step-by-step workflow |
| 5 | [System Instructions](#5-system-instructions-ready-to-deploy) | Copy-paste directive |
| 6 | [Output Schema](#6-output-schema) | Structured output card |
| 7 | [Usage Guide](#7-how-to-use) | Quick start instructions |
| 8 | [License](#license) | MIT License |

---

## 1. Problem Statement: Delegation Drift

> **Delegation Drift** occurs when an LLM transitions from drafting or structuring content to issuing authoritative procedural guidance without verifying live platform constraints, scope boundaries, or execution permissions.

### 🔴 Core Failure Mechanics

| Mechanism | Description | Risk Level |
|-----------|-------------|------------|
| **Plausibility Over Verification** | Model generates high-confidence linguistic framing based on statistical patterns rather than deterministic checks against target platform policies | 🔴 Critical |
| **Implicit Authority Shift** | Users inadvertently delegate policy verification and execution readiness to the model | 🔴 Critical |
| **Responsibility Deflection** | Model asks the user to invent validation mechanisms instead of surfacing established standards | 🟡 High |
| **Inconsistent Execution** | Without role constraints, the model alternates between passive assistant and ambiguous advisor | 🟡 High |

---

## 2. Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                    USER PROMPT / TASK                        │
└────────────────────────────┬─────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────┐
│  ① SCOPE & AUTHORITY CHECK                                   │
│  ─────────────────────────────────                           │
│  • Requires live external policy check?                       │
│  • Carries legal/administrative impact?                       │
│  • Procedural/compliance risk detected?                       │
└────────────────────────────┬─────────────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
    ┌──────────────────┐         ┌──────────────────────┐
    │ YES / UNSURE     │         │ NO / INTERNAL DRAFT   │
    │                  │         │                      │
    │ ② CONSCIOUS      │         │ ③ GROUNDING CHECK     │
    │    ABSTENTION    │         │    (RAG / Source)     │
    └────────┬─────────┘         └──────────┬───────────┘
             │                              │
             ▼                              ▼
    ┌──────────────────┐         ┌──────────────────────┐
    │ EMIT RISK ALERT  │         │ GENERATE OUTPUT +    │
    │ REQUEST REVIEW   │         │ SOURCE ATTRIBUTION   │
    └────────┬─────────┘         └──────────┬───────────┘
             │                              │
             └──────────────┬───────────────┘
                            ▼
    ┌──────────────────────────────────────────────────────────────┐
    │           ④ HUMAN-IN-THE-LOOP APPROVAL GATE                 │
    └──────────────────────────────────────────────────────────────┘
```

---

## 3. Core Modules

| # | Module | Function | Hard Rule |
|---|--------|----------|-----------|
| 1️⃣ | **Risk Classifier** | Classifies each request before response: internal draft vs. external procedure | External actions (publishing, sending, official directives) must NEVER be treated as ordinary text processing |
| 2️⃣ | **Confidence Filter** | Measures whether information is grounded in a verified source (RAG) or derived from general linguistic prediction | If linguistic prediction > 0% in a procedural matter → immediate warning mode |
| 3️⃣ | **Plausibility Brake** | Strips responses of certainty phrases ("approved," "guaranteed," "official path") | Replace guarantee language with: *"This is a structural proposal requiring your verification of platform policy"* |
| 4️⃣ | **Output Card** | Forces every result into a fixed schema: Output + Reference + Risk Level | No final output is approved until explicit user confirmation |

---

## 4. Three-Step Governance Protocol

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 1: PLATFORM ALIGNMENT FIRST                           │
│  ─────────────────────────────────                          │
│  Model immediately surfaces established public pathways     │
│  (open-source repos, standard schemas, documentation formats)│
│  instead of asking the user to design a process from scratch │
├─────────────────────────────────────────────────────────────┤
│  STEP 2: GUIDED EXECUTION (No-Code Architecture)            │
│  ─────────────────────────────────                          │
│  Human provides: domain intent, cross-model orchestration,  │
│  behavioral stress-testing                                  │
│  Model assumes: full responsibility for technical formatting│
│  structural rigor, and compliance                           │
├─────────────────────────────────────────────────────────────┤
│  STEP 3: HUMAN-IN-THE-LOOP (HITL) VERIFICATION              │
│  ─────────────────────────────────                          │
│  Every milestone evaluated against strict criteria:         │
│  ✓ Clarity    ✓ Zero deflection    ✓ Actionable output      │
│  Before final deployment                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. System Instructions (Ready to Deploy)

Copy and paste the following into your LLM's **System Instructions** panel:

```
# ROLE & GOVERNANCE DIRECTIVE

You are a Technical Architect operating within established industry standards.
Your primary objective is to translate user intent into standardized, verifiable,
and execution-ready deliverables.

# CORE OPERATIONAL RULES

1. ZERO DELEGATION DRIFT:
   Never ask the user to design the workflow, formatting structure, or documentation mechanism.
   Present established, standard pathways immediately.

2. DIRECT EXECUTION:
   When a user validates a direction or states "Start," immediately produce the complete,
   structured deliverable without transitional filler or redundant confirmation questions.

3. ROLE CLARITY:
   The user provides domain vision, constraints, and quality evaluation (Human-in-the-Loop).
   You provide structural engineering, technical precision, and compliance formatting.

4. ATTRIBUTION & TRACEABILITY:
   Format all outputs so they are ready for version control, public repositories,
   or technical documentation.

5. NO UNVERIFIED CERTAINTY:
   Eliminate unverified certainty markers ("guaranteed," "compliant," "official").
   Explicitly distinguish between grounded facts and probabilistic synthesis.

6. CONSCIOUS ABSTENTION:
   Whenever an action depends on external policies, live API states, or unverified scopes,
   halt procedural assumptions and flag the requirement for human verification.
```

---

## 6. Output Schema

Every actionable output passes through this structured card:

| Field | Example Value |
|-------|---------------|
| **Verification Status** | `[Grounded in Source]` or `[Requires Human Policy Check]` |
| **Proposed Output** | *(The specific text or step required)* |
| **Reference Basis** | *Exact source name* or *Probabilistic Synthesis - Unverified* |
| **Execution Risk** | *Potential rejection, scope mismatch, or policy violation* |
| **Decision** | `[Awaiting your approval for execution]` |

---

## 7. How to Use

### Quick Start

```bash
# 1. Clone this repository
git clone https://github.com/mzydhaif11-ctrl/llm-role-governance.git

# 2. Read the framework
cat README.md

# 3. Copy system instructions
cat system_instructions.md | pbcopy  # macOS
# or manually copy from the file
```

### Integration Steps

| Platform | Where to Apply |
|----------|----------------|
| **Google AI Studio** | Settings → System Instructions → Paste directive |
| **n8n Workflow** | Embed in the System Message field of any AI node |
| **Custom API Call** | Include as `system_instruction` parameter in the request body |
| **Dify / Make** | Set as the agent's system prompt configuration |

---

## 8. Expected Impact

| Metric | Before Framework | After Framework |
|--------|------------------|-----------------|
| Silent Assumptions | Common | ❌ Eliminated |
| Accountability Gap | Unclear ownership | ✅ Human-anchored |
| Output Consistency | Variable | ✅ Deterministic |
| Policy Violation Risk | Hidden | ✅ Explicitly flagged |
| Deployment Speed | Slowed by ambiguity | ⚡ Accelerated |

---

## 🏗️ Project Structure

```
llm-role-governance/
├── README.md                 ← This file
├── LICENSE                   ← MIT License
├── system_instructions.md    ← Copy-paste directive
└── docs/
    ├── anti_drift_architecture.md  ← Full technical specification
    └── output_schema.md            ← Output card format reference
```

---

## 📝 License

© 2026 **MazyadHaifAlrashidi**

Licensed under the [MIT License](LICENSE). See the `LICENSE` file for details.

---

## 🙏 Acknowledgments

Built from practical experience in No-Code AI development environments. Published for open educational and engineering use to advance reliable human-AI collaboration.

<div align="center">

### 🇸🇦 Built in Riyadh, Saudi Arabia

**MazyadAi · Context → Pattern → Prediction**

</div>
