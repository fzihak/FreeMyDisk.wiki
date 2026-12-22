# Frequently asked questions

### Is FreeMyDisk really free?
Yes. It is free and open source under GPL-3.0, with no paid tier, no ads and no upsells.

### Is it safe?
FreeMyDisk is built so that a mistake can't cost you your files. Removals go to the Recycle Bin first, each one is journaled before it happens, system folders are protected, and files in use are skipped. See [[Safety Model]].

### Does it collect any data?
No. There is no telemetry, no analytics and no account. The only network request is the update check, and you can turn it off. See [[Privacy and Data]].

### Which Windows versions are supported?
Windows 10 and Windows 11, 64-bit.

### How is it different from Windows Disk Cleanup or Storage Sense?
Those tools only cover Windows' own files. FreeMyDisk also covers browsers, apps, developer tools and AI caches with 119 rules. It also finds large files and duplicates, shows a treemap, and tells you which app owns each item and how risky it is to remove.

### How is it different from CCleaner and similar cleaners?
FreeMyDisk has no registry "fixes", no scare warnings, no bundled offers and no telemetry. It explains every item before removing it, sends everything to the Recycle Bin by default, and its code is open for anyone to review.

### Why does Windows SmartScreen warn about the installer?
The installer is new and not yet code-signed, so SmartScreen has no reputation for it yet. Select **More info → Run anyway**, after [verifying the checksum](Installation-and-Updates#verify-your-download) if you like.

### Why can't it clean my Chrome (or Edge, or Spotify) cache?
The app is running and holds those files open. Close it, or select **Close app & unlock**, and clean again.

### I cleaned, but my free space didn't go up.
The files are in the Recycle Bin. Empty it to free the space.

### Can I undo a cleanup?
Yes, as long as **Always Route to Recycle Bin** is on (the default): restore the files from the Recycle Bin.

### Does it delete my AI models?
Only if you select them. The **AI & Toolchains** view lists model caches from Ollama, LM Studio, Hugging Face and others with their sizes. Nothing there is selected for you.

### Can I use it from scripts?
Yes. `freemydisk-cli.exe` ships with the installer. See [[Command Line Interface]].

### Is there a macOS or Linux version?
Not yet. It is on the [roadmap](https://github.com/fzihak/FreeMyDisk#%EF%B8%8F-roadmap).

### How can I help?
Star the repository, report bugs, translate, or add a cleanup rule for an app you use. See [[Writing Cleanup Rules]] and [CONTRIBUTING.md](https://github.com/fzihak/FreeMyDisk/blob/main/CONTRIBUTING.md).
