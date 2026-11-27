# Installation and updates

## Requirements

| | |
| :--- | :--- |
| **Windows** | Windows 10 or Windows 11, 64-bit |
| **WebView2** | Already part of current Windows |
| **Rights** | A normal user account. Administrator rights are asked for only when you start an action that needs them. |

## Install

1. Download **[FreeMyDisk-Setup-x64.exe](https://github.com/fzihak/FreeMyDisk/releases/latest/download/FreeMyDisk-Setup-x64.exe)**. This link always points to the newest version.
2. Run it.
3. Choose to install for your user only or for all users.
4. Open **FreeMyDisk** from the Start menu.

| Install type | Install folder |
| :--- | :--- |
| Current user only | `%LOCALAPPDATA%\FreeMyDisk` |
| All users | `C:\Program Files\FreeMyDisk` |

### "Windows protected your PC"

The installer is new and is not yet code-signed, so Microsoft Defender SmartScreen may warn on first run. Select **More info → Run anyway**.

You can check that the file is genuine before you run it: see [Verify your download](#verify-your-download).

## Verify your download

Each release lists the SHA-256 checksum of its installer. Compare it with the file you downloaded:

```powershell
Get-FileHash .\FreeMyDisk-Setup-x64.exe -Algorithm SHA256
```

The value must match the one in the [release notes](https://github.com/fzihak/FreeMyDisk/releases/latest) exactly.

## Updates

FreeMyDisk checks this repository for new versions.

1. When an update exists, a banner shows the new version.
2. Choose **Update and restart**, **Later** or **Skip this version**.
3. The download is verified against the public key built into the app. It installs only if the signature is valid.
4. FreeMyDisk restarts on the new version. Your settings and history are kept.

To turn automatic checks off, open **Settings → Updates** and turn off **Check for updates automatically**. You can still use **Check for Updates** at any time.

## Uninstall

1. Open **Windows Settings → Apps → Installed apps**.
2. Find **FreeMyDisk** and choose **Uninstall**.
3. To also remove your settings, history and journal, tick the option to delete the application data.

Files that FreeMyDisk moved to the Recycle Bin stay there after you uninstall, so you can still restore them.
