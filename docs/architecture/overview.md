# High-level design

[MediMantra](../../README.md) · [Documentation](../README.md) · Architecture

## 1. Context

```mermaid
flowchart LR
    P(["Patient<br/>Kamala, 68"]) -- "voice and touch" --> MM["MediMantra"]
    F(["Family<br/>Ravi, Priya"]) -- "read-only, scoped" --> MM
    C(["Clinician<br/>Dr. Meera Rao"]) -- "approved packet only" --> MM
    MM -- "transcribe, decide, speak" --> OAI["OpenAI"]
    MM -- "book visit, place help call" --> SIM["Consultation and call adapters<br/>(simulated in demo)"]
    MM -- "sign-in" --> IDP["Identity provider<br/>(emulator in demo)"]
```

The patient owns every record. Family members see only the scopes the patient granted. A clinician sees only the packet the patient approved for a confirmed visit.

## 2. Containers

```mermaid
flowchart TB
    subgraph Browser
        UI["Next.js 16 app<br/>server components + client islands<br/>Glass design system"]
    end
    subgraph Edge["Same origin"]
        RW["Next rewrites<br/>/v2/* and /dev-idp/* → API"]
    end
    subgraph API["FastAPI modular monolith"]
        ID["identity<br/>+ phone OTP (emulator)"]
        SCH["schedules"]
        MEM["memory (notes)"]
        VIT["vitals"]
        HLT["health summary"]
        VOI["voice<br/>+ log_vital intent"]
        ACC["access (family)"]
        VIS["visits<br/>+ vitals in packet"]
        HLP["help"]
        RET["retrieval (Graph RAG)"]
    end
    subgraph Data
        PG[("PostgreSQL 16<br/>RLS, AGE, pgvector")]
        RD[("Redis<br/>rate limits, OTP codes, TTS cache")]
    end
    WK["Workers<br/>outbox, reminders, visit booking, help dispatch"]

    UI --> RW --> API
    API --> PG
    API --> RD
    WK --> PG
    VOI --> OAI["OpenAI"]
    WK --> SIM["Provider adapters"]
```

PostgreSQL, pgvector and AGE are one deployment, drawn separately because they are separate
concerns. Public knowledge retrieval uses its own database role and connection pool. Before
migrating onto a host, verify both extensions, the PostgreSQL major version and AGE
session-loading permissions; if a host cannot run both extensions, move the stack to one that
can.

## 3. Screen-to-API map

| Design screen | Route | Reads | Writes |
| --- | --- | --- | --- |
| Sign in | `/signin` | none | `POST /dev-idp/phone/start`, `POST /dev-idp/phone/verify`, `POST /v2/session` |
| Home | `/` | `/v2/today`, `/v2/health/summary`, `/v2/visits`, `/v2/family/sharing`, `/v2/help/contacts` | `POST /v2/doses/{id}/events` |
| Tap to speak, Voice confirm | `/voice` | none | `POST /v2/voice/turns`, `POST /v2/voice/proposals/{id}/confirm` |
| Today | `/today` | `/v2/today` | dose events |
| Add prescription | `/today/setup` | `/v2/jobs/{id}` | drafts, publish |
| Health dashboard | `/health` | `/v2/health/summary` | none |
| Vitals | `/health/vitals` | `/v2/vitals`, `/v2/health/summary` | `POST /v2/vitals`, `DELETE /v2/vitals/{id}` |
| Notes | `/notes` | `/v2/notes` (with `shared_with`, `vitals`) | notes CRUD |
| Doctor visit | `/doctor` | `/v2/visits`, `/v2/visits/slots` | preview, book (with `include_vitals`) |
| Family sharing | `/family` | `/v2/family/sharing` | invites, grants |
| Get help | `/help` | `/v2/help/contacts` | help attempts |
| Settings | `/settings` | `/v2/me`, `/v2/help/contacts` | `PATCH /v2/me/preferences` (including `voice_speed`) |
| Family people | `/` (family role) | `/v2/me`, `/v2/today?patient_id=` | none |
| Family person | `/people/[id]` | `/v2/today`, `/v2/health/summary`, `/v2/notes` with `patient_id` | none |
| Clinician visits | `/clinician` | `/v2/clinician/visits` (requested visits, patient age, shared-record count) | none |
| Clinician visit prep | `/clinician/visits/[id]` | `/v2/visits/{id}/packet` (with vitals and per-day doses) | none |

## 4. Backend modules

