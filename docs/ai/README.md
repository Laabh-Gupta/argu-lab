[ArguLab](../../README.md) / **AI task guide** · [Studio](../STUDIO.md) · [v5.0.0 notes](../releases/5.0.0.md)

# Which AI handles each task?

**Release: v5.0.0**

A debate opponent and an interviewer use the same default text model with different instructions. Transcription uses a separate speech model. When you select **Listen**, the browser chooses an available voice.

```mermaid
flowchart LR
    A[Recording in this tab] -->|Transcribe| B[Groq Whisper]
    B --> C[Editable draft]
    C -->|Send| D[Groq text model]
    E[Typed answer] -->|Send| D
    D --> F[Conversation]
    D --> G[Review or exercise]
    F -->|Listen| H[Browser voice]
```

## What the models produce

| Task | What comes back |
| --- | --- |
| Debate, interview, speaking, extempore, negotiation, cases and simulations | A streamed reply shaped by the topic, role, difficulty, transcript and language preferences. |
| Group Discussion | Turns for a moderator and simulated participants. A separate wrap-up summarizes contributions and gives a verdict. |
| Session review and Observer Mode analysis | A structured review with 15 scoring dimensions, strengths, weaknesses, fallacies and suggested next steps. |
| Observer Mode exercise | A generated discussion and questions about the exchange. |
| Thinking View | An explanation of observable argument techniques. It cannot expose a model's private reasoning. |
| Extempore prompt | A short topic. The app takes the first line of the generated text. |
| Transcription | An editable draft. Check names and numbers before sending it. |

The default model for both conversation and structured work is Groq-hosted `openai/gpt-oss-120b`. Extempore topics use the review model even though the result is plain text. Transcription defaults to `whisper-large-v3-turbo`. Deployments can override each model. Provider credentials stay on the server.

## The Studio request path

![A signed account request passes through Netlify. A separate AI request uses a practice token to reach the Cloudflare Worker, the phone API and Groq.](../assets/request-paths.svg)

In [Studio](../STUDIO.md), sign in and confirm age and terms to obtain a practice token valid for up to five minutes. The browser sends the AI request directly to the Cloudflare Worker with that token. The phone checks authorization and quotas, calls Groq and streams conversation replies back. Account cookies stay on the separate signed route.

### When the phone drops out

The **backup server** can run the same conversation, review and transcription code through the Worker. Both servers use Groq and share its provider quota. Each server tracks its own application limits. If backup AI is disabled, existing members can still sign in and review their latest saved session. A banner explains when AI is paused.

If a request breaks after the phone may already have sent it to Groq, the gateway does not automatically submit it again on backup. Check your last completed turn before trying again. Recovery synchronizes saved work without generating another answer. [Follow the recovery sequence](../STUDIO.md).

## Limits in practice

| Activity | Studio pilot | Original app defaults |
| --- | --- | --- |
| Conversation, reviews and exercises combined | 20 requests per account per hour and 45 overall per hour | 60 per visitor per hour and 600 overall per hour |
| Transcription | 8 per account per day and 15 overall per day | 10 per visitor per hour, 20 per visitor per day and 100 overall per day |
| Read-aloud | Browser voice, no Groq call | Browser voice, no Groq call |

These are application limits. Shorter rate limits, simultaneous requests and Groq's own quotas can also affect availability. A recording can run for two minutes. The upload limit is 4 MB. You can keep typing if speech recognition is unavailable.

| Output | Maximum size | Request deadline |
| --- | --- | --- |
| Conversation turn | 2,200 tokens | 60 seconds |
| Structured review or exercise | 8,192 tokens | 60 seconds overall |
| Extempore topic | 1,024 tokens | 30 seconds |
| Transcription | 12,000 returned characters | 60 seconds at the provider |

A malformed or incomplete structured result can trigger one fresh generation within the original deadline. Configuration errors, authentication failures and content refusals do not trigger that second generation. The provider client may also retry a transient error, so one app request can involve several provider calls.

## What stays outside the model

Recording, playback, account authentication, saving history, exporting data, calculating streaks and displaying leaderboard totals do not require generative AI. Changing score weights recalculates the existing review without a new model call or another completion.

The app sends audio only when you choose **Transcribe**. Browser voices may process text remotely. Reviews assess submitted text and can miss mistakes. Verify factual claims independently and use the feedback as practice guidance.

[Practice guide](../../FEATURES.md) · [Privacy and accessibility](../PRIVACY_AND_ACCESSIBILITY.md) · [Engineering](../ENGINEERING.md) · [Release history](../../CHANGELOG.md)
