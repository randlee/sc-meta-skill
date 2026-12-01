# Hermes — reference

Hermes has no plugin marketplace manifest. The adapter is **config plus
frontmatter**, not a manifest file — and unlike every other harness, part of
the surface lives outside the repo (see Registration, below).

## Layout

```
~/.hermes/profiles/<profile>/skills/<category>/<name>/
  SKILL.md              # frontmatter is the adapter
  references/           # lazy-loaded docs
  scripts/              # helpers
  templates/            # templates
```

## Registration is config, not convention

A skill directory on disk does nothing until the profile is told to look at it.
`~/.hermes/profiles/<profile>/config.yaml`:

```yaml
skills:
  external_dirs:                      # repo masters, read-only to the curator
    - ~/github/hendrix/skills
    - ~/github/hendrix/<profile>/skills
  create_dir: /Users/<user>/github/hendrix/<profile>/skills   # where NEW skills are written
```

Discovery tiers, highest precedence first:

```
1. ~/.hermes/profiles/<profile>/skills/<...>/SKILL.md   profile bundle (curator-writable)
2. skills.external_dirs, in order                        repo masters
3. ~/.hermes/skills/<...>/SKILL.md                       built-ins shipped with Hermes
```

Consequences that bite:

- A repo master that is **not** listed in `external_dirs` is invisible. Copying
  files into the repo and calling it installed is the classic false positive:
  `install --hermes` must register the path or nothing loads.
- `create_dir` must point at the repo master, never at the bundle, or newly
  authored skills live and die on one machine.
- Verification is by effect: resolve one installed skill by name
  (`skill_view(<name>)`). A directory full of `SKILL.md` proves nothing.

## Agents and model

```
~/.hermes/agents/<name>.md             YAML frontmatter `description:`, body = system prompt
~/.hermes/agents/<name>.schema.json    OPTIONAL sibling: JSON Schema for the agent's arguments
```

The schema is a **sibling file**, not a frontmatter key. Agents are
machine-scoped: installing one from a repo writes outside `--dest`, unlike
Claude/Codex/Cursor plugin installs. Say so in installer output.

Model is **profile-level**, not per-agent — `~/.hermes/profiles/<profile>/config.yaml`:

```yaml
model:
  default: <provider>/<model>
  provider: <provider>
```

So a "per-harness model" requirement maps to: Codex → `model` in
`.codex/agents/<name>.toml`; Hermes → the profile's `model:` block; Claude →
agent frontmatter; and no per-agent model exists on Hermes at all.

## SKILL.md frontmatter (Hermes)

```yaml
---
name: my-skill
description: "..."          # ≤60 chars, capability statement
version: 1.0.0
author: skillrx
license: MIT
platforms: [macos]          # OS gate
metadata:
  hermes:
    tags: [category, topic]           # curator indexing
    related_skills: [other-skill]     # must resolve to an installed skill
---
```

Hermes-specific fields: `platforms` (OS gate), `metadata.hermes.tags` (curator
indexing), `metadata.hermes.related_skills` (cross-references). Lifecycle via
the curator review pipeline + `skill_manage` (create/patch/edit), not a
manifest file.

## sc-dolt landing

sc-dolt (`synaptic-canvas-dolt`) is the registry layer: packages, versions,
and content-addressed files. A multi-harness package is a package whose
manifest set spans harnesses (claude + codex + cursor + hermes). Discovery
(`sc search`), install (`sc install`), and channels (branches) apply unchanged
— the harness adapter is just more package content.

## Notes

- Hermes is frontmatter-only: no `plugin.json`, no `marketplace.json`.
- `platforms:` gates loading by host OS — audit against what the skill's prose
  and scripts actually invoke, never copy from a sibling.
- Install is deferred until a skill is complete (see `skill-forge`).
