[arguLab](../README.md) / **AI models** · [Practice rooms](../FEATURES.md) · [Achievements](ACHIEVEMENTS.md)

# Which AI models does arguLab use, and why?

**Release: v5.0.5**

In Group Discussion, **GPT-OSS 20B** plays the moderator and participants. **GPT-OSS 120B** reviews how you contributed. If you record an answer, **Whisper** can turn it into a draft for you to edit before sending.

Groq runs all three models. The Galaxy A51 handles requests and saves your history. When the phone goes offline, the Cloudflare backup uses the same models if backup AI is available. You don’t need a Groq account.

## Whose key is used?

You can keep shared access or connect one Groq key for text practice and reviews in **Account menu → API keys**. The active server checks Groq’s model list and chooses the model for each task. Whisper keeps using arguLab’s speech configuration. [Follow the setup steps](../FEATURES.md#using-your-own-groq-key).

## The three models

| Model and Groq ID | Where you encounter it | Why it fits |
| --- | --- | --- |
| [OpenAI GPT-OSS 20B](https://console.groq.com/docs/model/openai/gpt-oss-20b) · `openai/gpt-oss-20b` | Live replies, Extempore topics and Observer Mode exercises | The smaller model suits frequent, time-sensitive turns. It can stream a follow-up as it writes and generate exercises in a consistent format. |
| [OpenAI GPT-OSS 120B](https://console.groq.com/docs/model/openai/gpt-oss-120b) · `openai/gpt-oss-120b` | Session reviews, moderator feedback and Thinking View | A review asks the larger reasoning model to compare claims across turns, weigh the evidence and explain its judgment against several criteria. |
| [Whisper Large V3 Turbo](https://console.groq.com/docs/speech-to-text) · `whisper-large-v3-turbo` | **Transcribe to answer** in the voice recorder | This model is designed for fast multilingual transcription. You can check names and numbers before submitting the text. |

## Where the model changes

### Live practice and exercises

GPT-OSS 20B handles all eight live rooms.

- **Debate Arena**, **Interview Simulator** and **Negotiation** use it for objections, follow-up questions and counteroffers.
- **Public Speaking** and **Extempore** use it to respond to your speech. It also generates the surprise topic in Extempore.
- **Group Discussion**, **Case Discussion** and **Real-World Simulation** use one model to play multiple speakers with different roles.

In **Observer Mode**, GPT-OSS 20B creates the conversation you read and the questions you answer. When you choose **Submit analysis**, GPT-OSS 120B uses the conversation as context and assesses your written answers. Both tasks use structured output. The difference is whether the model is creating an exercise or assessing your work.

### Reviews and explanations

GPT-OSS 120B handles three kinds of feedback.

| Action | What you get |
| --- | --- |
| Finish a session and request a review | Scores for 14 skills plus an overall rating, with examples, strengths and suggestions for your next attempt. |
| Choose **Close & get moderator feedback** in Group Discussion | A closing statement, feedback on your participation and a summary of each speaker’s contribution. Choose **Finish & get evaluation** for the scored review. |
| Open **Thinking View** where available | An explanation of one exchange, including the response technique, an assumption worth checking and a possible next move. |

> Suppose you propose cutting bus fares. Your opponent asks how the city would pay for extra trips. Thinking View can explain which assumption the question tests. Your final review can assess whether you supported your answer with evidence.

## What the app handles separately

- **Recording and playback.** Audio stays in the tab until you choose **Transcribe to answer**. Reviews assess the text you submit. They cannot measure pronunciation or vocal delivery.
- **Listen.** The browser or operating system supplies the voice. Some voices process text remotely. Listening uses no Groq request.
- **Scoring and progress.** Changing the weights recalculates the displayed overall score from the saved skill scores. Opening an existing review, tracking a streak and unlocking an [achievement](ACHIEVEMENTS.md) require no new model call.

AI feedback can be wrong. Check factual claims and suggested evidence before using them outside the practice room.

[AI tasks, limits and retries](ai/README.md) · [Privacy and accessibility](PRIVACY_AND_ACCESSIBILITY.md) · [Phone and backup](STUDIO.md)
