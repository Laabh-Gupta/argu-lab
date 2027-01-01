[ArguLab](../README.md) / **Data and accessibility** · [Practice guide](../FEATURES.md) · [v5.0.0 notes](releases/5.0.0.md)

# Where your practice goes

**Release: v5.0.0**

A recording, an unfinished draft and a submitted answer follow different paths. If you share a device, check what remains in that browser before you leave.

| When you… | What happens |
| --- | --- |
| Type a draft | The browser can store unfinished text locally. Another person using the same browser profile may find it. |
| Record or play back audio | The recording stays in the tab unless you download it or choose **Transcribe**. |
| Choose **Transcribe** | The service forwards the recording to Groq. ArguLab processes the upload in memory and returns editable text. You decide when to send it. |
| Ask for a reply or review | Groq receives the context needed to generate the response. Avoid sensitive personal information in prompts and recordings. |
| Choose **Listen** | Your browser or operating system selects a voice. Some voices process text remotely. |
| Join the leaderboard | Other people can see your display name and aggregate totals. Your email and transcripts stay out of the listing. |

## Studio and the original app

[Studio](STUDIO.md) is a separate, invitation-only pilot. It uses Netlify for the web interface, Cloudflare for request handling and a Samsung Galaxy A51 for the primary API and PostgreSQL database. The phone opens an outbound tunnel. Its database accepts local connections through a private socket.

![Studio sends sign-in and save requests through Netlify. AI requests reach the Worker directly with a short-lived token. The primary API and PostgreSQL run on the phone.](assets/request-paths.svg)

The original [ArguLab app](https://argulab.netlify.app) uses Netlify, Render and Neon PostgreSQL. Its guest history stays in the current browser and does not automatically merge into an account. Opening Studio does not import that history or your original account.

## What the fallback keeps

![The phone keeps the full history. An encrypted copy of the latest session supports practice during an outage. Studio checks changes before handing control back to the phone.](assets/fallback.svg)

| Stage | Where the data lives |
| --- | --- |
| **Phone connected** | PostgreSQL keeps the full history. A Cloudflare Durable Object stores encrypted records in SQLite. Each member's copy includes the latest saved session, basic profile, time of the last history reset, login fingerprints and a sealed verifier for eligible email accounts. |
| **Phone unavailable** | The backup keeps the changes to each session you edit. It can recognize an active session or issue a temporary email login for up to one hour. Older sessions may appear on a device that already cached them. |
| **Sync in progress** | The backup continues accepting saves. The phone confirms each change. A conflicting newer version is kept separately. Confirmed account deletion and history clearing take precedence. |
| **Phone restored** | Studio refreshes the latest copy and removes the temporary logins, queued changes, AI tickets and temporary counters. Sign in again if you used an outage login. |

The Worker can open encrypted records for recovery and sign-in. The stored backup does not need your raw password or a reusable phone session cookie. The most recent saved session may still be in progress. The browser keeps unsent drafts separately and can retry a pending complete turn after reconnecting.

The backup covers interruptions to the phone connection. It cannot restore an entire lost history. Full account export, clearing history, deletion, profile changes and community features require the phone. After recovery, a provider may still retain earlier database states under its backup policy.

## Account controls

- **Eligibility.** ArguLab is for adults aged 18 or older. You confirm age and accept the terms separately. The app uses self-declaration and does not ask for an identity document or date of birth.
- **Your copy.** In **Settings → Your data**, export account and practice records before clearing history or deleting your account. Keep local downloads in a private place.
- **Deletion.** Email accounts require the current password. Google-only accounts require a recent sign-in where that provider is enabled. Deletion removes active account records and revokes sessions. Downloads, other devices and provider logs or backups have separate retention.
- **Shared devices.** Wait for pending saves to finish, sign out and remove local copies you no longer need. Clearing site data too early can erase unsent work.

## Services and storage

Better Auth runs inside the application backend. Google sign-in and Resend account email depend on the configuration of each deployment. Studio uses email and an invitation for new members. The app uses essential cookies and browser storage, with no advertising, marketing analytics or session replay.

Netlify, Cloudflare and other providers receive connection metadata where they handle requests. Processing can occur outside your country. The interface bundles its components and icons and serves DM Sans and Space Grotesk with the app.

## Access and interaction

| Need | Available controls |
| --- | --- |
| Read at a comfortable size | Larger text and Paper, Light, Dark or System on the hosted site |
| Work from a keyboard | Visible focus, labelled form controls and responsive dialogs |
| Reduce motion or avoid audio | Reduced motion, written answers and on-screen text |
| Follow a service interruption | A written banner with a status announcement for screen readers, alongside color and an icon |

Automated checks cover Paper, Light and Dark on the hosted site as well as small-screen consent and deletion flows. The activity line has visible counts and keyboard-accessible links. Topic search filters the current learner’s session list in the browser. These checks do not establish full WCAG conformance or compatibility with every assistive technology. Scores are coaching estimates. The demonstration sessions use fictional data.

Read the policies on the site you use. The original app publishes its [privacy policy](https://argulab.netlify.app/privacy), [terms](https://argulab.netlify.app/terms), [cookie policy](https://argulab.netlify.app/cookies), [accessibility statement](https://argulab.netlify.app/accessibility) and [licenses](https://argulab.netlify.app/licenses).

[AI tasks and limits](ai/README.md) · [Engineering](ENGINEERING.md) · [Studio guide](STUDIO.md) · [Version history](../VERSIONING.md)
