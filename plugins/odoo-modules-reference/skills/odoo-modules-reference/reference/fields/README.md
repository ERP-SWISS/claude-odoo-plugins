# Model Field Reference

Fields for building JSON payloads in MCP routes (`create` / `write` calls).

| File | Models |
|---|---|
| [contacts.md](contacts.md) | `res.partner`, `res.users`, `res.company` |
| [crm.md](crm.md) | `crm.lead`, `crm.stage`, `crm.team` |
| [sale.md](sale.md) | `sale.order`, `sale.order.line` |
| [purchase.md](purchase.md) | `purchase.order`, `purchase.order.line` |
| [accounting.md](accounting.md) | `account.move`, `account.move.line`, `account.payment`, `account.journal`, `account.tax` |
| [inventory.md](inventory.md) | `stock.warehouse`, `stock.location`, `stock.picking`, `stock.move`, `stock.lot`, `stock.quant` |
| [project.md](project.md) | `project.project`, `project.task`, `project.task.type` |
| [employee.md](employee.md) | `hr.employee`, `hr.department`, `hr.job` |
| [pos.md](pos.md) | `pos.config`, `pos.session`, `pos.order`, `pos.order.line` |

## JSON value types

| Type | JSON value |
|---|---|
| `string` | `"text"` |
| `integer` | `42` |
| `float` | `9.99` |
| `boolean` | `true` / `false` |
| `date` | `"2025-12-31"` |
| `datetime` | `"2025-12-31 23:59:59"` (always UTC) |
| `many2one` | integer ID → `"partner_id": 5` |
| `one2many` | Commands → `"line_ids": [[0, 0, {vals}]]` |
| `many2many` | Commands → `"tag_ids": [[4, id], [5]]` |
| `selection` | key string → `"state": "draft"` |
| `binary` | base64 string |
