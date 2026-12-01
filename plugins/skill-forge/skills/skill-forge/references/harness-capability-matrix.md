# Harness Capability Matrix (canonical, dated)

This is the single source of truth for "what can each harness do". Plugins
reference it; they never inline a capability fact. Every row carries a
`verified-as-of` date. When a harness ships a change, THIS file is the one
place that changes — then plugins are grepped for stale claims against it.

**Verified 2026-10-04 (skillrx).** Refresh procedure: before authoring a
plugin that leans on a capability not already listed, or whenever a target
harness ships a subagent/tooling change — update the row, bump the date, and
grep every plugin for the stale phrasing (see the grep in the parent SKILL.md
Verification section).

## Subagent / parallel-agent model

| Harness | Spawn primitive | Capability | verified-as-of |
|---|---|---|---|
| **Claude Code** | `Agent` tool (renamed from `Task` in v2.1.63) | subagents + background agents (Multitask) | 2026-10-04 |
| **Codex CLI** | `spawn_agent` tool; custom agents defined in `.codex/agents/<name>.toml` | subagents; custom agents carry `model`/`developer_instructions`; `codex exec` cannot *select* a defined agent (interactive `/subagents` can) | 2026-12-01 |
| **Cursor** | foreground/inline | treated inline-only by sc-publish kit (no background subagents) — a design stance, re-verify | 2026-10-04 |
| **Hermes** | `delegate_task` (subagents) + `atm send` (named teammates) | subagents, named teammates, `kanban_*` board, cron | 2026-10-04 |

## Model naming (verified 2026-12-01, codex-cli 0.172.0)

Rule: always the harness's **full canonical id**. Short aliases do not travel
between harnesses, and Codex rejects them at run time.

| Harness | Where model is set | Accepted form | Fails |
|---|---|---|---|
| Codex CLI | agent TOML `model`, `[agents]` defaults, `-m`, `config.toml model` | `gpt-6-luna`, `gpt-6-sol`, `gpt-6-astra`, `gpt-6-pro`, `gpt-6.1`, `gpt-6.2` | bare `luna` / `sol` / `terra` |
| Hermes | profile `config.yaml` → `model.default` + `model.provider` | provider-qualified `<provider>/<model>` | a bare model with no provider |
| Claude Code | agent frontmatter `model:` | that release's aliases/ids | another harness's id |

Measured on this host, both directions:

```
codex exec -m luna        → warning: Model metadata for `luna` not found. Defaulting to
                            fallback metadata; this can degrade performance…
                          → ERROR: The 'luna' model is not supported when using Codex
                            with a ChatGPT account.
codex exec -m gpt-6-luna  → OK
```

Consequence for manifests: an agent file with `model = "luna"` **loads** (the
agent exists) and then **fails when used** — the worst failure mode, because
nothing complains at install time. Validate model strings against the target
harness's canonical list in the installer.

Strategy: choose a capability tier per agent role (deep reasoning / standard /
fast scan) and resolve it to each harness's canonical id at install; never copy
a model string from one harness to another.

## Stale-phrasing index

Greppable markers that have caused or will cause drift. Keep this list in
lockstep with the matrix.

| Stale phrasing | Correct | Since |
|---|---|---|
| "Task tool" | `Agent` tool (Claude Code) | v2.1.63 |
| "Codex can't / cannot spawn subagents" | headless subagents supported | ~2025 |
| "Codex spawns subagents via `codex --yolo exec`" | `spawn_agent` + custom-agent TOML | 2026-12-01 |
| "Bare model aliases work on Codex (`luna`)" | full ids only (`gpt-6-luna`) — bare alias errors at run time | 2026-12-01 |
| "Codex has no hooks" | Codex supports hooks like Claude Code | ~2025 |

## Rules

1. Prefer harness-agnostic wording in plugin bodies: "a subagent or child
   agent, whichever the harness provides" survives every row change.
2. When a capability MUST be named, reference this matrix by path; do not
   restate the fact in the body.
3. A capability claim without a `verified-as-of` date is a stale claim waiting
   to happen — reject it in review.
