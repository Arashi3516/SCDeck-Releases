# SCDeck 1.3.2 · 安装与隐私 · Setup and privacy

## 安装与权限

下载 `SCDeck-Setup.exe`。在下载目录运行 `Get-FileHash -Algorithm SHA256 .\SCDeck-Setup.exe`，核对发布页的校验值。安装器跟随 Windows 显示语言，也可切换中英文。同版本可修复安装。安装器会在开始菜单和公共桌面创建快捷方式。升级前请退出游戏和 SCDeck。

此版本没有 Windows 发布者签名，系统可能显示「未知发布者」。安装器、主程序、语音识别和字幕翻译助手以管理员权限运行，视频播放器以普通权限运行。请用同一 Windows 账户确认，换账户会影响偏好和播放器。

实验性一键调盾须单独确认，CIG 未明确批准这种动态按键映射。只看仪表时无需启用。请参阅 [RSI 用户条款](https://robertsspaceindustries.com/en/tos) 和 [SDK 使用条款](https://github.com/cig-oss/starcitizen-sdk/blob/sc-5.0.4/LICENSE)。

## 默认联网

- **软件更新**　公开数据设为「自动」时，桌面版向 GitHub 检查新版本。检查时仅获取更新清单，不附带游戏、账号或战报数据。GitHub 和下载服务可见公网 IP。点下载才会获取安装包，应用会验证清单签名、文件大小和摘要。由你选择何时升级。切到「手动」也可以在设置里检查更新。

- **公开数据**会按需更新 UEX、Star Citizen Wiki、CitizenHQ 与 RSI 的公开数据。对方可见 IP 等网络信息。你的位置、钱包、船型、搜索及货单在本机匹配。点「玩家挂单」会向 UEX 查询所选物品编号。首次用浏览器打开挂单前会询问，记住选择后可在挂单页恢复询问。手机通过配对电脑查询行情。请分别在电脑和手机选择「设置 → 公开数据 → 手动」以停用各自的自动刷新。
- **读取战报**　战况雷达默认开启。识别到游戏服务器后，桌面端自动加入公共频道（中继位于东京）。每 15 秒读取一次，关闭航务台仍会刷新。在「设置 → 战况雷达」可关闭。每次读取或发送都会附带从游戏遥测中的服务器 ID 计算的匹配码。中继按码筛选，不接收原始服务器 ID。相同服务器会得到相同的码，中继能关联这些请求，也可能推断服务器。在 [SDK 许可第 5 节](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE#L47-L51)及公开文档中，尚未找到 CIG 明确允许用这种衍生码跨玩家匹配的说明。如不想发送分片匹配码，请在连接前关闭战况雷达。
- Windows 为当前用户加密保存 90 天有效的随机凭证。中继可见来源 IP 与访问时间，短时使用 IP 限频和判断独立印证，记录随机标识、凭证摘要、权限、期限与权重调整。另一网络的玩家独立印证首报后，首报者可自动获得 30 天的印证加成。中继在内存中保留凭证对标记最多 30 天，防止重复计分。无人印证不扣分。
- **手动发送**　只有点发送才会分享事发地编号和事件。编号可查到具体地名。默认选中当前位置，可改选近 10 分钟内去过的一处。中继只向提交相同匹配码的客户端返回地点、事件、上报时间和印证等级，无法核实对方是否真在该服务器。战报最长保留 6 小时。关闭雷达不会撤回战报。到访列表、量子目的地和任务内容不会发给中继。
- 仅在手动发送时，应用会核对当前游戏日志中的登录记录。能确认账号时会附带一个临时标记，用于 5 分钟内同一事件的跨电脑去重。中继不会把账号标记或分片匹配码转发给其他玩家，也不会将它们写入数据库。原始账号编号、昵称、机器码和到访列表不会传给中继。仍可能由标记推测账号，不能保证匿名。

## 本机与可选功能

应用在你连接时读取本机遥测口令，不另存口令。通过引导修改游戏配置须先确认。按住说话默认关闭，在本机处理。启用快捷键时，应用在本机检查按键状态，不保存打字记录。视频快捷键只在播放器获得焦点时生效。短视频只在主动操作后打开，抖音与 TikTok 的登录资料按平台分开。

**过载失控倒计时**　开启后在本机读取 LIVE 的 Game.log。仅当本次启动尚未离开主菜单时，最多回看 7 天内最近 3 份同版本备份，核对同一角色的装备。每份日志上限 32 MiB。构建 13486822 使用内置装备表。其他版本在自动模式下可从 GitHub 获取匹配的公开物品表，网站可见 IP。精简表和版本在本机保存到被替换或清除，缓存有效期 24 小时。日志、装备和手填值不上传。换装后请核对入座读数，手填优先。

**会话账本**　默认关闭。开启后，电脑从当前游戏日志和钱包变动汇总会话时间、任务、载具、量子跃迁、收支和蓝图奖励。仅点「导入历史」时，账本才扫描本机日志备份，匹配当前角色。本机合并保留各角色最近 512 次会话，不保存日志原文，不上传账本。关闭自动记录会保留已有会话。清空账本会停止记录并保留蓝图收藏。要删除自动标记，请在蓝图收藏点「清除日志标记」。

**布局和制作**　布局码在本机生成和读取，只含来源场景、屏幕范围和组件布局。制作计划使用内置配方和手填的材料数量，在本机保存，无法确认游戏库存。

**公屏字幕**　首次使用需确认选区。开始读取后，下次连接并进入游戏时会自动沿用选区和语言。**旧版保存的有效选区也会启用自动读取。** 请先切到公开频道。关闭航务台仍会读取。离开公屏前点「停止」，清空最近消息并取消下次自动读取。未读取时可点「关闭自动读取」。粘贴框另行清除。

定位时在本机截取一帧完整游戏窗口供预览，可能包含私聊和草稿。连续读取时只识别框内文字。SCDeck 会在识别前尝试排除输入栏，但可能误判边界，读到未发送的草稿。框内的私聊和小队消息也可能被当作公屏。仅在 Windows 允许时尝试隐藏采集边框。画面、识别或粘贴的文字和译文在本机处理，不上传、不写盘。为避免重复翻译，当前语言的翻译模型会在本机内存中暂存最多 12 条结果，仅在 15 秒内复用相同输入的结果。只保存选区、语言和自动读取偏好。手机不接收字幕。

**游戏中文**　副屏字幕可独立使用。SCDeck 不附带汉化包。使用本机已有的 SC 汉化盒子简中包时，退出游戏，在「设置 → 游戏中文」选择模式并点「确认更改」，才会写入 LIVE 的 `data/system.cfg`，下次启动游戏生效。其他工具管理的语言设置会保留。

「仅公屏中文」将原简中包原样暂存在 LIVE 根目录，从本机 `Data.p4k` 只读提取英文文本表，结合简中包的社区输入法编码，在简中目录生成 `global.ini`。界面保留英文。切到「全部中文」会恢复并启用原包。「关闭」会撤销 SCDeck 的语言更改，移除未经改动的生成文件并恢复原包。若 SC 汉化盒子已安装新包，切换时优先保留新包，旧包仍暂存在 LIVE 根目录。**卸载 SCDeck 前请先选「关闭」并确认。**

手机配对须核验证书，在电脑上确认后授权固定 14 天。只向已授权设备发送副屏所需数据。手机默认只查看。允许操作后，点按或长按滑选后松手可请求一次官方动作，不能模拟电脑按键。断开连接仍可重连，撤销请用「取消授权」。手机可查看同一分片的战报，无法发报。手机不会收到分片号、战报凭证、日志、账本或钱包余额。

**紧急操作**　可选组件，仅限飞船驾驶位和游戏允许的动作。误操作可能损失飞船和货物。弹射按满 1.5 秒即发送。自毁按满 3 秒后再倒计时 3 秒，此时松手不会取消，需点「取消自毁」。发送后 SCDeck 无法撤回或确认后续状态。手机还需在电脑配对时另开「弹射与自毁」，默认关闭，旧配对不会自动获得权限。

**危险战报通知**　默认关闭。在手机设置开启并允许系统通知后，电脑可通过 Apple、Google 或 Microsoft 的推送服务发送加密通知。平台可见订阅地址、IP 和时间。锁屏可能显示事件和「所在地」「目的地」或「任务目标」等提示，不含具体地名或任务标题。订阅只在电脑内存中使用。主动断开手机、授权或订阅失效、重启副屏服务后需重新开启。

Microsoft Edge WebView2 含 Microsoft Defender SmartScreen，会收集并向 Microsoft 发送安全检查信息。参见 [Microsoft 隐私声明](https://aka.ms/privacy) 和 [WebView2 数据说明](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy#smartscreen)。

卸载会保留个人设置。删除方法、证书移除及运行权限见安装目录 `Before-Use.md`。请用[私密安全报告](https://github.com/Arashi3516/SCDeck-Releases/security/advisories/new)联系维护者。

## English

### Setup and permissions

Download `SCDeck-Setup.exe` and compare the published SHA-256 with `Get-FileHash -Algorithm SHA256 .\SCDeck-Setup.exe`. Setup follows your Windows display language and allows switching between English and Simplified Chinese. Run the same version again for repairs. Close the game and SCDeck before upgrading. Setup creates Start menu and shared desktop shortcuts.

The files have no Windows publisher signature. You may see an unknown publisher prompt. Setup, SCDeck, voice recognition and caption translation helpers run with administrator privileges. Video runs at standard user level. Confirm with the same Windows account so your settings and player remain available.

Experimental shield input requires separate confirmation. CIG has not explicitly approved this dynamic key mapping. You can leave it off. Review the [RSI terms](https://robertsspaceindustries.com/en/tos) and [SDK license](https://github.com/cig-oss/starcitizen-sdk/blob/sc-5.0.4/LICENSE).

### Network activity

**Software updates.** When Public data is set to Auto, the desktop app requests a release manifest from GitHub. The check sends no game, account or report data. GitHub and its download service can see your IP address. SCDeck downloads the installer only on request and checks the manifest signature, file size and digest. You decide when to upgrade. You can still check for updates in Settings in Manual mode.

SCDeck refreshes public data from UEX, Star Citizen Wiki, CitizenHQ and RSI as needed. These services see network information such as your IP. Location, wallet, ship, search and cargo matching stay local. Opening player listings requests the selected item ID from UEX. You can remember your choice to open listings in your browser and restore the prompt on the listings page. The phone requests prices through your paired PC. Select **Settings → Public data → Manual** on each device to stop its automatic updates.

**Reading reports.** Desktop radar is on by default. Once the game server is identified, SCDeck automatically joins the public channel in Tokyo. It reads reports every 15 seconds, even after you close Operations. Turn off **Combat radar** in Settings to stop. Each read or submission sends a matching code derived from the server ID in game telemetry. The relay receives the code without the raw ID. Identical codes can link requests and may reveal the server by inference. We have not found explicit permission from CIG for cross-player matching with this derived code in [section 5 of the SDK license](https://github.com/cig-oss/starcitizen-sdk/blob/main/LICENSE#L47-L51) or the public documentation. To keep the matching code on this PC, turn off radar before connecting.

Windows encrypts a random 90-day credential for the current user. The relay sees your IP address and connection times. It uses IP addresses briefly for rate limits and corroboration. It retains random identifiers, credential digests, permissions, expiry and weighting adjustments. Independent reports from another network can give the first reporter a 30-day corroboration bonus. To prevent repeated credit, the relay keeps credential-pair tags in memory for up to 30 days. Unconfirmed reports carry no penalty.

**Submitting a report.** Press Send to share the selected place ID and incident. The ID identifies the place in a public directory. The current location is preselected. You can pick another place visited within the last ten minutes. Only clients presenting the same matching code receive the place, incident, time and corroboration level. The relay cannot verify that a reader is actually on that server. Reports last up to six hours. Turning radar off does not withdraw them. The relay never receives your visit list, quantum destination or mission text.

Only on manual submission, SCDeck checks the current game log and, if it can confirm your account, adds a temporary account tag for five-minute deduplication of the same incident across computers. The relay never sends this tag or the matching code to other players or stores either in its database. No raw account number, nickname, hardware ID or visit history is sent to the relay. Account inference may still be possible.

The app reads the game passphrase locally on connection and does not save a separate copy. Game configuration changes require confirmation. Speech recognition and captions are optional and local. Enabled shortcuts check key state locally without saving typing history. Video shortcuts require player focus. Video sites open on request and use separate profiles. Mobile pairing requires a certificate check and approval on the PC. Access lasts 14 days and starts in view-only mode. With controls enabled, a tap or a press, slide and release can request one official action. The phone cannot simulate keyboard input. Revoke the device on the PC to end access.

The phone can read reports for your shard. It cannot send reports or access shard IDs, report credentials, logs, the logbook or wallet balances.

**Emergency**  This optional widget works only in the pilot seat of a spaceship when the game allows the action. An accidental command could cost you your ship and cargo. Eject sends after a 1.5-second hold. Self-destruct starts a 3-second countdown after a 3-second hold. Releasing during the countdown does not cancel. Tap Cancel before it ends. Once sent, SCDeck cannot recall the request or confirm the outcome. Phones need separate approval for Eject and self-destruct on the PC when pairing. This starts off and existing pairings do not gain access.

**Threat notifications**  Off by default. Once enabled in phone settings with system permission, the PC can send encrypted notifications through Apple, Google or Microsoft push services. The service sees the subscription endpoint, IP address and time. The lock screen may show the event and a label such as Your Location, Destination or Mission Site. Messages omit place names and contract titles. The PC keeps the subscription in memory. Enable it again after a manual disconnect, loss of access, subscription expiry or mobile service restart.

**G-LOC countdown**  When enabled, SCDeck reads the local LIVE Game.log. If you have stayed in the main menu since launch, SCDeck can check up to three backups from the past seven days for the same build and character. Each log is limited to 32 MiB. Build 13486822 uses the bundled gear table. For other builds, Auto can fetch a matching public item table from GitHub, which sees your IP. The compact table and version stay on this device until replaced or cleared. The cache is valid for 24 hours. Logs, gear and manual values stay local. Check your seat reading after changing gear. Manual input takes priority.

**Logbook**  Off by default. When enabled, the PC uses the current game log and observed wallet changes to summarize session times, missions, vehicles, quantum jumps, finances and blueprint rewards. The logbook scans local backups for the current character only when you select Import history. The PC keeps the latest 512 sessions across all characters. SCDeck saves no raw log text and never uploads the logbook. Turning off Auto-record keeps existing sessions. Clearing the logbook stops recording and keeps your blueprint collection. You can remove automatic marks separately in My blueprints.

**Layouts and crafting**  SCDeck creates and reads layout codes offline. They contain only the source scene, screen scope and widget layout. Crafting plans use bundled recipes and quantities you enter. Plans stay on this device and cannot verify your in-game stock.

**Chat captions**  Confirm a frame on first use. Once started, captions resume with the same frame and language the next time you connect and enter the game. **A valid frame saved by an earlier version also enables auto-start.** Switch to public chat first. Closing Operations leaves reading active. Select **Stop** before leaving public chat to end reading, clear recent messages and disable auto-start. While idle, select **Turn off auto-start**. Clear pasted text separately.

Finding chat captures one full frame of the game window for a local preview. It can include private messages and drafts. During continuous reading, SCDeck recognizes only text inside the frame. It tries to exclude the input field before recognition, but it can misjudge the boundary and read unsent drafts. It may also mistake private or party messages for public chat. SCDeck tries to hide the capture border only if Windows allows it. Images, recognized or pasted text and translations stay in memory on this PC. SCDeck never uploads them or writes them to disk. To avoid translating the same text twice, the active language model keeps up to 12 results in local memory. It reuses a result only for identical input within 15 seconds. Only the frame geometry, language and auto-start preference are saved. Phones do not receive captions.

**Chinese in game**  Desktop captions work independently. SCDeck does not include the language pack. To use the Simplified Chinese pack already installed by SC Toolbox, quit the game, select a mode in **Settings → Chinese in game** and choose **Confirm change**. Only then does SCDeck update `data/system.cfg` in your local LIVE installation. Changes take effect at the next game launch. SCDeck preserves language settings managed by other tools.

**Public chat only** moves the original pack intact to the LIVE root folder. SCDeck reads the English text table from the local `Data.p4k` without modifying it and combines it with community input codes from the pack to create `global.ini` in the Simplified Chinese folder. The interface stays in English. **Entire game** restores and enables the original pack. **Off** undoes SCDeck’s language changes, removes the generated file if unchanged and restores the original pack. If SC Toolbox has installed a newer pack, SCDeck leaves it in place and keeps the earlier copy in the LIVE root folder. **Select Off and confirm before uninstalling SCDeck.**

WebView2 includes Microsoft Defender SmartScreen, which collects and sends safety information to Microsoft. See the [Microsoft Privacy Statement](https://aka.ms/privacy) and [WebView2 data privacy](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy#smartscreen).

Uninstalling keeps personal settings. Read `Before-Use.md` in the installation folder for removal instructions and details about permissions. Send [private reports](https://github.com/Arashi3516/SCDeck-Releases/security/advisories/new) for security and privacy concerns.
