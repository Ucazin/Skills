---
name: gsd-secure-phase
description: "Verify threat mitigations for a completed phase — confirm each PLAN.md threat-register disposition is resolved in the implementation, then write/update SECURITY.md. Blocks advancement while threats remain open."
argument-hint: "<phase-number> [--text]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
---

<objective>
Verify the security threat mitigations of a COMPLETED phase. Reads each PLAN.md `<threat_model>` (STRIDE register + trust boundaries) and each SUMMARY.md `## Threat Flags`, classifies every threat CLOSED/OPEN against the actual implementation, and produces (or updates) `{padded_phase}-SECURITY.md`.

Two register origins:
- `register_authored_at_plan_time: true` — the plan declared a threat model → the auditor VERIFIES each mitigation exists (does not invent new threats).
- `register_authored_at_plan_time: false` — legacy phase with no plan-time threat model → the auditor runs in retroactive-STRIDE mode (builds a register from implementation files first, then verifies).

**Orchestrator role:** parse args, run init, detect input state (A audit existing / B run from artifacts / C not-executed → exit), build the threat register, apply the short-circuit rule, spawn the gsd-security-auditor with full context, write/update SECURITY.md, commit, and surface routing. If `threats_open > 0` after all options, BLOCK advancement (emit no next-phase routing).
</objective>

<execution_context>
@$HOME/.claude/get-shit-done/workflows/secure-phase.md
@$HOME/.claude/get-shit-done/references/ui-brand.md
</execution_context>

<available_agent_types>
- gsd-security-auditor — Verifies threat mitigation coverage against the implementation.
</available_agent_types>

<runtime_note>
**Copilot (VS Code):** use `vscode_askquestions` wherever the workflow calls `AskUserQuestion` (they are equivalent). Do not skip the user gate because `AskUserQuestion` appears unavailable.
**Text mode:** if `--text` is in the arguments or `workflow.text_mode` is true, replace every `AskUserQuestion` with a plain-text numbered list.
</runtime_note>

<context>
Phase: the first positional argument is the phase number (e.g. "9" or "09").
Config gate: the workflow checks `workflow.security_enforcement` — exits cleanly if false.
Context files (init JSON, PLAN/SUMMARY/SECURITY paths) are resolved inside the workflow via `gsd-sdk query init.phase-op`.
</context>

<process>
This skill is a thin dispatch layer. Parse arguments and execute the workflow at
`$HOME/.claude/get-shit-done/workflows/secure-phase.md` end-to-end, preserving every gate:
- security_enforcement config gate (exit if false)
- input-state detection (A/B/C)
- threat-register construction + `register_authored_at_plan_time` flag
- the short-circuit rule (threats_open:0 + authored-at-plan-time → straight to write SECURITY.md; threats_open:0 + NOT authored → retroactive-STRIDE, do not skip)
- the user accept/verify/cancel gate
- spawning gsd-security-auditor with the complete threat register + files-to-check + constraints
- writing/updating SECURITY.md from the template
- the ENFORCING GATE: threats_open > 0 BLOCKS advancement (no next-phase routing)
- commit + results/routing
</process>
