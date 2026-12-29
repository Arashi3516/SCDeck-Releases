# SCDeck Beta 4

把《星际公民》的飞行仪表、护盾告警和货单放到副屏。起飞前查报价，途中看目的地战况，到站按货单卸货。没有第二块显示器，也可以用手机。

**[下载 Windows x64 安装包](https://github.com/Arashi3516/SCDeck-Releases/releases/download/v1.0.0-beta.4/SCDeck-Setup.msi)** · [版本说明与校验值](https://github.com/Arashi3516/SCDeck-Releases/releases/tag/v1.0.0-beta.4) · [问题反馈](https://github.com/Arashi3516/SCDeck-Releases/issues/new) · [私密安全报告](https://github.com/Arashi3516/SCDeck-Releases/security/advisories/new)

免费、非官方，未获 RSI 或 Cloud Imperium Games 背书。此仓库仅提供安装包与说明。GitHub 自动生成的源码压缩包只包含说明文件。

## 第一次飞行

1. 下载 `SCDeck-Setup.msi`。在下载目录运行 `Get-FileHash -Algorithm SHA256 .\SCDeck-Setup.msi`，对照发布页。**测试版未签名**，安装和主程序启动需要管理员权限。请先退出旧版，使用同一 Windows 账户确认。需要 Microsoft Edge WebView2。
2. 游戏设置中开启 **Game Telemetry**，保留自己的访问范围，重启游戏。只看仪表时，**Game Telemetry Actions** 保持关闭即可。打开 SCDeck，口令留空，点「连接游戏」。读取失败时可手填游戏的遥测口令。不要输入游戏账号密码。
3. 点「编辑布局」放入常用仪表。主菜单和载入时也能用时钟、星际日程和短视频。短视频需点按才会播放。
4. 手机与电脑在同一可信局域网时，点「移动端」，按向导核验证书指纹、扫码并在电脑上确认。默认只查看，授权有效期 14 天，随时可撤销。详情见安装目录的 `Mobile-TLS.md`。

**实验性一键调盾默认关闭。** 启用前须单独确认。它通过 Windows 模拟按键，在游戏 Actions 关闭时仍可发键。CIG 未明确批准这种动态映射，可能造成误操作或账号处罚。普通测试无需启用。详见 [RSI 用户条款](https://robertsspaceindustries.com/en/tos) 和 [SDK 使用条款](https://github.com/cig-oss/starcitizen-sdk/blob/sc-5.0.4/LICENSE)。

## 这轮想请你试试

| 场景 | 看看是否符合预期 |
| --- | --- |
| 起飞和停靠 | 仪表跟随场景切换。数据停更时读数收起，恢复后重新显示。 |
| 量子航行 | 从普通 NAV 到校准、航行、抵达，观察仪表何时切换。桌面默认量子布局内有竖屏抖音，点播放才开始。手机上没有视频。 |
| 底部快捷栏 | 缩窄窗口，用滚轮或手指横滑。停稳后应显示一排完整按钮，滚动时不执行动作。 |
| 跑商 | 在「单程报价」选船，在「跑商规划」比较路线。换船后，「货单」里手填的总舱容应保留。 |
| 战况 | 飞往卫星或轨道站时，留意「目的地周边」标注的实际事发地。上报前核对当前地点，也可以展开选择近 10 分钟去过的另一处。点选或长按滑选事件都只生成草稿。请勿发送虚构战报。 |
| 蓝图和字幕 | 收藏蓝图后重启仍在。开启公屏字幕，切出游戏应暂停，点停止清空记录。 |
| 移动端 | 关闭再打开主屏图标应能重连。撤销授权后原设备不能再读仪表。 |

语音包仅随附 Atlas 和云汐经典。语音识别和字幕翻译在本机处理。字幕需要 Windows 文字识别语言包，离线翻译需要 [Visual C++ v14 x64](https://aka.ms/vc14/vc_redist.x64.exe) 14.44 或更高版本。安装目录中有 `使用说明.md` 和 `Before-Use.md`。

## 联网与反馈

公开行情默认按需刷新。战况雷达默认开启，识别到游戏服务器后，每 15 秒向东京中继发送从服务器 ID 计算的匹配码。**只看战报也会发送匹配码。** 点发送才会分享所选地点和事件，并可能附带临时账号标记供中继去重。可在设置中分别关闭公开行情刷新和战况雷达。旧版雷达需升级至 Beta 4（Windows 版本 1.0.4）。详见[数据与隐私说明](PRIVACY.md)。

[普通反馈](https://github.com/Arashi3516/SCDeck-Releases/issues/new)公开可见，请写明操作步骤、预期和实际结果。请勿附口令、配对码、完整日志或个人信息。漏洞与隐私问题请[私密提交](SECURITY.md)。

---

## English

[Download SCDeck Beta 4 for Windows x64](https://github.com/Arashi3516/SCDeck-Releases/releases/download/v1.0.0-beta.4/SCDeck-Setup.msi) · [Release notes and SHA-256](https://github.com/Arashi3516/SCDeck-Releases/releases/tag/v1.0.0-beta.4)

SCDeck is a free, unofficial companion display for Star Citizen. RSI and Cloud Imperium Games do not endorse it. This repository hosts the installer and documentation. GitHub’s automatic source archives contain documentation only.

1. Exit any previous version. Verify the MSI against the posted SHA-256. This unsigned beta requires Windows x64, WebView2 and administrator access. Use the same Windows account when confirming UAC.
2. Enable **Game Telemetry** in Star Citizen, keep your preferred access setting and restart the game. For a read-only flight, leave **Game Telemetry Actions** and experimental shield input off. Select **Connect game** with a blank passphrase to read it locally. Never enter your RSI password.
3. Edit the layout for flight, loading and the main menu. Try Quotes, Route Planner, Reports, blueprint favorites and local Captions. The mobile display uses a trusted local network and a revocable 14-day pairing. Start in view-only mode.
4. Public data refreshes on demand. Combat radar is on by default. Once your game server is known, even reading reports sends its matching code to the Tokyo relay every 15 seconds. Only manual submission shares a place and incident and may add a temporary account tag for deduplication. Settings lets you turn these services off separately. Older clients need Beta 4 (Windows version 1.0.4) for radar. Read the [privacy notice](PRIVACY.md).

**Experimental shield input is off by default.** After confirmation, it can send simulated keys even with Game Telemetry Actions off. CIG has not expressly approved this mapping. Unintended input and account penalties are possible. Testing does not require it.

[Public feedback](https://github.com/Arashi3516/SCDeck-Releases/issues/new) · [Private vulnerability reports](https://github.com/Arashi3516/SCDeck-Releases/security/advisories/new)
