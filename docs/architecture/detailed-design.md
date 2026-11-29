# Low-level design

[MediMantra](../../README.md) · [Documentation](../README.md) · Architecture

## 1. Module map and request path

| Module | Responsibilities |
| --- | --- |
| identity | Identity-provider claims, session binding, step-up, role mapping, and session revocation |
| schedules | Prescription drafts, reviewed schedule versions, dose occurrences, history, and reminders |
| memory | Notes, date resolution, deletion, and observable sharing |
| voice | Audio validation, transcription, routing, decision schema, proposals, localized response, and speech |
| retrieval | Versioned guides, vector ranking, AGE traversal, citation validation, and fallbacks |
| access | Invitations, grants, clinician audiences, and disclosure audit |
| visits | Slot views, bookings, patient-approved packets, and provider state |
| help | Contact setup, cancellation window, dispatch policy, and provider receipts |
| workers | Leased jobs, reminders, ingestion, delivery, reconciliation, and maintenance |

Run each care operation in an explicit transaction with the actor context assigned by Python. With pooled connections, use transaction-local context and verify it resets after release. Policies deny by default. The API role has no ownership of protected tables or policy bypass. Test direct SQL access using the actual runtime role. Apply authorization before any data goes to an AI provider.

## 2. Backend class diagram

The backend is functional Python (FastAPI routers, plain functions over a psycopg cursor). The diagram groups each module's public surface as a class so the dependencies are visible.

```mermaid
classDiagram
    direction LR

    class Actor {
        +UUID account_id
        +str kind
        +str email
        +str display_name
    }
    class RequestKey {
        +existing: dict|None
        +store(result) dict
    }
    class common {
        +own_profile(cur, actor) dict
        +readable_profile(cur, actor, patient_id) (dict, bool)
        +scopes_for(cur, actor, patient_id) set
    }

    class VitalsRoutes {
        +GET /v2/vitals(patient_id?, kind?, from?, to?)
        +POST /v2/vitals(VitalIn) idempotent
        +DELETE /v2/vitals/:id(expected_revision)
    }
    class VitalsStore {
        +insert_reading(cur, patient, Reading, source, note_id?) dict
        +list_readings(cur, patient_id, kind?, frm, to) list
        +latest_by_kind(cur, patient_id) dict
        +targets(cur, patient_id) dict
        +sync_note_readings(cur, patient, note) list
        +drop_note_readings(cur, note_id)
    }
    class VitalsParser {
        +parse_readings(text) list~Reading~
        -BP_RX, SUGAR_RX, PULSE_RX, WEIGHT_RX
        -plausible(Reading) bool
    }
    class Reading {
        +kind: bp|sugar|pulse|weight
        +value: float
        +value2: float|None
        +context: fasting|after_food|random|None
        +unit: str
    }

    class HealthRoutes {
        +GET /v2/health/summary(patient_id?, days=7)
    }
    class HealthSummary {
        +dose_days(cur, p, frm, to) list~DayCounts~
        +adherence(days) Adherence
        +notes_section(cur, p, frm) dict
        +vitals_section(cur, p, frm) dict
    }

    class NotesRoutes {
        +GET /v2/notes  (+shared_with, +vitals)
        +POST /v2/notes (+auto vitals)
        +PATCH /v2/notes/:id (+resync)
        +DELETE /v2/notes/:id (+drop vitals)
    }
    class VoiceService {
        +decide(text, locale, medicines)
        +resolve_dose(...)
        +propose_note(...)
        +propose_vital(...)
    }
    class VoiceRouter {
        +rule_decision(text, medicines) dict|None
        VITAL_RX
    }
    class VoiceRoutes {
        +POST /v2/voice/turns
        +POST /v2/voice/proposals/:id/confirm (+save_vital)
        +GET /v2/voice/turns/:id/speech (+voice_speed)
    }
    class VisitsRoutes {
        +build_preview(..., include_vitals)
        +POST /v2/visits/preview
        +POST /v2/visits
        +GET /v2/visits/:id/packet
        +GET /v2/clinician/visits (via mm.clinician_visits)
    }
    class IdentityRoutes {
        +GET /v2/me (+voice_speed, birth_year)
        +PATCH /v2/me/preferences (+voice_speed)
    }
    class Emulator {
        +POST /dev-idp/token
        +POST /dev-idp/phone/start
        +POST /dev-idp/phone/verify
    }
    class ModelProvider {
        <<interface>>
        +transcribe(audio, mime, locale, hint) str
        +decide(text, locale, medicines) dict
        +speak(text, locale, speed) Iterator~bytes~
    }

    VitalsRoutes --> VitalsStore
    VitalsRoutes --> RequestKey
    VitalsRoutes --> common
    VitalsStore --> VitalsParser
    VitalsParser --> Reading
    HealthRoutes --> HealthSummary
    HealthSummary --> VitalsStore
    HealthRoutes --> common
    NotesRoutes --> VitalsStore
    VoiceRoutes --> VoiceService
    VoiceService --> VoiceRouter
    VoiceService --> VitalsParser
    VoiceRoutes --> VitalsStore
    VoiceRoutes --> ModelProvider
    VisitsRoutes --> VitalsStore
    VisitsRoutes --> HealthSummary
    VitalsRoutes ..> Actor
    HealthRoutes ..> Actor
```

