---
title: "AI Agents, Clearly Explained"
type: research-report
created: "2026-08-05"
skill: og-res-video-yt
video_id: "FwOTs4UxQS4"
request_id: "FwOTs4UxQS4-dbc335af5454"
start_seconds: 0
source_url: "https://www.youtube.com/watch?v=FwOTs4UxQS4"
source_channel: "Jeff Su"
vault_topic: "agentic-workflows"
aios_relevance: "HIGH"
lessons:
  - component: "autopilot-copilot-projects classification"
    lesson: "The workflow-vs-agent distinction maps precisely onto the AIOS copilot/autopilot framing: copilot projects have a human in the control logic; autopilot projects have an LLM in the control logic. The video's vocabulary ('control logic', 'decision maker') sharpens this distinction operationally."
    action: "Update the autopilot-copilot-projects wiki page to reference the workflow/agent control-logic distinction explicitly — it gives Phil a cleaner test for classifying any new project's autonomy level."
  - component: "verification-loops (self-critique iteration pattern)"
    lesson: "The autonomous critic-LLM loop is the agent equivalent of human trial-and-error prompt iteration: instead of Phil rewriting prompts until satisfied, the agent spins up a second LLM to evaluate output against criteria and repeats until criteria pass."
    action: "Codify a standard critic-LLM loop as the default quality gate in the verification-loops wiki topic — applicable to any AIOS skill that produces a substantial text or content deliverable."
---

# AI Agents, Clearly Explained

**Source:** [Jeff Su](https://www.youtube.com/watch?v=FwOTs4UxQS4)<br>
**Video ID:** `FwOTs4UxQS4`<br>
**Vault topic:** `agentic-workflows`<br>
**AIOS relevance:** HIGH

The only structural difference between an AI workflow and an AI agent is whether a human or an LLM occupies the decision-maker role in the control logic. Workflows follow human-defined paths; agents reason to determine their own path, act via tools, and self-iterate autonomously. The ReAct (Reason + Act) framework is the standard configuration for this.

### Placement

- Primary: agentic-workflows — Core video topic — the distinction between predefined AI workflows (human controls the logic) and agent-driven decision-making (LLM controls the logic).
- Related: agent-tools — Tools are the action layer in the ReAct framework; video covers tool selection as part of agent reasoning and the Reason+Act cycle.
- Related: verification-loops — The autonomous critic-LLM iteration loop is a concrete self-verification pattern: agent critiques its own output against criteria until they are met.

### Findings

- AI workflows follow human-defined predefined paths; agents replace the human decision-maker with an LLM.
- RAG is simply a workflow pattern enabling LLMs to look up information before responding — not a distinct architecture.
- The ReAct framework (Reason + Act) is the canonical AI agent configuration.
- Agents can autonomously iterate using a critic LLM to improve outputs until quality criteria are met.
- LLMs are passive and knowledge-limited; tools and agent control logic extend both constraints.

### AIOS Relevance: HIGH

### Lessons for AIOS

- autopilot-copilot-projects classification: The workflow-vs-agent distinction maps precisely onto the AIOS copilot/autopilot framing: copilot projects have a human in the control logic; autopilot projects have an LLM in the control logic. The video's vocabulary ('control logic', 'decision maker') sharpens this distinction operationally. — Update the autopilot-copilot-projects wiki page to reference the workflow/agent control-logic distinction explicitly — it gives Phil a cleaner test for classifying any new project's autonomy level.
- verification-loops (self-critique iteration pattern): The autonomous critic-LLM loop is the agent equivalent of human trial-and-error prompt iteration: instead of Phil rewriting prompts until satisfied, the agent spins up a second LLM to evaluate output against criteria and repeats until criteria pass. — Codify a standard critic-LLM loop as the default quality gate in the verification-loops wiki topic — applicable to any AIOS skill that produces a substantial text or content deliverable.

### Prompt Improvements

- AIOS prompts for workflow design tasks should ask the agent to explicitly classify whether the LLM or a human is the decision-maker in the control logic, so autonomy level is surfaced rather than left implicit. (transcript: “The one massive change that has to happen in order for this AI workflow to become an AI agent is for me, the human decision maker, to be replaced by an LLM.”)
- For any AIOS skill producing a substantial deliverable, the agent should be prompted to autonomously add a critic-LLM pass rather than waiting for Phil to manually iterate — encoding self-critique as the default loop. (transcript: “An AI agent will be able to do the same thing autonomously. In our example, the AI agent would autonomously add in another LM to critique its own output.”)

### Full Analysis

This video delivers a clean three-level taxonomy — LLMs, AI workflows, AI agents — aimed at non-technical practitioners. For AIOS, its value is not novelty but conceptual sharpness: it supplies a vocabulary that maps precisely onto design decisions being made every time a new AIOS skill or workflow is built.

The core definitional insight is that the only structural difference between a workflow and an agent is who occupies the decision-maker role in the control logic. In a workflow, a human writes every step, conditional, and tool call. In an agent, an LLM reasons that out in real time. The video makes this concrete by showing the same make.com automation first as a workflow (human-authored steps) and then describing how promoting the LLM to decision-maker converts it into an agent. AIOS is already using this distinction implicitly through the autopilot/copilot framing, but the terms 'control logic' and 'decision maker' could give Phil and the AI team a sharper test when classifying new work.

The ReAct (Reason + Act) framing confirms that the AIOS skill-and-tool pattern is already correctly aligned with the canonical agent model — no architectural change needed. The video's demystification of RAG as 'just a workflow that looks things up before answering' is also useful: it collapses a term that often adds unnecessary mystique when evaluating retrieval patterns inside AIOS research or skill pipelines.

The most immediately actionable finding is the autonomous self-critique loop. The video describes an agent that spins up a second critic LLM to evaluate its own output against defined quality criteria and iterates until those criteria are met — the autonomous equivalent of Phil manually rewriting a prompt several times. This is a reusable pattern that AIOS should codify as a default quality gate for any skill producing a substantial deliverable: a research brief, a social post, a design spec. Encoding the critic pass into the skill itself shifts the default from 'Phil reviews and corrects' to 'agent self-corrects; Phil reviews the final output only,' which is the practical definition of moving from copilot to autopilot on content-generation tasks.


## Vault Capture

**Status:** committed
**Commit:** `0ed790af8e4b3e5862481bdc1c921d5696758b4e`
**Raw source:** `/Users/snoopdog/OG/vault/raw/2026-08-05_FwOTs4UxQS4_dbc335af5454_agentic-workflows.md`

### agentic-workflows
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agentic-workflows.md`  
**Why here:** Core video topic — the distinction between predefined AI workflows (human controls the logic) and agent-driven decision-making (LLM controls the logic).

- AI workflows follow human-defined predefined paths; agents replace the human decision-maker with an LLM.
- RAG is simply a workflow pattern enabling LLMs to look up information before responding — not a distinct architecture.
- The ReAct framework (Reason + Act) is the canonical AI agent configuration.

### agent-tools
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agent-tools.md`  
**Why here:** Tools are the action layer in the ReAct framework; video covers tool selection as part of agent reasoning and the Reason+Act cycle.

- Agents can autonomously iterate using a critic LLM to improve outputs until quality criteria are met.

### verification-loops
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/verification-loops.md`  
**Why here:** The autonomous critic-LLM iteration loop is a concrete self-verification pattern: agent critiques its own output against criteria until they are met.

- LLMs are passive and knowledge-limited; tools and agent control logic extend both constraints.
