# nautilus-bucket
[![Excavator](https://github.com/lpemcee21/nautilus-bucket/actions/workflows/checkver.yml/badge.svg)](https://github.com/lpemcee21/nautilus-bucket/actions/workflows/checkver.yml)

Personal Scoop bucket for applications and tools not available in official Scoop buckets.

## Installation & Usage

### 1. Add the Bucket

```powershell
scoop bucket add nautilus-bucket https://github.com/lpemcee21/nautilus-bucket
```

### 2. Install Apps

You can install any app directly by name or by prefixing the bucket name to avoid conflicts:

```powershell
# Search available apps in this bucket
scoop search nautilus-bucket/

# Install by app name
scoop install orchard

# Or explicitly from nautilus-bucket
scoop install nautilus-bucket/axis
```

## Available Apps

| App | Manifest | Version | Description | Install Command |
|-----|----------|---------|-------------|-----------------|
| [augre](https://getaugre.com/) | [`augre.json`](bucket/augre.json) | `0.1.66` | Free desktop EPUB reader that reads books aloud with on-device AI voices. | `scoop install nautilus-bucket/augre` |
| [axis](https://github.com/PR0Gorib/Axis) | [`axis.json`](bucket/axis.json) | `1.9.0` | Compare, rank, and organize anything (games, movies, tech, etc.). Use bucket prefix to avoid `extras/axis`. | `scoop install nautilus-bucket/axis` |
| [clips-studio](https://github.com/ColinGPT9/clips-studio) | [`clips-studio.json`](bucket/clips-studio.json) | `3.0.0` | Clips Kitty — local AI video clipper that turns long streams and raw gameplay into auto-captioned Shorts, Reels, and TikToks. | `scoop install nautilus-bucket/clips-studio` |
| [clone-hero-chart-manager](https://github.com/xlzipx/clone-hero-chart-manager) | [`clone-hero-chart-manager.json`](bucket/clone-hero-chart-manager.json) | `1.7.1` | Search, preview, download and convert Clone Hero and YARG charts from RhythmVerse and Chorus Encore. | `scoop install nautilus-bucket/clone-hero-chart-manager` |
| [da-tunes](https://github.com/VikrantRuhela/DA-Tunes) | [`da-tunes.json`](bucket/da-tunes.json) | `2.1` | Modern cross-platform music player for Windows & Android powered by YouTube Music. | `scoop install nautilus-bucket/da-tunes` |
| [fadesktop](https://github.com/fagramdesktop/fadesktop) | [`fadesktop.json`](bucket/fadesktop.json) | `2.6.2` | Custom Telegram Desktop client with Material Design 3 UI and enhanced features. | `scoop install nautilus-bucket/fadesktop` |
| [gitdesktop](https://github.com/theBGuy/GitDesktop) | [`gitdesktop.json`](bucket/gitdesktop.json) | `0.18.1` | AI-native, keyboard-first desktop Git client built on Tauri 2. | `scoop install nautilus-bucket/gitdesktop` |
| [harbor](https://github.com/HarborCommunity/Harbor) | [`harbor.json`](bucket/harbor.json) | `1.1.0-beta` | A custom Stremio client built for adventure (HarborCommunity Shipyard modular edition). | `scoop install nautilus-bucket/harbor` |
| [harbor-lite](https://github.com/crazyrabbit0/harbor) | [`harbor-lite.json`](bucket/harbor-lite.json) | `0.9.251` | Community continuation of Harbor Stremio client with restored post-sunset Trakt/MAL/AniList integrations and standard NSIS packaging. | `scoop install nautilus-bucket/harbor-lite` |
| [hjsplit](https://sourceforge.net/app/hjsplit/) | [`hjsplit.json`](bucket/hjsplit.json) | `3.0` | Freeware standalone file splitter and joiner utility for Windows. | `scoop install nautilus-bucket/hjsplit` |
| [lastwave](https://github.com/Clash-Projects/LastWave-Desktop) | [`lastwave.json`](bucket/lastwave.json) | `3.3.1` | High-Resolution Lossless Desktop Music Player for Windows, Linux & macOS. | `scoop install nautilus-bucket/lastwave` |
| [magnitude](https://github.com/magnitudedev/magnitude) | [`magnitude.json`](bucket/magnitude.json) | `0.3.60` | Local inference engine that tiers models across GPU, RAM and SSD, with a desktop app and OpenAI-compatible server. | `scoop install nautilus-bucket/magnitude` |
| [millennium](https://github.com/SteamClientHomebrew/Millennium) | [`millennium.json`](bucket/millennium.json) | `3.10.0` | Modding framework for Steam desktop client themes & plugins with multi-location Steam detection. | `scoop install nautilus-bucket/millennium` |
| [nectarlink](https://github.com/thtbee/nectarlink) | [`nectarlink.json`](bucket/nectarlink.json) | `0.1.8` | Local-first, encrypted Android-to-PC bridge for notifications, messages, calls, clipboard, files, screen mirroring, and webcam. | `scoop install nautilus-bucket/nectarlink` |
| [neverwrite](https://github.com/jsgrrchg/NeverWrite) | [`neverwrite.json`](bucket/neverwrite.json) | `0.8.18` | Your ultimate agentic markdown workspace. | `scoop install nautilus-bucket/neverwrite` |
| [openlogi](https://openlogi.org/) | [`openlogi.json`](bucket/openlogi.json) | `0.9.1` | Native, local-first alternative to Logitech Options+, written in Rust. Remap buttons, drive DPI and SmartShift over HID++. | `scoop install nautilus-bucket/openlogi` |
| [orchard](https://sfg545.dev/orchard/) | [`orchard.json`](bucket/orchard.json) | `2.1.0-beta.3.14.1` | Power-user native Qt 6 desktop client for YouTube Music and Apple Music. | `scoop install nautilus-bucket/orchard` |
| [pairfree](https://omega-destroyer.github.io/PairFree/) | [`pairfree.json`](bucket/pairfree.json) | `0.45.0` | Open-source app to control wireless earbuds and headphones from one place (ANC, equalizer, touch controls, no account or internet). | `scoop install nautilus-bucket/pairfree` |
| [quickadb](https://github.com/codefl0w/QuickADB) | [`quickadb.json`](bucket/quickadb.json) | `5.3.6` | Python-based graphical interface for automating ADB & fastboot commands. | `scoop install nautilus-bucket/quickadb` |
| [spotifast](https://spotifast.rocks/) | [`spotifast.json`](bucket/spotifast.json) | `0.19.0` | Spotify, native and fast — lightweight desktop music client built with Rust and egui (formerly `fastpotify`). | `scoop install nautilus-bucket/spotifast` |
| [vega](https://vega.zendax.me/) | [`vega.json`](bucket/vega.json) | `3.1.0` | Open-source media streaming and casting engine for TV and Desktop. | `scoop install nautilus-bucket/vega` |

## Updating Apps

Apps in this bucket are automatically tracked and updated via `checkver` / `autoupdate`.

To update Scoop and all installed applications:

```powershell
scoop update
scoop update *
```

## Manifest Structure

Each manifest in `bucket/` adheres to [Scoop's official manifest specification](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) and features:
- Automatic upstream release tracking (`checkver` & `autoupdate`)
- Start Menu shortcut creation (`shortcuts`)
- Extraction of MSI and 7-Zip/NSIS installer binaries (`installer` & `extract_dir`)

## Contributing

- Report broken manifests or outdated versions via [GitHub Issues](https://github.com/lpemcee21/nautilus-bucket/issues).
- Pull requests for manifest improvements are welcome.

## License

MIT — see individual manifests for specific application licenses.