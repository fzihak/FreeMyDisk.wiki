# Troubleshooting

## Installation

**"Windows protected your PC" appears**
The installer is not yet code-signed. Select **More info → Run anyway**. To be sure the file is genuine, [verify its checksum](Installation-and-Updates#verify-your-download) first.

**The app opens to a blank window**
FreeMyDisk needs Microsoft Edge WebView2. It is part of current Windows 10 and 11. If it was removed, install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and start FreeMyDisk again.

## Cleaning

**A rule says "In use by chrome.exe"**
The app is running and holds its files open, so FreeMyDisk skips them to stay safe. Close the app, or select **Close app & unlock**, then clean again.

**An item says "needs administrator rights"**
Some locations, such as the Windows Update cache, belong to the system. Clean them from Deep Cleanup or System Maintenance and accept the Windows UAC prompt.

**"Trash Route Failed": the Recycle Bin refused some items**
FreeMyDisk lists every refused item with the reason: in use by another program, needs administrator rights, or the Recycle Bin cannot take it (for example a file larger than the Recycle Bin). Close the program that uses the files and choose **Retry Recycle Bin**, choose **Delete permanently** (this cannot be undone), or choose **Keep all**. You can close the dialog at any time with its button, the X or Esc; closing it keeps the files.

**My disk has no more free space after a cleanup**
Cleaned files are in the Recycle Bin, so they still use space. Empty the Recycle Bin from the Dashboard once you are sure you don't need anything back.

**Some files are listed under "removed on next restart"**
Windows kept those files locked. They are removed the next time you restart your PC. The Audit Log lists them.

**A cleanup was interrupted**
On the next start, FreeMyDisk detects the unfinished cleanup and offers **Review and restore**. The journal records every step, so nothing is lost.

## Restoring files

Everything FreeMyDisk removes goes to the Recycle Bin by default. To restore a file:

1. Open the **Recycle Bin** on the desktop.
2. Find the file. Sort by **Date Deleted** to find recent cleanups.
3. Right-click it and choose **Restore**.

## Scans

**Large Files or Duplicates is slow on a big drive**
Duplicate checks read file contents, so very large folders take longer. Narrow the scan to one folder, or raise the minimum file size.

**A file I expected isn't listed in Large Files**
Files below the threshold (500 MB by default) are hidden. Lower it in **Settings → Large file threshold**. System files and app data are never listed. See [[Safety Model]].

## Updates

**The update check fails**
The check needs access to `github.com`. A firewall, proxy or offline PC can block it. You can always download the newest installer from the [Releases page](https://github.com/fzihak/FreeMyDisk/releases/latest) and run it over your current version.

## Still stuck?

- Search or ask in [Discussions → Q&A](https://github.com/fzihak/FreeMyDisk/discussions/categories/q-a).
- [Open a bug report](https://github.com/fzihak/FreeMyDisk/issues/new?template=bug_report.yml) with your FreeMyDisk version (Settings → About), your Windows version and the exact steps. Please blur personal file names in screenshots.
- From 1.0.2, FreeMyDisk writes a log to `%LOCALAPPDATA%\FreeMyDisk\logs\freemydisk.log`. Attaching it helps a lot. It contains file paths, so remove anything personal first.
