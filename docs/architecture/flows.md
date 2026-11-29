# User and transaction flows

[MediMantra](../../README.md) · [Documentation](../README.md) · Architecture

Sections 1 to 13 follow every journey through the screens, by role, with failure paths.
Sections 14 to 18 go a level down, to the transaction rules behind voice confirmation,
prescription publication, Graph RAG, booking and urgent help.

## 1. Navigation map

```mermaid
flowchart TB
    SI["Sign in"] -->|patient| H["Home"]
    SI -->|family| FP["People you care for"]
    SI -->|clinician| CV["Your visits"]

    subgraph Patient pill nav
        H
        T["Today"]
        V(("Tap to speak"))
        HD["My health"]
        N["Notes"]
    end
    H --> T
    H --> V
    H --> HD
    H --> N
    H -- "Doctor visit tile" --> D["Doctor visit"]
    H -- "Family tile" --> FS["Family sharing"]
    H -- "Get help" --> GH["Get help"]
    H -- "header" --> ST["Settings"]
    T --> RX["Add prescription"]
    HD --> VT["Vitals"]
    HD --> N

    FP --> PP["Person dashboard"]
    CV --> CP["Visit prep"]
```

## 2. Sign in (all roles)

```mermaid
flowchart TD
    A["Open MediMantra"] --> B{"Session cookie?"}
    B -- Yes --> R["Role home"]
    B -- No --> C["Sign in screen"]
    C --> D{"How?"}
    D -- "Type number" --> E["Mobile number"]
    D -- "Say your number" --> E2["Browser listens, fills digits"]
    E2 -->|"speech unsupported or unheard"| E
    E2 --> E
    E --> F["Send me a code"]
    F -->|"invalid or rate limited"| E
    F --> G["Enter 6-digit code"]
    G -->|"wrong (< 5 tries)"| G
    G -->|"expired or 5 wrong"| E
    G --> H["Session created"] --> R
    D -- "Family sign in / Clinician sign in" --> I["Demo account for that role"] --> H
```

## 3. Patient: record a dose from Home

```mermaid
sequenceDiagram
    actor K as Kamala
    participant UI as Home
    participant API as FastAPI
    participant DB as PostgreSQL
    K->>UI: Sees "Next medicine · in 25 minutes"
    K->>UI: Taps "I took it"
    UI->>API: POST /v2/doses/{id}/events {taken, expected_revision} + key
    API->>DB: Lock occurrence, check revision and window
    alt Committed
        DB-->>API: revision + 1
        API-->>UI: occurrence (taken)
        UI-->>K: "Taken 8:05 PM" + Undo
    else Too early or stale
        API-->>UI: 409 with code
        UI-->>K: Plain-language reason, card refreshed
    else Network failure
        UI-->>K: "Not sure it saved". Retry reuses the same key
    end
```

## 4. Patient: voice, including a vital reading

```mermaid
flowchart TD
    A["Tap to speak"] --> B["Listening… (waveform, Done, Cancel)"]
    B -->|Cancel| H["Back to previous screen"]
    B -->|Done| C["Transcript bubble"]
    C --> D{"Intent"}
    D -- "dose_report" --> E["Shall I record this?<br/>Metformin 500 mg taken at 8:05 PM"]
    D -- "log_vital" --> F["Shall I save this reading?<br/>BP 130/82 · today 8:05 PM"]
    D -- "save_note" --> G["Save this note for Fri 27 Nov?"]
    D -- "question" --> Q["Answer + Hear it again"]
    D -- "help / visit" --> NAV["Open Get help / Doctor"]
    D -- "unclear" --> U["Say it again with an example"]
    E & F & G --> Y{"Yes, record it / No, change"}
    Y -- Yes --> S["Saved receipt from committed row<br/>+ Undo (doses)"]
    Y -- No --> B
    S -->|proposal expired or stale| X["Ask again with fresh preview"]
```

## 5. Patient: add a prescription

```mermaid
flowchart TD
    A["Today → Add or update a prescription"] --> B{"Photo or type?"}
    B -- Photo --> C["Upload photo"] --> D["Reading… (worker extraction)"]
    D -->|failed| E["Try a clearer photo or type it"]
    D --> F["We read your prescription<br/>name · code (1-0-1 PC) · plain words · Looks right / Check"]
    B -- Type --> F
    F -->|"Something is wrong"| G["Edit card fields"] --> F
    F -->|"duplicate ingredient"| W["Check with your doctor (warning)"] --> F
    F --> H["Save my medicines"] --> I["New schedule version → Today"]
```

## 6. Patient: health dashboard and vitals

```mermaid
flowchart TD
    A["Home → My health tile, or Health in nav"] --> B["My health<br/>adherence ring · full days · notes · latest BP"]
    B --> C["Last 7 days stacked bars<br/>Show as a table"]
    B --> D["Vitals card → See all"]
    B --> E["From your notes → All notes"]
    D --> F["Vitals<br/>4 tiles + BP chart with target band + recent readings"]
    F --> G{"Add a reading"}
    G -- "Say a reading" --> V["Voice: BP 130 over 82"] --> F
    G -- "Type a reading" --> T["Kind · values · when"]
    T -->|out of range| T2["Explain plausible range"] --> T
    T --> S["Saved, tile and chart update"]
    F --> X["Delete own typed or voice reading"]
```

