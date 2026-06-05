# Point of Sale Modules


---

## point_of_sale


### Configuration
| Model | Description |
|---|---|
| `pos.config` | POS configuration (one per shop/terminal) |
| `pos.session` | POS sessions (open/close shifts) |
| `pos.payment.method` | Payment methods in POS |
| `pos.printer` | Receipt printer configuration |
| `pos.preset` | POS presets (quick order templates) |
| `pos.note` | Order note templates |
| `pos.bill` | Bill denominations (for cash rounds) |

### Orders
| Model | Description |
|---|---|
| `pos.order` | POS orders |
| `pos.order.line` | POS order lines |
| `pos.payment` | Payments on POS orders |
| `pos.pack.operation.lot` | Lot/serial tracking on POS lines |

### Products & Categories
| Model | Description |
|---|---|
| `pos.category` | POS product categories (display in POS UI) |

### Reports
| Model | Description |
|---|---|
| `report.point_of_sale.report_saledetails` | Sales details report |

### Mixins (abstract)
| Model | Description |
|---|---|
| `pos.bus.mixin` | Mixin: bus notifications for POS models |
| `pos.load.mixin` | Mixin: controls which data is loaded into POS |

---

## pos_restaurant


| Model | Description |
|---|---|
| `restaurant.floor` | Restaurant floor plans |
| `restaurant.table` | Tables on floor plans |
| `restaurant.order.course` | Order courses (for kitchen management) |

---

## pos_hr


Adds employee login/PIN to POS. Extends `pos.config`, `hr.employee`.

| Model | Description |
|---|---|
| `report.pos_hr.single_employee_sales_report` | Employee sales report |

---

## pos_loyalty


Extends `loyalty.card`, `loyalty.program`, `loyalty.reward`, `loyalty.rule` for POS.

---

## pos_sale


Links POS to sales orders. Extends `sale.order`, `sale.order.line`.

---

## pos_event


Links POS to event registrations. Extends `event.*` models for POS checkout.

---

## pos_discount


Adds global discount to POS orders. No new models.

---

## pos_mrp


Links manufacturing kits to POS. No new models.

---

## pos_repair


Links repair orders to POS. No new models.
