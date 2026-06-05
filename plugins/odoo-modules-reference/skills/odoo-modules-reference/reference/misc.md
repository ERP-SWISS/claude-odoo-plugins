# Miscellaneous Modules


---

## calendar


| Model | Description |
|---|---|
| `calendar.event` | Calendar events and meetings |
| `calendar.event.type` | Meeting types (e.g. Call, Visit) |
| `calendar.attendee` | Event attendees |
| `calendar.alarm` | Reminders/alarms |
| `calendar.alarm_manager` | Alarm processing |
| `calendar.recurrence` | Recurring event rules |
| `calendar.filters` | Calendar display filters |

---

## fleet


| Model | Description |
|---|---|
| `fleet.vehicle` | Vehicles |
| `fleet.vehicle.model` | Vehicle models |
| `fleet.vehicle.model.brand` | Vehicle brands |
| `fleet.vehicle.model.category` | Vehicle categories |
| `fleet.vehicle.state` | Vehicle states (Active, Sold, etc.) |
| `fleet.vehicle.tag` | Vehicle tags |
| `fleet.vehicle.odometer` | Odometer readings |
| `fleet.vehicle.log.contract` | Vehicle contracts (insurance, leasing) |
| `fleet.vehicle.log.services` | Service logs |
| `fleet.vehicle.assignation.log` | Driver assignment history |
| `fleet.service.type` | Service types |

---

## maintenance


| Model | Description |
|---|---|
| `maintenance.equipment` | Equipment (machines, tools) |
| `maintenance.equipment.category` | Equipment categories |
| `maintenance.request` | Maintenance requests |
| `maintenance.team` | Maintenance teams |
| `maintenance.stage` | Maintenance request stages |
| `maintenance.mixin` | Mixin: adds maintenance requests to any model |

---

## lunch


| Model | Description |
|---|---|
| `lunch.supplier` | Lunch suppliers |
| `lunch.product` | Lunch products |
| `lunch.product.category` | Product categories |
| `lunch.order` | Lunch orders |
| `lunch.cashmove` | Cash transactions (wallet) |
| `lunch.location` | Lunch delivery locations |
| `lunch.alert` | Lunch alerts/announcements |
| `lunch.topping` | Product toppings/extras |

---

## gamification


| Model | Description |
|---|---|
| `gamification.challenge` | Challenges |
| `gamification.challenge.line` | Challenge goals |
| `gamification.goal` | User goal progress |
| `gamification.goal.definition` | Goal definitions |
| `gamification.badge` | Badges |
| `gamification.badge.user` | Badge awards to users |
| `gamification.karma.rank` | Karma ranks |
| `gamification.karma.tracking` | Karma history |

---

## sms


| Model | Description |
|---|---|
| `sms.sms` | Individual SMS messages |
| `sms.template` | SMS templates |
| `sms.tracker` | SMS delivery tracking |

---

## im_livechat


| Model | Description |
|---|---|
| `im_livechat.channel` | Live chat channels (widgets) |
| `im_livechat.channel.rule` | Visibility rules per URL/country |
| `im_livechat.channel.member.history` | Chat history |
| `im_livechat.conversation.tag` | Conversation tags |
| `im_livechat.expertise` | Operator expertise areas |
| `chatbot.script` | Chatbot scripts |
| `chatbot.script.step` | Chatbot steps |
| `chatbot.script.answer` | Chatbot answer options |
| `chatbot.message` | Messages sent by chatbot |

Extended: `discuss.channel` — adds live chat fields.

---

## mail_group


| Model | Description |
|---|---|
| `mail.group` | Mailing groups (forum-style email lists) |
| `mail.group.member` | Group members |
| `mail.group.message` | Group messages |
| `mail.group.moderation` | Moderation rules |

---

## mail_bot


| Model | Description |
|---|---|
| `mail.bot` | OdooBot virtual user |

---

## onboarding


| Model | Description |
|---|---|
| `onboarding.onboarding` | Onboarding banners |
| `onboarding.onboarding.step` | Onboarding steps |
| `onboarding.progress` | Company progress on onboarding |
| `onboarding.progress.step` | Step completion per company |

---

## digest


| Model | Description |
|---|---|
| `digest.digest` | Periodic KPI digests (email reports) |
| `digest.tip` | Tips shown in digest emails |

---

## spreadsheet_dashboard


| Model | Description |
|---|---|
| `spreadsheet.dashboard` | Dashboard spreadsheets |
| `spreadsheet.dashboard.group` | Dashboard groups |
| `spreadsheet.dashboard.share` | Shared dashboard links |

---

## barcodes


| Model | Description |
|---|---|
| `barcode.nomenclature` | Barcode nomenclatures |
| `barcode.rule` | Barcode rules |
| `barcodes.barcode_events_mixin` | Mixin: barcode scan events |

---

## iap


| Model | Description |
|---|---|
| `iap.account` | IAP (In-App Purchase) service accounts |
| `iap.service` | IAP service definitions |
| `iap.enrich.api` | Company enrichment API |

---

## payment providers

| Module | New model | Description |
|---|---|---|
| `payment_stripe` | — | Extends `payment.provider` for Stripe |
| `payment_paypal` | — | Extends `payment.provider` for PayPal |
| `payment_adyen` | — | Extends `payment.provider` for Adyen |
| `payment_mollie` | — | Extends `payment.provider` for Mollie |
| `payment_razorpay` | — | Extends `payment.provider` for Razorpay |
| `payment_authorize` | — | Extends `payment.provider` for Authorize.net |
| `payment_custom` | — | Generic manual payment provider |
| `payment_demo` | — | Demo/test payment provider |

---

## snailmail


| Model | Description |
|---|---|
| `snailmail.letter` | Physical mail letters (sent via IAP) |

---

## phone_validation


| Model | Description |
|---|---|
| `phone.blacklist` | Phone number blacklist |
| `mail.thread.phone` | Mixin: phone field on mail.thread |

---

## privacy_lookup


| Model | Description |
|---|---|
| `privacy.log` | Personal data lookup/export logs |

---

## data_recycle


| Model | Description |
|---|---|
| `data_recycle.model` | Recycle rules per model |
| `data_recycle.record` | Records flagged for recycling |

---

## base_automation


| Model | Description |
|---|---|
| `base.automation` | Automated actions (triggers: create, write, time, webhook) |

---

## auth_totp


| Model | Description |
|---|---|
| `auth_totp.device` | Trusted 2FA devices |
| `auth.totp.rate.limit.log` | Rate limiting log for OTP attempts |

---

## certificate


| Model | Description |
|---|---|
| `certificate.certificate` | SSL/TLS certificates |
| `certificate.key` | Certificate private keys |
