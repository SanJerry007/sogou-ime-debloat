# sogou-ime-debloat

把 Windows 版搜狗输入法精简到只剩打字，不改一个二进制，随时能撤销。
Strip Sogou Pinyin IME on Windows down to typing, without patching a single binary.

[![Release](https://img.shields.io/github/v/release/SanJerry007/sogou-ime-debloat?style=flat)](https://github.com/SanJerry007/sogou-ime-debloat/releases)
[![Tested: Sogou 15.5.0.2004](https://img.shields.io/badge/Tested-Sogou%2015.5.0.2004-green?style=flat)](docs/how-it-works.md)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue?style=flat)](#快速开始)
[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[中文](#sogou-ime-debloat) | [English](#english)

- 关掉全局组件开关 `ComponentConfig.ini`：汪仔、联网表情包、游戏中心、桌面宠物和商业弹窗不再加载。
- 切断三条回装路径：`SogouSvc`、`SogouComMgr` 和腾讯 Shiply 远程配置。
- 删掉的程序换成本机现编译的空程序（启动即退出，不弹窗），SDK 用同名目录占住，再按程序名拦截，升级到新版本目录也起不来。
- 所有改动都能撤销；`-Install` 注册计划任务，搜狗升级或自修复后自动重做。

## 快速开始

从 [Releases](https://github.com/SanJerry007/sogou-ime-debloat/releases) 下载 `SogouDebloat.ps1`，在管理员 PowerShell 里运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\SogouDebloat.ps1              # 演练：只列出会改什么
powershell -ExecutionPolicy Bypass -File .\SogouDebloat.ps1 -Install     # 精简，并在搜狗更新后自动重做
powershell -ExecutionPolicy Bypass -File .\SogouDebloat.ps1 -Uninstall   # 全部撤销
```

执行完重启一次。参数、自动模式和常见问题见 [docs/usage.md](docs/usage.md)。

## 默认去掉什么

| 默认去掉 | 默认保留，加开关去掉 |
|---|---|
| AI 汪仔和它捎带的腾讯本地文件索引 | 云输入 `SogouCloud.exe`（其中的广告 SDK 照样去掉）：`-NoCloud` |
| 联网表情包、图片表情、游戏中心、桌面宠物 | 语音输入所在的工具箱：`-RemoveVoice` |
| 状态栏弹窗、服务端弹窗、系统通知广告 | 颜文字 `SGKaomoji.exe`：`-RemoveKaomoji` |
| PDF 编辑器、预览处理器、右键菜单 | 账号与词库云同步：`-NoSync` |
| 自动升级、组件回装、远程配置、推广装机 | `SGTool.exe` 出站网络：`-BlockNet` |
| 腾讯遥测 SDK、崩溃上报、反馈 | |

打字、词库、皮肤和 `SGTool.exe`（词库合并、设置界面）始终保留。

## 局限

- 在 15.5.0.2004 上实测，其他 15.x 版本结构应该一致。16.x 的版本目录按同样方式识别，但没有实测。
- 1.2.0 修复了偶尔弹出 `SGBizLauncher.exe` 资源管理器窗口的问题：旧版用同名目录占位，搜狗用 ShellExecute 拉起它时会打开这个目录。从旧版升级只需下载新脚本照常再跑一次，已有的占位目录会自动换成空程序。变更见 [CHANGELOG.md](CHANGELOG.md)。
- 本地图片表情随联网表情包一起消失，细胞词库不再自动更新，也收不到安全更新。
- 输入法本体 `SogouPY.ime` 里的少量上报拦不了，要在 DNS 或代理层处理。
- 用管理员身份装新版会撤掉全部改动，重跑一次脚本即可。

## 致谢与引用

这个仓库是 [app-debloat](https://github.com/SanJerry007/app-debloat) 的原始案例：先手工拆清搜狗的启动链、门控和自修复路径，再把这套做法推广成通用的 skill。`SogouDebloat.ps1` 是手写的，不内嵌 app-debloat 引擎。引用本仓库请用 [`CITATION.cff`](CITATION.cff)，里面也引用了 app-debloat。

## 许可

[MIT](LICENSE)。本项目与搜狗、腾讯无关，仓库里不带任何密钥，只修改你自己电脑上已安装的软件，风险自负。

---

## English

Keeps Sogou Pinyin for typing only.

- Turns off the global component switch `ComponentConfig.ini`, so the AI assistant, online stickers, game center, desktop pet and commercial popups stop loading.
- Cuts the three reinstall paths: `SogouSvc`, `SogouComMgr` and Tencent Shiply remote config.
- Replaces removed programs with a no-op program compiled on your machine (exits at once, no window), holds SDKs with same-name folders and blocks the programs by image name, so a newer version folder cannot start them either.
- Every change is reversible; `-Install` adds a scheduled task that re-applies after Sogou updates or repairs itself.

### Quick Start

Download `SogouDebloat.ps1` from [Releases](https://github.com/SanJerry007/sogou-ime-debloat/releases) and run it in an elevated PowerShell: no switch for a dry run, `-Install` to apply and re-apply after updates, `-Uninstall` to undo. Reboot once afterwards. Switches are in the table above; details are in [docs/usage.md](docs/usage.md) (Chinese).

### Limitations

Tested on 15.5.0.2004; 16.x version folders are detected the same way but untested. 1.2.0 fixes an Explorer window that sometimes opened on `SGBizLauncher.exe`: the old folder placeholder opened when Sogou launched it through ShellExecute. To upgrade, download the new script and run it as before; see [CHANGELOG.md](CHANGELOG.md). Local image stickers go with online stickers, cell dictionaries stop updating and Sogou security updates stop. A little reporting inside `SogouPY.ime` needs DNS or proxy blocking. Running a new installer as administrator undoes everything; run the script again.

### Acknowledgements and Citation

This repo is the origin case of [app-debloat](https://github.com/SanJerry007/app-debloat): Sogou's launch chain, gates and self-repair were mapped by hand first, and the method was then generalized into the skill. `SogouDebloat.ps1` is hand-written and embeds no app-debloat engine. To cite this repo, use [`CITATION.cff`](CITATION.cff), which also cites app-debloat.

### License

[MIT](LICENSE). Not affiliated with Sogou or Tencent. No keys are shipped; it only changes software installed on your own machine.
