[arguLab](README.md) / [Changelog](CHANGELOG.md) / [Version record](VERSIONING.md)

# From one debate to a practice platform.

**Release: v5.0.5**

![Milestones from the first MindForge debate to arguLab web releases from GitHub.](docs/assets/release-map.svg)

The first prototype scored a debate transcript. By September, users could return to a saved session from another browser. In December the team asked a different question. Could a spare Android phone serve those same conversations and recover them after a network interruption?

The early references below identify private source commits. The [version record](VERSIONING.md) explains which milestones were reconstructed and where the public tags begin.

<details>
<summary><strong>Open the date and milestone index</strong></summary>

| Stage                                        | Period            | Significant change                                                                                           |
| -------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------ |
| v1.0.0 — initial MindForge prototype         | 1–4 August 2026   | App shell, dashboard and debate flow, followed by real transcript scoring.                                   |
| v2.0.0 — expanded practice platform          | 5–30 August 2026  | Training hub, multiple modes, structured reviews, shared navigation and moderated group discussion.          |
| v2.0.1 — complete practice workflows         | 12 September 2026 | Resumable history, first-party accounts, real progress, local recording, exports and automated verification. |
| Deployment and ArguLab transition            | 12 September 2026 | Separate frontend/API deployment, hosted PostgreSQL, verified database TLS and the ArguLab name.             |
| Modular workspaces and speech                | 19 September 2026 | Clear ownership of frontend/backend/shared code, opt-in transcription, read-aloud and fictional demo data.   |
| v3.0.1 — privacy and accessibility           | 19 September 2026 | Policies, adult/terms acknowledgements, account export/deletion and accessibility improvements.              |
| Logo refresh                                 | 19 September 2026 | New brain-and-speech-bubble logo supplied for the current app.                                               |
| v3.0.2 — API routing and release maintenance | 26 September 2026 | Explicit API groups, shared paths, error/quota fixes, version checks and task-by-task AI documentation.      |
| v3.0.3 — resource efficiency                 | 22 November 2026  | Neon migration, fewer autosaves and SQL reads, cursor history, bounded AI recovery and leaner CI.            |
| [v4.0.0 · Studio](docs/releases/4.0.0.md) | 26 December 2026 | A Galaxy A51 hosts the API and PostgreSQL. |
| [v4.0.1 · Recovery](docs/releases/4.0.1.md) | 28 December 2026 | A Cloudflare standby accepts saves and verifies recovery. |
| [v5.0.0 · Studio dashboard](docs/releases/5.0.0.md) | 1 January 2027 | Session-first overview, top bar, Paper theme and activity history. |
| [v5.0.1 · AI roles](docs/releases/5.0.1.md) | 1 January 2027 | Separate models for practice and feedback. |
| [v5.0.2 · Open signup](docs/releases/5.0.2.md) | 1 January 2027 | Email registration for adults while the phone is online. |
| [v5.0.3 · Web releases](docs/releases/5.0.3.md) | 1 January 2027 | Netlify follows the private application’s `main` branch. |
| [v5.0.4 · Google sign-in](docs/releases/5.0.4.md) | 1 January 2027 | Optional Google sign-in and linking for existing members. |
| [v5.0.5 · Personal Groq keys](docs/releases/5.0.5.md) | 1 January 2027 | Optional browser-specific Groq credentials for text practice on the phone and backup. |

</details>

## 1. v1.0.0 — MindForge takes shape

The project began from a TanStack-based template on 1 August. By 4 August, the first MindForge implementation brought together landing, account, dashboard, debate and result screens. Early interface data and placeholder behavior established the product's shape.

The important next step was connecting the debate experience to an AI conversation flow and scoring actual transcripts, giving the result screen something grounded in the user's session.

<details>
<summary><strong>Source milestones for this stage</strong></summary>

- `b90d714` — **Implemented MindForge app**, 4 August: the first integrated interface and debate-oriented product structure.
- `2023593` — **Added real transcript scoring**, 4 August: server-side conversation/scoring integration and transcript-based results.

</details>

## 2. v2.0.0 — from debate app to practice platform

The pre-v2.0.1 application expanded beyond one debate screen. A training hub and reusable session interface supported different conversation formats; Observer Mode added discussion analysis. Thinking View and configurable scoring profiles made the review experience more structured.

A shared application shell consolidated navigation and added dedicated module and progress screens. Group discussion developed into a moderated simulation with distinct AI participants. The late-August implementation checkpoint brought that accumulated work into the main development history.

This stage established the breadth of the product, while later work was still needed for reliable account persistence, honest progress calculations, end-to-end recovery and production deployment.

<details>
<summary><strong>Source milestones for this stage</strong></summary>

