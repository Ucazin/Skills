---
name: gsd-ai-integration-phase
description: "Generate an AI design contract (AI-SPEC.md) for phases that build AI systems — framework selection, implementation guidance, domain context, and evaluation strategy. Inserts between discuss-phase and plan-phase."
argument-hint: "[phase] [--text] [--skip-ai-spec]"
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
  - WebFetch
  - WebSearch
  - mcp__context7__*
---

<objective>
Generate an AI design contract (AI-SPEC.md) for a roadmap phase that involves building an AI system. Orchestrates gsd-framework-selector → gsd-ai-researcher → gsd-domain-researcher → gsd-eval-planner with a validation gate.

AI-SPEC.md locks four things before the planner creates tasks:
1. Framework selection (with rationale and alternatives)
2. Implementation guidance (correct syntax, patterns, pitfalls from official docs)
3. Domain context (practitioner rubric ingredients, failure modes, regulatory constraints)
4. Evaluation strategy (dimensions, rubrics, tooling, reference dataset, guardrails)

This prevents the two most common AI development failures: choosing the wrong framework for the use case, and treating evaluation as an afterthought.

**Orchestrator role:** Parse arguments, validate phase, check prerequisites, spawn the four AI agents in sequence, run the validation gate, write AI-SPEC.md, and route the user to /gsd:plan-phase.
</objective>

<execution_context>
@$HOME/.claude/get-shit-done/workflows/ai-integration-phase.md
@$HOME/.claude/get-shit-done/references/ui-brand.md
</execution_context>

<runtime_note>
**Copilot (VS Code):** Use `vscode_askquestions` wherever this workflow calls `AskUserQuestion`. They are equivalent — `vscode_askquestions` is the VS Code Copilot implementation of the same interactive question API. Do not skip questioning steps because `AskUserQuestion` appears unavailable; use `vscode_askquestions` instead.
</runtime_note>

<context>
Phase number: $ARGUMENTS (optional — auto-detects next unplanned phase if omitted)

**Flags:**
- `--text` — Use plain-text numbered lists instead of TUI menus (required for `/rc` remote sessions and non-Claude runtimes)
- `--skip-ai-spec` — Reserved passthrough; the workflow no-ops AI-SPEC generation if set

Normalize phase input before any directory lookups.
</context>

<process>
Execute the workflow referenced in execution_context end-to-end.
Preserve all workflow gates (initialize, prerequisites, existing-AI-SPEC check, the four agent spawns, validation gate, AI-SPEC.md write, routing).
</process>
