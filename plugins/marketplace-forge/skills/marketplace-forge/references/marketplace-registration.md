# Marketplace Creation & Registration — per-platform minimums

How to stand up a marketplace and the minimum set of requirements to register
it, per platform. **Create** = the artifacts you ship; **register** = what
makes a consumer able to add/install it.

## Claude Code

Modern format only: `.claude-plugin/` (see `claude-marketplace.md`).

**Create (minimum):**
- `.claude-plugin/marketplace.json` — `name`, `owner.name`, `plugins[]`.
- Per plugin: `<dir>/.claude-plugin/plugin.json` with `name` (+ `version`,
  `description` to avoid warnings). Entry `name` must equal the manifest `name`.

**Register (minimum):**
- Publish the repo; consumer runs `/plugin marketplace add owner/repo`.

## Codex

**Create (minimum):**
- `marketplace.json` at `$REPO_ROOT/.agents/plugins/marketplace.json` (or
  legacy-compat `.claude-plugin/marketplace.json`): `name` + `plugins[]`.
- Per plugin: `plugins/<name>/.codex-plugin/plugin.json` with `name`,
  `version` (strict semver), `description`.
- Per marketplace entry: `name`, `source` (local path / git-subdir / url /
  npm), `category`.

**Register (minimum):**
- Consumer runs `codex plugin marketplace add owner/repo` (or
  `add <url>` / `add ./local-marketplace-root`).

## Cursor

**No marketplace.** Cursor reads repo-local `.cursor/` config dirs.

**Create (minimum):**
- `.cursor/skills/<name>/SKILL.md` (+ `.cursor/agents/`, `.cursor/commands/`
  as needed).

**Register (minimum):**
- None — add the repo (or `.cursor/` tree) to the project; Cursor loads it
  natively.

## Hermes

**No marketplace manifest.** The registry layer is sc-dolt.

**Create (minimum):**
- `~/.hermes/profiles/<profile>/skills/<category>/<name>/SKILL.md` with
  frontmatter: `name`, `description`, `version`, `author`, `license`,
  `platforms`, `metadata.hermes.tags`.

**Register (minimum):**
- sc-dolt package entry (name, version, content-addressed files) + curator
  review pipeline. Install is deferred until the skill is complete.

## Others

| Platform | Create (minimum) | Register |
|---|---|---|
| Copilot | `.copilot-plugin/plugin.json` | per multi-harness defining doc (optional) |
| OpenCode / OpenClaw | `.agents/skills/<name>/SKILL.md` (vendor-neutral) | repo-local, like Cursor |

## Summary — minimum to register, per platform

| Platform | Marketplace artifact | Register command |
|---|---|---|
| Claude Code | `.claude-plugin/marketplace.json` | `/plugin marketplace add owner/repo` |
| Codex | `marketplace.json` | `codex plugin marketplace add owner/repo` |
| Cursor | `.cursor/` tree | none (repo-local) |
| Hermes | SKILL.md + frontmatter | sc-dolt + curator |

## Install lock — per-file identity (sc-sha)

Any installer that writes plugin files into a repo must record what it wrote, or
upgrades cannot tell "unchanged" from "locally edited". The contract is **sc-sha**
(`randlee/sc-compose`, `crates/sc-sha`, v1.9.0):

- Per file: one hex sha256 of the file's **normalized text**, keyed by
  repo-relative path.
- Normalization: CRLF and bare CR → LF; a decoded BOM is preserved; all other
  Unicode preserved. Input must be strict UTF-8 — anything else is an error,
  not a hash.
- Aggregate: sha256 over the sorted `path:sha256` lines, newline-joined.

Existing shape to match (`sc-compose/.cursor/atm-bd-install.json`):

```json
{
  "version": "0.20.1",
  "commit": "c4294d70…",
  "source": { "ref": "bundled", "manifest_aggregate": "f94487c7…" },
  "files": [ { "path": ".cursor/skills/x/SKILL.md", "sc_sha": "bd5a87a6…" } ]
}
```

File states, in dolt's vocabulary: `ok`, `modified`, `missing`, `unreadable`,
`extra`. Upgrade replaces `ok`, removes dropped files only when `ok`, refuses
`modified` unless `--overwrite`, never touches `extra`.

Why normalization matters: hashing raw bytes (plain `sha256sum`) makes every
Windows checkout read as `modified`, so the installer either refuses to upgrade
untouched files or clobbers them under `--overwrite`.

Call the library, do not reimplement: `pip install sc-sha` (1.9.0, maturin,
module `sc_sha._native`); Go via
`github.com/randlee/sc-compose/bindings/sc-sha-go` (UniFFI — needs the release
bundle, `go get` alone is insufficient); Rust via the `sc-sha` crate.

Lock lives in the installed repo. The per-machine registry (which repos, which
plugins, which harnesses) stays out of the repo — same reason the Dolt username
lives in gitignored `.beads/.env`, not committed `metadata.json`.
