# Accounting & Finance Modules


---

## account


### Chart of Accounts
| Model | Description |
|---|---|
| `account.account` | Chart of accounts entries |
| `account.group` | Account groups |
| `account.account.tag` | Account tags |
| `account.root` | Account hierarchy root |
| `account.code.mapping` | Account code mapping per company |
| `account.chart.template` | Chart of accounts template |

### Journal & Entries
| Model | Description |
|---|---|
| `account.journal` | Journals (sales, purchase, bank, cash) |
| `account.journal.group` | Journal groups |
| `account.move` | Journal entries and invoices |
| `account.move.line` | Journal entry lines |
| `account.move.send` | Invoice sending wizard |
| `account.bank.statement` | Bank statements |
| `account.bank.statement.line` | Bank statement lines |

### Tax
| Model | Description |
|---|---|
| `account.tax` | Taxes |
| `account.tax.group` | Tax groups |
| `account.tax.repartition.line` | Tax repartition lines (base/tax split) |
| `account.fiscal.position` | Fiscal positions (tax mapping) |
| `account.fiscal.position.account` | Account mapping in fiscal position |

### Payment & Reconciliation
| Model | Description |
|---|---|
| `account.payment` | Payments (customer/vendor) |
| `account.payment.term` | Payment terms |
| `account.payment.term.line` | Payment term lines |
| `account.payment.method` | Payment methods |
| `account.payment.method.line` | Journal payment method config |
| `account.partial.reconcile` | Partial reconciliation |
| `account.full.reconcile` | Full reconciliation |
| `account.reconcile.model` | Reconciliation rules |
| `account.reconcile.model.line` | Reconciliation rule lines |

### Reports
| Model | Description |
|---|---|
| `account.report` | Financial reports (P&L, balance sheet, etc.) |
| `account.report.line` | Report lines |
| `account.report.expression` | Report formula expressions |
| `account.report.column` | Report columns |
| `account.report.external.value` | External values for reports |

### Other
| Model | Description |
|---|---|
| `account.incoterms` | Incoterms |
| `account.cash.rounding` | Cash rounding methods |
| `account.lock_exception` | Lock date exceptions |
| `account.document.import.mixin` | Document import mixin |
| `sequence.mixin` | Sequence on name |

---

## account_edi


| Model | Description |
|---|---|
| `account.edi.document` | EDI documents attached to moves |
| `account.edi.format` | EDI format definitions |

---

## account_edi_ubl_cii


| Model | Description |
|---|---|
| `account.edi.common` | Common EDI mixin |
| `account.edi.xml.cii` | CII (Cross Industry Invoice) format |
| `account.edi.xml.ubl_20` | UBL 2.0 format |
| `account.edi.xml.ubl_21` | UBL 2.1 format |
| `account.edi.xml.ubl_bis3` | UBL BIS3 (Peppol) format |
| `account.edi.xml.ubl_nl` | Dutch UBL NLCIUS format |
| `account.edi.xml.ubl_de` | German XRechnung format |
| `account.edi.xml.ubl_sg` | Singapore UBL format |
| `account.edi.xml.ubl_a_nz` | Australia/NZ UBL PINT format |
| `account.edi.xml.ubl_efff` | Belgian e-fff format |

---

## account_payment


Extends `payment` module to link transactions to journal entries.

| Model (extended) | Extension |
|---|---|
| `payment.transaction` | Links to account.payment |
| `payment.provider` | Journal configuration |
| `account.journal` | Payment provider link |
| `account.payment` | Online payment fields |

---

## payment


| Model | Description |
|---|---|
| `payment.provider` | Payment providers (Stripe, PayPal, etc.) |
| `payment.method` | Payment methods per provider |
| `payment.token` | Saved payment tokens (cards) |
| `payment.transaction` | Payment transactions |

---

## account_check_printing


Extends `ir.sequence` for check numbering. No new models.

---

## account_edi_proxy_client


| Model | Description |
|---|---|
| `account_edi_proxy_client.user` | Proxy client users for EDI services |

---

## account_debit_note


No new models — adds debit note wizard to `account.move`.

---

## account_fleet


Links fleet service costs to vendor bills. Extends `fleet.vehicle.log.services` and `account.move.line`.

---
