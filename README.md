# Windows 7 Sound Theme for KDE Plasma

![Assisted by Gemini](https://img.shields.io/badge/Assisted%20by-Gemini-4285F4?style=flat&logo=googlegemini&logoColor=white)

Classic Windows 7 system sound theme converted to Ogg Vorbis (`.oga`) and mapped to the Freedesktop / KDE Plasma `ocean` sound theme specification—including the iconic Windows 7 startup chime extracted from `imageres.dll`.

## Features

- **22 Classic Windows 7 System Sounds** converted cleanly into high-quality `.oga` format.
- **Authentic Windows 7 Startup Chime:** Includes the full 4-note startup sound (`desktop-login.oga`) alongside the Windows 7 logon sound (`service-login.oga`) and User Account Control prompt (`dialog-warning-auth.oga`).
- **Full KDE Plasma / Freedesktop Compatibility** using the `ocean` sound theme naming scheme and symlinks (`bell.oga`, `dialog-error-critical.oga`, `complete-media-burn.oga`, `message-sent-instant.oga`, and `theme-demo.oga`).
- **Seamless Fallback:** Inherits missing events directly from the default `ocean` theme (`Inherits=ocean`).

## Included Sounds

| Freedesktop / Ocean Event | Original Windows 7 Sound |
| :--- | :--- |
| `desktop-login.oga` | Windows 7 Startup (`imageres.dll` #5080) |
| `desktop-logout.oga` | Windows Shutdown |
| `service-login.oga` (`theme-demo.oga`) | Windows Logon Sound |
| `service-logout.oga` | Windows Logoff Sound |
| `dialog-error.oga` (`dialog-error-critical.oga`) | Windows Critical Stop |
| `dialog-error-serious.oga` | Windows Error |
| `dialog-warning.oga` | Windows Exclamation |
| `dialog-warning-auth.oga` | Windows User Account Control |
| `dialog-information.oga` | Windows Balloon |
| `bell-window-system.oga` (`bell.oga`) | Windows Default |
| `audio-volume-change.oga` | Windows Ding |
| `battery-caution.oga` | Windows Battery Low |
| `battery-low.oga` | Windows Battery Critical |
| `trash-empty.oga` | Windows Recycle |
| `completion-success.oga` (`complete-media-burn.oga`) | Windows Print complete |
| `completion-fail.oga` | Windows Hardware Fail |
| `device-added.oga` | Windows Hardware Insert |
| `device-removed.oga` | Windows Hardware Remove |
| `message-new-email.oga` | Windows Notify |
| `message-new-instant.oga` (`message-sent-instant.oga`) | Windows Notify (`notify.wav`) |
| `phone-incoming-call.oga` | Windows Ringin |
| `button-pressed.oga` | Windows Menu Command |

## Installation

1. Clone this repository:
   ```bash
   git clone [https://github.com/dhillsr1/kde-windows-7-sound-theme.git](https://github.com/dhillsr1/kde-windows-7-sound-theme.git)
   ```
2. Copy the theme files into your local user sounds directory:
   ```bash
   mkdir -p ~/.local/share/sounds/windows-7
   cp -a kde-windows-7-sound-theme/index.theme kde-windows-7-sound-theme/stereo ~/.local/share/sounds/windows-7/
   ```
3. Open **System Settings** → **Appearance & Style** → **Colors & Themes** → **System Sounds**, select **Windows 7**, and click **Apply**.

## Uninstallation

Remove the theme directory from your local sounds folder and switch back to **Ocean** in System Settings:

```bash
rm -rf ~/.local/share/sounds/windows-7
```

## Disclaimer & Note

All original Windows 7 audio assets are the property of Microsoft Corporation. This repository is created strictly for personal desktop customization and nostalgia purposes.

> **Note:** Created with the assistance of Gemini. Feel free to report any issues or suggest improvements if you spot any mistakes! :)
