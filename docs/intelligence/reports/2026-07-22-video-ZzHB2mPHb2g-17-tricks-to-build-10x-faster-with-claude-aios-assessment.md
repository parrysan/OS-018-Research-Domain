---
title: "17 Tricks To Build 10x Faster with Claude — AIOS Relevance Assessment"
type: research-report
created: "2026-07-22"
skill: og-res-video-yt
video_id: "ZzHB2mPHb2g"
source_url: "https://www.youtube.com/watch?v=ZzHB2mPHb2g"
source_channel: "Austin Marchese"
vault_topic: "agentic-operating-system-patterns"
aios_relevance: "HIGH"
llm_agnostic: true
---

# 17 Tricks To Build 10x Faster with Claude — AIOS Relevance Assessment

**Source:** [Austin Marchese](https://www.youtube.com/watch?v=ZzHB2mPHb2g)<br>
**Video ID:** `ZzHB2mPHb2g`<br>
**Channel:** Austin Marchese<br>
**Duration:** 19:02<br>
**AIOS relevance:** HIGH

## Executive take

The video is highly relevant to Phil's AIOS, but not because of Claude-specific commands. Its value is the operating-system pattern underneath: package repeated behaviours into discoverable skills, separate judgement work from deterministic scripts, run agents in parallel where context boundaries are clean, log workflow history, and close loops with verification rather than vibes.

The direct implementation rule for AIOS should be: **copy the pattern, not the vendor surface.** Anything adopted must work across Hermes, Claude Code, Codex, Gemini/Antigravity, and future agents through Markdown skill contracts, scripts, tool adapters, explicit permission policy, and validation harnesses.

## Relevance ranking by tip

| # | Tip from video | AIOS relevance | LLM-agnostic interpretation | Adopt? |
|---:|---|---|---|---|
| 1 | Ask-user-question in skills | Medium | Structured clarification UI / schema for required user inputs before execution | Selectively |
| 2 | Custom `/init` | Very high | AIOS project bootstrap templates and lane-aware scaffolds | Already core; strengthen |
| 3 | Enhance auto-approve | High, risky | Permission policy by action class, path, command, and blast radius | Yes, cautiously |
| 4 | Session-start day/week hooks | Medium-high | Contextual nudges/reminders from operating calendar and project state | Yes, but quiet |
| 5 | Voice-to-text remapping glossary | High for Phil | Dictation alias/glossary for AIOS terms, project names, Polish place names, tool names | Yes |
| 6 | Watch status/context/token use | Medium-high | Context-budget hygiene independent of provider: summarize, compact, hand off, split sessions | Yes |
| 7 | Parallel subagents | Very high | Use independent worker agents for research, review, mapping, testing, not tightly coupled edits | Already useful; formalize |
| 8 | Cheaper models where possible | Very high | Model routing by task tier, not brand; minimum viable intelligence per workflow | Yes |
| 9 | Multi-thread across projects | High | One session/thread per project/task; strong project boundaries under `~/OG/dev/` | Yes |
| 10 | Scripts inside skills | Very high | Deterministic scripts for repeatable work; LLM handles judgement and orchestration | Yes, top priority |
| 11 | Add gotchas to skills | Very high | Skills self-improve with failure modes, pitfalls, and verification notes | Yes |
| 12 | Interview / grill me | High | Structured elicitation and adversarial planning modes before ambiguous/high-stakes work | Already aligned |
| 13 | Workflow history audit trail | Very high | Every automation has append-only run history; recurring failures become improvement backlog | Yes, top priority |
| 14 | Skill-driven verification | Very high | Skills must declare pass/fail checks; outputs are testable artefacts | Yes, top priority |
| 15 | Orchestration loops | High, dangerous if noisy | Loop until verification passes, with hard caps, backoff, stop conditions, and human escalation | Yes, bounded |
| 16 | Middle-to-middle, not end-to-end | Very high | Phil frames and approves; agents do the middle 95%; human validation zones at risk points | Yes, operating principle |
| 17 | Stay desperate always | Low as implementation | Cultural urgency, not a system feature | No direct build |

## What matters most for AIOS

### 1. Skills need deterministic spines

The strongest pattern is tip 10: put scripts inside skills. This matches the direction AIOS should take. A skill should not be a long prompt that hopes the model remembers commands; it should be a small operating package:

- `SKILL.md` for judgement, routing, and rules
- `scripts/` for repeatable actions
- `templates/` for stable outputs
- `references/` for examples and standards
- verification steps for pass/fail checks

This is inherently LLM-agnostic. Any agent that can read Markdown and run scripts can use it.

### 2. Verification should become the default closeout layer

Tips 14 and 15 are especially relevant. AIOS should move from "agent says it is done" to "agent proves it passed". Every reusable workflow should define what success looks like in machine-checkable form where possible:

- file exists at expected path
- JSON/YAML validates
- tests pass
- URLs respond
- generated Markdown has required frontmatter
- no dirty git state left unexplained
- delivery includes links/IDs/paths that can be verified

Loops are useful only when bounded. AIOS should never create infinite self-repair loops that spam Phil. A good loop has a max iteration count, a clear pass/fail signal, and a stop/escalate condition.

### 3. Workflow history is a missing operating-system primitive

Tip 13 maps directly to Phil's standing preference that noisy automations self-repair or stop. Each recurring AIOS automation should maintain a compact run log with:

- timestamp
- input/source checked
- action taken
- result
- failure class if any
- whether this is recurring
- suggested improvement if repeated

Then a weekly or daily meta-agent can ask: what keeps breaking, what should be fixed, and what should be silenced? This is more valuable than another dashboard widget.

### 4. Model routing must be provider-neutral

Tip 8 is important, but the implementation should not hard-code Claude model names. AIOS needs a capability-tier abstraction:

- **Tier 0:** deterministic script/no LLM
- **Tier 1:** cheap extraction, formatting, tagging, classification
- **Tier 2:** normal synthesis, drafting, simple coding
- **Tier 3:** strategic reasoning, architecture, high-stakes review
- **Tier 4:** ensemble/adversarial review only when the decision justifies cost

The workflow asks for a tier; Hermes/Claude/Codex/Gemini adapters choose the current provider/model.

### 5. Middle-to-middle is exactly right for Phil

Tip 16 is the best strategic reminder. Full autonomy is seductive, but AIOS should not try to remove Phil from taste, risk, relationship, or business-judgement points. The right shape is:

1. Phil frames intent / constraints.
2. Agent runs the messy middle: research, drafting, code, tests, comparisons, summaries.
3. Phil approves high-impact/public-facing outputs.
4. Agent files the artefact and logs the decision.

This fits Phil's UX-first, small reversible increment style.

## What to avoid

- Do not copy Claude-only commands as AIOS architecture.
- Do not make auto-approve global. Scope it by command/path/action class.
- Do not create agents that share too much mutable context or edit the same files in parallel.
- Do not build end-to-end automations where the cost of a wrong output is high.
- Do not treat motivational advice as system design.

## Recommended AIOS follow-ups

1. **Create a provider-neutral skill quality checklist**: every skill needs inputs, outputs, scripts, gotchas, verification, and failure modes.
2. **Add/standardise automation run histories** for recurring jobs and local tools.
3. **Define AIOS model-routing tiers** independent of model provider.
4. **Create a dictation glossary** for Phil's common terms: AIOS/AOS, OGANIKO, project codes, tool names, Polish names, and common voice-to-text mishears.
5. **Audit existing skills for deterministic scripts and verification gaps**, starting with Research Skill Centre and deployment/project skills.

## Bottom line

This is a useful video for AIOS. The strongest transferable ideas are: deterministic scripts inside skills, gotchas, verification, bounded orchestration loops, audit trails, parallel workers, and human validation zones. The Claude-specific surface should be ignored; the underlying pattern should become part of the AIOS skill and automation standard.
