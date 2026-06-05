# CRM — Field Reference

### `crm.lead` — Lead / Opportunity

**Required for create:** `name`, `type`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `user_id` | many2one | Salesperson |  | res.users |
| `team_id` | many2one | Sales Team |  | crm.team |
| `company_id` | many2one | Company |  | res.company |
| `referred` | string | Referred |  | — |
| `description` | string | Description |  | — |
| `active` | boolean | Active |  | — |
| `type` | selection | Type | required | `lead` / `opportunity` |
| `priority` | selection | Priority |  | `0` / `1` / `2` / `3` |
| `stage_id` | many2one | Stage |  | crm.stage |
| `stage_id_color` | integer | Stage Color |  | — |
| `tag_ids` | many2many | Tags |  | crm.tag |
| `color` | integer | Color |  | — |
| `expected_revenue` | float | Expected Revenue |  | — |
| `prorated_revenue` | float | Prorated Revenue |  | — |
| `recurring_revenue` | float | Recurring Revenue |  | — |
| `recurring_plan` | many2one | Recurring Plan |  | crm.recurring.plan |
| `recurring_revenue_monthly` | float | Recurring Revenue Monthly |  | — |
| `recurring_revenue_monthly_prorated` | float | Recurring Revenue Monthly Prorated |  | — |
| `recurring_revenue_prorated` | float | Recurring Revenue Prorated |  | — |
| `date_closed` | datetime *(ro)* | Date Closed |  | — |
| `date_automation_last` | datetime *(ro)* | Date Automation Last |  | — |
| `date_open` | datetime *(ro)* | Date Open |  | — |
| `day_open` | float | Day Open |  | — |
| `day_close` | float | Day Close |  | — |
| `date_last_stage_update` | datetime *(ro)* | Date Last Stage Update |  | — |
| `date_conversion` | datetime *(ro)* | Date Conversion |  | — |
| `date_deadline` | date | Date Deadline |  | — |
| `partner_id` | many2one | Contact |  | res.partner |
| `partner_is_blacklisted` | boolean *(ro)* | Partner Is Blacklisted |  | — |
| `contact_name` | string | Contact Name |  | — |
| `partner_name` | string | Partner Name |  | — |
| `function` | string | Function |  | — |
| `email_from` | string | Email From |  | — |
| `email_normalized` | string | Email Normalized |  | — |
| `email_domain_criterion` | string | Email Domain Criterion |  | — |
| `phone` | string | Phone |  | — |
| `phone_sanitized` | string | Phone Sanitized |  | — |
| `phone_state` | selection | Phone Quality |  | `correct` / `incorrect` |
| `email_state` | selection | Email Quality |  | `correct` / `incorrect` |
| `website` | string | Website |  | — |
| `lang_id` | many2one | Language |  | res.lang |
| `lang_code` | string | Lang Code |  | — |
| `street` | string | Street |  | — |
| `street2` | string | Street2 |  | — |
| `zip` | string | Zip |  | — |
| `city` | string | City |  | — |
| `state_id` | many2one | State |  | res.country.state |
| `country_id` | many2one | Country |  | res.country |
| `probability` | float | Probability |  | — |
| `automated_probability` | float *(ro)* | Automated Probability |  | — |
| `won_status` | selection | Won/Lost |  | `won` / `lost` / `pending` |
| `lost_reason_id` | many2one | Lost Reason |  | crm.lost.reason |
| `calendar_event_ids` | one2many | Meetings |  | calendar.event |
| `campaign_id` | many2one | Campaign Id |  | — |
| `medium_id` | many2one | Medium Id |  | — |
| `source_id` | many2one | Source Id |  | — |

### `crm.stage` — Stage

**Required for create:** `name`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `sequence` | integer | Sequence |  | — |
| `is_won` | boolean | Is Won |  | — |
| `rotting_threshold_days` | integer | Rotting Threshold Days |  | — |
| `requirements` | string | Requirements |  | — |
| `team_ids` | many2many | Sales Teams |  | crm.team |
| `fold` | boolean | Fold |  | — |
| `color` | integer | Color |  | — |

### `crm.team` — Sales Team

**Required for create:** `name`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `sequence` | integer | Sequence |  | — |
| `active` | boolean | Active |  | — |
| `company_id` | many2one | Company |  | res.company |
| `currency_id` | many2one *(ro)* | Currency |  | res.currency |
| `user_id` | many2one | Team Leader |  | res.users |
| `crm_team_member_ids` | one2many | Sales Team Members |  | crm.team.member |
| `crm_team_member_all_ids` | one2many | Sales Team Members (incl. inactive) |  | crm.team.member |
| `color` | integer | Color Index |  | — |
| `favorite_user_ids` | many2many | Favorite Members |  | res.users |

