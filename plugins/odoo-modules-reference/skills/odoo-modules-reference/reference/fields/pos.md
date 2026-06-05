# Point of Sale — Field Reference

### `pos.config` — POS Configuration

**Required for create:** `name`, `picking_type_id`, `iface_tax_included`, `company_id`, `picking_policy`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Point of Sale | required | — |
| `printer_ids` | many2many | Order Printers |  | pos.printer |
| `is_order_printer` | boolean | Is Order Printer |  | — |
| `picking_type_id` | many2one | Operation Type | required | stock.picking.type |
| `journal_id` | many2one | Point of Sale Journal |  | account.journal |
| `invoice_journal_id` | many2one | Invoice Journal |  | account.journal |
| `currency_id` | many2one | Currency |  | res.currency |
| `order_seq_id` | many2one *(ro)* | Order Sequence |  | ir.sequence |
| `order_backend_seq_id` | many2one *(ro)* | Order Backend Sequence |  | ir.sequence |
| `order_line_seq_id` | many2one *(ro)* | Order Line Sequence |  | ir.sequence |
| `device_seq_id` | many2one *(ro)* | Device Sequence |  | ir.sequence |
| `iface_cashdrawer` | boolean | Cashdrawer |  | — |
| `iface_electronic_scale` | boolean | Electronic Scale |  | — |
| `iface_print_via_proxy` | boolean | Print via Proxy |  | — |
| `iface_scan_via_proxy` | boolean | Scan via Proxy |  | — |
| `iface_big_scrollbars` | boolean | Iface Big Scrollbars |  | — |
| `iface_group_by_categ` | boolean | Iface Group By Categ |  | — |
| `iface_print_auto` | boolean | Automatic Receipt Printing |  | — |
| `iface_print_skip_screen` | boolean | Skip Preview Screen |  | — |
| `iface_tax_included` | selection | Tax Display | required | `subtotal` / `total` |
| `iface_available_categ_ids` | many2many | Available PoS Product Categories |  | pos.category |
| `customer_display_bg_img` | binary | Background Image |  | — |
| `customer_display_bg_img_name` | string | Background Image Name |  | — |
| `restrict_price_control` | boolean | Restrict Price Modifications to Managers |  | — |
| `is_margins_costs_accessible_to_every_user` | boolean | Margins & Costs |  | — |
| `set_maximum_difference` | boolean | Set Maximum Difference |  | — |
| `receipt_header` | string | Receipt Header |  | — |
| `receipt_footer` | string | Receipt Footer |  | — |
| `basic_receipt` | boolean | Basic Receipt |  | — |
| `proxy_ip` | string | IP Address |  | — |
| `active` | boolean | Active |  | — |
| `uuid` | string *(ro)* | Uuid |  | — |
| `session_ids` | one2many | Sessions |  | pos.session |
| `pricelist_id` | many2one | Default Pricelist |  | product.pricelist |
| `available_pricelist_ids` | many2many | Available Pricelists |  | product.pricelist |
| `company_id` | many2one | Company | required | res.company |
| `group_pos_manager_id` | many2one | Point of Sale Manager Group |  | res.groups |
| `group_pos_user_id` | many2one | Point of Sale User Group |  | res.groups |
| `iface_tipproduct` | boolean | Product tips |  | — |
| `tip_product_id` | many2one | Tip Product |  | product.product |
| `fiscal_position_ids` | many2many | Fiscal Positions |  | account.fiscal.position |
| `default_fiscal_position_id` | many2one | Default Fiscal Position |  | account.fiscal.position |
| `default_bill_ids` | many2many | Coins/Bills |  | pos.bill |
| `use_pricelist` | boolean | Use Pricelist |  | — |
| `use_presets` | boolean | Use Presets |  | — |
| `default_preset_id` | many2one | Default Preset |  | pos.preset |
| `available_preset_ids` | many2many | Available Presets |  | pos.preset |
| `tax_regime_selection` | boolean | Tax Regime Selection |  | — |
| `limit_categories` | boolean | Limit Categories |  | — |
| `module_pos_restaurant` | boolean | Module Pos Restaurant |  | — |
| `module_pos_avatax` | boolean | Module Pos Avatax |  | — |
| `module_pos_discount` | boolean | Module Pos Discount |  | — |
| `module_pos_appointment` | boolean | Module Pos Appointment |  | — |
| `is_posbox` | boolean | Is Posbox |  | — |
| `is_header_or_footer` | boolean | Is Header Or Footer |  | — |
| `module_pos_hr` | boolean | Module Pos Hr |  | — |
| `amount_authorized_diff` | float | Amount Authorized Diff |  | — |
| `payment_method_ids` | many2many | Payment Methods |  | pos.payment.method |
| `other_devices` | boolean | Other Devices |  | — |
| `rounding_method` | many2one | Cash rounding |  | account.cash.rounding |
| `cash_rounding` | boolean | Cash Rounding |  | — |
| `only_round_cash_method` | boolean | Only apply rounding on cash |  | — |
| `manual_discount` | boolean | Line Discounts |  | — |
| `ship_later` | boolean | Ship Later |  | — |
| `warehouse_id` | many2one | Warehouse Id |  | stock.warehouse |
| `route_id` | many2one | Spefic route for products delivered later. |  | stock.route |
| `picking_policy` | selection | Shipping Policy | required | `direct` / `one` |
| `auto_validate_terminal_payment` | boolean | Auto Validate Terminal Payment |  | — |
| `trusted_config_ids` | many2many | Trusted Point of Sale Configurations |  | pos.config |
| `access_token` | string | Access Token |  | — |
| `show_product_images` | boolean | Show Product Images |  | — |
| `show_category_images` | boolean | Show Category Images |  | — |
| `note_ids` | many2many | Note Models |  | pos.note |
| `module_pos_sms` | boolean | SMS Enabled |  | — |
| `is_closing_entry_by_product` | boolean | Closing Entry by product |  | — |
| `order_edit_tracking` | boolean | Track orders edits |  | — |
| `last_data_change` | datetime *(ro)* | Last Write Date |  | — |
| `fallback_nomenclature_id` | many2one | Fallback Nomenclature |  | barcode.nomenclature |
| `epson_printer_ip` | string | Epson Printer IP |  | — |
| `use_fast_payment` | boolean | Use Fast Payment |  | — |
| `fast_payment_method_ids` | many2many | Fast Payment Methods |  | pos.payment.method |

