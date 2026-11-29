# MediMantra

**A voice-first, multilingual medicine companion for older adults in India.**
Patients check what to take, record a dose, log a blood-pressure reading and keep dated
health notes by *speaking* — in Hindi, Telugu or Indian English — or by touch. Family
members see only what the patient chooses to share. A doctor sees only the records the
patient approved for that visit. Help is always one tap away.

<p>
  <a href="https://main.d1dbr0fu016pbg.amplifyapp.com/signin"><img alt="Live demo" src="https://img.shields.io/badge/Live%20demo-MediMantra-9C3560?style=for-the-badge"></a>
  <a href="https://youtu.be/sEiH3oKaxE0"><img alt="Watch the demo" src="https://img.shields.io/badge/Watch%20the%20demo-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-000?style=for-the-badge&logo=nextdotjs">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-Python%203.12-009688?style=for-the-badge&logo=fastapi">
  <img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL%2016-AGE%20%2B%20pgvector-336791?style=for-the-badge&logo=postgresql">
</p>

> ### ▶ Try it: **<https://main.d1dbr0fu016pbg.amplifyapp.com/signin>**
>
> No account needed. Open **Demo accounts** on the sign-in card and tap any fictional
> user — five patients, two family members, four clinicians. Every profile is seeded with
> real schedules, notes, vitals and visits, so each screen below has data behind it.
>
> ### 🎥 Watch the demo: **<https://youtu.be/sEiH3oKaxE0>**
>
> A walkthrough of the app: speaking to record a dose, the confirmation before anything is
> saved, what a family member sees, and what a doctor sees.

<img src="docs/screenshots/app/signin.png" width="100%" alt="MediMantra sign-in: mobile number, Say your number, and a language picker for English, हिन्दी and తెలుగు">

## Contents

