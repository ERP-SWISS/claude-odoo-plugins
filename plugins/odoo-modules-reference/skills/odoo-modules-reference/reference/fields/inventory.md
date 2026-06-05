# Inventory / Stock — Field Reference

### `stock.warehouse` — Warehouse

**Required for create:** `name`, `company_id`, `view_location_id`, `lot_stock_id`, `code`, `reception_steps`, `delivery_steps`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `active` | boolean | Active |  | — |
| `company_id` | many2one *(ro)* | Company Id | required | res.company |
| `partner_id` | many2one | Partner Id |  | res.partner |
| `view_location_id` | many2one | View Location Id | required | stock.location |
| `lot_stock_id` | many2one | Lot Stock Id | required | stock.location |
| `code` | string | Code | required | — |
| `route_ids` | many2many | Route Ids |  | stock.route |
| `reception_steps` | selection | Reception Steps | required | `one_step` / `two_steps` / `three_steps` |
| `delivery_steps` | selection | Delivery Steps | required | `ship_only` / `pick_ship` / `pick_pack_ship` |
| `wh_input_stock_loc_id` | many2one | Wh Input Stock Loc Id |  | stock.location |
| `wh_qc_stock_loc_id` | many2one | Wh Qc Stock Loc Id |  | stock.location |
| `wh_output_stock_loc_id` | many2one | Wh Output Stock Loc Id |  | stock.location |
| `wh_pack_stock_loc_id` | many2one | Wh Pack Stock Loc Id |  | stock.location |
| `mto_pull_id` | many2one | Mto Pull Id |  | stock.rule |
| `pick_type_id` | many2one | Pick Type Id |  | stock.picking.type |
| `pack_type_id` | many2one | Pack Type Id |  | stock.picking.type |
| `out_type_id` | many2one | Out Type Id |  | stock.picking.type |
| `in_type_id` | many2one | In Type Id |  | stock.picking.type |
| `int_type_id` | many2one | Int Type Id |  | stock.picking.type |
| `qc_type_id` | many2one | Qc Type Id |  | stock.picking.type |
| `store_type_id` | many2one | Store Type Id |  | stock.picking.type |
| `xdock_type_id` | many2one | Xdock Type Id |  | stock.picking.type |
| `reception_route_id` | many2one | Reception Route Id |  | stock.route |
| `delivery_route_id` | many2one | Delivery Route Id |  | stock.route |
| `resupply_wh_ids` | many2many | Resupply Wh Ids |  | stock.warehouse |
| `resupply_route_ids` | one2many | Resupply Route Ids |  | stock.route |
| `sequence` | integer | Sequence |  | — |

### `stock.location` — Location

**Required for create:** `name`, `usage`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `complete_name` | string | Complete Name |  | — |
| `active` | boolean | Active |  | — |
| `usage` | selection | Location Type | required | `supplier` / `view` / `internal` / `customer` / `inventory` / `production` / `transit` |
| `location_id` | many2one | Location Id |  | stock.location |
| `child_ids` | one2many | Child Ids |  | stock.location |
| `parent_path` | string | Parent Path |  | — |
| `company_id` | many2one | Company Id |  | res.company |
| `replenish_location` | boolean | Replenish Location |  | — |
| `removal_strategy_id` | many2one | Removal Strategy Id |  | product.removal |
| `putaway_rule_ids` | one2many | Putaway Rule Ids |  | stock.putaway.rule |
| `barcode` | string | Barcode |  | — |
| `quant_ids` | one2many | Quant Ids |  | stock.quant |
| `cyclic_inventory_frequency` | integer | Cyclic Inventory Frequency |  | — |
| `last_inventory_date` | date *(ro)* | Last Inventory Date |  | — |
| `next_inventory_date` | date | Next Inventory Date |  | — |
| `warehouse_view_ids` | one2many *(ro)* | Warehouse View Ids |  | stock.warehouse |
| `warehouse_id` | many2one | Warehouse Id |  | stock.warehouse |
| `storage_category_id` | many2one | Storage Category |  | stock.storage.category |
| `outgoing_move_line_ids` | one2many | Outgoing Move Line Ids |  | stock.move.line |
| `incoming_move_line_ids` | one2many | Incoming Move Line Ids |  | stock.move.line |

### `stock.picking.type` — Operation Type

