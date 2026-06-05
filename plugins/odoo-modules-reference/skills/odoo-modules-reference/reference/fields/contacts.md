# Contacts & Users — Field Reference

### `res.partner` — Contact

**Required for create:** —

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name |  | — |
| `complete_name` | string | Complete Name |  | — |
| `parent_name` | string *(ro)* | Parent name |  | — |
| `ref` | string | Reference |  | — |
| `lang` | selection | Language |  | — |
| `tz` | selection | Timezone |  | — |
| `vat` | string | Tax ID |  | — |
| `company_registry` | string | Company ID |  | — |
| `website` | string | Website |  | — |
| `comment` | string | Notes |  | — |
| `active` | boolean | Active |  | — |
| `employee` | boolean | Employee |  | — |
| `function` | string | Job Position |  | — |
| `type` | selection | Address Type |  | `contact` / `invoice` / `delivery` / `other` |
| `street` | string | Street |  | — |
| `street2` | string | Street2 |  | — |
| `zip` | string | Zip |  | — |
| `city` | string | City |  | — |
| `country_code` | string | Country Code |  | — |
| `partner_latitude` | float | Geo Latitude |  | — |
| `partner_longitude` | float | Geo Longitude |  | — |
| `email` | string | Email |  | — |
| `phone` | string | Phone |  | — |
| `is_company` | boolean | Is a Company |  | — |
| `color` | integer | Color Index |  | — |
| `partner_share` | boolean | Partner Share |  | — |
| `commercial_company_name` | string | Commercial Company Name |  | — |
| `company_name` | string | Company Name |  | — |
| `barcode` | string | Barcode |  | — |

### `res.users` — User

