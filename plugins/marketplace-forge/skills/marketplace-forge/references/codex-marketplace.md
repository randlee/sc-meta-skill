# Codex Marketplace — reference

Source: OpenAI Codex plugin docs. Local/repo marketplaces are fully supported
for authoring/testing/team distribution.

## Two-layer model

| Layer | File |
|---|---|
| Plugin manifest | `.codex-plugin/plugin.json` (only file in the dir) |
| Marketplace catalog | `marketplace.json` |

## `plugin.json` — minimum

Required: `name`, `version` (strict semver), `description`.

```json
{
  "name": "my-plugin",
  "version": "0.1.0",
  "description": "One-line capability statement."
}
```

`skills/<name>/SKILL.md` at the plugin root is auto-detected — no `skills`
field needed. Optional fields exist (`author`, `homepage`, `repository`,
`license`, `keywords`, `interface`, `mcpServers`, `hooks`) but none are
required.

## `marketplace.json`

Locations: repo `$REPO_ROOT/.agents/plugins/marketplace.json`, legacy-compat
`.claude-plugin/marketplace.json`, personal `~/.agents/plugins/marketplace.json`.

Required: top-level `name` + `plugins[]`; each entry `name`, `source`, `category`.

```json
{
  "name": "my-marketplace",
  "plugins": [
    { "name": "my-plugin", "source": "./plugins/my-plugin", "category": "Productivity" }
  ]
}
```

`source` is a `./`-prefixed path relative to the marketplace root, or a
`{source, ...}` object for remote types (git-subdir, url, npm). Unresolvable
entries are skipped, not fatal.

## CLI surface

```
codex plugin marketplace add owner/repo
codex plugin marketplace add ./local-marketplace-root
codex plugin marketplace list | upgrade [name] | remove <name>
```

## Versioning + validation

- Strict semver in `plugin.json`; git entries pin via `ref`/`sha`, npm via
  `version`.
- No `codex plugin validate` — validation happens at install (source
  resolution; bad entries skipped). Scaffold via `@plugin-creator`.

## Skill discovery — repo tiers, not just the plugin (verified, codex-cli 0.172.0)

Skills are discovered by PATH CONVENTION. There is no registry file and no
config key. Three tiers load at once:

```
~/.codex/skills/<name>/SKILL.md          global
<repo>/.agents/skills/<name>/SKILL.md    repo-level (vendor-neutral; what `bd setup codex` writes)
<repo>/.codex/skills/<name>/SKILL.md     repo-level — also loads
```

Verified by placing uniquely-named probe skills in both repo tiers and asking
`codex exec` to list its skills: both names appeared, alongside a global
control. A plugin's own `skills/<name>/SKILL.md` is a fourth, plugin-scoped
tier, loaded with the plugin.

Rule: one copy per discovery directory. `.agents/skills` for skills shared with
other harnesses; `.codex/skills` only for Codex-only skills. Shipping both is
how duplicate-skill confusion starts.

## Custom agents — TOML manifests

Codex custom agents are standalone TOML files, one agent per file:

```
~/.codex/agents/<name>.toml        personal
<repo>/.codex/agents/<name>.toml   project-scoped
```

Required keys: `name`, `description`, `developer_instructions`.
Optional: `model`, `model_reasoning_effort`.

```toml
name = "reviewer"
description = "Reviews one diff against its stated contract."
developer_instructions = "You review only. Cite file:line for every finding."
model = "gpt-6.1-terra"
```

Model precedence: explicit spawn value → `[agents]` defaults in `config.toml` →
parent agent's value. Built-ins ship as `default`, `worker`, `explorer`. Custom
agents inherit the parent's permissions, provider and MCP servers, and cannot
override sandbox/approval settings.

Pitfalls:

1. **Invalid manifests are ignored silently.** A file using `instructions`
   instead of `developer_instructions` yields no error, no warning, no log
   line. Validate in the installer: parse the TOML, assert the three required
   keys, reject unknown top-level keys.
2. **`.md` is not a Codex agent format.** Markdown under `.codex/agents/` is
   inert as an agent definition — it is launcher data for our own tooling.
   Never label it Codex-native.
3. **`codex exec` cannot select a custom agent.** Its spawn tool takes a bare
   name; selecting a defined agent is an interactive surface (`/subagents`,
   agent command center). Absence of invocation in exec mode is NOT evidence
   that the file failed to load.

## sc-dolt → Codex export mapping

| sc-dolt package field | Codex artifact |
|---|---|
| package name | `plugin.json.name` (kebab-case) |
| version | `plugin.json.version` (strict semver) |
| description | `plugin.json.description` |
| SKILL.md body + frontmatter | `skills/<name>/SKILL.md` (zero transform) |
| references/ · scripts/ · formulas/ | bundled under `skills/<name>/` |
| author / license / homepage | `plugin.json.author` / `license` / `homepage` (optional) |
| category | marketplace entry `category` |

Export = one plugin folder + one marketplace.json entry. SKILL.md is the
common denominator across Claude/Codex/Hermes; only the packaging layer
differs. sc-dolt Dolt branch = marketplace channel.

## Exporter gaps (Codex)

1. No programmatic validate API → replicate install-time checks in exporter.
2. No uninstall/drift tracking → diff `~/.codex/plugins/cache/` + config.toml.
3. No public-directory API → sc-dolt is the registry/metadata layer.
4. No dependency resolution → sc-dolt provides it.
5. No update notification → version compare is client-side; sc-dolt emits delta.
6. No published JSON schema → doc-described only; exporter owns pydantic emitter.
