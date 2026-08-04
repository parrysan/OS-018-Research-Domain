---
title: "Boris Cherny: We Cut 80% of Claude Code’s Prompt"
type: research-report
created: "2026-07-30"
skill: og-res-video-yt
video_id: "qyPCVqFUyDo"
request_id: "qyPCVqFUyDo-b68898029959"
start_seconds: 0
source_url: "https://www.youtube.com/watch?v=qyPCVqFUyDo"
source_channel: "Y Combinator"
vault_topic: "agentic-harness"
aios_relevance: "HIGH"
---

# Boris Cherny: We Cut 80% of Claude Code’s Prompt

**Source:** [Y Combinator](https://www.youtube.com/watch?v=qyPCVqFUyDo)<br>
**Video ID:** `qyPCVqFUyDo`<br>
**Vault topic:** `agentic-harness`<br>
**AIOS relevance:** HIGH

The optimal harness strategy is empirical deletion and rebuilding with every model generation — delete system prompts, skills, and hooks, then add back only what repeated failure proves necessary. Verification (giving the model a machine-checkable way to observe its own output) is the single most important enabler for autonomous weeks-long operation. Dynamic workflows introduce a new algebraic primitive for orchestrating thousands of agents that represents a new axis of test-time compute scaling beyond token generation alone.

### Placement

- Primary: agentic-harness — Ablation methodology and the hobbling/unhobbling framework are core harness design principles directly applicable to AIOS harness maintenance.
- Related: multi-agent-orchestration — Dynamic workflows introduce a new algebraic primitive — sequential and parallel agent composition — enabling thousands-of-agent tasks.
- Related: verification-loops — Boris names verification as the single most important missing piece for autonomous long-running agentic tasks.
- Related: self-improving — Claude's daily self-maintenance routines (dead code, test coverage, abstraction unification) are a live blueprint for AIOS self-improvement loops.
- Related: claude-code-agent-patterns — Creator of Claude Code shares direct first-party insights on every pattern from injection resistance to multi-agent algebra and self-maintenance routines.

### Findings

- Opus 5 is prompt-injection resistant via alignment, classifier, and mechanistic interpretability neuron detection.
- Delete system prompt, skills, and hooks each model release; rebuild empirically from observed failures only.
- Dynamic workflows compose agents algebraically — sequence and parallel — enabling 11-day, thousands-of-agent tasks.
- Verification — a machine-checkable way to observe its own output — is the single most important autonomous enabler.
- Claude self-maintains its codebase daily via routines: dead code pruning, test gap filling, abstraction unification.

### AIOS Relevance: HIGH

Contradictions: Boris qualifies 'coding is solved' — deep systems code, distributed systems, and pixel-level UI verification still challenge current models. Evals outlive harnesses but not by much; they saturate and must be replaced, which contradicts treating evals as permanent infrastructure.

### Prompt Improvements

- Add a periodic ablation trigger to AIOS: on each major model release, strip skills and rules to baseline and rebuild empirically from observed failure modes rather than assuming prior instructions remain valid.
- Frame long-running AIOS tasks with explicit machine-checkable exit criteria rather than step-by-step instructions — describe what done looks like and let the model determine method and verification approach.

### Full Analysis

This interview with Boris Cherny, creator of Claude Code, is among the most directly AIOS-relevant transcripts possible. It describes the operating principles behind the world's most capable agentic harness, and every core insight maps to an active AIOS design decision.

The headline finding for AIOS is the ablation methodology: with every major model release, delete the system prompt, skills (CLAUDE.md), and hooks entirely, then add lines back only when repeated empirical failure proves they are needed. Boris reports Opus 5 is actually more intelligent without the accumulated system prompt — the instructions were compensating for past model weaknesses that no longer exist. For AIOS, this means the next major model release is a trigger for a full ablation pass across all skills, hooks, and rules files. Instructions load-bearing for Sonnet 4.x may now be noise that degrades Opus 5 performance. The guiding question becomes: does the model stumble repeatedly on this without the instruction? If not, delete it.

The prompt injection resistance breakthrough materially changes the AIOS threat model. Anthropic now runs a mechanistic interpretability classifier that detects injection by observing neuron activation — the model may not flag it, but the harness catches it. Combined with alignment training and auto-mode classification, this triple-layer defence means AIOS can treat web-retrieved content and tool outputs with somewhat lower suspicion, simplifying harness defensive design.

Dynamic workflows represent a new test-time compute axis AIOS should adopt. Rather than a single long-context agent, dynamic workflows compose agents algebraically — fan out to N parallel workers, collect, fan out again, verify, merge. The Bun Zig-to-Rust rewrite (11 days, one steering session) and the ongoing Electron-to-Swift rewrite (14+ days, still running) demonstrate the pattern. The key enabler in both cases was not prompt complexity but verification: the model could screenshot, diff, run tests, and observe its own output continuously. AIOS should design long-running tasks with explicit machine-checkable exit criteria and then step back.

Finally, Claude's self-maintenance routines — dead code pruning, test gap filling, abstraction unification, experiment cleanup, running as 20–30 daily parallel routines — are a direct blueprint for expanding AIOS's Dream Cycle. The current nightly single-pass model should evolve toward multiple focused daily routines targeting specific code health dimensions, mirroring the architecture Boris describes as doing the work of dozens of engineers.


## Vault Capture

**Status:** committed
**Commit:** `cc3b2ae9eff6b42d877b1288930f6fee11f8f875`
**Raw source:** `/Users/snoopdog/OG/vault/raw/2026-07-30_qyPCVqFUyDo_b68898029959_agentic-harness.md`

### agentic-harness
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agentic-harness.md`  
**Why here:** Ablation methodology and the hobbling/unhobbling framework are core harness design principles directly applicable to AIOS harness maintenance.

- Opus 5 is prompt-injection resistant via alignment, classifier, and mechanistic interpretability neuron detection.
- Delete system prompt, skills, and hooks each model release; rebuild empirically from observed failures only.

### multi-agent-orchestration
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/multi-agent-orchestration.md`  
**Why here:** Dynamic workflows introduce a new algebraic primitive — sequential and parallel agent composition — enabling thousands-of-agent tasks.

- Dynamic workflows compose agents algebraically — sequence and parallel — enabling 11-day, thousands-of-agent tasks.

### verification-loops
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/verification-loops.md`  
**Why here:** Boris names verification as the single most important missing piece for autonomous long-running agentic tasks.

- Verification — a machine-checkable way to observe its own output — is the single most important autonomous enabler.

### self-improving
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/self-improving.md`  
**Why here:** Claude's daily self-maintenance routines (dead code, test coverage, abstraction unification) are a live blueprint for AIOS self-improvement loops.

- Claude self-maintains its codebase daily via routines: dead code pruning, test gap filling, abstraction unification.

### claude-code-agent-patterns
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/claude-code-agent-patterns.md`  
**Why here:** Creator of Claude Code shares direct first-party insights on every pattern from injection resistance to multi-agent algebra and self-maintenance routines.

- Opus 5 is prompt-injection resistant via alignment, classifier, and mechanistic interpretability neuron detection.
- Delete system prompt, skills, and hooks each model release; rebuild empirically from observed failures only.
- Dynamic workflows compose agents algebraically — sequence and parallel — enabling 11-day, thousands-of-agent tasks.
- Verification — a machine-checkable way to observe its own output — is the single most important autonomous enabler.
- Claude self-maintains its codebase daily via routines: dead code pruning, test gap filling, abstraction unification.
