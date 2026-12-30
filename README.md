# GTA 6 Vodka PC Port

<img src="media/icon.svg" alt="GTA 6 Vodka PC Port icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> 🔧 **Portable Windows build** for clean installs, local profiles and side-by-side version folders.

GTA 6 Vodka PC Port focuses on a clean extract path and independent profile trees. The portable layout avoids system-wide changes and keeps each copy self-contained.

Release archives are full packages rather than delta patches, which simplifies rollback when you need to compare two builds. Diagnostic logs stay local. Keyboard shortcuts and panel density can be tuned per profile without restarting the whole process.

**Direct download:** [https://riftex.cc/r/gta-6-vodka-pc-port](https://riftex.cc/r/gta-6-vodka-pc-port)

- Version badge on the release header
- Portable x64 package (no installer)
- SHA-256 checksums listed next to each asset
- Release page with ZIP builds

### 🧪 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 🔧 Configuration
- Local profile store next to the executable.
- Hot-reload config when the active file changes on disk.
- Optional GPU backends selected from the profile flag.
- Unknown keys in older profiles are ignored rather than failing the load.
### 📝 Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Corrupted profile JSON is renamed with a `.bad` suffix.
### 📁 Storage & Cache
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Session markers help correlate panel events with backend messages.
### 🔌 Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Soft failure when a backend is missing drivers.
## Default Configuration Profile

```json
{
  "package": "gta-6-vodka-pc-port-portable",
  "target": "GTA 6 Vodka PC Port",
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

## Host Checklist
- Windows 10 22H2 or Windows 11 23H2/24H2 recommended.
- Enough free space for the archive plus working cache.
- Write permission on the extract folder.
- Optional GPU drivers only when the active profile enables a GPU path.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.
- Diagnostic exports stay local unless you choose to attach them to an issue.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.
- Screen-reader friendly labels are included for primary actions.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Troubleshooting
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.
- If the panel does not open, verify the portable folder is not marked read-only.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Search Tags & Compatibility

`rockstar-games` · `gta-6-pc-build` · `vodka-pc-port` · `gta-6-pc-portable` · `setup-gta-6-vodka` · `gta-6-launcher-2026` · `vodka-build` · `gta-6-setup` · `windows-x64` · `portable-x64` · `pc-portable-build` · `gta-vi-pc-emulator` · `gta-vi-for-pc` · `gta-6-for-pc` · `install-gta-6-vodka` · `windows` · `developer-tools` · `vodka-gta6` · `open-source` · `vodka-launcher`

### Topics
`vodka-launcher` · `portable-x64` · `windows-x64` · `gta-6-pc-portable` · `2026-release` · `rockstar-games` · `gta-6-for-pc`

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.

- Working directories stay relative to the package root unless redirected.
