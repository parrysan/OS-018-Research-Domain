---
title: "mattpocock/skills: A complete AI Coding workflow, end-to-end"
type: research-report
created: "2026-07-26"
skill: og-res-video-yt
video_id: "M6mYodf0dJM"
source_url: "https://www.youtube.com/watch?v=M6mYodf0dJM"
source_channel: "Matt Pocock"
vault_topic: "claude-code-skills"
aios_relevance: "HIGH"
---

# mattpocock/skills: A complete AI Coding workflow, end-to-end

**Source:** [Matt Pocock](https://www.youtube.com/watch?v=M6mYodf0dJM)<br>
**Video ID:** `M6mYodf0dJM`<br>
**Vault topic:** `claude-code-skills`<br>
**AIOS relevance:** HIGH

Matt Pocock's 162k-star library proves user-invoked skills loading only 660 tokens for 38 skills outperform bloated auto-loading approaches. The canonical flow—Grill With Docs → Spec → Tickets → Implement → Sub-agent Code Review—solves context window management and self-review bias simultaneously, and is directly adoptable by AIOS's engineering skill centre.

### Placement

- Primary: claude-code-skills — Core findings about user-invoked skill design, 660-token lightweight loading, and the idea-to-ship flow directly inform how AIOS structures its Claude Code skills for the engineering skill centre.
- Related: spec-driven-development — The Grill→Spec→Tickets→Implement flow is a production-proven spec-first engineering workflow that maps directly onto AIOS's spec-driven development practices.
- Related: context-management — The 'smart zone' concept and per-ticket context window budgeting are directly actionable context management principles for AIOS engineering sessions.
- Related: multi-agent-orchestration — Sub-agent spawning for code review to prevent self-approval bias is a key multi-agent pattern AIOS should encode in its implement workflows.
- Related: skill-centres-architecture — Project-vs-global skill scope, config-driven issue tracker integration, and the structured skill flow are architectural decisions for AIOS skill centre design.

### Findings

- User-invoked skills stay lightweight: 38 skills load in only 660 tokens of context.
- Main engineering flow: Grill With Docs → To Spec → To Tickets → Implement → Code Review.
- 'Smart zone' is below 140k tokens; above this, attention degrades and hallucinations increase.
- Sub-agents for code review prevent self-approval bias when agents review their own output.
- Issue tracker is config-driven: Jira, Linear, GitHub, or local markdown all work via local config.

### AIOS Relevance: HIGH

Contradictions: The transcript describes Vercel's CLI installer as 'kind of broken' and hints at a future custom replacement — the installation UX may change. The 140k 'smart zone' threshold is Pocock's subjective observation on Claude Opus 4.8 at medium effort, not a universal or model-agnostic benchmark.

### Skillify Opportunities

- Build an AIOS-native `grill-with-docs` skill that interviews Phil about an engineering idea before any code is written, updating context.md and ADRs with the shared understanding reached.
- Build a `to-spec` + `to-tickets` skill pair that compresses a grilling session into a structured spec and breaks it into single-session implementation tickets, enabling disciplined multi-session engineering sprints.
- Add a mandatory sub-agent code review step to the AIOS `implement` workflow that reviews output against the original spec AND repo coding standards in a fresh context window, explicitly avoiding self-review.

### Prompt Improvements

- Add explicit context-window budget awareness to engineering skill instructions: when the active context approaches 100k tokens, proactively suggest switching to the to-spec/to-tickets flow rather than continuing implementation in the same window.
- Encode the Grill→Spec→Tickets→Implement→Review sequence as the canonical default in the engineering skill centre CLAUDE.md, replacing ad-hoc implement-first patterns that skip shared understanding.

### Full Analysis

Matt Pocock's skills library (162k GitHub stars, 7.5M downloads) is one of the most battle-tested examples of production agentic engineering tooling available. This tutorial reveals the core philosophy and the canonical idea-to-ship flow, with direct and immediate implications for AIOS's engineering skill centre.

The most important architectural insight is that skills should be user-invoked, not auto-loading. The entire 38-skill library consumes only 660 tokens of context because each skill activates only on explicit invocation with a minimal self-description. This directly challenges the temptation to load comprehensive instructions into every prompt — lighter is more effective, and it preserves the context budget for actual work. AIOS's existing skills already partially follow this pattern; this confirms it as the right direction and argues against any move toward ambient skill loading.

The canonical engineering flow is Grill With Docs → To Spec → To Tickets → Implement → Code Review. Grill With Docs conducts a structured interview about the developer's idea, asking follow-up questions until both the human and agent reach shared understanding, recording findings in context.md and ADRs. If the work spans multiple sessions, 'to spec' compresses the grilling session into a structured document (problem statement, user stories, implementation decisions), and 'to tickets' breaks it into single-context-window implementation units. The implement step runs the build and then critically spawns sub-agents for code review — those sub-agents review against both the original spec and coding standards in a clean context, avoiding the self-approval bias that occurs when an agent reviews code it just wrote.

Context window management is treated as a first-class engineering discipline. Pocock explicitly budgets to stay below 140k tokens — his 'smart zone' — above which he observes attention degradation and hallucinations. Each ticket is sized to fit within one session, and context is cleared between tickets to maintain quality across a multi-session sprint. This is a concrete operationalisation of context discipline that AIOS should adopt explicitly.

For Phil's engineering skill centre integration: the Grill→Spec→Tickets→Implement→Review flow should become the documented standard engineering workflow. Existing AIOS skills (grill-me, og-eng-ponytail-review, etc.) should be audited against this flow, gaps identified, and the skill centre structured to walk an engineer through each stage in sequence. The config-driven issue tracker approach — supporting any tracker via local configuration — is a good model for AIOS's own tool-agnostic philosophy.


## Vault Capture

**Status:** committed
**Commit:** `2b96b5281eef0c6ff6d6be6db3750edeaf79b68e`
**Raw source:** `/Users/snoopdog/OG/vault/raw/2026-07-26_M6mYodf0dJM_claude-code-skills.md`

### claude-code-skills
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/claude-code-skills.md`  
**Why here:** Core findings about user-invoked skill design, 660-token lightweight loading, and the idea-to-ship flow directly inform how AIOS structures its Claude Code skills for the engineering skill centre.

- User-invoked skills stay lightweight: 38 skills load in only 660 tokens of context.
- Main engineering flow: Grill With Docs → To Spec → To Tickets → Implement → Code Review.
- Issue tracker is config-driven: Jira, Linear, GitHub, or local markdown all work via local config.

### spec-driven-development
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/spec-driven-development.md`  
**Why here:** The Grill→Spec→Tickets→Implement flow is a production-proven spec-first engineering workflow that maps directly onto AIOS's spec-driven development practices.

- Main engineering flow: Grill With Docs → To Spec → To Tickets → Implement → Code Review.
- Issue tracker is config-driven: Jira, Linear, GitHub, or local markdown all work via local config.

### context-management
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/context-management.md`  
**Why here:** The 'smart zone' concept and per-ticket context window budgeting are directly actionable context management principles for AIOS engineering sessions.

- 'Smart zone' is below 140k tokens; above this, attention degrades and hallucinations increase.

### multi-agent-orchestration
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/multi-agent-orchestration.md`  
**Why here:** Sub-agent spawning for code review to prevent self-approval bias is a key multi-agent pattern AIOS should encode in its implement workflows.

- Sub-agents for code review prevent self-approval bias when agents review their own output.

### skill-centres-architecture
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/skill-centres-architecture.md`  
**Why here:** Project-vs-global skill scope, config-driven issue tracker integration, and the structured skill flow are architectural decisions for AIOS skill centre design.

- User-invoked skills stay lightweight: 38 skills load in only 660 tokens of context.
- Main engineering flow: Grill With Docs → To Spec → To Tickets → Implement → Code Review.
- Issue tracker is config-driven: Jira, Linear, GitHub, or local markdown all work via local config.