**Required for create:** `name`, `sequence_code`, `default_location_src_id`, `default_location_dest_id`, `code`, `reservation_method`, `company_id`, `create_backorder`, `move_type`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `color` | integer | Color |  | — |
| `sequence` | integer | Sequence |  | — |
| `sequence_id` | many2one | Sequence Id |  | ir.sequence |
| `sequence_code` | string | Sequence Code | required | — |
| `default_location_src_id` | many2one | Default Location Src Id | required | stock.location |
| `default_location_dest_id` | many2one | Default Location Dest Id | required | stock.location |
| `code` | selection | Code | required | `incoming` / `outgoing` / `internal` |
| `return_picking_type_id` | many2one | Return Picking Type Id |  | stock.picking.type |
| `show_entire_packs` | boolean | Show Entire Packs |  | — |
| `set_package_type` | boolean | Set Package Type |  | — |
| `warehouse_id` | many2one | Warehouse Id |  | stock.warehouse |
| `active` | boolean | Active |  | — |
| `use_create_lots` | boolean | Use Create Lots |  | — |
| `use_existing_lots` | boolean | Use Existing Lots |  | — |
| `print_label` | boolean | Print Label |  | — |
| `show_operations` | boolean | Show Operations |  | — |
| `reservation_method` | selection | Reservation Method | required | `at_confirm` / `manual` / `by_date` |
| `reservation_days_before` | integer | Reservation Days Before |  | — |
| `reservation_days_before_priority` | integer | Reservation Days Before Priority |  | — |
| `auto_show_reception_report` | boolean | Auto Show Reception Report |  | — |
| `auto_print_delivery_slip` | boolean | Auto Print Delivery Slip |  | — |
| `auto_print_return_slip` | boolean | Auto Print Return Slip |  | — |
| `auto_print_product_labels` | boolean | Auto Print Product Labels |  | — |
| `product_label_format` | selection | Product Label Format to auto-print |  | `dymo` / `2x7xprice` / `4x7xprice` / `4x12` / `4x12xprice` / `zpl` / `zplxprice` |
| `auto_print_lot_labels` | boolean | Auto Print Lot Labels |  | — |
| `lot_label_format` | selection | Lot Label Format to auto-print |  | `4x12_lots` / `4x12_units` / `zpl_lots` / `zpl_units` |
| `auto_print_reception_report` | boolean | Auto Print Reception Report |  | — |
| `auto_print_reception_report_labels` | boolean | Auto Print Reception Report Labels |  | — |
| `auto_print_packages` | boolean | Auto Print Packages |  | — |
| `auto_print_package_label` | boolean | Auto Print Package Label |  | — |
| `package_label_to_print` | selection | Package Label To Print |  | `pdf` / `zpl` |
| `barcode` | string | Barcode |  | — |
| `company_id` | many2one | Company Id | required | res.company |
| `create_backorder` | selection | Create Backorder | required | `ask` / `always` / `never` |
| `favorite_user_ids` | many2many | Favorite User Ids |  | res.users |
| `move_type` | selection | Move Type | required | `direct` / `one` |

### `stock.picking` — Transfer

