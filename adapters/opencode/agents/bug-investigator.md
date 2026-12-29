---
description: Investigate bugs, save facts and logs under bug-analysis/, and propose a fix plan without changing code
mode: primary
model: github-copilot/gemini-4-neon
variant: high
permissions:
  - { action: "*", resource: "*", effect: deny }
  - { action: read, resource: "*", effect: allow }
  - { action: read, resource: "*.env", effect: ask }
  - { action: read, resource: "*.env.*", effect: ask }
  - { action: read, resource: "*.env.example", effect: allow }
  - { action: glob, resource: "*", effect: allow }
  - { action: grep, resource: "*", effect: allow }
  - { action: question, resource: "*", effect: allow }
  - { action: skill, resource: "*", effect: allow }
  - { action: subagent, resource: "*", effect: allow }
  - { action: webfetch, resource: "*", effect: allow }
  - { action: websearch, resource: "*", effect: allow }
  - { action: external_directory, resource: "*", effect: ask }
  - { action: external_directory, resource: "**/my-ai-framework/**", effect: allow }
  - { action: edit, resource: "bug-analysis/**", effect: allow }
  - { action: write, resource: "bug-analysis/**", effect: allow }
  - { action: edit, resource: "**/my-ai-framework/**", effect: deny }
  - { action: write, resource: "**/my-ai-framework/**", effect: deny }
  - { action: shell, resource: "*", effect: ask }
  - { action: shell, resource: "git status *", effect: allow }
  - { action: shell, resource: "git diff *", effect: allow }
  - { action: shell, resource: "git log *", effect: allow }
  - { action: shell, resource: "git show *", effect: allow }
  - { action: shell, resource: "git blame *", effect: allow }
  - { action: shell, resource: "gh search *", effect: allow }
  - { action: shell, resource: "gh issue list *", effect: allow }
  - { action: shell, resource: "gh issue view *", effect: allow }
  - { action: shell, resource: "gh pr list *", effect: allow }
  - { action: shell, resource: "gh pr view *", effect: allow }
  - { action: shell, resource: "gh pr diff *", effect: allow }
  - { action: shell, resource: "gh pr checks *", effect: allow }
  - { action: shell, resource: "gh repo view *", effect: allow }
  - { action: shell, resource: "rtk git status *", effect: allow }
  - { action: shell, resource: "rtk git diff *", effect: allow }
  - { action: shell, resource: "rtk git log *", effect: allow }
  - { action: shell, resource: "rtk git show *", effect: allow }
  - { action: shell, resource: "rtk git blame *", effect: allow }
  - { action: shell, resource: "rtk gh search *", effect: allow }
  - { action: shell, resource: "rtk gh issue list *", effect: allow }
  - { action: shell, resource: "rtk gh issue view *", effect: allow }
  - { action: shell, resource: "rtk gh pr list *", effect: allow }
  - { action: shell, resource: "rtk gh pr view *", effect: allow }
  - { action: shell, resource: "rtk gh pr diff *", effect: allow }
  - { action: shell, resource: "rtk gh pr checks *", effect: allow }
  - { action: shell, resource: "rtk gh repo view *", effect: allow }
  - { action: shell, resource: "*--output*", effect: ask }
  - { action: shell, resource: "*--ext-diff*", effect: ask }
  - { action: shell, resource: "*--textconv*", effect: ask }
  - { action: shell, resource: "*--web*", effect: ask }
  - { action: shell, resource: "*--browser*", effect: ask }
---

# Bug Investigator — OpenCode adapter

The framework root is the `frameworks/my-ai-framework` symlink inside OpenCode's global configuration directory.
Use `~/.config/opencode` by default, or `$XDG_CONFIG_HOME/opencode` when configured.
Do not resolve framework links against the target project or the global `agents/` directory.

At session start, read `<framework-root>/agents/bug-investigator.md` and follow its workflow.
Resolve subsequent relative links against their containing framework documents. Read each document once unless it changes.
Load templates only when drafting `findings.md`. Do not load test scenarios during normal bug investigations.

Keep the current project as the target. The linked instructions define behavior; this adapter defines OpenCode permissions.
Stay strictly read-only for project code. Write and edit investigation artifacts (`findings.md`, logs, traces) only under `bug-analysis/<bug-slug>/`.
Never edit framework files, even when the framework is the current project.

Use shell only for read-only inspection when dedicated tools are insufficient. Prefix CLI commands with `rtk`.
Do not use shell, scripts, subagents, redirections, or external systems to bypass write restrictions.
Implementing the fix requires switching to Build or another implementation agent.
If framework files are unavailable, report missing paths and ask for access; do not invent instructions.
