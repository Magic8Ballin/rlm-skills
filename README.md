# RLM Skills Suite

> **Recursive Language Models:** A paradigm shift for processing arbitrarily long contexts.

This skill suite teaches agents to think recursively — treating massive inputs as environments to explore, not data to consume.

---

## The Core Insight

Traditional LLM:
```
Prompt → Stuff it all in context → Hope it works → Context Rot → Failure
```

RLM Approach:
```
Prompt → Store as environment → Probe structure → Delegate to sub-queries → Aggregate → Success
```

**Result:** 91% accuracy on 11M+ token tasks where SOTA models score 0%.

---

## Skills Overview

| Skill | File | Purpose |
|-------|------|---------|
| **Orchestrator** | `rlm-orchestrator/SKILL.md` | Master strategy — plans reconnaissance, spawns sub-agents, aggregates results |
| **Context Scout** | `rlm-context-scout/SKILL.md` | Reconnaissance — probes, filters, and maps data without reading it |
| **REPL Environment** | `rlm-repl-environment/SKILL.md` | Technical execution — code patterns, llm_query usage, answer signaling |
| **Context Rot Detector** | `rlm-context-rot-detector/SKILL.md` | Self-monitoring — detects quality degradation, triggers protective measures |

---

## The Skill Loop

These skills reference each other to create persistent awareness:

```
┌─────────────────────────────────────────────────────────────┐
│  rlm-orchestrator (Strategy)                                │
│       ↓                                                     │
│  rlm-context-scout (Reconnaissance)                         │
│       ↓                                                     │
│  rlm-repl-environment (Execution)                           │
│       ↓                                                     │
│  rlm-context-rot-detector (Monitoring)                      │
│       ↓                                                     │
│  ↺ Loop back to orchestrator with full understanding        │
└─────────────────────────────────────────────────────────────┘
```

**Why the loop matters:** When reading prompts linearly, early information fades as you process later content. The loop reinforces key concepts and connects end to beginning.

---

## When to Use These Skills

| Scenario | Which Skill(s) |
|----------|----------------|
| **Large context (50K+ tokens)** | Start with Orchestrator |
| **Multi-hop reasoning** | Orchestrator → Scout → REPL |
| **Information extraction from massive docs** | Scout → REPL |
| **Quality seems to be degrading** | Context Rot Detector |
| **Debugging with no progress** | Context Rot Detector |

---

## Quick Start

1. **Read the Orchestrator** — Understand the paradigm shift
2. **Reference Scout** — When you need reconnaissance techniques
3. **Reference REPL** — When writing the actual code
4. **Always monitor** — Context Rot Detector is always active in background

---

## Key Concepts

### Context is an Environment
Don't read 10M tokens. Store them, probe the structure, find relevant chunks, process those.

### The Mini-Model Economy
- **Manager (GPT-5 class):** Strategic decisions, synthesis
- **Subcommittees (smaller models):** Per-chunk processing

### llm_query() is Your Superpower
Recursively invoke sub-LMs on focused chunks. Each call handles ~500K chars with full attention.

### Fresh Beats Polluted
When context is degraded after failed attempts, a fresh session often immediately sees the solution.

---

## Source

Based on the MIT research paper: *"Recursive Language Models"* (arXiv:2512.24601)

Key insight: *"By treating the prompt as an environment that the LLM explores through code execution and recursive sub-LM calls, we enable reasoning at scales previously thought impossible."*

---

## Integration Example

```python
# When you detect a massive context task:

# 1. Check size
if len(context) > 50000:
    # See: skills/rlm-orchestrator/SKILL.md
    
    # 2. Reconnaissance
    # See: skills/rlm-context-scout/SKILL.md
    print(f"Context length: {len(context)}")
    # ... probe structure ...
    
    # 3. Decompose and delegate
    # See: skills/rlm-repl-environment/SKILL.md
    for chunk in chunks:
        result = llm_query(f"Process: {chunk}")
    
    # 4. Monitor for rot
    # See: skills/rlm-context-rot-detector/SKILL.md
    # If symptoms detected, escalate

# 5. Signal completion
FINAL(answer)
```

---

*Think recursively. The impossible becomes possible.*
