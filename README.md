# Distributed Cognitive Load and Mentor-Guided Cohort Architecture (DCL-MCA)

**Version:** 6.1 (Systems Specification & Experimental Evaluation Framework)  
**Document:** [Download the Full Concept Paper (PDF)](./DCL-MCA_Concept_Paper_v6.1.pdf)

---

## Overview

**Distributed Cognitive Load and Mentor-Guided Cohort Architecture (DCL-MCA)** is an architectural and experimental systems proposal exploring what happens when a persistent cohort of Small Language Models (SLMs, 3B–8B parameters) operates continuously over extended horizons inside a deterministic software harness.

Rather than focusing on single-turn prompt optimization or scaling parameter counts, DCL-MCA addresses a core organizational question: **Can a group of individually bounded language models develop measurable behavioral differentiation, shared terminology, and longitudinal cognitive stability through persistent interaction, bounded episodic memory, and frozen supervisory oversight?**

---

## Core Architectural Principles

1. **Deterministic Harness Offloading:** Memory pagination, index roll-ups, token budgets (`P_max`), and cyclic leadership rotation are enforced strictly by an external deterministic software harness—eliminating instruction-following fatigue in small models.
2. **Bounded Episodic Diaries & `PEEK`/`POKE` Memory Primitives:** Each instance writes append-only records (`POKE`) to context-window-sized diary volumes (`1 Vol ≤ 1 Context Window`), executes **Sliding-Overlap Page-Turns** to prevent context saturation without amnesia, and retrieves historical records via provenance-tagged (`[PROV: ...]`) hybrid search and ephemeral `PEEK` queries.
3. **Staged Peer Reasoning:** Instances generate **Private Drafts** independently before unlocking scratchpads for a **Shared Cross-Audit**, preventing premature convergence and correlated groupthink.
4. **Fixed Cyclic Cohort Lead & Active Dissent Verification:** Synthesis leadership rotates on a strict, fixed schedule. Overruled minority objections are preserved as active verification test conditions before task closure and tracked via standardized `[TAG: ...]` counters (triggering Mentor review after 3 unresolved cycles).
5. **Frozen Mentor Bridge & Warm-Standby Failover:** A non-self-updating Mentor instance guides goal assimilation via all-hands broadcasts, translates internal shorthand (`[NEW_SYM = "..."]`), and cannot alter individual or Group Diary history.
6. **Controlled Phased Adaptation:** Active-mode weights remain strictly immutable. During Rest/Housekeeping cycles, verified training traces are mixed into a normalized **50% Immutable Core / 30% Verified Era Milestones / 20% New Verified Examples** LoRA update pipeline gated by automated regression benchmarks and an isolated **Control Sentinel SLM**.

---

## Phased Experimental Roadmap

* **Phase I — Persistent Collective Behavior (Immutable Weights):** Evaluates whether bounded episodic memory, staged cross-audits, and fixed cyclic leadership produce measurable behavioral differentiation and stability with zero weight updates.
* **Phase II — Controlled Adaptation (LoRA Evolution):** Introduces scheduled Rest-Mode LoRA updates under the 50/30/20 anchor mix and compares outcomes against a four-condition baseline (*Day-1 Base SLM*, *Control Sentinel*, *Single Persistent Harnessed SLM*, and *Full Cohort*).
* **Phase III — Collective Differentiation (Heterogeneous Models):** Introduces distinct model families or checkpoints to evaluate reduction in correlated errors.

---

## Feedback & Discussion

This specification is open for technical critique from distributed-systems engineers, stateful-agent developers, and AI alignment researchers. 

**Open Build Question:** *If prototyping Phase I (4 immutable 7B SLMs + deterministic diary harness) on local workstation hardware, where would you simplify the orchestration state machine first?*

Feel free to open an **Issue** or start a **Discussion** in this repository with your thoughts.