### `pos.session` — POS Session

**Required for create:** `config_id`, `user_id`, `state`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `company_id` | many2one *(ro)* | Company |  | res.company |
| `config_id` | many2one | Point of Sale | required | pos.config |
| `name` | string *(ro)* | Session ID |  | — |
| `user_id` | many2one | Opened By | required | res.users |
| `currency_id` | many2one | Currency |  | res.currency |
| `start_at` | datetime *(ro)* | Opening Date |  | — |
| `stop_at` | datetime *(ro)* | Closing Date |  | — |
| `state` | selection *(ro)* | Status | required | — |
| `opening_notes` | string | Opening Notes |  | — |
| `closing_notes` | string | Closing Notes |  | — |
| `cash_journal_id` | many2one | Cash Journal |  | account.journal |
| `cash_register_balance_end_real` | float *(ro)* | Ending Balance |  | — |
| `cash_register_balance_start` | float *(ro)* | Starting Balance |  | — |
| `cash_real_transaction` | float *(ro)* | Transaction |  | — |
| `order_ids` | one2many | Orders |  | pos.order |
| `statement_line_ids` | one2many *(ro)* | Cash Lines |  | account.bank.statement.line |
| `picking_ids` | one2many | Picking Ids |  | stock.picking |
| `rescue` | boolean *(ro)* | Recovery Session |  | — |
| `move_id` | many2one | Journal Entry |  | account.move |
| `payment_method_ids` | many2many | Payment Methods |  | pos.payment.method |
| `update_stock_at_closing` | boolean | Update Stock At Closing |  | — |
| `bank_payment_ids` | one2many | Bank Payment Ids |  | account.payment |

### `pos.order` — POS Order

