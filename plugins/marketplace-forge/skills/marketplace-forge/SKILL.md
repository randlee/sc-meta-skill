---
name: marketplace-forge
description: "Package skills and agents as marketplace plugins."
version: 0.1.0
author: skillrx
license: MIT
platforms: [macos]
metadata:
  hermes:
    tags: [marketplace-forge, marketplace, plugins, packaging, claude, codex, cursor, hermes, sc-dolt]
    related_skills: [skill-forge]
---

# Marketplace Forge

marketplace-forge is the single source of truth for **packaging skills and
agents as marketplace plugins** — the distribution layer on top of
skill-forge's authoring layer. Where `skill-forge` governs how to *create* a
multi-agent skill, `marketplace-forge` governs how to *ship* it — and how to
*stand up the marketplace that serves it* — across Claude Code, Codex, Cursor,
and Hermes.

It does not re-teach the architecture or the dependency model — those are
`skill-forge`'s job. It provides the per-harness packaging references, the
per-platform marketplace-creation minimums, and the publish workflow.

## When to Use

- Packaging an existing skill + agent set as an installable plugin.
- Adding a per-harness manifest (`.claude-plugin/`, `.codex-plugin/`) to a plugin.
- Creating or registering a marketplace for a platform.
- Answering "what does plugin X's manifest need for harness Y?" or "what's the
  minimum to register a marketplace for platform Z?"

Don't use for: authoring the skill/agent content itself (use `skill-forge`);
or a single Hermes-only skill with no plugin packaging.

## Reference library

| Document | Governs |
|---|---|
| `references/marketplace-registration.md` | per-platform create + minimum registration requirements |
| `references/claude-marketplace.md` | Claude Code `.claude-plugin/` manifest + `marketplace.json` (modern format) |
| `references/codex-marketplace.md` | Codex `.codex-plugin/` manifest, repo skill tiers, custom-agent TOML, `marketplace.json` |
| `references/cursor-marketplace.md` | Cursor `.cursor/` config dirs |
| `references/hermes-marketplace.md` | Hermes external_dirs registration, agents, sc-dolt landing |

**Canonical path table for every harness** — runtime dirs, shared `.agents/`
dirs, probe order — is NOT restated here. It lives in one place:
`sc-compose/docs/architecture.md` §5 "Resolver Path Policy (FR-5)" and
`docs/requirements.md` FR-5. Packaging (this skill) and resolution (sc-compose)
are separate layers; duplicating the table here is how the two drift apart.

Read the reference for the harness you are targeting; do not inline its fields
into a body.

## Placement strategy — one body, minimum copies

The path table itself is sc-compose's (§5, above). The *strategy* on top of it:

1. **Canonical body lives once**, in the repo, under `.agents/skills/<name>/`
   (and `.agents/agents/`). That is the source of truth that copies are generated
   from.
2. **Per-harness copies are mandatory where the harness does not read the shared
   tree — which is most of them.** Measured 2026-12-01 by planting a
   uniquely-named probe skill in each tier and asking the harness to enumerate
   its own skills:

   | Harness | `.agents/skills/` | per-harness dir |
   |---|---|---|
   | Codex CLI 0.172.0 | **read** | `.codex/skills/` also read |
   | Claude Code 2.1.333 | **NOT read** | `.claude/skills/` read |
   | Hermes | n/a | no copy: register `skills.external_dirs` |
   | Cursor | unverified (agent login required) | `.cursor/skills/` |
   | opencode | unverified (not installed on this host) | `.opencode/skills/` |

   Claude's result is the one that kills the "shared tree serves everything"
   assumption: in a 25-skill enumeration `probe-claude` appeared and
   `probe-shared` did not.
3. **Hermes gets no copy at all.** Register the shared directory in the
   profile's `skills.external_dirs` (`references/hermes-marketplace.md`). A
   copied bundle is a snapshot; `external_dirs` tracks the master.
4. **Never ship two copies into one discovery dir**, and never rely on a flat
   fallback (`§5.2`: there is none).

Consequence for the installer: generated copies are per-harness artifacts, so
the install lock must record them per path (sc-sha) — otherwise an upgrade can
neither refresh a copy nor tell it apart from a local edit.

## Model strategy — canonical ids, resolved per harness

Model strings do not travel between harnesses. Strategy:

1. Name the **capability tier** the agent needs (deep reasoning / standard /
   fast scan), not a vendor id, in the skill body.
2. Resolve that tier to each harness's **full canonical id** at install time
   (`skill-forge/references/harness-capability-matrix.md` carries the verified
   forms).
3. Never write a short alias: on Codex, `model = "luna"` warns
   (fallback metadata) and then fails at run time with
   `The 'luna' model is not supported when using Codex with a ChatGPT account`.
   `gpt-6-luna` works. A manifest with a bare alias loads and then breaks —
   the worst failure mode.

## Install contract — what an installer must do

An installer (`atm-bd install <plugin> --claude/--codex/--cursor/--opencode/--hermes/--all --dest <repo>`)
turns a plugin manifest into files a harness actually loads. Order matters; every step is verifiable.

1. **Read the plugin manifest** — name, version, per-harness file list, agents, docs. The installer knows no
   plug-in names: a plug-in is data (wheel entry point), never a branch in the installer.
