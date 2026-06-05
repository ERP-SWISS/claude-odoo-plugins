
# ERP-SWISS Odoo Plugins for Claude Code

A Claude Code **plugin marketplace** for building and operating Odoo 19 custom
modules. Add it once and your whole team gets the same Odoo tooling.

## Add the marketplace

```
/plugin marketplace add ERP-SWISS/claude-odoo-plugins
```

## Install a plugin

```
/plugin install odoo-modules-reference@erpswiss-odoo
```

Then restart Claude Code (or run `/reload-plugins`).

## Available plugins

| Plugin | What it does |
|---|---|
| **odoo-modules-reference** | Offline index of Odoo 19 modules, the models they own, and the writable fields of common models — for finding which module defines a model and building `create`/`write` payloads without live introspection. |

## Try a plugin without installing

```
git clone git@github.com:ERP-SWISS/claude-odoo-plugins.git
claude --plugin-dir claude-odoo-plugins/plugins/odoo-modules-reference
```

## Repository layout

```
.claude-plugin/marketplace.json     ← marketplace manifest (lists plugins)
plugins/<plugin-name>/
├── .claude-plugin/plugin.json       ← plugin manifest
├── README.md
└── skills/<skill-name>/SKILL.md     ← bundled skill(s) + reference data
```

To add a new plugin: drop it under `plugins/`, then add an entry to
`.claude-plugin/marketplace.json`.

## License

MIT
