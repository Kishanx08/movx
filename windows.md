# MovX for Windows

[**Download MovX-Setup.exe**](https://github.com/Kishanx08/movx/releases/latest/download/MovX-Setup.exe) (about 110 MB, Windows 10 / 11, 64-bit)

## Install

1. Run **MovX-Setup.exe**.
2. If you see **Windows protected your PC**, click **More info**, then **Run anyway**.
3. Choose where to install MovX (the default is fine), finish the wizard, and launch MovX from the desktop shortcut or Start menu.

## Updates

- MovX checks for updates a few seconds after it starts and then every 4 hours while it is open.
- When a new version is found it downloads in the background (progress is shown in the app) and a **Restart & Update** prompt appears when it is ready.
- Click the version badge in the header (for example `v1.1.4`) to check manually. Right-click it to open the **Version Switcher**, which lets you install any published version, including older ones.
- You can also just run the newest **MovX-Setup.exe** over your existing install. Your settings are kept.

## Troubleshooting

| Problem | What to do |
| :-- | :-- |
| SmartScreen blocks the installer | **More info → Run anyway.** The installer is unsigned, which is why Windows is cautious. |
| "Update Failed" or the update never arrives | Check your internet connection and click the version badge to retry. If it keeps failing, download the newest installer from the [Releases page](https://github.com/Kishanx08/movx/releases/latest) and run it. |
| Which file do I download on the Releases page? | `MovX-Setup-<version>.exe`. Ignore `latest.yml` and `*.blockmap`; they are for the auto-updater. |
| 32-bit Windows | Not supported. MovX needs 64-bit Windows 10 or 11. |

[Back to the main page](README.md) · [Report an issue](https://github.com/Kishanx08/movx/issues/new)
