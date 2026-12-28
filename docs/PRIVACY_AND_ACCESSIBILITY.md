[ArguLab](../README.md) / **Data and accessibility** · [Practice guide](../FEATURES.md) · [v4.0.0 notes](releases/4.0.0.md)

# Where your practice goes

**Release: v4.0.0**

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

## If the phone is unavailable

The web interface can load even when Studio cannot retrieve records. In v4.0.0, the phone must be reachable to sign in, save to PostgreSQL, request AI help or change account data. Keep the browser profile containing your draft and verify the saved session once the phone returns.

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
| Read at a comfortable size | Larger text and light, dark or system themes |
| Work from a keyboard | Visible focus, labelled form controls and responsive dialogs |
| Reduce motion or avoid audio | Reduced motion, written answers and on-screen text |

Automated checks cover both themes and small-screen consent and deletion flows. These checks do not establish full WCAG conformance or compatibility with every assistive technology. Scores are coaching estimates. The demonstration sessions use fictional data.

Read the policies on the site you use. The original app publishes its [privacy policy](https://argulab.netlify.app/privacy), [terms](https://argulab.netlify.app/terms), [cookie policy](https://argulab.netlify.app/cookies), [accessibility statement](https://argulab.netlify.app/accessibility) and [licenses](https://argulab.netlify.app/licenses).

[AI tasks and limits](ai/README.md) · [Engineering](ENGINEERING.md) · [Studio guide](STUDIO.md) · [Version history](../VERSIONING.md)
