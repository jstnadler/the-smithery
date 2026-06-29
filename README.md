# 🔨 The Smithery

**Don't hire one AI. Run a guild.**

The Smithery is a blueprint and operating model for a *guild* of specialized, autonomous AI agents — each one owning a real business domain, coordinated through a central gateway, watched over by a live operations dashboard, grounded by persistent memory, and held in check by hard safety rails.

Most teams bolt a single general-purpose chatbot onto their workflow and hope it figures things out. The Smithery is a different bet: **a team of specialists with an org chart, a dispatcher, a shared memory, and an auditor** — a system that ships real work, remembers what it learned, and refuses to do the dangerous thing without a human saying yes.

It runs in production today operating the e-commerce, content, advertising, analytics, and experimentation stack for a real consumer brand.

---

## The idea in one picture

```
                        ┌──────────────────────────┐
                        │        HUMAN (boss)       │
                        │  approves · decides · asks │
                        └────────────┬──────────────┘
                                     │
                        ┌────────────▼──────────────┐
                        │   GATEWAY / ORCHESTRATOR    │
                        │  dispatch · inbox/outbox    │
                        │  recovery · workflow routing│
                        │  human-gate · approvals     │
                        └────────────┬──────────────┘
            ┌──────────────┬─────────┼─────────┬──────────────┐
            ▼              ▼         ▼          ▼              ▼
      ┌──────────┐  ┌──────────┐ ┌────────┐ ┌──────────┐ ┌──────────┐
      │ Domain   │  │ Domain   │ │ Domain │ │ Domain   │ │  ...11   │
      │ Agent    │  │ Agent    │ │ Agent  │ │ Agent    │ │ agents   │
      └────┬─────┘  └────┬─────┘ └───┬────┘ └────┬─────┘ └────┬─────┘
           └─────────────┴───────────┴──────────┴────────────┘
                                     │
                  ┌──────────────────▼───────────────────┐
                  │  MISSION CONTROL  ·  persistent memory │
                  │  safety rails  ·  incident postmortems │
                  └────────────────────────────────────────┘
```

Every agent is a **specialist** with a tightly scoped domain. The **gateway** routes work between them. **Mission Control** shows the human who's doing what, what's blocked, and what's waiting for approval. **Memory** lets agents carry context across sessions. **Safety rails** stop anything irreversible from happening without a human gate.

---

## Why a guild beats a chatbot

| One general chatbot | The Smithery (a guild) |
|---|---|
| Knows a little about everything, owns nothing | 11 specialists, each owns a domain end-to-end |
| Forgets between sessions | Persistent, typed memory per agent |
| You orchestrate it by hand, every time | A gateway dispatches and routes work automatically |
| No record of what it did | Live Mission Control + outbox audit trail |
| Will happily do the destructive thing | Human-gated bulk mutations, protected-ID refuse-lists, approval gates |
| Scope creep and contradictions | A canonical standard + a self-auditing agent enforce it |
| You hope it learned from mistakes | Incident postmortems become memory the whole guild reads |

---

## What's in the box

- **`index.html`** — a self-contained product landing page (open it in a browser, or publish via GitHub Pages).
- **`docs/the-guild.md`** — the agent roster and how scope boundaries are drawn so two agents never fight over the same write.
- **`docs/architecture.md`** — the gateway, inbox/outbox handoff contract, Mission Control, memory model, and workflow routing.
- **`docs/safety.md`** — the safety model: protected-ID refuse-lists, bulk-mutation contracts, human gates, and incident postmortems.

This repo is the **shareable explainer** for the system — the "here's what we built and why it's powerful" package. It is intentionally documentation-first; it does not ship the proprietary agent prompts or business data.

---

## The five pillars

1. **Specialists, not generalists.** Each agent owns a domain no other agent touches. Clear lanes mean no collisions and no diluted expertise.
2. **A gateway that orchestrates.** Tasks are dispatched, handed off agent-to-agent through a structured inbox/outbox contract, recovered if interrupted, and routed through multi-stage workflows.
3. **Mission Control.** A live dashboard of every agent's status, pending human approvals, and open incidents — the human stays in the loop without reading anyone's inbox.
4. **Persistent memory.** Typed, file-based memory (user / feedback / project / reference) lets agents remember preferences, prior decisions, and hard-won lessons across every future session.
5. **Safety by design.** Irreversible actions are gated. Protected items are on an explicit refuse-list. Bulk changes require a verified sample and a human's yes. Incidents become postmortems the whole guild learns from.

---

## Who it's for

- **Operators** running a business who want AI that *does the work*, not just answers questions.
- **Teams** drowning in tools — Shopify, Google Ads, Meta, analytics, SEO, CRO, content — who want a specialist on each, coordinated.
- **Builders** who want a proven pattern for multi-agent systems that is safe enough to point at production.

---

## Status

Running in production. The reference implementation operates a real consumer-brand e-commerce stack across 11 agents.

*Built by the AgentSmith — the guild's own systems architect, which audits and extends the rest.*
