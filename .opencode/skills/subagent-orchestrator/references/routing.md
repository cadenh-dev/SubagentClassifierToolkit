# Routing: task depth, domains, and targets

This is the long form of Phase 3 in `SKILL.md`.

## 1. Read live capabilities

Call `orchestrator_capabilities` once per thread before the first delegation:

```text
orchestrator_capabilities()
```

The useful fields:

- `providers[].providerInstanceId`
- `providers[].canRunChildTask`
- `providers[].canRunCrossProviderChildTask`
- `providers[].constraints`
- `providers[].models[].id`
- `providers[].models[].options[]` (`id`, `values`, `default`)
- `features.appOwnedSubagents`, `maxBatchThreads`

Do not cache this across days and do not scrape pricing. The live tool is the source of truth for availability and options. Reuse the snapshot for the rest of the thread, including route-only calls; re-read only after an error, a provider change, or a user-named provider change.

Capabilities establish **availability**, not **authentication**. A provider can be listed, enabled, and callable while its credential is expired. Do not infer a working login from the capability snapshot.

## 2. Classify the task

### Depth

| Depth | Task shape | Examples | Target posture |
|---|---|---|---|
| 1 | Lookup, formatting, a single command | "What does this flag do?", rename a variable | Cheapest eligible; low effort |
| 2 | One-file edit, known pattern | Add a field, fix a small bug, add one test | Cheap/mid; default effort |
| 3 | Multi-file change, debugging with tests | Refactor a module, trace a failing integration test | Strong code target; high effort |
| 4 | Cross-module refactor, architecture tradeoff | Migrate auth, split a service, change a public API | Top reasoning; high/max effort |
| 5 | Novel design, high-risk migration, ambiguous requirements | New subsystem, security-sensitive redesign | Strongest available; max effort |

Round **up** when the task is ambiguous. Under-routing is usually more expensive than over-routing because a failed child costs a retry plus review.

### Domain

Use the role default unless the task clearly belongs elsewhere:

| Role | Default domain | Notes |
|---|---|---|
| `implementation` | `code` | Most coding work |
| `research` | `research` | Breadth, source gathering, option comparison |
| `review` | `review` | Correctness, risk, security, maintainability |
| `design` | `architecture` | Plans, interfaces, migration strategy |
| `test` | `test` | Reproduction, coverage, environment matrices |
| `general` | `general` | Fallback; specify writes explicitly |

Optional domains: `docs`, `security`, `data`. Use one domain per unit; split the unit if it genuinely spans two.

## 3. Filter targets

A target is eligible only when all are true:

1. `canRunChildTask == true`.
2. `constraints` is empty. Treat any "disabled" constraint as a hard stop.
3. The model id is non-empty.
4. If the parent provider differs, `canRunCrossProviderChildTask == true`.
5. The target is not rate-limited or cooling down.
6. If `min_context` is required, the model's context is known and large enough. Unknown is not enough.

Do not use a disabled provider just because it has the highest score. Do not use a model that just returned a 429. Authentication failures are a separate state: see §9.

## 4. Select

### Exact pins

A provider, model, or option named by the user is a hard constraint, not a ranking hint.

```bash
python3 scripts/select_target.py --capabilities caps.json \
  --role review --depth 4 --provider codex --model gpt-6.1-sol \
  --option reasoningEffort=high
```

- `--provider`, `--model`, and repeated `--option id=value` are exact filters.
- An eligible pin wins even when a cheaper or higher-scoring target exists.
- A missing, disabled, disallowed, undeclared option, or cooling-down pin returns `UNAVAILABLE`.
- A capability-eligible pin that does not fit the remaining budget returns `BUDGET_EXCEEDED`.
- A pin never falls back to another target or option value. If the user needs a fallback, ask first.
- Use `--parent-provider` / `--parent-model` for an inherited-target preference; that is a tie-break, not a pin.
- Local policy remains a hard gate. A pin that conflicts with it produces a visible conflict, not an automatic override.

