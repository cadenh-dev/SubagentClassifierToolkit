---
name: session-kickoff
description: Set and persist the main agent's working role per project or globally, and provide a thread-start brief. Roles are opt-in: a thread with no saved role keeps the harness default. Use for new projects, role requests such as planner or reviewer, or switching roles.
---

# Session Kickoff

Use when starting a new project, when the user says “act as planner”, “you only plan”, “switch role”, or asks to persist an agent role. A user instruction in the current thread always overrides the saved role for that thread.

A role is never assigned by default. Until `set` writes one, a thread behaves like the stock harness: no role, no announcement, and no delegation policy. Do not infer a role from the preset list.

## Flow

1. List available presets with `python3 scripts/kickoff.py presets`.
2. Persist a role using `python3 scripts/kickoff.py set --preset planner --scope project --repo .` (or `--scope global`). Add dotted overrides with `--set key.path=value`.
3. At thread start, run `python3 scripts/kickoff.py brief --repo .`. If it reports a project or device role, adopt it and announce it in one line. If it reports no role, do not adopt or announce one; continue with the harness default.
4. For a new repository, print the ordered checklist with `python3 scripts/kickoff.py onboard --repo .`; it is read-only and never runs setup commands.

Roles resolve in this order: `<repo>/.agent-role.json`, global default (`$XDG_CONFIG_HOME/agent-role/default.json`, or `~/.config/agent-role/default.json`), then **no role**. There is no built-in preset fallback. See [presets.md](references/presets.md) for preset fields and target handling.

`assets/global-rules.md` contains the managed start-of-thread rule. Install it into the agent's global instruction file with `python3 scripts/kickoff.py install-rules --file PATH`. The rule cannot fire unless it has been installed and the agent reads that instruction file. A user-specified role for the current thread wins over persistence.

Suggested delegation targets are resolved against live capabilities; consult subagent-orchestrator before delegating, honor exact user pins, and explain unavailable targets rather than silently switching providers.
