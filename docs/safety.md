# Safety

An autonomous agent that can write to your production store is a liability unless it physically cannot do the dangerous thing without a human. The Smithery's safety model is built from that premise. It is not advice in a prompt — it is enforced infrastructure.

## The four rails

### 1. Protected-ID refuse-list

A single source-of-truth file lists specific items that automation must **never** mutate — by exact ID, with the forbidden actions named per item (e.g. "never delete," "never change status"). Every bulk-mutation script across the guild consults it before acting. Overriding an entry requires an explicit human acknowledgment — never silent.

### 2. Bulk-mutation contract + human gate

Any task that changes many items at once must carry a **contract** proving the input list was verified before execution:

- a **target count** and **kind** (what's being changed),
- a **classification method** (how the list was derived),
- and a **validated sample** — a human-or-agent-verified spot-check of real items, not just a filter.

The dispatching layer attaches the contract; the gateway validates it; the executing agent **refuses to run** without it. And when the change exceeds a small threshold, the gateway **does not execute at all** — it parks the task as *awaiting approval* and surfaces a one-click approval action on Mission Control. A human says yes, or it doesn't happen.

> This rail exists because of a real incident: a "trusted upstream classification" plus a single status filter was *not* enough, and a bulk rename touched dozens of products before anyone could intervene. The contract closes exactly that gap.

### 3. Approval gates on anything irreversible

Deploying to the live storefront, mass status or price changes, deleting data, spending money — none of it happens on an agent's own authority. The agent does all the safe preparation and dry-run work first, then stops and asks. Read-only analysis never needs a gate; irreversible writes always do.

### 4. Incident postmortems as shared memory

When something goes wrong — a live-site breakage, a coordination failure, a misfire requiring a revert — the responsible agent files a structured **incident**: root cause, blast radius, corrective actions, and the memories added so it never recurs. Incidents render on Mission Control for human visibility, and the lessons become memory the *entire* guild reads. The system gets safer every time it's stressed.

## Hard rules every agent carries

- Never modify another agent's files without explicit human approval.
- Never make purchases or spend money.
- Never delete files — quarantine or ask.
- Never read secret/credential files.
- Stay in your lane; when scopes touch, consult — don't assume.

## The principle

Autonomy and safety are usually framed as a trade-off. The Smithery's answer is to make the **safe path the only path**: the dangerous action is structurally unavailable without a human, so agents can be trusted to run fast on everything else.
