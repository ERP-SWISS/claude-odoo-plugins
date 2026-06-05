# Inventory, Manufacturing & Procurement Modules


---

## stock


### Locations & Routes
| Model | Description |
|---|---|
| `stock.location` | Storage locations (warehouse, shelf, etc.) |
| `stock.route` | Inventory routes |
| `stock.rule` | Procurement rules |
| `stock.warehouse` | Warehouses |
| `stock.warehouse.orderpoint` | Reordering rules (min/max) |
| `stock.putaway.rule` | Putaway strategies |
| `stock.storage.category` | Storage categories |
| `stock.storage.category.capacity` | Capacity per storage category |

### Moves & Pickings
| Model | Description |
|---|---|
| `stock.picking` | Transfer orders (receipts, deliveries, internal) |
| `stock.picking.type` | Operation types (receipt, delivery, etc.) |
| `stock.move` | Stock moves |
| `stock.move.line` | Detailed move lines (lot/serial tracking) |
| `stock.scrap` | Scrap orders |
| `stock.scrap.reason.tag` | Scrap reason tags |

### Lots, Packages & Quants
| Model | Description |
|---|---|
| `stock.lot` | Lots and serial numbers |
| `stock.quant` | On-hand stock quantities |
| `stock.package` | Stock packages |
| `stock.package.history` | Package history |
| `stock.package.type` | Package types |
| `product.removal` | Removal strategies (FIFO, FEFO, LIFO) |

### References & Mixins
| Model | Description |
|---|---|
| `stock.reference` | Reference documents |
| `stock.replenish.mixin` | Mixin for replenishment actions |

---

## stock_account


| Model | Description |
|---|---|
| `product.value` | Product inventory valuation |

Extended: `account.move.line` — links accounting entries to stock moves.

---

## stock_picking_batch


| Model | Description |
|---|---|
| `stock.picking.batch` | Batch transfers |

---

## stock_landed_costs


| Model | Description |
|---|---|
| `stock.landed.cost` | Landed costs (customs, freight, etc.) |
| `stock.landed.cost.lines` | Landed cost lines |
| `stock.valuation.adjustment.lines` | Valuation adjustments |

---

## purchase


| Model | Description |
|---|---|
| `purchase.order` | Purchase orders (RFQ and confirmed POs) |
| `purchase.order.line` | Purchase order lines |
| `purchase.bill.line.match` | PO-bill line matching |

---

## purchase_requisition


| Model | Description |
|---|---|
| `purchase.requisition` | Purchase agreements / blanket orders |
| `purchase.requisition.line` | Purchase agreement lines |
| `purchase.order.group` | PO group for agreements |

---

## purchase_edi_ubl_bis3


| Model | Description |
|---|---|
| `purchase.edi.xml.ubl_bis3` | UBL BIS3 format for purchase orders |

---

## mrp


### Manufacturing Orders
| Model | Description |
|---|---|
| `mrp.production` | Manufacturing orders |
| `mrp.production.group` | MO groups |
| `mrp.workorder` | Work orders (operations within MO) |
| `mrp.unbuild` | Unbuild orders |

### Bills of Materials
| Model | Description |
|---|---|
| `mrp.bom` | Bills of materials |
| `mrp.bom.line` | BOM components |
| `mrp.bom.byproduct` | BOM by-products |

### Workcenter
| Model | Description |
|---|---|
| `mrp.workcenter` | Work centers (machines/stations) |
| `mrp.workcenter.tag` | Work center tags |
| `mrp.workcenter.capacity` | Work center capacity |
| `mrp.routing.workcenter` | Routing (operation steps in BOM) |
| `mrp.workcenter.productivity` | Work center time logs |
| `mrp.workcenter.productivity.loss` | Productivity loss reasons |
| `mrp.workcenter.productivity.loss.type` | Loss types |

---

## mrp_subcontracting


Extends `mrp.production`, `mrp.bom`, `stock.picking` for subcontracting workflows. No new models.

---

## mrp_account


Extends `mrp.workcenter` with cost accounting. No new models.

---

## repair


| Model | Description |
|---|---|
| `repair.order` | Repair orders |
| `repair.tags` | Repair order tags |
