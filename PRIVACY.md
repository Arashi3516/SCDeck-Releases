# 数据与隐私 · Privacy

## 默认联网

- **公开数据**会按需更新 UEX、Star Citizen Wiki、CitizenHQ 与 RSI 的公开数据。对方可见 IP 等网络信息。你的位置、钱包、船型、搜索及货单在本机匹配。选择「设置 → 公开数据 → 手动」可停用自动刷新。
- **战况雷达**识别到游戏服务器后自动加入东京公共频道，每 15 秒读取消息，在本机筛选。关闭航务台仍会刷新。可在「设置 → 战况雷达」单独关闭。Windows 为当前用户加密保存 90 天有效的随机凭证。服务端会短时使用公网 IP 限频和判断独立印证，记录随机标识、凭证摘要、权限、期限与权重调整。
- **手动战报**仅在你点发送后才会公开服务器 ID、地点及事件。整个公共频道都能读取。战报最多保留 6 小时，关闭雷达不会撤回。最近 10 分钟的到访列表仅存于本机内存。
- 仅在手动发送时，应用会核对当前游戏日志中的登录记录。能确认账号时会附带一个临时标记，用于 5 分钟内同一事件的跨电脑去重。中继不会公开或持久保存该标记。原始账号编号、昵称、机器码和到访列表不会传给中继。仍可能由标记推测账号，不能保证匿名。

## 本机与可选功能

应用在你连接时读取本机遥测口令，不另存口令。通过引导修改游戏配置须先确认。公屏识别、字幕翻译和按住说话默认关闭，在本机处理。短视频只在主动操作后打开，抖音与 TikTok 的登录资料按平台分开。

手机配对须核验证书，在电脑上确认后授权固定 14 天。只向已授权设备发送副屏所需数据。手机默认只查看。允许操作后，点按或长按滑选后松手可请求一次官方动作，不能模拟电脑按键。断开连接仍可重连，撤销请用「取消授权」。

Microsoft Edge WebView2 含 Microsoft Defender SmartScreen，会收集并向 Microsoft 发送安全检查信息。参见 [Microsoft 隐私声明](https://aka.ms/privacy) 和 [WebView2 数据说明](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy#smartscreen)。

卸载会保留个人设置。删除方法、证书移除及运行权限见安装目录 `Before-Use.md`。请用[私密安全报告](https://github.com/Arashi3516/SCDeck-Releases/security/advisories/new)联系维护者。

## English

SCDeck refreshes public data from UEX, Star Citizen Wiki, CitizenHQ and RSI as needed. These services see network information such as your IP. Location, wallet, ship, search and cargo matching stay local. Select **Settings → Public data → Manual** to stop automatic updates.

Combat radar automatically joins a shared channel in Tokyo once the game server is identified. Reports are fetched every 15 seconds and filtered locally, even after you close Operations. Turn off **Combat radar** separately to stop. Windows encrypts a random 90-day credential for the current user. The service briefly uses IP addresses for rate limits and corroboration. It retains random identifiers, credential digests, permissions, expiry and weighting adjustments.

Only manual submission shares the server ID, chosen place and incident with everyone in the channel. Reports last up to six hours. Turning radar off does not withdraw them. The ten-minute visit history stays in local memory. When submitting, matching login details from the game log can add a short-lived account tag to deduplicate the same incident across computers within five minutes. The relay neither publishes nor persists this tag. No raw account number, nickname, hardware ID or travel history is sent to the relay. Account inference may still be possible.

The app reads the game passphrase locally on connection and does not save a separate copy. Game configuration changes require confirmation. Speech recognition and captions are optional and local. Video sites open on request and use separate profiles. Mobile pairing requires a certificate check and approval on the PC. Access lasts 14 days and starts in view-only mode. With controls enabled, a tap or a press, slide and release can request one official action. The phone cannot simulate keyboard input. Revoke the device on the PC to end access.

WebView2 includes Microsoft Defender SmartScreen, which collects and sends safety information to Microsoft. See the [Microsoft Privacy Statement](https://aka.ms/privacy) and [WebView2 data privacy](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy#smartscreen).

Uninstalling keeps personal settings. Read `Before-Use.md` in the installation folder for removal instructions and details about permissions. Send [private reports](https://github.com/Arashi3516/SCDeck-Releases/security/advisories/new) for security and privacy concerns.
