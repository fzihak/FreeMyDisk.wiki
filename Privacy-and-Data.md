# Privacy and data

**FreeMyDisk has no ads, no accounts and no telemetry.** It doesn't collect, upload or share anything about you, your files or how you use it.

## Network access

FreeMyDisk makes exactly one kind of network request: the **update check**. It downloads this file from GitHub:

```
https://github.com/fzihak/FreeMyDisk/releases/latest/download/latest.json
```

The file only lists the newest version number and its download. No identifier or usage data is sent. Turn the check off in **Settings → Updates**.

When you accept an update, the installer is downloaded from the same GitHub release, and its signature is verified before it runs.

## What FreeMyDisk stores on your PC

| Data | Location |
| :--- | :--- |
| Crash-safe journal and Audit Log history | `%APPDATA%\app.freemydisk.desktop\journal.db` |
| Duplicate scan cache: hashes, paths, sizes and dates of files already checked, so repeat scans are faster | `%APPDATA%\app.freemydisk.desktop\hash_cache.db` |
| Lock file that prevents two cleanups at once | `%APPDATA%\app.freemydisk.desktop\locks\` |
| Settings (theme, language, safety defaults) | The app's WebView data in `%LOCALAPPDATA%\app.freemydisk.desktop\` |
| App log (`freemydisk.log`, rotated at 2 MB) and interface errors | `%LOCALAPPDATA%\FreeMyDisk\logs\` |
| Crash reports | `%LOCALAPPDATA%\FreeMyDisk\crash_reports\` |
| Backups of registry keys removed as app leftovers (`.reg` files) | `%APPDATA%\FreeMyDisk\registry_backups\` |

Everything stays on your PC; logs and crash reports are never sent anywhere. To remove it, uninstall and choose to delete the application data, or delete these folders yourself.

## Screenshots and bug reports

Scan results can show file paths that include your user name or file names. Before you post a screenshot or log in an issue or discussion, please blur personal paths.

## Open source

You don't have to take our word for it. The full source code is on [GitHub](https://github.com/fzihak/FreeMyDisk) under the GPL-3.0 license.
