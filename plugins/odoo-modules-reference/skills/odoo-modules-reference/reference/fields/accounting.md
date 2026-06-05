# Accounting — Field Reference

### `account.move` — Invoice / Bill / Journal Entry

**Required for create:** `date`, `state`, `move_type`, `journal_id`, `auto_post`, `currency_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Number |  | — |
| `ref` | string | Reference |  | — |
| `date` | date | Date | required | — |
| `state` | selection *(ro)* | Status | required | `draft` / `posted` / `cancel` |
| `move_type` | selection *(ro)* | Type | required | `entry` / `out_invoice` / `out_refund` / `in_invoice` / `in_refund` / `out_receipt` / `in_receipt` |
| `journal_id` | many2one | Journal | required | account.journal |
| `company_id` | many2one | Company |  | res.company |
| `line_ids` | one2many | Journal Items |  | account.move.line |
| `journal_line_ids` | one2many | Journal Items (DEPRECATED) |  | account.move.line |
| `exchange_diff_partial_ids` | one2many | Related reconciliation |  | account.partial.reconcile |
| `origin_payment_id` | many2one | Payment |  | account.payment |
| `matched_payment_ids` | many2many | Matched Payments |  | account.payment |
| `statement_line_id` | many2one | Statement Line |  | account.bank.statement.line |
| `statement_id` | many2one | Statement Id |  | statement_line_id.statement_id |
| `adjusting_entry_origin_move_ids` | many2many | Adjusting Entry Origin Moves |  | account.move |
| `adjusting_entries_move_ids` | many2many | Created Adjusting Entries |  | account.move |
| `tax_cash_basis_rec_id` | many2one | Tax Cash Basis Entry of |  | account.partial.reconcile |
| `tax_cash_basis_origin_move_id` | many2one *(ro)* | Cash Basis Origin |  | account.move |
| `tax_cash_basis_created_move_ids` | one2many | Cash Basis Entries |  | account.move |
| `always_tax_exigible` | boolean | Always Tax Exigible |  | — |
| `auto_post` | selection | Auto-post | required | `no` / `at_date` / `monthly` / `quarterly` / `yearly` |
| `auto_post_until` | date | Auto-post until |  | — |
| `auto_post_origin_id` | many2one *(ro)* | First recurring entry |  | account.move |
| `checked` | boolean | Reviewed |  | — |
| `posted_before` | boolean | Posted Before |  | — |
| `made_sequence_gap` | boolean | Made Sequence Gap |  | — |
| `country_code` | string *(ro)* | Country Code |  | — |
| `account_fiscal_country_group_codes` | json | Account Fiscal Country Group Codes |  | — |
| `company_price_include` | selection *(ro)* | Company Price Include |  | — |
| `attachment_ids` | one2many | Attachments |  | ir.attachment |
| `audit_trail_message_ids` | one2many | Audit Trail Messages |  | mail.message |
| `restrict_mode_hash_table` | boolean | Restrict Mode Hash Table |  | — |
| `secure_sequence_number` | integer *(ro)* | Inalterability No Gap Sequence # |  | — |
| `inalterable_hash` | string *(ro)* | Inalterability Hash |  | — |
| `invoice_line_ids` | one2many | Invoice lines |  | account.move.line |
| `invoice_date` | date | Invoice/Bill Date |  | — |
| `invoice_date_due` | date | Due Date |  | — |
| `delivery_date` | date | Delivery Date |  | — |
| `taxable_supply_date` | date | Taxable Supply Date |  | — |
| `invoice_payment_term_id` | many2one | Payment Terms |  | account.payment.term |
| `tax_calculation_rounding_method` | selection *(ro)* | Tax calculation rounding method |  | — |
| `partner_id` | many2one | Partner |  | res.partner |
| `commercial_partner_id` | many2one *(ro)* | Commercial Entity |  | res.partner |
| `partner_shipping_id` | many2one | Delivery Address |  | res.partner |
| `partner_bank_id` | many2one | Recipient Bank |  | res.partner.bank |
| `fiscal_position_id` | many2one | Fiscal Position |  | account.fiscal.position |
| `payment_reference` | string | Payment Reference |  | — |
| `qr_code_method` | selection | Payment QR-code |  | — |
| `preferred_payment_method_line_id` | many2one | Preferred Payment Method Line |  | account.payment.method.line |
| `company_currency_id` | many2one *(ro)* | Company Currency |  | company_id.currency_id |
| `currency_id` | many2one | Currency | required | res.currency |
| `invoice_currency_rate` | float | Currency Rate |  | — |
| `amount_untaxed` | float *(ro)* | Untaxed Amount |  | — |
| `amount_tax` | float *(ro)* | Tax |  | — |
| `amount_total` | float *(ro)* | Total |  | — |
| `amount_residual` | float | Amount Due |  | — |
| `amount_untaxed_signed` | float *(ro)* | Untaxed Amount Signed |  | — |
| `amount_untaxed_in_currency_signed` | float *(ro)* | Untaxed Amount Signed Currency |  | — |
| `amount_tax_signed` | float *(ro)* | Tax Signed |  | — |
| `amount_total_signed` | float *(ro)* | Total Signed |  | — |
| `amount_total_in_currency_signed` | float *(ro)* | Total in Currency Signed |  | — |
| `amount_residual_signed` | float | Amount Due Signed |  | — |
| `payment_state` | selection *(ro)* | Payment Status |  | `not_paid` / `in_payment` / `paid` / `partial` / `reversed` / `blocked` / `invoicing_legacy` |
| `reversed_entry_id` | many2one *(ro)* | Reversal of |  | account.move |
| `reversal_move_ids` | one2many | Reversal Move Ids |  | account.move |
| `invoice_source_email` | string | Source Email |  | — |
| `invoice_partner_display_name` | string | Invoice Partner Display Name |  | — |
| `is_manually_modified` | boolean | Is Manually Modified |  | — |
| `quick_edit_total_amount` | float | Total (Tax inc.) |  | — |
| `narration` | string | Terms and Conditions |  | — |
| `is_move_sent` | boolean *(ro)* | Is Move Sent |  | — |
| `invoice_user_id` | many2one | Salesperson |  | res.users |
| `user_id` | many2one | User |  | invoice_user_id |
| `invoice_origin` | string *(ro)* | Origin |  | — |
| `invoice_incoterm_id` | many2one | Incoterm |  | account.incoterms |
| `incoterm_location` | string | Incoterm Location |  | — |
| `invoice_cash_rounding_id` | many2one | Cash Rounding Method |  | account.cash.rounding |
| `sending_data` | json | Sending Data |  | — |
| `invoice_pdf_report_id` | many2one | PDF Attachment |  | ir.attachment |
| `invoice_pdf_report_file` | binary | PDF File |  | — |

### `account.move.line` — Journal Entry Line

**Required for create:** `move_id`, `currency_id`, `display_type`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `move_id` | many2one *(ro)* | Journal Entry | required | account.move |
| `journal_id` | many2one | Journal Id |  | move_id.journal_id |
| `company_id` | many2one *(ro)* | Company Id |  | move_id.company_id |
| `company_currency_id` | many2one *(ro)* | Company Currency |  | move_id.company_currency_id |
| `move_name` | string | Number |  | — |
| `parent_state` | selection | Parent State |  | — |
| `date` | date | Date |  | — |
| `invoice_date` | date | Invoice Date |  | — |
| `ref` | string | Ref |  | — |
| `is_storno` | boolean | Company Storno Accounting |  | — |
| `sequence` | integer | Sequence |  | — |
| `move_type` | selection | Move Type |  | — |
| `account_id` | many2one | Account |  | account.account |
| `account_name` | string | Account Name |  | — |
| `account_code` | string | Account Code |  | — |
| `name` | string | Label |  | — |
| `debit` | float | Debit |  | — |
| `credit` | float | Credit |  | — |
| `balance` | float | Balance |  | — |
| `amount_currency` | float | Amount in Currency |  | — |
| `currency_id` | many2one | Currency | required | res.currency |
| `partner_id` | many2one | Partner |  | res.partner |
| `is_imported` | boolean | Is Imported |  | — |
| `reconcile_model_id` | many2one *(ro)* | Reconciliation Model |  | account.reconcile.model |
| `payment_id` | many2one | Originator Payment |  | account.payment |
| `statement_line_id` | many2one | Originator Statement Line |  | account.bank.statement.line |
| `statement_id` | many2one | Statement Id |  | statement_line_id.statement_id |
| `commercial_partner_country` | many2one | Commercial Partner Country |  | move_id.commercial_partner_id.country_id |
| `tax_ids` | many2many | Taxes |  | account.tax |
| `group_tax_id` | many2one | Originator Group of Taxes |  | account.tax |
| `tax_line_id` | many2one | Originator Tax |  | account.tax |
| `tax_group_id` | many2one | Originator tax group |  | tax_line_id.tax_group_id |
| `tax_base_amount` | float *(ro)* | Base Amount |  | — |
| `tax_repartition_line_id` | many2one *(ro)* | Originator Tax Distribution Line |  | account.tax.repartition.line |
| `tax_tag_ids` | many2many | Tags |  | account.account.tag |
| `extra_tax_data` | json | Extra Tax Data |  | — |
| `amount_residual` | float | Residual Amount |  | — |
| `amount_residual_currency` | float | Residual Amount in Currency |  | — |
| `reconciled` | boolean | Reconciled |  | — |
| `full_reconcile_id` | many2one *(ro)* | Matching |  | account.full.reconcile |
| `matched_debit_ids` | one2many *(ro)* | Matched Debits |  | account.partial.reconcile |
| `matched_credit_ids` | one2many *(ro)* | Matched Credits |  | account.partial.reconcile |
| `matching_number` | string | Matching # |  | — |
| `is_account_reconcile` | boolean | Account Reconcile |  | — |
| `account_type` | selection | Internal Type |  | — |
| `account_internal_group` | selection | Account Internal Group |  | — |
| `account_root_id` | many2one | Account Root |  | account_id.root_id |
| `product_category_id` | many2one | Product Category Id |  | product_id.product_tmpl_id.categ_id |
| `display_type` | selection | Display Type | required | `product` / `cogs` / `tax` / `discount` / `rounding` / `payment_term` / `line_section` / `line_subsection` / `line_note` / `epd` / `non_deductible_product_total` / `non_deductible_product` / `non_deductible_tax` |
| `collapse_composition` | boolean | Hide Composition |  | — |
| `collapse_prices` | boolean | Hide Prices |  | — |
| `product_id` | many2one | Product |  | product.product |
| `product_uom_id` | many2one | Unit |  | uom.uom |
| `quantity` | float | Quantity |  | — |
| `date_maturity` | date | Due Date |  | — |
| `price_unit` | float | Unit Price |  | — |
| `price_subtotal` | float | Subtotal |  | — |
| `price_total` | float | Total |  | — |
| `discount` | float | Discount (%) |  | — |
| `tax_calculation_rounding_method` | selection *(ro)* | Tax calculation rounding method |  | — |
| `deductible_amount` | float | Deductible Amount |  | — |
| `analytic_line_ids` | one2many | Analytic lines |  | account.analytic.line |
| `analytic_distribution` | json | Analytic Distribution |  | — |
| `discount_date` | date *(ro)* | Discount Date |  | — |
| `discount_amount_currency` | float | Discount amount in Currency |  | — |
| `discount_balance` | float | Discount Balance |  | — |
| `no_followup` | boolean | No Follow-Up |  | — |

### `account.payment` — Payment

**Required for create:** `date`, `journal_id`, `company_id`, `state`, `payment_type`, `partner_type`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Number |  | — |
| `date` | date | Date | required | — |
| `move_id` | many2one | Journal Entry |  | account.move |
| `journal_id` | many2one | Journal Id | required | account.journal |
| `company_id` | many2one | Company Id | required | res.company |
| `state` | selection | State | required | `draft` / `in_process` / `paid` / `canceled` / `rejected` |
| `is_reconciled` | boolean | Is Reconciled |  | — |
| `is_matched` | boolean | Is Matched With a Bank Statement |  | — |
| `is_sent` | boolean *(ro)* | Is Sent |  | — |
| `partner_bank_id` | many2one | Recipient Bank Account |  | res.partner.bank |
| `paired_internal_transfer_payment_id` | many2one | Paired Internal Transfer Payment Id |  | account.payment |
| `payment_method_line_id` | many2one | Payment Method |  | account.payment.method.line |
| `payment_method_id` | many2one | Method |  | payment_method_line_id.payment_method_id |
| `amount` | float | Amount |  | — |
| `payment_type` | selection | Payment Type | required | `outbound` / `inbound` |
| `partner_type` | selection | Partner Type | required | `customer` / `supplier` |
| `memo` | string | Memo |  | — |
| `payment_reference` | string | Payment Reference |  | — |
| `currency_id` | many2one | Currency |  | res.currency |
| `company_currency_id` | many2one | Company Currency |  | company_id.currency_id |
| `partner_id` | many2one | Customer/Vendor |  | res.partner |
| `outstanding_account_id` | many2one | Outstanding Account |  | account.account |
| `destination_account_id` | many2one | Destination Account |  | account.account |
| `invoice_ids` | many2many | Invoices |  | account.move |
| `payment_method_code` | string | Payment Method Code |  | — |
| `need_cancel_request` | boolean | Need Cancel Request |  | — |
| `country_code` | string | Country Code |  | — |
| `amount_company_currency_signed` | float | Amount Company Currency Signed |  | — |
| `attachment_ids` | one2many | Attachments |  | ir.attachment |

### `account.journal` — Journal

**Required for create:** `currency_id`, `account_price_include`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `currency_id` | many2one | Currency | required | res.currency |
| `currency_exchange_journal_id` | many2one | Currency Exchange Journal |  | account.journal |
| `income_currency_exchange_account_id` | many2one | Gain Exchange Rate Account |  | account.account |
| `expense_currency_exchange_account_id` | many2one | Loss Exchange Rate Account |  | account.account |
| `chart_template` | selection | Chart Template |  | — |
| `sale_tax_id` | many2one | Default Sale Tax |  | account.tax |
| `purchase_tax_id` | many2one | Default Purchase Tax |  | account.tax |
| `account_price_include` | selection | Default Sales Price Include | required | — |
| `tax_calculation_rounding_method` | selection | Tax calculation rounding method |  | — |
| `account_journal_suspense_account_id` | many2one | Bank Suspense |  | account.account |
| `transfer_account_id` | many2one | Internal Transfer |  | account.account |
| `module_account_accountant` | boolean | Accounting |  | — |
| `group_cash_rounding` | boolean | Cash Rounding |  | — |
| `show_sale_receipts` | boolean | Sale Receipt |  | — |
| `module_account_budget` | boolean | Budget Management |  | — |
| `module_account_payment` | boolean | Invoice Online Payment |  | — |
| `module_account_reports` | boolean | Module Account Reports |  | — |
| `module_account_check_printing` | boolean | Module Account Check Printing |  | — |
| `module_account_batch_payment` | boolean | Use batch payments |  | — |
| `module_account_iso20022` | boolean | SEPA Credit Transfer / ISO20022 |  | — |
| `module_account_sepa_direct_debit` | boolean | Use SEPA Direct Debit |  | — |
| `module_account_bank_statement_import_qif` | boolean | Module Account Bank Statement Import Qif |  | — |
| `module_currency_rate_live` | boolean | Automatic Currency Rates |  | — |
| `module_account_intrastat` | boolean | Intrastat |  | — |
| `module_product_margin` | boolean | Allow Product Margin |  | — |
| `module_account_extract` | boolean | Document Digitization |  | — |
| `module_account_invoice_extract` | boolean | Module Account Invoice Extract |  | — |
| `module_account_bank_statement_extract` | boolean | Module Account Bank Statement Extract |  | — |
| `module_snailmail_account` | boolean | Snailmail |  | — |
| `module_account_peppol` | boolean | PEPPOL Invoicing |  | — |
| `tax_exigibility` | boolean | Cash Basis |  | — |
| `tax_cash_basis_journal_id` | many2one | Tax Cash Basis Journal |  | account.journal |
| `account_cash_basis_base_account_id` | many2one | Base Tax Received Account |  | account.account |
| `qr_code` | boolean | Display SEPA QR-code |  | — |
| `link_qr_code` | boolean | Display Link QR-code |  | — |
| `incoterm_id` | many2one | Default incoterm |  | account.incoterms |
| `invoice_terms` | string | Terms & Conditions |  | — |
| `invoice_terms_html` | string | Terms & Conditions as a Web page |  | — |
| `terms_type` | selection | Terms Type |  | — |
| `display_invoice_amount_total_words` | boolean | Total amount of invoice in letters |  | — |
| `display_invoice_tax_company_currency` | boolean | Taxes in company currency |  | — |
| `use_invoice_terms` | boolean | Default Terms & Conditions |  | — |
| `account_use_credit_limit` | boolean | Sales Credit Limit |  | — |
| `country_code` | string *(ro)* | Country Code |  | — |
| `account_storno` | boolean | Storno accounting |  | — |
| `display_account_storno` | boolean | Display Account Storno |  | — |
| `group_sale_delivery_address` | boolean | Group Sale Delivery Address |  | — |
| `quick_edit_mode` | selection | Quick encoding |  | — |
| `account_journal_early_pay_discount_loss_account_id` | many2one | Early Discount Loss |  | account.account |
| `account_journal_early_pay_discount_gain_account_id` | many2one | Early Discount Gain |  | account.account |
| `account_discount_income_allocation_id` | many2one | Vendor Bills Discounts Account |  | account.account |
| `account_discount_expense_allocation_id` | many2one | Customer Invoices Discounts Account |  | account.account |
| `restrictive_audit_trail` | boolean | Restricted Audit Trail |  | — |
| `force_restrictive_audit_trail` | boolean | Forced Audit Trail |  | — |
| `autopost_bills` | boolean | Autopost Bills |  | — |
| `income_account_id` | many2one | Income Account Id |  | company_id.income_account_id |
| `expense_account_id` | many2one | Expense Account Id |  | company_id.expense_account_id |

### `account.tax` — Tax

**Required for create:** `name`, `type_tax_use`, `amount_type`, `company_id`, `sequence`, `amount`, `tax_group_id`, `country_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Tax Name | required | — |
| `type_tax_use` | selection | Tax Type | required | `sale` / `purchase` / `none` |
| `tax_scope` | selection | Tax Scope |  | `service` / `consu` |
| `amount_type` | selection | Tax Computation | required | `group` / `fixed` / `percent` / `division` |
| `fiscal_position_ids` | many2many | Fiscal Position Ids |  | account.fiscal.position |
| `original_tax_ids` | many2many | Replaces |  | account.tax |
| `replacing_tax_ids` | many2many *(ro)* | Replaced by |  | account.tax |
| `is_domestic` | boolean | Is Domestic |  | — |
| `active` | boolean | Active |  | — |
| `company_id` | many2one *(ro)* | Company | required | res.company |
| `children_tax_ids` | many2many | Children Taxes |  | account.tax |
| `sequence` | integer | Sequence | required | — |
| `amount` | float | Amount | required | — |
| `description` | string | Description |  | — |
| `invoice_label` | string | Label on Invoices |  | — |
| `company_price_include` | selection | Company Price Include |  | — |
| `price_include_override` | selection | Included in Price |  | `tax_included` / `tax_excluded` |
| `include_base_amount` | boolean | Affect Base of Subsequent Taxes |  | — |
| `is_base_affected` | boolean | Base Affected by Previous Taxes |  | — |
| `analytic` | boolean | Include in Analytic Cost |  | — |
| `tax_group_id` | many2one | Tax Group | required | account.tax.group |
| `hide_tax_exigibility` | boolean *(ro)* | Hide Use Cash Basis Option |  | — |
| `tax_exigibility` | selection | Tax Exigibility |  | `on_invoice` / `on_payment` |
| `cash_basis_transition_account_id` | many2one | Cash Basis Transition Account |  | account.account |
| `invoice_repartition_line_ids` | one2many | Distribution for Invoices |  | account.tax.repartition.line |
| `refund_repartition_line_ids` | one2many | Distribution for Refund Invoices |  | account.tax.repartition.line |
| `repartition_line_ids` | one2many | Distribution |  | account.tax.repartition.line |
| `country_id` | many2one | Country | required | res.country |
| `country_code` | string *(ro)* | Country Code |  | — |
| `invoice_legal_notes` | string | Legal Notes |  | — |

### `account.payment.term` — Payment Terms

**Required for create:** `name`, `sequence`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Payment Terms | required | — |
| `active` | boolean | Active |  | — |
| `note` | string | Description on the Invoice |  | — |
| `line_ids` | one2many | Terms |  | account.payment.term.line |
| `company_id` | many2one | Company |  | res.company |
| `sequence` | integer | Sequence | required | — |
| `display_on_invoice` | boolean | Show installment dates |  | — |
| `discount_percentage` | float | Discount % |  | — |
| `discount_days` | integer | Discount Days |  | — |
| `early_pay_discount_computation` | selection | Cash Discount Tax Reduction |  | `included` / `excluded` / `mixed` |
| `early_discount` | boolean | Early Discount |  | — |

