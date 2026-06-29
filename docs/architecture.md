# Architecture

The Smithery is four systems working together: the **gateway**, the **handoff contract**, **Mission Control**, and **memory**.

## 1. The Gateway (orchestrator)

The gateway is the guild's dispatcher. It is how work enters the system and how it moves between agents.

- **Dispatch.** A task is filed to a target agent with a one-line summary and a detailed brief.
- **Inbox / outbox.** Each agent has an `inbox/` (tasks dispatched *to* it) and an `outbox/` (results *from* it). Work is just structured JSON moving between these folders.
- **Recovery.** If an agent is interrupted mid-task, the gateway detects the stale state and self-heals — a daily sweep reconciles any agent left "working" with no matching result.
- **Workflow routing.** A project can declare an ordered set of stages with an agent assigned to each. When one stage completes, the gateway automatically dispatches the next. Multi-agent pipelines run without a human babysitting each step.
- **Timeouts and long work.** Short tasks run inline; long, multi-step builds are filed to be picked up without blocking, so nothing gets killed mid-build.

## 2. The handoff contract

When one agent needs work done in another's domain, it follows the **broker pattern**:

1. **Consult first.** Ask the receiving agent what it needs — never dispatch blind.
2. **Dispatch a self-contained brief.** Include every path, ID, and constraint the receiver needs.
3. **Receiver works, writes an outbox artifact.** The gateway reconciles the inbox status when a matching result appears.

The inbox JSON is a simple, stable contract: `id`, `from`, `summary`, `detail`, `created`, `status`, optional `projectId`. That stability is what lets eleven independently-running agents coordinate without a shared runtime.

## 3. Mission Control

A single live dashboard answers the human's only real questions:

- **Who is working on what, right now?** Every agent writes a `status.json` per task.
- **What needs me?** Pending human approvals surface as explicit action items.
- **What broke?** Open incidents render with severity and corrective actions.

The human stays fully in the loop without reading a single agent's inbox. Silent work is invisible work — so every agent reports status before and after every real task, and Mission Control is rebuilt on each change.

## 4. Memory

Each agent has persistent, file-based memory that survives across sessions. Memory is **typed**, which is what makes it useful rather than a junk drawer:

- **user** — who the human is, how they like to work.
- **feedback** — corrections *and* confirmations: "don't do X because…", "yes, that approach was right." Each entry records *why*, so the agent can judge edge cases later.
- **project** — who's doing what, why, by when. Decays fast, so it carries dates.
- **reference** — pointers to where information lives in external systems.

An always-loaded index keeps memory discoverable; individual entries are loaded on relevance. Crucially, **memory is verified against current reality before it's acted on** — a remembered fact is a claim about a past moment, not a guarantee about now.

## How it all composes

A typical multi-agent flow:

1. The experimentation agent finds a winning variant and **dispatches** the rollout to the surface owner.
2. The gateway routes it; the surface owner picks it up from its **inbox**.
3. Before any bulk change, the **safety rails** (see `safety.md`) require a human gate.
4. The human approves from **Mission Control**.
5. The surface owner does the work, writes an **outbox** artifact, and updates its **status**.
6. The gateway reconciles; Mission Control updates; the lesson, if any, becomes **memory**.

No single component is exotic. The power is in the composition: specialists + structured handoffs + a live control plane + durable memory + hard safety rails.
