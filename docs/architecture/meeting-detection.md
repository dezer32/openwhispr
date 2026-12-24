# Meeting detection

Part of the OpenWhispr technical reference. The map of all documents is in the root `CLAUDE.md`.

## Meeting Detection (Event-Driven)

Detects meetings via three independent sources, orchestrated by `MeetingDetectionEngine`:

**Architecture**:

- `MeetingDetectionEngine` listens to events from `MeetingProcessDetector` and `AudioActivityDetector`
- `CalendarReminderScheduler` provides calendar context (imminent events, active meetings) from the shared `calendar_events` table, fed by the Google/Microsoft/Apple calendar managers
- All three sources feed into a unified notification pipeline

**Process Detection** (known meeting apps — Zoom, Teams, Webex, FaceTime):

- macOS: `systemPreferences.subscribeWorkspaceNotification` — zero CPU, instant detection
- Windows/Linux: `processListCache` shared polling (30s interval, `ps-list` npm)
- Context-only: a running meeting app never prompts by itself (FaceTime idles in the background). It corroborates unattributed macOS device activity (below) and drives the auto-end process-exit fast path

**Microphone Detection** (unscheduled/browser meetings like Google Meet):

- macOS: `macos-mic-listener` binary — CoreAudio process-object input monitoring, excluding the background `com.apple.CoreSpeech` service (it runs input during ordinary playback). `CAPABILITY PID` transitions prompt on their own. `CAPABILITY AGGREGATE` device activity (no process objects — roughly macOS < 14.2 — or a transient snapshot failure) includes playback on combined input/output devices, so it prompts only while a known meeting app is running; the helper retries PID monitoring every 30s from its heartbeat and the detector accepts the later `CAPABILITY PID`. Capability is logged at info level; `sustained-audio-detected` carries `attributed`
- Windows: `windows-mic-listener.exe` — WASAPI `IAudioSessionManager2` session monitoring; self-mic exclusion happens in JavaScript using current OpenWhispr and capture-helper PIDs
- Linux: `pactl subscribe` — PulseAudio source-output events. Production captures (`media.role=production`, e.g. OBS) and sink-monitor captures (`stream.capture.sink=true`) still hold the mic for auto-end but don't prompt. Peak meters (PipeWire `stream.monitor=true`, PulseAudio's `peaks` resampler; e.g. KDE's PlasmaPA volume meters, pavucontrol) neither prompt nor hold the mic, since they carry levels and stay open as long as their process lives; the unfiltered fallbacks (a failed or JSON-less `pactl` listing, a failed excluded-pid lookup while polling, `pw-cli`) can't tell them apart
- Windows/Linux: Fall back to polling if the native binary/command is unavailable. macOS has no safe polling signal: a missing binary pauses audio prompts, a crashed listener is respawned with exponential backoff (5s → 60s), and meanwhile only calendar reminders prompt while auto-end uses its existing silence fallback

**Calendar Reminders** (scheduled meetings):

