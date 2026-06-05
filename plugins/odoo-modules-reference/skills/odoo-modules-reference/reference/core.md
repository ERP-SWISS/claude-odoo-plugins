# Core Modules


---

## base


### Partners & Users
| Model | Description |
|---|---|
| `res.partner` | Contacts (companies and individuals) |
| `res.partner.category` | Contact tags |
| `res.partner.bank` | Bank accounts |
| `res.partner.industry` | Industry classification |
| `res.users` | System users |
| `res.users.log` | User login logs |
| `res.users.identitycheck` | Identity check wizard |
| `res.users.settings` | User preferences |
| `res.users.apikeys` | API keys |
| `res.users.deletion` | User deletion requests |
| `res.groups` | Security groups |
| `res.groups.privilege` | Group privileges |
| `res.role` | Roles (mail) |
| `res.device` | Trusted devices |
| `res.device.log` | Device login log |

### Company & Config
| Model | Description |
|---|---|
| `res.company` | Companies (multi-company) |
| `res.config` | Configuration settings |
| `res.currency` | Currencies |
| `res.currency.rate` | Currency exchange rates |
| `res.lang` | Languages |
| `res.country` | Countries |
| `res.country.state` | Country states/regions |
| `res.country.group` | Country groups |
| `res.bank` | Banks |
| `ir.config_parameter` | System parameters (key/value store) |

### ORM / Models / Fields
| Model | Description |
|---|---|
| `ir.model` | Registered models |
| `ir.model.fields` | Model fields |
| `ir.model.fields.selection` | Selection field options |
| `ir.model.inherit` | Model inheritance tree |
| `ir.model.constraint` | Model DB constraints |
| `ir.model.relation` | Many2many relation tables |
| `ir.model.access` | Access control list (ACL) |
| `ir.model.data` | External IDs (XML IDs) |
| `ir.rule` | Record rules (row-level security) |
| `ir.default` | Field default values |
| `ir.filters` | Saved search filters |
| `ir.exports` | Export templates |
| `ir.exports.line` | Export template fields |
| `ir.fields.converter` | Field value converter |

### Views & UI
| Model | Description |
|---|---|
| `ir.ui.view` | XML view definitions |
| `ir.ui.view.custom` | Customized views (per user) |
| `ir.ui.menu` | Menu items |
| `ir.asset` | Static assets declaration |
| `report.layout` | Report layout templates |
| `report.paperformat` | Paper format definitions |
| `base.document.layout` | Company document layout |

### Actions
| Model | Description |
|---|---|
| `ir.actions.actions` | Base action |
| `ir.actions.act_window` | Window action (open a view) |
| `ir.actions.act_window.view` | Window action view mapping |
| `ir.actions.act_window_close` | Close dialog action |
| `ir.actions.act_url` | URL action |
| `ir.actions.server` | Server action (Python code, send email, etc.) |
| `ir.actions.server.history` | Server action execution history |
| `ir.actions.client` | Client-side action |
| `ir.actions.report` | Report action (QWeb/RML) |
| `ir.actions.todo` | Configuration wizard steps |
| `ir.embedded.actions` | Embedded actions |

### Sequences & Cron
| Model | Description |
|---|---|
| `ir.sequence` | Sequences (auto-numbering) |
| `ir.sequence.date_range` | Date-range sequence |
| `ir.cron` | Scheduled actions (cron jobs) |
| `ir.cron.trigger` | Cron trigger records |
| `ir.cron.progress` | Cron progress tracking |
| `ir.autovacuum` | Vacuum / garbage collection hook |

### Attachments & Logging
| Model | Description |
|---|---|
| `ir.attachment` | File attachments |
| `ir.logging` | Server log entries |
| `ir.mail_server` | Outgoing mail servers |
| `ir.profile` | Performance profiling sessions |
| `ir.binary` | Binary data helper |
| `ir.http` | HTTP routing |

### QWeb
| Model | Description |
|---|---|
| `ir.qweb` | QWeb rendering engine |
| `ir.qweb.field` | QWeb field renderer |
| `ir.qweb.field.integer` | Integer field renderer |
| `ir.qweb.field.float` | Float field renderer |
| `ir.qweb.field.date` | Date field renderer |
| `ir.qweb.field.datetime` | Datetime field renderer |
| `ir.qweb.field.html` | HTML field renderer |
| `ir.qweb.field.image` | Image field renderer |
| `ir.qweb.field.many2one` | Many2one field renderer |
| `ir.qweb.field.monetary` | Monetary field renderer |
| `ir.qweb.field.selection` | Selection field renderer |

### Modules
| Model | Description |
|---|---|
| `ir.module.module` | Installed modules |
| `ir.module.category` | Module categories |
| `ir.module.module.dependency` | Module dependencies |
| `ir.module.module.exclusion` | Module exclusions |

