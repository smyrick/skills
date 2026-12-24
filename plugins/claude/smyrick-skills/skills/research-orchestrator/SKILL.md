---
name: "research-orchestrator"
description: "Coordinate research with authorized persistence and return a reusable evidence handoff. Use when planning or decision work needs multiple focused passes, persistent findings, recovery, or a reusable evidence handoff."
disable-model-invocation: false
user-invocable: true
---

# Research Orchestrator

Return verified findings for the caller’s plan or decision. Own the research assignments, shared metadata, retries, persisted findings and synthesis. When a planner delegates research, act as one worker. The caller handles user updates, approvals, downstream decisions and final output. Route material findings or changes of direction through that caller. For direct requests, report them to the user when progress updates are supported.

## Workflow

### 1. Scope and Bound the Run

Read the [research protocol](references/research-protocol.md) for tiers, budgets, storage and evidence requirements. Confirm that the request benefits from multiple passes or persistent findings; return Tier 0 work to the calling workflow instead of creating artifacts.

Routing to or invoking this skill does not authorize persistent writes. Without explicit authorization, do not create a research folder or temporary run; return findings in the current context and stop before the durable workflow.

For authorized durable work, define the goal, scope, sanitized constraints, research questions, stable slug, storage choice, and explicit limits on agents, nesting, waves, time or tokens where observable, and marginal research value. Define one total pass budget: every initial assignment, independent review, retry, and reassignment consumes a pass, including failed or partial attempts.

### 2. Initialize Shared Context

Use the approved destination or, if none was specified, follow the protocol’s ignored-directory and temporary-storage fallbacks. Never place unignored files in a repository without explicit consent, and never persist secrets or sensitive personal information.

Inspect the proposed slug before writing. Resume matching, usable work or create a versioned run. Never overwrite unrelated evidence. The parent owns `RUN.md`, `CONTEXT.md` and `INDEX.md`. Record identity, status, freshness, budget, storage choice and resume or version history before launching work.

### 3. Launch Focused Research

Follow the [agent lifecycle](references/agent-lifecycle.md). With no authorized delegation, run bounded passes sequentially under the same budget and evidence rules. Label these as local work. Sequence dependent questions and parallelize only independent work. Give each assignment a clear objective, firm limits, and suggested starting boundaries that leave room for relevant exploration. The parent allocates each attempt a unique ID, owner and findings path, tracks status and retains exclusive control of shared metadata.

Require exact file-and-line evidence for codebase claims and URLs plus relevant publication and access dates for web claims. Findings are working notes; cited files and sources remain authoritative.

### 4. Recover and Synthesize

Record the status of every attempt. If a method fails, try a different source or method within the assigned scope and budget. Keep other independent questions moving. Count each retry, reassignment or replacement pass against the original budget and preserve failed attempts.

Reopen material sources, including evidence against the caller’s hypothesis. Resolve contradictions where possible and explain what uncertainty remains. Stop when added research is unlikely to change a downstream decision or when a recorded budget limit is reached.

Reconcile the index with the actual findings. Give each attempt a terminal status and account for every material question as complete, partial, blocked or out of scope. If storage fails, return available findings in context and identify what was not saved. Ask before changing an expressly required destination.

### 5. Deliver a Research-Only Handoff

Use the [research handoff](references/handoff.md). Include the run location, status, research date, evidence, confidence, contradictions, unresolved questions, and recommended downstream workflow.

Do not turn the handoff into an implementation plan or make the final decision. Keep facts, inferences, and possible implications distinct so the calling skill or user can decide.