### Default: cheapest capable

1. **User pin.** If the user named a target, select it or stop with the exact failure reason.
2. **Parent preference.** If the inherited provider/model is eligible and its reasoning score for the domain is at least the required depth, use it. This avoids a provider hop and is usually the cheapest correct choice. An eligible parent wins **before** cost; if you want a pure cost race, exclude the parent explicitly.
3. **Cheapest capable.** Otherwise choose the lowest cost tier whose reasoning score is at least the depth.
4. **Tie-breaks.** Higher reasoning, larger context, higher remaining quota, lower latency, earlier in the policy order.
5. **No candidate.** Do the work in the parent only if the user permits parent execution; otherwise ask or return `UNAVAILABLE`. Do not quietly route to an under-qualified model.

### `IGNORE_COST=true`: max reasoning

A user pin still wins. If it is eligible, use it with the highest supported effort; if not, stop rather than selecting the strongest unpinned target.

1. Highest reasoning score for the domain among eligible targets.
2. Tie-break: larger context, higher remaining quota, lower latency.
3. Select the highest supported effort option.
4. Ignore price and soft quota. **Do not** ignore availability, disabled providers, cooldowns, or remaining usage.
5. If no eligible target exists, return `UNAVAILABLE`.

### Cost tiers vs. exact prices

Exact per-token prices are not exposed uniformly across T3 providers, and subscriptions do not map cleanly to API prices. Use a cost tier:

| Tier | Meaning |
|---|---|
| 0 | Free / included |
| 1 | Very low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Premium |

`data/routing-policy.json` is a starter mapping. It is a policy, not a benchmark. Edit it when your own measurements disagree.

### Reasoning scores

Scores are 1–5 per domain. They are a routing policy, not a published benchmark. If a model has no score, treat it as depth 2 (general) and cost tier 3; do not let an unknown model win max-reasoning mode over a scored model.

## 5. Budget and remaining usage

T3 does not expose a uniform remaining-usage API across providers. Do not invent it, and do not read private usage caches. If the user has a remaining-usage number, put it in a snapshot:

```json
{
  "unit": "tokens",
  "providers": {
    "codex": { "remaining": 500000, "resets": "2026-11-08T00:00:00Z" },
    "opencode": { "remaining": 900000 }
  },
  "models": {
    "codex:gpt-6.1-sol": { "remaining": 150000 }
  }
}
```

`data/usage.example.json` is the starter shape. Units must match the routing policy's `budget.unit`.

Estimates by depth (from `data/routing-policy.json`):

| Depth | Rough total units |
|---|---|
| 1 | 2,500 |
| 2 | 12,000 |
| 3 | 50,000 |
| 4 | 150,000 |
| 5 | 400,000 |

These are order-of-magnitude estimates, not promises. Override them with `--estimate-units` when the unit is unusually large or small.

Rules:

- A target with `remaining < estimated_units` is ineligible.
- A provider/model missing from the snapshot is **unknown**, not unlimited. Skip it unless `--allow-unknown-budget` is explicitly set.
- If every capability-eligible target fails the budget, return `BUDGET_EXCEEDED`. Do not quietly choose a more expensive target.
- If a user-pinned target fails the budget, stop with `BUDGET_EXCEEDED`; do not substitute another target.
- `IGNORE_COST=true` ignores price tiers, not remaining usage. Use the strongest target that fits, or stop.
- After the run, update the snapshot with actual usage if available. If not, mark it stale; a stale snapshot is not a guarantee.
- If the task is too large for the remaining budget, split it into smaller units or do the critical part locally. Do not launch a unit that cannot finish.

## 6. Options

Options are provider-specific. Read them from capabilities; never assume an option id from another provider.

| Provider | Common option ids |
|---|---|
| `codex` | `reasoningEffort`, `serviceTier` |
| `claudeAgent` | `effort`, `fastMode` |
| `opencode` | `variant` |
| `cursor` | `reasoning_effort`, `effort`, `contextWindow`, `fastMode`, `thinking` |
| `antigravity` | `thinking_level` |

