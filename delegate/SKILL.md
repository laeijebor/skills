---
name: delegate
description: Delegate coding, code review, or a build-review-refine loop to a matrix-routed agent. Use when asked to hand off implementation, run a dual-pass review, or invoke delegate code, review, or rigorous; default Codex delegate is GPT-6.2 Sol.
---

# Delegate

Keep the orchestrator's work to scoping, routing, briefing, verification, triage, and presentation. Read these files in this skill directory before delegating:

- `references/capability-matrix.md` — choose a model and effort for the task.
- `references/handoff-packet.md` — write a standalone task packet and specify the return contract.
- `references/runtimes.md` — invoke the chosen runtime and apply isolation and verification policies.

Choose the workflow the user requested:

- **Code:** Scope the task, split only clearly independent work, route using the matrix, send the packet, independently verify checks and diff, and report changed files and residual risks. An explicit model or wait/background preference from the user takes precedence. On verification failure, resume the delegate with a narrow delta. Do not silently implement its task yourself.
- **Review:** Select the dirty working tree (including untracked files), or compare the branch to the requested base/default-branch merge-base. Run defect and adversarial reviews in parallel in read-only mode; by default use `gpt-6.2-sol` at high effort. Verify citations, dedupe, and label each finding adopt/reject/your call. Present findings and ask the user which to apply before delegating any fixes.
- **Rigorous:** Delegate the build, independently verify, run the two review passes, and delegate fixes for blocking findings. Review again after refinement, with at most two refinement passes. Report unresolved findings and failed checks honestly.

On Claude Code, the plugin's `/delegate:code`, `/delegate:review`, and `/delegate:rigorous` commands provide the detailed command flows. On other hosts, use this skill directly and adapt runtime-specific tool names (for example, the host's question or agent tool). Use only runtimes and background execution supported by the current host; the Codex CLI path in `references/runtimes.md` is available from any host with `codex` installed. Respect the host's delegation and permission rules.