- `CalendarReminderScheduler` fires `meetingDetectionEngine.handleCalendarReminder(event)` 1 minute before the scheduled start (`MEETING_REMINDER_LEAD_MS`) — no native OS notifications; all meeting prompts use the in-app overlay so they survive Focus/DND and screen-share notification muting
- Calendar-sourced prompts show a Join primary action when the event has a meeting link (`getMeetingJoinUrl` in `src/helpers/meetingJoinUrl.js`, shared with the renderer's Upcoming Meetings join button) — Join opens the link and starts the note

**UX Rules**:

- All prompts render in one always-on-top overlay window (`MeetingNotificationCard`), content-protected so it never appears in screen shares
- Prompt copy is derived in the renderer from `{ variant, event, joinUrl }` (`meetingNotification.*` i18n keys); variants: `detected` (mic evidence), `starting` (calendar event not yet started), `underway` (event in progress)
- Per-source notification prefs: `notifyCalendarReminders` gates calendar prompts, `notifyMeetingDetection` gates mic/process prompts and, with `notificationsEnabled`, whether the mic and process detectors run at all (`meetingProcessDetection` additionally gates the process detector); nothing runs until the renderer has synced the saved snapshot
- During recording (tap-to-talk or push-to-talk): ALL notifications suppressed
- After recording: 2.5s cooldown before showing queued notifications
- Multiple signals coalesced: one overlay at a time; a newer prompt replaces the current one
- Calendar-aware: if an ongoing or imminent calendar event exists, the prompt shows the event name and links the note to the event
- Active meeting recording (meeting mode): all detections suppressed
- One recording at a time, one meeting per note: while one is live (`_recordingSession`, set once its provider connects; it keeps `calendarEventId`, so the event is still recognized after a recovery copy), Join & transcribe or a notification card's Start or Join for another meeting stops it first (`_stopRecordingForSwitch`: `meeting-stop-requested` to its renderer, which stops with reason `user`; main waits up to 5 s for the session to end, then runs the normal start, and the pill names the stopped note through `meeting-recording-switched`). A join or card for the meeting already recording, and the hotkey, tray and pill's manual start, open the live note instead (`_showActiveRecordingNote`; the control panel follows it to a recovery copy and closes open modals). A notes-only join, an invite-refused join, or one under `meetings.transcriptionStart: "manual"` opens the event's note beside the recording without stopping it. In the renderer, `startRecording` never answers for a note it isn't recording: once a start has passed meeting admission it answers `true` to the owning note and `"busy"` to any other (the "Another note is recording" toast), and `handleMeetingRecordingRequest` then releases that request's note session without restoring the meeting layout
- An audio prompt raised by one named app offers "Not a meeting? Don't ask for <app>" (#3412): that app's captures stop prompting (Windows, Linux, and macOS in PID mode; macOS aggregate activity has no PID) but still hold the mic for auto-end, and the card closes without the dismissal cooldown, re-checking the mic so a call that started while it was open still prompts. A capture whose app is still being looked up, or can't be named, counts as a meeting, and a prompt with one names no app; the prompt waits up to 3 s past the 2 s threshold for a pending lookup, so a slow process listing doesn't let an ignored app prompt. The link is never offered on a prompt matched to a calendar event, or for a browser or calling app (`isIgnorableCaptureApp`: browsers per `toneAppCategories.js`, Zoom, Teams, Webex, FaceTime's daemons, Slack, Discord, WebKit's GPU process), since the id covers every use of the app
- Workspace policy `meetings.transcriptionStart: "manual"` (desktop 1.11.1+; older builds ignore it) stops automatic starts: new note, meeting prompt and calendar join open the note without capturing, while Record and the hotkey, tray and pill still start. Requests carry a `noteSessionId`; `useMeetingAutoTranscriptionCheck` is read after every async step up to the first capture, and a request it suppresses isn't replayed. Under automatic, a recording policy already refuses isn't suppressed, so `startRecording` still explains why; under manual the note just opens, since nobody asked for that recording. A suppressed note releases meeting mode at once (`markMeetingNoteOnly`) so later meetings prompt, even with the note left open or hidden in the tray; until a calendar event ends, only that event's reminder and the first mic detection after joining stay quiet, queued ones included. A token the server hasn't refused (`hasUsableCredential`) isn't a guest, so a sign-in in progress or a stale offline profile waits for its policy. Recording from that note takes the hold back until Stop

**Binary Distribution**:

- macOS: Compiled from Swift source via `scripts/build-macos-mic-listener.js` during `compile:native`
- Windows: Prebuilt binary downloaded via `scripts/download-windows-mic-listener.js` during `prebuild:win`
- CI workflow: `.github/workflows/build-windows-mic-listener.yml` auto-builds on push to main

**Calendar Sync Resilience**:

- 10s socket timeout on all Google Calendar API requests
- Exponential backoff on consecutive failures: 2min → 4min → 8min → cap 30min
- Reset to normal 2min interval on any successful sync

## Modules

- **meetingDetectionEngine.js**: Orchestrates meeting detection from all sources
  - Gates notifications during recording (tap-to-talk and push-to-talk)
  - Post-recording cooldown (2.5s) before showing queued notifications
  - Priority-based coalescing (process > audio) — one notification, not three
  - Both detectors start off and only run once the renderer has synced its saved notification preferences (`sync-notification-preferences`); they stop when meeting prompts are disabled and restart when re-enabled. The derivation lives in `meetingDetectionPreferencePolicy.js` (pure, unit-tested in `test/helpers/meetingDetectionPreferencePolicy.test.js`); `ipcHandlers.js` is a thin adapter over it
- **meetingProcessDetector.js**: Detects running meeting apps
  - macOS: Event-driven via `systemPreferences.subscribeWorkspaceNotification` (zero CPU)
  - Windows/Linux: Shared `processListCache` polling (30s interval)
  - Scans are start-generation guarded: a process-list read that completes after `stop()` or a newer `start()` is discarded, since the detector is now stopped and started at runtime (notification toggles, auto-end sessions)
- **audioActivityDetector.js**: Detects microphone usage for unscheduled meetings
  - macOS: Event-driven via `macos-mic-listener` binary (CoreAudio process objects; aggregate device activity prompts only while a known meeting app is running)
  - Windows: Event-driven via `windows-mic-listener.exe` (WASAPI sessions, self-PID exclusion)
  - Linux: Event-driven via `pactl subscribe` (PulseAudio source-output events)
  - Windows/Linux: Graceful fallback to polling if the native approach fails; macOS has no safe polling signal and respawns the listener with backoff instead
- **processListCache.js**: Shared singleton process list cache (5s TTL, `ps-list` npm)
- **meetingCaptureApps.js**: Names the app behind a capture PID for meeting detection, from `processListCache`: macOS takes the outermost `.app` bundle in the executable path (ps-list reports a long, spaced path as `name`, not `path`), Windows the image name, Linux the executable; Windows' unattributable pid 0 is never named. `AudioActivityDetector` looks up each external capture, and its ignore list and the prompt use the result