| Module | Responsibility | Notes |
| --- | --- | --- |
| `vitals` | Store and list readings (BP, sugar, pulse, weight); parse readings from text; target bands | Owner writes. Family reads with the new `vitals` scope. Readings found in a note are stored with `source = note` and linked to it. Deleting or editing the note removes or replaces them. |
| `health` | One read model for the dashboard: adherence by day, full days, notes this week, latest vitals with series | Each section is returned only if the caller may read it (owner, or the matching family scope). Otherwise the section is `null`. |
| `voice` | New `log_vital` intent and `save_vital` proposal | Same confirm-before-write rule as doses and notes. The confirm transaction writes the reading. |
| `visits` | Packet may include vitals and a per-day dose table | Captured in the same booking transaction as the rest of the snapshot, so the clinician dashboard shows only what was approved. |
| `visits` (clinician) | Clinic day list includes requested visits, patient age and shared-record count | Served by a narrow `SECURITY DEFINER` function scoped to the signed-in clinician. Packet contents still need a confirmed visit. |
| `identity` | Profile gains `voice_speed` and `birth_year`. Emulator gains phone + one-time-code sign-in. | The phone flow exists only where the emulator is enabled. A managed provider replaces it in production. |

## 5. Consent and access model

```mermaid
flowchart LR
    subgraph Patient-owned records
        D["Doses"]
        S["Schedule"]
        N["Notes<br/>(each note: shared_with_family)"]
        V["Vitals"]
    end
    G{{"Grant scopes<br/>doses · schedule · notes · vitals"}}
    D --> G
    S --> G
    N --> G
    V --> G
    G --> FAM["Family member<br/>read-only"]
    PK{{"Visit packet<br/>patient ticks each item"}}
    D --> PK
    S --> PK
    N --> PK
    V --> PK
    PK --> CL["Clinician<br/>confirmed visit only"]
```

- `vitals` is a new grant scope. Existing grants keep their scopes. The Family screen lets the patient add it.
- A note shows "Shared with Ravi" or "Shared with Dr. Rao" from real state: active family grants with the `notes` scope while the note is shared, and active, unrevoked visit packets that contain the note. The screen never shows a label without the data behind it.
- The health summary and clinician dashboard are read models over the same RLS-protected tables. They add no new path around policy.

## 6. Design-system architecture

```mermaid
flowchart TB
    T["globals.css tokens<br/>@theme: rose, leaf, ink, line, glass<br/>light + dark"] --> P["Primitives (components/ui.tsx)<br/>Glass, Chip, Btn, PageTitle, Stat, Notice"]
    F["next/font<br/>Atkinson Hyperlegible (body)<br/>Sora (display)"] --> P
    P --> L["Layout shell (app/layout.tsx)<br/>Header · ambient orbs · PillNav"]
    P --> C["Charts (components/charts.tsx)<br/>AdherenceRing, StackedDays, Sparkline, BpChart"]
    L --> S["Screens"]
    C --> S
```

- **Tokens** in `app/globals.css`: rose `#9C3560` (brand and links), leaf `#2E9A60 → #1F6E43` (primary action gradient), coral `#A1352A` on `#FFE9E4` (help and due), plum ink `#2A2330`, muted `#6B5F68`, line `#F1DDE4`, page `#FFF8FA`. A dark variant keeps the same contrast pairs.
- **Accessibility**: 18 px base text, 56 px minimum targets, visible focus, text-size preference (Large, Larger, Largest), reduced motion that also stops the decorative orbs and chart animations, a table alternative under every chart, and status shown as words and icons as well as colour.
- **Navigation**: one floating pill. Patient: Home, Today, *Tap to speak*, Health, Notes. Doctor, Family, Help and Settings are reached from Home tiles and the header. Family: People, Settings. Clinician: Visits, Settings. On phones the pill spans the width and labels shrink, but the mic stays the largest target.

## 7. Deployment

