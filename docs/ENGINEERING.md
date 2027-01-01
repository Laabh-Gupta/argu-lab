[ArguLab](../README.md) / Engineering · [Studio guide](STUDIO.md) · [Test evidence](releases/5.0.0.md)

# How ArguLab runs a practice session

**Release: v5.0.0**

A session has three jobs. The browser collects the user's response, an AI provider generates feedback, and the application saves enough state to resume the conversation. Studio changes where those jobs run.

## The hosted dashboard

The v5.0.0 browser interface uses the existing history and review records. A local calendar day determines which completed sessions appear on the line and in the matching history view. The interface can display cached practice while the account history refreshes. It distinguishes an empty account from a failed lookup.

## From hosted services to phone hosting

![Studio routes signed account requests and token-authorized model requests through a Cloudflare Worker to the Galaxy A51.](assets/request-paths.svg)

| Layer | Hosted ArguLab · v5.0.0 | Studio · v4.0.1 |
| --- | --- | --- |
| Web app | Netlify · React 19, TypeScript, Vite, TanStack Router | Separate Netlify site for invited members |
| API | Fastify on Render | Cloudflare Worker, private tunnel, Fastify on Android through Termux |
| Authentication | Better Auth, guest practice or account | Invited registration and authenticated AI practice |
| Full history | Neon PostgreSQL | PostgreSQL on the Galaxy A51 via a local socket |
| AI | Groq text generation and transcription | Same provider, with pilot-specific quotas |
| If the API is unavailable | Browser-local drafts and pending work | Encrypted standby for the latest session and new saves |

The frontend, backend and shared TypeScript contracts have distinct responsibilities. The browser requests a practice token through the account route. Streaming uses that short-lived token on a separate route. Server-side handlers enforce quotas, validate inputs and check record ownership.

## One writer during recovery

![Studio keeps the backup in charge of saves until the phone verifies recovery.](assets/fallback.svg)

A SQLite-backed Durable Object coordinates fallback. While the phone is healthy, its PostgreSQL database stores every session and the standby holds a reduced encrypted copy. A browser can keep its draft and retry its last unconfirmed complete turn. Neither a timer tick nor a partial model stream creates a checkpoint.

When the phone disconnects, the standby holds each changed session until the phone confirms it. A background alarm drives recovery independently of the browser. The standby accepts new writes during that process. It checks receipts, preserves conflicting newer work and observes history resets before it hands control back. An interrupted AI request that may already have reached the provider is never automatically resubmitted to the backup.

[Inspect the outage drill](STUDIO.md#the-outage-drill) · [See what the encrypted copy contains](PRIVACY_AND_ACCESSIBILITY.md)

## Personalized training engine

Consider a debate review that flags an unsupported claim. The learner can replay the topic, add a specific source and compare the next review. ArguLab uses prior results for adaptive difficulty. The current topic, mode, role, transcript and response preferences also shape the conversation.

A separate MindForge prototype explored carrying summaries, skill trends and earlier weaknesses into future prompts. That prototype is private. The broader context workflow is a design direction. The verified behavior here covers adaptive difficulty and saved reviews. The project uses hosted models without training new model weights.

## AI and speech

| Action | Default implementation |
| --- | --- |
| Conversation, structured reviews and exercises | Groq-hosted `openai/gpt-oss-120b` with streamed replies or validated structured results |
| Explicit **Transcribe** action | `whisper-large-v3-turbo` returns editable text |
| **Listen** | Browser speech synthesis |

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

The counts belong to different runs. They document functional checks and say nothing about maximum user capacity. A full Android restart remains a separate test.

[Studio architecture](STUDIO.md) · [Privacy and accessibility](PRIVACY_AND_ACCESSIBILITY.md) · [Project history](../PROJECT_HISTORY.md) · [Publication scope](../NOTICE.md)
