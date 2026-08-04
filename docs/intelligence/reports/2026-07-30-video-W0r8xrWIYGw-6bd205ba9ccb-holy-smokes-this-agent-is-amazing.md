---
title: "Holy smokes: this agent is amazing!"
type: research-report
created: "2026-07-30"
skill: og-res-video-yt
video_id: "W0r8xrWIYGw"
request_id: "W0r8xrWIYGw-6bd205ba9ccb"
start_seconds: 0
source_url: "https://www.youtube.com/watch?v=W0r8xrWIYGw"
source_channel: "The Next New Thing"
vault_topic: "multi-agent-orchestration"
aios_relevance: "HIGH"
---

# Holy smokes: this agent is amazing!

**Source:** [The Next New Thing](https://www.youtube.com/watch?v=W0r8xrWIYGw)<br>
**Video ID:** `W0r8xrWIYGw`<br>
**Vault topic:** `multi-agent-orchestration`<br>
**AIOS relevance:** HIGH

Buzz puts AI agents and human teammates in the same Slack-like chat so you stop bouncing between apps to get things done. You bring your existing Claude subscription — no extra billing — and can swap the underlying AI model without breaking any of your workflows. The deeper idea is that the tool stack becomes invisible and the work is all that remains.

### Placement

- Primary: multi-agent-orchestration — Buzz's core architecture treats agents as peers and supports routing tasks across multiple model tiers simultaneously.
- Related: agentic-workflows — Buzz's workflow feature — triggers on keywords, schedule-based automation, webhook actions — is a native agentic workflow layer inside a chat UI.
- Related: claude-code-agent-patterns — Buzz passes through Claude subscriptions rather than billing per-API call, and allows model-switching under a persistent agent identity — a significant pattern for cost-aware orchestration.
- Related: solo-operator-stack — Buzz consolidates conversations, projects, code, and agent orchestration into one workspace — directly relevant to the solo-operator need to reduce app-switching overhead.
- Related: agent-tools — Buzz is itself a new category of agent tooling — a workspace-native harness that abstracts the underlying model runtime.

### Findings

- Buzz treats AI agents and humans as equal chat participants in a Slack-like interface.
- Existing Claude subscriptions work inside Buzz — no extra per-use API billing on top.
- Buzz Agent lets community members share local compute to run AI models for others.
- Workflow automation triggers tasks based on message keywords, schedules, or webhooks.
- Tasks route to different model tiers automatically — Opus for analysis, Sonnet for simpler work.

### AIOS Relevance: HIGH

Contradictions: Buzz is in developer preview. Workflows were buggy during the demo, and agent-sharing between teammates failed to work reliably. The 'Buzz Agent' compute-sharing feature depends on the host machine staying online — a dependency the demo glosses over. Features described may not be stable for production use yet.

### Skillify Opportunities

- buzz-workspace-setup: a skill that configures a Buzz workspace with Phil's preferred agent stack (Opus for coding and analysis, Sonnet for writing), standard channels by project type, and a daily workflow trigger for monitoring key metrics.
- multi-agent-task-planner: a skill that receives a complex task, breaks it into sub-tasks, assigns each to the right model tier (Opus/Sonnet/Haiku), and outputs a sequenced execution plan before any agent touches the work.

### Prompt Improvements

- Add a model-tier routing rule to AIOS: when orchestrating multiple agents, Opus handles decisions and analysis, Sonnet handles writing and data shaping, Haiku handles retrieval and formatting — and the assignment should be explicit, not left to defaults.
- When setting up a new agent communication channel, include Buzz as a candidate alongside Telegram — its subscription passthrough, threading, and mobile app make it preferable for any setup involving human teammates or recurring agent workflows.

### Full Analysis

Think of a group chat on your phone. Now imagine that some of the 'people' in that chat aren't people at all — they're AI assistants that can do things for you. Write a blog post. Build an app. Sort through a pile of data. And they sit right alongside your human colleagues, answering messages like anyone else would. That's Buzz.

Jack Dorsey built Twitter. Then he built Square, the card reader you see at market stalls. Now he's made this. And it's the most sensible-looking approach to working with AI I've come across in a while — not because it's flashy, but because it's obvious in hindsight. Of course AI tools should live where your conversations already happen.

The detail that matters most: you can bring your existing Claude subscription. No extra fees on top, no per-message billing. That sounds small but it isn't. Most tools that bolt Claude onto the side charge you twice. Buzz doesn't. And you can point different AI assistants at different jobs — use the expensive, powerful model for hard thinking; use the cheaper one for sorting and filing. You could switch the underlying AI model entirely and your workflows in Buzz wouldn't even notice.

There's also a feature called 'Buzz Agent' where you share your computer's AI processing power with others in your community. Your machine runs a small local AI, other people call on it to get work done. It's early and rough around the edges, but the idea is interesting — shared AI infrastructure for communities rather than just big companies.

Buzz is developer preview, which means it has real rough edges. Automations were glitchy in the demo. Sharing agents between teammates didn't work reliably. But the structure is good. It threads conversations properly, something Telegram can't do. It has a mobile app. It keeps projects, code, and AI conversations in one place instead of scattered across five different apps. For anyone running AI-first work on their own or with a small team, that consolidation matters more than people tend to admit until they've felt the pain of not having it.


## Vault Capture

**Status:** committed
**Commit:** `8ae73499a2a0677c58921d5940e29bbd37f7e7bc`
**Raw source:** `/Users/snoopdog/OG/vault/raw/2026-07-30_W0r8xrWIYGw_6bd205ba9ccb_multi-agent-orchestration.md`

### multi-agent-orchestration
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/multi-agent-orchestration.md`  
**Why here:** Buzz's core architecture treats agents as peers and supports routing tasks across multiple model tiers simultaneously.

- Buzz treats AI agents and humans as equal chat participants in a Slack-like interface.
- Buzz Agent lets community members share local compute to run AI models for others.
- Tasks route to different model tiers automatically — Opus for analysis, Sonnet for simpler work.

### agentic-workflows
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agentic-workflows.md`  
**Why here:** Buzz's workflow feature — triggers on keywords, schedule-based automation, webhook actions — is a native agentic workflow layer inside a chat UI.

- Buzz treats AI agents and humans as equal chat participants in a Slack-like interface.
- Workflow automation triggers tasks based on message keywords, schedules, or webhooks.

### claude-code-agent-patterns
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/claude-code-agent-patterns.md`  
**Why here:** Buzz passes through Claude subscriptions rather than billing per-API call, and allows model-switching under a persistent agent identity — a significant pattern for cost-aware orchestration.

- Existing Claude subscriptions work inside Buzz — no extra per-use API billing on top.
- Tasks route to different model tiers automatically — Opus for analysis, Sonnet for simpler work.

### solo-operator-stack
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/solo-operator-stack.md`  
**Why here:** Buzz consolidates conversations, projects, code, and agent orchestration into one workspace — directly relevant to the solo-operator need to reduce app-switching overhead.

- Buzz treats AI agents and humans as equal chat participants in a Slack-like interface.
- Existing Claude subscriptions work inside Buzz — no extra per-use API billing on top.
- Workflow automation triggers tasks based on message keywords, schedules, or webhooks.

### agent-tools
**Action:** updated  
**Path:** `/Users/snoopdog/OG/vault/wiki/agent-tools.md`  
**Why here:** Buzz is itself a new category of agent tooling — a workspace-native harness that abstracts the underlying model runtime.

- Buzz treats AI agents and humans as equal chat participants in a Slack-like interface.
- Existing Claude subscriptions work inside Buzz — no extra per-use API billing on top.
- Buzz Agent lets community members share local compute to run AI models for others.
- Workflow automation triggers tasks based on message keywords, schedules, or webhooks.
- Tasks route to different model tiers automatically — Opus for analysis, Sonnet for simpler work.