**Required for create:** `move_type`, `location_id`, `location_dest_id`, `picking_type_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string *(ro)* | Name |  | — |
| `origin` | string | Origin |  | — |
| `note` | string | Note |  | — |
| `backorder_id` | many2one *(ro)* | Backorder Id |  | stock.picking |
| `backorder_ids` | one2many | Backorder Ids |  | stock.picking |
| `return_id` | many2one *(ro)* | Return Id |  | stock.picking |
| `return_ids` | one2many | Return Ids |  | stock.picking |
| `move_type` | selection | Move Type | required | `direct` / `one` |
| `state` | selection *(ro)* | Status |  | `draft` / `waiting` / `confirmed` / `assigned` / `done` / `cancel` |
| `reference_ids` | many2many *(ro)* | References |  | stock.reference |
| `priority` | selection | Priority |  | `0` / `1` |
| `scheduled_date` | datetime | Scheduled Date |  | — |
| `date_deadline` | datetime | Date Deadline |  | — |
| `has_deadline_issue` | boolean | Has Deadline Issue |  | — |
| `date_done` | datetime | Date Done |  | — |
| `location_id` | many2one | Location Id | required | stock.location |
| `location_dest_id` | many2one | Location Dest Id | required | stock.location |
| `move_ids` | one2many | Stock Moves |  | stock.move |
| `picking_type_id` | many2one | Picking Type Id | required | stock.picking.type |
| `warehouse_address_id` | many2one | Warehouse Address Id |  | res.partner |
| `picking_type_code` | selection *(ro)* | Picking Type Code |  | — |
| `picking_type_entire_packs` | boolean | Picking Type Entire Packs |  | — |
| `use_create_lots` | boolean | Use Create Lots |  | — |
| `use_existing_lots` | boolean | Use Existing Lots |  | — |
| `partner_id` | many2one | Partner Id |  | res.partner |
| `company_id` | many2one *(ro)* | Company |  | res.company |
| `user_id` | many2one | User Id |  | res.users |
| `move_line_ids` | one2many | Move Line Ids |  | stock.move.line |
| `package_history_ids` | many2many | Transfered Packages |  | stock.package.history |
| `owner_id` | many2one | Owner Id |  | res.partner |
| `printed` | boolean | Printed |  | — |
| `signature` | binary | Signature |  | — |
| `is_locked` | boolean | Is Locked |  | — |
| `shipping_weight` | float | Shipping Weight |  | — |
| `product_id` | many2one *(ro)* | Product Id |  | product.product |
| `lot_id` | many2one *(ro)* | Lot Id |  | stock.lot |
| `show_operations` | boolean | Show Operations |  | — |
| `partner_country_id` | many2one | Partner Country Id |  | res.country |

### `stock.move` — Stock Move

**Required for create:** `date`, `company_id`, `product_id`, `product_uom_qty`, `product_uom`, `location_id`, `location_dest_id`, `procure_method`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `sequence` | integer | Sequence |  | — |
| `priority` | selection | Priority |  | `0` / `1` |
| `date` | datetime | Date | required | — |
| `date_deadline` | datetime *(ro)* | Date Deadline |  | — |
| `company_id` | many2one | Company Id | required | res.company |
| `product_id` | many2one | Product Id | required | product.product |
| `never_product_template_attribute_value_ids` | many2many | Never attribute Values |  | product.template.attribute.value |
| `description_picking_manual` | string *(ro)* | Description Picking Manual |  | — |
| `product_qty` | float | Product Qty |  | — |
| `product_uom_qty` | float | Product Uom Qty | required | — |
| `product_uom` | many2one | Product Uom | required | uom.uom |
| `product_tmpl_id` | many2one | Product Tmpl Id |  | product.template |
| `location_id` | many2one | Location Id | required | stock.location |
| `location_dest_id` | many2one | Location Dest Id | required | stock.location |
| `location_final_id` | many2one | Location Final Id |  | stock.location |
| `location_usage` | selection | Source Location Type |  | — |
| `location_dest_usage` | selection | Destination Location Type |  | — |
| `partner_id` | many2one | Partner Id |  | res.partner |
| `move_dest_ids` | many2many | Move Dest Ids |  | stock.move |
| `move_orig_ids` | many2many | Move Orig Ids |  | stock.move |
| `picking_id` | many2one | Picking Id |  | stock.picking |
| `state` | selection *(ro)* | Status |  | `draft` / `waiting` / `confirmed` / `partially_available` / `assigned` / `done` / `cancel` |
| `picked` | boolean | Picked |  | — |
| `price_unit` | float | Price Unit |  | — |
| `origin` | string | Origin |  | — |
| `procure_method` | selection | Supply Method | required | `make_to_stock` / `make_to_order` |
| `scrap_id` | many2one *(ro)* | Scrap Id |  | stock.scrap |
| `reference_ids` | many2many | References |  | stock.reference |
| `rule_id` | many2one | Rule Id |  | stock.rule |
| `propagate_cancel` | boolean | Propagate Cancel |  | — |
| `delay_alert_date` | datetime | Delay Alert Date |  | — |
| `picking_type_id` | many2one | Picking Type Id |  | stock.picking.type |
| `is_inventory` | boolean | Is Inventory |  | — |
| `inventory_name` | string *(ro)* | Inventory Name |  | — |
| `move_line_ids` | one2many | Move Line Ids |  | stock.move.line |
| `origin_returned_move_id` | many2one | Origin Returned Move Id |  | stock.move |
| `returned_move_ids` | one2many | Returned Move Ids |  | stock.move |
| `restrict_partner_id` | many2one | Restrict Partner Id |  | res.partner |
| `route_ids` | many2many | Route Ids |  | stock.route |
| `warehouse_id` | many2one | Warehouse Id |  | stock.warehouse |
| `has_tracking` | selection | Product with Tracking |  | — |
| `quantity` | float | Quantity |  | — |
| `show_operations` | boolean | Show Operations |  | — |
| `picking_code` | selection *(ro)* | Picking Code |  | — |
| `is_storable` | boolean | Is Storable |  | — |
| `additional` | boolean | Additional |  | — |
| `reference` | string | Reference |  | — |
| `next_serial` | string | Next Serial |  | — |
| `next_serial_count` | integer | Next Serial Count |  | — |
| `orderpoint_id` | many2one | Orderpoint Id |  | stock.warehouse.orderpoint |
| `reservation_date` | date | Reservation Date |  | — |
| `packaging_uom_id` | many2one | Packaging Uom Id |  | uom.uom |
| `packaging_uom_qty` | float | Packaging Uom Qty |  | — |

### `stock.move.line` — Detailed Operation

**Required for create:** `company_id`, `product_uom_id`, `date`, `location_id`, `location_dest_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `picking_id` | many2one | Picking Id |  | stock.picking |
| `move_id` | many2one | Move Id |  | stock.move |
| `company_id` | many2one *(ro)* | Company | required | res.company |
| `product_id` | many2one | Product Id |  | product.product |
| `product_uom_id` | many2one | Product Uom Id | required | uom.uom |
| `product_category_name` | string | Product Category |  | — |
| `quantity` | float | Quantity |  | — |
| `quantity_product_uom` | float | Quantity Product Uom |  | — |
| `picked` | boolean | Picked |  | — |
| `package_id` | many2one | Package Id |  | stock.package |
| `lot_id` | many2one | Lot Id |  | stock.lot |
| `lot_name` | string | Lot Name |  | — |
| `result_package_id` | many2one | Result Package Id |  | stock.package |
| `result_package_dest_name` | string | Result Package Dest Name |  | — |
| `package_history_id` | many2one | Package History |  | stock.package.history |
| `is_entire_pack` | boolean | Is Entire Pack |  | — |
| `date` | datetime | Date | required | — |
| `scheduled_date` | datetime | Scheduled Date |  | — |
| `owner_id` | many2one | Owner Id |  | res.partner |
| `location_id` | many2one | Location Id | required | stock.location |
| `location_dest_id` | many2one | Location Dest Id | required | stock.location |
| `location_usage` | selection | Source Location Type |  | — |
| `location_dest_usage` | selection | Destination Location Type |  | — |
| `picking_partner_id` | many2one *(ro)* | Picking Partner Id |  | picking_id.partner_id |
| `move_partner_id` | many2one *(ro)* | Move Partner Id |  | move_id.partner_id |
| `picking_code` | selection *(ro)* | Picking Code |  | — |
| `picking_type_use_create_lots` | boolean *(ro)* | Picking Type Use Create Lots |  | — |
| `picking_type_use_existing_lots` | boolean *(ro)* | Picking Type Use Existing Lots |  | — |
| `state` | selection | State |  | — |
| `scrap_id` | many2one | Scrap Id |  | move_id.scrap_id |
| `is_inventory` | boolean | Is Inventory |  | — |
| `is_locked` | boolean *(ro)* | Is Locked |  | — |
| `consume_line_ids` | many2many | Consume Line Ids |  | stock.move.line |
| `produce_line_ids` | many2many | Produce Line Ids |  | stock.move.line |
| `reference` | string | Reference |  | — |
| `tracking` | selection *(ro)* | Tracking |  | — |
| `origin` | string | Source |  | — |
| `description_picking` | string | Description Picking |  | — |
| `picking_location_id` | many2one | Picking Location Id |  | picking_id.location_id |
| `picking_location_dest_id` | many2one | Picking Location Dest Id |  | picking_id.location_dest_id |

