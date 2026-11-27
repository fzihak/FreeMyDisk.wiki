# Tools guide

FreeMyDisk has 11 tools, grouped in the sidebar under **Storage**, **Privacy** and **System**.

| Storage | Privacy | System |
| :--- | :--- | :--- |
| [Dashboard](#dashboard) | [Privacy Cleaner](#privacy-cleaner) | [System Maintenance & Windows Optimizer](#system-maintenance--windows-optimizer) |
| [Deep Cleanup](#deep-cleanup) | [Apps & Leftovers](#apps--leftovers) | [Emergency Rescue](#emergency-rescue) |
| [Space Visualizer](#space-visualizer) | [Startup Apps](#startup-apps) | [Audit Log & History](#audit-log--history) |
| [Large Files](#large-files) | | |
| [Duplicate Files](#duplicate-files) | | |

---

## Dashboard

Drive health at a glance: used and free space per drive, how much junk **Clean Now** can remove, and what needs a closed app or administrator rights. Cards show the Recycle Bin, memory and free space, with shortcuts to every tool.

**Clean Now** takes only what is safe and can succeed right now. It never selects anything risky by itself.

## Deep Cleanup

The main cleaner. It runs all 122 rules and lists every rule that found data.

| Column | Meaning |
| :--- | :--- |
| **Risk** | **Safe:** no visible effect except a slower first start. **Low**, **Moderate**, **Medium:** you may notice it, for example a re-download or a lost cached state. |
| **Category** | System, Browser, Application, Development or AI. |
| **Status** | *In use by chrome.exe* means the app is running, so its files are skipped. **Close app & unlock** closes it for you. |
| **Size** | Exact size and item count. Hard links are counted once. |

Two more tabs cover developer data:

- **Developer Projects (37+ ecosystems):** build artifacts inside your projects, such as `node_modules`, Rust `target` and `.venv`. You can show only projects you haven't touched for a number of days.
- **AI & Toolchains:** caches and models from Ollama, LM Studio, Hugging Face, ChatGPT, Claude Code, Codex, Gemini, Copilot and Cursor.

## Space Visualizer

An interactive treemap of any drive or folder. Bigger blocks are bigger folders. Click a block to zoom in. The list beside it shows the heaviest folders.

## Large Files

The biggest files on every drive, sorted by size, with type filters. The default minimum is 500 MB; change it in **Settings → Large file threshold**.

System files (`pagefile.sys`, `hiberfil.sys`, `swapfile.sys`) and app data, such as WSL and virtual machine disks in AppData, are never offered.

## Duplicate Files

Finds byte-identical copies in stages: size first, then a quick sample, then a full **BLAKE3** hash. Only files that match at every stage are shown.

- For each group you choose which copies to remove. **At least one copy is always kept.**
- Hard links share the same data, so they count as 0 bytes saved.

## Privacy Cleaner

Browser history, cookies, caches, download lists and sessions, grouped per browser, plus Windows activity traces.

- A **cookie whitelist** keeps you signed in to the sites you choose.
- If a browser is running, its databases are locked. FreeMyDisk asks you to close it instead of forcing it.

## Apps & Leftovers

Installed desktop and Microsoft Store apps with their sizes. Uninstall from here, then find the files and registry keys an app left behind.

## Startup Apps

Every program that starts with Windows, with its **boot impact**. Turn entries off, and back on later.

## System Maintenance & Windows Optimizer

Repair tasks such as rebuilding the icon cache, flushing DNS, resetting the search index and clearing the Windows Update download cache. Optimizer settings cover hibernation, Storage Sense, and compacting WSL and Docker virtual disks.

Tasks that need administrator rights show a Windows UAC prompt. Nothing else does.

## Emergency Rescue

For a drive that is nearly full. One guided run frees space fast. Every step is shown before it starts, and files that are in use or changed in the last 24 hours are kept.

## Audit Log & History

A record of every operation, what it removed and its result. It also lists files Windows will remove at the next restart because they were locked.

If a cleanup was interrupted, for example by a crash or power loss, FreeMyDisk detects it on the next start and offers **Review and restore**.