### Mixins (abstract)
| Model | Description |
|---|---|
| `base` | Root abstract model |
| `avatar.mixin` | Avatar image support |
| `image.mixin` | Resized image fields |
| `decimal.precision` | Decimal precision configuration |
| `format.address.mixin` | Address formatting |
| `format.vat.label.mixin` | VAT label formatting |
| `properties.base.definition` | Properties (custom fields) |
| `sequence.mixin` | Auto-sequence on name field |

---

## mail


### Messaging
| Model | Description |
|---|---|
| `mail.message` | All messages (chatter, email, etc.) |
| `mail.mail` | Outgoing emails |
| `mail.notification` | Message delivery notifications |
| `mail.followers` | Record followers |
| `mail.message.subtype` | Message subtypes (note, email, etc.) |
| `mail.message.reaction` | Emoji reactions on messages |
| `mail.message.translation` | Message translations |
| `mail.scheduled.message` | Scheduled messages |
| `mail.message.schedule` | Schedule wrapper |
| `mail.tracking.value` | Field change tracking |
| `mail.tracking.duration.mixin` | Track time in stage |
| `mail.link.preview` | URL link previews |
| `mail.message.link.preview` | Link preview per message |
| `mail.canned.response` | Canned/quick responses |

### Aliases
| Model | Description |
|---|---|
| `mail.alias` | Email aliases |
| `mail.alias.domain` | Alias domains |
| `mail.alias.mixin` | Mixin: gives a model an email alias |
| `mail.alias.mixin.optional` | Optional alias mixin |

### Discuss / Channels
| Model | Description |
|---|---|
| `discuss.channel` | Channels and DMs |
| `discuss.channel.member` | Channel members |
| `discuss.channel.rtc.session` | RTC (video/audio) sessions |
| `discuss.call.history` | Call history |
| `discuss.gif.favorite` | Favorited GIFs |
| `discuss.voice.metadata` | Voice message metadata |
| `mail.guest` | Guest (non-logged-in) users |

### Templates & Activities
| Model | Description |
|---|---|
| `mail.template` | Email templates |
| `mail.activity` | Activities (todo, calls, meetings) |
| `mail.activity.mixin` | Mixin: adds activities to any model |
| `mail.activity.type` | Activity types |
| `mail.activity.plan` | Activity plans |
| `mail.activity.plan.template` | Activity plan templates |

### Mixins (abstract)
| Model | Description |
|---|---|
| `mail.thread` | Chatter + messaging on any model |
| `mail.thread.blacklist` | Blacklist-aware thread |
| `mail.thread.phone` | Phone-aware thread |
| `mail.thread.cc` | CC support for threads |
| `mail.thread.main.attachment` | Track main attachment |
| `mail.render.mixin` | Jinja/QWeb rendering |
| `mail.composer.mixin` | Message composer helpers |

### Push & Presence
| Model | Description |
|---|---|
| `mail.push` | Push notification |
| `mail.push.device` | Push notification device |
| `mail.presence` | Online presence status |

### Other
| Model | Description |
|---|---|
| `mail.blacklist` | Email blacklist |
| `mail.gateway.allowed` | Allowed email gateway domains |
| `mail.ice.server` | WebRTC ICE servers |
| `fetchmail.server` | Incoming mail servers |
| `res.role` | Roles |

---

## bus


| Model | Description |
|---|---|
| `bus.bus` | Message bus (long polling / websocket) |
| `bus.listener.mixin` | Mixin: subscribe to bus events |
| `ir.websocket` | WebSocket connection handling |

---

## resource


| Model | Description |
|---|---|
| `resource.resource` | Resources (employees, machines, etc.) |
| `resource.calendar` | Working schedules |
| `resource.calendar.attendance` | Working schedule lines |
| `resource.calendar.leaves` | Time off / leaves on schedule |
| `resource.mixin` | Mixin: links a record to a resource |

---

## uom


| Model | Description |
|---|---|
| `uom.uom` | Units of measure |
| `product.uom` | Alias — same as uom.uom |

---

## utm


| Model | Description |
|---|---|
| `utm.campaign` | UTM campaigns |
| `utm.medium` | UTM mediums |
| `utm.source` | UTM sources |
| `utm.tag` | UTM tags |
| `utm.stage` | UTM stages |
| `utm.mixin` | Mixin: adds UTM fields to any model |
| `utm.source.mixin` | Mixin: adds UTM source |

---

## analytic


| Model | Description |
|---|---|
| `account.analytic.account` | Analytic accounts |
| `account.analytic.plan` | Analytic plans |
| `account.analytic.applicability` | Plan applicability rules |
| `account.analytic.distribution.model` | Default distribution models |
| `account.analytic.line` | Analytic journal lines |
| `analytic.mixin` | Mixin: adds analytic distribution to any model |
| `analytic.plan.fields.mixin` | Mixin: adds plan fields |

---

## web


| Model | Description |
|---|---|
| `base.document.layout` | Company document layout wizard |
| `res.users.settings.embedded.action` | Embedded action user settings |

---

## base_automation


| Model | Description |
|---|---|
| `base.automation` | Automated actions (triggers on record events) |
