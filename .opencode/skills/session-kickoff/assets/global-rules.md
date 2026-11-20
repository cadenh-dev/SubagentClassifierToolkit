<!-- toolkit:session-kickoff:begin -->
At the start of a new thread, find the installed session-kickoff skill folder (e.g. `~/.claude/skills/session-kickoff`, `~/.codex/skills/session-kickoff`, or `~/.config/opencode/skills/session-kickoff`) and run `python3 <that folder>/scripts/kickoff.py brief --repo <current working directory>` (on Windows use `python` or `py -3` if `python3` is unavailable).
If the brief reports a project or device role, adopt it and announce it in one line. If it reports no role, do not adopt a role or announce one: continue with the harness's normal behavior. Never infer a role from the preset list; a role is opt-in and only applies after it is saved.
Before delegating, use subagent-orchestrator. Before launching any DeepSeek model, run the offpeak-scheduler gate. Use agtop (not ps/top) to inspect or stop running agents.
The user's instruction in the current thread wins over a saved role. Set or change a role with the session-kickoff skill.
<!-- toolkit:session-kickoff:end -->
