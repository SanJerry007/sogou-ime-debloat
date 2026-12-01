# Usage Details

## 参数

| 参数 | 作用 |
|---|---|
| （无） | 演练，只列出会改什么 |
| `-Apply` | 真正执行，需要管理员权限 |
| `-Install` | 执行一次，并注册自动重做任务 |
| `-Uninstall` | 删掉任务、IFEO 拦截、防火墙规则和 `%ProgramData%\SogouDebloat` |
| `-ShowComponents` | 只看组件开关表 |
| `-NoCloud` | 关掉云候选 |
| `-NoSync` | 拦掉账号与词库云同步 `userNetSchedule.exe` |
| `-RemoveVoice` | 拦掉工具箱 `SGSmartAssistant.exe`，语音输入随之没有 |
| `-RemoveKaomoji` | 拦掉颜文字 `SGKaomoji.exe` |
| `-BlockNet` | 给当前版本的 `SGTool.exe` 和 `userNetSchedule.exe` 加出站防火墙规则。默认不加，因为 SGTool 也负责下载细胞词库和皮肤 |

任何一步失败时退出码非零。

## 每一项怎么处理

| 功能 | 处理方式 |
|---|---|
| AI 汪仔 | 组件关闭，SGWangzai、SOGOUSmartAssistant 占位，组件目录换成空文件 |
| 联网表情包、图片表情 | 组件关闭，目录换成空文件 |
| 游戏中心、桌面宠物 | 组件关闭，目录换成空文件 |
| 状态栏弹窗、服务端弹窗、系统通知广告 | 商业中心组件关闭，biz_helper、sgutil/sgtool.dll 占位，通知注册删除并关闭 |
| PDF 编辑器、预览处理器、右键菜单 | 用它自己的卸载器卸载，目录加锁，右键扩展注销并加入系统黑名单 |
| 自动升级、组件回装、远程配置、推广装机 | SogouSvc 禁用，SogouComMgr、PinyinUp、SGBizLauncher、SGDownload 占位 |
| 腾讯遥测 SDK（灯塔 beacon、qimei）、Shiply 远程配置 | DLL 占位。它们都是运行时动态加载的，SGTool 照常运行（实测线程数从 48 降到 9） |
| SogouCloud 里的腾讯 AMS 广告 SDK | libamssdk.dll 占位，云候选保留 |
| 崩溃上报、反馈、每日工具集 | crashrpt、sgfeedbackhelper、SogouToolkits 占位 |
| 换版本目录后重新出现的程序 | IFEO 按文件名拦截 14 个搜狗专用程序名，Debugger 指向脚本编译的空程序 `%ProgramData%\SogouDebloat\noop.exe` |

## 重启之后

有两件事要等重启：

1. 正在运行的程序里还加载着旧的组件 DLL。脚本会提示，重启后再跑一次 `-Apply` 收尾。
2. `env.ini` 的修改由一次性开机任务 `SogouDebloat-EnvIni` 完成。它在开机时以 SYSTEM 身份运行 `%ProgramData%\SogouDebloat\envini.ps1`（只有管理员能改这份脚本），改成功后删除自己，结果写进同目录的 `envini.log`。它通常在登录前跑完；开了自动登录的机器上可能和输入法加载抢先后，没生效就再重启一次。

重启后在记事本、浏览器和一个商店应用里各打一段拼音，再打开一次搜狗设置，确认一切正常。

## 自动模式

搜狗升级会装进一个新的版本目录，组件可能被重新写回，配置也可能被恢复。`-Install` 做三件事：

1. 把脚本和这次用的参数（比如 `-NoSync`）复制到 `%ProgramData%\SogouDebloat`，这个目录只有管理员能改。
2. 注册计划任务 `SogouDebloat-Watch`：每次登录时和每 6 小时，以你的身份、管理员权限、无窗口地跑一次 `-Auto`。
3. 立刻执行一次。

`-Auto` 就是带日志的 `-Apply`。什么都没变时全部是 `SKIP`；搜狗被升级或修复过，它就把精简重做一遍。完整输出在 `auto.log`，每次一行的摘要在 `history.log`，都在 `%ProgramData%\SogouDebloat`。

脚本不会从网上自动更新自己，让管理员权限的任务执行网上下载的代码风险太大。新版本发布后，下载下来重新跑一次 `-Install`。

## 完整撤销

1. 跑一次 `-Uninstall`。1.2.0 起被换成空程序的 exe 会从 `%ProgramData%\SogouDebloat\originals` 里的备份还原。搜狗已经卸载、备份所在的版本目录被升级删掉，或者有哪个文件没还原成功，防火墙规则和其余状态照样清掉，只留下 `originals` 目录，需要的话自己拷走再删。
2. 删掉脚本留下的其他占位目录和占位文件（日志里每一项都有完整路径）。旧版删掉的 exe 没有备份，靠第 3 步覆盖安装找回。
3. 用搜狗官方安装包覆盖安装。覆盖安装会把组件开关恢复成安装包里的默认值。
4. `sc config SogouSvc start= demand`
5. 想要回右键菜单，就删除 `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Shell Extensions\Blocked` 下那两个搜狗 CLSID。
6. 解除 `%LOCALAPPDATA%\sogoupdf` 上的写入拒绝：`icacls "%LOCALAPPDATA%\sogoupdf" /remove:d %USERNAME%`

## 常见问题

**弹窗广告从哪来？** 状态栏弹窗、服务端推送弹窗和右下角的系统通知广告都走商业中心组件和 `biz_helper`、`sgtool.dll` 这一路。组件开关关掉、这几个文件占位之后就不会再出现。

**SogouCloud.exe 和 SGTool.exe 能删吗？** `SogouCloud.exe` 是云输入候选，默认保留，只去掉里面的腾讯 AMS 广告 SDK。`SGTool.exe` 负责用户词库合并和设置界面，不能删，脚本只拿掉它动态加载的遥测和远程配置 DLL。

**搜狗升级以后广告回来了怎么办？** 用 `-Install` 装成自动模式，下次登录或 6 小时内会自动重做。`SogouSvc` 和组件回装程序已被禁用，IFEO 也会拦住新版本目录里的同名程序。

**读写 ComponentConfig.ini 的密钥从哪来？** 脚本运行时从本机已安装的搜狗程序里现场定位，只在内存里使用，不写盘。仓库里不带任何密钥，推导方法见 [how-it-works.md](how-it-works.md#componentconfigini)。

## English Summary

A PowerShell script that removes ads, the AI assistant, online stickers, the PDF suite, games, the desktop pet, toast ads and the self-update machinery from Sogou Pinyin IME on Windows without patching any binary. It turns off components in the AES-encrypted global `ComponentConfig.ini`, disables `SogouSvc`, unregisters the shell extension, removes the Tencent telemetry and ad SDK DLLs, replaces bloat executables with a no-op program compiled on the machine (originals backed up), and blocks them by name through IFEO so a new version directory does not bring them back. Run it once for a dry run, then `-Install` from an elevated PowerShell and reboot; the task `SogouDebloat-Watch` re-applies everything at every logon and every 6 hours. `-Uninstall` removes it again and restores the backed-up programs. Tested on Sogou Pinyin 15.5.0.2004. Not affiliated with Sogou or Tencent.
