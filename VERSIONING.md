[arguLab](README.md) / Release history

# Reading arguLab versions

**Release: v5.0.5**

![Selected milestones from the MindForge prototype to personal Groq keys.](docs/assets/release-map.svg)

**v3** records the original hosted app. **v4** introduced the phone and cloud architecture under the name Studio. **v5** added the Paper dashboard and separate practice and review models. The phone app now uses the name arguLab and the original web address.

| Milestone | Record | What changed |
| --- | --- | --- |
| v1.0.0 | August 2026 · `2023593` | The initial debate flow gained transcript scoring. |
| v2.0.0 | August 2026 · `fedb5c5` | More rooms, shared navigation and structured reviews. |
| v2.0.1 | 12 September · `1e7ebb4` | Accounts, resumable practice and exports. |
| v3.0.1 | 19 September · `48c68ef` | Data controls, opt-in audio and accessibility. |
| [v3.0.2](docs/releases/3.0.2.md) | 26 September | Explicit API routing and release checks. |
| [v3.0.3](docs/releases/3.0.3.md) | 22 November | Neon PostgreSQL, fewer writes and cursor history. |
| [v4.0.0](docs/releases/4.0.0.md) | 26 December | The Studio API and PostgreSQL run on a Galaxy A51. |
| [v4.0.1](docs/releases/4.0.1.md) | 28 December | Automatic fallback, temporary sign-in and verified recovery. |
| [v5.0.0](docs/releases/5.0.0.md) | 1 January 2027 | Paper dashboard, top navigation, history filters and activity line. |
| [v5.0.1](docs/releases/5.0.1.md) | 1 January 2027 | GPT-OSS 20B for practice and 120B for reviews with separate credential lookup. |
| [v5.0.2](docs/releases/5.0.2.md) | 1 January 2027 | Adults can register by email without an invitation code. |
| [v5.0.3](docs/releases/5.0.3.md) | 1 January 2027 | Netlify follows the private application’s `main` branch for web builds. |
| [v5.0.4](docs/releases/5.0.4.md) | 1 January 2027 | Google sign-in and signup, explicit linking to an existing profile, and email fallback during phone outages. |
| [v5.0.5](docs/releases/5.0.5.md) | 1 January 2027 | Optional personal Groq keys for chat, reviews and scoring on both servers. Setup, replacement and removal are available through the account menu and Settings in the v5.0.5 web build. |

The first two milestones were reconstructed from the named source commits. Their tags were added on 26 September 2026. The v2.0.1 commit already carried its version number and v3.0.1 already had a release tag. There is no v3.0.0 tag. Public documentation tags start at v3.0.2. The December dates identify recorded pilot checks. Milestones from v5.0.3 onward use the UTC release date. GitHub shows the actual publication time for each tag and release.

The private source has a v5.0.2 tag. The public guide went from v5.0.1 to v5.0.3 and includes the [v5.0.2 registration notes](docs/releases/5.0.2.md) in that update.

## Which version am I looking at?

- **Documentation.** The root [VERSION](VERSION) file gives the current release number. Add a `v` prefix to find its Git tag. A tag in the public guide identifies the guides and artwork at that milestone.
- **Private source.** The release tag records the phone API, Cloudflare Worker, web app, shared types and tests together. The four package versions and generated app version match the source `VERSION`.
- **Running service.** Check the [dashboard footer](https://argulab.netlify.app/dashboard) for the last web build published by Netlify and [service status](https://argulab.netlify.app/api/health) for the gateway version and serving mode. A successful health check can come from the backup. It does not prove that the phone or an AI provider is available.

## Maintaining the record

1. Update the releasing app’s version, package manifests, generated version, guide banners, changelog, release notes and diagrams together. Keep the original version and date on historical notes.
2. Run the release checks for the project being updated. Compare the shared notes, version and artwork against the public companion. Review every relative link and image. Publish only the files explicitly allowed in the public repository.
3. Record separate commits for separate milestones and create annotated tags. Keep published commits and tags in place. Make corrections in a new commit.
4. Verify the published tag and the live service independently. A GitHub release alone cannot change the application running on the phone.

[Changelog](CHANGELOG.md) · [Project history](PROJECT_HISTORY.md) · [Phone architecture](docs/STUDIO.md)
