# OpenWhispr Guide for AI Assistants

## Response Style

Keep responses focused, brief, and concise. Keep disclaimers and caveats short, and spend most of the response on the main answer. When asked to explain something, give a high-level summary unless an in-depth explanation is specifically requested.

## How This Guide Is Organized

This file holds only what every session needs. The rest of the technical reference sits next to the code and in `docs/architecture/`:

- A `CLAUDE.md` inside a subdirectory loads by itself once you read or edit a file there: `src/helpers/` (an index of every main-process module), `src/helpers/connectors/`, `src/helpers/skills/`, `src/components/agent/` and `src/components/settings/billing/`.
- A document in `docs/architecture/` loads only when you read it. Before changing an area, read its document from the map below: it holds the area's rules and edge cases, many of them pinned by tests.
- When a change alters behavior a document describes, update that document in the same change. Add to this file only a rule that every session needs.

## Project Overview

OpenWhispr is an Electron desktop app for dictation, meeting notes and a voice assistant. Speech is transcribed locally (whisper.cpp; NVIDIA Parakeet, Cohere and other models through sherpa-onnx) or in the cloud (OpenWhispr Cloud, or the user's own provider keys). Cleanup, chat and the assistant run on cloud models or on local GGUF models through llama.cpp.

### Core Technologies

- **Frontend**: React 19, TypeScript, Tailwind CSS v4, Vite
- **Desktop Framework**: Electron 41 with context isolation
- **Database**: better-sqlite3 for local transcription history
- **UI Components**: shadcn/ui with Radix primitives
- **Speech Processing**: whisper.cpp + NVIDIA Parakeet (via sherpa-onnx) + OpenAI API
- **Audio Processing**: FFmpeg (bundled via ffmpeg-static)
- **Node.js**: 24 (pinned in `.nvmrc` — CI uses Node 24, do NOT regenerate `package-lock.json` with a different major version)

### Architecture

- **Windows**: one React codebase routed by URL: the dictation window (a minimal, draggable, always-on-top overlay, `src/App.jsx`), the Control Panel (notes, chat and settings, `src/components/ControlPanel.tsx`), the assistant's window (`?agent=true`) and the Screen Annotation overlay (`?annotate=true`).
- **Main process**: `main.js` starts the managers in `src/helpers/`; IPC handlers are registered in `src/helpers/ipcHandlers.js`; SQLite (better-sqlite3) is owned by `src/helpers/database.js`.
- **Renderer**: React with context isolation. `preload.js` is the only bridge and exposes IPC as `window.electronAPI`.
- **Utility processes**: an ONNX worker (text and speaker embeddings) and a voice worker (a voice call's audio models), each spawned on first use so a native crash stays inside the worker (`local-ai.md`, `voice-calls.md`).
- **Sidecars and native helpers**: whisper-server, sherpa-onnx, llama-server and Qdrant run as child processes registered with `sidecarRegistry`; the key, microphone, paste and audio helpers are built from `resources/` (`build.md`).
- **Audio pipeline**: MediaRecorder → Blob → ArrayBuffer → IPC → temporary file → engine, and the file is deleted afterwards; offline local engines get a 16 kHz PCM copy of the stream instead (`speech-to-text.md`).

## Documentation Map

Documents are in `docs/architecture/` unless a path is given.

| Area                                                                                                                                  | Read before changing it                     |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| Dictation audio pipeline, FFmpeg, local engines (whisper.cpp, Parakeet, Cohere), cloud speech providers, custom dictionary, languages | `speech-to-text.md`                         |
| Clipboard and paste on macOS, Windows and Linux                                                                                       | `clipboard-paste.md`                        |
| Global hotkeys, push-to-talk, GNOME, KDE, Hyprland and COSMIC shortcuts, Linux D-Bus and CLI control                                  | `hotkeys.md`                                |
| SQLite, per-account rows, cloud sync, undo of assistant note edits                                                                    | `database-sync.md`                          |
| Private notes, workspaces, teamspaces                                                                                                 | `private-notes.md`                          |
| Note templates and actions, the note editor, "Save notes as files"                                                                    | `notes.md`                                  |
| Google, Microsoft and Apple calendars                                                                                                 | `calendars.md`                              |
| Meeting detection and prompts                                                                                                         | `meeting-detection.md`                      |
| Live meeting transcription: echo, duplicates, speakers, audit log, usage metering                                                     | `meeting-transcription.md`                  |
| Voice Assistant hotkey, the agent window, chat cards, screen context                                                                  | `agent-window.md`                           |
| Voice calls                                                                                                                           | `voice-calls.md`                            |
| AI providers and model quirks, ReasoningService, main chat background turns                                                           | `chat-and-ai.md`                            |
| Model catalog and registry publishing                                                                                                 | `model-registry.md`                         |
| Local LLM server, local model policy, semantic search, embeddings                                                                     | `local-ai.md`                               |
| Tone & Style, app and website rules                                                                                                   | `tone-style.md`                             |
| Rewrites (transforms)                                                                                                                 | `transforms.md`                             |
| Screen Annotation                                                                                                                     | `screen-annotation.md`                      |
| CLI bridge                                                                                                                            | `cli-bridge.md`                             |
| Startup failures, launch at login, Dock, saving before quit, MDM policy, local data wipe, sign-in deep links                          | `startup-and-policy.md`                     |
| Platform notes, OS settings URLs, KDE work areas                                                                                      | `platforms.md`                              |
| Native helpers, download and build scripts, Windows signing and tray identity                                                         | `build.md`                                  |
| Components, onboarding, hooks, settings and `.env` keys                                                                               | `ui.md`                                     |
| Debug logging, common issues, manual testing checklist                                                                                | `troubleshooting.md`                        |
| Connectors (email, Gmail, Slack, Linear, GitHub, Salesforce)                                                                          | `src/helpers/connectors/CLAUDE.md`          |
| Assistant Skills library                                                                                                              | `src/helpers/skills/CLAUDE.md`              |
| Plans & Billing                                                                                                                       | `src/components/settings/billing/CLAUDE.md` |

## Development Guidelines

### Internationalization (i18n) — REQUIRED

All user-facing strings **must** use the i18n system. Never hardcode UI text in components.

**Setup**: react-i18next (v15) with i18next (v25). Translation files in `src/locales/{lang}/translation.json`.

**Supported languages**: en, es, fr, de, pt, it, ru, ja, ar, zh-CN, zh-TW

**How to use**:

```tsx
import { useTranslation } from "react-i18next";

const { t } = useTranslation();
// Simple: t("notes.list.title")
// With interpolation: t("notes.upload.using", { model: "Whisper" })
```

**Rules**:

1. Every new UI string must have a translation key in `en/translation.json` and all other language files
2. Use `useTranslation()` hook in components and hooks
3. Keep `{{variable}}` interpolation syntax for dynamic values
4. Do NOT translate: brand names (OpenWhispr, Pro), technical terms (Markdown, Signal ID), format names (MP3, WAV), or the shared assistant `fullPrompt` in `prompts.json`. The other prompt keys (`cleanupPrompt`, `translatePrompt`, `dictionarySuffix`, `screenContextSuffix`) are translated per locale, and any change to a default prompt must update `CURRENT_DEFAULT_PROMPT_HASHES` in `src/config/retiredPrompts.js`
5. Group keys by feature area (e.g., `notes.editor.*`, `referral.toasts.*`)

### Image and Icon Assets — REQUIRED

Raster UI assets live in `src/assets/` (onboarding ones are named `onboarding-*`). Vector provider/brand marks live in `src/assets/icons/`.

UI icons come from `src/components/icons/` (vendored Nucleo core outline components behind lucide-style names, e.g. `import { Check, Loader2 } from "../icons"`). To add one, map a name to a Nucleo label in `src/components/icons/nucleo-map.json` and run `node scripts/sync-nucleo-icons.js`; never import from `lucide-react` or a machine-local Nucleo path. Icons outside that set — the status marks, the note toolbar's formatting glyphs, the note chat's rounded copy and "/" glyphs, the design's action icons (`ListEnd`, `FolderRounded`), the agent window's and fork glyphs (`Maximize`, `Minimize`, `Volume`, `TextSelect`, `GitFork`, `SkillStack`), the note recording's mute toggle (`MicOff`), its progress row's `Lightbulb` and `MessageCircleQuestion`, the voice call's `Phone` (its microphone toggle shares `MicOff`), and the question card's submit arrow (`ArrowUp`), which have no vendored Nucleo source yet — are drawn by hand in `src/components/icons/primitives.tsx`, which the generated `index.ts` re-exports.

**Colors**: every color comes from the `Colors` collection in the OpenWhispr UI Kit Figma file (30 variables, Light and Dark), copied into `design/tokens/colors.json` and generated into `src/styles/theme-tokens.css`. Never edit that CSS by hand or add a color there: change the Figma variable, update the JSON, run `node scripts/generate-theme-tokens.js`. Utilities carry the Figma names:

- Any variable works on any property as `<group>-<name>`: `bg-surface-primary`, `bg-brand-solid`, `bg-red-surface`, `bg-text-primary/5`, `ring-surface-primary`, `var(--color-border-default)`
- On the one property a group belongs to, the group is dropped: `text-primary`, `text-secondary`, `text-tertiary`, `text-on-solid`, `border-default`, `border-hover`, `border-focus`, `ring-focus`, and per hue `text-red` (red/text) and `border-red` (red/border). `text-text-primary` and `border-red-border` are the same colors spelled the long way; don't write them
- Hues are `brand`, `green`, `red`, `amber` (each `solid`, `surface`, `border`, `text`) and `accent` (`solid`, `text`). A solid is for fills, icons and dots (`bg-red-solid`, `text-red-solid`); text on a page or on the hue's surface is `text-red`
- The tokens switch with the theme, so a `dark:` color override is almost never needed. No raw Tailwind palette classes (`text-amber-600`, `bg-gray-100`): the same test fails on them outside the few files it lists, whose colors have no Figma variable yet (medal and speaker hues, share-card artwork)
- Onboarding keeps its own `--onboarding-*` palette and remaps the shared tokens onto it inside `.onboarding-canvas`

**Typography**: `--font-family-sans` is Yowza (brand, Latin only) falling back to the bundled Noto Sans; `--font-family-display` is Yowza Soft for headings. The font files are licensed and never committed — `src/brandFonts.ts` registers whatever `scripts/download-brand-fonts.js` fetched at build time, and a build without them silently uses Noto Sans.

**Rules**:

1. **Always `import` the asset**; never write a literal path like `/assets/foo.webp`. Packaged builds load the renderer from a `file://` origin, so root-relative paths resolve to nothing. Importing lets Vite fingerprint the file and rewrite the URL:

   ```tsx
   import microphoneIcon from "@/assets/onboarding-permission-microphone.webp";
   <img src={microphoneIcon} ... />;
   ```

2. **WebP, lossless** for UI art with hard edges or alpha — `cwebp -lossless -z 9 -alpha_q 100 in.png -o out.webp` (roughly 40–55% smaller than PNG). Reserve lossy for photographic art.
3. **Author at 2x the CSS slot** and no larger (a 44px slot gets an 88px asset). Retina-sharp without paying for pixels that get downscaled away.
4. **Bake rounded corners into the artwork as transparency** rather than adding a CSS `rounded-*` on the `<img>` — CSS rounding on top of already-rounded art clips the corners twice.
5. **Decorative images take `alt=""` plus `aria-hidden="true"`.** Most icons sit beside a visible label that already names them (e.g. the permission rows), so a descriptive `alt` makes screen readers announce the same thing twice. Only write real `alt` text when the image is the _only_ source of that information.
6. **Always set explicit `width`/`height`** matching the CSS size, to reserve layout space before decode. Add `decoding="async"` and `draggable={false}` (in Electron a draggable image can be dragged out of the window).
7. **Assets under 4 KB are inlined** by Vite as base64 data URIs, so they will not appear in `dist/assets/`. Grep the JS chunks for `data:image/webp;base64,` before concluding an asset went missing.

### Adding New Features

1. **New IPC Channel**: Add to both ipcHandlers.js and preload.js
2. **New Setting**: Update useSettings.ts and SettingsPage.tsx
3. **New UI Component**: Follow shadcn/ui patterns in src/components/ui
4. **New Manager**: Create in src/helpers/, initialize in main.js
5. **New UI Strings**: Add translation keys to all 11 language files (see i18n section above)
6. **New Sidecar Binary**: Add download script in `scripts/`, add to `prebuild*` scripts in package.json, add manager in `src/helpers/`, initialize in `main.js`. Spawn the child with `detached: process.platform !== "win32"` so it has its own process group on Unix. Right after spawn call `sidecarPidFile.write(name, child.pid)` and on `close` call `sidecarPidFile.clear(name)`. Add the binary fragment to `EXPECTED_BINARY_FRAGMENTS` in `sidecarReaper.js`. Register a stop function via `sidecarRegistry.register(name, () => manager.stop())` in `registerSidecars()` — that single registration replaces the old `will-quit` line.
7. **New userData, Cache or Temp Store**: Add it to the lists in `src/helpers/localDataWipe.js`, so an offboarding wipe removes it

### Other Required Rules

- **Model catalog**: `src/models/modelRegistryData.json` and the reader files beside it are generated from `model-registry/`. Never edit them; change the folder and run `npm run model-registry:sync` (`model-registry.md`). Adding or removing a local model also means updating `lib/local-model-catalog.ts` in openwhispr-api and openwhispr-admin.
- **Windows sandbox**: nothing may add `--no-sandbox` or turn Chromium's sandbox off another way; a test checks `main.js`, `windowsSandboxStartup.js` and the installer (`startup-and-policy.md`).

## Commands

- `npm run dev`: renderer and main process in development
- `npm test`: `node --test` over `test/**/*.test.js` and the model registry tests
- `npm run quality-check`: registry check, ESLint, Prettier check (`src/**`, Markdown included) and typecheck
- `npm run format`: ESLint fixes and Prettier
- `npm run i18n:check`: translation key coverage
- `npm run pack`: unsigned local build

## OpenSpec and workmux

This is a fork: `main` mirrors upstream, and the integration branch is `master`. Each OpenSpec change is implemented in its own worktree, `.worktrees/<change>`, branched from `master`.

1. Propose in the main tree without committing, then run `openspec validate <change> --strict`.
2. Start the worktree: `workmux add <change> -w -u -p "Commit openspec/changes/<change>, then /openspec-apply-change <change>"`.
3. Apply, verify and archive inside the worktree.
4. Run `workmux rebase` if `master` moved, then `workmux merge`.

- `-w -u` carries every uncommitted change of the main tree into the worktree: run `git status` first. Missing files are in `git stash list`, under "workmux: moving changes to …".
- `post_create` installs dependencies the way CI does and takes minutes. `pre_merge` runs the CI gates (`quality-check`, `i18n:check`, `npm test`); `workmux merge --no-verify` skips them.
- To run the app in a worktree: `npm rebuild electron` and `npx electron-builder install-app-deps`. The SQLite tests are then skipped until `npm rebuild better-sqlite3`.
- `openspec/` and `.claude/agents/` are tracked although `.claude/` is in `.gitignore`: add new files there with `git add -f`.
- `workmux` runs outside the sandbox.
- `npm test` runs outside the sandbox too (about 5 minutes). Inside it, about 150 tests fail on EPERM and blocked network, and the run hangs without a summary. Check `ps` afterwards for a leftover `node --test` process.

## Code Style and Conventions

- Use TypeScript for new React components
- Follow existing patterns in helpers/
- Descriptive error messages for users
- Comprehensive debug logging
- Clean up resources (files, listeners)
- Handle edge cases gracefully

## Performance Considerations

- Whisper model size vs speed tradeoff
- Audio blob size limits for IPC (10MB)
- Temporary file cleanup
- Memory usage with large models
- Process timeout protection (5 minutes)
- Meeting detection uses event-driven OS APIs (near-zero CPU) with polling fallback on Windows/Linux
- Process list cache shared between detectors to avoid duplicate `tasklist`/`pgrep` calls
- Calendar sync (Google/Microsoft) uses exponential backoff to avoid hammering APIs on network failures

## Security Considerations

- API keys and enterprise cloud creds (`SECRET_KEYS` in `environment.js`) encrypted at rest via Electron `safeStorage` → OS keychain (Keychain / DPAPI / libsecret), stored as per-key files in `userData/secure-keys/`. Linux without a keyring falls back to plaintext (Electron default). Closed in #629.
- Context isolation enabled
- No remote code execution
- Sanitized file paths
- Limited IPC surface area
