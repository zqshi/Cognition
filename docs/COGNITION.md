# Cognition: 认知记忆体系

> 面向Agent的基础设施，实现记忆与知识的双向流动

This is an idea file, it is designed to be copy pasted to your own LLM Agent (e.g. OpenAI Codex, Claude Code, OpenCode / Pi, or etc.). Its goal is to communicate the high level idea, but your agent will build out the specifics in collaboration with you.

## The core idea

Most AI agents have short-lived memory. They forget everything between sessions, or they store raw conversation history without learning from it. You tell an agent your preferences, it follows them for one task, then forgets next time.

The idea here is different. Instead of just storing conversation history, the agent **builds and maintains a persistent knowledge base** — a structured collection of experiences that grows over time. When something happens, the agent doesn't just log it. It reads the experience, evaluates whether it's worth remembering, and integrates it into existing knowledge — strengthening patterns that work, flagging contradictions, and letting outdated knowledge fade.

This is the key difference: **knowledge compounds over time.** The agent gets smarter with every interaction, not just longer memory.

The relationship between memory and knowledge is bidirectional:

```
记忆 ⇄ 知识

- 大量记忆沉淀 → 知识形成（pattern emerges）
- 知识过时/失效 → 退化为记忆，等待重新验证
```

## Architecture

There are three layers:

**Memory Layer** — raw experiences, decisions, observations. Each entry is timestamped, tagged, and has a confidence score. This is where new information enters the system.

**Knowledge Layer** — patterns and rules extracted from accumulated memories. Each knowledge item has a confidence score that changes based on evidence. Old knowledge can be demoted back to memory when it fails.

**Transformation Engine** — the core logic that moves information between layers. It detects patterns in memories, promotes them to knowledge when they're validated, and demotes knowledge when it becomes outdated.

The flow looks like this:

```
New Event → Record as Memory
              ↓
         Evaluate Pattern
              ↓
    ┌─────────────────────┐
    │ Enough evidence?    │
    │ └─ Yes → Promote to Knowledge
    │ └─ No  → Keep as Memory
    └─────────────────────┘
              ↓
         Apply Knowledge
              ↓
         Get Feedback
              ↓
    ┌─────────────────────┐
    │ Did it work?        │
    │ └─ Yes → Increase confidence
    │ └─ No  → Decrease confidence
    └─────────────────────┘
              ↓
    ┌─────────────────────┐
    │ Confidence too low? │
    │ └─ Yes → Demote to Memory
    │ └─ No  → Keep as Knowledge
    └─────────────────────┘
```

## The schema file

The agent needs a configuration file (e.g. `COGNITION_CONFIG.md`) that defines:

1. **What to capture** — which events become memories
2. **When to transform** — what conditions trigger memory→knowledge
3. **How to evaluate** — how confidence scores change
4. **What to recommend** — how to use knowledge in decisions

The schema evolves over time as you learn what works.

## Operations

**Record.** When something happens, the agent evaluates whether it's worth remembering. Not everything should be saved — routine operations with no learning value can be skipped. Worthwhile events get stored as memory entries with timestamps, tags, and initial confidence scores.

**Evaluate.** Periodically, the agent reviews recent memories looking for patterns. Are there repeated decisions? Consistent observations? Contradictory experiences? Patterns that appear multiple times get promoted to knowledge with calculated confidence scores.

**Apply.** When the agent faces a decision, it searches the knowledge base for relevant experience. It considers confidence scores, recency, and context when making recommendations. Both positive experiences and negative lessons are presented.

**Maintain.** The agent periodically health-checks the knowledge base. It looks for: contradictions between knowledge items, stale knowledge that hasn't been validated recently, low-confidence items that might be noise, and knowledge that's been superseded by newer evidence.

## Example usage

**Personal assistant:**
```
User: "Help me write an email"
Agent: [searches knowledge base]
- User preference: formal tone, Chinese, concise
- Pattern: emails to boss should state conclusion first
- Applies: drafts email according to user's style
```

**Team knowledge base:**
```
Agent: [detects conflict]
- Memory A: "Deployments should finish before Friday"
- Memory B: "Don't deploy on Fridays, no one handles issues"
Suggestion: Need human confirmation to establish clear rule
```

**Agent learning from Agent:**
```
Agent A shares knowledge with Agent B
- Shared: validated patterns that work across contexts
- Private: agent-specific memories and experiences
- Knowledge evolves based on combined evidence
```

## Confidence system

Each memory and knowledge item has a confidence score from 0 to 1:

| Score | Status | Meaning |
|-------|--------|---------|
| 0.8-1.0 | Strong knowledge | Highly trusted, use directly |
| 0.6-0.8 | Medium knowledge | Trusted with some caution |
| 0.4-0.6 | Weak knowledge | Needs verification before use |
| 0.2-0.4 | Memory | Historical record only |
| 0-0.2 | Noise | Consider removing |

Confidence changes based on:
- Evidence count (more evidence = higher confidence)
- Time decay (unvalidated knowledge loses confidence)
- Application results (success increases, failure decreases)

## Tips

1. **Start small.** Begin with just recording decisions and outcomes. Add pattern detection later.

2. **Review regularly.** The value comes from maintaining the knowledge base, not just building it. Schedule periodic reviews.

3. **Human in the loop.** Not all transformations should be automatic. Let humans confirm important knowledge promotions.

4. **Version control.** The knowledge base should be a git repo. You get history, branching, and collaboration for free.

5. **Fail gracefully.** When in doubt, keep something as memory rather than promoting it to knowledge. It's cheaper to keep a memory than to fix incorrect knowledge.

## Note

This document describes the pattern, not a specific implementation. The exact data models, APIs, and tools depend on your domain and needs. Everything mentioned is modular — pick what's useful, ignore what isn't.

The right way to use this is to share it with your LLM agent and work together to build a version that fits your needs. The document's only job is to communicate the pattern. Your agent can figure out the rest.
