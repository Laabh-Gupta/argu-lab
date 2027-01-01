[arguLab](../README.md) / Engineering · [Phone guide](STUDIO.md) · [Test evidence](#recorded-verification)

# How arguLab runs a practice session

**Release: v5.0.5**

The browser collects an answer, Groq generates a response and the phone saves completed turns. When the phone disconnects, a Cloudflare Worker can keep the practice going.

## The dashboard

The v5.0.0 browser interface uses the existing history and review records. A local calendar day determines which completed sessions appear on the line and in the matching history view. The interface can display cached practice while the account history refreshes. It distinguishes an empty account from a failed lookup.

## The phone and cloud request paths

![arguLab routes signed account requests and token-authorized model requests through a Cloudflare Worker to the Galaxy A51.](assets/request-paths.svg)

| Layer | What runs there |
| --- | --- |
| Web app | Netlify serves the React, TypeScript and Vite app with TanStack Router. |
| API | A Cloudflare Worker routes requests through a private tunnel to Fastify on Android. |
| Authentication | Email registration for adults who accept the Terms, account sign-in and short-lived practice tokens. |
| Full history | PostgreSQL runs on the Galaxy A51 through a local socket. |
| AI | The phone and backup share Groq task selection, validation and output handling. |
| Outage | An encrypted standby retains the latest saved session and queues new changes. |

The frontend, backend and shared TypeScript contracts have distinct responsibilities. The browser requests a practice token through the account route. Streaming uses that short-lived token on a separate route. Server-side handlers enforce quotas, validate inputs and check record ownership.

## How a web update reaches the site

Netlify tracks the application’s `main` branch on GitHub. A successful production deployment publishes only the built website. Changes to this public guide do not deploy the app. Netlify continues to sign account requests, and the gateway and Galaxy A51 have separate release steps.

Check the dashboard footer for the browser build and [service status](https://argulab.netlify.app/api/health) for the gateway version and mode. A source tag can be newer than either. [Read the v5.0.3 release record](releases/5.0.3.md).

## One writer during recovery

![arguLab keeps the backup in charge of saves until the phone verifies recovery.](assets/fallback.svg)

A SQLite-backed Durable Object coordinates fallback. While the phone is healthy, its PostgreSQL database stores every session and the standby holds a reduced encrypted copy. A browser can keep its draft and retry its last unconfirmed complete turn. Neither a timer tick nor a partial model stream creates a checkpoint.

When the phone disconnects, the standby holds each changed session until the phone confirms it. A background alarm drives recovery independently of the browser. The standby accepts new writes during that process. It checks receipts, preserves conflicting newer work and observes history resets before it hands control back. An interrupted AI request that may already have reached the provider is never automatically resubmitted to the backup.

[Inspect the outage drill](STUDIO.md#the-outage-drill) · [See what the encrypted copy contains](PRIVACY_AND_ACCESSIBILITY.md)

## Personalized training engine

Consider a debate review that flags an unsupported claim. The learner can replay the topic, add a specific source and compare the next review. arguLab uses prior results for adaptive difficulty. The current topic, mode, role, transcript and response preferences also shape the conversation.

A separate MindForge prototype explored carrying summaries, skill trends and earlier weaknesses into future prompts. That prototype is private. The broader context workflow is a design direction. The verified behavior here covers adaptive difficulty and saved reviews. The project uses hosted models without training new model weights.

## AI and speech

| Action | Default implementation |
| --- | --- |
| conversation and exercises | Groq `openai/gpt-oss-20b` streams live turns, suggests extempore topics and creates Observer exercises. |
| reviews and coaching | Groq `openai/gpt-oss-120b` evaluates transcripts, scores written analysis and generates moderator verdicts and Thinking View explanations. |
| Explicit **Transcribe** action | `whisper-large-v3-turbo` returns editable text |
| **Listen** | Browser speech synthesis |

After checking an account’s practice token, each server binds the verified member to a credential lookup. Optional personal credentials are bound to the signed-in account and browser. Chat and reviews use a separate short-lived token when a key is connected. A rejected key never triggers a retry with the shared key. The server still chooses each model and handles transcription separately.

The [AI guide](ai/README.md) covers role simulation, resource limits and retry behavior. The [practice guide](../FEATURES.md) gives examples across all nine rooms.

## Recorded verification

| Release | Checks recorded for that milestone |
| --- | --- |
| v3.0.1 | 47 application and 21 browser tests |
| [v3.0.2](releases/3.0.2.md) | 58 application, 21 browser and 4 release tests |
| [v3.0.3](releases/3.0.3.md) | 90 application, 35 browser and 4 release tests |
| [v4.0.0](releases/4.0.0.md) | 90 application and 6 gateway tests, plus phone service and invited-account checks |
| [v4.0.1](releases/4.0.1.md) | 92 application, 40 browser, 4 release and 13 gateway and recovery tests, plus a controlled tunnel interruption |
| [v5.0.0](releases/5.0.0.md) | 92 application and 42 Chromium tests, plus restart, import, migration and query checks for the hosted app |
| [v5.0.1](releases/5.0.1.md) | 106 application tests, 16 Worker and gateway tests, 47 Chromium workflows and 4 release checks. The simulated outage covers both model roles. |
| [v5.0.2](releases/5.0.2.md) | 106 application tests, 17 phone, gateway and recovery tests and 47 Chromium workflows. The team checked open signup and sign-in with a temporary account. |
| [v5.0.3](releases/5.0.3.md) | 106 application tests, 47 Chromium workflows, 17 phone and gateway tests and four release checks. Desktop and mobile checks distinguished the staged v5.0.3 site from the live v5.0.2 dashboard. |
| [v5.0.4](releases/5.0.4.md) | Simulated Google registration, sign-in and linking, consent checks, cancellation and standby login continuity. |
| [v5.0.5](releases/5.0.5.md) | 117 application tests, 25 phone and gateway tests, 53 Chromium tests and 5 release checks. Includes key validation, account isolation, replacement across tabs, removal, sign-out and recovery with or without shared backup AI. |

The counts belong to different runs. They document functional checks and say nothing about maximum user capacity. A full Android restart remains a separate test.

[Phone architecture](STUDIO.md) · [Privacy and accessibility](PRIVACY_AND_ACCESSIBILITY.md) · [Project history](../PROJECT_HISTORY.md) · [Publication scope](../NOTICE.md)
