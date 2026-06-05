# Project — Field Reference

### `project.project` — Project

**Required for create:** `name`, `privacy_visibility`, `last_update_status`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `description` | string | Description |  | — |
| `active` | boolean | Active |  | — |
| `sequence` | integer | Sequence |  | — |
| `partner_id` | many2one | Customer |  | res.partner |
| `company_id` | many2one | Company |  | res.company |
| `analytic_account_balance` | float | Analytic Account Balance |  | — |
| `account_id` | many2one | Account Id |  | account.analytic.account |
| `favorite_user_ids` | many2many | Members |  | res.users |
| `label_tasks` | string | Use Tasks as |  | — |
| `tasks` | one2many | Task Activities |  | project.task |
| `type_ids` | many2many | Tasks Stages |  | project.task.type |
| `task_ids` | one2many | Tasks |  | project.task |
| `color` | integer | Color Index |  | — |
| `user_id` | many2one | Project Manager |  | res.users |
| `alias_id` | many2one | Alias Id |  | — |
| `privacy_visibility` | selection | Visibility | required | `followers` / `invited_users` / `employees` / `portal` |
| `date_start` | date | Start Date |  | — |
| `date` | date | Expiration Date |  | — |
| `allow_task_dependencies` | boolean | Allow Task Dependencies |  | — |
| `allow_milestones` | boolean | Allow Milestones |  | — |
| `allow_recurring_tasks` | boolean | Allow Recurring Tasks |  | — |
| `tag_ids` | many2many | Tags |  | project.tags |
| `collaborator_ids` | one2many | Collaborators |  | project.collaborator |
| `stage_id` | many2one | Stage |  | project.project.stage |
| `stage_id_color` | integer | Stage Color |  | — |
| `duration_tracking` | json | Duration Tracking |  | — |
| `update_ids` | one2many | Update Ids |  | project.update |
| `last_update_id` | many2one | Last Update |  | project.update |
| `last_update_status` | selection | Last Update Status | required | `on_track` / `at_risk` / `off_track` / `on_hold` / `to_define` / `done` |
| `milestone_ids` | one2many | Milestone Ids |  | project.milestone |
| `is_template` | boolean | Is Template |  | — |

### `project.task` — Task

**Required for create:** `name`, `state`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `active` | boolean | Active |  | — |
| `name` | string | Title | required | — |
| `description` | string | Description |  | — |
| `priority` | selection | Priority |  | `0` / `1` / `2` / `3` |
| `sequence` | integer | Sequence |  | — |
| `stage_id` | many2one | Stage |  | project.task.type |
| `stage_id_color` | integer | Stage Color |  | — |
| `tag_ids` | many2many | Tags |  | project.tags |
| `state` | selection | State | required | `01_in_progress` / `02_changes_requested` / `03_approved` / `04_waiting_normal` |
| `create_date` | datetime *(ro)* | Create Date |  | — |
| `write_date` | datetime *(ro)* | Write Date |  | — |
| `date_end` | datetime | Ending Date |  | — |
| `date_assign` | datetime *(ro)* | Assigning Date |  | — |
| `date_deadline` | datetime | Deadline |  | — |
| `date_last_stage_update` | datetime *(ro)* | Last Stage Update |  | — |
| `project_id` | many2one | Project |  | project.project |
| `display_in_project` | boolean | Display In Project |  | — |
| `allocated_hours` | float | Allocated Hours |  | — |
| `role_ids` | many2many | Project Roles |  | project.role |
| `user_ids` | many2many | Assignees |  | res.users |
| `personal_stage_type_ids` | many2many | Personal Stages |  | project.task.type |
| `partner_id` | many2one | Customer |  | res.partner |
| `partner_phone` | string | Contact Number |  | — |
| `email_from` | string | Email From |  | — |
| `email_cc` | string | Email Cc |  | — |
| `company_id` | many2one | Company |  | res.company |
| `color` | integer | Color Index |  | — |
| `rating_active` | boolean | Stage Rating Status |  | — |
| `displayed_image_id` | many2one | Cover Image |  | ir.attachment |
| `parent_id` | many2one | Parent Task |  | project.task |
| `child_ids` | one2many | Sub-tasks |  | project.task |
| `project_privacy_visibility` | selection | Project Visibility |  | — |
| `working_hours_open` | float | Working Hours to Assign |  | — |
| `working_hours_close` | float | Working Hours to Close |  | — |
| `working_days_open` | float | Working Days to Assign |  | — |
| `working_days_close` | float | Working Days to Close |  | — |
| `website_message_ids` | one2many | Website Message Ids |  | model |
| `allow_milestones` | boolean | Allow Milestones |  | — |
| `milestone_id` | many2one | Milestone Id |  | project.milestone |
| `allow_task_dependencies` | boolean | Allow Task Dependencies |  | — |
| `depend_on_ids` | many2many | Blocked By |  | project.task |
| `dependent_ids` | many2many | Block |  | project.task |
| `allow_recurring_tasks` | boolean | Allow Recurring Tasks |  | — |
| `recurring_task` | boolean | Recurrent |  | — |
| `recurrence_id` | many2one | Recurrence Id |  | project.task.recurrence |
| `display_name` | string | Display Name |  | — |
| `is_template` | boolean | Is Template |  | — |
| `has_project_template` | boolean | Has Project Template |  | — |
| `has_template_ancestor` | boolean | Has Template Ancestor |  | — |

### `project.task.type` — Stage

**Required for create:** `name`, `rating_status`, `rating_status_period`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `active` | boolean | Active |  | — |
| `name` | string | Name | required | — |
| `sequence` | integer | Sequence |  | — |
| `project_ids` | many2many | Projects |  | project.project |
| `mail_template_id` | many2one | Email Template |  | mail.template |
| `color` | integer | Color |  | — |
| `fold` | boolean | Folded |  | — |
| `rating_template_id` | many2one | Rating Email Template |  | mail.template |
| `auto_validation_state` | boolean | Auto Validation State |  | — |
| `rotting_threshold_days` | integer | Rotting Threshold Days |  | — |
| `user_id` | many2one | User Id |  | res.users |
| `rating_request_deadline` | datetime | Rating Request Deadline |  | — |
| `rating_active` | boolean | Rating Active |  | — |
| `rating_status` | selection | Customer Ratings Status | required | `stage` / `periodic` |
| `rating_status_period` | selection | Rating Frequency | required | `daily` / `weekly` / `bimonthly` / `monthly` / `quarterly` / `yearly` |

