---
title: "Codex Basically Runs My Company Now. Here’s How."
type: research-report
created: "2026-08-05"
skill: og-res-video-yt
video_id: "gOx37on-iA8"
request_id: "gOx37on-iA8-fd826fe8db3e"
start_seconds: 0
source_url: "https://www.youtube.com/watch?v=gOx37on-iA8"
source_channel: "Riley Brown"
vault_topic: "agent-skills"
aios_relevance: "HIGH"
lessons:
  - component: "Claude Code skills slash-command architecture"
    lesson: "Skills calling other skills mid-session (buffer-publisher re-invoking scrape-creators for caption style) creates compounding value — but these inter-skill dependencies are currently implicit, meaning silent failures occur if a dependency skill is absent."
    action: "Audit existing AIOS skills to identify undeclared inter-skill dependencies and add a 'requires' field to skill headers so the agent knows which skills to pre-load when chaining."
  - component: "Agent memory and personalization"
    lesson: "Email drafts progressively sound like the operator because the agent accumulates communication-style memory; the correction mechanism is explicitly updating the skill file, not just in-context feedback."
    action: "Confirm that AIOS email and content skills have a documented correction write path in their skill header so passive style improvement is durable across sessions."
  - component: "Model selection per skill task"
    lesson: "The operator manually switches model tiers within a single session based on task complexity — lighter for API dispatch, extra-high for cross-asset analysis — which is cognitive overhead that skill metadata could eliminate."
    action: "Add an optional recommended_model_tier hint to AIOS skill metadata so the agent defaults to the appropriate tier without operator specification on every invocation."
---

# Codex Basically Runs My Company Now. Here’s How.

