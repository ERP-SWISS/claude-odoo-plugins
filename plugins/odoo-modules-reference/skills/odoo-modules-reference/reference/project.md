# Project, Survey & Event Modules


---

## project


| Model | Description |
|---|---|
| `project.project` | Projects |
| `project.project.stage` | Project stages |
| `project.task` | Tasks |
| `project.task.type` | Task stages (Kanban columns) |
| `project.task.stage.personal` | Personal task stage (per user) |
| `project.task.recurrence` | Recurring task settings |
| `project.milestone` | Project milestones |
| `project.tags` | Project tags |
| `project.role` | Project roles |
| `project.collaborator` | Project collaborators (portal users) |
| `project.update` | Project status updates |

---

## project_account


Links projects to analytic accounts. Extends `project.project`. No new models.

---

## project_purchase


Links purchase orders to projects. No new models.

---

## project_mrp


Links manufacturing orders to projects. No new models.

---

## survey


| Model | Description |
|---|---|
| `survey.survey` | Surveys / assessments |
| `survey.question` | Survey questions |
| `survey.question.answer` | Answer options for questions |
| `survey.user_input` | Survey sessions (one per respondent) |
| `survey.user_input.line` | Individual answer lines |

---

## event


| Model | Description |
|---|---|
| `event.event` | Events |
| `event.type` | Event categories/types |
| `event.stage` | Event stages |
| `event.tag.category` | Tag categories |
| `event.tag` | Event tags |
| `event.slot` | Event time slots |
| `event.event.ticket` | Ticket types per event |
| `event.type.ticket` | Default ticket types per event type |
| `event.registration` | Attendee registrations |
| `event.registration.answer` | Registration form answers |
| `event.question` | Registration questions |
| `event.question.answer` | Question answer options |
| `event.mail` | Automated emails for events |
| `event.mail.slot` | Slot-specific emails |
| `event.mail.registration` | Registration confirmation emails |
| `event.type.mail` | Default emails per event type |

---

## event_booth


| Model | Description |
|---|---|
| `event.booth.category` | Booth categories |
| `event.booth` | Booths at events |
| `event.type.booth` | Default booth types per event type |

---

## event_booth_sale


| Model | Description |
|---|---|
| `event.booth.registration` | Booth reservations with payment |

---

## event_crm


| Model | Description |
|---|---|
| `event.lead.request` | Lead generation rules per event tag |

---

## website_event


| Model | Description |
|---|---|
| `website.event.menu` | Website menus per event |

Extended: `event.event`, `event.tag`, `event.tag.category`

---

## website_event_track


| Model | Description |
|---|---|
| `event.track` | Event tracks (sessions/talks) |
| `event.track.stage` | Track stages |
| `event.track.tag` | Track tags |
| `event.track.tag.category` | Track tag categories |
| `event.track.location` | Track locations |
| `event.track.visitor` | Track visit records |

---

## website_event_exhibitor


| Model | Description |
|---|---|
| `event.sponsor` | Event sponsors / exhibitors |
| `event.sponsor.type` | Sponsor types |

---

## website_event_track_quiz


| Model | Description |
|---|---|
| `event.quiz` | Quiz attached to a track |
| `event.quiz.question` | Quiz questions |
| `event.quiz.answer` | Quiz answers |
