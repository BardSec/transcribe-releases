# Transcribe

Downloads for **Transcribe**, a macOS menu-bar app that automatically transcribes your meetings **entirely on your Mac**. Nothing is sent to a server, and audio is never saved.

- Starts and stops on its own with Microsoft Teams, Zoom, Webex and Google Meet (in Chrome or Edge)
- Separates speakers, and names them where the meeting app shows who is talking
- Optional on-device meeting summaries with Apple Intelligence
- Saves each meeting as a Markdown file in `~/Documents/Transcripts`

The source code is private; this repository only hosts signed releases.

## Download

Get the latest `Transcribe-<version>.dmg` from **[Releases](../../releases/latest)**.

Builds are signed with a Developer ID and notarized by Apple.

Or install with [Homebrew](https://brew.sh):

```bash
brew tap bardsec/tap
brew trust bardsec/tap
brew install --cask bardsec-transcribe
```

`brew upgrade --cask bardsec-transcribe` installs new versions.

## Requirements

- macOS 27 or later
- A Mac with Apple silicon

## Install

1. Open the DMG and drag **Transcribe** onto **Applications**.
2. Open Transcribe from Applications. It runs in the menu bar (no Dock icon).
3. Grant the permissions it asks for:

| Permission | Used for |
|---|---|
| Microphone | Transcribing what you say |
| System Audio Recording | Hearing the other people in the meeting |
| Accessibility | Reading who is speaking, and detecting Google Meet tabs |
| Calendar (optional) | Meeting titles and attendees |
| Reminders (optional) | Sending action items to Reminders |

To update, download the new DMG and replace the app in Applications. Your settings and transcripts are kept.

## Privacy and records

Speech recognition, speaker separation and summaries all run on your Mac. Transcripts are plain text files saved locally.

A transcript is as sensitive as the conversation it records. Depending on your organization, transcripts may be public records, may fall under a legal hold, or may contain regulated information. Check your organization's policies, store transcripts where that information is allowed, and let participants know you're transcribing; meeting apps show them no banner for this tool.

## Feedback

Report problems or ideas in [Issues](../../issues). Please don't attach transcripts or anything from a meeting.
