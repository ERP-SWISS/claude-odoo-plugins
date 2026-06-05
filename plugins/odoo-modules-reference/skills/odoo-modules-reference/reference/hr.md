# HR & Payroll Modules


---

## hr


| Model | Description |
|---|---|
| `hr.employee` | Employees |
| `hr.employee.public` | Public employee profile (limited fields) |
| `hr.employee.category` | Employee tags |
| `hr.department` | Departments |
| `hr.job` | Job positions |
| `hr.work.location` | Work locations (home, office, etc.) |
| `hr.contract.type` | Contract types |
| `hr.departure.reason` | Departure/offboarding reasons |
| `hr.payroll.structure.type` | Payroll structure types |
| `hr.version` | HR module version tracking |

---

## hr_skills


| Model | Description |
|---|---|
| `hr.skill.type` | Skill types (Languages, Technical, etc.) |
| `hr.skill` | Skills |
| `hr.skill.level` | Skill levels (Beginner, Expert, etc.) |
| `hr.resume.line` | Resume lines (experience, education) |
| `hr.resume.line.type` | Resume line types |
| `hr.employee.skill` | Employee skill assignments |
| `hr.job.skill` | Skills required for a job position |
| `hr.individual.skill.mixin` | Mixin: skill assignment |

---

## hr_holidays


| Model | Description |
|---|---|
| `hr.leave.type` | Leave types (Annual Leave, Sick Leave, etc.) |
| `hr.leave` | Leave requests |
| `hr.leave.allocation` | Leave allocations |
| `hr.leave.accrual.plan` | Accrual plans |
| `hr.leave.accrual.level` | Accrual levels |
| `hr.leave.mandatory.day` | Public holidays / mandatory days |

---

## hr_attendance


| Model | Description |
|---|---|
| `hr.attendance` | Attendance check-in/check-out records |
| `hr.attendance.overtime.ruleset` | Overtime rule sets |
| `hr.attendance.overtime.rule` | Overtime rules |
| `hr.attendance.overtime.line` | Computed overtime lines |

---

## hr_expense


| Model | Description |
|---|---|
| `hr.expense` | Expense reports lines |
| `hr.expense.sheet` | Expense reports (grouped expenses) |

---

## hr_recruitment


| Model | Description |
|---|---|
| `hr.applicant` | Job applicants |
| `hr.applicant.category` | Applicant tags |
| `hr.applicant.refuse.reason` | Refusal reasons |
| `hr.recruitment.stage` | Recruitment stages |
| `hr.recruitment.degree` | Education degrees |
| `hr.recruitment.source` | Recruitment sources |
| `hr.job.platform` | Job board platforms |
| `hr.talent.pool` | Talent pool |

---

## hr_recruitment_skills


| Model | Description |
|---|---|
| `hr.applicant.skill` | Skills assessed on applicants |

---

## hr_work_entry


| Model | Description |
|---|---|
| `hr.work.entry` | Work entries (time worked per type) |
| `hr.work.entry.type` | Work entry types (Attendance, OT, Leave, etc.) |
| `hr.user.work.entry.employee` | User-employee link for work entries |

---

## hr_homeworking


| Model | Description |
|---|---|
| `hr.employee.location` | Employee daily location schedule |

---

## hr_timesheet


Extends `account.analytic.line` for timesheets. Key extension:

| Model (extended) | Added fields |
|---|---|
| `account.analytic.line` | `employee_id`, `task_id`, `project_id` |

| Model | Description |
|---|---|
| `account.analytic.line.calendar.employee` | Timesheet calendar employee bridge |

---

## hr_fleet


Links employees to fleet vehicles. Extends `fleet.vehicle`. No new models.

---

## hr_maintenance


Links employees to maintenance equipment. Extends `maintenance.equipment`. No new models.

---

## hr_gamification


Extends gamification for HR. No new models.
