[ArguLab](README.md) / Release history

# Reading ArguLab versions

**Release: v5.0.0**

![Selected milestones from the MindForge prototype to Paper.](docs/assets/release-map.svg)

**v3** records the first hosted releases. **v4** covers the independent Studio phone pilot. **v5** returns to the hosted app for a major dashboard redesign. No account transfer is needed. Payments remain outside these releases.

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

The first two milestones were reconstructed from the named source commits. Their tags were added on 26 September 2026. The v2.0.1 commit already carried its version number and v3.0.1 already had a release tag. There is no v3.0.0 tag. Public documentation tags start at v3.0.2. The December dates identify recorded pilot checks. GitHub shows the actual publication time for each tag and release.

## Which version am I looking at?

- **Documentation.** The root `VERSION` stores `5.0.0`. The corresponding Git tag is `v5.0.0`. A tag in the public guide identifies the guides and artwork at that milestone.
- **Studio.** The local build reads its own `VERSION`. Its four package manifests and generated app version must match. Published documentation can precede a deployment. Check the [Studio health response](https://argulab-studio.netlify.app/api/health) for the running build and its active serving mode.
- **Original app.** The [original health response](https://argulab.netlify.app/api/health) reports the hosted build. v5.0.0 preserves the previous hosted database, accounts and policy acknowledgements.

## Maintaining the record

1. Update the releasing app’s version, package manifests, generated version, guide banners, changelog, release notes and diagrams together. Keep the original version and date on historical notes.
2. Run the release checks for the project being updated. Compare the shared notes, version and artwork against the public companion. Review every relative link and image. Publish only the files explicitly allowed in the public repository.
3. Record separate commits for separate milestones and create annotated tags. Keep published commits and tags in place. Make corrections in a new commit.
4. Verify the published tag and the live service independently. A GitHub release alone cannot change the application running on the phone.

[Changelog](CHANGELOG.md) · [Project history](PROJECT_HISTORY.md) · [Studio architecture](docs/STUDIO.md)
