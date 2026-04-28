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

he Governance Model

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