- `c47a346` — **Added AI training modes & hub**, 5 August: reusable sessions, training routes, Observer Mode and shared evaluation.
- `442331c` — **Added thinking-view & scoring**, 6 August: argument-analysis UI and preset/custom evaluation profiles.
- `5f84b82` — **Refactored app into shared shell**, 8 August: consistent navigation, module pages and progress/settings screens.
- `8ad9507` — **Added AI moderator & cast**, 11 August: more developed participant and moderator behavior in group discussion.
- `fedb5c5` — **Update MindForge implementation**, 30 August: consolidated implementation checkpoint before the next major completion pass.

</details>

## 3. v2.0.1 — dependable end-to-end practice

The explicitly named v2.0.1 commit on 12 September completed and hardened the practice workflows. Nine modes gained contextual sessions, resumable history and richer reviews. Progress, achievements and leaderboard totals were derived from actual saved activity, with account ownership and completion checks.

Better Auth replaced the earlier Supabase-dependent account integration. At this point the portable server used SQLite; hosted PostgreSQL arrived in the next deployment stage. Guest practice remained available, with separate browser/account histories. Google sign-in integration and recovery configuration were prepared without claiming external provider setup was finished.

This release also added local recording with playback/download, report and JSON exports, request limits, safe provider errors, test coverage, CI and portable deployment instructions. Recording was local at this stage; transcription and read-aloud came later. The visual style moved toward a restrained charcoal-and-green workspace with self-hosted fonts and improved sidebar behavior.

Selected evidence: `1e7ebb4` — **MindForge v 2.0.1**, 12 September. Its implementation record documents the completed workflows and the limitations that still remained.

## 4. Separate deployment and the ArguLab name

The application was then adapted for a static frontend on Netlify and a separate Fastify API on Render. PostgreSQL hosted by Supabase replaced production SQLite while Better Auth continued to manage accounts on the backend.

The split added a same-origin account proxy, a direct API path for AI streaming, database persistence/import checks and compatible frontend dependencies. Verified TLS secured the hosted database connection. The public-facing name became ArguLab, with documentation for the actual deployment; compatibility identifiers were retained to preserve existing accounts and history.

<details>
<summary><strong>Source milestones for this stage</strong></summary>

- `238e48d` — **Split deployment on main and fix Vite dependency compatibility**, 12 September.
- `0c936c8` — **Configure verified Supabase TLS in backend deployment**, 12 September.
- `9b4cfc8` — **Rename app to ArguLab and document setup and deployment**, 12 September.

</details>

## 5. Clearer workspaces, optional speech and demonstration data

On 19 September, frontend, backend and shared contracts became explicit workspaces with separate manifests and TypeScript configurations. Features and backend modules were grouped by responsibility, duplicated helpers were consolidated, and stale files were removed from the active source layout.

Audio gained optional Groq transcription into an editable draft and browser read-aloud, with separate speech quotas. Uploading requires an explicit transcription action. An idempotent demonstration seed added 18 fictional sessions across all nine modes, with credentials kept out of published files.

Selected evidence: `c99d4a4` — **Separate application workspaces and add speech practice and demo data**, 19 September. This was the major engineering step immediately before v3.0.1; the source history does not tag it as a separate v3.0.0 release.

## 6. v3.0.1 — privacy and accessibility

The v3.0.1 release added public privacy, terms, refund, cookie, accessibility and license pages, together with an essential-storage notice. Registration and AI practice require adult/terms acknowledgements. Users can export account data and permanently delete an account with authenticated ownership checks and session revocation.

The release reduced unnecessary authentication metadata, clarified optional audio transfers, included font/icon licenses, removed unsupported promotional claims, and improved contrast, focus behavior and small-screen dialogs. No payment, marketing, analytics or parental-consent service was introduced. Public operator/contact details were deferred by the collaborators.

The release validation recorded 47 unit/integration tests and 21 browser tests, plus persistence, import, build, type, accessibility and credential checks. Netlify and Render deployments and existing demo history were checked. These are engineering results, not guarantees of legal compliance, complete accessibility or uninterrupted availability.

Selected evidence: `48c68ef` — **ArguLab v3.0.1**, 19 September; annotated source tag **`v3.0.1`**.

## 7. Current branding — logo refresh

The following **logo change** commit (`1bfc8fe`, 19 September) supplied the new brain-and-speech-bubble artwork and updated the site's favicon asset. The public documentation uses that supplied image. The app version remained 3.0.1 at that point; the branding commit did not create another version tag.

## 8. API routing — ArguLab v3.0.2

Source commit `46c4df3` reorganized the API into explicit route groups, with one URL contract shared by frontend and backend. Account, practice, community, privacy, AI and speech handlers keep separate responsibilities. Unknown AI endpoints no longer spend AI quota, malformed review JSON returns 400 and unsupported methods return 405.

