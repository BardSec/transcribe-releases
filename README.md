# Transcribe

A macOS menu-bar app that automatically transcribes your meetings **entirely on your Mac**. Nothing is sent to a server, and audio is never saved.

- Starts and stops on its own with Microsoft Teams, Zoom, Webex and Google Meet (in Chrome or Edge)
- Separates speakers, and lists who is in a Teams call so you can name voices in one click
- On-device meeting summaries with Apple Intelligence: decisions, action items, open questions
- Saves each meeting as a Markdown file in `~/Documents/Transcripts`

The source code is private; this repository hosts signed releases and this guide. Release notes for each version are on the [Releases](../../releases) page.

## Download

Get the latest `Transcribe-<version>.dmg` from **[Releases](../../releases/latest)**. Builds are signed with a Developer ID and notarized by Apple.

Or install with [Homebrew](https://brew.sh):

```bash
brew tap bardsec/tap
brew trust bardsec/tap
brew install --cask bardsec-transcribe
```

The cask is called `bardsec-transcribe` because Homebrew already has an unrelated `transcribe` app.

## Requirements

- macOS 27 or later on a Mac with Apple silicon
- Apple Intelligence turned on, for summaries and Ask Your Meetings (System Settings → Apple Intelligence & Siri). Transcription works without it.

## Getting started

1. Open the DMG and drag **Transcribe** onto **Applications**, then open it. It lives in the menu bar (a waveform icon, which turns into a red record icon while transcribing); there's no Dock icon.
2. On first launch it downloads Apple's speech model and a speaker-separation model. Both are cached; your meeting audio is never uploaded.
3. Grant permissions as they're requested:

| Permission | Used for | Needed? |
|---|---|---|
| Microphone | Transcribing what you say | Yes |
| System Audio Recording | Hearing the other people in the meeting | Yes |
| Accessibility | Speaker names, and detecting a Google Meet tab | Recommended; required for Meet |
| Calendar | Meeting titles and attendees | Optional |
| Reminders | Sending action items to Reminders | Optional |
| Notifications | Alerts when someone says your name | Optional |

4. **Set your name.** Menu → **Settings & Debug → Edit Settings (config.json)**, set `"myDisplayName"` to your name as it appears in meetings, save, then **Reload Settings**. Your own lines are labeled with it, and it powers mention alerts.

## Recording a meeting

### Automatically

With **Auto-start on Meetings** checked, Transcribe starts a few seconds after a meeting app starts using your microphone, and stops about 20 seconds after you leave. Muting doesn't end the recording.

| App | Notes |
|---|---|
| Microsoft Teams | Best supported: the people in the call are listed, so naming a voice is one click. |
| Zoom | The title comes from your Calendar event, since Zoom's window doesn't name the meeting. |
| Webex | Webex app or the older Cisco Webex Meetings app. Title from Calendar. |
| Google Meet | Chrome or Edge only, while a "Meet – …" tab is open. Needs Accessibility. Title from Calendar. |

Use **Meeting Apps** in the menu to turn individual apps on or off.

### By hand

- **Start Transcribing Now:** records the meeting app that's currently in a call.
- **Transcribe All System Audio + Mic:** records everything your Mac plays plus your mic, for any app or site (Meet in Safari, a browser-based meeting, a recorded video). Runs until you stop it.
- **Stop Transcribing** ends either kind.

### During the meeting

The **Live Transcript** window opens when a meeting starts (or from **Show Live Transcript**). It shows:

- the transcript as it's written, with speakers color-coded
- **Speakers:** each voice heard. Type a name and press Return to label a voice for the rest of the meeting.
- **Attendees** from your Calendar event, and **From last time:** open items from the previous meeting with the same title
- **★ Bookmark** (or ⌃⌥⌘B from any app) to star the current moment; bookmarks are listed in the summary

If someone says your name, you get a notification (turn off under **Options → Alert When I'm Mentioned**). For the banner to appear during a recording, turn on System Settings → Notifications → **When mirroring or sharing the display**; macOS counts a recording as sharing.

## After the meeting

Each meeting is saved as a Markdown file in `~/Documents/Transcripts` (menu → **Open Transcripts Folder**), named with the date, time and title. It's autosaved every 30 seconds during the meeting.

If **Options → Summarize After Each Meeting** is on, a summary is added above the transcript: an overview, key points, decisions, action items with owners and due dates, and open questions. For a recurring meeting, last time's open items are marked done, in progress or not mentioned. Summaries can miss or misstate things, so check before sharing.

From the **Last Meeting** menu:

- **Open Transcript**
- **Summarize Again:** after you fix speaker names in the file, re-run the summary with the corrected names
- **Add My Action Items to Reminders**, with due dates worked out from phrases like "next Wednesday"
- **Draft Follow-up Email:** opens a recap in your mail app addressed to the other attendees (it isn't sent until you send it)
- **Copy Notes** / **Copy Transcript:** copies the summary or the transcript, ready to paste into an email, a Teams chat or a document. Formatting carries over where the app supports it; elsewhere it pastes as clean text.

**Other Transcript** does the same for any older file. **Ask Your Meetings…** answers questions across all your transcripts ("What did we decide about the budget?") with links to the passages it used.

## Your microphone

The **Microphone** menu shows which mic is transcribed as you, and lets you pick another. A change applies to the next recording.

Audio interfaces with many inputs (a podcast or streaming interface, for example) send several channels, and only one is your mic. Choose your device in the Microphone menu, then **Find My Voice Channel…**: talk for five seconds and Transcribe picks the channel your voice is on.

## Speaker names

Other people's voices are separated automatically (up to 4 voices by default) and labeled Speaker 1, Speaker 2 and so on. Teams doesn't tell other apps who is talking, so voices can't be named automatically. It does show who is in the call: with Accessibility allowed, the Live Transcript window lists them under **In the call**, and they're the first choices when you fix a name. For any app, you can also type a name next to each voice under **Speakers** in the Live Transcript window.

**Fixing a wrong name:** click the speaker's name on the line in the Live Transcript.

- **This line** changes only that line.
- **Voice N from this line on** renames the voice from that point. Use it when one voice was one person early in the meeting and someone else later; speaker separation sometimes reuses a voice like that in long meetings.

Fixes made after the meeting update the saved file; then use **Last Meeting → Summarize Again** so the summary uses the right names. For an older meeting, edit the names in the Markdown file instead.

## Settings

Most settings are in the menu. For the rest, use **Settings & Debug → Edit Settings (config.json)**, then **Reload Settings**:

| Setting | Default | What it does |
|---|---|---|
| `myDisplayName` | empty | Your name in transcripts and for mention alerts. **Set this.** |
| `transcriptsDirectory` | `~/Documents/Transcripts` | Where transcripts are saved |
| `mentionKeywords` | `[]` | Extra words that trigger a mention alert (your name is always included) |
| `calendarEnabled` | `true` | Use the Calendar event for title and attendees |
| `remindersListName` | `Meeting Action Items` | Reminders list for action items |
| `remindersOnlyMine` | `true` | Send only your own action items to Reminders |
| `openTranscriptOnStart` | `true` | Open Live Transcript when a meeting starts |
| `checkForUpdates` | `true` | Look for a new version when Transcribe opens and once a day. It only adds a menu item, never interrupts |
| `removeMicEcho` | `true` | On speakers instead of headphones, your mic hears the other people too. This leaves out your lines that repeat what they said at the same moment |
| `endDelaySeconds` | `20` | How long a meeting app must be quiet before the recording stops |
| `diarizerModel` | `sortformer` | `lseend` handles up to 10 voices, for larger meetings |

**Vocabulary:** names and terms the speech model often gets wrong (people, products, acronyms) go in **Settings & Debug → Edit Vocabulary (vocabulary.txt)**, one per line. Near-misses are corrected after transcription. Attendee names from your Calendar are added automatically.

## Troubleshooting

- **Other people are missing from the transcript, or you get "Transcribe isn't hearing the meeting":** System Settings → Privacy & Security → Screen & System Audio Recording → *System Audio Recording Only* → turn on Transcribe. Without it, macOS gives the app silence instead of an error.
- **Other people's words show up under your name:** you're probably on speakers, so your mic hears them. Check `removeMicEcho` is `true`, or use headphones for the cleanest transcript.
- **Your own words are missing:** check the Microphone menu shows the mic you talk into. On an audio interface, use **Find My Voice Channel…**.
- **No alert when someone says your name:**
  - System Settings → Notifications → Transcribe → turn on **Allow notifications** (the menu shows **Allow Notifications (mention alerts)…** when they're off).
  - System Settings → Notifications → turn on **When mirroring or sharing the display**. macOS counts a running recording as sharing and otherwise hides banners, so alerts only appear in Notification Center.
  - Check `myDisplayName` is set, and that a Focus mode isn't silencing alerts.
- **Google Meet doesn't start automatically:** use Chrome or Edge, grant Accessibility (menu → **Grant Accessibility Access**), and keep the Meet tab open. In Safari, use **Transcribe All System Audio + Mic**.
- **Live Transcript is hidden:** menu → **Show Live Transcript**.
- **Something else:** `~/Library/Logs/Transcribe/transcribe.log` records when meetings start and stop and how much audio was heard. It never contains transcript text or names, so it's safe to share when reporting a problem.

## Known limitations

- Speakers are numbered until you name them. In Teams the people in the call are offered as names; in Zoom, Webex and Meet you type them.
- Google Meet audio is captured from the whole browser, so sound from other tabs (a video, for example) is transcribed too. Pause other tabs during a Meet call.
- AirPods and other Bluetooth headsets: update to 0.6.3 or later. Earlier versions garbled the other people's words when a Bluetooth headset was in use.
- Switching audio output mid-meeting (connecting AirPods, for example) can stop the capture. Stop and start again from the menu.
- Very short replies ("Yes.") may be credited to the previous speaker, and in long meetings one voice can switch to a different person. Click a line's name to fix either.
- The default speaker separation tracks up to 4 voices; set `diarizerModel` to `lseend` for larger meetings.

## Updating and uninstalling

- **Update:** choose **Check for Updates…** in the menu. When a new version is out, **Update to Transcribe X…** also appears on its own; it shows what's new, then installs the update and reopens Transcribe (not during a meeting). Settings, permissions and transcripts are kept. Version 0.6.3 and earlier don't have this: update those once by downloading the new DMG or with `brew upgrade --cask bardsec-transcribe`.
- **Uninstall:** quit Transcribe and delete it from Applications (or `brew uninstall --cask bardsec-transcribe`). To also remove settings and logs, delete `~/Library/Application Support/Transcribe` and `~/Library/Logs/Transcribe` (or use `brew uninstall --zap --cask bardsec-transcribe`). Your transcripts in `~/Documents/Transcripts` are never removed.

## Privacy and records

Speech recognition, speaker separation, summaries and Ask Your Meetings all run on your Mac; Apple Intelligence's on-device model is used, not Private Cloud Compute. The only network use is downloading the speech and speaker-separation models on first launch, and checking GitHub for new versions (turn off with `checkForUpdates`; nothing about you or your meetings is sent). An update is installed only if it's signed by the same developer and passes Gatekeeper. Audio exists only in memory while it's processed; only text is written to disk.

A transcript is as sensitive as the conversation it records. Depending on your organization, transcripts may be public records, may fall under a legal hold, or may contain regulated information. Check your organization's policies, store transcripts where that information is allowed, and let participants know you're transcribing: meeting apps show them no banner for this tool.

## Feedback

Report problems or ideas in [Issues](../../issues). Please don't attach transcripts or anything from a meeting; the diagnostics log is fine.