## 3. Frontend class diagram

```mermaid
classDiagram
    direction TB

    class RootLayout {
        <<server>>
        +getMe() Me
        +getDisplay() Display
        renders Header, Orbs, PillNav
    }
    class Header {
        <<server>>
        +role: Role
        +name: string
    }
    class PillNav {
        <<client>>
        +role: Role
        tabs: Home, Today, TapToSpeak, Health, Notes
    }
    class ui {
        <<module>>
        +Glass(props)
        +Chip(tone, icon, children)
        +btn.primary / secondary / help / quiet
        +PageTitle(title, subtitle)
        +StatTile(icon, value, label, hint)
        +Notice(kind)
        +LiveRegion(message)
    }
    class charts {
        <<module>>
        +AdherenceRing(pct)
        +StackedDays(days, legend, table)
        +Sparkline(points, band?)
        +BpChart(readings, band)
        +ReadingsTable(readings)
    }
    class api {
        <<module>>
        +api~T~(path, opts) Promise~T~
        +ApiError(status, code, retryable)
    }
    class apiServer {
        <<module>>
        +apiGet~T~(path)
        +apiGetOrNull~T~(path)
        +requireRole(roles)
    }
    class i18n {
        <<module>>
        +getDictionary(lang) Dictionary
        +errorText(t, code)
    }

    class HomePage { <<server>> }
    class HealthPage { <<server>> }
    class VitalsPage { <<server>> }
    class VitalsClient { <<client>> +add reading form, delete }
    class TodayClient { <<client>> }
    class VoiceClient { <<client>> +listening, confirm, vital proposal }
    class NotesClient { <<client>> +shared_with chips }
    class DoctorClient { <<client>> +vitals checkbox }
    class SettingsClient { <<client>> +voice speed, help contact }
    class SignInForm { <<client>> +phone → code, say number, demo roles }
    class PersonPage { <<server>> +health this week }
    class ClinicianVisitPage { <<server>> +patient dashboard }

    RootLayout --> Header
    RootLayout --> PillNav
    HomePage --> ui
    HomePage --> apiServer
    HealthPage --> charts
    HealthPage --> apiServer
    VitalsPage --> VitalsClient
    VitalsClient --> charts
    VitalsClient --> api
    TodayClient --> api
    VoiceClient --> api
    NotesClient --> api
    DoctorClient --> api
    SettingsClient --> api
    SignInForm --> api
    PersonPage --> charts
    ClinicianVisitPage --> charts
    ui --> i18n
```

The rule: pages are server components that fetch with the session cookie. Interactive parts are client islands that call `/v2/*` on the same origin.

## 4. Data model

Use UUID identifiers and timezone-aware timestamps. Each patient has an IANA time zone, initially Asia/Kolkata. Store recurrence rules in local time and materialized occurrence times in UTC. A schedule change closes the previous version and affects future occurrences. Retain historical occurrence labels so reviewing an old dose never shows a new medicine instruction.

