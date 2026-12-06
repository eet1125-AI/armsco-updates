# armsco-updates

This is a **public** repository that holds only finished files for Eric Taylor's apps. There is no source code here. Each app's own (private) repo builds on GitHub Actions and uploads its output here using the `UPDATES_TOKEN` secret. Don't put source code, signing keys, passwords or customer data in this repo. Anyone can read it.

## What lives here
**Releases = in-app update channels.** Each app checks `https://github.com/eet1125-AI/armsco-updates/releases/download/<channel>/version.json` and downloads the APK named there.

| Channel (release tag) | App | Source repo |
|---|---|---|
| `sitesurvey` | Site Visit Assessment (`SiteVisit.apk`) | Sitesurvey |
| `repairreporter` | Repair Reporter (`RepairReporter.apk`) | RepairReporter |
| `fieldrequests` | Request Hub (`FieldRequests.apk`; it keeps its old name on purpose) | FieldRequests |
| `task-manager`, `todo` | To Do Manager (`ToDoManager.apk`; channel keeps the old name; `todo` serves old To-Do installs) | TodoManager |
| `voicelog`, `voicelog-lite` | Eric's Voice Log full / lite | VoiceLog |
| `firedoor` | Drop Test / PM (`DropTestPM.apk`; versionCode = run number + 1000) | DropTestPM |

`version.json` looks like `{"versionCode": <GitHub run number>, "versionName": "...", "notes": "", "apk": "<file>.apk"}`.

**`gh-pages` branch = GitHub Pages.** `tasks/index.html` is Task Manager's web version (https://eet1125-ai.github.io/armsco-updates/tasks/). It's published by TodoManager's "Publish web version" workflow from `web/index.html` in that repo.

## Rules
- Don't edit releases or `gh-pages` by hand. Change the source repo and let its workflow publish. A hand edit gets overwritten, or it breaks updates if the `versionCode` goes backwards.
- Never rename or delete a channel. Installed apps have the channel name built in, so they would stop getting updates.
- Notie-Blok and WAVE ENTITY don't use this repo. Notie-Blok publishes releases in its own repo, and WAVE ENTITY deploys to its own GitHub Pages.

## About Eric
He co-owns ARMSCO Doors & Docks (Houston), isn't a programmer, and works mostly from his phone through Claude. Explain things in plain words.