- [The problem](#the-problem) · [What it does](#what-it-does)
- [The app, screen by screen](#the-app-screen-by-screen) — [patient](#patient-a-day-in-the-app), [family](#family-read-only-and-scoped), [clinician](#clinician-only-the-approved-packet), [languages](#every-screen-in-three-languages)
- [Tech stack](#tech-stack) · [High-level design](#high-level-design) · [How a request flows](#how-a-request-flows)
- [Security and consent model](#security-and-consent-model) · [Documentation](#documentation) · [Folder structure](#folder-structure)
- [Run it locally](#run-it-locally) · [Deployment](#deployment) · [Testing](#testing-and-verification)
- [About the screenshots](#about-the-screenshots)
- [MediMantra and Wispr Flow](#medimantra-and-wispr-flow) · [Limits](#limits)

## The problem

India had **149 million people aged 60 and over in 2022, and is projected to have 347
million by 2050** — about one person in five
([UNFPA India Ageing Report 2023](https://www.thenationalnews.com/world/asia/2023/09/28/india-un-elderly-population/)).
Most manage several long-term medicines. Getting them right is hard:

| | |
| --- | --- |
| **Adherence is the exception** | The WHO found adherence to long-term therapy averages about **50%**, and is lower in developing countries ([WHO, 2003](https://www.who.int/news/item/01-07-2003-failure-to-take-prescribed-medicine-for-chronic-diseases-is-a-massive-world-wide-problem)). |
| **Prescriptions are written in code** | `1-0-1`, `BD`, `TDS`, `HS`, `AC`, `PC` — obvious to a doctor, opaque to a patient, often handwritten. |
| **Duplicates and interactions slip through** | Dolo and Crocin are both paracetamol. Two doctors, two days, one overdose. |
| **Health apps assume young, English-reading, typing users** | Small text, dense screens, English-only labels. |
| **Families worry from a distance** | A child in another city has no way of knowing whether a parent took their BP tablet. |

## What it does

| Need | Behaviour |
| --- | --- |
| *"Did I take it?"* | **Today** lists each dose as Recorded, Due, Upcoming, Skipped or **No entry yet**. "No entry yet" is never shown as a confirmed missed dose. Take, Skip and Undo work by touch, and success appears only after the database commits. |
| Speaking instead of typing | **Tap to speak**: push to talk, or type. Predictable phrases are handled by rules; anything else goes to a strict-schema model decision. **Before any write the app repeats the exact medicine and time, and nothing is saved until you confirm.** |
| Remembering symptoms | **Notes**: *"Remember that I felt dizzy on Monday"* resolves the date and asks you to confirm it. Notes are searchable, editable and shareable, and key details — symptoms, events, medicines, readings — are extracted from them. |
| Tracking numbers | **Vitals**: BP, sugar, pulse and weight — spoken (*"BP 130 over 82"*), typed, or picked up automatically from a note. Target bands, charts, and a table alternative under every chart. |
| Prescriptions in shorthand | **Add prescription**: a photo or manual entry produces editable cards. Uncertain fields are highlighted, duplicate ingredients flagged. Nothing is published until you approve it. |
| Family from a distance | **Family sharing**: invitations are tied to one email address, work once and expire. Access is read-only and limited to the scopes you pick — doses, schedule, notes, vitals. Revocation is immediate. |
| Doctor visits | **Doctor visit**: request a slot from the doctor's free time, preview exactly what the clinician will see, then book. The clinician sees only the approved snapshot. |
| Urgent help | **Get help**: a direct call is always available. Automatic contact names the recipient and gives a few seconds to cancel. Outcomes are spoken aloud, and simulated calls are labelled as simulated. |
| *"How do I…?"* | **Graph RAG** over reviewed app guides: pgvector finds candidates, an Apache AGE hop adds related guides, up to three sources are cited. **Patient data never enters the index.** |

## The app, screen by screen

Every frame below is the **live deployment**, captured from a real browser against the real API —
see [About the screenshots](#about-the-screenshots).

### Sign in — one card, three audiences

| | |
| --- | --- |
| <img src="docs/screenshots/app/signin.png" width="440" alt="Sign in with a mobile number or by saying it"> | <img src="docs/screenshots/app/signin-profiles.png" width="440" alt="Demo accounts grouped into patients, family and clinicians"> |
| **Phone-first sign-in.** A mobile number and a one-time code, or *Say your number* using the browser's own speech recognition. Email sign-in stays for family invitations, which arrive by email. | **Demo accounts** group the fictional users by role, so a visitor can land in any of the three experiences in one tap. |

### Patient: a day in the app

| | |
| --- | --- |
| <img src="docs/screenshots/app/patient-home.png" width="440" alt="Home: next medicine, Need help, Ask MediMantra"> | <img src="docs/screenshots/app/patient-today.png" width="440" alt="Today: each dose as Recorded, Due or No entry yet"> |
| **Home** — the next medicine with its exact time and food rule, a help card, and the mic as the largest target on the screen. | **Today** — every dose with an honest status. Take, Skip, Undo. |
| <img src="docs/screenshots/app/patient-voice.png" width="440" alt="Tap to speak"> | <img src="docs/screenshots/app/patient-health.png" width="440" alt="Health dashboard: adherence ring, notes and vitals"> |
| **Tap to speak** — ask a question or record a dose out loud; the reply arrives as text first and is spoken separately, with Replay. | **Health dashboard** — 7-day adherence, full days, notes this week, latest readings. |
| <img src="docs/screenshots/app/patient-vitals.png" width="440" alt="Vitals: BP, sugar, pulse and weight with target bands"> | <img src="docs/screenshots/app/patient-notes.png" width="440" alt="Dated health notes with extracted details"> |
| **Vitals** — readings by voice, by typing, or lifted out of a note; every chart has a table under it. | **Notes** — dated, searchable, and labelled with who they are shared with, from real grant state. |
| <img src="docs/screenshots/app/patient-setup.png" width="440" alt="Add prescription: editable cards from a photo"> | <img src="docs/screenshots/app/patient-doctor.png" width="440" alt="Doctor visit: pick a slot and preview what is shared"> |
| **Add prescription** — a photo becomes editable cards; uncertain fields are highlighted and nothing publishes until approved. | **Doctor visit** — request a slot, preview the exact packet, then book. |
| <img src="docs/screenshots/app/patient-family.png" width="440" alt="Family sharing: invitations and per-scope grants"> | <img src="docs/screenshots/app/patient-help.png" width="440" alt="Get help: direct call and automatic contact"> |
| **Family sharing** — invite by email, pick scopes, revoke at any time. | **Get help** — a direct call always available; automatic contact names the recipient and can be cancelled. |
| <img src="docs/screenshots/app/patient-settings.png" width="440" alt="Settings: language, text size, voice speed, help contacts"> | <img src="docs/screenshots/app/patient-vitals-diabetes.png" width="440" alt="Vitals for a patient tracking blood sugar"> |
| **Settings** — language, text size (Large → Largest), voice speed, reduced motion, help contacts. | **A different patient, a different chart** — Ramesh Gupta tracks blood sugar rather than blood pressure. |

### Family: read-only and scoped

| | |
| --- | --- |
| <img src="docs/screenshots/app/family-people.png" width="440" alt="Family home: the people who share with you"> | <img src="docs/screenshots/app/family-person.png" width="440" alt="A family member's read-only view of one patient"> |
| **People** — everyone who has granted this family member access. | **One person** — counts, last refresh, 7-day history and only the shared scopes. No write control exists on these screens, and none exists in the API for this role either. |

### Clinician: only the approved packet

| | |
| --- | --- |
| <img src="docs/screenshots/app/clinician-visits.png" width="440" alt="Clinician day: appointment requests and calendar"> | <img src="docs/screenshots/app/clinician-visit-prep.png" width="440" alt="Visit prep: medicines, home readings, start call"> |
| **Your visits** — requests waiting for approval and the clinic calendar, with patient age and shared-record count. | **Visit prep** — *"only records they approved"*: medicines over 7 days, patient-reported home readings, and the call button. Nothing the patient did not tick is reachable. |

### Every screen in three languages

| | |
| --- | --- |
| <img src="docs/screenshots/app/patient-home-hindi.png" width="440" alt="Home in Hindi"> | <img src="docs/screenshots/app/patient-today-hindi.png" width="440" alt="Today in Hindi"> |
| **हिन्दी** — Home | **हिन्दी** — Today |
| <img src="docs/screenshots/app/patient-home-telugu.png" width="440" alt="Home in Telugu"> | <img src="docs/screenshots/app/patient-help-telugu.png" width="440" alt="Get help in Telugu"> |
| **తెలుగు** — Home | **తెలుగు** — Get help |

The reply is always in the patient's language. The speech-to-text language is a *hint*, not a
constraint, so code-mixed Hindi–English ("Hinglish") still works.

## Tech stack

| Layer | Choice | Why |
| --- | --- | --- |
| **Web UI** | Next.js 16 (App Router, React 19, server components + client islands), TypeScript 6 | Server components keep the client thin; the browser never holds an API key. |
| **Styling** | Tailwind CSS 4 with `@theme` tokens, self-hosted `next/font` (Atkinson Hyperlegible for body, Sora for display) | Hyperlegible is designed for low vision. Fonts are bundled at build time, so the page makes no runtime font request. |
| **Charts** | Recharts plus hand-built `AdherenceRing`, `StackedDays`, `Sparkline`, `BpChart` | Every chart has a table alternative underneath. |
| **Icons** | lucide-react | |
| **API** | Python 3.12, FastAPI modular monolith — `identity`, `schedules`, `memory`, `vitals`, `health`, `voice`, `access`, `visits`, `help`, `retrieval` | One deployable, clear module seams. |
| **Database** | PostgreSQL 16 with **Apache AGE** (graph) and **pgvector** (embeddings), row-level security | The database — not the application — enforces access. |
| **Cache / limits** | Redis 7 | Rate limits, one-time codes, voice leases, TTS cache. |
| **AI** | OpenAI — `gpt-4o-transcribe`, `gpt-4o-mini-tts`, strict-schema decisions, vision for prescription photos, embeddings | A `fake` provider runs the whole app offline. |
| **Calling** | Twilio Voice SDK and Amazon Chime / Connect adapters, plus a simulated adapter | Browser-to-phone relay with no phone number needed in the demo. |
| **Workers** | Python outbox workers — `FOR UPDATE SKIP LOCKED`, jittered backoff, review queue | Reminders, booking, extraction, help dispatch. |
| **Hosting** | AWS Amplify (Next.js SSR) → EC2 Docker Compose (API, worker, Postgres, Redis) behind Caddy with automatic HTTPS | |
| **Tooling** | uv, ruff, pytest, ESLint, GitHub Actions | |

## High-level design

The whole system on one page — who uses it, what runs where, and what it talks to:

<img src="docs/diagrams/system-design.png" width="100%" alt="One-page system design: patient, family and clinician above a Next.js 16 web app; a Python FastAPI modular monolith with identity, schedules, notes, vitals, voice, family access, visits, help, Graph RAG and webhooks; PostgreSQL 16 with row-level security, Redis and Python workers below; OpenAI, Twilio Voice, consultation and notification adapters and the identity provider alongside">

The three things that shape every decision below:

- **Thin client.** The browser renders and records. It holds no key, and no authorization
  logic lives in it.
- **Strict API.** One transaction per request, one audit row per write, and the model may only
  *propose* — Python resolves every ID.
- **Policy in the database.** Row-level security denies by default, and none of the three
  runtime roles owns a table or can bypass it.

### Context

```mermaid
flowchart LR
    P(["Patient"]) -- "voice and touch" --> MM["MediMantra"]
    F(["Family member"]) -- "read-only, scoped" --> MM
    C(["Clinician"]) -- "approved packet only" --> MM
    MM -- "transcribe · decide · speak" --> OAI["OpenAI"]
    MM -- "book visit · place help call" --> SIM["Consultation and call adapters<br/>(simulated in the demo)"]
    MM -- "sign-in" --> IDP["Identity provider<br/>(emulator in the demo)"]
```

The patient owns every record. Family members see only the scopes they were granted.
A clinician sees only the packet the patient approved for a confirmed visit.

### Containers

```mermaid
flowchart TB
    subgraph Browser
        UI["Next.js 16 app<br/>server components + client islands<br/>'Glass' design system"]
    end
    subgraph Edge["Same origin — no CORS, first-party cookie"]
        RW["Next rewrites<br/>/v2/* and /dev-idp/* → API"]
    end
    subgraph API["FastAPI modular monolith"]
        ID["identity"]
        SCH["schedules"]
        MEM["memory (notes)"]
        VIT["vitals"]
        HLT["health summary"]
        VOI["voice"]
        ACC["access (family)"]
        VIS["visits"]
        HLP["help"]
        RET["retrieval (Graph RAG)"]
    end
    subgraph Data
        PG[("PostgreSQL 16<br/>RLS · Apache AGE · pgvector")]
        RD[("Redis<br/>rate limits · OTP · TTS cache")]
    end
    WK["Workers<br/>outbox · reminders · booking · help dispatch"]

    UI --> RW --> API
    API --> PG
    API --> RD
    WK --> PG
    VOI --> OAI["OpenAI"]
    WK --> SIM["Provider adapters<br/>Twilio · Amazon Connect · simulated"]
```

The browser only ever talks to **one origin**. [`next.config.ts`](next.config.ts) rewrites
`/v2/*` and `/dev-idp/*` to the Python API, so the session cookie is first-party and
HTTP-only, and the API's `Origin` check sees the site itself.

### Screen → API map

| Screen | Route | Reads | Writes |
| --- | --- | --- | --- |
| Sign in | `/signin` | — | `/dev-idp/phone/start`, `/dev-idp/phone/verify`, `POST /v2/session` |
| Home | `/` | `/v2/today`, `/v2/health/summary`, `/v2/visits`, `/v2/family/sharing`, `/v2/help/contacts` | `POST /v2/doses/{id}/events` |
| Tap to speak | `/voice` | — | `POST /v2/voice/turns`, `POST /v2/voice/proposals/{id}/confirm` |
| Today | `/today` | `/v2/today` | dose events |
| Add prescription | `/today/setup` | `/v2/jobs/{id}` | drafts, publish |
| Health | `/health` | `/v2/health/summary` | — |
| Vitals | `/health/vitals` | `/v2/vitals`, `/v2/health/summary` | `POST /v2/vitals`, `DELETE /v2/vitals/{id}` |
| Notes | `/notes` | `/v2/notes` | notes CRUD |
| Doctor visit | `/doctor` | `/v2/visits`, `/v2/visits/slots` | preview, book |
| Family sharing | `/family` | `/v2/family/sharing` | invites, grants |
| Get help | `/help` | `/v2/help/contacts` | help attempts |
| Settings | `/settings` | `/v2/me`, `/v2/help/contacts` | `PATCH /v2/me/preferences` |
| Family people / person | `/`, `/people/[id]` | `/v2/today`, `/v2/health/summary`, `/v2/notes` with `patient_id` | — (read-only role) |
| Clinician visits / prep | `/clinician`, `/clinician/visits/[id]` | `/v2/clinician/visits`, `/v2/visits/{id}/packet` | — |

The full design is in [docs/](docs/README.md) — see [Documentation](#documentation) below.

## How a request flows

### A spoken write — nothing is saved before you confirm

```mermaid
sequenceDiagram
    actor K as Patient
    participant UI as Next.js
    participant API as FastAPI (voice)
    participant AI as OpenAI
    participant PG as PostgreSQL (RLS)

    K->>UI: holds the mic: "I took my BP tablet"
    UI->>API: POST /v2/voice/turns (audio)
    API->>AI: transcribe (language is a hint, not a constraint)
    AI-->>API: transcript
    API->>API: rules first, else a strict-schema decision
    API->>PG: resolve IDs inside this patient's scope only
    API-->>UI: proposal: "Amlodipine 5 mg, 8:00 am. Shall I record it?"
    UI-->>K: text first, then spoken, with Replay
    K->>UI: Yes
    UI->>API: POST /v2/voice/proposals/{id}/confirm (request key)
    API->>PG: lock the target · recheck its revision · claim the key
    PG-->>API: committed row + audit row
    API-->>UI: reply built from the committed row
    UI-->>K: "Recorded." — success shown only after the commit
```

The model may *propose* an intent. **Python resolves the IDs**, inside the signed-in
patient's scope. A stale or expired proposal is refused; a repeated request key returns the
first result instead of writing twice.

### Consent: what leaves the patient's account

```mermaid
flowchart LR
    subgraph Patient-owned records
        D["Doses"]
        S["Schedule"]
        N["Notes"]
        V["Vitals"]
    end
    G{{"Grant scopes<br/>doses · schedule · notes · vitals"}}
    D --> G
    S --> G
    N --> G
    V --> G
    G --> FAM["Family member<br/>read-only, revocable"]
    PK{{"Visit packet<br/>the patient ticks each item"}}
    D --> PK
    S --> PK
    N --> PK
    V --> PK
    PK --> CL["Clinician<br/>confirmed visit only"]
```

### Urgent help — an uncertain call is never retried silently

```mermaid
sequenceDiagram
    actor K as Patient
    participant UI as Next.js
    participant API as FastAPI (help)
    participant W as Worker
    participant P as Call provider

    K->>UI: Get help
    UI-->>K: "Calling Ravi (son)" — a few seconds to Cancel
    UI->>API: POST help attempt
    API->>API: write to the outbox in the same transaction
    W->>API: lease the job (FOR UPDATE SKIP LOCKED)
    W->>P: place the call
    alt the provider confirms
        P-->>W: ringing / answered
        W-->>UI: the outcome the provider actually reported, spoken aloud
    else uncertain
        W->>W: hold for review — never retried blindly
    end
```

## Security and consent model

- **The database enforces access, not the application.** Three runtime roles — `mm_api`,
  `mm_worker`, `mm_retrieval`. None owns a table. None has `BYPASSRLS`. Every request runs
  in one transaction with a transaction-local actor, and the policies **deny by default**.
- **Writes the model suggests are proposals.** A confirmation locks the target, rechecks its
  revision, claims the request key, writes the change *and* its audit row, and builds the
  reply from the committed rows.
- **Family access is read-only, scoped and revocable.** Invitations are bound to one email
  address, are single-use and expire. Revocation takes effect immediately.
- **Clinician access needs a confirmed visit** and is limited to the snapshot captured in the
  booking transaction. The clinic day list is served by a narrow `SECURITY DEFINER` function
  scoped to the signed-in clinician; packet contents still require the confirmed visit.
- **Patient data never enters the retrieval index.** Graph RAG runs over reviewed app guides
  only.
- **No secret reaches the browser.** The OpenAI key lives in the API process, and CI fails if
  any `.env` file is ever committed.

## Documentation

Everything below lives in [`docs/`](docs/README.md), one document per subject, grouped by
category. There is no second copy of any of it: the design is described once, for the
application as it is deployed today.

| | Document | What it covers |
| --- | --- | --- |
| **Product** | [Overview](docs/product/overview.md) | The problem, the users and their settings, scope and non-goals, and the product requirements |
| | [Status](docs/product/status.md) | What is built, which module each capability lives in, and the test and live verification results |
| | [Changelog](docs/product/changelog.md) | The work breakdown for the current "Glass" revamp: decisions, screen-by-screen mapping, demo data and verification |
| **Architecture** | [High-level design](docs/architecture/overview.md) | Context and containers, the screen-to-API map, backend modules, the consent model, the design system, deployment, service and trust boundaries, and the capacity plan |
| | [Low-level design](docs/architecture/detailed-design.md) | Module map and request path, backend and frontend class diagrams, the data model, the API contract, the reading parser, state machines, the rules for state changes and retries, caching and request limits, and error codes |
| | [User and transaction flows](docs/architecture/flows.md) | Sections 1–13 follow every journey through the screens by role, with failure paths; sections 14–18 go a level down, to the transaction rules behind them |
| **Operations** | [Delivery and operations](docs/operations/delivery.md) | Build stages and exit criteria, data pipelines, rollout, verification and runbooks |
| | [Calling through Twilio](docs/operations/twilio.md) | Browser calls with no phone, and alert calls through Twilio: setup, security and troubleshooting |
| | [Calling through Amazon Connect](docs/operations/amazon-connect.md) | The same through Amazon Connect: flows, IAM and setup steps |

## Folder structure

```
.
├── app/                        # Next.js App Router — one folder per screen
│   ├── page.tsx                #   Home (patient) / People (family)
│   ├── today/, voice/          #   Today + Add prescription · Tap to speak
│   ├── health/, health/vitals/ #   Health dashboard · Vitals
│   ├── notes/, doctor/         #   Notes · Doctor visit
│   ├── family/, people/[id]/   #   Family sharing · one shared patient
│   ├── help/, settings/        #   Get help · Settings
│   ├── clinician/visits/[id]/  #   Clinic day · visit prep
│   ├── signin/, invite/[token]/, onboarding/
│   ├── layout.tsx              #   header · ambient orbs · floating pill nav
│   └── globals.css             #   @theme design tokens, light + dark
├── components/                 # ui.tsx primitives, charts.tsx, per-feature folders
├── lib/                        # api.ts / api-server.ts, i18n.ts, format.ts, types.ts
├── proxy.ts                    # signed-out visitors → /signin
├── next.config.ts              # /v2/* and /dev-idp/* rewrites to the API
├── backend/
│   ├── src/medimantra/         # identity · schedules · memory · vitals · health ·
│   │                           # voice · access · visits · help · retrieval ·
│   │                           # workers · providers
│   ├── migrations/             # schema, RLS policies, AGE graph — idempotent
│   ├── tests/                  # acceptance suite against real Postgres + Redis
│   └── scripts/                # live speech verification, load benchmark
├── docker-compose.yml          # the whole backend: db · redis · migrate · api · worker
├── .env.example                # every variable, for both the containers and the web app
├── infra/                      # postgres/: the AGE + pgvector image the compose files build
│                               # docker-compose.yml: the older per-service dev stack
├── deploy/ec2/                 # production compose + Caddy (automatic HTTPS)
├── amplify.yml                 # AWS Amplify build (Next.js SSR)
└── docs/                       # README.md indexes everything below
    ├── product/                # overview (requirements) · status · changelog
    ├── architecture/           # overview (HLD) · detailed-design (LLD) · flows
    ├── operations/             # delivery · twilio · amazon-connect
    ├── diagrams/               # the one-page system design
    └── screenshots/app/        # the frames in this README
```

## Run it locally

You need **Docker** and **Node 22**. For real voice and prescription photos you also need an
OpenAI API key — without one, set `MM_MODEL_PROVIDER=fake` and the whole app runs offline on
deterministic stubs.

### 1. Configure

```bash
cp .env.example .env
```

[`.env.example`](.env.example) is the single configuration file for both the backend containers
and the web app, and it documents every variable. Before the first run, set:

| Variable | What to put there |
| --- | --- |
| `OWNER_DB_PASSWORD`, `API_DB_PASSWORD`, `WORKER_DB_PASSWORD`, `RETRIEVAL_DB_PASSWORD` | Four distinct passwords — one per database role. Generate them with `openssl rand -hex 24`. Compose refuses to start while they are unset. |
| `OPENAI_API_KEY` | Your key — or leave it and set `MM_MODEL_PROVIDER=fake` and `MM_EMBEDDING_PROVIDER=hash` to run with no key at all. |
| `API_ORIGIN` | `http://localhost:8000` — where Next.js proxies `/v2/*` and `/dev-idp/*`. Read at **build** time. |
| `MM_PUBLIC_ORIGIN` | `http://localhost:3000`, exactly as the browser sees it. |

Never commit the filled `.env`; CI fails the build if one is ever tracked.

### 2. Start the backend

```bash
docker compose up -d --build
```

[`docker-compose.yml`](docker-compose.yml) at the repository root brings up the whole backend in
dependency order, and is the only command you need:

| Service | What it does |
| --- | --- |
| `db` | PostgreSQL 16 built with Apache AGE and pgvector |
| `redis` | Redis 7 for rate limits, one-time codes and the TTS cache |
| `migrate` | One-shot: provisions the `mm_api` / `mm_worker` / `mm_retrieval` roles, applies every migration and RLS policy, seeds the reference doctors and slots, then exits |
| `api` | FastAPI on `127.0.0.1:8000`, started only after `migrate` succeeds |
| `worker` | The outbox worker: reminders, booking, extraction, help dispatch |

Then load the fictional patients, family members and clinicians, and publish the guide graph
that answers *"How do I…?"*:

```bash
docker compose run --rm --no-deps migrate python -m medimantra.demo --reset
docker compose run --rm --no-deps migrate python -m medimantra.retrieval.publish
```

### 3. Start the web app

The Next.js app runs on the host, not in Compose:

```bash
npm install && npm run dev      # http://localhost:3000
```

Open <http://localhost:3000>, and sign in with any demo account from the **Demo accounts**
panel — or any email address at all, since the identity emulator issues tokens for fictional
users only. The interactive API reference is at <http://localhost:8000/v2/docs>.

### Useful extras

```bash
docker compose logs -f api worker     # follow the API and worker
docker compose ps                     # health of every service
docker compose down                   # stop; add -v to also drop the database volume
docker compose --profile caddy up -d  # add automatic HTTPS on 80/443 (needs API_DOMAIN)
```

On a small host such as a `t2.micro`, set `API_WORKERS=1`, `PG_SHARED_BUFFERS=64MB` and
`PG_MAX_CONNECTIONS=40` in `.env`.

<details>
<summary>Running the API outside Docker (for backend development)</summary>

Keep `db` and `redis` in Compose and run the Python directly with
[uv](https://docs.astral.sh/uv/). The `MM_*_DATABASE_URL` values already in `.env` point at the
Compose database on `localhost:${DB_PORT}`:

```bash
docker compose up -d db redis
cd backend
uv sync
uv run python -m medimantra.migrate
uv run uvicorn medimantra.main:app --port 8000      # API
uv run python -m medimantra.workers.runner          # worker, in a second terminal
```

</details>

## Deployment

```mermaid
flowchart LR
    B(["Browser"]) -- HTTPS --> AMP["AWS Amplify<br/>Next.js 16 SSR<br/>main.d1dbr0fu016pbg.amplifyapp.com"]
    AMP -- "/v2/* · /dev-idp/* rewrite<br/>(API_ORIGIN, fixed at build time)" --> CAD["Caddy<br/>automatic Let's Encrypt HTTPS"]
    subgraph EC2["EC2 · docker compose"]
        CAD --> APIC["API (FastAPI)"]
        WKC["Worker"]
        APIC --> PGC[("PostgreSQL 16<br/>AGE + pgvector")]
        APIC --> RDC[("Redis 7")]
        WKC --> PGC
    end
    GH["GitHub · push to main"] --> AMP
```

- **Frontend**: Amplify builds on push to `main` ([`amplify.yml`](amplify.yml)). `API_ORIGIN`
  must be set in the Amplify environment — rewrites are resolved at **build** time, so
  redeploy after changing it.
- **Backend**: [`deploy/ec2/docker-compose.prod.yml`](deploy/ec2/docker-compose.prod.yml)
  brings up Postgres, Redis, the API, the worker and a one-shot migrate job; the `caddy`
  profile adds automatic HTTPS for `API_DOMAIN`.

## Testing and verification

| Command | What it proves |
| --- | --- |
| `cd backend && uv run pytest` | The acceptance suite — **107 tests** across 12 files — against real PostgreSQL, AGE, pgvector and Redis: cross-account denial with the real database roles, invitation reuse and expiry, revocation, voice confirmation, stale and expired proposals, retries with the same request key, slot conflicts, cancel-versus-dispatch races, duplicate and out-of-order webhooks, note-fact extraction, vitals parsing and ranges, Twilio and Amazon Connect relays, Graph RAG and its fallbacks, and reminder rechecks. |
| `uv run python scripts/verify_live.py` | A live speech round trip (TTS → STT → decision) in English, Hindi, Telugu and Hinglish. |
| `uv run python scripts/benchmark.py` | The load gate: 100 concurrent sessions reading Today, and 10 simultaneous voice turns. |
| `npm run typecheck && npm run lint && npm run build` | The web UI. |

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs the frontend checks, `ruff`,
the full backend suite against the AGE + pgvector image, builds the API image, and **fails if
any `.env` file is committed**.

## About the screenshots

Every frame in [`docs/screenshots/app/`](docs/screenshots/app/) is the **live deployment**, not a
mock-up — captured from a real browser signed in through the **Demo accounts** panel, one
session per profile, so the family and clinician frames show exactly what those roles can
reach. All frames are 1440 × 900 landscape: MediMantra is a responsive web app and the README
shows it as one.

## MediMantra and Wispr Flow

This repository began life as **Whisperflow**: voice-to-text tooling on OpenAI speech models.
MediMantra grew out of that foundation and shares its core belief with
[Wispr Flow](https://wisprflow.ai): **for many people, speaking is a better interface than
typing.**

- **Adoption.** By January 2026 Wispr Flow was used inside **270 Fortune 500 companies**, with
  users and annual recurring revenue growing **40% month over month**; its Android waitlist
  drew **375,000 verified sign-ups in under a week**
  ([Reworked](https://www.reworked.co/ai-platforms/wispr-hits-2b-valuation-launches-canto-voice-model/)).
- **Investment.** $81 million by November 2025
  ([Pulse 2.0](https://pulse2.com/wispr-25-million-series-a-extension/)), then a **$280 million
  Series B at a $2 billion valuation** (August 2026).
- **Reach.** 100+ languages including Hinglish, positioned as an accessibility tool for people
  with motor impairments, Parkinson's, arthritis, RSI, dyslexia, ADHD and visual challenges
  ([Wispr Flow](https://wisprflow.ai/post/revolutionizing-accessibility-tools)).

An elderly patient in India is the extreme case of the user Wispr Flow serves: hands may shake,
the keyboard may be in an unfamiliar script, and Hindi and English arrive in the same sentence.

| Wispr Flow principle | In MediMantra |
| --- | --- |
| Voice as the primary input | *Tap to speak* is the largest target on every screen. |
| The user's own language, including mixed language | Replies always in the patient's language; the speech-to-text language is a hint, so Hinglish works. |
| Accessibility first | 18 px base text, 56 px touch targets, high contrast, reduced motion, table alternatives under charts, no typing needed for daily use. |
| Speech cleaned into intent | The transcript becomes an *action* — the right dose marked taken, checked against the schedule. |

**To be clear:** MediMantra does not use Wispr Flow's software or API. Its speech runs on
OpenAI's `gpt-4o-transcribe` and `gpt-4o-mini-tts`.

## Limits

- **Not a medical device.** The assistant keeps records and helps you find your way around the
  app. It never prescribes and never diagnoses.
- **Identity is an emulator** in this build. A managed OIDC provider is a configuration change
  (`MM_IDP_*`); the phone one-time code is issued and displayed locally, with no SMS vendor.
- **Every patient, family member and clinician is fictional.** Consultation, call relay and
  notification providers are simulated unless Twilio or Amazon Connect credentials are set.
- **Dose logs are self-reported records.**

## License

[MIT](LICENSE)