| Entity | Keys and invariants |
| --- | --- |
| accounts, patient_profiles | External issuer and subject form a unique identity. The server resolves the effective role. Keep locale, time zone, and accessibility preferences on the profile. |
| invite_tokens, grants | Hash one-time invite tokens. Store expiration, intended recipient, patient, accepted account, scope, and revocation. Scope is checked on every read. Do not carry legacy code permissions into V2. |
| prescription_drafts, schedule_versions, schedule_items | Record who reviewed the draft and when. Store stable item IDs, start/end dates, recurrence, instructions, and provenance. Publication is atomic. |
| dose_occurrences, dose_events | Patient and dose ID identify the occurrence. A uniqueness key on schedule item and due time prevents double generation. Append dose events and track current state and revision. |
| health_notes | Patient, observation date, text, source, revision, sharing flags, and deletion state. No durable voice transcript by default. Use lexical and date search for V2 patient notes. |
| providers, visit_slots, appointments | A unique active reservation per slot. Keep provider reference separately from the internal status. Store changes and webhook events with unique provider IDs. |
| visit_packets, packet_items | Time-limited consultation audience, selected record IDs and revisions, consent receipt, and revocation. Capture the approved snapshot inside the transaction. Require a fresh preview after material changes. |
| help_contacts, help_attempts | Verified configuration for the connected pilot. Store recipient references, cooldown, dispatch state, and delivery state. Keep the canceled attempt from entering the dispatch queue. |
| voice_proposals, request_keys | Bind short-lived proposals and request keys to actor and patient. Store action, target revision, expiry, and consumed status. A repeated request key for a different payload gives a conflict. |
| guide_versions, guide_chunks, guide_edges | Canonical versions and edges in SQL, vector with model and dimension metadata, stable guide IDs projected to AGE. Search only the published version. |
| outbox, delivery_receipts, audit_events | Unique effect and provider-event keys, lease expiry, attempts, timestamps, and outcome. Audit links authorized actors and resource IDs without copying health text. |

Indexes cover patient and local date for occurrences, patient and observation date for notes, active grants by grantee and patient, available slots by provider and time, and eligible jobs by availability and lease expiry. Use foreign keys and uniqueness constraints as the final guard for concurrent changes.

### Core relationships

```mermaid
erDiagram
    ACCOUNT ||--o| PATIENT_PROFILE : has
    ACCOUNT ||--o{ GRANT : receives
    PATIENT_PROFILE ||--o{ GRANT : authorizes
    PATIENT_PROFILE ||--o{ SCHEDULE_VERSION : owns
    SCHEDULE_VERSION ||--|{ SCHEDULE_ITEM : contains
    SCHEDULE_ITEM ||--o{ DOSE_OCCURRENCE : generates
    DOSE_OCCURRENCE ||--o{ DOSE_EVENT : records
    PATIENT_PROFILE ||--o{ HEALTH_NOTE : owns
    PATIENT_PROFILE ||--o{ APPOINTMENT : requests
    VISIT_SLOT ||--o{ APPOINTMENT : tracks
    APPOINTMENT ||--o{ VISIT_PACKET : permits
    VISIT_PACKET ||--o{ PACKET_ITEM : includes
    PATIENT_PROFILE ||--o{ HELP_CONTACT : configures
    HELP_CONTACT ||--o{ HELP_ATTEMPT : receives
    GUIDE_VERSION ||--o{ GUIDE_CHUNK : publishes
    GUIDE_VERSION ||--o{ GUIDE_EDGE : publishes
```

A visit slot can have several historical requests. The database permits only one active reservation at a time.

### Vitals, note facts and appointment requests

Migration `004_vitals.sql` runs once and adds the tables and columns. `005_vitals_policies.sql` re-runs on every migrate, like `002_policies.sql`, because `002` drops and recreates every policy.

```mermaid
erDiagram
    PATIENT_PROFILE ||--o{ VITAL_READING : records
    PATIENT_PROFILE ||--o{ VITAL_TARGET : has
    HEALTH_NOTE |o--o{ VITAL_READING : "found in"
    PATIENT_PROFILE ||--o{ GRANT : authorizes
    VISIT_PACKET ||--o{ PACKET_ITEM : includes

    PATIENT_PROFILE {
        uuid id
        text voice_speed " slow | normal"
        int birth_year " nullable"
    }
    VITAL_READING {
        uuid id
        uuid patient_id
        text kind "bp | sugar | pulse | weight"
        numeric value "systolic, mg/dL, bpm, kg"
        numeric value2 "diastolic (bp only)"
        text context "fasting | after_food | random (sugar)"
        timestamptz measured_at
        date local_date
        text source "voice | typed | note"
        uuid note_id "nullable"
        uuid created_by
        int revision
        timestamptz deleted_at
    }
    VITAL_TARGET {
        uuid patient_id
        text kind
        numeric low
        numeric high
        numeric low2
        numeric high2
        text set_by "e.g. Dr. Meera Rao"
    }
    GRANT {
        text[] scopes " adds vitals"
    }
    PACKET_ITEM {
        text kind " adds vital"
    }
```

