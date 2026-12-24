# UI: components, onboarding, hooks and settings storage

Part of the OpenWhispr technical reference. The map of all documents is in the root `CLAUDE.md`.

## React components (src/components/)

- **App.jsx** (`src/App.jsx`): Main dictation interface with recording states
- **ControlPanel.tsx**: Settings, history, model management UI
- **OnboardingFlow.tsx**: First-time setup wizard over a versioned, route-based step machine (`src/components/onboarding/flow.ts`; session persisted in `onboardingSessionV2`). Routes vary by auth path (account vs guest), policy (agent allowed), and setup mode (cloud / BYOK / local / enterprise); step components live in `src/components/onboarding/`
- **onboarding/LocalSetupStep.tsx**: The "We recommend these settings" screen, the one step of the Local route. `src/config/localSetup.ts` (pure) picks from `src/models/localSetupTable.json` (data only, keyed by machine type; Macs by chip): dictation by language and allow-list, cleanup and the assistant by machine, hiding rows the policy doesn't approve. A row too slow for the computer reads as "Not enough memory" with no figures and shows no switch; one short of memory shows the figures. `useLocalSetupDownloads.ts` and `localSetupDownloadState.ts` run the downloads one at a time, and on a GPU PC the Vulkan pack (`graphicsPack`) rides with the first text row but still downloads if that row fails. Nothing is written before Proceed, which opens once dictation is on disk: `localSetupSettings.ts` writes every switched-off, unavailable or hidden scope as mode `local` with no model, never `openwhispr`, and rows still downloading stay off until their model lands. `BackgroundModelDownloadTray.tsx` carries on after Proceed and across a quit: it resumes a pending row (`pendingLocalModels.ts`) unless Settings has since answered its scopes or policy denies it, stops retrying by itself after 3 failures (the row keeps a Retry), and fetches a pack still on its way. Under `AppRouter`, a policy refetch for the same account keeps a download-owning step mounted (`keepsOnboardingStepThroughPolicyRefetch`)
- **PostMigrationOnboarding.tsx**: One-time modal for users returning from the pre-Gizmo bundle ID; reuses `PermissionsSection` to walk through re-granting Microphone, Accessibility, and System Audio. Triggered by `postMigrationDetector.js` (see Helper Modules)
- **SettingsPage.tsx**: Comprehensive settings interface
- **WhisperModelPicker.tsx**: Model selection and download UI
- **ui/**: Reusable UI components (buttons, cards, inputs, etc.)
- **ui/DropZone.tsx** and **ui/LineNumberedTextarea.tsx**: the keyboard-reachable drop zone that Upload audio and Upload skill share, and a plain-text editor with a line-number gutter whose lines never wrap, so each number stays beside its line

## Onboarding helpers (main process)

- **postMigrationDetector.js**: Detects users returning from the pre-Gizmo bundle ID via a `.bundle-migrated` sentinel in userData; consumed by `ipcHandlers.js` to drive the `PostMigrationOnboarding` modal
- **permissionGuideManager.js**: macOS onboarding permission overlay — a frameless always-on-top window anchored to the bottom of the System Settings window (placement in `permissionGuidePlacement.js`, pure), polled one read at a time via `settingsWindowState.js` (exec of `macos-window-bounds`). Steps aside for authorization prompts, other apps and a dialog on another Space; closes when the dialog closes; never subscribes to the control panel's `hide` (occlusion fires it), so `hideControlPanelToTray()` closes it explicitly. Renderer side: `permissionGuideController.ts` (pure state machine, unit-tested) + `usePermissionGuide.ts`
- **computerProfile.js**: Reads the computer for onboarding's local setup in the main process, cached (`get-computer-profile`): model name (never the hostname or serial), chip or processor, installed memory, graphics, Parakeet support and every preferred system language as tags. Each read fails soft with a default, the GPU read is capped at 3 s, and nothing is logged or sent. Renderer side: `src/hooks/useComputerProfile.ts`
- **localSetupSpace.js**: Free disk space for local setup (`get-local-setup-space`) plus the unpack factors the downloads reserve (shared with `whisper.js`, `parakeet.js` and `gpuBinaryManager.js`). A folder that doesn't exist yet reads from its nearest parent; a failed read counts as room to spare, as the downloads' own check does. Renderer side: `useLocalSetupSpace.ts`

## React Hooks (src/hooks/)

- **useAudioRecording.js**: MediaRecorder API wrapper with error handling
- **useLiveTranscriptPanel.js**: Live transcript panel lifecycle (entrance choreography, buffered text scheduler, measure-then-reveal resize pipeline, preview IPC wiring)
- **useMainWindowSizeOwner.js**: Single owner of the main window size: the Live Transcript panel, then the ladder (error > menu > toast > pill > base), and the dictation-error pill handoff
- **useWindowResizeCompensation.js**: Masks split native setBounds frames via CSS-variable counter-translation
- **useMainProcessNotifications.tsx**: Main-process notifications (hotkey fallback, GPU fallback, learned corrections) as toasts
- **useClipboard.ts**: Clipboard operations hook
- **useDialogs.ts**: Electron dialog integration
- **useHotkey.js**: Hotkey state management
- **useLocalStorage.ts**: Type-safe localStorage wrapper
- **usePermissions.ts**: System permission checks and settings access
  - `openMicPrivacySettings()`: Opens OS microphone privacy settings
  - `openSoundInputSettings()`: Opens OS sound input device settings
  - `openAccessibilitySettings()`: Opens OS accessibility settings (macOS only)
- **useSettings.ts**: Application settings management
- **useWhisper.ts**: Whisper binary availability check

## Settings Storage

Settings stored in localStorage with these keys:

- `whisperModel`: Selected Whisper model
- `useLocalWhisper`: Boolean for local vs cloud
- `language`: Selected language code
- `agentName`: User's custom agent name
- `reasoningModel`: Selected AI model for processing
- `reasoningProvider`: AI provider (openai/anthropic/gemini/local)
- `hotkey`: Custom hotkey configuration
- `hasCompletedOnboarding`: Onboarding completion flag
- `customDictionary`: JSON array of words/phrases for improved transcription accuracy
- `keepLocalModelLoaded`: Keeps the shared llama-server loaded instead of unloading it after 5 idle minutes (#1207; default off). Synced to main with `sync-startup-preferences`, outside its policy gate; `LlamaServerManager.setKeepResident` acts only on a change, since every window resyncs on load
- `unloadTranscriptionModelWhenIdle`: Stops the local whisper-server after 15 idle minutes to free RAM and GPU memory (#3184; default off). Synced to main with `sync-startup-preferences` (outside its policy gate) and persisted as `WHISPER_UNLOAD_WHEN_IDLE` in `userData/.env` so startup skips pre-warming; `dictationSpeechPrewarm` reloads Whisper on demand when a dictation or assistant take begins, and holds off the unload while it runs (a local Whisper meeting does too). A wake from sleep unloads instead of re-warming, and the next transcription retries a GPU that wasn't ready
- `toneStyleEnabled`, `toneStyles`: whether Tone & Style is on (the setup dialog's Finish, or Settings' Tones & voices switch) and the tone picked per kind of app (JSON, normalized by `normalizeToneStyles`)
- `appDictationRules`: App & website rules (JSON, at most 100, device-wide, normalized by `normalizeAppRules`; see Tone & Style)
- `customTransforms`, `transformHotkeys`: the transforms (JSON, at most 50, per device) and the shortcut of each by id; main keeps the shortcuts in `.env` too (`TRANSFORM_HOTKEYS`), so they bind at launch (see §23)
- `meetingDetectionIgnoredApps`: Apps the user marked "not a meeting" from an audio prompt (`[{ id, name }]`, ids from `meetingCaptureApps.js`), synced to main with `sync-notification-preferences` and listed under Settings → General → Notifications → Ignored apps. Malformed entries are dropped when read (`parseIgnoredApps`)
- `meetingMicChannel`: The microphone input Note Recording streams (`0` Input 1, the default; `1` Input 2); `meetingMicChannelHintDismissed`: the user turned down the recording's offer to switch to Input 2, so it isn't offered again
- `emailDraftTarget`: Where email drafts open (`auto`, `gmail`, `gmailSend`, `outlookWork`, `outlookPersonal`, `mailto`); `gmailSend` sends through the Gmail connector's approval card ("Send from chat (Gmail)"); an unknown value reads as `auto`

Secret env vars (the BYOK API keys listed in `src/config/secretKeys.js` plus the Corti, custom endpoint, self-hosted header and enterprise cloud creds — see `SECRET_KEYS` in `environment.js`) are encrypted at rest via Electron `safeStorage` and stored as per-key files under `userData/secure-keys/`. They are loaded into `process.env` at startup by `EnvironmentManager.init()`. Renderer reads them via IPC (`get-*-key`) and writes via debounced IPC (`save-*-key`). On Linux without a keyring, secrets fall back to plaintext.

Non-secret env vars persisted to `.env` (via `saveAllKeysToEnvFile()`):

- `LOCAL_TRANSCRIPTION_PROVIDER`: Transcription engine (`nvidia` for Parakeet)
- `PARAKEET_MODEL`: Selected Parakeet model name (e.g., `parakeet-tdt-0.6b-v3`)
- `ANNOTATE_KEY`: Screen Annotation hotkey (empty until the user sets one)
- `OPENWHISPR_LOG_LEVEL`: Log level written by the Settings debug toggle (`set-debug-logging`): `debug` when on, `info` when off
