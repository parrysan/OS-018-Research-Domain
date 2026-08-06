---
title: "L8 Principal's Agentic Engineering Workflow"
type: research-report
created: "2026-08-05"
skill: og-res-video-yt
video_id: "iQyg-KypKAA"
request_id: "iQyg-KypKAA-67001565907c"
start_seconds: 0
source_url: "https://www.youtube.com/watch?v=iQyg-KypKAA"
source_channel: "Kun Chen"
vault_topic: "agentic-harness"
aios_relevance: "HIGH"
lessons:
  - component: "agent-skills progressive disclosure architecture"
    lesson: "Conditionally-relevant memory sections — e.g., e2e testing steps only needed during implementation, deploy instructions only needed at ship time — should be extracted from always-loaded CLAUDE.md into skills that load only when the agent determines they are relevant, reducing per-session token waste without losing capability."
    action: "Audit AIOS CLAUDE.md and project-level AGENTS.md files for sections that are only needed in specific contexts; convert them to on-demand skills and measure the per-session token reduction."
  - component: "agentic-harness quality gate / No Mistakes pipeline pattern"
    lesson: "An automated pipeline — adversarial review in a fresh context window, e2e testing with recorded evidence, and PR babysitting through merge conflicts and CI failures — removes the diff-review bottleneck that hard-caps human velocity as agent output volume scales."
    action: "Evaluate the open-source No Mistakes pipeline for adoption in AIOS; at minimum, design an equivalent: isolated-worktree adversarial review plus evidence-capturing e2e test before any PR reaches Phil for judgment."
  - component: "multi-agent-orchestration / First Mate meta-agent tier"
    lesson: "A persistent meta-orchestrator that accepts natural-language direction, decomposes it into parallel worktree sessions, and manages the full quality pipeline allows the human to operate at strategic altitude rather than context-switching between individual agent sessions."
    action: "Assess whether AIOS needs a First Mate tier — a persistent orchestrator Phil talks to instead of individual Claude Code sessions — and prototype it using the open-source First Mate project as a reference implementation."
---

# L8 Principal's Agentic Engineering Workflow

