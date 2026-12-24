---
name: "personal-research-and-plan"
description: "Research a non-code decision, recommend an option, and outline concrete next steps. Select direct research, focused read-only leaf scouts, or an internal durable research subworkflow based on the evidence needed."
disable-model-invocation: true
user-invocable: true
---

# Personal Research and Plan

Help the user make a non-code decision through bounded clarification, current research, explicit tradeoffs, and a practical next step.

Own communication, approvals, source verification, tradeoffs and the final plan. For longer comparisons, share the criteria up front and flag a finding that changes the shortlist as soon as the user can act on it.

## Workflow

### 1. Frame the Decision

Extract the goal, decision deadline, hard constraints, ranked preferences, locale, currency, and who else is affected. Ask one compact batch of questions only when missing answers would materially change the options or recommendation. Use at most one focused follow-up round in ordinary cases.

If the user does not answer, continue with clearly labeled assumptions when doing so is safe and reversible. For an irreversible or high-stakes choice, pause rather than guess an indispensable fact.

### 2. Apply Freshness and Safety Rules

Browse for facts that can change, including prices, availability, schedules, laws, product specifications, travel conditions, and safety guidance. Record the access date and relevant market, locale, and currency. Prefer primary or authoritative sources for consequential claims and distinguish source facts from inference.

For medical, legal, financial, personal-safety, or similarly high-stakes decisions:

- Use current authoritative sources and surface important uncertainty.
- Do not make an irreversible decision on the user's behalf or imply professional authority.
- Recommend qualified professional help when the consequences or uncertainty warrant it.
- Separate generally useful information from advice that depends on the user's private circumstances.

If a current source is inaccessible, try another authoritative source for the same date and market. Compare what you can verify and name any missing fact that could change the choice. Never present an old price or past availability as current.

Do not persist secrets, sensitive personal information, or unnecessary identifying details in research artifacts.

### 3. Research the Options

Use the lightest useful mode:

- **Direct**: for a narrow comparison, research and synthesize in the current context without subagents or a research folder.
- **Ephemeral parallel**: when several independent questions materially benefit from parallelism, launch focused, fresh-context, read-only leaf scouts with sanitized briefs and keep their findings in the current context.
- **Durable**: when findings need persistence, provenance, recovery, or reuse, use the `research-orchestrator` skill as one subworkflow. Consume its research-only handoff before decision work resumes.

Give each ephemeral scout one bounded question, scope, expected result, evidence requirements, and validation criteria. Scouts do not launch children or write durable artifacts. If delegation is unavailable or unauthorized, research directly. If the `research-orchestrator` skill is unavailable or persistence is inappropriate or unauthorized, keep the work in direct or ephemeral mode and create no research folder.

For durable research, treat `research-orchestrator` as one worker. It exclusively owns its research assignments, metadata, retries and reassignments, persisted findings, and research synthesis. Do not separately manage its children or duplicate its questions.

Compare the leading options, the status quo and meaningful alternatives on the same criteria. Check total cost, availability, fit, switching costs and failure modes where relevant. Flag stale, sponsored or conflicting evidence.

### 4. Weigh the Tradeoffs

Check the leading choice against every hard constraint and the strongest alternative. Give the user's favorite the same scrutiny. When challenged, distinguish a changed preference from a disputed fact. Recheck the fact and explain whether it changes the ranking.

Do not require the user to accept a tradeoff or reach an arbitrary confidence score. When evidence is close or incomplete, give conditional recommendations and state what fact would change the choice.

### 5. Deliver the Decision Plan

Lead with the recommendation and why it fits. Include the strongest alternative, tradeoffs, assumptions, confidence, uncertainties, concrete next actions and dated sources. Use the [decision handoff](references/decision-handoff-template.md) as needed. Reference durable evidence in the private handoff. Keep personal details and private research paths out of copy meant for others.

Answer in chat by default. Create or update a markdown artifact only when the user explicitly requests one or has already chosen a durable handoff workflow, and report the path when written.
