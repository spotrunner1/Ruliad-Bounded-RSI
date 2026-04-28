# Ruliad-Bounded-RSI
# 🌀 Ruliad: Bounded Recursive Self-Improvement (RSI) Blueprint

A framework for safe, compounding AI self-improvement loops.**

This repository contains a production-ready blueprint for translating the theory of recursive self-improvement into a bounded, deterministic engineering practice. It focuses on the "Meta Agent / Task Agent" split to ensure that AI systems improve their performance without sacrificing stability or safety.



🚀 The Core Philosophy

Optimization is a data engineering problem, not a modeling problem. We follow three iron laws:

1.  **The Karpathy Triplet:** Every loop must have exactly one **Editable Surface**, one **Fixed Metric**, and one **Time Budget**.
2.  **Trace-First Improvement:** Traces are the substrate of progress. Without reasoning and tool logs, optimization is just blind mutation.
3.  **The Meta/Task Split:** Never ask a production agent to fix itself. Use a Meta Agent to analyze the traces of a Task Agent.

🏗️ System Architecture

The architecture is built on a "Harness-First" approach, ensuring the evaluation environment exists before the optimization begins.

The Governance Model

| Role | Responsibility |
| :--- | :--- |
| **Human Steward** | Defines success metrics and approves promotions to production. |
| **Task Agent** | Performs domain work (Research, Planning, Generation). |
| **Meta Agent** | Diagnoses failure modes and proposes harness/policy changes. |
| **Eval Substrate** | Computes scores and detects regressions deterministically. |

🛡️ Safety & "No-Fly Zones"

To prevent "hallucinated optimization," certain surfaces are strictly prohibited from autonomous editing:
* **Prohibited:** Deployment scripts, Auth/Security rules, Billing flows, and Compliance logic.
* **Allowed Early:** Ranking weights, prompt routing, and memory compaction heuristics.

📅 Implementation Roadmap

- [ ] **Phase 1:** Measurable Research Discipline (Watchtower packet scoring).
- [ ] **Phase 2:** Memory & Routing Optimization (Context window compaction).
- [ ] **Phase 3:** Bounded Production Optimization (Architect & Turbo routing).

---
*Inspired by the AutoResearch Framework.*


"Standard for Agentic Evaluation and Memory Governance."** Most open-source agent projects fail because they are "black boxes"—this blueprint provides the "glass box" architecture that developers crave.

# 🌀 The "Micro-Packet" Eval Standard
### A Framework for Bounded Recursive Self-Improvement

This repository defines a standard for building AI agents that don't just "chat," but **reason, self-correct, and compound knowledge** using a strict evaluation harness. 

## 💡 The Core Generalization
Instead of building agents that produce long, monolithic reports, this framework mandates the **Micro-Packet**. A Micro-Packet is a single, atomic unit of intelligence containing:
1. **One Claim:** What did the AI find?
2. **One Recommendation:** What should the human/system do next?
3. **Explicit Evidence:** Traces and citations that prove the claim.
4. **Multi-Axis Scores:** A deterministic grade for the packet's quality.

---

## 🏗️ Generalized Repository Structure

To make this useful for *any* developer (not just Ruliad), provide these generalized files:

### 1. `SPEC_MicroPacket.md`
Define the "Atomic Unit of Reasoning."
* **Why:** It forces LLMs to be concise.
* **Fields:** `claim`, `evidence_links`, `recommendation`, `confidence_score`, and `metadata`.

### 2. `CORE_Scoring_Rubric.json`
A universal scoring logic that works for Research, Coding, or Support agents.
* **Grounding (30%):** Does the claim match the citations?
* **Actionability (20%):** Is the recommendation a "verb" or just a "vibe"?
* **Novelty (20%):** Is this new info or a duplicate of previous memory?
* **Alignment (30%):** Does this follow the project’s specific "Policy Layer"?

### 3. `The_Loop.py` (The Engine)
A boilerplate script that demonstrates the recursive cycle:
1. **Fetch Context** (from a Vector DB or API).
2. **Generate Candidates** (3 variations of a Micro-Packet).
3. **Score & Filter** (The Eval Scorer).
4. **Commit to Ledger** (The append-only history).
5. **Promote to Memory** (If the score is > 0.85).

---

🛠️ Implementation Files to Provide

| File Name | Purpose | Value for Others |
| :--- | :--- | :--- |
| `eval_harness.py` | A "Model-as-a-Judge" implementation. | Saves developers from writing their own scoring prompts. |
| `packet_ledger.schema.sql` | Database schema for the "Result Ledger." | Provides an audit trail for every AI "thought." |
| `policy_template.md` | A markdown file for "Agent Rules." | Teaches users how to create a "Policy Layer" (The `program.md`). |
| `visualizer.html` | A simple dashboard to see sub-scores. | Makes the AI's internal reasoning visible to humans. |

---

## 📢 Why This Matters to the OS Community

Solving the **"Agent Trust Gap."** Most people are afraid to let agents run autonomously. By providing this "Micro-Packet" architecture,
* **Auditability:** "I can see exactly why the agent made this choice."
* **Revertibility:** "I can delete one bad packet without breaking the whole system."
* **Compounding:** "The agent gets smarter because it only 'remembers' high-scoring packets."

### Suggested Repo Bio:
> "A modular framework for building agents that reason in auditable 'micro-packets.' Turn your LLM into a self-improving researcher with fixed evaluation harnesses and memory promotion loops."