Notes create readings too. A note "BP at home 132/84 in the morning" adds a reading with source *From a note* and shows the chip *Added to vitals*.

## 7. Patient: notes

```mermaid
flowchart TD
    A["Notes"] --> B{"Say or type a note"}
    B -- Say --> V["Voice: Note: knee pain since Monday"] --> C["Confirm date (Mon 23 Nov) and text"]
    B -- Type --> T["Date + text + share with family toggle"]
    C & T --> S["Saved card, date chip"]
    S --> E["Edit: text, date, sharing"]
    S --> R["Delete: removes text, shares and linked readings"]
    S --> CH["Chips: Shared with Ravi · Shared with Dr. Rao · Only me · Added to vitals"]
```

## 8. Patient: doctor visit

```mermaid
flowchart TD
    A["Doctor visit"] --> B{"Upcoming visit?"}
    B -- Yes --> C["Confirmed · Video call<br/>Thu 4 Dec, 11:00 AM · Dr. Meera Rao"]
    C --> J["Join call (opens 10 minutes before)"]
    C --> CT["Change time → cancel and pick a new slot"]
    C --> W["What the doctor will see (read-only list of shared items)"]
    W --> RV["Stop sharing → packet revoked"]
    B -- No --> S["Pick a slot"] --> P["Tick what the doctor sees<br/>medicines and doses · vitals · each note"]
    P --> PV["Preview exact records"] --> BK["Book"]
    BK -->|slot taken| S
    BK -->|records changed| PV
    BK --> RQ["Requested → Confirmed (provider)"]
```

## 9. Patient: family sharing

```mermaid
flowchart TD
    A["Family"] --> B["People who can see my records<br/>Ravi · Son · Medicines, shared notes, vitals"]
    B --> C["Change → stop sharing"]
    A --> D["Invite family"] --> E["Email · relationship · what they can see<br/>medicines (doses+schedule) · shared notes · vitals"]
    E --> F["Invitation link (single use, expires in 7 days)"]
    F --> G["Family signs in and accepts"] --> B
```

## 10. Patient: get help

```mermaid
flowchart TD
    A["Home → Get help, or say help"] --> B{"Help contact set up?"}
    B -- No --> N["Call 112 · add a contact in Settings"]
    B -- Yes --> C["Calling Ravi (son) in 5… 4… (Cancel · Call now)"]
    C -->|Cancel before dispatch| X["Canceled"]
    C -->|Call now or countdown ends| D["Dispatching"]
    D --> E{"Provider receipt"}
    E -- connected --> F["Ravi was called"]
    E -- failed --> G["Could not reach Ravi · Call 112 / call directly"]
    E -- unknown --> H["Not confirmed · direct call options stay visible"]
```

## 11. Patient: settings

```mermaid
flowchart LR
    A["Settings"] --> L["Language: English · हिन्दी · తెలుగు"]
    A --> T["Text size: Large · Larger · Largest"]
    A --> S["Voice speed: Slow · Normal"]
    A --> R["Medicine reminders on/off"]
    A --> C["Help contact (name · masked phone)"]
    L & T & S & R --> P["PATCH /v2/me/preferences → page re-renders"]
```

## 12. Family member

```mermaid
flowchart TD
    A["Ravi signs in"] --> B["People you care for<br/>Kamala Devi · Mother · updated 8:10 PM<br/>2 taken · 1 due now · 1 later"]
    B --> C["Open"]
    C --> D["Today (needs doses scope)<br/>Recorded by Kamala · Not recorded yet → Call Kamala"]
    C --> E["Last 7 days 4/4 … No entry … 2/4 so far"]
    C --> F["Shared note (needs notes scope and note shared)"]
    C --> G["Health this week (needs vitals scope)<br/>82% · BP 128/82 · Sugar 118"]
    D & E & F & G -->|grant revoked| R["Not found: access ended"]
```

## 13. Clinician

```mermaid
sequenceDiagram
    actor Dr as Dr. Meera Rao
    participant UI as Visits
    participant API as FastAPI
    participant DB as PostgreSQL
    Dr->>UI: Sign in
    UI->>API: GET /v2/clinician/visits
    API->>DB: mm.clinician_visits() (own provider only)
    DB-->>API: 11:00 Kamala Devi, 68 · Confirmed · 3 records<br/>12:15 Lakshmi Iyer · Requested
    Dr->>UI: Open Kamala
    UI->>API: GET /v2/visits/{id}/packet
    API->>DB: RLS: verified clinician, confirmed, packet live, not revoked
    alt Allowed
        DB-->>API: Snapshot approved at booking
        API-->>UI: Medicines (reviewed prescription) · notes (patient-reported) · dashboard
    else Requested or revoked
        API-->>UI: 404
        UI-->>Dr: "Records appear once the visit is confirmed"
    end
```

## 14. Voice query, clarification, confirmation, and undo

```mermaid
sequenceDiagram
    actor Patient
    participant UI as Next.js
    participant API as Python API
    participant AI as OpenAI
    participant DB as PostgreSQL

    Patient->>UI: Tap to speak, ask or report, tap Done
    UI->>API: Audio or text with session and locale
    opt Audio supplied
        API->>AI: Bounded recording for transcription
        AI-->>API: Transcript or failure
    end
    opt Intent needs model interpretation
        API->>AI: Minimal text and structured intent schema
        AI-->>API: Proposed intent and entities
    end
    API->>DB: Read authorized schedule or note candidates
    alt No usable recording or ambiguous match
        API-->>UI: Show retry or read out concrete choices
        Patient->>UI: Correct the name or time
        UI->>API: Clarification with proposal reference
        API->>DB: Resolve the updated target within scope
    end
    alt Read-only question
        API-->>UI: Reply text from verified rows
    else Write with exact target
        API-->>UI: Preview and short-lived proposal
        Patient->>UI: Confirm by speech or touch
        UI->>API: Proposal ID with request key
        API->>DB: Lock and recheck scope, revision and expiry
        DB-->>API: Committed result or stale state
        API-->>UI: Actual outcome, plus Undo on success
    end
    opt Speech available
        UI->>API: Request speech separately
        API->>AI: Synthesize reply
        API-->>UI: Stream audio with Replay control
    end
```

## 15. Prescription review and reminder delivery

```mermaid
flowchart TD
    A["Upload a prescription or enter it manually"] --> B{"Use image extraction?"}
    B -- Yes --> C["Bounded encrypted draft and OCR job"]
    C --> D["Python worker extracts candidate schedule"]
    D --> E{"Extraction usable?"}
    E -- No --> F["Ask for clearer photo or manual entry"]
    E -- Yes --> G["Review editable cards and uncertain fields"]
    B -- No --> G
    F --> G
    G --> H["Patient approves the exact schedule"]
    H --> I["Publish version and outbox row atomically"]
    I --> J["Generate occurrences and reminder jobs"]
    J --> K{"Current version and valid channel consent?"}
    K -- Yes --> L["Deliver minimal reminder and store outcome"]
    K -- No --> M["Suppress stale or unauthorized reminder"]
```

## 16. Graph RAG publication and query

```mermaid
flowchart TB
    subgraph Publish["Publication pipeline"]
        A["Reviewed app guidance"] --> B["Version, chunk and link"]
        B --> C["Embed chunks in pgvector"]
        B --> D["Project relationships into Apache AGE"]
        C --> E["Verify coverage and publish version"]
        D --> E
    end
    subgraph Serve["Request pipeline"]
        F["User asks an app guidance question"] --> G["Map to an allowed generic query"]
        G --> H["Top five vector candidates"]
        H --> I["Expand one graph hop"]
        I --> J["Rank and verify active sources"]
        J --> K["Cite up to three sources or say none found"]
        H -. Provider unavailable .-> L["Keyword and canonical edge fallback"]
        I -. Graph unavailable .-> L
        L --> J
    end
    E --> H
```

## 17. Family access and doctor preparation

```mermaid
flowchart TD
    P["Authenticated patient"] --> W{"Choose who to share with"}
    W -- Family --> S["Choose family member and scopes"]
    S --> I["Send expiring, recipient-bound invitation"]
    I --> A["Family signs in and accepts"]
    A --> F["Authorize each dashboard read"]
    F --> G["Show allowed history and selected notes"]
    G --> R["Revocation blocks future reads"]
    W -- Clinician --> T["Pick a consultation slot"]
    T --> U["Preview and consent to specific records"]
    U --> X{"Slot and selected revisions still current?"}
    X -- No --> T
    X -- Yes --> Y["Reserve slot and request provider booking"]
    Y --> Z{"Provider outcome"}
    Z -- Confirmed --> C["Confirm visit and make packet available"]
    Z -- Failed --> N["Release slot and show retry or alternatives"]
    Z -- Unknown --> Q["Show pending and reconcile"]
```

## 18. Urgent help

```mermaid
flowchart TD
    A["Tap Get help or clearly ask to call"] --> B["Show direct native call option"]
    B --> C{"Use configured automatic contact?"}
    C -- No --> D["Open native dialer when user chooses"]
    C -- Yes --> E["Read recipient aloud and show Cancel countdown"]
    E --> F{"Cancellation before dispatch claim?"}
    F -- Yes --> G["Canceled"]
    F -- No --> H["Dispatch through approved relay or demo simulator"]
    H --> I{"Verified provider outcome"}
    I -- Connected --> J["Show connected and identify recipient"]
    I -- Failed --> K["Show failure and direct call options"]
    I -- Unknown --> L["Show unconfirmed and keep native options visible"]
```

A device or browser can fail to place a native call. Opening the dialer is therefore a separate outcome from receiving a verified connection receipt.
