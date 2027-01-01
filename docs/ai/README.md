[arguLab](../../README.md) / **AI task guide** · [Phone + cloud](../STUDIO.md) · [v5.0.5 notes](../releases/5.0.5.md)

# Which AI handles each task?

**Release: v5.0.5**

**GPT-OSS 20B** handles conversations and generates exercises. **GPT-OSS 120B** reviews performance, scores the learner and explains exchanges. Groq hosts both models and Whisper. The browser handles read-aloud.

```mermaid
flowchart TD
    A[Recording in this tab] -->|Transcribe| W[Whisper Large V3 Turbo]
    W --> D[Editable draft]
    D -->|Send| C[GPT-OSS 20B]
    U[Typed answer] -->|Send| C
    C --> T[Practice transcript]
    C --> E[Extempore topic or Observer exercise]
    T -->|Review| R[GPT-OSS 120B]
    E -->|Learner analysis| R
    R --> F[Scores and feedback]
    T -->|Listen| V[Browser voice]
```

## Which model handles each task?

| Task | Default model | What comes back |
| --- | --- | --- |
| Debate, interview, speaking, extempore, negotiation, cases and simulations | `openai/gpt-oss-20b` | A streamed turn shaped by the topic, role, difficulty, language and conversation history. |
| Live group discussion | `openai/gpt-oss-20b` | The moderator and participants speak within the same streamed reply. |
| Extempore topic | `openai/gpt-oss-20b` | The first line of a short plain-text response. |
| Observer Mode exercise | `openai/gpt-oss-20b` | A structured sample discussion and five analysis questions. |
| Session review and Observer Mode assessment | `openai/gpt-oss-120b` | Scores across 15 dimensions, supporting examples, strengths, weaknesses and next steps. Observer Mode assesses written analysis. |
| Group discussion wrap-up | `openai/gpt-oss-120b` | A moderator’s closing, feedback, verdict and summaries of each participant’s contributions. |
| Thinking View | `openai/gpt-oss-120b` | An educational explanation of the techniques visible in one exchange. |
| Explicit transcription | `whisper-large-v3-turbo` | An editable draft. Check names and numbers before sending it. |
| Read-aloud | Browser speech synthesis | An available device or browser voice reads the reply. |

The task determines the model. For example, both the Observer exercise and its review require validated JSON, but only the review assesses the learner. Model selection and credential lookup happen independently on the server. By default arguLab supplies a shared key. You can use your own Groq account for text practice.

## How the phone and backup choose a credential

Connect a key in **Account menu → API keys** or **Settings → Manage API keys**. The [setup guide](../../FEATURES.md#using-your-own-groq-key) explains where to create it. The check looks for both available models in [Groq’s model list](https://console.groq.com/docs/models). It does not generate a test conversation. Model permissions and available quota can still change.

With a personal key, the signed-in browser keeps an encrypted cookie for up to 30 days. Only text practice uses your Groq quota. Sign-out clears the cookie here. If Groq rejects a key or reports a limit, you can wait, replace the key, or remove it to resume shared access. The app never retries a rejected personal request under shared access.

![A signed account request passes through Netlify. A separate AI request uses a practice token to reach the Cloudflare Worker, the phone API and Groq.](../assets/request-paths.svg)

Sign in to [arguLab](../STUDIO.md) and confirm age and terms to obtain a practice token valid for up to five minutes. The browser sends the AI request directly to the Cloudflare Worker with that token. The phone checks authorization and quotas, calls Groq and streams conversation replies back. Account cookies stay on the signed account route.

### When the phone drops out

The **backup server** supports the same key management and text models as the phone. The browser requests fresh practice access when servers change. If shared AI is unavailable, a connected personal key can still run chat and reviews. Voice transcription depends on the app’s speech service. Each server enforces its own application limits. Keys in one Groq organization share [provider quotas](https://console.groq.com/docs/rate-limits).

If a request breaks after the phone may already have sent it to Groq, the gateway does not automatically submit it again on backup. Check your last completed turn before trying again. Recovery synchronizes saved work without generating another answer. [Follow the recovery sequence](../STUDIO.md).

## Limits in practice

| Activity | Application limits |
| --- | --- |
| Conversation, reviews and exercises combined | 20 requests per account per hour and 45 overall per hour |
| Transcription | 8 per account per day, 15 overall per day and 5 overall per minute. Backup also allows up to 5 per account per hour. |
| Read-aloud | Browser speech synthesis uses no Groq request. |

These are application limits. Shorter rate limits, simultaneous requests and Groq's own quotas can also affect availability. A recording can run for two minutes. The upload limit is 4 MB. You can keep typing if speech recognition is unavailable.

| Output | Maximum size | Request deadline |
| --- | --- | --- |
| Conversation turn | 2,200 tokens | 60 seconds |
| Structured review or exercise | 8,192 tokens | 60 seconds overall |
| Extempore topic | 1,024 tokens | 30 seconds |
| Transcription | 12,000 returned characters | 60 seconds at the provider |

A malformed or incomplete structured result can trigger one fresh generation within the original deadline. Configuration errors, authentication failures and content refusals do not trigger that second generation. With a personal key the app disables automatic transport retries. A structured retry can still make a second model call using that key. Shared access can also retry a transient transport error.

## What stays outside the model

Recording, playback, account authentication, saving history, exporting data, calculating streaks and displaying leaderboard totals do not require generative AI. Changing score weights recalculates the existing review without a new model call or another completion.

The app sends audio only when you choose **Transcribe**. Browser voices may process text remotely. Reviews assess submitted text and can miss mistakes. Verify factual claims independently and use the feedback as practice guidance.

[Practice guide](../../FEATURES.md) · [Privacy and accessibility](../PRIVACY_AND_ACCESSIBILITY.md) · [Engineering](../ENGINEERING.md) · [Release history](../../CHANGELOG.md)