**Source:** [Kun Chen](https://www.youtube.com/watch?v=iQyg-KypKAA)<br>
**Video ID:** `iQyg-KypKAA`<br>
**Vault topic:** `agentic-harness`<br>
**AIOS relevance:** HIGH

A production-grade agentic workflow compresses human involvement to two moments — visual planning and final quality judgment — by combining progressive-disclosure skills for agent onboarding, an automated adversarial pipeline (No Mistakes) for quality gates, and a meta-orchestrator (First Mate) that manages parallel agents and worktrees. The human operates as captain giving strategic direction, not a sailor managing individual sessions.

### Placement

- Primary: agentic-harness — The video's complete workflow — harness comparison, memory/skills onboarding, No Mistakes quality pipeline, Lavish planning editor, and First Mate orchestration — maps directly to how agentic harnesses are configured and operated at production scale.
- Related: agent-tools — The Axi benchmarks showing GitHub MCP costs 3× more tokens than CLI, and the 40% token savings from efficient output formats, are directly applicable to AIOS tool selection and evaluation criteria.
- Related: agent-skills — Progressive disclosure — skills load only their description at session start, with full content loaded on demand — is the central skill architecture insight with direct implications for AIOS skill design.
- Related: multi-agent-orchestration — First Mate is a concrete implementation of a meta-orchestrator that manages parallel agents, git worktrees, and quality pipelines so the human operates only at strategic direction level.
- Related: verification-loops — No Mistakes pipeline is a detailed, proven implementation of automated verification loops: adversarial review in a fresh context, e2e testing with recorded evidence, and PR babysitting before human judgment.

### Findings

- AI models underestimate their own coding speed, biasing technical decisions toward cheap, low-quality solutions.
- GitHub MCP costs 3× more tokens than CLI for identical tasks with lower success rates.
- Skills use progressive disclosure: only the description loads at session start; full content loads on demand.
- No Mistakes pipeline automates adversarial review, e2e testing with evidence, documentation, linting, and PR babysitting.
- First Mate meta-agent decomposes goals into parallel worktree sessions, freeing the human for strategic direction.

### AIOS Relevance: HIGH

Contradictions: The 40–50 PRs per day claim is presented without failure or rollback rate data. The speaker critiques popular internet skills for lacking rigorous evaluation but does not publish full benchmarks for all his own tools — only the GitHub MCP vs CLI comparison and the Karpathy skill Program Bench result are cited. The 'no diff review for low-risk changes' approach assumes the No Mistakes adversarial review is reliable enough to replace human judgment, an assumption that may not hold across all codebases or change types.

### Lessons for AIOS

- agent-skills progressive disclosure architecture: Conditionally-relevant memory sections — e.g., e2e testing steps only needed during implementation, deploy instructions only needed at ship time — should be extracted from always-loaded CLAUDE.md into skills that load only when the agent determines they are relevant, reducing per-session token waste without losing capability. — Audit AIOS CLAUDE.md and project-level AGENTS.md files for sections that are only needed in specific contexts; convert them to on-demand skills and measure the per-session token reduction.
- agentic-harness quality gate / No Mistakes pipeline pattern: An automated pipeline — adversarial review in a fresh context window, e2e testing with recorded evidence, and PR babysitting through merge conflicts and CI failures — removes the diff-review bottleneck that hard-caps human velocity as agent output volume scales. — Evaluate the open-source No Mistakes pipeline for adoption in AIOS; at minimum, design an equivalent: isolated-worktree adversarial review plus evidence-capturing e2e test before any PR reaches Phil for judgment.
- multi-agent-orchestration / First Mate meta-agent tier: A persistent meta-orchestrator that accepts natural-language direction, decomposes it into parallel worktree sessions, and manages the full quality pipeline allows the human to operate at strategic altitude rather than context-switching between individual agent sessions. — Assess whether AIOS needs a First Mate tier — a persistent orchestrator Phil talks to instead of individual Claude Code sessions — and prototype it using the open-source First Mate project as a reference implementation.

### Prompt Improvements

- Add a corrective rule to the AIOS global agent prompt: when evaluating technical options, do not use development cost as a tiebreaker — AI codes far faster than training data implies, so cheap solutions are often chosen at the expense of quality, scalability, and maintainability. (transcript: “When making technical decisions, don't give too much weight to development cost.”)
- Add an e2e-first debugging rule to the AIOS behavioural baseline: bug fixes should start by reproducing the bug in an end-to-end setting that mirrors real user experience rather than defaulting to unit tests, which often fail to cover actual product behaviour. (transcript: “when doing bug fixes always starts with reproducing the bug in an end to end setting as closely aligned with how an end user would experience it as possible”)
- Add a skills safety policy to the AIOS agent prompt: any skill sourced from outside the AIOS registry must be benchmarked before installation — GitHub star count is not a proxy for quality or safety, and unverified skills have been shown to increase token cost while degrading results. (transcript: “you should generally avoid installing random skills from the internet. Even the ones that have a lot of GitHub stars.”)

### Full Analysis

This video presents a complete professional-grade agentic engineering workflow from a principal engineer who has shipped production systems at scale across Atlassian, Meta, and Microsoft. Three architectural layers drive the approach: agent onboarding via memory files and progressive-disclosure skills; automated quality pipelines that sit between agent completion and human review; and a meta-agent 'First Mate' that manages parallel sessions. Together these compress the human's active involvement to two moments — visual planning and final quality judgment — while AI handles everything between.

The memory and skills architecture has direct implications for AIOS. The speaker's global CLAUDE.md is deliberately minimal (27 lines) to avoid silently consuming tokens in every session. Project-level memory accumulates session-by-session as agents are corrected — no vector store, just a markdown file that grows smarter over time. The critical optimisation is extracting conditionally-relevant sections into skills that load progressively. E2e testing instructions are useless when an agent is answering a question; loading them anyway wastes tokens on every request. AIOS should adopt the same discipline: regularly audit always-loaded memory and migrate conditional content to on-demand skills.

The No Mistakes pipeline addresses the diff-review velocity cap that AIOS will face as agent output volume grows. The pipeline automates adversarial review in a fresh context window, e2e testing with recorded evidence (screenshot, video, or log), documentation updates, linting, and PR babysitting through merge conflicts and CI failures — escalating to humans only for ambiguous product decisions. The human uses a risk assessment summary to calibrate review depth. This is a concrete, proven answer to maintaining quality without reviewing every change manually.

Tool design is an underappreciated performance lever. The Axi benchmark shows GitHub MCP costs 3× more tokens than CLI for identical tasks with lower success rates. Token-efficient output formats save ~40% versus JSON. The principle — design tools with agents as first-class citizens — is directly actionable: AIOS should benchmark all agent-facing tools before standardising on them rather than adopting MCP servers by default.

The overnight autonomy pattern — a configurable agent loop with token caps, iteration caps, and verifiable stop conditions — is the practical implementation of AIOS autopilot mode. Bounded operation with verifiable objectives (reduce page load time, improve e2e coverage) is safe and productive; open-ended loops exhaust quotas. AIOS autopilot design should treat explicit stop conditions and budget caps as first-class parameters, not afterthoughts.


## Vault Capture

**Status:** committed
**Commit:** `32271e348b8e2431de63642f1041d3faa35617f7`
**Raw source:** `/Users/snoopdog/OG/vault/raw/2026-08-05_iQyg-KypKAA_67001565907c_agentic-harness.md`

### agentic-harness
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agentic-harness.md`  
**Why here:** The video's complete workflow — harness comparison, memory/skills onboarding, No Mistakes quality pipeline, Lavish planning editor, and First Mate orchestration — maps directly to how agentic harnesses are configured and operated at production scale.

- AI models underestimate their own coding speed, biasing technical decisions toward cheap, low-quality solutions.
- Skills use progressive disclosure: only the description loads at session start; full content loads on demand.
- No Mistakes pipeline automates adversarial review, e2e testing with evidence, documentation, linting, and PR babysitting.
- First Mate meta-agent decomposes goals into parallel worktree sessions, freeing the human for strategic direction.

### agent-tools
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agent-tools.md`  
**Why here:** The Axi benchmarks showing GitHub MCP costs 3× more tokens than CLI, and the 40% token savings from efficient output formats, are directly applicable to AIOS tool selection and evaluation criteria.

- GitHub MCP costs 3× more tokens than CLI for identical tasks with lower success rates.

### agent-skills
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agent-skills.md`  
**Why here:** Progressive disclosure — skills load only their description at session start, with full content loaded on demand — is the central skill architecture insight with direct implications for AIOS skill design.

- Skills use progressive disclosure: only the description loads at session start; full content loads on demand.

### multi-agent-orchestration
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/multi-agent-orchestration.md`  
**Why here:** First Mate is a concrete implementation of a meta-orchestrator that manages parallel agents, git worktrees, and quality pipelines so the human operates only at strategic direction level.

- First Mate meta-agent decomposes goals into parallel worktree sessions, freeing the human for strategic direction.

### verification-loops
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/verification-loops.md`  
**Why here:** No Mistakes pipeline is a detailed, proven implementation of automated verification loops: adversarial review in a fresh context, e2e testing with recorded evidence, and PR babysitting before human judgment.

- No Mistakes pipeline automates adversarial review, e2e testing with evidence, documentation, linting, and PR babysitting.
