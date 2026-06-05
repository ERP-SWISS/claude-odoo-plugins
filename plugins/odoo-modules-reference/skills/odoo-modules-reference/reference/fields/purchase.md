# Purchase — Field Reference

### `purchase.order` — Purchase Order / RFQ

**Required for create:** `name`, `date_order`, `partner_id`, `currency_id`, `company_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `priority` | selection | Priority |  | `0` / `1` |
| `origin` | string | Origin |  | — |
| `partner_ref` | string | Partner Ref |  | — |
| `date_order` | datetime | Date Order | required | — |
| `date_approve` | datetime *(ro)* | Date Approve |  | — |
| `partner_id` | many2one | Vendor | required | res.partner |
| `dest_address_id` | many2one | Dropship Address |  | res.partner |
| `currency_id` | many2one | Currency Id | required | res.currency |
| `state` | selection *(ro)* | Status |  | `draft` / `sent` / `to approve` / `purchase` / `cancel` |
| `locked` | boolean | Locked |  | — |
| `lock_confirmed_po` | selection | Lock Confirmed Po |  | — |
| `order_line` | one2many | Order Lines |  | purchase.order.line |
| `acknowledged` | boolean | Acknowledged |  | — |
| `note` | string | Note |  | — |
| `partner_bill_count` | integer | Partner Bill Count |  | — |
| `invoice_count` | integer | Bill Count |  | — |
| `invoice_ids` | many2many | Bills |  | account.move |
| `invoice_status` | selection *(ro)* | Billing Status |  | `no` / `to invoice` / `invoiced` |
| `date_planned` | datetime | Expected Arrival |  | — |
| `date_calendar_start` | datetime *(ro)* | Date Calendar Start |  | — |
| `amount_untaxed` | float *(ro)* | Untaxed Amount |  | — |
| `amount_tax` | float *(ro)* | Taxes |  | — |
| `amount_total` | float *(ro)* | Total |  | — |
| `amount_total_cc` | float *(ro)* | Total in currency |  | — |
| `fiscal_position_id` | many2one | Fiscal Position |  | account.fiscal.position |
| `tax_calculation_rounding_method` | selection *(ro)* | Tax calculation rounding method |  | — |
| `payment_term_id` | many2one | Payment Term Id |  | account.payment.term |
| `incoterm_id` | many2one | Incoterm Id |  | account.incoterms |
| `product_id` | many2one | Product |  | product.product |
| `user_id` | many2one | Buyer |  | res.users |
| `company_id` | many2one | Company Id | required | res.company |
| `company_currency_id` | many2one | Company Currency |  | company_id.currency_id |
| `country_code` | string | Country code |  | — |
| `company_price_include` | selection | Company Price Include |  | — |
| `currency_rate` | float | Currency Rate |  | — |
| `receipt_reminder_email` | boolean | Receipt Reminder Email |  | — |
| `reminder_date_before_receipt` | integer | Reminder Date Before Receipt |  | — |

### `purchase.order.line` — Order Line

**Required for create:** `name`, `product_qty`, `price_unit`, `order_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Description | required | — |
| `sequence` | integer | Sequence |  | — |
| `product_qty` | float | Quantity | required | — |
| `product_uom_qty` | float | Total Quantity |  | — |
| `date_planned` | datetime | Expected Arrival |  | — |
| `discount` | float | Discount (%) |  | — |
| `tax_ids` | many2many | Taxes |  | account.tax |
| `product_uom_id` | many2one | Unit |  | uom.uom |
| `product_id` | many2one | Product |  | product.product |
| `product_type` | selection *(ro)* | Product Type |  | — |
| `price_unit` | float | Unit Price | required | — |
| `price_subtotal` | float | Subtotal |  | — |
| `price_total` | float | Total |  | — |
| `price_tax` | float | Tax |  | — |
| `order_id` | many2one | Order Reference | required | purchase.order |
| `company_id` | many2one *(ro)* | Company |  | res.company |
| `state` | selection | State |  | — |
| `invoice_lines` | one2many *(ro)* | Bill Lines |  | account.move.line |
| `qty_invoiced` | float | Billed Qty |  | — |
| `qty_received_method` | selection | Received Qty Method |  | `manual` |
| `qty_received` | float | Qty Received |  | — |
| `qty_received_manual` | float | Qty Received Manual |  | — |
| `qty_to_invoice` | float *(ro)* | To Invoice Quantity |  | — |
| `partner_id` | many2one *(ro)* | Partner |  | res.partner |
| `currency_id` | many2one | Currency |  | order_id.currency_id |
| `date_order` | datetime *(ro)* | Order Date |  | — |
| `date_approve` | datetime *(ro)* | Confirmation Date |  | — |
| `tax_calculation_rounding_method` | selection *(ro)* | Tax calculation rounding method |  | — |
| `display_type` | selection | Display Type |  | `line_section` / `line_subsection` / `line_note` |
| `is_downpayment` | boolean | Is Downpayment |  | — |
| `product_template_attribute_value_ids` | many2many *(ro)* | Product Template Attribute Value Ids |  | product_id.product_template_attribute_value_ids |
| `product_no_variant_attribute_value_ids` | many2many | Product attribute values that do not create variants |  | product.template.attribute.value |
| `technical_price_unit` | float | Technical Price Unit |  | — |

