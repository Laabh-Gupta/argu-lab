[arguLab](README.md) / **Practice guide** · [Phone + cloud](docs/STUDIO.md) · [v5.0.5 notes](docs/releases/5.0.5.md)

# Choose a conversation to practice

**Release: v5.0.5**

Pick a room by the skill you want to repeat. Try the same topic in two rooms to see how your approach changes when you have to defend a proposal, negotiate its cost or explain it to an audience.

![Nine practice rooms grouped into Make your case, Find your voice and Read the room.](docs/assets/practice-atlas.svg)

## Using the dashboard

- **Overview** shows your latest unfinished session. Choose **Resume** to return to that room. On a first visit you can pick a starter topic.
- **Rooms** opens the full directory. Use the search button, **Ctrl K** or **⌘ K** to find a page, a room or a saved topic.
- **History** filters by topic, room or status. **Pending** means a completed session is still waiting for a review.
- **Progress** shows all 14 individual skill averages. The fifteenth score is the overall rating. Change the summary period or print the weekly report.
- **Practice activity** counts completed sessions. Open a point to see its day or week. Select **Daily goal** to choose a target between one and ten.

[See Paper on a desktop](docs/assets/overview-paper.png) · [On a phone](docs/assets/overview-mobile.png) · [In Dark](docs/assets/overview-dark.png)

## Nine ways to practice

| Make your case | Your task | Try this |
| --- | --- | --- |
| **Debate Arena** | Defend a claim and respond to challenges. | Should the city make buses free? |
| **Negotiation** | Balance priorities and trade concessions. | Agree on a fare discount without cutting routes. |
| **Case Discussion** | Weigh evidence and recommend a decision. | Decide which two routes deserve extra buses. |

| Find your voice | Your task | Try this |
| --- | --- | --- |
| **Interview Simulator** | Choose a role and answer follow-up questions. | Apply to lead the city's transport team. |
| **Public Speaking** | Organize a speech for a particular audience. | Explain the new fares at a town meeting. |
| **Extempore** | Prepare briefly for a generated topic and respond against the clock. | Make one claim, give an example and close. |

| Read the room | Your task | Try this |
| --- | --- | --- |
| **Group Discussion** | Join an AI moderator and simulated participants. | Build on one point before disagreeing with another. |
| **Real-World Simulation** | Respond to stakeholders as events unfold. | Explain a service delay to commuters. |
| **Observer Mode** | Read a generated exchange and answer analysis questions. | Identify a claim the group never tested. |

The examples suggest practice goals. Rooms with generated prompts supply their own scenarios. Other participants are simulated by AI. You can request responses in English, Hindi or a mix of both.

## From first draft to review

1. **Choose a topic and difficulty.** Set a role where the room supports one.
2. **Type or record.** Pause, resume, play back or download a recording locally. Select **Transcribe** to send the audio for processing. Review the text before choosing **Send**. The recorder allows two minutes and uploads are limited to 4 MB.
3. **Reflect on the exchange.** Thinking View explains argument techniques where available. A review can score 15 dimensions and suggest what to try next. Change preset or custom weights to recalculate a score without adding a completion.
4. **Come back to it.** Resume a saved conversation or compare finished sessions using activity, streaks, levels, achievements and skill trends.

Scores describe submitted text. They cannot assess pronunciation or predict an exam or hiring decision. Check factual claims independently, including any evidence the AI suggests.

## Using your own Groq key

Once your dashboard shows **v5.0.5** or later, sign in and select **Set up my key** on Overview. Choose **Not now** to keep using shared access. You can return through **Account menu → API keys** or **Settings → Manage API keys**.

1. Open [Groq Console](https://console.groq.com/keys) and sign in.
2. Choose **Create API Key** and name the key for arguLab.
3. Copy it before closing the Groq dialog. Keep the full value private.
4. Back in arguLab, select **Add Groq key**, paste it into the masked box and choose **Check and use this key**.

**See the v5.0.5 screens** · [Profile menu](docs/assets/groq-menu.png) · [Four setup steps](docs/assets/groq-page.png) · [Mobile key dialog](docs/assets/groq-mobile-dialog.png)

**Connected** shows the last four characters. One key covers chat, exercises, scoring and reviews on the phone server and cloud backup. Whisper transcription stays on shared access. Your Groq plan and arguLab's practice limits still apply.

**Replace key** checks a new key before changing the saved one. **Remove key** clears it from this browser. To revoke a key everywhere, delete it in Groq Console. [How key storage works](docs/PRIVACY_AND_ACCESSIBILITY.md).

## Where to sign in

[Sign in to arguLab](https://argulab.netlify.app) with the email account you use for the phone app. To [create an account](https://argulab.netlify.app/signup), enter a display name, email address and password, confirm you’re 18 or older and accept the [Terms](https://argulab.netlify.app/terms). You can sign up without a code while the phone is online. Only signed-in adults can use AI practice.

A Galaxy A51 runs the API and stores account history in PostgreSQL. Signing in on a second device retrieves saved work from the same account. Drafts saved only in one browser can stay on that device. An account from the retired service is separate.

### If the phone goes offline

The banner tells you whether arguLab can save your next turn. During an outage, new accounts, profile changes, full exports, history clearing, account deletion and community features wait for the phone.

| What you see | What you can do |
| --- | --- |
| **Using the backup server** | Open your latest saved session. With AI available, continue or start another practice. When shared access pauses, use a personal key for text practice or keep a draft for later. |
| **Syncing to the phone** | Continue practicing while arguLab checks each save. Older history may still be missing. |
| **Phone server restored** | Check your full history. Sign in again if you used a temporary login. |
| **Backup delayed** | Keep working on the phone server. arguLab will retry the backup. |
| **arguLab is unreachable** | Keep this tab open and preserve its site data. A local draft may be your only copy. |

An existing email account can sign in on another device for up to one hour during an outage. That temporary login ends when arguLab switches back, even if the hour has not elapsed. [See how arguLab recovers saved work](docs/STUDIO.md).

## Save a copy and choose what others see

| Goal | What to use |
| --- | --- |
| Keep one discussion | Create a text report or use Print to save a PDF. |
| Take a copy of your data | Export practice or account records as JSON. Save recordings separately from the recording tab. |
| Share progress | Opt into the leaderboard with a display name and totals. Your email and transcripts stay out of the listing. |
| Remove data | Open **Settings → Your data** to clear history or delete an account. Keep any exports you need first. |

The dashboard starts in Paper. The top bar names the active theme and cycles through Paper, Light and Dark. Choose System in Settings to match your device. Larger text, keyboard navigation, visible focus and reduced motion are available. **Listen** uses a browser or operating-system voice. You can type every answer without enabling a microphone.

[Data and accessibility](docs/PRIVACY_AND_ACCESSIBILITY.md) · [AI tasks and limits](docs/ai/README.md) · [Engineering](docs/ENGINEERING.md) · [Project history](PROJECT_HISTORY.md)
