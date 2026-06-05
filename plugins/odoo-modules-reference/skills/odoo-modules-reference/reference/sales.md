# Sales, CRM & Product Modules


---

## sale


| Model | Description |
|---|---|
| `sale.order` | Sales orders (quotations and confirmed orders) |
| `sale.order.line` | Sales order lines |

Extended models (from other modules added here):
- `account.move` — invoice link
- `product.product` — sales-specific fields

---

## sale_management


| Model | Description |
|---|---|
| `sale.order.template` | Quotation templates |
| `sale.order.template.line` | Quotation template lines |

---

## sale_loyalty


| Model | Description |
|---|---|
| `sale.order.coupon.points` | Coupon points on sale orders |

Extended: `sale.order`, `loyalty.card`, `loyalty.reward`

---

## sale_pdf_quote_builder


| Model | Description |
|---|---|
| `sale.pdf.form.field` | PDF form fields for quotes |
| `quotation.document` | Quotation document templates |
| `product.document` | Documents attached to products |

---

## sale_edi_ubl


| Model | Description |
|---|---|
| `sale.edi.xml.ubl_bis3` | UBL BIS3 format for sales orders |

---

## sale_timesheet


| Model | Description |
|---|---|
| `project.sale.line.employee.map` | Maps employees to sale order lines (for timesheets) |

---

## crm


| Model | Description |
|---|---|
| `crm.lead` | Leads and opportunities |
| `crm.stage` | CRM pipeline stages |
| `crm.team` | Sales teams |
| `crm.lost.reason` | Lost reasons |
| `crm.recurring.plan` | Recurring revenue plans |
| `crm.lead.scoring.frequency` | Lead scoring data |
| `crm.lead.scoring.frequency.field` | Scoring frequency fields |

---

## sales_team


| Model | Description |
|---|---|
| `crm.team` | Sales/CRM teams |
| `crm.team.member` | Team members |
| `crm.tag` | CRM tags |

---

## crm_iap_mine


| Model | Description |
|---|---|
| `crm.iap.lead.mining.request` | Lead mining requests (IAP) |
| `crm.iap.lead.industry` | Lead industries |
| `crm.iap.lead.role` | Lead roles |
| `crm.iap.lead.seniority` | Lead seniority levels |
| `crm.iap.lead.helpers` | Helper methods |

---

## product


### Products
| Model | Description |
|---|---|
| `product.template` | Product templates (shared fields across variants) |
| `product.product` | Product variants (unique SKUs) |
| `product.category` | Internal product categories |
| `product.tag` | Product tags |
| `product.document` | Documents attached to products |
| `product.supplierinfo` | Vendor price lists per product |
| `product.combo` | Product combos (bundles) |
| `product.combo.item` | Combo items |

### Attributes & Variants
| Model | Description |
|---|---|
| `product.attribute` | Product attributes (Color, Size, etc.) |
| `product.attribute.value` | Attribute values (Red, Blue, etc.) |
| `product.attribute.custom.value` | Custom attribute value entered at sale |
| `product.template.attribute.line` | Attribute line on product template |
| `product.template.attribute.value` | Active attribute values on template |
| `product.template.attribute.exclusion` | Incompatible variant combinations |
| `product.uom` | Unit of measure for products |

### Pricing
| Model | Description |
|---|---|
| `product.pricelist` | Price lists |
| `product.pricelist.item` | Price list rules |

### Mixins (abstract)
| Model | Description |
|---|---|
| `product.catalog.mixin` | Adds product catalog to any model |

---

## loyalty


| Model | Description |
|---|---|
| `loyalty.program` | Loyalty / discount / coupon programs |
| `loyalty.rule` | Program trigger rules |
| `loyalty.reward` | Program rewards |
| `loyalty.card` | Loyalty cards / coupons |
| `loyalty.mail` | Emails sent by programs |
| `loyalty.history` | Card history |

---

## delivery


| Model | Description |
|---|---|
| `delivery.carrier` | Shipping carriers and methods |
| `delivery.price.rule` | Carrier pricing rules |
| `delivery.zip.prefix` | ZIP-based carrier rules |

---

## sale_expense


Extended: `sale.order.line`, `hr.expense` — links expenses to sale orders.

---

## sale_gelato


Extended: `product.document` — Gelato print-on-demand integration.
