# Employee — Field Reference

### `hr.employee` — Employee

**Required for create:** `version_ids`, `resource_id`, `company_id`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `current_version_id` | many2one | Current Version Id |  | hr.version |
| `current_date_version` | date | Current Date Version |  | — |
| `version_ids` | one2many | Employee Versions | required | hr.version |
| `name` | string | Employee Name |  | — |
| `resource_id` | many2one | Resource Id | required | resource.resource |
| `user_id` | many2one | User Id |  | res.users |
| `user_partner_id` | many2one | User |  | user_id.partner_id |
| `share` | boolean | Share |  | — |
| `phone` | string | Phone |  | — |
| `im_status` | string | Im Status |  | — |
| `email` | string | Email |  | — |
| `active` | boolean | Active |  | — |
| `company_id` | many2one | Company Id | required | res.company |
| `company_country_id` | many2one *(ro)* | Company Country Id |  | res.country |
| `company_country_code` | string *(ro)* | Company Country Code |  | — |
| `work_phone` | string | Work Phone |  | — |
| `mobile_phone` | string | Mobile Phone |  | — |
| `work_email` | string | Work Email |  | — |
| `work_contact_id` | many2one | Work Contact Id |  | res.partner |
| `legal_name` | string | Legal Name |  | — |
| `is_user_active` | boolean | User |  | — |
| `private_phone` | string | Private Phone |  | — |
| `private_email` | string | Private Email |  | — |
| `lang` | selection | Lang |  | — |
| `place_of_birth` | string | Place Of Birth |  | — |
| `country_of_birth` | many2one | Country of Birth |  | res.country |
| `birthday` | date | Birthday |  | — |
| `birthday_public_display` | boolean | Birthday Public Display |  | — |
| `bank_account_ids` | many2many | Bank Accounts |  | res.partner.bank |
| `salary_distribution` | json | Salary Distribution |  | — |
| `permit_no` | string | Permit No |  | — |
| `visa_no` | string | Visa No |  | — |
| `visa_expire` | date | Visa Expire |  | — |
| `work_permit_expiration_date` | date | Work Permit Expiration Date |  | — |
| `has_work_permit` | binary | Work Permit |  | — |
| `work_permit_scheduled_activity` | boolean | Work Permit Scheduled Activity |  | — |
| `certificate` | selection | Certificate Level |  | — |
| `study_field` | string | Study Field |  | — |
| `study_school` | string | Study School |  | — |
| `emergency_contact` | string | Emergency Contact |  | — |
| `emergency_phone` | string | Emergency Phone |  | — |
| `contract_date_start` | date | Contract Date Start |  | — |
| `contract_date_end` | date | Contract Date End |  | — |
| `trial_date_end` | date | Trial Date End |  | — |
| `contract_wage` | float | Contract Wage |  | — |
| `date_start` | date | Date Start |  | — |
| `date_end` | date | Date End |  | — |
| `is_current` | boolean | Is Current |  | — |
| `is_past` | boolean | Is Past |  | — |
| `is_future` | boolean | Is Future |  | — |
| `is_in_contract` | boolean | Is In Contract |  | — |
| `structure_type_id` | many2one | Structure Type Id |  | version_id.structure_type_id |
| `contract_type_id` | many2one | Contract Type Id |  | version_id.contract_type_id |
| `parent_id` | many2one | Parent Id |  | hr.employee |
| `child_ids` | one2many | Direct subordinates |  | hr.employee |
| `coach_id` | many2one | Coach Id |  | hr.employee |
| `category_ids` | many2many | Tags |  | hr.employee.category |
| `tz` | selection | Tz |  | — |
| `color` | integer | Color |  | — |
| `barcode` | string | Badge ID |  | — |
| `pin` | string | PIN |  | — |
| `message_main_attachment_id` | many2one | Message Main Attachment Id |  | hr.group_hr_user |
| `id_card` | binary | ID Card Copy |  | — |
| `driving_license` | binary | Driving License |  | — |
| `private_car_plate` | string | Private Car Plate |  | — |
| `currency_id` | many2one *(ro)* | Currency Id |  | res.currency |
| `activity_ids` | one2many | Activity Ids |  | hr.group_hr_user |
| `activity_state` | selection | Activity State |  | — |
| `activity_user_id` | many2one | Activity User Id |  | hr.group_hr_user |
| `activity_type_id` | many2one | Activity Type Id |  | hr.group_hr_user |
| `activity_type_icon` | string | Activity Type Icon |  | — |
| `activity_date_deadline` | date | Activity Date Deadline |  | — |
| `my_activity_date_deadline` | date | My Activity Date Deadline |  | — |
| `activity_summary` | string | Activity Summary |  | — |
| `activity_exception_decoration` | selection | Activity Exception Decoration |  | — |
| `activity_exception_icon` | string | Activity Exception Icon |  | — |
| `message_is_follower` | boolean | Message Is Follower |  | — |
| `message_follower_ids` | one2many | Message Follower Ids |  | hr.group_hr_user |
| `message_partner_ids` | many2many | Message Partner Ids |  | hr.group_hr_user |
| `message_ids` | one2many | Message Ids |  | hr.group_hr_user |
| `has_message` | boolean | Has Message |  | — |
| `message_needaction` | boolean | Message Needaction |  | — |
| `message_needaction_counter` | integer | Message Needaction Counter |  | — |
| `message_has_error` | boolean | Message Has Error |  | — |
| `message_has_error_counter` | integer | Message Has Error Counter |  | — |
| `message_attachment_count` | integer | Message Attachment Count |  | — |

### `hr.department` — Department

**Required for create:** `name`

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `name` | string | Name | required | — |
| `active` | boolean | Active |  | — |
| `company_id` | many2one | Company |  | res.company |
| `parent_id` | many2one | Parent Department |  | hr.department |
| `child_ids` | one2many | Child Departments |  | hr.department |
| `manager_id` | many2one | Manager |  | hr.employee |
| `member_ids` | one2many *(ro)* | Members |  | hr.employee |
| `jobs_ids` | one2many | Jobs |  | hr.job |
| `plan_ids` | one2many | Plan Ids |  | mail.activity.plan |
| `note` | string | Note |  | — |
| `color` | integer | Color |  | — |
| `parent_path` | string | Parent Path |  | — |
| `master_department_id` | many2one | Master Department Id |  | hr.department |

### `hr.job` — Job Position

**Required for create:** —

| Field | Type | Label | Required | Comodel / Options |
|---|---|---|---|---|
| `expected_employees` | integer | Expected Employees |  | — |
| `no_of_employee` | integer | No Of Employee |  | — |
| `requirements` | string | Requirements |  | — |
| `user_id` | many2one | User Id |  | — |
| `address_id` | many2one | Address Id |  | res.partner |
| `application_ids` | one2many | Application Ids |  | hr.applicant |
| `manager_id` | many2one *(ro)* | Department Manager |  | hr.employee |
| `alias_id` | many2one | Alias Id |  | hr_recruitment.group_hr_recruitment_interviewer |
| `color` | integer | Color |  | — |
| `favorite_user_ids` | many2many | Favorite User Ids |  | res.users |
| `interviewer_ids` | many2many | Interviewers |  | res.users |
| `extended_interviewer_ids` | many2many | Extended Interviewer Ids |  | res.users |
| `industry_id` | many2one | Industry Id |  | res.partner.industry |
| `expected_degree` | many2one | Expected Degree |  | hr.recruitment.degree |
| `no_of_hired_employee` | integer | Hired |  | — |
| `job_source_ids` | one2many | Job Source Ids |  | hr.recruitment.source |

