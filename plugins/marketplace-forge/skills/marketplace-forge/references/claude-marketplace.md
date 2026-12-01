# Claude Code Marketplace — reference

Authoritative modern format: `.claude-plugin/marketplace.json` (catalog) +
`.claude-plugin/plugin.json` (per-plugin manifest). Source: Claude Code plugin
docs (`code.claude.com/docs/en/plugins/`).

A **marketplace** is a repo/dir whose root holds `.claude-plugin/marketplace.json`;
a **plugin** is a folder carrying its own `.claude-plugin/plugin.json`.

## `marketplace.json` — minimum

Required: `name`, `owner.name`, and a `plugins[]` array. Each entry requires
`name` + `source`.

```json
{
  "name": "my-marketplace",
  "owner": { "name": "randlee" },
  "plugins": [
    { "name": "my-plugin", "source": "./plugins/my-plugin" }
  ]
}
```

- `source` is a `./`-prefixed path relative to the marketplace root (the dir
  holding `.claude-plugin/`); it must not contain `..`.
- Optional: top-level `description`; per-entry `description`, `author`,
  `category`, `homepage`.
- Remote sources (`github`, `git-subdir`, `url`, `npm`, `archive`) exist for
  plugins that live outside the marketplace repo — not needed for the minimum.

## `plugin.json` — minimum

Only `name` is required. Everything else is optional (components under the
standard layout are auto-scanned). Set `version` + `description` to avoid
`claude plugin validate` warnings.

```json
{
  "name": "my-plugin",
  "version": "0.1.0",
  "description": "One-line capability statement."
}
```

`skills/`, `commands/`, `agents/`, and `hooks/` at the plugin root are
discovered automatically; add a `skills` (or `commands`) field only to point
at a non-default directory. `$schema`, `repository`, `homepage`, `license`,
`keywords`, `author` are metadata — never required.

## Install

```
claude plugin marketplace add <owner>/<repo>    # or ./local-dir, or URL
claude plugin install <entry-name>@<marketplace-name>
```

## Validate

```
claude plugin validate ./my-marketplace    # --strict to fail on warnings
```

`claude plugin validate` is authoritative. The marketplace entry `name` must
equal the plugin's `plugin.json` `name`, or install fails with
`Plugin "<manifest-name>" not found in marketplace "<marketplace>"`.
