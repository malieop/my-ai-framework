# Plan: Bug Investigator Agent (`bug-investigator`)

## Goal
Create a token-efficient, read-only bug investigation agent (`bug-investigator`) modeled after `efficient-plan`. It investigates bugs, records confirmed facts, logs, and findings in `bug-analysis/<bug-slug>/`, and outputs a root-cause analysis + fix plan without modifying application code.

## Confirmed Decisions
- **Framework-managed**: Lives in `my-ai-framework` and links into `~/.config/opencode/` via `scripts/install_opencode.py`.
- **Lean architecture**: Self-contained role instructions (`agents/bug-investigator.md`), OpenCode adapter (`adapters/opencode/agents/bug-investigator.md`), command (`adapters/opencode/commands/bug-investigation.md`), and template (`templates/bug/findings.md`).
- **Workspace artifact directory**: `bug-analysis/<bug-slug>/` per bug investigation:
  - `findings.md` — Primary artifact: symptoms, confirmed facts (`path:line`), ruled-out hypotheses, root cause, and proposed fix plan.
  - Supporting files (`logs.txt`, `traces.json`, `queries.md`, etc.) — Offload raw logs, stack traces, or telemetry payloads to files in `bug-analysis/<bug-slug>/` instead of repeating them in chat context, keeping token usage low.
- **Strict permissions**:
  - Allow `edit` and `write` under `bug-analysis/**` (any file extension for logs/traces/markdown).
  - Deny all other edits/writes and deny edits to `**/my-ai-framework/**`.
  - Allow read-only inspection (`read`, `glob`, `grep`, `question`, `plan_exit`, and available research subagents).
- **Guardrails & Efficiency**:
  - Includes the **Exploration Loop Guardrail** (max 2 unproductive rounds per hypothesis/topic, 3 hard max -> report Known/Unknown/Tried and ask user).
  - Includes **Command & RTK Usage Rules** and **STE100 & Token Efficiency Rules**.

## Target Files

### New Files
1. `agents/bug-investigator.md` — Portable role instructions:
   - Read-only code rules; writes restricted to `bug-analysis/<bug-slug>/`.
   - Context-offloading rule: save large logs, stack traces, or DQL results into `bug-analysis/<bug-slug>/logs.*` and cite line ranges in `findings.md`.
   - Exploration Loop Guardrail (per hypothesis/topic).
   - 5-Phase Investigation Workflow:
     1. **Intake & Triage**: Create `bug-analysis/<bug-slug>/`, record symptoms and reproduction context.
     2. **Evidence & Fact Gathering**: Parallel `explore` / telemetry subagents; save raw logs to `bug-analysis/<bug-slug>/` files; record confirmed facts with `path:line`.
     3. **Hypothesis & Root Cause**: Formulate and test hypotheses against code/logs; log ruled-out paths so they are not re-investigated.
     4. **Fix Plan & Findings**: Write `bug-analysis/<bug-slug>/findings.md` using the template (Root cause + Proposed Changes + Verification steps).
     5. **Handoff**: Present concise STE100 summary and call `plan_exit` (or hand off to `build`).
   - Command & RTK rules + STE100 output template.
2. `templates/bug/findings.md` — Concise template for `bug-analysis/<bug-slug>/findings.md`:
   - `## Summary & Symptoms`
   - `## Confirmed Facts & Evidence` (links to code `path:line` and local `logs.*` files)
   - `## Hypotheses Tested` (`Confirmed` / `Ruled out` with reason)
   - `## Root Cause`
   - `## Proposed Fix Plan` (files to change + verification steps)
3. `adapters/opencode/agents/bug-investigator.md` — OpenCode primary agent adapter:
   - Frontmatter permissions: allow `read`, `glob`, `grep`, `question`, `plan_exit`, `skill`, `webfetch`, `websearch`; allow `edit` and `write` on `bug-analysis/**`; deny `edit`/`write` on `*` and `**/my-ai-framework/**`; allow read-only `rtk git` / `rtk gh` shell commands.
   - Loads `<framework-root>/agents/bug-investigator.md`.
4. `adapters/opencode/commands/bug-investigation.md` — Slash command `/bug-investigation`:
   - Routes `$ARGUMENTS` to `bug-investigator` agent.

### Modified Files
5. `.opencode/opencode.jsonc` — Add `bug-investigator` to the framework repo's self-edit denial guard.
6. `adapters/opencode/README.md` — Document `bug-investigator` agent and `/bug-investigation` command in installed links.
7. `README.md` — Add a short section on running a bug investigation with `bug-investigator`.
8. `tests/test_framework.py` & `tests/test_opencode_runtime.py` — Register new files in `DOCUMENTS`, update agent/command adapter checks, and update `.opencode/opencode.jsonc` agent set assertion.

## Verification
1. Run `rtk python3 -B -m unittest discover -s tests -v` to verify all structural and install tests pass.
2. Run `rtk python3 -B scripts/install_opencode.py --dry-run` and `rtk python3 -B scripts/install_opencode.py` to link `bug-investigator` into `~/.config/opencode/`.
3. Verify symlinks exist in `~/.config/opencode/agents/bug-investigator.md` and `~/.config/opencode/commands/bug-investigation.md`.
