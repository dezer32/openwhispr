# Global hotkeys, push-to-talk and Linux shortcut backends

Part of the OpenWhispr technical reference. The map of all documents is in the root `CLAUDE.md`.

## Modules

- **hotkeyManager.js**: Global hotkey registration and management
  - Named hotkey slots: `dictation`, `voiceAgent` (voice assistant — opens and listens in the agent window), `translation`, `meeting`, `annotate` (Screen Annotation, opt-in, see `annotateWindowManager.js`), and one `transform:<id>` per transform with a shortcut (`transformSlots.js`, see §23)
  - Handles platform-specific defaults (GLOBE on macOS, Control+Super on Windows/Linux)
  - Auto-fallback to F8/F9 if default hotkey is unavailable
  - Capture (`HotkeyInput.tsx`, `resolveCapturedBaseKey` in `hotkeyCapturePolicy.ts`) names a key the way its backend looks it up: the virtual key on Windows (`keyCode`, inverse of the table in `windows-key-listener.c`), the unshifted layout character on macOS, the physical US position on Linux. AltGr alone is captured as `RightAlt`, without the Left Control Windows adds to it; AltGr plus another key is refused, since it wouldn't fire
  - When Windows blocks the key listener at startup, dictation falls back to a Tap shortcut and every other slot drops its listener-only shortcuts for the session (`dropUnavailableWindowsListenerSlots`); saved settings stay
  - Notifies renderer via IPC when hotkey registration fails
  - Integrates with GnomeShortcutManager for GNOME Wayland support
  - Integrates with HyprlandShortcutManager for Hyprland Wayland support
  - Integrates with KDEShortcutManager for KDE Wayland support
  - Integrates with CosmicShortcutManager for COSMIC Wayland support, routes unmanaged Wayland Tap/Hold shortcuts through `linux-key-listener` (`evdev`) when `/dev/input` is readable (including `setgid` binaries), and serializes hotkey updates and capture-mode transitions via `runExclusive`
  - Starts `LinuxDbusService` (`com.openwhispr.App`) across all Linux sessions without coupling D-Bus presence to `isUsingNativeShortcut()`
  - Each press and release of a bound hotkey writes a debug-level `Hotkey event` line (`logHotkeyEvent`: source, action, key, owning slots, activation mode; key names only). Unbound keys and hotkey capture are skipped, since the macOS listener reports every right modifier and side mouse button. Every `globalShortcut` registration goes through `registerGlobalShortcut`, which logs a held key once and leaves keys the Windows/Linux listener watches to that listener; GNOME, KDE, Hyprland and COSMIC report through their `onHotkeyEvent` hook, and `handleMacPushModifierUp` logs the release of a macOS compound hold
- **linuxDbusService.js**: Universal Linux session D-Bus server (`com.openwhispr.App` at `/com/openwhispr/App`) shared by GNOME, Hyprland, COSMIC, the `linux-launcher.js` CLI control fast-path, and external compositor/script bindings (`Toggle`, `StartDictation`, `StopDictation`, `CancelDictation`, `PttDown`, `PttUp`, `ToggleMeeting`, `ToggleVoiceAgent`, `ToggleTranslation`, `ToggleAnnotate`, `RunTransform <id>`, `GetStatus`) with bounded 5 s `requestName` timeout
- **linuxCliControl.js**: Parses and dispatches non-focus-stealing CLI control flags (`--toggle-dictation`, `--start-dictation`, `--stop-dictation`, `--cancel-dictation`, `--toggle-voice-agent`, `--toggle-translation`, `--toggle-meeting`), paired with sub-5 ms `dbus-send` / `gdbus` / `busctl` interception in `scripts/lib/linux-launcher.js` and local `CliBridge` `/v1/dictation/*` routes
- **linuxConfigFile.js**: Shared symlink-safe, `uid`/`gid`-preserving, `fsync` atomic config writer used by `hyprlandShortcut.js` and `cosmicShortcut.js`
- **linuxKeysyms.js**: Shared Electron accelerator → X11/XKB keysym conversion and shifted punctuation handling used across Linux shortcut backends
- **cosmicShortcut.js**: Native COSMIC Wayland shortcut integration (`$XDG_CONFIG_HOME/cosmic/com.system76.CosmicSettings.Shortcuts/v1/custom` RON map watched by `cosmic-comp` via `inotify`), supporting both regular-key chords and modifier-only chords (`Control+Super`) in Tap mode with conflict checks against system defaults and atomic config writes; COSMIC Hold delegates to `linux-key-listener` (`evdev`)
- **gnomeShortcut.js**: GNOME Wayland global shortcut integration
  - Dictation Hold presses and releases through the Global Shortcuts portal, but Mutter sends no `Deactivated` when a modifier is released before the hotkey's own key. In Hold, `reconcileNativeKeyListeners` (windowManager.js) keeps the Linux key listener on the dictation hotkey as a spare release source that covers that order; it needs `/dev/input` access. Without it, `HotkeyManager.getGnomeHoldReleaseHelp` has Settings and onboarding name the key to release first and, when access is denied, show the input group setup (`LinuxPttSetupInfo` with `releaseOrder`).
  - Uses D-Bus service to receive hotkey toggle commands
  - Registers shortcuts via gsettings (visible in GNOME Settings → Keyboard → Shortcuts)
  - Converts Electron hotkey format to GNOME keysym format
  - Only active on Linux + Wayland + GNOME desktop
  - D-Bus transport: `@homebridge/dbus-native` (pure JavaScript, no native addons)
