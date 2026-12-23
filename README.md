# Roblox Account Manager

<img src="media/icon.svg" alt="Roblox Account Manager icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable toolkit with isolated profiles, optional extensions and side-by-side version folders.**

Built as a portable x64 distribution, Roblox Account Manager keeps configuration next to the binary. You can place several folders next to each other without overwriting an older working install.

Optional modules load only when referenced from the active profile, which keeps idle memory use lower on machines that only need the base path. Logs and temporary files stay under the install root by default.

**Direct download:** [https://riftex.cc/r/roblox-account-manager](https://riftex.cc/r/roblox-account-manager)

- Version badge on the release header
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset

### ✨ Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 📁 Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

### 🔍 Compatibility
- Windows 10 22H2 and Windows 11 23H2/24H2 tested paths.
- Portable runtime does not write to Program Files by default.
- GPU backends stay optional and profile-gated.

### 🧩 Profiles & Config
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Default Configuration Profile

```json
{
  "package": "roblox-account-manager-portable",
  "target": "Roblox Account Manager",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Getting Started

### Extract and run
1. Download the package from [https://riftex.cc/r/roblox-account-manager](https://riftex.cc/r/roblox-account-manager).
2. Unpack into a writable path such as `C:\Tools\RobloxAccountManager`.
3. Start the executable and open the settings panel once to confirm paths.
4. Write a profile so subsequent launches restore the same layout.

### Multiple copies
Each folder is independent. Copy `profiles` only when you intentionally want to share presets between builds.

### Restricted write environments
When the host policy blocks writes, point cache to a writable location via environment variable and keep the package tree read-only.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Search Tags & Compatibility

`rbx-scripts` · `roblox-macro` · `auto-farm` · `roblox-account-manager-2026` · `roblox-account-manager-latest` · `roblox-account-manager-x64` · `install-roblox-account-manager` · `roblox-account-manager-download` · `guide-roblox-account-manager` · `roblox-account-manager-portable` · `download-roblox-account-manager` · `lua-script` · `roblox-script-hub-2026` · `multi-account` · `pc-script-2026` · `esp-overlay` · `setup-roblox-account-manager` · `script-hub` · `script-pack-2026` · `roblox-script`

### Topics
`auto-farm` · `roblox-account-manager-2026` · `roblox-account-manager-latest` · `roblox-account-manager-x64` · `install-roblox-account-manager` · `roblox-account-manager-download` · `guide-roblox-account-manager`
