![arguLab v5.0.5, nine practice rooms and fifteen review dimensions.](docs/assets/cover.svg)

<p align="center">
  <a href="https://argulab.netlify.app"><strong>Open arguLab ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://argulab.netlify.app/api/health">Service status</a> &nbsp; · &nbsp;
  <a href="docs/STUDIO.md">Phone architecture</a> &nbsp; · &nbsp;
  <a href="CHANGELOG.md">Release history</a>
</p>

# arguLab

**Release: v5.0.5** · [Release notes](docs/releases/5.0.5.md) · [AI models and why we use them](docs/AI_MODELS.md) · [AI tasks and limits](docs/ai/README.md) · [Achievements and XP](docs/ACHIEVEMENTS.md)

Practice a difficult conversation before you have to have it. Defend a position, face a follow-up question or explain a decision to a simulated audience. Review which claims needed evidence, then try the same scenario again.

**[Create an account](https://argulab.netlify.app/signup)** with email and password or, when available, Google. Confirm you’re 18 or older and accept the [Terms](https://argulab.netlify.app/terms). No invitation is needed. To add Google to an existing account, sign in with your password and choose **Profile → Connect Google** with the same email.

**Try one topic three ways.** Should a city make public transport free? Defend the idea in Debate Arena, negotiate a budget with a stakeholder, then explain the final decision at a town hall. [Explore all nine practice modes →](FEATURES.md)

**Practice and review** · GPT-OSS 20B handles conversations and creates exercises. GPT-OSS 120B reviews answers and scores all 15 dimensions. Both run on Groq. Whisper handles transcription. [See the model guide](docs/ai/README.md).

**Personal Groq keys** · In the v5.0.5 web build, select your profile photo → **API keys** or open **Settings → Manage API keys**. One optional key covers chat, exercises and scoring on both the phone and cloud backup. You can keep shared access. [Follow the setup steps](FEATURES.md#using-your-own-groq-key).

**Which version am I using?** Check the dashboard footer for your web build and [service status](https://argulab.netlify.app/api/health) for the gateway version and serving mode. At the [v5.0.5 release check](docs/releases/5.0.5.md), the phone and gateway reported v5.0.5 with automatic backup. Netlify’s credit limit kept the dashboard on v5.0.2. The new menu appears after the web update. Google sign-in also requires a configured Google client.

## Pick up your last conversation

![The Paper dashboard with a debate about funding public transport beside a labelled activity line and a four-skill summary.](docs/assets/overview-paper.png)

*Local build with fictional sessions. [Dark theme](docs/assets/overview-dark.png) · [Mobile view](docs/assets/overview-mobile.png)*

**Overview** puts the current session first. **Rooms** opens all nine ways to practise. **History** finds a past topic or pending review. **Progress** shows what changed over time. Select a point on the activity line to see the sessions behind it.

Paper opens by default. The theme control shows the current palette. Use it to cycle through Paper, Light and Dark, or choose System in Settings. A saved theme stays in place after the update.

## What happens when the server loses Wi-Fi?

A Samsung Galaxy A51 runs the API and keeps the full practice history. If the connection drops, a Cloudflare backup can keep the latest conversation available. It accepts new saves until the phone has confirmed the changes.

![arguLab saves to the phone, switches to backup after two failed checks, then returns after two successful checks and verified recovery.](docs/assets/fallback.svg)

During one controlled tunnel interruption, arguLab confirmed backup in **about 2 seconds**. By **44 seconds** from the start, the phone held all four test conversations. The phone stayed powered on. [See the screenshots and what the drill measured →](docs/STUDIO.md#the-outage-drill)

| Version | What changed |
| --- | --- |
| [v3.0.3 · Original app](docs/releases/3.0.3.md) | The retired service stored account history in Neon PostgreSQL through a Render API. |
| [v4.0.0 · Phone server](docs/releases/4.0.0.md) | arguLab routes requests through Cloudflare to Fastify and PostgreSQL on the Galaxy A51. |
| [v4.0.1 · Automatic fallback](docs/releases/4.0.1.md) | An encrypted standby keeps the latest session per member and collects changes during an outage. |
| [v5.0.0 · Paper](docs/releases/5.0.0.md) | The dashboard puts unfinished sessions first and links the activity line to saved practice. |
| [v5.0.1 · AI roles](docs/releases/5.0.1.md) | The phone and cloud backup use the same Groq models for the same tasks. |
| [v5.0.2 · Open signup](docs/releases/5.0.2.md) | Adults can create an email account without an invitation code. |
| [v5.0.3 · Web releases](docs/releases/5.0.3.md) | Netlify can build the website from the application’s production branch. The phone and gateway update separately. |
| [v5.0.4 · Google sign-in](docs/releases/5.0.4.md) | Create an account with Google or connect it to an existing profile. |
| [v5.0.5 · Personal Groq keys](docs/releases/5.0.5.md) | Connect a key for text practice, check it, replace it or remove it in this browser. |

**Returning after the move?** The app formerly called **Studio** now uses [argulab.netlify.app](https://argulab.netlify.app). Sign in again if needed. Your saved phone account history stays on the phone. Drafts kept only in the browser belong to their original site. The move does not import accounts from the retired service.

## From a first attempt to a better answer

![A simulated debate about public transport in arguLab. The backup banner is visible while the coach asks how the proposal would be funded.](docs/assets/backup-debate.png)

*Example from a local simulation using fictional practice data.*

| Practice | Reflect | Return |
| --- | --- | --- |
| Type, or record and select **Transcribe**. Edit the text before sending it. | Read a review across 15 dimensions. Look for weak evidence, missing counterarguments and a specific next step. | Resume a session, try different scoring weights or export a report. |

AI practice is for adults. Feedback evaluates submitted text and can be wrong. Recording alone keeps audio in the tab. [Review the AI and speech limits](docs/ai/README.md) or [see what each service stores](docs/PRIVACY_AND_ACCESSIBILITY.md).

## Explore the project

![From the MindForge debate prototype through phone hosting, recovery, the Paper dashboard and task-specific models.](docs/assets/release-map.svg)

[Project story](PROJECT_HISTORY.md) · [Engineering](docs/ENGINEERING.md) · [Phone guide](docs/STUDIO.md) · [Versioning](VERSIONING.md) · [Publication notice](NOTICE.md)

This is the public home of arguLab’s guides, graphics and release history. The application, phone services and personalization source are private.
