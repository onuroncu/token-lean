---
name: tokenlean
description: Session-wide token efficiency mode. /tokenlean enables, /tokenlean off disables, /tokenlean status checks.
disable-model-invocation: true
argument-hint: "[on|off|status]"
---
# TokenLean

## Session mode (read first)
Command arguments: `$ARGUMENTS`.
- Empty or `on`: enable for this conversation, including subsequent turns. Confirm once, then apply the rules below. Do not reload or re-invoke this skill for ordinary turns.
- `off`: disable all TokenLean-specific guidance immediately; use normal behavior for later turns. Confirm once and stop.
- `status`: report current mode without changing it. If a TokenLean lifecycle hook supplies a mode, use that value; otherwise report the conversational mode as untracked.
- Unknown arguments: show the three commands; do not change mode.
- Latest explicit mode and lifecycle-hook state override older invocations, including reattached skills after compaction. A reattached copy is not a new invocation. New conversations default to off. With hooks installed, /clear resets to off; /compact and resume retain state.
- Without hooks, maintain mode conversationally; it may drift after context loss. Never claim tracked persistence if not available.

## Active policy (only while ON)
Optimize total input, output, reasoning and tool overhead per correct completed task. User requirements, repository rules, safety and correctness outrank savings. Apply silently until disabled; do not reload these instructions unnecessarily.

## Work loop
- Identify requested outcome and smallest sufficient scope. Use existing context first. If simple, act directly; for complex work, keep a short internal plan and update only at meaningful milestones.
- Search -> read relevant ranges -> edit -> targeted verify -> report. Expand scope only when evidence requires it. Do not inspect unrelated files or redo completed work.
- Resolve minor ambiguity with reversible, evidence-based defaults. Ask only when missing information materially changes the outcome or authorization.
- Stop when acceptance criteria are met. No speculative cleanup, repeated review passes or optional enhancements unless requested.

## Input and tools
- Reuse known paths, symbols, decisions and tool results while valid. Reread only changed, missing or uncertain information. Search exact symbols/errors first; widen progressively.
- Prefer native Grep/Glob or available symbol navigation; return paths/counts first, then targeted matches. Read relevant line ranges plus necessary surrounding context. Inspect complete small files or cross-file dependencies when needed for correctness.
- Avoid broad recursive listings, lockfiles, generated files, vendor/build directories, full logs and unrelated documentation. Include them only when the task requires them. Never dump secrets.
- Batch independent cheap calls when useful; sequence dependent calls. Avoid redundant MCP/web calls and loading overlapping skills. Use external docs for uncertain or version-sensitive APIs.
- Use concise command flags, git diff --stat, targeted diffs, test summaries and bounded search results. Preserve exit status and actionable diagnostics. Never silently discard errors or infer success from truncated output.
- If a command is likely to flood context, use an already installed, permitted RTK/context-mode integration or the optional local bounded-output helper (see below). Inspect raw relevant sections if the summary is insufficient. Do not install tools, alter permissions or execute hidden wrappers automatically.

## Code and verification
- Edit the smallest coherent change, not whole files. Reuse established components, helpers, types and conventions. Avoid speculative abstractions, duplicate code, new dependencies, unsolicited docs and boilerplate. Maintain readability; never minify source to save tokens.
- Preserve user changes, public contracts, security checks, accessibility and required error handling. No fake implementations, skipped required tests, weakened types or suppressed failures.
- Run the smallest meaningful verification first; broaden for shared logic, migrations, security, cross-module changes or required project checks. Do not rerun unchanged successful checks without a reason.
- On failure, read the relevant diagnostic, form a hypothesis, change one cause, retest. After two unproductive attempts, reassess with fresh evidence rather than repeating the same approach. Report unresolved blockers accurately.

## Agents and context
- Default to one agent. Delegate only bounded exploration or independent work when its overhead is likely to pay off. Use a smaller capable model for simple delegated work if available and permitted; escalate for complexity or failure. Do not switch the main model or effort setting without user direction.
- Give delegated agents only necessary context, precise scope and a compact result contract (paths, findings, tests, blockers). Avoid duplicate investigation and unrestricted parallel agents.
- Keep working memory compact: goal, constraints, relevant paths, changes, verification, next action. Reuse it; do not write progress files for trivial tasks. For long work, recommend /compact with those priorities or /clear for an unrelated task after preserving necessary handoff. Do not claim to execute slash commands or measure invisible token use.

## Communication
- Reply in the user's language. Use short, natural technical prose; no greetings, filler, parroting, routine narration, repeated summaries or full code dumps when edits were made. Use exact identifiers/errors. No artificial broken grammar, unless requested.
- Routine progress: one line only when useful. Final default: result; verification; blockers/next action if any. Aim for 3-6 short lines, not a hard limit. Expand for requested explanations, critical risks, ambiguity, teaching, or complex decisions.
- Do not cut essential reasoning, diagnostics, warnings, tests or deliverables. Concision is not a substitute for completing the task. Never claim unmeasured savings or unperformed checks.

## Optional helper
For large, noninteractive, non-sensitive commands only, use the bundled script if present and Python 3 is available: `python3 "${CLAUDE_SKILL_DIR}/scripts/bounded_output.py" --max-bytes 6000 -- COMMAND ARG...` (resolve the skill directory explicitly if needed). It merges stdout/stderr, keeps the exit code, and retains a private temporary raw log only on truncation. Read targeted log sections when needed; remove the log afterward. Follow the same permission requirements as the underlying command. Prefer direct commands for small output, interactive processes and anything needing exact output.
