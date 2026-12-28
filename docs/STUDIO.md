[ArguLab](../README.md) / Studio · [Engineering](ENGINEERING.md) · [Release notes](releases/4.0.0.md)

# A practice server in a Galaxy A51

**Release: v4.0.0**

![ArguLab Studio runs on a Samsung Galaxy A51 with Android 13, eight ARM64 cores and 8 GB of shared memory.](assets/studio.svg)

[Open Studio ↗](https://argulab-studio.netlify.app) · [Service status](https://argulab-studio.netlify.app/api/health) · [Practice without an invitation](https://argulab.netlify.app)

**Studio is an invitation-only pilot.** The phone runs Node.js, Fastify and PostgreSQL inside Termux. You can practice from a laptop or another phone. The development laptop can be switched off. Groq runs the AI models.

## Follow one turn

Imagine you are debating free public transport. You submit a claim, get a question about funding and save the exchange. Sending the question to the model and saving the conversation take different paths.

![Browser to Netlify to Cloudflare for account and history requests. AI uses a direct token route to Cloudflare. Both reach the phone through a private tunnel.](assets/request-paths.svg)

1. **Sign in.** Netlify serves the React interface and signs requests for accounts and history. A Cloudflare Worker checks the request and forwards it through a private connection to the phone.
2. **Get a reply.** The browser sends a short-lived practice token directly to the Worker. Fastify checks permissions and quotas before calling Groq. The reply streams back without sending account cookies along this route.
3. **Save the turn.** The phone checks session ownership and writes the conversation to PostgreSQL over a local socket. Opening Studio on another device with the same account retrieves that history.

The phone opens the tunnel outbound. The database and management services have no public routes. The phone still depends on power, Wi-Fi and Android keeping its services running.

## When the interface loads but saves fail

Netlify can serve the page even if Android has stopped a background process or the phone has lost Wi-Fi. In v4.0.0 the phone is the only API server. If the Worker cannot reach it, requests can return HTTP 503.

Keep the same tab and avoid clearing browser data. A local draft may be available, but wait until you can reload a saved session before relying on it from another device.

### What the pilot checked

On 26 December 2026 the team verified a database query, the phone API, the recovery service, the private connection, the website and a request from the website to the phone. A temporary invited account signed in again, reopened a saved practice and exported its records. A real AI reply and a synthetic speech sample passed through the phone.

The background watcher can restart services. Automatic startup after a full Android reboot still needs a separate test. The first unlock may be required before Termux can read its files.

[Practice guide](../FEATURES.md) · [AI tasks and limits](ai/README.md) · [Data and accessibility](PRIVACY_AND_ACCESSIBILITY.md) · [How the architecture evolved](../PROJECT_HISTORY.md)
