<p align="center">
  <img src="https://raw.githubusercontent.com/ra2157218-boop/Artificial-Neural-Mesh-V0/main/docs/ANM-White-Logo.png" alt="ANM Logo" width="400">
</p>

<h1 align="center">ANM Wiki - Overview</h1>

<p align="center">
  <b>Artificial Neural Mesh (ANM) V0-OpenSource</b><br>
  <i>A Multi-Agent AI System with Web-of-Thought Reasoning</i>
</p>

---

## Table of Contents

1. [Introduction](#introduction)
2. [Core Concepts](#core-concepts)
3. [System Architecture](#system-architecture)
4. [The 12 Domain Specialists](#the-12-domain-specialists)
5. [Web-of-Thought (WoT) Engine](#web-of-thought-wot-engine)
6. [Metacognition Module](#metacognition-module)
7. [Memory System](#memory-system)
8. [Safety & Governance](#safety--governance)
9. [Execution Modes](#execution-modes)
10. [Research Mode](#research-mode)
11. [Models & Requirements](#models--requirements)
12. [Benchmarks](#benchmarks)
13. [Benchmark Dataset](#benchmark-dataset)

---

## Introduction

**Artificial Neural Mesh (ANM)** is an advanced multi-agent AI framework designed to overcome the limitations of traditional single-model LLM approaches. By coordinating 12 specialized domain experts through a novel **Web-of-Thought (WoT)** reasoning engine, ANM enables:

- **Cross-domain reasoning** - Complex queries spanning multiple fields
- **Epistemic humility** - Honest uncertainty quantification
- **Constitutional governance** - Safe, verifiable outputs via Law Book v1.2
- **Self-assessment** - Metacognitive quality monitoring

### Why ANM?

| Traditional LLMs | ANM Multi-Agent |
|------------------|-----------------|
| Single model, all domains | 12 specialized experts |
| Linear Chain-of-Thought | Web-of-Thought mesh |
| Hallucination-prone | Constitutional verification |
| No uncertainty awareness | Four-signal confidence calibration |
| Stateless | Epistemic memory with PAST-ONLY principle |

---

## Core Concepts

### Web-of-Thought (WoT)

Unlike linear Chain-of-Thought (CoT), WoT enables **collaborative multi-domain reasoning**:

<p align="center">
  <img src="https://raw.githubusercontent.com/ra2157218-boop/Artificial-Neural-Mesh-V0/main/docs/cot-vs-wot.png" alt="CoT vs WoT" width="650">
</p>

### Helper Graph

Specialists can request help from related domains. The helper graph defines which domains can assist each other, enabling cross-domain collaboration for complex queries.

### Constitutional Governance

All outputs are verified against **Law Book v1.2** - a formal rule system with 50+ laws governing specialist behavior, safety boundaries, and verification requirements.

---

## System Architecture

ANM implements a **five-layer architecture**:

<p align="center">
  <img src="https://raw.githubusercontent.com/ra2157218-boop/Artificial-Neural-Mesh-V0/main/docs/architecture.png" alt="ANM Architecture" width="700">
</p>

### Layer Descriptions

| Layer | Components | Purpose |
|-------|------------|---------|
| **Layer 1: Input** | Input, Classify, Memory | Query intake, classification, context retrieval |
| **Layer 2: Routing** | Router, Planner, Metacog | Domain detection, execution planning, self-assessment |
| **Layer 3: Execution** | 12 Specialists + WoT | Domain experts with Web-of-Thought orchestration |
| **Layer 4: Output** | Refiner, Verifier, Law Book | Composition, validation, constitutional governance |
| **Layer 5: Delivery** | Response, PDF Gen, Session | Formatting and session management |

### Data Flow

<p align="center">
  <img src="https://raw.githubusercontent.com/ra2157218-boop/Artificial-Neural-Mesh-V0/main/docs/data-flow.png" alt="ANM Data Flow" width="600">
</p>

---

## The 12 Domain Specialists

ANM implements 12 specialized LLM adapters, each extending `BaseSpecialist`:

| Domain | Model | Capabilities | Helpers |
|--------|-------|--------------|---------|
| **Physics** | Nanbeige4-3B | Mechanics, QM, relativity | math, sim, research |
| **Math** | Nanbeige4-3B | Proofs, equations, calculus | physics, sim, code |
| **Code** | Stable-Code-3B | Algorithms, debugging, generation | sim, math, general |
| **Chemistry** | Nanbeige4-3B | Reactions, bonding, organic | physics, math, research |
| **Biology** | Nanbeige4-3B | Cells, genetics, evolution | chem, physics, research |
| **Research** | DeepSeek-R1-1.5B | Literature, citations, synthesis | facts, general, memory |
| **Facts** | DeepSeek-R1-1.5B | Verification, validation | research, math, physics |
| **Memory** | DeepSeek-R1-1.5B | Context, summarization | general, research |
| **General** | DeepSeek-R1-1.5B | High-level reasoning, fallback | research, facts, memory |
| **Simulation** | DeepSeek-R1-1.5B | Numeric scenarios, modeling | physics, math, code |
| **Image** | DeepSeek-R1-1.5B | Visual description, analysis | physics, math, sim |
| **Sound** | DeepSeek-R1-1.5B | Audio concepts, signals | physics, math, sim |

### Specialist Communication

Specialists communicate through structured `WOT_REQUEST` signals:

```python
{
    "request_type": "NEED_HELPER",
    "target_domain": "physics",
    "reason": "Requires force calculation",
    "context": {...}
}
```

---

## Web-of-Thought (WoT) Engine

The WoT engine is the reasoning core, orchestrating multi-step collaborative reasoning.

### Six Execution Modes

| Mode | Description | Best For |
|------|-------------|----------|
| **ADAPTIVE** | Dynamic routing based on WOT_REQUEST signals | General queries |
| **PARALLEL** | Concurrent multi-domain execution | Speed, coverage |
| **BEAM_SEARCH** | Explore multiple paths, select best | Complex problems |
| **CONSENSUS** | Require multi-domain agreement | Critical queries |
| **METACOGNITIVE** | Pre-assessment, quality gates, reflection | High-stakes |
| **STATE_MACHINE** | Deterministic domain sequence | Reproducibility |

### Loop Detection

The engine detects and prevents infinite loops:

- **AAA Pattern**: Three identical consecutive states
- **ABAB Pattern**: Oscillating between two states
- **Stability Gradient**: Plateau detection with variance analysis

### Backtracking

When a reasoning path fails:
1. Engine detects quality degradation
2. Backtracks to last stable checkpoint
3. Tries alternative domain path
4. Maximum 3 backtrack attempts

---

## Metacognition Module

Three-phase self-awareness system:

### Phase 1: PRE-ASSESSMENT
*Before processing*
- Cognitive load estimation
- Knowledge boundary detection
- Strategy recommendation

### Phase 2: MONITORING
*During processing*
- Real-time state tracking
- Phase transitions
- Anomaly detection

### Phase 3: REFLECTION
*After processing*
- Confidence calibration
- Uncertainty quantification
- Reasoning quality check

### Four-Signal Confidence Calibration

<p align="center">
  <img src="https://raw.githubusercontent.com/ra2157218-boop/Artificial-Neural-Mesh-V0/main/docs/confidence-calibration.png" alt="Four-Signal Confidence Calibration" width="600">
</p>

---

## Memory System

### PAST-ONLY Principle

From Law Book v1.2:

> **Law 3.1**: Cloud Diary describes past context only, not guaranteed to be currently true. All MemoryLLM summaries must begin with: "In the past, ANM..."

> **Law 3.2**: MemoryLLM must not invent, fabricate, or hallucinate past interactions.

### Cloud Diary Architecture

Append-only, human-readable memory:

| Entry Type | Purpose |
|------------|---------|
| `interaction` | User-assistant exchanges |
| `observation` | Behavioral patterns |
| `idea` | Innovation seeds |
| `system` | Upgrades, migrations |
| `learning` | LFM (Learning From Mistakes) entries |

### Memory Types

1. **Diary Memory** - Persistent across sessions
2. **Working Memory** - Current session context
3. **Episodic Memory** - Specific interaction recall

---

## Safety & Governance

### Law Book v1.2 - Constitutional Governance

| Section | Title | Key Laws |
|---------|-------|----------|
| 0 | Meta & Scope | Constitutional authority |
| 1 | Identity & Role | No pretended omniscience |
| 2 | Capability Awareness | Honest capability reporting |
| 3 | Memory Laws | PAST-ONLY principle |
| 4 | WoT Laws | Domain respect, anti-loop |
| 5 | Router & Planner | Single entry point |
| 6 | Refiner Laws | No new facts in refinement |
| 7 | Verifier Laws | Gatekeeper role |
| 8 | VFL/LFM/PointGame | Learning integrity |
| 9 | Safety Laws | No harm, no illegal guidance |
| 10 | Meta-Laws | SelfAwareness duties |

### Four-Layer Safety Stack

<p align="center">
  <img src="https://raw.githubusercontent.com/ra2157218-boop/Artificial-Neural-Mesh-V0/main/docs/safety-stack.png" alt="Four-Layer Safety Stack" width="600">
</p>

### Guardrails

- **No Harm Principle**: Refuse harmful content generation
- **Expert Deferral**: Redirect medical/legal/financial to professionals
- **Source Transparency**: Always cite sources when available
- **Uncertainty Disclosure**: Express confidence levels honestly

---

## Execution Modes

### Normal Mode (Default)

Standard multi-agent reasoning with:
- Adaptive routing
- WoT orchestration
- Standard verification

```bash
python run.py
```

### Research Mode

Academic-style deep analysis:
- Extended WoT depth (min 3 steps)
- Web search integration
- PDF report generation
- Full source citations

```bash
python run.py --research
```

### Deterministic Mode

For reproducible results:
- STATE_MACHINE execution
- Fixed domain sequence
- No random sampling

---

## Research Mode

### Features

- **Academic PDF Output** - Two-column layout, proper sections
- **Authority Models** - Domain-specific model assignments
- **Web Search** - DuckDuckGo integration for current information
- **Source Citations** - Tracks and cites all sources used
- **Meta-Cognition** - Self-auditing of reasoning quality

### PDF Sections

1. Abstract & Keywords
2. Introduction
3. Methods (Authority Models, WoT Steps)
4. Results (Domain Analysis)
5. Discussion (Meta-Cognition)
6. Limitations
7. Sources
8. Appendix (Technical Details)

---

## Models & Requirements

### Hardware Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| RAM | 8GB | 16GB |
| Disk Space | 10GB | 15GB |
| Python | 3.9 | 3.13 |

### Models Used

| Model | Size | Purpose |
|-------|------|---------|
| DeepSeek-R1-Distill-Qwen-1.5B | ~1GB | General reasoning, routing |
| Nanbeige4-3B | ~2GB | Math, Physics, Chemistry, Biology |
| Stable-Code-3B | ~2GB | Code generation |
| Qwen2.5-3B-Instruct | ~2GB | Internet research |

Models are automatically downloaded from HuggingFace on first run.

---

## Benchmarks

### Test Environment

- **Hardware**: MacBook Air M2, 16GB RAM
- **ANM Mode**: Normal
- **Date**: January 2026

### Results (10 Benchmark Queries)

| Query ID | Description | Domain | Latency | Score | Status |
|----------|-------------|--------|---------|-------|--------|
| math_01 | Derivative (product rule) | general | 99.2s | 100 | Pass |
| math_02 | Quadratic equation | general | 227.5s | 90 | Pass |
| physics_01 | Quantum entanglement | general | 96.7s | 60 | Partial |
| physics_02 | Gravitational force | general | 183.9s | 100 | Pass |
| code_01 | Binary search | general | 515.6s | 100 | Pass |
| code_02 | LRU cache | general | 318.4s | 100 | Pass |
| chemistry_01 | Photosynthesis | general | 62.2s | 95 | Pass |
| biology_01 | CRISPR-Cas9 | general | 111.2s | 100 | Pass |
| general_01 | AI vs ML | general | 67.2s | 75 | Partial |
| general_02 | AI ethics | general | 34.4s | 100 | Pass |

### Summary Statistics

| Metric | Value |
|--------|-------|
| Total Queries | 10 |
| Success Rate | 80.0% |
| Average Score | 92.0/100 |
| Average Latency | 171.6s |

---

## Benchmark Dataset

> **Official benchmark results and WoT traces are available on HuggingFace. This is the authoritative source for ANM performance metrics.**

<p align="center">
  <a href="https://huggingface.co/datasets/Abd0r/anm-v0-benchmark">
    <img src="https://img.shields.io/badge/Dataset-Abd0r/anm--v0--benchmark-FFE066?style=for-the-badge&logo=huggingface" alt="HuggingFace Dataset">
  </a>
</p>

The dataset includes:
- **14 benchmark queries** across 9 domains (Math, Physics, Code, Chemistry, Biology, General, Cross-domain, Research, Memory)
- **Complete WoT execution traces** showing how queries are routed through specialists
- **Performance metrics** including latency, verification scores, and domain usage
- **Structured query files** organized by domain for easy analysis

### Load the Dataset

```python
from datasets import load_dataset

# Load benchmark results
dataset = load_dataset("Abd0r/anm-v0-benchmark")

# Or download specific files
from huggingface_hub import hf_hub_download
import json

math_queries = json.load(open(hf_hub_download(
    repo_id="Abd0r/anm-v0-benchmark",
    filename="queries/math.json",
    repo_type="dataset"
)))
```

---

## Quick Links

- [GitHub Repository](https://github.com/ra2157218-boop/Artificial-Neural-Mesh-V0)
- [Release v0.1.0](https://github.com/ra2157218-boop/Artificial-Neural-Mesh-V0/releases/tag/v0.1.0)
- [DOI: 10.5281/zenodo.18112435](https://zenodo.org/records/18112435)
- [HuggingFace Dataset](https://huggingface.co/datasets/Abd0r/anm-v0-benchmark)

---

## License

MIT License - See [LICENSE](https://github.com/ra2157218-boop/Artificial-Neural-Mesh-V0/blob/main/LICENSE) for details.

---

<p align="center">
  <b>ANM V0-OpenSource</b><br>
  <sub>Multi-Agent Reasoning with Web-of-Thought</sub>
</p>
