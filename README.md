![ArguLab, a place to think out loud. Nine practice modes and fifteen review dimensions. Studio v4.0.0.](docs/assets/cover.svg)

<p align="center">
  <a href="https://argulab.netlify.app/dashboard"><strong>Try ArguLab ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://argulab-studio.netlify.app">Open Studio (invite only)</a> &nbsp; · &nbsp;
  <a href="docs/STUDIO.md">Phone architecture</a> &nbsp; · &nbsp;
  <a href="CHANGELOG.md">Release history</a>
</p>

# ArguLab

**Release: v4.0.0** · [Studio release notes](docs/releases/4.0.0.md)

Practice a difficult conversation before you have to have it. Defend a position, face a follow-up question or explain a decision to a simulated audience. Then review which claims needed evidence and try the same scenario again.

**Try one topic three ways.** Should a city make public transport free? Defend the idea in Debate Arena, negotiate a budget with a stakeholder, then explain the final decision at a town hall. [Explore all nine practice modes →](FEATURES.md)

## Can a phone host a practice platform?

**ArguLab Studio** runs its web API and PostgreSQL database on a Samsung Galaxy A51. The phone opens its own private tunnel. The development laptop can stay off. Groq handles model inference and transcription.

![The Studio phone runs Fastify, PostgreSQL and a private tunnel in Termux on Android.](docs/assets/studio.svg)

The distinction between loading the page and saving a conversation matters. Netlify can still serve the interface while the phone is unreachable. In this version, saving a turn needs a working connection to the A51. [Follow a save from the browser to the phone →](docs/STUDIO.md)

| Version | Where a saved practice goes |
| --- | --- |
| [v3.0.3 · Original app](docs/releases/3.0.3.md) | Netlify serves the interface. The Render API saves account history to Neon PostgreSQL. |
| [v4.0.0 · Phone server](docs/releases/4.0.0.md) | Studio routes requests through Cloudflare to Fastify and PostgreSQL on the Galaxy A51. |

**Which site should I use?** Start on [the original app](https://argulab.netlify.app) for guest practice or an email account. [Studio](https://argulab-studio.netlify.app) is a separate pilot for invited members. The two sites have separate accounts and histories.

## From a first attempt to a better answer

![A map of all nine practice rooms, grouped by the skill you want to work on.](docs/assets/practice-atlas.svg)

| Practice | Reflect | Return |
| --- | --- | --- |
| Type, or record and select **Transcribe**. Edit the text before sending it. | Read a review across 15 dimensions. Look for weak evidence, missing counterarguments and a specific next step. | Resume a session, try different scoring weights or export a report. |

AI practice is for adults. Feedback evaluates submitted text and can be wrong. Recording alone keeps audio in the tab. [Review the AI and speech limits](docs/ai/README.md) or [see what each service stores](docs/PRIVACY_AND_ACCESSIBILITY.md).

## Explore the project

![The project grew from MindForge debates to nine practice modes, hosted accounts and Studio on a phone.](docs/assets/release-map.svg)

[Project story](PROJECT_HISTORY.md) · [Engineering](docs/ENGINEERING.md) · [Studio guide](docs/STUDIO.md) · [Versioning](VERSIONING.md) · [Publication notice](NOTICE.md)

This is the public home of ArguLab’s guides, graphics and release history. The application, phone services and personalization source are private.
