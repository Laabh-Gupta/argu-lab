[arguLab](../README.md) / Phone + cloud · [Engineering](ENGINEERING.md) · [Release notes](releases/5.0.5.md)

# A practice server in a Galaxy A51

**Release: v5.0.5**

![arguLab runs on a Samsung Galaxy A51 with Android 13, eight ARM64 cores and 8 GB of shared memory.](assets/studio.svg)

[Open arguLab ↗](https://argulab.netlify.app) · [Service status](https://argulab.netlify.app/api/health) · [AI task guide](ai/README.md)

**[Signup is open](https://argulab.netlify.app/signup)** while the phone is online. Confirm you’re 18 or older and accept the [Terms](https://argulab.netlify.app/terms). Google sign-in needs the phone. While it is offline, use an existing browser session or sign in with an existing email and password.

The Galaxy A51 runs Node.js, Fastify and PostgreSQL inside Termux. You can practice from a laptop or another phone. The development laptop can be switched off. Groq runs GPT-OSS 20B for practice and 120B for reviews, whether the phone or the backup serves the request.

## Follow one turn

Imagine you are debating free public transport. You submit a claim, get a question about funding and save the exchange. Sending the question to the model and saving the conversation take different paths.

![Browser to Netlify to Cloudflare for account and history requests. AI uses a direct token route to Cloudflare. Both reach the phone through a private tunnel.](assets/request-paths.svg)

1. **Sign in.** Netlify serves the React interface and signs requests for accounts and history. A Cloudflare Worker checks the request and forwards it through a private connection to the phone.
2. **Get a reply.** The browser sends a short-lived practice token directly to the Worker. Fastify checks permissions and quotas before calling Groq. The reply streams back without sending account cookies along this route.
3. **Save the turn.** The phone checks session ownership and writes the conversation to PostgreSQL over a local socket. arguLab refreshes an encrypted copy of the latest saved session.

The phone opens the tunnel outbound. The database and management services have no public routes. The phone still depends on power, Wi-Fi and Android keeping its services running.

## Personal Groq keys

The [API keys page](../FEATURES.md#using-your-own-groq-key) works on the phone and on automatic backup. A signed-in browser keeps the encrypted key locally and uses a separate short-lived token for text practice. When the serving side changes, the browser requests fresh access. The saved key stays out of the recovery queue. Transcription still uses the app’s speech configuration.

## What if the phone goes offline?

![After two failed checks the backup takes writes. Two successful checks begin recovery. The phone resumes writing after it confirms the saved changes.](assets/fallback.svg)

On a normal day, the phone keeps the entire history. A Cloudflare Durable Object uses SQLite to hold encrypted records for the latest saved conversation per member and enough account information to support temporary access. This small copy limits how much history is available during an interruption.

| What arguLab reports | What you can do |
| --- | --- |
| `phone` | Use full account history, practice and account controls. |
| `backup` | Resume the latest saved session or start another one. Previously cached sessions may still be visible on this device. |
| `limited` | Sign in and read saved work. A personal key enables text practice. Shared AI and transcription wait for the phone. |
| `recovering` | Keep working. The backup still accepts saves while the phone confirms them. |
| `degraded` | The phone is serving requests. arguLab needs to refresh its backup copy. |
| No response or HTTP 503 | Keep the tab and its site data. A local draft or unconfirmed turn may be the only copy. |

**Signing in during an outage.** Existing email members can sign in on another device for up to an hour. This temporary login also ends when the phone takes over again. Sign in again to see your full account. New registrations, profile edits, full exports, history clearing, account deletion and community features wait for the phone.

**What gets saved.** The browser keeps unsent text locally. It can retry a completed turn that the server has not acknowledged. Keystrokes, elapsed time and incomplete AI replies do not trigger a server save. During an outage, the backup keeps **every session changed there**, even if you start several.

**How recovery finishes.** Two failed phone checks can activate a ready standby. After two successful checks, a background job replays changes and verifies each response from the phone. The backup continues to handle incoming saves throughout. Conflicting newer versions are preserved separately. Confirmed deletions and history clears take priority. After verification, the service refreshes its latest copy, clears temporary state and routes requests back to the phone. This can finish with the browser closed.

## The outage drill

On 28 December 2026, the team paused the outgoing tunnel while leaving the Galaxy A51 powered on. An invited test account began with two conversations.

<p align="center">
  <img src="assets/backup-login.png" width="294" alt="The previous mobile sign-in during the drill. The amber banner says the backup is serving the latest conversation." />
  &nbsp; &nbsp;
  <img src="assets/recovery-login.png" width="294" alt="The previous mobile sign-in after reconnection. A blue banner says saves are being checked on the phone." />
</p>

| Observation | Result in this run |
| --- | --- |
| About 2 seconds after pausing the tunnel | The public health check confirmed backup. Both a signed-in browser and a fresh login could see the latest of the two sessions. |
| While disconnected | The tester completed one session and created two more. One live Groq reply streamed. A duplicate update was skipped and an unsent draft stayed out of the server copy. |
| 44 seconds from the start | All four sessions were on the A51. The standby again held one latest session. The temporary sign-in had expired. |
| After verification | The tester removed the temporary account and confirmed it was gone from the standby copy. |

These timings describe one connection failure. Recovery after a full Android reboot still needs a separate test. The phone may need to be unlocked first.

## What fallback cannot cover

- An offline browser cannot reach either server. Keep its site data until the pending work syncs.
- The interface and gateway must remain available. Both AI paths use the same provider and may reach the same quota.
- The standby cannot reconstruct the phone's full history after permanent storage loss. Use account export while the phone is available for a separate copy.

A green HTTP status can come from either server. Check `mode` in the [public response](https://argulab.netlify.app/api/health). The `backupAI` flag describes configuration and cannot tell you how much quota remains.

[Practice guide](../FEATURES.md) · [AI tasks and limits](ai/README.md) · [Data and accessibility](PRIVACY_AND_ACCESSIBILITY.md) · [How the architecture evolved](../PROJECT_HISTORY.md)
