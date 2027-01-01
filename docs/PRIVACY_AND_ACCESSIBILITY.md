[arguLab](../README.md) / **Data and accessibility** · [Practice guide](../FEATURES.md) · [v5.0.5 notes](releases/5.0.5.md)

# Where your practice goes

**Release: v5.0.5**

A recording, an unfinished draft and a submitted answer follow different paths. If you share a device, check what remains in that browser before you leave.

| When you… | What happens |
| --- | --- |
| Sign in with Google | Google supplies your identity. The app keeps a Google account identifier and uses your name and email for registration. It discards Google tokens and your profile picture. |
| Type a draft | The browser can store unfinished text locally. Another person using the same browser profile may find it. |
| Record or play back audio | The recording stays in the tab unless you download it or choose **Transcribe**. |
| Choose **Transcribe** | The service forwards the recording to Groq. arguLab processes the upload in memory and returns editable text. You decide when to send it. |
| Ask for a reply or review | Groq receives the context needed for the task. GPT-OSS 20B handles practice. GPT-OSS 120B handles assessment. The active server uses the personal key connected in this browser or shared access if none is connected. Avoid sensitive personal information in prompts and recordings. |
| Choose **Listen** | Your browser or operating system selects a voice. Some voices process text remotely. |
| Join the leaderboard | Other people can see your display name and aggregate totals. Your email and transcripts stay out of the listing. |

## Where practice data goes

Netlify serves the [arguLab interface](STUDIO.md), Cloudflare routes requests and a Samsung Galaxy A51 runs the primary API and PostgreSQL database. The phone opens an outbound tunnel. Its database accepts local connections through a private socket.

![arguLab sends sign-in and save requests through Netlify. AI requests reach the Worker directly with a short-lived token. The primary API and PostgreSQL run on the phone.](assets/request-paths.svg)

The former Render and Neon deployment has retired. Using its old web address for the phone app does not transfer old accounts or history. Drafts in browser storage belong to the site and device where you created them. Review local data carefully on a shared device.

## Optional Groq key

The form sends your key over HTTPS through the signed account service so arguLab can check Groq's model list. The browser keeps an encrypted, HttpOnly cookie for this account for up to 30 days. The active server uses the key in memory to contact Groq. It stays out of account records, cloud recovery data, practice history and exports. The app remembers a dismissed setup prompt separately.

Use a trusted device. Someone with your signed-in browser can use your Groq quota. Remove the key, sign out or delete your account to clear the cookie on this browser. Existing short-lived access may last up to five minutes. Delete a compromised key in [Groq Console](https://console.groq.com/keys) and create a replacement. Use a new key on each device if you want to revoke them separately.

## What the fallback keeps

![The phone keeps the full history. An encrypted copy of the latest session supports practice during an outage. arguLab checks changes before handing control back to the phone.](assets/fallback.svg)

| Stage | Where the data lives |
| --- | --- |
| **Phone connected** | PostgreSQL keeps the full history. A Cloudflare Durable Object stores encrypted records in SQLite. Each member's copy includes the latest saved session, basic profile, time of the last history reset, login fingerprints and a sealed verifier for eligible email accounts. |
| **Phone unavailable** | The backup keeps the changes to each session you edit. It can recognize an active session or issue a temporary email login for up to one hour. Older sessions may appear on a device that already cached them. |
| **Sync in progress** | The backup continues accepting saves. The phone confirms each change. A conflicting newer version is kept separately. Confirmed account deletion and history clearing take precedence. |
| **Phone restored** | arguLab refreshes the latest copy and removes the temporary logins, queued changes, AI tickets and temporary counters. Sign in again if you used an outage login. |

The Worker can open encrypted records for recovery and sign-in. The stored backup does not need your raw password or a reusable phone session cookie. The most recent saved session may still be in progress. The browser keeps unsent drafts separately and can retry a pending complete turn after reconnecting.

The backup covers interruptions to the phone connection. It cannot restore an entire lost history. Full account export, clearing history, deletion, profile changes and community features require the phone. After recovery, a provider may still retain earlier database states under its backup policy.

## Account controls

- **Eligibility.** arguLab is for adults aged 18 or older. You confirm your age and accept the current [Terms](https://argulab.netlify.app/terms) when you register. The app uses self-declaration and does not ask for an identity document or date of birth.
- **Your copy.** In **Settings → Your data**, export account and practice records before clearing history or deleting your account. Keep local downloads in a private place.
- **Deletion.** Email accounts require the current password. Google-only accounts require a recent sign-in where that provider is enabled. Deletion removes active account records and revokes sessions. Downloads, other devices and provider logs or backups have separate retention.
- **Shared devices.** Wait for pending saves to finish, sign out and remove local copies you no longer need. Clearing site data too early can erase unsent work.

## Services and storage

Better Auth runs inside the application backend. While the phone is online, new members can [register](https://argulab.netlify.app/signup) with a display name, email address and password. No invitation code is required. The app uses essential cookies and browser storage. It does not use advertising, marketing analytics or session replay.

Netlify, Cloudflare and other providers receive connection metadata where they handle requests. Processing can occur outside your country. The interface bundles its components and icons and serves DM Sans and Space Grotesk with the app.

## Access and interaction

| Need | Available controls |
| --- | --- |
| Read at a comfortable size | Larger text and Paper, Light, Dark or System in the app |
| Work from a keyboard | Visible focus, labelled form controls and responsive dialogs |
| Reduce motion or avoid audio | Reduced motion, written answers and on-screen text |
| Follow a service interruption | A written banner with a status announcement for screen readers, alongside color and an icon |

Automated checks cover Paper, Light and Dark in the app as well as small-screen consent and deletion flows. The activity line has visible counts and keyboard-accessible links. Topic search filters the current learner’s session list in the browser. These checks do not establish full WCAG conformance or compatibility with every assistive technology. Scores are coaching estimates. The demonstration sessions use fictional data.

See the app’s [privacy policy](https://argulab.netlify.app/privacy), [terms](https://argulab.netlify.app/terms), [cookie policy](https://argulab.netlify.app/cookies), [accessibility statement](https://argulab.netlify.app/accessibility) and [licenses](https://argulab.netlify.app/licenses).

[AI tasks and limits](ai/README.md) · [Engineering](ENGINEERING.md) · [Phone guide](STUDIO.md) · [Version history](../VERSIONING.md)