**Source:** [Riley Brown](https://www.youtube.com/watch?v=gOx37on-iA8)<br>
**Video ID:** `gOx37on-iA8`<br>
**Vault topic:** `agent-skills`<br>
**AIOS relevance:** HIGH

AI agents are most effective at marketing content creation when given high-quality examples rather than asked to generate from scratch — the key skill is building a library of scraped creator transcripts and competitor ads as retrieval context. When individual skills can be composed via slash commands (scrape → analyze → schedule → email), a solo operator can automate an entire marketing stack. Explicit per-task model-tier selection is an operational pattern the operator manages manually today but that skill metadata could encode.

### Placement

- Primary: agent-skills — The entire video is a live demonstration of building and chaining reusable agent skills for marketing, with slash-command invocation patterns identical to AIOS's own skill architecture.
- Related: creative-ai-workflows — Core insight about AI content quality requiring good examples, and creator-voice skill creation workflow.
- Related: solo-operator-leverage — One operator running a full marketing stack via agents — ad scraping, scheduling, email batching at scale.
- Related: static-ads — Detailed workflow for scraping competitor ads, using longevity as a performance proxy, and remixing assets with own brand inside a Figma-like board.
- Related: agentic-workflows — Multi-skill chaining across scraping, design boards, social scheduling, calendar, and email drafting demonstrates a full agentic marketing pipeline.

### Findings

- AI content quality requires good examples; raw generation without examples stays consistently weak.
- Scraped creator transcripts become reusable slash-command voice skills for scripting in their style.
- Ad longevity (months running) is used as proxy ROI signal when internal platform data is unavailable.
- Skills chain mid-session: scrape-creators was re-invoked inside buffer-publisher to fetch caption style.
- Per-task model selection is explicit: simple API dispatch uses lighter model, cross-asset analysis uses extra-high.

### AIOS Relevance: HIGH

Contradictions: The speaker claims AI has not improved at content writing over three years despite models getting smarter — used to justify the examples-first approach but is not substantiated with data. The principle is sound regardless of whether the claim is accurate.

### Lessons for AIOS

- Claude Code skills slash-command architecture: Skills calling other skills mid-session (buffer-publisher re-invoking scrape-creators for caption style) creates compounding value — but these inter-skill dependencies are currently implicit, meaning silent failures occur if a dependency skill is absent. — Audit existing AIOS skills to identify undeclared inter-skill dependencies and add a 'requires' field to skill headers so the agent knows which skills to pre-load when chaining.
- Agent memory and personalization: Email drafts progressively sound like the operator because the agent accumulates communication-style memory; the correction mechanism is explicitly updating the skill file, not just in-context feedback. — Confirm that AIOS email and content skills have a documented correction write path in their skill header so passive style improvement is durable across sessions.
- Model selection per skill task: The operator manually switches model tiers within a single session based on task complexity — lighter for API dispatch, extra-high for cross-asset analysis — which is cognitive overhead that skill metadata could eliminate. — Add an optional recommended_model_tier hint to AIOS skill metadata so the agent defaults to the appropriate tier without operator specification on every invocation.

### Prompt Improvements

- AIOS skill definitions for creative tasks should explicitly require the agent to retrieve high-quality examples before generating — bake 'fetch examples first' into the skill contract so agents do not attempt zero-context creative generation. (transcript: “the only thing you need to do in order to create really good content is provide really good examples”)
- AIOS creative skills should include a self-correction write path: when the agent makes a recurring mistake, the skill file itself is updated so the fix persists across sessions — not just corrected in-context and lost at session end. (transcript: “you can also tell it say like hey if it keeps making mistake over and over again say like hey please update the email draft skills so that you never say this or that or this or that so you get it in its context”)

### Full Analysis

This video documents nine AI-agent marketing workflows built inside Codex, a chat-native agent platform. The core intellectual contribution is a practitioner's insight about creative AI: because content quality is subjective and unverifiable — unlike code, which either works or does not — AI has not improved at original content generation, but excels at pattern recognition when given strong examples. The practical implication for AIOS is that the highest-leverage investment for content work is a retrieval layer of high-quality examples: scraped creator transcripts and top-performing competitor ads that agents draw on at skill invocation time. The slash-command skill system demonstrated is structurally identical to AIOS's own skill architecture, which makes this video directly instructive rather than merely illustrative.

The ad-scraping workflow teaches a signal-extraction pattern that generalises widely: when internal performance data is unavailable, how long an ad has been running is a credible proxy for ROI. The agent filtered on this metric first, then layered on causal analysis of why each ad performs. This decomposition — acquisition, signal extraction, then analysis as distinct phases — is a reusable pattern for any AIOS research or competitive intelligence skill.

The skill-chaining behaviour is the most architecturally significant finding. Skills were not merely used sequentially; scrape-creators was re-invoked mid-session inside the buffer-publisher workflow to fetch a creator's caption style before scheduling a post. This inter-skill dependency was implicit — the operator recognised the opportunity and typed the instruction. AIOS skill files currently have no mechanism to declare such dependencies. Adding a 'requires' field to skill headers would allow the agent to pre-load necessary context reliably and surface missing dependencies before a chain fails silently.

On email drafting, the operator notes that drafts progressively sound like them because the agent accumulates communication-style memory, and that recurring mistakes are fixed by updating the skill file directly — not just corrected in-context and forgotten. This maps cleanly onto AIOS's capture mechanism and confirms that creative skills should always document a correction write path so passive improvement is durable.

Finally, model-tier switching was explicit and manual throughout: lighter model for API dispatch tasks, extra-high for cross-asset analysis requiring pattern recognition across many files. This is cognitive overhead the operator absorbs today. An optional recommended_model_tier field in AIOS skill metadata would allow skills to encode this decision once, reducing both operator burden and token waste from over- or under-powered model choices on routine invocations.


## Vault Capture

**Status:** committed
**Commit:** `1b9a2510fc6097fc636377815b8ea07ddc927b9c`
**Raw source:** `/Users/snoopdog/OG/vault/raw/2026-08-05_gOx37on-iA8_fd826fe8db3e_agent-skills.md`

### agent-skills
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agent-skills.md`  
**Why here:** The entire video is a live demonstration of building and chaining reusable agent skills for marketing, with slash-command invocation patterns identical to AIOS's own skill architecture.

- AI content quality requires good examples; raw generation without examples stays consistently weak.
- Scraped creator transcripts become reusable slash-command voice skills for scripting in their style.
- Ad longevity (months running) is used as proxy ROI signal when internal platform data is unavailable.
- Skills chain mid-session: scrape-creators was re-invoked inside buffer-publisher to fetch caption style.
- Per-task model selection is explicit: simple API dispatch uses lighter model, cross-asset analysis uses extra-high.

### creative-ai-workflows
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/creative-ai-workflows.md`  
**Why here:** Core insight about AI content quality requiring good examples, and creator-voice skill creation workflow.

- AI content quality requires good examples; raw generation without examples stays consistently weak.
- Scraped creator transcripts become reusable slash-command voice skills for scripting in their style.

### solo-operator-leverage
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/solo-operator-leverage.md`  
**Why here:** One operator running a full marketing stack via agents — ad scraping, scheduling, email batching at scale.

- Ad longevity (months running) is used as proxy ROI signal when internal platform data is unavailable.
- Skills chain mid-session: scrape-creators was re-invoked inside buffer-publisher to fetch caption style.
- Per-task model selection is explicit: simple API dispatch uses lighter model, cross-asset analysis uses extra-high.

### static-ads
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/static-ads.md`  
**Why here:** Detailed workflow for scraping competitor ads, using longevity as a performance proxy, and remixing assets with own brand inside a Figma-like board.

- Ad longevity (months running) is used as proxy ROI signal when internal platform data is unavailable.

### agentic-workflows
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agentic-workflows.md`  
**Why here:** Multi-skill chaining across scraping, design boards, social scheduling, calendar, and email drafting demonstrates a full agentic marketing pipeline.

- Skills chain mid-session: scrape-creators was re-invoked inside buffer-publisher to fetch caption style.
- Per-task model selection is explicit: simple API dispatch uses lighter model, cross-asset analysis uses extra-high.