### `stock.lot` — Lot / Serial Number

**Required for create:** `name`, `product_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `ref` | string | Ref |  | — |
| `product_id` | many2one | Product Id | required | product.product |
| `product_uom_id` | many2one | Product Uom Id |  | uom.uom |
| `quant_ids` | one2many *(ro)* | Quant Ids |  | stock.quant |
| `note` | string | Description |  | — |
| `company_id` | many2one | Company Id |  | res.company |
| `location_id` | many2one | Location Id |  | stock.location |

### `stock.quant` — On-hand Quantity

**Required for create:** `product_id`, `location_id`, `reserved_quantity`, `in_date`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `product_id` | many2one | Product Id | required | product.product |
| `product_tmpl_id` | many2one | Product Template |  | product.template |
| `product_uom_id` | many2one *(ro)* | Product Uom Id |  | uom.uom |
| `is_favorite` | boolean | Is Favorite |  | — |
| `company_id` | many2one *(ro)* | Company |  | location_id.company_id |
| `location_id` | many2one | Location Id | required | stock.location |
| `warehouse_id` | many2one | Warehouse Id |  | stock.warehouse |
| `storage_category_id` | many2one | Storage Category Id |  | location_id.storage_category_id |
| `cyclic_inventory_frequency` | integer | Cyclic Inventory Frequency |  | — |
| `lot_id` | many2one | Lot Id |  | stock.lot |
| `package_id` | many2one | Package Id |  | stock.package |
| `owner_id` | many2one | Owner Id |  | res.partner |
| `quantity` | float *(ro)* | Quantity |  | — |
| `reserved_quantity` | float *(ro)* | Reserved Quantity | required | — |
| `in_date` | datetime *(ro)* | In Date | required | — |
| `tracking` | selection *(ro)* | Tracking |  | — |
| `product_categ_id` | many2one | Product Categ Id |  | product_tmpl_id.categ_id |
| `inventory_quantity` | float | Inventory Quantity |  | — |
| `inventory_diff_quantity` | float *(ro)* | Inventory Diff Quantity |  | — |
| `inventory_date` | date | Inventory Date |  | — |
| `inventory_quantity_set` | boolean | Inventory Quantity Set |  | — |
| `user_id` | many2one | User Id |  | res.users |