The migration adds tables and columns and is idempotent (see the [data model](detailed-design.md#4-data-model)). Amplify rebuilds the frontend on push. On EC2, run `migrate`, then `python -m medimantra.demo --reset` to load the demo data. Fonts are self-hosted at build time by `next/font`, so the page makes no runtime request to Google.

## 8. Service boundaries

| Component | Owns | Design choice |
| --- | --- | --- |
| Next.js | UI, localization, browser microphone, responsive layout | Keep the prototype's navigation and accessibility cues. Route browser API requests through the same origin. |
| FastAPI | Authorization, care records, voice intent and confirmation, provider contracts | Start with a modular monolith. Keep API instances stateless and use Python for all domain operations. |
| PostgreSQL | Identity mapping, grants, schedules, notes, appointments, audit events, outbox | Use transactions for changes that must succeed together. Derive patient and account scope from the authenticated request. |
| Apache AGE and pgvector | Relationships and semantic retrieval for reviewed app and care-navigation guides | Store published, non-personal material and its stable source IDs. Patient facts come from authorized SQL reads. |
| Redis | Distributed request counters, short-lived concurrency leases, and approved public prompt audio | Key by locale, content version, and voice for shared audio. Never put health notes, raw audio, or authorizations in the shared cache. |
| Python workers | Guide publishing, reminder planning, delivery, cleanup, reconciliation | Poll and lease jobs from PostgreSQL initially. Scale worker replicas independently from the API. |

## 9. Voice and Graph RAG

Voice is push-to-talk over HTTPS. A bounded recording goes to OpenAI transcription. Python handles predictable queries and uses the OpenAI Responses API with a strict decision schema for ambiguous language. The model can propose an intent and entities. Python resolves exact IDs, applies permissions, and returns a structured response or a proposal awaiting confirmation. Send text first. Fetch OpenAI speech as a separate, interruptible request. Start with configured OpenAI transcription, a small Responses model, and a configured OpenAI speech voice. Verify Hindi, Telugu, and mixed-language performance before selecting model versions for the pilot. [OpenAI transcription](https://developers.openai.com/api/docs/guides/speech-to-text) · [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs?api-mode=responses) · [Text to speech](https://developers.openai.com/api/docs/guides/text-to-speech)

Keep retrieval in two lanes.

- For patient facts, use the reviewed schedule, chronological notes, and permitted dose history from PostgreSQL. Date, medicine, and account constraints apply before results are returned. A note search can offer multiple dated records. Graph results cannot change a schedule, infer an interaction, or choose an emergency contact.
- For guide questions, map the utterance to an allowed public query such as “how to share a note.” Embed that sanitized phrase, retrieve up to five chunks from pgvector, expand one relationship hop in AGE, then rank and return up to three active sources. Use the current guide version throughout. Fall back to curated keyword search and canonical edge rows when the graph or embedding provider is unavailable. Suppress guidance when no source passes validation.

Initial guide nodes represent HelpTopic, GuideArticle, and AppAction. Relationships include EXPLAINS, RELATED_TO, and NEXT_STEP. Store canonical content and edges in SQL and publish a version only after vector and graph materialization pass verification. Keep embeddings and graph IDs reproducible. Future patient-specific semantic retrieval requires a separate privacy and quality decision. [Apache AGE manual](https://age.apache.org/age-manual/master/index.html) · [pgvector](https://github.com/pgvector/pgvector) · [OpenAI embeddings](https://developers.openai.com/api/docs/guides/embeddings)

## 10. Trust boundaries and failure isolation

- Keep the browser on a same-origin path with secure, HTTP-only session cookies, origin checks for mutations, and rate limits. The API validates the session and enforces access on each record. Route providers through narrowly scoped adapters. Validate webhook signatures over the raw body before accepting events.
- Use TLS and encrypted managed storage and backups. Separate runtime, migration, worker, and retrieval credentials. Strip identifiers and health content from request logs, traces, error monitoring, and metrics. Private responses use no-store cache controls.
- Minimize what is sent to model providers. Avoid raw audio retention by the application. Validate vendor retention, logging, and regional processing settings before any real patient data. Review provider contracts and consent language before the pilot.
- Keep Today, notes, and manual actions available during any model outage. Degrade guide search when AGE or pgvector is unhealthy. When Redis fails, apply conservative ingress limits and shed costly model requests if distributed limits cannot be enforced. Keep read-only and low-risk touch flows available when the database is healthy.
- Keep urgent touch access independent of speech and guidance. Use a direct native call option when available. A provider outage or missing acknowledgment must never display a successful connection.

## 11. Capacity plan

Deploy the API, workers, Redis, and database close together in an approved region. Start with bounded pools, strict external-call deadlines, and per-account voice concurrency of one. Cap audio at 30 seconds and 4 MiB at ingress for the pilot. Size the general pool from the database connection budget across replicas and leave headroom for migrations and recovery. Scale FastAPI on sustained concurrency and workers on queue age. Start with exact vector search for the small guide corpus and benchmark before adding approximate indexes. Track p50 and p95 by stage, provider errors, queue age, and cost per successful voice task. Proposed performance and operational gates are in the [delivery plan](../operations/delivery.md).
