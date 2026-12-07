# 搜狗拼音输入法去广告

[English](README.md) | **简体中文**

用 PowerShell 关掉 Windows 版搜狗拼音输入法的广告弹窗和汪仔 AI 助手，保留拼音打字和云候选。

[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat#install)

## 快速开始

在装有搜狗输入法的电脑上下载 [SogouDebloat.ps1](https://github.com/SanJerry007/sogou-ime-debloat/releases/latest/download/SogouDebloat.ps1)，在下载目录打开 Windows PowerShell 5.1，先预览会改哪些内容。其余命令需要管理员权限。按需选择执行一次或定期重做。

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SogouDebloat.ps1  # 预览改动
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SogouDebloat.ps1 -Apply  # 只执行一次
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SogouDebloat.ps1 -Install  # 立即执行，此后每次登录及每 6 小时重做
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\SogouDebloat.ps1 -Uninstall  # 移除计划任务，尽可能还原备份的程序
```

执行后重启。如果脚本提示组件仍被占用，重启后再跑一次 `-Apply`。要彻底还原，还需清理残留占位文件和目录、覆盖安装搜狗并恢复系统设置。见[完整撤销步骤](docs/usage.md#完整撤销)。

## 默认会改什么

| 功能 | 默认行为 | 可选参数 |
|---|---|---|
| 打字与词库 | 保留打字、本地词库、皮肤和设置。云候选和词库同步继续可用。 | `-NoCloud` 关闭云候选，`-NoSync` 关闭账号与词库云同步。 |
| 弹窗与附加组件 | 关闭商业弹窗、汪仔、表情包（包括本地图片表情）、游戏中心和桌面宠物，移除捆绑的 PDF 工具和右键菜单。 | 默认保留语音输入和颜文字，可分别用 `-RemoveVoice` 和 `-RemoveKaomoji` 关闭。 |
| 更新与上报 | 关闭自动升级（包括安全更新），拦截已识别的腾讯遥测 SDK。细胞词库也会停止自动更新。 | 加上 `-BlockNet` 还会阻止当前版本目录里的 `SGTool.exe` 和 `userNetSchedule.exe` 联网。 |

## 实测结果

在一台装有搜狗拼音 **15.5.0.2004** 的电脑上，配置中关闭的组件一个也没加载。拦截腾讯遥测库后，`SGTool.exe` 照常运行，线程数从快照里的 49 个降到了约 9 个。输入法核心仍有少量上报。脚本能识别 16.x 的版本目录，该系列尚未实测。[分析记录](docs/how-it-works.md)

## 怎么选工具

| 工具 | 适合什么情况 | 做法 |
|---|---|---|
| SogouDebloat | 想去掉搜狗广告和汪仔，还要用云候选。 | 修改搜狗组件开关，搜狗自修复后可自动重做。 |
| [DisableSogouNetwork](https://github.com/yongxin-ms/DisableSogouNetwork#readme) | 想阻止搜狗的可执行程序联网。 | 成组创建 Windows 防火墙规则，可选择只拦出站连接，也提供删除这些规则的脚本。 |
| [PopKiller](https://github.com/lmg325586/PopKiller#readme) | 只想关掉搜狗或其他 Windows 软件反复弹出的窗口。 | 按进程、窗口标题或窗口类名匹配，命中拦截规则就关掉窗口。 |

## 致谢与引用

这份手写脚本是 app-debloat 最初的案例。要分析另一个 Windows 软件，可安装 [app-debloat 智能体技能](https://github.com/SanJerry007/app-debloat#install)。[引用信息](CITATION.cff) · [MIT 许可](LICENSE)