- **hyprlandShortcut.js**: Hyprland Wayland global shortcut integration
  - Uses D-Bus service to receive hotkey toggle commands (same `com.openwhispr.App` service)
  - Registers shortcuts via `hyprctl keyword bind` (runtime keybinding)
  - Converts Electron hotkey format to Hyprland bind format (`MODS, key`)
  - Only active on Linux + Wayland + Hyprland (detected via `HYPRLAND_INSTANCE_SIGNATURE`)
  - D-Bus transport: `@homebridge/dbus-native` (pure JavaScript, no native addons)
- **kdeShortcut.js**: KDE Wayland global shortcut integration
  - Uses D-Bus to communicate with KGlobalAccel for global hotkey registration
  - Registers hotkeys via `setShortcut`/`doRegister` D-Bus calls on the KGlobalAccel interface
  - Listens for `globalShortcutPressed` signals to trigger callbacks
  - Converts Electron hotkey format to Qt key codes
  - Only active on Linux + KDE desktop (detected via `XDG_CURRENT_DESKTOP`)
  - D-Bus transport: `@homebridge/dbus-native` (pure JavaScript, no native addons)
- **windowsKeyManager.js**: Windows Push-to-Talk support with native key listener
  - Spawns native `windows-key-listener.exe` binary for low-level keyboard hooks
  - Supports compound hotkeys (e.g., `Ctrl+Shift+F11`, `CommandOrControl+Space`)
  - Emits `key-down` and `key-up` events for push-to-talk functionality
  - Graceful fallback if binary unavailable

## Windows Push-to-Talk

Native Windows support for true push-to-talk functionality using low-level keyboard hooks:

**Architecture**:

- `resources/windows-key-listener.c`: Native C program using Windows `SetWindowsHookEx` for keyboard hooks
- `src/helpers/windowsKeyManager.js`: Node.js wrapper that spawns and manages the native binary
- Binary outputs `KEY_DOWN` and `KEY_UP` to stdout when target key is pressed/released

**Compound Hotkey Support**:

- Parses hotkey strings like `CommandOrControl+Shift+F11`
- Maps modifiers: `CommandOrControl`/`Ctrl` → VK_CONTROL, `Alt`/`Option` → VK_MENU, `Shift` → VK_SHIFT
- Verifies all required modifiers are held before emitting key events

**Binary Distribution**:

- Compiled from source by `scripts/build-windows-key-listener.js`, part of `compile:native`, so every `prebuild*`, `predev:main` and `prestart` chain on a Windows host builds it; neither script runs on other hosts
- Fallback: prebuilt binary from GitHub releases (`windows-key-listener-v*` tags) via `scripts/download-windows-key-listener.js`
- Release CI (`release.yml`, `build-and-notarize.yml`) compiles it with MSVC during `build:win`
- CI workflow: `.github/workflows/build-windows-key-listener.yml` rebuilds the prebuilt binary when `resources/windows-key-listener.c` changes on main
- `afterPack.js` fails a Windows package without the binary. A dev run without it starts with Hold unavailable (a saved Hold is reset to Tap at startup), modifier-only hotkeys refused, and `F8` as the default hotkey (`hotkeyManager.js`)

**IPC Events**:

- `windows-key-listener:key-down`: Fired when hotkey pressed (start recording)
- `windows-key-listener:key-up`: Fired when hotkey released (stop recording)

To compile the Windows key listener locally: install Visual Studio Build Tools or MinGW-w64.

## GNOME Wayland Global Hotkeys

