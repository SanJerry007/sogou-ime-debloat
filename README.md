# Sogou Pinyin IME Debloat

**English** | [简体中文](README_CN.md)

Debloat Sogou Pinyin IME on Windows with PowerShell. Block ad pop-ups and the Wangzai AI assistant while keeping Pinyin typing and cloud candidates.

[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat#install)

## Quick Start

Download [SogouDebloat.ps1](https://github.com/SanJerry007/sogou-ime-debloat/releases/latest/download/SogouDebloat.ps1) to the PC running Sogou. Open Windows PowerShell 5.1 in the download folder and preview the changes. For the remaining commands, open it as administrator. Choose one-time or scheduled application.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SogouDebloat.ps1  # Preview changes
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SogouDebloat.ps1 -Apply  # Apply once
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SogouDebloat.ps1 -Install  # Apply now and again at logon and every 6 hours
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SogouDebloat.ps1 -Uninstall  # Remove scheduled tasks and restore backed-up programs where possible
```

Reboot after applying. If the script reports a component still in use, run `-Apply` again after reboot. Full restoration also requires removing leftover placeholders, reinstalling Sogou and restoring system settings. Follow the [recovery steps (Chinese)](docs/usage.md#完整撤销).

## What Changes by Default

| Feature | Default Behavior | Options |
|---|---|---|
| Typing and dictionaries | Keeps typing, local dictionaries, skins and settings. Cloud candidates and dictionary sync stay enabled. | `-NoCloud` turns off cloud candidates. `-NoSync` blocks account and dictionary sync. |
| Pop-ups and add-ons | Disables commercial pop-ups, Wangzai, stickers (including local image stickers), games and the desktop pet. Removes the bundled PDF tools and context menu. | Voice input and kaomoji stay available unless you use `-RemoveVoice` or `-RemoveKaomoji`. |
| Updates and reporting | Disables automatic updates, including security updates, and blocks identified Tencent telemetry SDKs. Cell dictionaries stop updating automatically. | `-BlockNet` also blocks outgoing connections from `SGTool.exe` and `userNetSchedule.exe` in the current version folder. |

## Verified Behavior

On one PC running Sogou Pinyin **15.5.0.2004**, disabled components stayed unloaded. After the Tencent telemetry libraries were blocked, `SGTool.exe` kept running with about 9 threads, down from 49 in the recorded snapshot. Some reporting inside the core IME remains. The script recognizes 16.x version folders, but that series is untested. [Case notes (Chinese)](docs/how-it-works.md)

## Which Tool Fits?

| Tool | When to Use It | What It Does |
|---|---|---|
| SogouDebloat | Keep Sogou cloud candidates while removing its ad and AI components. | Changes Sogou's component settings and can reapply them after a repair. |
| [DisableSogouNetwork](https://github.com/yongxin-ms/DisableSogouNetwork#readme) | Block network access for Sogou executables. | Creates a group of Windows Firewall rules, supports outbound-only blocking and includes a script to remove the rules. |
| [PopKiller](https://github.com/lmg325586/PopKiller#readme) | Close a recurring pop-up from Sogou or another Windows app. | Matches windows by process, title or class and closes those that match a blocking rule. |

## Acknowledgments and Citation

This hand-written script was the original case study for app-debloat. To analyze a different Windows app, install the [app-debloat agent skill](https://github.com/SanJerry007/app-debloat#install). [Citation](CITATION.cff) · [MIT License](LICENSE)
