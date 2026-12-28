![ArguLab, a place to think out loud. Nine practice modes and fifteen review dimensions. Studio v4.0.1.](docs/assets/cover.svg)

<p align="center">
  <a href="https://argulab.netlify.app/dashboard"><strong>Try ArguLab ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://argulab-studio.netlify.app">Open Studio (invite only)</a> &nbsp; · &nbsp;
  <a href="docs/STUDIO.md">Phone architecture</a> &nbsp; · &nbsp;
  <a href="CHANGELOG.md">Release history</a>
</p>

# ArguLab

**Release: v4.0.1** · [Studio release notes](docs/releases/4.0.1.md)

Practice a difficult conversation before you have to have it. Defend a position, face a follow-up question or explain a decision to a simulated audience. Then review which claims needed evidence and try the same scenario again.

**Try one topic three ways.** Should a city make public transport free? Defend the idea in Debate Arena, negotiate a budget with a stakeholder, then explain the final decision at a town hall. [Explore all nine practice modes →](FEATURES.md)

## What happens when the server loses Wi-Fi?

In **ArguLab Studio**, a Samsung Galaxy A51 runs the API and keeps the full practice history. If the connection drops, a Cloudflare backup can keep the latest conversation available. It accepts new saves until the phone has confirmed the changes.

![Studio saves to the phone, switches to backup after two failed checks, then returns after two successful checks and verified recovery.](docs/assets/fallback.svg)

During one controlled tunnel interruption, Studio confirmed backup in **about 2 seconds**. By **44 seconds** from the start, the phone held all four test conversations. The phone stayed powered on. [See the screenshots and what the drill measured →](docs/STUDIO.md#the-outage-drill)

| Version | Where a saved practice goes |
| --- | --- |
| [v3.0.3 · Original app](docs/releases/3.0.3.md) | Netlify serves the interface. The Render API saves account history to Neon PostgreSQL. |
| [v4.0.0 · Phone server](docs/releases/4.0.0.md) | Studio routes requests through Cloudflare to Fastify and PostgreSQL on the Galaxy A51. |
| [v4.0.1 · Automatic fallback](docs/releases/4.0.1.md) | An encrypted standby keeps the latest session per member and collects changes during an outage. |

**Which site should I use?** Start on [the original app](https://argulab.netlify.app) for guest practice or an email account. [Studio](https://argulab-studio.netlify.app) is a separate pilot for invited members. The two sites have separate accounts and histories.

## From a first attempt to a better answer

![A simulated debate about public transport in Studio. The backup banner is visible while the coach asks how the proposal would be funded.](docs/assets/backup-debate.png)

*Example from a local simulation using fictional practice data.*

| Practice | Reflect | Return |
| --- | --- | --- |
| Type, or record and select **Transcribe**. Edit the text before sending it. | Read a review across 15 dimensions. Look for weak evidence, missing counterarguments and a specific next step. | Resume a session, try different scoring weights or export a report. |

AI practice is for adults. Feedback evaluates submitted text and can be wrong. Recording alone keeps audio in the tab. [Review the AI and speech limits](docs/ai/README.md) or [see what each service stores](docs/PRIVACY_AND_ACCESSIBILITY.md).

## Explore the project

![The project grew from MindForge debates to nine practice modes, hosted accounts and Studio on a phone with automatic fallback.](docs/assets/release-map.svg)

[Project story](PROJECT_HISTORY.md) · [Engineering](docs/ENGINEERING.md) · [Studio guide](docs/STUDIO.md) · [Versioning](VERSIONING.md) · [Publication notice](NOTICE.md)

This is the public home of ArguLab’s guides, graphics and release history. The application, phone services and personalization source are private.