Constraints and indexes:

- `vital_readings`: check `kind`, `source`, and `context`, which is allowed only for sugar. `value2` is required exactly when `kind = 'bp'`, and the plausible-range checks are repeated in SQL as the final guard. Index `(patient_id, local_date desc) where deleted_at is null` and `(note_id) where note_id is not null`.
- `vital_targets`: primary key `(patient_id, kind)`.
- `voice_proposals.action` gains `save_vital`. `grants.scopes` and `invite_tokens.scopes` gain `vitals`. `packet_items.kind` gains `vital` (one row per shared reading).

RLS (`005_vitals_policies.sql`):

| Table | mm_api policy |
| --- | --- |
| `vital_readings` | owner: all (`mm.owns(patient_id)`). Family: select where `deleted_at is null and mm.has_scope(patient_id, 'vitals')` |
| `vital_targets` | owner: select. Family: select with `vitals` scope. Rows are seeded by the owner role (a clinician-set target is not yet implemented) |

`mm.clinician_visits()` is a `SECURITY DEFINER` function that returns, for the provider linked to `mm.actor()` only, upcoming `requested` and `confirmed` appointments: id, status, times, patient display name, age from `birth_year`, a count of shared records from the packet snapshot, and whether the packet is readable. It returns no health content.

## 5. API contract

Use a same-origin ingress and a versioned Python API. Return a stable error code, localized UI mapping, request ID, and retryability. Validate language, timezone, identifiers, MIME type, byte size, and text length. Use 404 or a uniform denial response where record existence would itself disclose information.

| Endpoint | Actor | Contract |
| --- | --- | --- |
| GET /v2/me, PATCH /v2/me/preferences | Authenticated | Role and first-run preferences, locale, text size, motion, and time zone |
| POST /v2/prescriptions/drafts | Patient or explicitly delegated editor | Bounded image upload returns a job ID. Use GET /v2/jobs/{id} for status and review data. |
| POST /v2/prescriptions/{id}/publish | Patient or explicitly delegated editor | Reviewed fields, draft revision, and idempotency key. Returns the new schedule version. |
| GET /v2/today, GET /v2/doses?from=&to= | Patient, scoped family | Today's schedule or bounded history. Return recorded, upcoming, overdue, or known skipped status. |
| POST /v2/voice/turns | Patient | Recording or text with locale and optional clarification reference. Returns transcript if available, intent category, display text, and short-lived proposal or speech reference. |
| GET /v2/voice/turns/{id}/speech | Same actor | Stream audio for a short-lived private response. A missing stream leaves the text usable. |
| POST /v2/voice/proposals/{id}/confirm | Same actor | Requires idempotency key. Checks the current revision and writes only the exact confirmed action. |
| POST /v2/doses/{id}/events | Patient | Confirm or undo by touch. Require expected revision and a request key. |
| GET/POST /v2/notes, PATCH/DELETE /v2/notes/{id} | Patient, scoped family for reads | Dated note list, create, edit, share flag, or delete with revision check. |
| POST /v2/family/invites, POST /v2/family/invites/{id}/accept, DELETE /v2/family/grants/{id} | Patient or intended invitee | Expiring invitation, explicit scopes, authenticated acceptance, and revocation. |
| GET /v2/visits/slots, POST /v2/visits | Patient | Select slot and approved packet items. Return pending or confirmed only from actual state. |
| GET /v2/visits/{id}/packet | Patient or assigned clinician | Check audience, appointment state, expiry, and revocation before projecting fields. |
| POST /v2/help/attempts, POST /v2/help/attempts/{id}/cancel | Patient | Returns the configured recipient and cancellation deadline. Dispatch happens after an atomic transition. |
| POST /v2/webhooks/{provider} | Provider | Validate signature and deduplicate the event. Return success after durable acceptance. |

### Endpoint detail

### `GET /v2/health/summary?patient_id=&days=7`