The routing upgrade passed 58 backend/integration tests and 21 browser tests, including authentication, persistence, privacy, request limits and streaming cleanup. The release records 3.0.2 consistently in package manifests, the runtime health endpoint, documentation and tags. It adds an AI task guide and repeatable version preparation/check commands, while preserving the existing hosting and model configuration.

[Read the v3.0.2 release notes](docs/releases/3.0.2.md) · [AI task guide](docs/ai/README.md) · [Changelog](CHANGELOG.md)

## 9. Hosted PostgreSQL — ArguLab v3.0.3

Production PostgreSQL moved to Neon with verified account/history transfer. Source commits `dc2af9c` and `5462f76` record the migration tooling and the first resource pass. Ordinary cloud autosaves became 30-second checkpoints while local drafts, completion, ownership checks and offline recovery remained intact. SQL reads were combined and targeted indexes reduced expiry/community query work.

The v3.0.3 release adds compatible cursor pagination, reuse of unchanged validated local history, bounded recovery for generated-JSON failures, and a stable evaluation rubric prefix. CI cancels obsolete work, caches registry packages and keeps failure artifacts for a bounded time. Ten relevant ECC guides inform implementation and verification; model defaults, nine practice modes and account boundaries remain intact.

[Read the v3.0.3 release notes](docs/releases/3.0.3.md).

## 10. v4.0.0 · A phone takes over the server role

![A Galaxy A51 running the Studio pilot in Termux.](docs/assets/studio.svg)

Studio began as an independent pilot on a Samsung Galaxy A51. Netlify still served a web interface. Instead of sending account requests to Render, Studio routed them through a Cloudflare Worker and a tunnel opened by the phone. PostgreSQL ran alongside Fastify in Termux. A developer could shut down the laptop and still save a debate from another device.

The first checks on 26 December covered an invited account, saved practice, a streamed AI response and transcription. The phone depended on Wi-Fi, power and Android background services. [Read the phone architecture notes](docs/releases/4.0.0.md).

## 11. v4.0.1 · Practice through a disconnection

On 27 December the interface could load while the API returned HTTP 503. Manual recovery brought PostgreSQL and the tunnel back online. That gap between a reachable page and a usable session shaped the next change.

![An encrypted backup accepts edits until the phone confirms the changes.](docs/assets/fallback.svg)

The standby began with a small copy of each member’s latest session. During an outage it kept every edited session until the phone acknowledged the changes. On 28 December a controlled tunnel pause exercised the full sequence. Two original sessions and two new ones reached PostgreSQL by 44 seconds from the start. The temporary login ended and the standby returned to a single latest session.

[View the outage screenshots and limitations](docs/STUDIO.md#the-outage-drill) · [Read the v4.0.1 notes](docs/releases/4.0.1.md)

## 12. v5.0.0 · Return to the conversation

Studio became the primary project. The [updated dashboard](docs/releases/5.0.0.md) places the latest unfinished conversation above the activity line and recent history on mobile. Its top bar leaves space for connection updates during recovery. Learners can open a day or week on the activity line to inspect the sessions that counted.

## One live app

On 1 January 2027, Studio became [arguLab](https://argulab.netlify.app). The original Netlify deployment and Render API were taken offline. The phone kept its accounts, saved practices and automatic Cloudflare backup. The previous Neon database remained separate. No legacy accounts were imported.

## 13. v5.0.1 · Two tasks, two models

In Observer Mode a learner reads a simulated discussion, then answers questions about the participants. Groq’s GPT-OSS 20B generates the discussion and GPT-OSS 120B assesses the learner’s analysis. The same division applies to live conversation and final review. Both the phone and the backup select the model by task. [Read the release notes](docs/releases/5.0.1.md).

## 14. v5.0.2 · Open email signup

The [registration form](docs/releases/5.0.2.md) stopped asking for an invitation code. Adults can create an account while the phone is online after confirming their age and accepting the Terms.

## 15. v5.0.3 · Web releases from GitHub

The existing Netlify project began following the private application’s `main` branch. Only the web build goes to the site. The public guide keeps its own release history. When [v5.0.3](docs/releases/5.0.3.md) was prepared, both the dashboard and gateway still reported v5.0.2. The gateway continued to route requests to the Galaxy A51 with automatic backup.

## 16. v5.0.4 · Google sign-in

When Google sign-in is enabled, adults can register with Google or email without an invitation. Existing members can connect Google in Profile using their current email address. [Read the release notes](docs/releases/5.0.4.md).

## 17. v5.0.5 · A personal Groq quota

The model split in v5.0.1 let arguLab choose a model independently of whose key pays for a request. In [v5.0.5](docs/releases/5.0.5.md), members can connect one Groq key in their browser for chat and reviews. The phone and cloud backup can use it without adding personal credentials to either database. Speech transcription stays on the shared configuration.

[Back to arguLab](README.md) · [All changes](CHANGELOG.md) · [Version record](VERSIONING.md)