On GNOME Wayland, Electron's `globalShortcut` API doesn't work due to Wayland's security model. OpenWhispr uses native GNOME shortcuts:

**Architecture**:

1. `main.js` enables `GlobalShortcutsPortal` feature flag for Wayland
2. `hotkeyManager.js` detects GNOME + Wayland and initializes `GnomeShortcutManager`
3. `gnomeShortcut.js` creates D-Bus service at `com.openwhispr.App`
4. Shortcuts registered via `gsettings` as custom GNOME keybindings
5. GNOME triggers `dbus-send` command which calls the D-Bus `Toggle()` method

**Key Constants**:

- D-Bus service: `com.openwhispr.App`
- D-Bus path: `/com/openwhispr/App`
- gsettings path: `/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/openwhispr/`

**IPC Integration**:

- `get-hotkey-mode-info`: Returns the backend flags (`isUsingGnome`, `isUsingHyprland`, `isUsingKDE`, `isUsingNativeShortcut`) and Hold availability (`supportsPushToTalk`, `pushToTalkUnavailableReason`, `linuxInputAccessDenied`, `gnomeHoldReleaseKey`, `gnomeHoldInputAccessDenied`) to the renderer
- Settings keeps the activation mode selector on Linux; elsewhere it hides it when `isUsingNativeShortcut` is true
- Hold goes through the Global Shortcuts portal (GNOME 48+) and needs a hotkey with a regular key; see `gnomeShortcut.js` under Helper Modules for the modifier-first release

**Hotkey Format Conversion**:

- Electron format: `F8`, `CommandOrControl+Shift+Space`
- GNOME format: `F8`, `<Control><Shift>space`
- Backtick (`) → `grave` in GNOME keysym format
- F13-F24 bind the keysym the active keymap gives that key (`xkbcomp -xkb $DISPLAY -`, xkb keys `<FK13>`-`<FK24>`), for gsettings and the Hold portal alike: stock xkeyboard-config sends `XF86Launch7` for F16 and has no `F16` keysym, so GNOME can't grab `F16` (#1716). A key with no keysym (`keysym_missing`, e.g. stock F19/F24) or one gsd-media-keys already binds (`keysym_reserved`, e.g. F13 → `XF86Tools` opens Settings) is refused with a message. An unreadable keymap keeps the F-key name

**GNOME Wayland global hotkeys (platform summary)**:

- Uses native GNOME shortcuts via D-Bus and gsettings (no special permissions needed)
- Hotkeys visible in GNOME Settings → Keyboard → Shortcuts → Custom
- Default fallback: `F8` when `Control+Super` cannot be registered
- Hold uses the Global Shortcuts portal (GNOME 48+); gsettings shortcuts only fire a single toggle
- Falls back to X11/globalShortcut if GNOME integration fails
- D-Bus transport: `@homebridge/dbus-native` (pure JavaScript, no native addons)

## Hyprland Wayland Global Hotkeys

On Hyprland (wlroots Wayland compositor), Electron's `globalShortcut` API and the `GlobalShortcutsPortal` feature don't work reliably. OpenWhispr uses native Hyprland keybindings:

**Architecture**:

1. `main.js` enables `GlobalShortcutsPortal` feature flag for Wayland (fallback)
2. `hotkeyManager.js` detects Hyprland + Wayland and initializes `HyprlandShortcutManager`
3. `hyprlandShortcut.js` creates D-Bus service at `com.openwhispr.App` (same as GNOME)
4. Shortcuts registered via `hyprctl keyword bind` (runtime keybinding)
5. Hyprland triggers `dbus-send` command which calls the D-Bus `Toggle()` method

**Detection**:

- Primary: `HYPRLAND_INSTANCE_SIGNATURE` environment variable (set by Hyprland)
- Fallback: `XDG_CURRENT_DESKTOP` contains "hyprland"

**Hotkey Format Conversion**:

- Electron format: `Control+Super`, `CommandOrControl+Shift+Space`
- Hyprland format: `CTRL, Super_L`, `CTRL SHIFT, space`
- Modifier-only combos (e.g., `Control+Super`) → `CTRL, Super_L`

**Bind/Unbind Commands**:

- Register: `hyprctl keyword bind "ALT, R, exec, dbus-send --session ..."`
- Unregister: `hyprctl keyword unbind "ALT, R"`
- Bindings are ephemeral (don't survive Hyprland restart) but re-registered on app startup

**Limitations**:

- Push-to-talk not supported (Hyprland `bind` fires a single exec, not key-down/key-up)
- Requires `hyprctl` on PATH (ships with Hyprland)
