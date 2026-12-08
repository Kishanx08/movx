<div align="center">

# MovX

**Ad-free movies and TV, on the web, Windows and Android.**

[![Latest release](https://img.shields.io/github/v/release/Kishanx08/movx?style=for-the-badge&label=latest)](https://github.com/Kishanx08/movx/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Kishanx08/movx/total?style=for-the-badge)](https://github.com/Kishanx08/movx/releases)
[![License](https://img.shields.io/badge/license-MIT-lightgrey?style=for-the-badge)](LICENSE)

</div>

## Download

| Platform | Get it | Requirements |
| :-- | :-- | :-- |
| **Web** (nothing to install) | [**movx.me**](https://movx.me) | Any modern browser |
| **Windows** | [**Download MovX-Setup.exe**](https://github.com/Kishanx08/movx/releases/latest/download/MovX-Setup.exe) · [install guide](windows.md) | Windows 10 / 11, 64-bit |
| **Android** | [**Download movx-android.apk**](https://github.com/Kishanx08/movx/releases/latest/download/movx-android.apk) · [install guide](android.md) | Android 7.0 or newer |

Looking for an older version? Every build is listed on the [Releases page](https://github.com/Kishanx08/movx/releases). On the release page, the file you want is the one named `MovX-Setup-<version>.exe` (Windows) or `movx-android.apk` (Android). Files such as `latest.yml` and `*.blockmap` are used by the Windows auto-updater and can be ignored.

### Windows in 3 steps

1. Download **MovX-Setup.exe** and double-click it.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. MovX is not code-signed yet, so SmartScreen warns about every new unsigned app.
3. Pick an install folder, finish the wizard, and launch MovX from the desktop shortcut or Start menu.

MovX updates itself: it checks for new versions at startup and every few hours, downloads them in the background and asks you to restart. See [windows.md](windows.md) for details.

### Android in 3 steps

1. Download **movx-android.apk** on your phone.
2. Open it. When Android asks, allow your browser (or file manager) to **install unknown apps**.
3. Tap **Install**, then **Open**.

MovX for Android tells you inside the app when a newer version is available. See [android.md](android.md) for details and troubleshooting.

## What you get

- **Ad and popup blocking** built in (uBlock Origin on Windows, a domain block list on Android).
- **Movies and TV** powered by TMDB metadata, with several playback servers to switch between if one is down.
- **Anime** from MyAnimeList, with sub or dub, auto skip and auto next episode.
- **Accounts** with Continue Watching and a personal watch list that follows you across devices.
- **Watch Party** rooms to watch in sync with friends.
- **Windows extras:** Picture-in-Picture mini player, Discord Rich Presence, in-app update and version switcher.
- **Android extras:** edge-to-edge display, fullscreen player, pull-to-refresh.

## Privacy

MovX does not ship with third-party advertising or analytics SDKs. If you create an account, your profile, watch list and watch history are stored on the MovX server. The server operator also keeps operational logs (for example sign-in, security and Watch Party events, including IP addresses) to run and protect the service.

## Help

- Something broke? [Open an issue](https://github.com/Kishanx08/movx/issues/new) and include your platform (Windows or Android), the MovX version (shown in the app header on Windows) and what you were doing.
- Download link gives a 404? Open the [latest release](https://github.com/Kishanx08/movx/releases/latest) and pick the file from its **Assets** list.

## License

[MIT](LICENSE)
