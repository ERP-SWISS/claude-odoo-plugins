# Odoo 19 Module & Field Reference — Claude Code Plugin

An offline, searchable index of Odoo 19 modules, the models they own, and the
writable fields of the most-used models. Lets Claude answer "which module owns
this model?" and build `create`/`write` JSON payloads without making live
introspection calls.

## What's inside

A single bundled skill, `odoo-modules-reference`, with two reference sets:

- **Module → model lookup** (`reference/`) — by functional area: core,
  accounting, sales, inventory, hr, project, website, pos, misc.
- **Writable fields for payloads** (`reference/fields/`) — `res.partner`,
  `sale.order`, `account.move`, `stock.picking`, `crm.lead`, `purchase.order`,
  `project.task`, `hr.employee`, POS models, and more.

The skill auto-activates when you work with Odoo 19 models/fields, or invoke it
manually with `/odoo-modules-reference:odoo-modules-reference`.

## Install

From a published marketplace (this repo is the marketplace):

```
/plugin marketplace add erpswiss/<this-repo>
/plugin install odoo-modules-reference@erpswiss-odoo
```

Or add the marketplace from a local clone:

```
/plugin marketplace add /path/to/this/repo
/plugin install odoo-modules-reference@erpswiss-odoo
```

## Try it locally without installing

```
claude --plugin-dir /path/to/this/repo/plugins/odoo-modules-reference
```

## Usage examples

- "Which module defines `stock.picking`?"
- "List the accounting models in Odoo 19."
- "What fields can I set on `sale.order` and `sale.order.line`?"
- "Build a create payload for a `res.partner` with a child contact."

## License

MIT
