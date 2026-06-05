# Sales — Field Reference

### `sale.order` — Sales Order / Quotation

**Required for create:** `name`, `company_id`, `partner_id`, `date_order`, `partner_invoice_id`, `partner_shipping_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Order Reference | required | — |
| `company_id` | many2one | Company Id | required | res.company |
| `partner_id` | many2one | Customer | required | res.partner |
| `state` | selection *(ro)* | Status |  | `draft` / `sent` / `sale` / `cancel` |
| `locked` | boolean | Locked |  | — |
| `client_order_ref` | string | Customer Reference |  | — |
| `create_date` | datetime *(ro)* | Creation Date |  | — |
| `commitment_date` | datetime | Delivery Date |  | — |
| `date_order` | datetime | Order Date | required | — |
| `origin` | string | Source Document |  | — |
| `reference` | string | Payment Ref. |  | — |
| `pending_email_template_id` | many2one *(ro)* | Pending Email Template |  | mail.template |
| `require_signature` | boolean | Online signature |  | — |
| `require_payment` | boolean | Online payment |  | — |
| `prepayment_percent` | float | Prepayment percentage |  | — |
| `signature` | binary | Signature |  | — |
| `signed_by` | string | Signed By |  | — |
| `signed_on` | datetime | Signed On |  | — |
| `validity_date` | date | Expiration |  | — |
| `journal_id` | many2one | Invoicing Journal |  | account.journal |
| `note` | string | Terms and conditions |  | — |
| `partner_invoice_id` | many2one | Invoice Address | required | res.partner |
| `partner_shipping_id` | many2one | Delivery Address | required | res.partner |
| `fiscal_position_id` | many2one | Fiscal Position |  | account.fiscal.position |
| `payment_term_id` | many2one | Payment Terms |  | account.payment.term |
| `preferred_payment_method_line_id` | many2one | Payment Method |  | account.payment.method.line |
| `pricelist_id` | many2one | Pricelist |  | product.pricelist |
| `currency_id` | many2one | Currency Id |  | res.currency |
| `currency_rate` | float | Currency Rate |  | — |
| `user_id` | many2one | Salesperson |  | res.users |
| `team_id` | many2one | Sales Team |  | crm.team |
| `order_line` | one2many | Order Lines |  | sale.order.line |
| `amount_untaxed` | float | Untaxed Amount |  | — |
| `amount_tax` | float | Taxes |  | — |
| `amount_total` | float | Total |  | — |
| `invoice_status` | selection | Invoice Status |  | `upselling` / `invoiced` / `to invoice` / `no` |
| `transaction_ids` | many2many *(ro)* | Transactions |  | payment.transaction |
| `campaign_id` | many2one | Campaign Id |  | — |
| `medium_id` | many2one | Medium Id |  | — |
| `source_id` | many2one | Source Id |  | — |
| `tag_ids` | many2many | Tags |  | crm.tag |
| `country_code` | string | Country code |  | — |
| `company_price_include` | selection | Company Price Include |  | — |
| `tax_calculation_rounding_method` | selection | Tax Calculation Rounding Method |  | — |
| `terms_type` | selection | Terms Type |  | — |

### `sale.order.line` — Order Line

**Required for create:** `order_id`, `name`, `product_uom_qty`, `price_unit`, `customer_lead`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `order_id` | many2one | Order Reference | required | sale.order |
| `sequence` | integer | Sequence |  | — |
| `company_id` | many2one | Company Id |  | order_id.company_id |
| `currency_id` | many2one | Currency Id |  | order_id.currency_id |
| `order_partner_id` | many2one | Customer |  | order_id.partner_id |
| `salesman_id` | many2one | Salesperson |  | order_id.user_id |
| `state` | selection | Order Status |  | — |
| `tax_country_id` | many2one | Tax Country Id |  | order_id.tax_country_id |
| `display_type` | selection | Display Type |  | `line_section` / `line_subsection` / `line_note` |
| `is_configurable_product` | boolean | Is the product configurable? |  | — |
| `is_downpayment` | boolean | Is a down payment |  | — |
| `is_expense` | boolean | Is expense |  | — |
| `product_id` | many2one | Product |  | product.product |
| `product_template_attribute_value_ids` | many2many | Product Template Attribute Value Ids |  | product_id.product_template_attribute_value_ids |
| `product_custom_attribute_value_ids` | one2many | Custom Values |  | product.attribute.custom.value |
| `product_no_variant_attribute_value_ids` | many2many | Extra Values |  | product.template.attribute.value |
| `name` | string | Description | required | — |
| `product_uom_qty` | float | Quantity | required | — |
| `product_uom_id` | many2one | Unit |  | uom.uom |
| `linked_line_id` | many2one | Linked Order Line |  | sale.order.line |
| `linked_line_ids` | one2many | Linked Order Lines |  | sale.order.line |
| `categ_id` | many2one | Categ Id |  | product_id.categ_id |
| `virtual_id` | string | Virtual Id |  | — |
| `linked_virtual_id` | string | Linked Virtual Id |  | — |
| `combo_item_id` | many2one | Combo Item Id |  | product.combo.item |
| `tax_ids` | many2many | Taxes |  | account.tax |
| `price_unit` | float | Unit Price | required | — |
| `technical_price_unit` | float | Technical Price Unit |  | — |
| `discount` | float | Discount (%) |  | — |
| `price_subtotal` | float | Subtotal |  | — |
| `price_tax` | float | Total Tax |  | — |
| `price_total` | float | Total |  | — |
| `price_reduce_taxexcl` | float | Price Reduce Tax excl |  | — |
| `price_reduce_taxinc` | float | Price Reduce Tax incl |  | — |
| `customer_lead` | float | Lead Time | required | — |
| `qty_delivered_method` | selection | Method to update delivered qty |  | `manual` / `analytic` |
| `qty_delivered` | float | Delivery Quantity |  | — |
| `qty_invoiced` | float | Invoiced Quantity |  | — |
| `qty_to_invoice` | float | Quantity To Invoice |  | — |
| `analytic_line_ids` | one2many | Analytic lines |  | account.analytic.line |
| `invoice_lines` | many2many | Invoice Lines |  | account.move.line |
| `invoice_status` | selection | Invoice Status |  | `upselling` / `invoiced` / `to invoice` / `no` |
| `untaxed_amount_invoiced` | float | Untaxed Invoiced Amount |  | — |
| `untaxed_amount_to_invoice` | float | Untaxed Amount To Invoice |  | — |
| `extra_tax_data` | json | Extra Tax Data |  | — |
| `product_type` | selection | Product Type |  | — |
| `service_tracking` | selection | Service Tracking |  | — |
| `tax_calculation_rounding_method` | selection *(ro)* | Tax calculation rounding method |  | — |
| `company_price_include` | selection | Company Price Include |  | — |
| `collapse_prices` | boolean | Collapse Prices |  | — |
| `collapse_composition` | boolean | Collapse Composition |  | — |