**Required for create:** `partner_id`, `login`, `company_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `partner_id` | many2one | Related Partner | required | res.partner |
| `login` | string | Login | required | — |
| `api_key_ids` | one2many | API Keys |  | res.users.apikeys |
| `signature` | string | Email Signature |  | — |
| `active` | boolean | Active |  | — |
| `active_partner` | boolean *(ro)* | Partner is Active |  | — |
| `action_id` | many2one | Home Action |  | ir.actions.actions |
| `log_ids` | one2many | User log entries |  | res.users.log |
| `device_ids` | one2many | User devices |  | res.device |
| `login_date` | datetime | Latest Login |  | — |
| `share` | boolean | Share User |  | — |
| `res_users_settings_ids` | one2many | Res Users Settings Ids |  | res.users.settings |
| `company_id` | many2one | Company | required | res.company |
| `company_ids` | many2many | Companies |  | res.company |
| `name` | string | Name |  | — |
| `email` | string | Email |  | — |
| `phone` | string | Phone |  | — |
| `group_ids` | many2many | Groups |  | res.groups |

### `res.company` — Company

**Required for create:** `fiscalyear_last_day`, `fiscalyear_last_month`, `account_price_include`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `fiscalyear_last_day` | integer | Fiscalyear Last Day | required | — |
| `fiscalyear_last_month` | selection | Fiscalyear Last Month | required | `1` / `2` / `3` / `4` / `5` / `6` / `7` / `8` / `9` / `10` / `11` / `12` |
| `fiscalyear_lock_date` | date | Global Lock Date |  | — |
| `tax_lock_date` | date | Tax Return Lock Date |  | — |
| `sale_lock_date` | date | Sales Lock Date |  | — |
| `purchase_lock_date` | date | Purchase Lock date |  | — |
| `hard_lock_date` | date | Hard Lock Date |  | — |
| `transfer_account_id` | many2one | Inter-Banks Transfer Account |  | account.account |
| `expects_chart_of_accounts` | boolean | Expects a Chart of Accounts |  | — |
| `chart_template` | selection | Chart Template |  | — |
| `bank_account_code_prefix` | string | Prefix of the bank accounts |  | — |
| `cash_account_code_prefix` | string | Prefix of the cash accounts |  | — |
| `default_cash_difference_income_account_id` | many2one | Cash Difference Income |  | account.account |
| `default_cash_difference_expense_account_id` | many2one | Cash Difference Expense |  | account.account |
| `account_journal_suspense_account_id` | many2one | Journal Suspense Account |  | account.account |
| `account_journal_early_pay_discount_gain_account_id` | many2one | Cash Discount Write-Off Gain Account |  | account.account |
| `account_journal_early_pay_discount_loss_account_id` | many2one | Cash Discount Write-Off Loss Account |  | account.account |
| `transfer_account_code_prefix` | string | Prefix of the transfer accounts |  | — |
| `account_sale_tax_id` | many2one | Default Sale Tax |  | account.tax |
| `account_purchase_tax_id` | many2one | Default Purchase Tax |  | account.tax |
| `account_purchase_receipt_fiscal_position_id` | many2one | Default Purchase Receipt Fiscal Position |  | account.fiscal.position |
| `tax_calculation_rounding_method` | selection | Tax Calculation Rounding Method |  | `round_globally` / `round_per_line` |
| `currency_exchange_journal_id` | many2one | Exchange Gain or Loss Journal |  | account.journal |
| `income_currency_exchange_account_id` | many2one | Gain Exchange Rate Account |  | account.account |
| `expense_currency_exchange_account_id` | many2one | Loss Exchange Rate Account |  | account.account |
| `anglo_saxon_accounting` | boolean | Use anglo-saxon accounting |  | — |
| `bank_journal_ids` | one2many | Bank Journals |  | account.journal |
| `incoterm_id` | many2one | Default incoterm |  | account.incoterms |
| `qr_code` | boolean | Display QR-code on invoices |  | — |
| `link_qr_code` | boolean | Display Link QR-code |  | — |
| `display_invoice_amount_total_words` | boolean | Total amount of invoice in letters |  | — |
| `display_invoice_tax_company_currency` | boolean | Taxes in company currency |  | — |
| `account_use_credit_limit` | boolean | Sales Credit Limit |  | — |
| `batch_payment_sequence_id` | many2one *(ro)* | Batch Payment Sequence Id |  | ir.sequence |
| `account_opening_move_id` | many2one | Opening Journal Entry |  | account.move |
| `account_opening_journal_id` | many2one | Opening Journal |  | account.journal |
| `account_opening_date` | date | Opening Entry |  | — |
| `invoice_terms` | string | Default Terms and Conditions |  | — |
| `terms_type` | selection | Terms & Conditions format |  | `plain` / `html` |
| `invoice_terms_html` | string | Default Terms and Conditions as a Web page |  | — |
| `account_default_pos_receivable_account_id` | many2one | Default PoS Receivable Account |  | account.account |
| `expense_accrual_account_id` | many2one | Expense Accrual Account Id |  | account.account |
| `revenue_accrual_account_id` | many2one | Revenue Accrual Account Id |  | account.account |
| `automatic_entry_default_journal_id` | many2one | Automatic Entry Default Journal Id |  | account.journal |
| `domestic_fiscal_position_id` | many2one | Domestic Fiscal Position Id |  | account.fiscal.position |
| `account_fiscal_country_id` | many2one | Fiscal Country |  | res.country |
| `tax_exigibility` | boolean | Use Cash Basis |  | — |
| `tax_cash_basis_journal_id` | many2one | Cash Basis Journal |  | account.journal |
| `account_cash_basis_base_account_id` | many2one | Base Tax Received Account |  | account.account |
| `account_storno` | boolean | Storno accounting |  | — |
| `fiscal_position_ids` | one2many | Fiscal Position Ids |  | account.fiscal.position |
| `quick_edit_mode` | selection | Quick encoding |  | `out_invoices` / `in_invoices` / `out_and_in_invoices` |
| `account_discount_income_allocation_id` | many2one | Separate account for income discount |  | account.account |
| `account_discount_expense_allocation_id` | many2one | Separate account for expense discount |  | account.account |
| `restrictive_audit_trail` | boolean | Restrictive Audit Trail |  | — |
| `autopost_bills` | boolean | Auto-validate bills |  | — |
| `account_price_include` | selection | Default Sales Price Include | required | `tax_included` / `tax_excluded` |
| `income_account_id` | many2one | Income Account |  | account.account |
| `expense_account_id` | many2one | Expense Account |  | account.account |
| `price_difference_account_id` | many2one | Price Difference Account |  | account.account |

