# Native binaries, build scripts and Windows signing

Part of the OpenWhispr technical reference. The map of all documents is in the root `CLAUDE.md`.

## Native Resources (resources/)

- **windows-key-listener.c**: C source for Windows low-level keyboard hook (Push-to-Talk)
- **linux-key-listener.c**: C source for the Linux evdev key listener (`linuxKeyManager.js`): it drives Hold, modifier-only and right-side-modifier hotkeys where no desktop shortcut backend does, and is the spare release source in GNOME, KDE and Hyprland Hold. It reads keyboards plus any node that sends a key or modifier of the watched chord (media keys come from a separate Consumer Control node; `"Enter"` matches both `KEY_ENTER` and `KEY_KPENTER`), and uses the same `hotkey_satisfied()` capability check in both `--check` and live `NO_PERMISSION` reporting. A hotkey with an unknown/empty part or more than one non-modifier key exits with code 2 rather than being watched as its modifiers or last key alone; `LinuxKeyManager.checkAvailability(hotkey)` also checks the same key table synchronously so Hold refuses unsupported hotkeys on the first attempt, and `dropUnsupportedStartupHold()` reconciles listeners when dropping from Hold to Tap
- **windows-mic-listener.c**: C source for WASAPI mic session monitor (event-driven mic detection)
- **windows-system-audio-helper.c**: Captures the shared mix of each active Windows render endpoint using WASAPI loopback, including communications audio and OpenWhispr's own playback (Read aloud lands in the meeting's system track). Downmixes surround by channel mask (LFE dropped, so call audio on a 5.1/7.1 device keeps its level), resamples with drift steering, and mixes those streams to 24 kHz mono s16le PCM on stdout, 120 ms behind real time (`MIX_DELAY_MS`, matched by `MEETING_MIC_REFERENCE_ALIGNMENT_MS["wasapi-loopback"]`), with JSON events on stderr. Tracks output devices as they connect or disconnect, retrying a device that refuses to reopen every 100 ms for 3 s. When devices exist but none can be captured for 3 s mid-session it emits `capture_silent`: main starts renderer loopback beside it, and `meetingSystemAudioHandover.js` gives loopback the system channel only after it hears audio the helper misses. Meeting capture falls back to Chromium display-media loopback when the helper is unavailable. `HELPER_VERSION` in the source tags the prebuilt release, and `download-windows-system-audio-helper.js` replaces any binary whose `version` output differs; release CI compiles it from source.
- **macos-mic-listener.swift**: Swift source for the CoreAudio process-object microphone listener (event-driven mic detection); falls back to aggregate device activity and retries PID monitoring from its heartbeat
- **globe-listener.swift**: Swift source for macOS Globe/Fn key detection
- **macos-window-bounds.swift**: Swift source for the System Settings window reporter used by the onboarding permission guide. Prints the dialog's bounds, whether a sheet or authorization prompt is in front, which app owns the front window (`settings` / `self` / `other`, attributed by process because window owner names are localized) and whether System Settings is running. CoreGraphics window list only, so it needs neither Accessibility nor Screen Recording
- **bin/**: Directory for compiled native binaries (whisper-cpp, key/mic listeners)

## Build Scripts (scripts/)

- **download-whisper-cpp.js**: Downloads whisper.cpp binaries from GitHub releases
- **download-llama-server.js**: Downloads llama.cpp server for local LLM inference into `resources/bin/llama/` (`LLAMA_SERVER_BIN_SUBDIR`, `src/helpers/llamaCppRelease.js`), never `resources/bin` itself: whisper-server's `ggml_backend_load_all()` loads every ggml library beside it, and llama.cpp's (another ggml version) aborted it at startup on Windows in 1.12.1. On Windows it copies whisper's MSVC runtime DLLs into that folder, since llama.cpp's DLLs link them and its archive doesn't ship them. It deletes llama.cpp files an older layout left in `resources/bin`, and `afterPack.js` fails a build with a ggml library there
- **download-windows-key-listener.js**: Downloads prebuilt Windows key listener binary
- **download-windows-mic-listener.js**: Downloads prebuilt Windows mic listener binary
- **download-sherpa-onnx.js**: Downloads sherpa-onnx binaries for Parakeet support
- **download-qdrant.js**: Downloads Qdrant vector DB binary for local semantic search
- **download-minilm.js**: Downloads all-MiniLM-L6-v2 ONNX model + tokenizer for local embeddings
- **download-brand-fonts.js**: Fetches the licensed Yowza font files from the private `OpenWhispr/brand-assets` release into the git-ignored `src/assets/fonts/yowza/`. Runs in `predev:main` and every `prebuild*` chain; skips (Noto Sans fallback) without repo access, fails only when `BRAND_FONTS_REQUIRED=1` (release CI)
- **sync-nucleo-icons.js**: Regenerates `src/components/icons/` from `nucleo-map.json` using the local Nucleo install (`~/.nucleo/skills`); only the icons the app uses are vendored
- **generate-theme-tokens.js**: Writes `src/styles/theme-tokens.css` from `design/tokens/colors.json`, the copy of the Figma `Colors` collection (see Colors under Image and Icon Assets). `test/scripts/themeTokens.test.js` fails when the CSS and the JSON disagree
- **rename-color-tokens.js**: One-time codemod from the color names used before the Figma names. Not idempotent (`text-primary`, `text-secondary` and `text-accent` exist under both schemes), so a branch cut before the rename runs it on its own files before merging main
- **build-globe-listener.js**: Compiles macOS Globe key listener from Swift source
- **build-macos-mic-listener.js**: Compiles macOS mic listener from Swift source
- **build-macos-window-bounds.js**: Compiles the System Settings window reporter from Swift source
- **build-windows-key-listener.js**: Compiles the Windows key listener (MSVC, MinGW or clang) whenever `compile:native` runs on a Windows host, downloading the prebuilt binary when no compiler works; skips a binary newer than its source
- **verify-linux-sqlite.js**: Run by `afterPack.js` on Linux x64: fails the package when the SQLite addon needs a newer glibc or libstdc++ than RHEL 9's (GLIBC_2.34, GLIBCXX_3.4.29) or contains AVX/AVX2/BMI instructions, then runs a SQLite + FTS5 probe under `qemu-x86_64` on pre-AVX2 CPU models. CI must set `OPENWHISPR_VERIFY_SQLITE_BASELINE` (`1` checks, `0` skips) or the build fails; elsewhere the check is skipped unless it is `1`
- **run-electron.js**: Development script to launch Electron with proper environment
- **lib/download-utils.js**: Shared utilities for downloading and extracting files
  - `fetchLatestRelease(repo, options)`: Fetches latest release from GitHub API
  - `downloadFile(url, dest)`: Downloads file with progress and retry logic
  - `extractZip(zipPath, destDir)`: Cross-platform zip extraction
  - `parseArgs()`: Parses CLI arguments for platform/arch targeting
  - Supports `GITHUB_TOKEN` for authenticated requests (higher rate limits)

## Windows tray identity and code signing

- **Tray identity**: signed production builds pass a permanent GUID to `new Tray()` (`tray.js`) so Windows keeps the user's tray placement across updates. Never change the GUID
  - Windows binds an unsigned executable's GUID to its path, so the GUID is gated on the `windowsTrayIdentity` marker that `electron-builder.json` injects through `extraMetadata`
  - `electron-builder.json` forces Windows code signing; unsigned Windows builds (PR CI, local) must use `electron-builder.unsigned-win.json`, which clears the marker. Never run the `win-unpacked` a failed signed build leaves behind: it carries the marker and may be unsigned
- **Code signing**: The Windows release uses Azure Trusted Signing for executables and native modules. Smart App Control can block an unsigned `better_sqlite3.node` during startup.
  - electron-builder signs executables. The `afterPack` hook also signs DLLs and Node addons that lack an approved signature. It preserves verified Microsoft signatures so App Control publisher rules for ONNX Runtime and DirectML still apply.
  - `afterSign` uses Windows SDK SignTool to verify embedded signatures and timestamps on every packaged `.exe`, `.dll` and `.node` before NSIS runs. SignTool must be on PATH or installed with the Windows SDK. Unsigned builds skip both hooks' Windows signing checks.
  - GPU packs downloaded at runtime (whisper CUDA and Vulkan from `OpenWhispr/whisper.cpp` releases, unsigned through tag 0.0.11 and Authenticode-signed from 0.0.12; llama Vulkan from `ggml-org/llama.cpp` releases, with Windows packs signed via `.github/workflows/sign-llama-vulkan-windows.yml` and pinned in `LlamaVulkanManager`'s `SIGNED_WINDOWS_PACKS`) never pass through `afterPack`, so Smart App Control refuses unsigned ones (#3511, #3822). Blocking `CreateProcess` makes Node throw from `spawn()` (`spawn UNKNOWN`), while blocking an unsigned DLL load exits the process with NTSTATUS `0xC0E90002` (`STATUS_SYSTEM_INTEGRITY_POLICY_VIOLATION`) or `0xC0000428`. Both `whisperServer.js` and `llamaServer.js` fall back to CPU, remember the failure across restarts (cleared on Retry, download, delete, or app upgrade), record the failure reason (`could not launch (...)` or `exit code 0x...`), and both GPU cards surface `gpu.blockedByWindows` via `isGpuLaunchBlockedByWindows`; `llamaServer.js` also skips sibling Vulkan rungs on launch and Windows Code Integrity exits. A Remove whose files Windows won't let go of (`GpuBinaryManager.delete()` retries for about 1.5 s, then returns `error`) writes `WHISPER_*_ENABLED=false` or `LLAMA_VULKAN_ENABLED=false`, which the status IPCs and server binary resolvers treat as disabled, and both cards show the folder to delete by hand
