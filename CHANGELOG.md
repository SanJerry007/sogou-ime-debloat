# Changelog

## 1.2.0

- Removed programs are now replaced by a read-only no-op program compiled on the machine with `Add-Type` (returns 0, no window, no network) instead of a same-named folder. Sogou starts some of them through ShellExecute, and a folder named like `SGBizLauncher.exe` opened in Explorer.
- Existing folder placeholders from 1.1.0 are replaced by the stub on the next run.
- Originals are backed up to `%ProgramData%\SogouDebloat\originals`; `-Uninstall` restores them.
- IFEO `Debugger` entries now point at the same stub, so a blocked program exits quietly instead of failing with a "file not found" error. 1.1.0 entries are migrated.
- Version folders of 16.x installs are detected the same way as 15.x; only 15.5.0.2004 is tested.

## 1.1.0

- `-Install` / `-Uninstall` with a watch task that re-applies after Sogou updates.
- The ComponentConfig key is derived at run time instead of shipped.