```json
{
  "patient": {"id": "…", "display_name": "Kamala Devi", "time_zone": "Asia/Kolkata"},
  "is_owner": true,
  "range": {"from": "2026-11-23", "to": "2026-11-29"},
  "doses": {
    "days": [{"date": "2026-11-23", "taken": 2, "skipped": 3, "no_entry": 0, "upcoming": 0, "due": 0}],
    "taken": 27, "due": 33, "pct": 82,
    "full_days": ["2026-11-25", "2026-11-26", "2026-11-28"], "past_days": 6
  },
  "notes": {"count": 3, "recent": [{"id": "…", "observed_on": "2026-11-27", "body": "…", "shared_with": []}]},
  "vitals": {
    "latest": {"bp": {"value": 128, "value2": 82, "measured_at": "…", "source": "voice"}},
    "series": {"bp": [{"local_date": "…", "value": 128, "value2": 82}]},
    "targets": {"bp": {"low": 90, "high": 140, "low2": 60, "high2": 90, "set_by": "Dr. Meera Rao"}}
  }
}
```

`due` counts doses whose time has passed: taken, skipped, or no entry. Upcoming doses are not in the denominator. Any section the caller may not read is `null`. Family needs `doses`, `notes` or `vitals` respectively. A caller with no access gets 404.

### `GET /v2/vitals?patient_id=&kind=&from=&to=`

Returns `{"readings": [...], "targets": {...}, "is_owner": bool}`, newest first. The range is at most 92 days and defaults to the last 30.

### `POST /v2/vitals` (owner, `Idempotency-Key` required)

```json
{"kind": "bp", "value": 130, "value2": 82, "context": null, "measured_at": "2026-11-29T08:00:00+05:30", "source": "typed"}
```

`measured_at` defaults to now, cannot be in the future, and cannot be more than 30 days old. Out-of-range values return `422 vital_out_of_range` with `detail.kind`.

### `DELETE /v2/vitals/{id}?expected_revision=` (owner)

Soft delete. A reading that came from a note is removed by editing or deleting the note.

### Notes (changed)

Each note gains `shared_with: [{"kind": "family"|"clinician", "name": "Ravi Kumar"}]` and `vitals: [{"id", "kind", "value", "value2"}]` (readings found in it). Creating or editing a note re-runs `parse_readings` on its text. Deleting it soft-deletes the linked readings.

### Voice (changed)

A turn can return `intent: "log_vital"` with `proposal: {"action": "save_vital", "summary": {"readings": [Reading…], "label": "BP 130/82"}}`. Confirming it returns `{"result": "vital_saved", "readings": [...]}`.

### Visits (changed)

Preview and booking accept `include_vitals: bool` (default true). The snapshot gains `vitals: [{kind, value, value2, context, local_date, source}]` (last 14 days) and `dose_days: [...]` (last 7 days, same shape as the summary). `GET /v2/clinician/visits` returns `requested` and `confirmed` visits with `patient_age`, `records_shared` and `packet_ready`.

### Identity (changed)

`profile` gains `voice_speed` and `birth_year`. `PATCH /v2/me/preferences` accepts `voice_speed`.

Emulator only (`MM_IDP_EMULATOR=true`, never in production):

| Endpoint | Body | Result |
| --- | --- | --- |
| `POST /dev-idp/phone/start` | `{"phone": "+91 98765 43210"}` | `{"sent": true, "demo_code": "482913", "expires_in": 300}`. The code is stored in Redis for 5 minutes. Rate limited per phone. |
| `POST /dev-idp/phone/verify` | `{"phone", "code"}` | `{"id_token"}` for the account mapped to that number. Demo numbers map to the seeded accounts. Any other number gets a fresh emulator identity. After 5 wrong codes the code is burned. |

## 6. Reading parser

`vitals/parse.py`. The parser is deterministic and the same code runs for voice, typed notes and voice notes. It never calls the model.

| Kind | Triggers (en, Hinglish, hi, te) | Value pattern | Plausible range |
| --- | --- | --- | --- |
| `bp` | bp, blood pressure, pressure, बीपी, ब्लड प्रेशर, రక్తపోటు, బీపీ | `130/82`, `130 over 82`, `130 by 82`, `130 पर 82` | sys 60–260, dia 30–160, sys > dia |
| `sugar` | sugar, glucose, शुगर, शक्कर, షుగర్ | number, optional `mg/dl` | 20–600 |
| `pulse` | pulse, heart rate, नब्ज़, पल्स, నాడి, పల్స్ | number, optional `bpm` | 25–220 |
| `weight` | weight, वज़न, वजन, బరువు | number, optional `kg` | 10–300 |

