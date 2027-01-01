[arguLab](README.md) / [Project story](PROJECT_HISTORY.md) / [Version record](VERSIONING.md)

# arguLab changelog

**Release: v5.0.5**

![arguLab milestones through January 2027.](docs/assets/release-map.svg)

[arguLab](https://argulab.netlify.app) is the only live app. The previous hosted deployment is retired. Older entries describe the systems and names in use at the time. Payments remain unassigned to a release.

## [5.0.5] — 2027-01-01

- Added a dismissible prompt and a guided **API keys** page in the profile menu and Settings.
- One personal Groq key covers chat and review on the phone and cloud backup. Model assignments and Whisper transcription stay the same.
- Added model checks, masked entry, replacement and removal. The encrypted cookie is specific to this browser and account. Sign-out clears it. Open tabs refresh their practice access after changes.
- Kept keys out of saved sessions, exports and recovery data. A provider rejection never falls back to the shared key.

[Release notes and web availability](docs/releases/5.0.5.md)

## [5.0.4] — 2027-01-01

- Added Google sign-in, registration and explicit same-email linking from Profile. New accounts require age and Terms confirmation.
- Kept existing history for linked accounts. During an outage, new Google sign-ins wait for the phone while email sign-in and active sessions can use automatic backup.

[Release notes](docs/releases/5.0.4.md)

## [5.0.3] — 2027-01-01

- Connected the existing Netlify site to the private application’s `main` branch through the GitHub App. Only the built web interface is published. Account requests still use the signed proxy.
- Recorded the source and guide release separately from the live builds. The dashboard and gateway both showed v5.0.2 at the release check. The phone was serving requests with automatic backup.
- Added the [v5.0.2 signup notes](docs/releases/5.0.2.md) to the public guide.

[Release notes and version checks](docs/releases/5.0.3.md)

## [5.0.2] — 2027-01-01

- Opened [email signup](https://argulab.netlify.app/signup) to adults while the phone is online. Removed the invitation code from the form, gateway and account API.
- Kept age and Terms confirmation, existing accounts, practice limits and temporary sign-in during outages.

[Release notes](docs/releases/5.0.2.md)

## [5.0.1] — 2027-01-01

- Moved live practice, extempore topics and Observer Mode exercises to Groq’s GPT-OSS 20B by default.
- Kept the 15-dimension review, Observer analysis, group discussion verdict and Thinking View on GPT-OSS 120B. Saved scores and weighting rules stay the same.
- Shared model selection across the Galaxy A51 and Cloudflare backup. Each verified member’s request resolves its own credential. The app supplies the key. Personal key entry and storage remain future work.
- Preserved Whisper transcription, browser read-aloud, practice limits and automatic recovery.
- Recorded the move to one invite-only app at [argulab.netlify.app](https://argulab.netlify.app). The original Render and Neon deployment has retired.

[Release notes](docs/releases/5.0.1.md) · [AI task guide](docs/ai/README.md)

## [5.0.0] — 2027-01-01

- [arguLab v5.0.0](docs/releases/5.0.0.md) opens with the current session and a serif topic. The top bar includes room search, history, progress and a theme button that displays the current palette.
- Paper is the default. Light, Dark and System are available. The activity line links each day or week to the matching practice history.
- The dashboard added room and status filters and a daily goal editor. Each device kept its theme preference. The phone app kept its own accounts and backup service. The data model, scoring rules and practice rooms stayed the same. [Release notes and screenshots](docs/releases/5.0.0.md)
- The web release keeps invitation-only registration, local drafts, queued replies and the signed phone and cloud connection. The phone API has its own deployment version.

## [4.0.1] — 2026-12-28

- Added automatic fallback to a Cloudflare Durable Object with encrypted SQLite records for each member’s latest saved session and sign-in information.
- Enabled temporary sign-in for existing email accounts and optional backup AI through the same Groq provider.
- Kept every session changed on standby until the phone verified recovery. Preserved conflicting newer work and honored confirmed account deletions and history clears.
- Kept drafts in the browser and removed server writes triggered only by the timer. Added visible backup, limited service and recovery states.

[Release notes](docs/releases/4.0.1.md) · [Outage drill and screenshots](docs/STUDIO.md#the-outage-drill)

## [4.0.0] — 2026-12-26

- Introduced Studio on a Galaxy A51 running Node.js, Fastify and PostgreSQL in Termux.
- Routed signed account requests and token-based AI requests through a Cloudflare Worker and a private outbound tunnel.
- Added service recovery checks and verified invited sign-in, saved history, streaming and transcription.

[Release notes](docs/releases/4.0.0.md) · [Follow one turn](docs/STUDIO.md#follow-one-turn)

## [3.0.3] — 2026-11-22

- Migrated production PostgreSQL to Neon while preserving the practice interface and Better Auth account model.
- Added a preview-first database transfer that preserves accounts and practice history and refuses an occupied target.
- Added verified connection checks, clearer startup diagnostics and database migration regression coverage.
- Reduced timer-driven cloud saves to 30-second checkpoints while keeping prompt local drafts, immediate turn/completion saves, ownership and recovery safeguards.
- Combined history/reset and owner/reset SQL reads, coalesced bounded quota cleanup and added targeted resource indexes.
- Added compatible cursor pagination and end-of-history metadata; retained offset support for existing clients.
- Reused validated local history while its stored bytes are unchanged, preserving validation and merge behavior after external edits.
- Narrowed structured-output recovery to generated-JSON failures; permanent provider errors no longer trigger a second generation. Preserved model defaults, rubric and full transcripts.
- Added stale-run cancellation, registry-package caching, bounded CI/artifact retention and expanded isolated resource/AI/browser regression checks.
- Applied ten relevant ECC guides and recorded their source provenance and concrete effects.
- Connected footer, policy subtitles and refund-page release text to the generated app version while preserving the independent policy-consent date.

[Full v3.0.3 release notes](docs/releases/3.0.3.md)

## [3.0.2] — 2026-09-26

- Replaced the catch-all API dispatcher with explicit route groups and a shared frontend/backend URL contract.
- Preserved account ownership, authentication, streaming, speech limits and the existing Netlify/Render deployment.
- Stopped unknown AI URLs and unsupported methods consuming AI quota; malformed review JSON now returns a client error.
- Added HTTP routing and streaming regression coverage: 58 backend/integration tests and 21 browser tests passed for the routing implementation.
- Added a task-by-task AI guide, synchronized package versions, a release check in CI, four release-tool regression tests and documented release preparation.
- Updated both repositories' current guides and graphics to v3.0.2. Historical release notes retain their original version and date.

[Full v3.0.2 release notes](docs/releases/3.0.2.md)

## [3.0.1] — 2026-09-19

Privacy and policy pages, essential-storage disclosure, adult/terms acknowledgements, account export/deletion and accessibility improvements. Source release: `48c68ef`. The following branding/documentation updates retained this app version.

## [2.0.1] — 2026-09-12

Resumable practice, first-party accounts, actual activity-based progress, local recording, exports and automated verification. Source release: `1e7ebb4`.

## [2.0.0] — retrospective August 2026 milestone

Expanded training modes, Thinking View, scoring profiles, shared navigation and simulated group discussion. The consolidated `fedb5c5` snapshot from 30 August represents this stage; the original history did not contain a v2.0.0 tag.

## [1.0.0] — retrospective August 2026 milestone

The initial MindForge debate experience and real transcript scoring. The `2023593` snapshot from 4 August represents this stage; the original history did not contain a v1.0.0 tag.
