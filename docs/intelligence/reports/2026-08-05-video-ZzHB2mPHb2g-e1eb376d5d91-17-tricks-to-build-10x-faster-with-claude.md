---
title: "17 Tricks To Build 10x Faster with Claude"
type: research-report
created: "2026-08-05"
skill: og-res-video-yt
video_id: "ZzHB2mPHb2g"
request_id: "ZzHB2mPHb2g-e1eb376d5d91"
start_seconds: 0
source_url: "https://www.youtube.com/watch?v=ZzHB2mPHb2g"
source_channel: "Austin Marchese"
vault_topic: "claude-code-skills"
aios_relevance: "HIGH"
lessons:
  - component: "AIOS skill template (claude-code-skills frontmatter spec)"
    lesson: "The gotchas-section pattern — a living list of failures appended after each bad run — is validated by Anthropic's own team as the primary mechanism by which skills improve over time. AIOS has no standard location for this today."
    action: "Add a `## Gotchas` section to the canonical AIOS skill template and update the post-run hook prompt to ask Claude whether any new failure warrants a gotcha entry."
  - component: "AIOS orchestration loop schema (agentic-workflows)"
    lesson: "Loops require four explicitly declared components — trigger, execution skill, goal-verification skill, memory file — not just a looping prompt. The verification step must be a separate skill that emits a binary pass/fail, not an inline judgement."
    action: "Define the four-block loop schema as a AIOS standard in the agentic-workflows wiki topic and audit existing AIOS loops against it to identify missing verification or memory blocks."
  - component: "AIOS skill frontmatter and llm-model-selection"
    lesson: "Each skill should declare a minimum viable model and whether it forks context; running all sub-agents on the session's default model wastes budget on tasks a weaker model handles equally well."
    action: "Add optional `model:` and `context: fork` fields to the AIOS skill frontmatter spec, document the decision heuristic (would a model from two years ago handle this?), and run the audit prompt from the video against existing AIOS skills."
---

# 17 Tricks To Build 10x Faster with Claude

