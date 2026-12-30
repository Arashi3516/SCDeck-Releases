# SCDeck 1.1.1 · 安装与隐私 · Setup and privacy

## 安装与权限

下载 `SCDeck-Setup.exe`。在下载目录运行 `Get-FileHash -Algorithm SHA256 .\SCDeck-Setup.exe`，核对发布页的校验值。安装器跟随 Windows 显示语言，也可切换中英文。同版本可修复安装。升级前请退出游戏和 SCDeck。

此版本没有 Windows 发布者签名，系统可能显示「未知发布者」。安装器、主程序、语音识别和字幕翻译助手以管理员权限运行，视频播放器以普通权限运行。请用同一 Windows 账户确认，换账户会影响偏好和播放器。

实验性一键调盾须单独确认，CIG 未明确批准这种动态按键映射。只看仪表时无需启用。请参阅 [RSI 用户条款](https://robertsspaceindustries.com/en/tos) 和 [SDK 使用条款](https://github.com/cig-oss/starcitizen-sdk/blob/sc-5.0.4/LICENSE)。

## 默认联网

- **软件更新**　公开数据设为「自动」时，桌面版向 GitHub 检查新版本。检查时仅获取更新清单，不附带游戏、账号或战报数据。GitHub 和下载服务可见公网 IP。点下载才会获取安装包，应用会验证清单签名、文件大小和摘要。由你选择何时升级。切到「手动」也可以在设置里检查更新。

- **公开数据**会按需更新 UEX、Star Citizen Wiki、CitizenHQ 与 RSI 的公开数据。对方可见 IP 等网络信息。你的位置、钱包、船型、搜索及货单在本机匹配。点「玩家挂单」会向 UEX 查询所选物品编号。首次用浏览器打开挂单前会询问，记住选择后可在挂单页恢复询问。选择「设置 → 公开数据 → 手动」可停用自动刷新。
- **读取战报**　战况雷达默认开启。识别到游戏服务器后，桌面端自动加入东京公共频道。每 15 秒读取一次，关闭航务台仍会刷新。在「设置 → 战况雷达」可关闭。每次读取或发送都会附带从游戏遥测中的服务器 ID 计算的匹配码。中继按码筛选，不接收原始服务器 ID。相同服务器会得到相同的码，中继能关联这些请求，也可能推断服务器。
- Windows 为当前用户加密保存 90 天有效的随机凭证。中继可见来源 IP 与访问时间，短时使用 IP 限频和判断独立印证，记录随机标识、凭证摘要、权限、期限与权重调整。另一网络的玩家独立印证首报后，首报者可自动获得 30 天的印证加成。中继在内存中保留凭证对标记最多 30 天，防止重复计分。无人印证不扣分。
- **手动发送**　只有点发送才会分享所选地点与事件。默认选中当前位置，可改选近 10 分钟内去过的一处。中继只向提交相同匹配码的客户端返回地点、事件、上报时间和印证等级，无法核实对方是否真在该服务器。战报最长保留 6 小时。关闭雷达不会撤回战报。到访列表、量子目的地和任务内容留在本机。
- 仅在手动发送时，应用会核对当前游戏日志中的登录记录。能确认账号时会附带一个临时标记，用于 5 分钟内同一事件的跨电脑去重。中继不会把账号标记或分片匹配码转发给其他玩家，也不会将它们写入数据库。原始账号编号、昵称、机器码和到访列表不会传给中继。仍可能由标记推测账号，不能保证匿名。

## 本机与可选功能

应用在你连接时读取本机遥测口令，不另存口令。通过引导修改游戏配置须先确认。公屏识别、字幕翻译和按住说话默认关闭，在本机处理。启用快捷键时，应用在本机检查按键状态，不保存打字记录。视频快捷键只在播放器获得焦点时生效。短视频只在主动操作后打开，抖音与 TikTok 的登录资料按平台分开。

**过载失控倒计时**　仅在开启时，从本机 LIVE 的 Game.log（不超过 8 MiB）核对角色和最近装备。自动模式会按需从 GitHub 下载 Star Citizen Wiki 的对应版本物品表，网站可见 IP。只在本机保存精简后的公开目录和版本，24 小时后再次使用时检查更新，直到覆盖或清除。不会上传日志、装备或输入的数值。换装后估算可能有误。

手机配对须核验证书，在电脑上确认后授权固定 14 天。只向已授权设备发送副屏所需数据。手机默认只查看。允许操作后，点按或长按滑选后松手可请求一次官方动作，不能模拟电脑按键。断开连接仍可重连，撤销请用「取消授权」。

Microsoft Edge WebView2 含 Microsoft Defender SmartScreen，会收集并向 Microsoft 发送安全检查信息。参见 [Microsoft 隐私声明](https://aka.ms/privacy) 和 [WebView2 数据说明](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy#smartscreen)。

卸载会保留个人设置。删除方法、证书移除及运行权限见安装目录 `Before-Use.md`。请用[私密安全报告](https://github.com/Arashi3516/SCDeck-Releases/security/advisories/new)联系维护者。

## English

### Setup and permissions

Download `SCDeck-Setup.exe` and compare the published SHA-256 with `Get-FileHash -Algorithm SHA256 .\SCDeck-Setup.exe`. Setup follows your Windows display language and allows switching between English and Simplified Chinese. Run the same version again for repairs. Close the game and SCDeck before upgrading.

The files have no Windows publisher signature. You may see an unknown publisher prompt. Setup, SCDeck, voice recognition and caption translation helpers run with administrator privileges. Video runs at standard user level. Confirm with the same Windows account so your settings and player remain available.

Experimental shield input requires separate confirmation. CIG has not explicitly approved this dynamic key mapping. You can leave it off. Review the [RSI terms](https://robertsspaceindustries.com/en/tos) and [SDK license](https://github.com/cig-oss/starcitizen-sdk/blob/sc-5.0.4/LICENSE).

### Network activity

**Software updates.** When Public data is set to Auto, the desktop app requests a release manifest from GitHub. The check sends no game, account or report data. GitHub and its download service can see your IP address. SCDeck downloads the installer only on request and checks the manifest signature, file size and digest. You decide when to upgrade. You can still check for updates in Settings in Manual mode.

SCDeck refreshes public data from UEX, Star Citizen Wiki, CitizenHQ and RSI as needed. These services see network information such as your IP. Location, wallet, ship, search and cargo matching stay local. Opening player listings requests the selected item ID from UEX. You can remember your choice to open listings in your browser and restore the prompt on the listings page. Select **Settings → Public data → Manual** to stop automatic updates.

**Reading reports.** Desktop radar is on by default. Once the game server is identified, SCDeck automatically joins the public channel in Tokyo. It reads reports every 15 seconds, even after you close Operations. Turn off **Combat radar** in Settings to stop. Each read or submission sends a matching code derived from the server ID in game telemetry. The relay receives the code without the raw ID. Identical codes can link requests and may reveal the server by inference.

Windows encrypts a random 90-day credential for the current user. The relay sees your IP address and connection times. It uses IP addresses briefly for rate limits and corroboration. It retains random identifiers, credential digests, permissions, expiry and weighting adjustments. Independent reports from another network can give the first reporter a 30-day corroboration bonus. To prevent repeated credit, the relay keeps credential-pair tags in memory for up to 30 days. Unconfirmed reports carry no penalty.

**Submitting a report.** Press Send to share the selected place and incident. The current location is preselected. You can pick another place visited within the last ten minutes. Only clients presenting the same matching code receive the place, incident, time and corroboration level. The relay cannot verify that a reader is actually on that server. Reports last up to six hours. Turning radar off does not withdraw them. Visit lists, quantum destinations and mission text stay on your computer.

Only on manual submission, SCDeck checks the current game log and, if it can confirm your account, adds a temporary account tag for five-minute deduplication of the same incident across computers. The relay never sends this tag or the matching code to other players or stores either in its database. No raw account number, nickname, hardware ID or visit history is sent to the relay. Account inference may still be possible.

The app reads the game passphrase locally on connection and does not save a separate copy. Game configuration changes require confirmation. Speech recognition and captions are optional and local. Enabled shortcuts check key state locally without saving typing history. Video shortcuts require player focus. Video sites open on request and use separate profiles. Mobile pairing requires a certificate check and approval on the PC. Access lasts 14 days and starts in view-only mode. With controls enabled, a tap or a press, slide and release can request one official action. The phone cannot simulate keyboard input. Revoke the device on the PC to end access.

**G-LOC countdown**  When enabled, SCDeck checks your character and recent gear locally using the LIVE Game.log (up to 8 MiB). On Auto it can fetch the matching Star Citizen Wiki item catalogue from GitHub, which sees your IP address. The compact public table and version stay on your device until replaced or cleared. After 24 hours, the next use checks for updates. Your log, gear and entered resistance are never sent. Changing gear may make the estimate inaccurate.

WebView2 includes Microsoft Defender SmartScreen, which collects and sends safety information to Microsoft. See the [Microsoft Privacy Statement](https://aka.ms/privacy) and [WebView2 data privacy](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy#smartscreen).

Uninstalling keeps personal settings. Read `Before-Use.md` in the installation folder for removal instructions and details about permissions. Send [private reports](https://github.com/Arashi3516/SCDeck-Releases/security/advisories/new) for security and privacy concerns.