Sugar context is `fasting` for words such as fasting, empty stomach, खाली पेट, ఖాళీ కడుపు. It is `after_food` for after food, after meal, PP, खाने के बाद, తిన్న తర్వాత. Otherwise it is `random`. A sentence can yield several readings ("BP 128/82, pulse 76"). Implausible values are dropped. They are never clamped.

## 7. State machines

### Voice vital proposal

```mermaid
stateDiagram-v2
    [*] --> Parsed: transcript has a plausible reading
    [*] --> Unclear: keyword but no plausible value
    Parsed --> Proposed: proposal stored (2 min TTL)
    Proposed --> Saved: confirm (same actor, unexpired, unused)
    Proposed --> Expired: TTL passes
    Proposed --> Discarded: "No, change"
    Saved --> [*]
    Unclear --> [*]: reply asks to say e.g. "BP 130 over 82"
```

### Phone sign-in (emulator)

```mermaid
stateDiagram-v2
    [*] --> EnterNumber
    EnterNumber --> CodeSent: start (valid +91 number)
    EnterNumber --> EnterNumber: invalid number
    CodeSent --> SignedIn: verify (code matches, < 5 min)
    CodeSent --> CodeSent: wrong code (attempts < 5)
    CodeSent --> EnterNumber: expired or 5 wrong codes
    SignedIn --> [*]: POST /v2/session → hard navigate
```

## 8. Rules for state changes and retries

1. Accept only enumerated decisions: schedule question, dose proposal, save or find note, visit, help, guide, or unclear. Treat recognized text, OCR, and retrieved documents as untrusted. Do not pass model-generated SQL, Cypher, phone numbers, or authorization decisions into execution.
2. Match against the patient's visible records. If the name, dose, or date is ambiguous, offer a short set of choices. Store proposal scope, exact action, revision, and expiry for up to two minutes. Retain only the minimum draft content needed for continuation.
3. In the confirm transaction, lock the proposal and applicable target, check permissions and revision again, claim the request key, apply the change, write the audit event and outbox row, and consume the proposal. Generate the reply from committed rows. A stale proposal produces a new preview. A network retry returns the existing result.
4. A booking starts pending and reserves the slot inside a transaction. On verified provider confirmation it becomes confirmed. On definitive failure release its reservation, with timeout and reconciliation for unknown provider outcomes. Guard against status regression when callbacks arrive out of order.
5. Help attempts move through scheduled, canceled, dispatching, connected, failed, or unknown. Cancellation wins when it commits before the dispatch claim. State clearly when a call has already been dispatched. Check a provider's actual call receipt before saying it connected. Never silently retry an uncertain urgent call.
6. Evaluate grants and consultation permissions against current state every time. Revocation blocks new reads promptly. It cannot retract information previously viewed or exported. Revoke relevant access when underlying data is deleted, and document backup deletion windows.

## 9. Cache and request limits

Set a Redis token bucket by account and operation for costly actions. Acquire the voice concurrency lease with an atomic set-if-absent, a unique lease token, and a TTL longer than the API deadline. Release it only if the stored token matches. Reject oversized recordings before provider calls and return a retry hint for quota or concurrency failures.

Cache only audio for approved static phrases and published guides, keyed by language, voice, model, and content version. A guide publication changes the version namespace. Personal replies stay on the private speech path, and revoked or expired sessions cannot replay them. Private speech references expire after two minutes. Keep private response data in the same restricted store as voice proposals, with cleanup on expiry. Redis failure cannot change authorization or expose a private reply.

See [flow diagrams](flows.md) for the user-visible retry and failure paths.

## 10. Error codes

| Code | HTTP | Meaning |
| --- | --- | --- |
| `vital_out_of_range` | 422 | The value is outside the plausible range for the kind |
| `measured_in_future` | 422 | `measured_at` is later than now |
| `measured_too_old` | 422 | More than 30 days ago |
| `stale_revision` | 409 | (reused) The reading changed since it was read |
| `otp_invalid` | 401 | Wrong code |
| `otp_expired` | 410 | No live code for this number |
| `otp_rate_limited` | 429 | Too many codes requested |

Each code gets localized text in `lib/i18n.ts` for English, Hindi and Telugu.
