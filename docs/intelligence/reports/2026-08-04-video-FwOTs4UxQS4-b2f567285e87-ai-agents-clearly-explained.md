---
title: "AI Agents, Clearly Explained"
type: research-report
created: "2026-08-04"
skill: og-res-video-yt
video_id: "FwOTs4UxQS4"
request_id: "FwOTs4UxQS4-b2f567285e87"
start_seconds: 0
source_url: "https://www.youtube.com/watch?v=FwOTs4UxQS4"
source_channel: "Jeff Su"
vault_topic: "agentic-workflows"
aios_relevance: "HIGH"
---

# AI Agents, Clearly Explained

**Source:** [Jeff Su](https://www.youtube.com/watch?v=FwOTs4UxQS4)<br>
**Video ID:** `FwOTs4UxQS4`<br>
**Vault topic:** `agentic-workflows`<br>
**AIOS relevance:** HIGH

The single architectural threshold between AI workflow and AI agent is whether a human or an LLM holds the decision-making role over control logic. The ReAct pattern (reason + act) operationalises this: the agent selects tools, observes interim results, and iterates autonomously—removing the human from the control loop while keeping them at the goal-setting layer.

### Placement

- Primary: agentic-workflows — The transcript's entire structure is the LLM→workflow→agent ladder; findings 1, 2, 3, and 5 map directly to what separates workflows from agents architecturally.
- Related: agent-tools — ReAct's 'act' component and tool selection are the operational expression of agent capability beyond base LLM passivity.
- Related: multi-agent-orchestration — The autonomous self-critique loop—a second LLM evaluating output until criteria are met—is a basic multi-agent orchestration pattern.

### Findings

- AI agent = LLM replaces human as decision maker; workflow = human programs the path.
- ReAct (reason + act) is the canonical agent configuration; all agents must reason and act.
- RAG is a workflow sub-pattern—retrieval before generation—not an agent capability per se.
- AI agents autonomously self-critique and iterate outputs until explicit quality criteria are met.
- LLMs are passive and cannot access proprietary data without tools or retrieval layers.

### AIOS Relevance: HIGH

Contradictions: The transcript compresses ReAct to 'reason + act', omitting the standard 'observe' step that closes the loop. Not a factual error—a deliberate pedagogical compression—but the observe step is load-bearing for AIOS agent design and should not be elided in implementation.

### Prompt Improvements

- When classifying a task as workflow vs agent, test: must the LLM choose between paths, or execute a fixed sequence? Path-selection requires agent configuration; fixed sequences are workflows—treat them differently at design time.
- For output quality, design critique-then-iterate as a first-class agent step: spawn a second LLM to evaluate against explicit, enumerated criteria and loop until all pass, rather than leaving quality assessment to the human or to implicit prompt tone.

### Full Analysis

The transcript delivers a rigorous-yet-accessible three-level ladder—LLM, workflow, agent—that maps cleanly onto AIOS architectural decisions. Its sharpest contribution is the definitional boundary: a workflow is a predefined path with a human as control-logic author; an agent promotes the LLM into that decision-making role. The single substitution of human → LLM at the control layer is the architectural inflection point, and everything else follows from it.

The ReAct framework—reason, act, observe, iterate—surfaces as the canonical agent pattern. For AIOS agent design this maps directly to autopilot mode: Phil sets the goal and quality criteria; the agent selects tools, reasons about approach, acts, observes interim results, and iterates autonomously. Agents built without explicit reason-act-observe cycles tend to collapse back into brittle, hardcoded workflows that fail on novel inputs.

The autonomous self-critique loop is a practically important AIOS pattern: rather than a human iterating on prompts after unsatisfactory output, the agent spawns a second LLM to evaluate the draft against explicit criteria and loops until they are satisfied. This is multi-agent orchestration in its minimal form. The key design implication is that quality criteria must be encoded explicitly and discretely—not left implicit in system prompt tone—so the critique LLM has a determinate exit condition.

RAG is correctly demystified as a retrieval-before-generation workflow sub-pattern. It can live inside both workflows and agents depending on who controls the decision logic; conflating RAG with agent capability is a frequent design error that leads to over-engineering pipelines that don't actually need autonomous reasoning.

For AIOS system building, the headline takeaway is goal-level human involvement versus path-level agent autonomy. Phil's role is goal-setting and criteria definition; the agent handles tool selection, path reasoning, and iteration. This aligns with the autopilot-copilot distinction in the OS and reinforces that the right place to invest human judgment is in specifying the outcome standard, not in programming the steps.


## Vault Capture

**Status:** failed
**Error:** vault working tree not clean; aborting
