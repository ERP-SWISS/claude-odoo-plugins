---
name: odoo-modules-reference
description: >-
  Look up which Odoo 19 module owns a given model, and the writable fields of
  common models for building create/write JSON payloads. Use when working with
  Odoo 19 modules — finding the module for a model (e.g. res.partner, sale.order,
  account.move, stock.picking), listing models in a functional area (accounting,
  sales, inventory, hr, project, website, pos, core), or constructing field
  payloads for MCP/XML-RPC create and write calls.
---

# Odoo 19 Module → Model Reference

A searchable, offline index of Odoo 19 modules, their models, and the writable
fields of the most-used models. Use it instead of guessing model/field names or
making live introspection calls.

## When to use this skill

- "Which module defines `<model>`?" / "What model holds X in Odoo?"
- "List the models in accounting / sales / inventory / hr / project / pos."
- "What fields can I set on `sale.order` / `account.move` / `res.partner`?"
- Building a JSON payload for an Odoo `create` or `write` call.

## How to use it

The reference is plain markdown under `reference/`. Pick the file by area, then
read it.

### 1. Module → model lookup — `reference/`

| File | Modules / area covered |
|---|---|
| `reference/core.md` | base, mail, bus, web, resource, uom, utm, analytic, ir.* |
| `reference/accounting.md` | account, account_*, payment, analytic |
| `reference/sales.md` | sale, sale_*, crm, sales_team, product, loyalty, delivery |
| `reference/inventory.md` | stock, stock_*, mrp, repair, purchase, purchase_* |
| `reference/hr.md` | hr, hr_*, resource |
| `reference/project.md` | project, project_*, survey, event, event_* |
| `reference/website.md` | website, website_*, portal, mass_mailing |
| `reference/pos.md` | point_of_sale, pos_* |
| `reference/misc.md` | calendar, fleet, maintenance, lunch, gamification, sms, im_livechat, etc. |

### 2. Writable fields for payloads — `reference/fields/`

| File | Models |
|---|---|
| `reference/fields/contacts.md` | `res.partner`, `res.users`, `res.company` |
| `reference/fields/crm.md` | `crm.lead`, `crm.stage`, `crm.team` |
| `reference/fields/sale.md` | `sale.order`, `sale.order.line` |
| `reference/fields/purchase.md` | `purchase.order`, `purchase.order.line` |
| `reference/fields/accounting.md` | `account.move`, `account.move.line`, `account.payment`, `account.journal`, `account.tax` |
| `reference/fields/inventory.md` | `stock.warehouse`, `stock.location`, `stock.picking`, `stock.move`, `stock.lot`, `stock.quant` |
| `reference/fields/project.md` | `project.project`, `project.task`, `project.task.type` |
| `reference/fields/employee.md` | `hr.employee`, `hr.department`, `hr.job` |
| `reference/fields/pos.md` | `pos.config`, `pos.session`, `pos.order`, `pos.order.line` |

### JSON value types for write/create payloads

| Type | JSON value |
|---|---|
| `string` | `"text"` |
| `integer` | `42` |
| `float` | `9.99` |
| `boolean` | `true` / `false` |
| `date` | `"2025-12-31"` |
| `datetime` | `"2025-12-31 23:59:59"` (always UTC) |
| `many2one` | integer ID → `"partner_id": 5` |
| `one2many` | commands → `"line_ids": [[0, 0, {vals}]]` |
| `many2many` | commands → `"tag_ids": [[4, id], [5]]` |
| `selection` | key string → `"state": "draft"` |
| `binary` | base64 string |

## Workflow

1. Decide whether the question is about **which module/model** (use `reference/`)
   or **which fields** (use `reference/fields/`).
2. Open the single best-matching file and read it — don't read all files.
3. If unsure of the area, start from `reference/README.md` /
   `reference/fields/README.md` which index every file.