Selection rules:

- **Max mode:** highest reasoning value (`ultra` > `max` > `xhigh` > `high` > `medium` > `low`); `fastMode=false`; `serviceTier=default`; `contextWindow` largest.
- **Cost mode:** choose the lowest effort that fits the depth:
  - depth 1–2: the model default, or the lowest effort;
  - depth 3: `high` when available;
  - depth 4: `xhigh`, then `high`;
  - depth 5: the highest effort.
  `fastMode=true`; `serviceTier=default`; `contextWindow` default/smallest.
- Pass only declared option ids. For cross-provider targets, pass the selected options explicitly instead of relying on inherited parent options.
- If the user names an option value, use it exactly; if it is not declared, report the mismatch and ask rather than repairing it silently.

## 7. Route-only output

Canonical form:

```text
<providerInstanceId>:<model>[#<option>=<value>,...]
```

Examples:

```text
opencode:opencode/deepseek-v4.1-flash-free#variant=max
codex:gpt-6.1-sol#reasoningEffort=high,serviceTier=default
cursor:grok-4.7#reasoning_effort=high,contextWindow=500k,fastMode=false
```

Rules:

- One line. No Markdown, JSON, backticks, quotes, or explanation.
- Reuse this thread's capability snapshot; re-read only after an error or a provider change.
- A user-named target is emitted exactly when eligible. If it is not, emit `UNAVAILABLE` or `BUDGET_EXCEEDED`; never a different target.
- Never output a display name such as "DeepSeek V4.1 Flash".
- `UNAVAILABLE` and `BUDGET_EXCEEDED` are the only non-target outputs.
- Preserve `/`, `.`, `-`, `_`, `:`, `@`, and `#` inside the identifier.

## 8. Worked examples

These use hypothetical scores. Read the live capability list and policy before acting.

### A. Fix a small bug

- Task: "Fix the null check in `parse_config`."
- Depth 2, role implementation.
- Parent target is eligible and scored 3 for code.
- Result: do it in the parent. No delegate.

### B. Refactor auth across three packages

- Units:
  1. `api-auth` — implementation, worktree, depth 4.
  2. `web-auth` — implementation, worktree, depth 3.
  3. `migration-review` — review, shared, depth 4, depends on both.
- Cost mode: `api-auth` and `web-auth` use the cheapest targets with code >= 3/4; review uses a target with review >= 4, preferably a different provider.
- Parent integrates the worktrees, runs the full suite, and links the PRs.

### C. Compare three caching approaches

- Units: three research agents, one per approach, shared isolation, depth 3–4.
- Each returns: mechanism, tradeoffs, failure modes, operational cost, recommendation.
- Parent synthesizes; no code changes.

### D. Security review of a migration

- `IGNORE_COST=true`.
- Depth 5, role review.
- Select the highest review score among eligible providers; choose max effort.
- If the best provider is disabled, choose the next highest; do not route to it anyway.

### E. No eligible target

- All high-reasoning providers are disabled or cooling down.
- Cost mode: no target meets depth 4.
- Result: do the work in the parent or ask; route-only output `UNAVAILABLE`.

## 9. Failure and cooldown policy

- **429 / rate limit:** mark the target cooling down for the provider's reset window if known; otherwise use a short backoff. If the target was user-pinned, stop and report `UNAVAILABLE`; otherwise choose the next eligible target.
- **Auth failure:** report `authentication required for <provider>` and stop that unit. Do not call it unavailable, remove it for the rest of the thread, or reroute silently. Retry only after the user authenticates or authorizes another target.
- **Invalid option:** if the user named the option value, report the mismatch and ask. Otherwise drop the option, not the model; retry once with defaults.
- **Model disappears:** re-read `orchestrator_capabilities` and re-route only if the model was not user-pinned; otherwise report the exact reason and ask.
- **Repeated child failure:** narrow the brief before raising the model. Do not retry the same brief more than once.
