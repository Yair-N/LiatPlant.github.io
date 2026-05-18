# App Manifest

## 1. Purpose
- What problem does this solve?
- Who is the primary user?
- What does success look like for them?

---

## 2. Users & Roles
| Role | Description | Permissions |
|------|-------------|-------------|
|      |             |             |

- Multi-tenant? (org/workspace/account model)
- Invitation flow?
- Role hierarchy?

---

## 3. Core Entities
> The nouns of the system.

### Organization
- Fields: name, plan, created_at
- Relationships: has many Users, has many Plants
- Constraints: at least one owner-role user must exist
- Owned by: global

### User
- Fields: email, name, role, avatar
- Relationships: belongs to Organization, creates Tasks, creates TaskRuns
- Constraints: role must be one of [owner, manager, viewer]
- Owned by: org

### Plant
- Fields: name, device_id, location, species, photo
- Relationships: belongs to Organization, has many SensorReadings, has many CareTasks
- Constraints: device_id unique per org
- Owned by: org

### Device
- Fields: serial_id, firmware_version, last_seen_at, status
- Relationships: belongs to Plant (1:1)
- Constraints: one device per plant, status in [online, offline, error]
- Owned by: org

### SensorReading
- Fields: sensor_type (temp/light/soil), value, recorded_at
- Relationships: belongs to Plant
- Constraints: sensor_type must be one of [0=temp, 1=light, 2=soil]
- Owned by: org (via plant)

### CareTask
- Fields: type (water/fertilize/prune/inspect), notes, is_active
- Relationships: belongs to Plant, belongs to User (created_by), has one Schedule, has many TaskRuns
- Constraints: type must be one of [water, fertilize, prune, inspect]
- Owned by: org (via plant)

### Schedule
- Fields: type (cron/interval/threshold), cron_expr, interval_sec, trigger_sensor, trigger_op, trigger_value, timezone, next_run_at, is_active
- Relationships: belongs to CareTask (1:1)
- Constraints: fields required depend on type —
  cron requires cron_expr,
  threshold requires trigger_sensor + trigger_op + trigger_value
- Owned by: org (via task)

### TaskRun
- Fields: status (pending/done/skipped), triggered_by (manual/cron/threshold), completed_at, notes
- Relationships: belongs to CareTask, belongs to User (completed_by)
- Constraints: completed_at required if status is done or skipped
- Owned by: org (via task)

### Notification
- Fields: message, channel (in-app/email), read_at, sent_at
- Relationships: belongs to User, triggered by TaskRun or SensorReading
- Constraints: read_at null means unread
- Owned by: user

---

## 4. Features
> High-level capabilities, grouped by domain.

### [Feature Group]
- [ ] Feature A
- [ ] Feature B

---

## 5. Workflows
> The verbs — what users actually do, step by step.

### [Workflow Name]
- Trigger: (user action / system event / schedule)
- Actor: (which role)
- Steps:
  1.
  2.
  3.
- Outcome:
- Failure cases:

---

## 6. Business Rules & Logic
> Constraints, validations, and decisions the system enforces.

- BR-01:
- BR-02:
- BR-03:

---

## 7. Automation & Triggers
> Things that happen without direct user action.

| Trigger | Condition | Action | Actor |
|---------|-----------|--------|-------|
| Schedule | cron / interval | | system |
| Threshold | sensor value crosses X | | system |
| Event | entity created/updated | | system |

---

## 8. Notifications & Alerts
| Event | Channel (email/push/in-app) | Recipient | Conditions |
|-------|-----------------------------|-----------|------------|
|       |                             |           |            |

---

## 9. Integrations & External Services
| Service | Purpose | Direction (in/out/both) |
|---------|---------|------------------------|
|         |         |                        |

---

## 10. Access Control Matrix
| Action | Role A | Role B | Role C |
|--------|--------|--------|--------|
|        |        |        |        |

---

## 11. Edge Cases & Known Complexity
- What happens when X and Y conflict?
- What's the behavior at plan/usage limits?
- Offline / device disconnected behavior?

---

## 12. Non-Functional Requirements
- Scale: expected users / data volume
- Latency: any real-time requirements?
- Retention: how long is data kept?
- Compliance: GDPR, HIPAA, SOC2?

---

## 13. Open Questions
- [ ] Decision needed:
- [ ] Unclear requirement:
- [ ] Dependency on external:
