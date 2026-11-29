# MediMantra documentation

One set of documents describing the application as it is built and deployed today.
Start with the [project README](../README.md) for the live link, the screenshots and a
short tour; come here for the design in depth.

```
docs/
├── README.md              this index
├── product/
│   ├── overview.md        the problem, users, scope and requirements
│   ├── status.md          what is built, where it lives, verification results
│   └── changelog.md       the "Glass" revamp: decisions, mapping, demo data
├── architecture/
│   ├── overview.md        high-level design
│   ├── detailed-design.md low-level design
│   └── flows.md           user journeys, then the transaction rules behind them
├── operations/
│   ├── delivery.md        build stages, rollout, runbooks
│   ├── twilio.md          calling through Twilio
│   └── amazon-connect.md  calling through Amazon Connect
├── diagrams/              the one-page system design
└── screenshots/app/       the frames used in the project README
```

## Product

| Document | What it covers |
| --- | --- |
| [Overview](product/overview.md) | The problem, the users and their settings, scope and non-goals, and the product requirements |
| [Status](product/status.md) | What is built, which module each capability lives in, and the test and live verification results |
| [Changelog](product/changelog.md) | The work breakdown for the current "Glass" revamp: decisions, screen-by-screen mapping, demo data and verification |

## Architecture

| Document | What it covers |
| --- | --- |
| [High-level design](architecture/overview.md) | Context and containers, the screen-to-API map, backend modules, the consent model, the design system, deployment, service and trust boundaries, and the capacity plan |
| [Low-level design](architecture/detailed-design.md) | Module map and request path, backend and frontend class diagrams, the data model, the API contract, the reading parser, state machines, the rules for state changes and retries, caching and request limits, and error codes |
| [User and transaction flows](architecture/flows.md) | Sections 1–13 follow every journey through the screens by role, with failure paths. Sections 14–18 go a level down, to the transaction rules behind voice confirmation, prescription publication, Graph RAG, booking and urgent help |

## Operations

| Document | What it covers |
| --- | --- |
| [Delivery and operations](operations/delivery.md) | Build stages and exit criteria, data pipelines, rollout, verification and runbooks |
| [Calling through Twilio](operations/twilio.md) | Browser calls with no phone, and alert calls through Twilio: setup, security and troubleshooting |
| [Calling through Amazon Connect](operations/amazon-connect.md) | The same through Amazon Connect: flows, IAM and setup steps |

## Diagrams and screenshots

[`diagrams/system-design.png`](diagrams/system-design.png) is the one-page system design shown
in the project README. The diagrams inside the documents are Mermaid, so they stay editable and
render on GitHub.

[`screenshots/app/`](screenshots/app/) holds the frames used in the project README — the live
deployment, 1440 × 900, one browser session per sign-in profile.

## A note on history

These documents were previously split into a `revamp/` set (the architecture baseline) and a
`v3/` set (the changes layered on top of it), so high-level design, low-level design and flows
each existed twice. The two have been merged per topic: each subject now has exactly one
document describing the current application, and nothing that was still accurate was dropped.