**Required for create:** `name`, `amount_tax`, `amount_total`, `amount_paid`, `amount_return`, `company_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string *(ro)* | Order Ref | required | — |
| `last_order_preparation_change` | string | Last preparation change |  | — |
| `date_order` | datetime *(ro)* | Date |  | — |
| `user_id` | many2one | Employee |  | res.users |
| `amount_difference` | float *(ro)* | Difference |  | — |
| `amount_tax` | float *(ro)* | Taxes | required | — |
| `amount_total` | float *(ro)* | Total | required | — |
| `amount_paid` | float | Paid | required | — |
| `amount_return` | float *(ro)* | Returned | required | — |
| `lines` | one2many | Order Lines |  | pos.order.line |
| `company_id` | many2one *(ro)* | Company | required | res.company |
| `country_code` | string | Country Code |  | — |
| `pricelist_id` | many2one | Pricelist |  | product.pricelist |
| `partner_id` | many2one | Customer |  | res.partner |
| `sequence_number` | integer | Sequence Number |  | — |
| `session_id` | many2one | Session |  | pos.session |
| `config_id` | many2one | Point of Sale |  | pos.config |
| `currency_id` | many2one | Currency |  | res.currency |
| `currency_rate` | float *(ro)* | Currency Rate |  | — |
| `is_refund` | boolean *(ro)* | Is Refund |  | — |
| `state` | selection *(ro)* | State |  | `draft` / `cancel` / `paid` / `done` |
| `account_move` | many2one *(ro)* | Invoice |  | account.move |
| `picking_ids` | one2many | Picking Ids |  | stock.picking |
| `picking_type_id` | many2one | Operation Type |  | stock.picking.type |
| `stock_reference_ids` | many2many | Reference |  | stock.reference |
| `preset_id` | many2one | Preset |  | pos.preset |
| `floating_order_name` | string | Order Name |  | — |
| `general_customer_note` | string | General Customer Note |  | — |
| `internal_note` | string | Internal Note |  | — |
| `nb_print` | integer *(ro)* | Number of Print |  | — |
| `pos_reference` | string *(ro)* | Receipt Number |  | — |
| `sale_journal` | many2one *(ro)* | Sales Journal |  | account.journal |
| `fiscal_position_id` | many2one | Fiscal Position |  | account.fiscal.position |
| `payment_ids` | one2many | Payments |  | pos.payment |
| `session_move_id` | many2one *(ro)* | Session Journal Entry |  | account.move |
| `to_invoice` | boolean | To Invoice |  | — |
| `shipping_date` | date | Shipping Date |  | — |
| `preset_time` | datetime | Hour |  | — |
| `is_tipped` | boolean *(ro)* | Is Tipped |  | — |
| `tip_amount` | float *(ro)* | Tip Amount |  | — |
| `ticket_code` | string | Ticket Code |  | — |
| `tracking_number` | string *(ro)* | Order Number |  | — |
| `uuid` | string *(ro)* | Uuid |  | — |
| `email` | string | Email |  | — |
| `mobile` | string | Mobile |  | — |
| `has_deleted_line` | boolean | Has Deleted Line |  | — |
| `order_edit_tracking` | boolean *(ro)* | Order Edit Tracking |  | — |
| `reversed_move_ids` | one2many | Reversal Account Moves |  | account.move |
| `source` | selection | Origin |  | `pos` |

### `pos.order.line` — POS Order Line

**Required for create:** `name`, `product_id`, `price_subtotal`, `price_subtotal_incl`, `order_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `company_id` | many2one | Company |  | res.company |
| `name` | string | Line No | required | — |
| `notice` | string | Discount Notice |  | — |
| `product_id` | many2one | Product | required | product.product |
| `attribute_value_ids` | many2many | Selected Attributes |  | product.template.attribute.value |
| `custom_attribute_value_ids` | one2many | Custom Values |  | product.attribute.custom.value |
| `price_unit` | float | Unit Price |  | — |
| `qty` | float | Qty |  | — |
| `price_subtotal` | float *(ro)* | Tax Excl. | required | — |
| `price_subtotal_incl` | float *(ro)* | Tax Incl. | required | — |
| `price_extra` | float | Price extra |  | — |
| `price_type` | selection | Price Type |  | `original` / `manual` / `automatic` |
| `total_cost` | float *(ro)* | Total cost |  | — |
| `is_total_cost_computed` | boolean | Is Total Cost Computed |  | — |
| `discount` | float | Discount (%) |  | — |
| `order_id` | many2one | Order Ref | required | pos.order |
| `tax_ids` | many2many *(ro)* | Taxes |  | account.tax |
| `pack_lot_ids` | one2many | Lot/serial Number |  | pos.pack.operation.lot |
| `product_uom_id` | many2one | Product Unit |  | uom.uom |
| `currency_id` | many2one | Currency Id |  | res.currency |
| `full_product_name` | string | Full Product Name |  | — |
| `customer_note` | string | Customer Note |  | — |
| `refund_orderline_ids` | one2many | Refund Orderline Ids |  | pos.order.line |
| `refunded_orderline_id` | many2one | Refunded Orderline Id |  | pos.order.line |
| `uuid` | string *(ro)* | Uuid |  | — |
| `note` | string | Note |  | — |
| `combo_parent_id` | many2one | Combo Parent |  | pos.order.line |
| `combo_line_ids` | one2many | Combo Lines |  | pos.order.line |
| `combo_item_id` | many2one | Combo Item |  | product.combo.item |
| `is_edited` | boolean | Is Edited |  | — |
| `extra_tax_data` | json | Extra Tax Data |  | — |