2. **Validate before writing.** Parse every agent manifest and assert required keys (Codex TOML:
   `name` + `description` + `developer_instructions`). Resolve model strings to **canonical ids** for that
   harness (Codex `gpt-6-luna`, never `luna`). Fail loudly — a bad Codex manifest is ignored silently at
   load, so the installer is the only place a typo can be caught.
3. **Write files to the right tier** (table in Placement strategy above):
   - canonical body → `.agents/skills/<name>/`
   - Claude → `.claude/skills/<name>/` + `.claude/agents/<agent>.md`
   - Cursor → `.cursor/skills/<name>/`
   - Codex → `.agents/skills/` (shared, sufficient) and/or `.codex/skills/`; agents **only** as
     `.codex/agents/<agent>.toml`
   - Hermes → **no copy**: register the shared directory in the profile's `skills.external_dirs`; agents go to
     `~/.hermes/agents/<agent>.md` (+ optional `<agent>.schema.json`), which is outside `--dest`
4. **Write the lock** in the installed repo: per-file `sc_sha` over normalized text + sorted
   `path:sha256` aggregate (`references/marketplace-registration.md`).
5. **Record the machine registry** (plug-in, repo, harnesses, version) — outside the repo.
6. **Verify by effect, not by file count**: ask each installed harness to enumerate its own skills and
   confirm this plug-in's names appear. Files on disk prove nothing — that is the exact false positive that
   let a stale setup look installed.
7. **Upgrade** uses the lock alone: `ok` → replace, dropped-and-`ok` → remove, `modified` → refuse unless
   `--overwrite`, `extra` → never touch. Second run with no version change must write nothing.

Defaults: `--all` when no harness flag is given; a plug-in that needs another wheel declares the dependency
(hexide-bd requires atm-bd) rather than copying it.

## Packaging model (consumed from skill-forge)

The D1–D5 dependency model and the thin-adapter rule are defined in
`skill-forge`; marketplace-forge consumes them. In brief:

- **One body, N thin adapters.** The skill body lives once; each harness gets
  a manifest (metadata) or a pointer adapter — never a forked copy.
- **Per-harness manifest is the divergence point.** Claude/Codex use a
  `plugin.json`; Cursor uses `.cursor/` dirs; Hermes uses frontmatter only.
- **One marketplace catalog per repo** lists every installable plugin.

## Creating a marketplace per platform

"Create" ships the artifacts; "register" makes a consumer able to add it. The
minimums differ per platform — `references/marketplace-registration.md` is the
full matrix. In brief:

- **Claude Code** — a repo with a catalog `.claude-plugin/marketplace.json`
  (`name` + `owner` + `plugins[{name, source}]`); each plugin carries its own
  `.claude-plugin/plugin.json` (`name` only required); register via
  `/plugin marketplace add owner/repo`.
- **Codex** — `marketplace.json` + `.codex-plugin/plugin.json` per plugin;
  register via `codex plugin marketplace add owner/repo`.
- **Cursor** — no marketplace; a `.cursor/` tree in-repo, no registration.
- **Hermes** — no marketplace manifest; the registry layer is sc-dolt (package
  + curator review).

## Procedure — package a plugin

1. Author the canonical skill first (`skill-forge`); packaging never precedes
   content. *Done when the canonical body exists.*
2. Choose target harnesses and add a manifest per harness (`.claude-plugin/`,
   `.codex-plugin/`) or a config tree (`.cursor/`) or frontmatter (Hermes).
   *Done when every target harness has its adapter.*
3. Add the plugin to the repo's `marketplace.json` with name, source, category.
   *Done when the catalog lists the plugin and `source` resolves.*
4. Bump `version` in lockstep across every manifest + frontmatter.
   *Done when no manifest disagrees on version.*
5. Exercise install in each target harness. *Done when each harness installs
   and loads the plugin — not merely "files exist".*

## Pitfalls

1. **Forking the body per harness** — adapters are metadata, not content.
2. **Omitting `source`** in the catalog — the plugin won't resolve.
3. **Version drift** between `plugin.json` and SKILL.md frontmatter.
4. **Assuming Cursor has a `plugin.json`** — it reads `.cursor/` dirs, no manifest.
5. **Entry name ≠ manifest name** — the `marketplace.json` entry `name` and
   the plugin's `plugin.json` `name` must match, or install fails with
   `Plugin "<manifest-name>" not found in marketplace "<marketplace>"`.

## Verification

- [ ] Canonical body exists (skill-forge output)
- [ ] One manifest per target harness; no forked bodies
- [ ] `marketplace.json` lists the plugin; `source` resolves to the plugin dir
- [ ] `version` in lockstep across all manifests + frontmatter
- [ ] Each target harness installs AND loads the plugin once
- [ ] Agent manifests validate before write: Codex TOML has `name` + `description`
      + `developer_instructions` (an invalid file fails SILENTLY); Hermes agents
      are `<name>.md` + optional `<name>.schema.json`
- [ ] Hermes installs registered `skills.external_dirs`, not just files on disk
- [ ] Install lock written and verified (sc-sha per-file `sc_sha` + aggregate)
- [ ] Verified by EFFECT, not by files written: resolve one skill by name in each
      harness. A negative probe only counts if the probe can return a positive.
- [ ] (If standing up a marketplace) the per-platform create/register minimums
      in `references/marketplace-registration.md` are met