**Source:** [Austin Marchese](https://www.youtube.com/watch?v=ZzHB2mPHb2g)<br>
**Video ID:** `ZzHB2mPHb2g`<br>
**Vault topic:** `claude-code-skills`<br>
**AIOS relevance:** HIGH

This video presents a practitioner-validated three-tier framework for Claude Code power use — foundation UX, compounding system design, and orchestration — that exposes three concrete gaps in AIOS: no standard gotchas section in skill templates, no canonical four-block loop schema (trigger → execute → verify → remember), and no per-skill model tiering in frontmatter. The 'middle to middle' principle offers a crisp operational articulation of where human validation zones must sit, mapping directly to AIOS's autopilot/co-pilot boundary.

### Placement

- Primary: claude-code-skills — The video's core content is a 17-trick framework for professional Claude Code skill authoring: session hooks in skills, per-skill model declarations, scripts embedded in skills, gotchas sections, and loop orchestration skills all directly extend AIOS's skill architecture.
- Related: multi-agent-orchestration — Sub-agent model tiering (minimum viable model per task) and the four-block orchestration loop schema both address how AIOS coordinates multiple agents efficiently and cost-effectively.
- Related: verification-loops — The four-block loop pattern requires a dedicated verification skill that emits a pass/fail verdict, and the 'middle to middle' principle formalises human checkpoints as required gates before downstream automation proceeds.
- Related: self-improving — Gotchas sections that grow with use and workflow history files that surface recurring failures are both self-improvement mechanisms that operate at the skill and automation layer.
- Related: agentic-harness — Session start hooks and auto-approve permission management are harness-level features — they fire before any skill runs and govern the permission envelope for the entire session.

### Findings

- Session start hooks fire day-of-week reminders inside Claude Code without switching tools.
- Per-skill model specification lets cheaper models handle simple tasks, cutting costs.
- Embedding scripts in skills separates repetitive from judgment work, saving tokens.
- Orchestration loops need four blocks: trigger, execution skill, goal verification, memory.
- 'Middle to middle' keeps humans at problem framing and final review only.

### AIOS Relevance: HIGH

Contradictions: The presenter warns that orchestration loops 'can just burn through tokens if you're not careful,' which sits in tension with the same video's enthusiasm for sub-agent parallelism. The two techniques compound cost pressure; no unified budgeting heuristic is offered. Additionally, the 'middle to middle' framing implicitly concedes that fully autonomous end-to-end automation is not yet reliable, which contradicts the aspirational tone of the orchestration-loop section.

### Lessons for AIOS

- AIOS skill template (claude-code-skills frontmatter spec): The gotchas-section pattern — a living list of failures appended after each bad run — is validated by Anthropic's own team as the primary mechanism by which skills improve over time. AIOS has no standard location for this today. — Add a `## Gotchas` section to the canonical AIOS skill template and update the post-run hook prompt to ask Claude whether any new failure warrants a gotcha entry.
- AIOS orchestration loop schema (agentic-workflows): Loops require four explicitly declared components — trigger, execution skill, goal-verification skill, memory file — not just a looping prompt. The verification step must be a separate skill that emits a binary pass/fail, not an inline judgement. — Define the four-block loop schema as a AIOS standard in the agentic-workflows wiki topic and audit existing AIOS loops against it to identify missing verification or memory blocks.
- AIOS skill frontmatter and llm-model-selection: Each skill should declare a minimum viable model and whether it forks context; running all sub-agents on the session's default model wastes budget on tasks a weaker model handles equally well. — Add optional `model:` and `context: fork` fields to the AIOS skill frontmatter spec, document the decision heuristic (would a model from two years ago handle this?), and run the audit prompt from the video against existing AIOS skills.

### Prompt Improvements

- AIOS skill templates should include a standard `## Gotchas` section that Claude is instructed to append to after any skill-run failure, turning each failure into a durable improvement. (transcript: “A gotcha is a running list of issues Claude hits when using a specific skill.”)
- AIOS orchestration prompts should require the four-block loop schema to be declared explicitly before any loop is built: trigger, execution skill, goal verification, and memory/history file. (transcript: “I don't prompt Claude anymore. My job is to write loops.”)
- AIOS workflow design prompts should require the author to declare human validation zones before any automation step is approved, preventing silent errors from propagating downstream. (transcript: “what are the human validation zones that are critical to get right?”)

### Full Analysis

This video is a dense, practitioner-validated blueprint for professional Claude Code use, structured into three ascending tiers: foundation UX polish, compounding system design, and full orchestration. For AIOS the most actionable insights are concentrated in tiers two and three, where the presenter's patterns either validate existing AIOS directions or expose concrete implementation gaps.

The gotchas-section pattern is the most immediately actionable finding. The presenter notes — citing Anthropic's own team — that most production skills began with a few lines and grew better only by accumulating a running list of failures directly in the skill file. AIOS currently has no standard location for this. Adding a `## Gotchas` section to the canonical skill template and wiring a post-run hook to prompt for new entries would make every skill run a compounding improvement event rather than a one-off execution.

The four-block loop schema reframes orchestration as an engineering discipline rather than a prompting exercise. Boris Cheshirkov's dictum — 'I don't prompt Claude anymore. My job is to write loops' — is a strategic signal, not a tactical tip. A loop has four declared components: trigger, execution skill, goal-verification skill (which emits a binary pass/fail verdict), and a memory/history file. AIOS's orchestration documentation describes loops at a high level but lacks this explicit schema. Formalising it would make loop construction consistent and auditable across all AIOS projects, and would connect directly to the verification-loops wiki topic.

The per-skill model tiering insight addresses a cost lever AIOS has not yet systematically exploited. The presenter's heuristic — 'could AI from two years ago complete this task?' — is a fast decision rule for routing simple verification or classification tasks to cheaper models with forked context. AIOS's current skill frontmatter has no `model:` field; adding one would allow granular cost control without manual overrides each session.

Finally, the 'middle to middle' principle offers a crisp operational definition of where human validation zones must sit: humans frame the problem, AI executes the 95%, humans review before anything goes public. This maps precisely onto AIOS's autopilot/co-pilot distinction and reinforces the agent-contracts-need-action-time-gates principle: every declared human validation zone should be backed by a time-gated approval step that blocks downstream automation until the checkpoint is cleared. The video is candid that fully autonomous end-to-end operation is not yet reliable — a useful counterweight to the orchestration enthusiasm elsewhere in the same content.


## Vault Capture

**Status:** committed
**Commit:** `d7b70e1ffd5cffd2077bce8e7ad987c9e31be176`
**Raw source:** `/Users/snoopdog/OG/vault/raw/2026-08-05_ZzHB2mPHb2g_e1eb376d5d91_claude-code-skills.md`

### claude-code-skills
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/claude-code-skills.md`  
**Why here:** The video's core content is a 17-trick framework for professional Claude Code skill authoring: session hooks in skills, per-skill model declarations, scripts embedded in skills, gotchas sections, and loop orchestration skills all directly extend AIOS's skill architecture.

- Session start hooks fire day-of-week reminders inside Claude Code without switching tools.
- Per-skill model specification lets cheaper models handle simple tasks, cutting costs.
- Embedding scripts in skills separates repetitive from judgment work, saving tokens.
- Orchestration loops need four blocks: trigger, execution skill, goal verification, memory.
- 'Middle to middle' keeps humans at problem framing and final review only.

### multi-agent-orchestration
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/multi-agent-orchestration.md`  
**Why here:** Sub-agent model tiering (minimum viable model per task) and the four-block orchestration loop schema both address how AIOS coordinates multiple agents efficiently and cost-effectively.

- Per-skill model specification lets cheaper models handle simple tasks, cutting costs.
- Orchestration loops need four blocks: trigger, execution skill, goal verification, memory.

### verification-loops
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/verification-loops.md`  
**Why here:** The four-block loop pattern requires a dedicated verification skill that emits a pass/fail verdict, and the 'middle to middle' principle formalises human checkpoints as required gates before downstream automation proceeds.

- Orchestration loops need four blocks: trigger, execution skill, goal verification, memory.
- 'Middle to middle' keeps humans at problem framing and final review only.

### self-improving
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/self-improving.md`  
**Why here:** Gotchas sections that grow with use and workflow history files that surface recurring failures are both self-improvement mechanisms that operate at the skill and automation layer.

- Embedding scripts in skills separates repetitive from judgment work, saving tokens.
- Orchestration loops need four blocks: trigger, execution skill, goal verification, memory.

### agentic-harness
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agentic-harness.md`  
**Why here:** Session start hooks and auto-approve permission management are harness-level features — they fire before any skill runs and govern the permission envelope for the entire session.

- Session start hooks fire day-of-week reminders inside Claude Code without switching tools.
