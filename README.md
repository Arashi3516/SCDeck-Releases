# SCDeck 1.3.2

把《星际公民》的仪表放到副屏或手机。起飞看护盾，途中查目的地战况，靠港按货单卸货。SCDeck 会随飞行阶段切换布局，每个场景都能自己排。

**[下载 Windows x64 安装程序](https://github.com/Arashi3516/SCDeck-Releases/releases/latest/download/SCDeck-Setup.exe)** · [版本说明和校验值](https://github.com/Arashi3516/SCDeck-Releases/releases/latest) · [安装与隐私](PRIVACY.md) · [问题反馈](https://github.com/Arashi3516/SCDeck-Releases/issues/new) · [私密安全报告](SECURITY.md)

**升级提醒**　如果旧版保存过有效的公屏选框，连接并进入游戏后，字幕会自动开始读取。请先切到公开频道。不想自动读取时，在「航务台 → 字幕」点「关闭自动读取」。已开始读取时点「停止」。

## 第一次使用

1. 退出游戏和旧版 SCDeck。核对发布页的 SHA-256，打开 `SCDeck-Setup.exe`。**Beta 用户只需手动升级这一次**，原来的布局和偏好会保留。
2. 在游戏里开启 **Game Telemetry**，重启游戏。只看仪表时关闭 **Game Telemetry Actions**，保持一键调盾关闭，手机选「只查看」。
3. 打开 SCDeck，口令留空，点「连接游戏」。需要手填时请用遥测口令，别填账号密码。
4. 想用手机时，让两台设备连上同一可信局域网，点「移动端」，按提示配对。

## 一趟飞完，查收获、算材料

在电脑上打开「航务台 → 账本」，开启「自动记录」。下次想知道一趟赚了多少，点开对应会话就能看。过去的蓝图可以点「导入历史」从同一角色的日志里找回。只有能确认获得的奖励才会记入收藏，日志不全的部分可以手动补记。

在「资源 → 蓝图收藏」选一张蓝图，点「算材料」。填入要做的件数和手头已有的材料，就能看到还缺多少。

## 找商店和玩家挂单

在「航务台 → 采购」按价格比较商店，选「清单齐全」只看清单上每件装备都有报价的商店。能确定当前位置时，可选「就近优先」或「仅限同星系」。「玩家挂单」可按卖家或地点搜索，筛选现货和明码标价的挂单。成交前请向卖家核实价格和库存。

## 手机查行情和战报

手机选「只查看」就能查行情和同服战报。若想在锁屏时收到附近、目的地或任务目标的新危险战报，在手机「设置」打开「危险战报通知」。iPhone 请先添加到主屏幕，再从图标打开。通知可随时关闭。

## 底栏与夜视

手机和竖屏上的底栏更矮了。按键保持一行，左右滑动或点箭头查看其余按键。高亮表示已开启，问号表示当前状态未知。

开启 **Game Telemetry Actions** 后，支持夜视的座位会自动显示「夜视」，不占常用键名额。首次使用未收录的驾驶位或有人炮塔时，先在游戏里打开一次夜视。手机需要「查看和操作」权限。

## 选择布局

点「编辑布局」选场景，在场景名旁切换「自动切换」。默认启用八套布局。关掉切换会保留你排好的组件。点组件库里的放大镜，可以用中文、英文或简称搜索。

分享时点「布局码 → 复制」。收到代码后先选好场景和屏幕范围，粘贴查看预览，再点「应用到草稿 → 保存布局」。代码不含个人资料、按键和壁纸。

## 紧急操作

在飞行布局点「添加组件 → 紧急操作」。需要驾驶位和 **Game Telemetry Actions**。手机还需要在配对时单独开启「弹射与自毁」，旧配对不会自动获得权限。

- **弹射**按满 1.5 秒就会发出请求，提前松开可取消。
- **自毁**按满 3 秒后开始 3 秒倒计时。此时松手仍会发送，点「取消自毁」才能中止。

误操作可能损失飞船和货物。发出后 SCDeck 无法撤回，请在游戏中确认结果。

## 公屏字幕

首次使用先切到游戏公屏，打开「航务台 → 字幕 → 自动定位」。15 秒内切回游戏，再回到 SCDeck 核对选框。拖动边缘避开输入栏，点「应用并读取」。下次连接并进入游戏后会自动沿用选框和语言。

同一句话因换行、漏空格或昵称漏字被多次读到时，字幕会结合上下行判断是否重复。读到更清晰的版本后，在原处更新。相似昵称同时出现时，分别保留各自的发言。译文在上，原文在下。请回游戏核对发言者、地名、金额和指令。识别前会尝试排除输入栏，边界判断有误时仍可能读到草稿。框内的私聊也可能被读取。画面、文字和译文只在本机处理，不上传。关闭航务台仍会读取。**离开公屏前点「停止」**，同时取消下次自动读取。

## 游戏中文

副屏字幕可独立使用。若已通过 SC 汉化盒子安装简中包，退出游戏后打开「设置 → 游戏中文」。选「仅公屏中文」可保留英文界面，显示用社区输入法发送的中文。选「全部中文」可启用原汉化包。点「确认更改」，下次启动游戏生效。卸载 SCDeck 前请选「关闭」并确认，撤销语言更改。详见[原包恢复说明](PRIVACY.md)。

## 过载失控倒计时

在「连接选项」开启，自动按最近装备估算。请核对入座时显示的抗荷百分比，可手动修正。使用键盘飞行时，可以同时开启飞行方向键辅助。只有驾驶飞船时的飞行卡会显示倒计时。「若向下」表示仅在持续向下受力时的估算。此功能为实验功能，默认关闭，仅本次连接有效。

## 下次更新

在「设置」里点「检查更新」。下载可以暂停，重开应用后能接着下。退出游戏，点「退出并更新」，在安装器中确认升级。

战况雷达默认开启，可在设置中关闭。实验性一键调盾默认关闭，启用后即使关闭游戏 Actions 仍能发送按键，存在误操作和账号处罚风险。详见[功能说明与数据使用](PRIVACY.md)。

需要 Windows x64、Microsoft Edge WebView2 和 Star Citizen LIVE。SCDeck 免费且独立开发，未获 RSI 或 Cloud Imperium Games 背书。

## English

SCDeck puts your Star Citizen instruments, shield alerts and cargo list on a second screen or phone. Layouts change as you fly. You can edit each one.

**[Download for Windows x64](https://github.com/Arashi3516/SCDeck-Releases/releases/latest/download/SCDeck-Setup.exe)** · [Release notes and SHA-256](https://github.com/Arashi3516/SCDeck-Releases/releases/latest) · [Setup and privacy](PRIVACY.md#english) · [Feedback](https://github.com/Arashi3516/SCDeck-Releases/issues/new) · [Private security reports](SECURITY.md)

**Upgrading?** If an earlier version saved a valid chat frame, captions start automatically when you connect and enter the game. Switch to public chat first. To opt out, select **Turn off auto-start** in **Operations → Captions**, or **Stop** if already reading.

1. Quit the game and SCDeck. Check the published SHA-256 and run `SCDeck-Setup.exe`. **Coming from a beta?** Upgrade manually once. Your layouts and preferences carry over.
2. Enable **Game Telemetry** in Star Citizen and restart the game. For a read-only display, leave **Game Telemetry Actions** and experimental shield input off and keep the phone in view-only mode.
3. Select **Connect game** with the passphrase blank. If prompted, use the telemetry passphrase. Never enter your RSI password.
4. For a phone display, connect both devices to the same trusted network and start pairing on the PC.

**Logbook and blueprints.** Enable **Auto-record** in **Operations → Logbook** on the PC. Use **Import history** to recover sessions and confirmed blueprint rewards from the same character’s local logs. Missing entries can be marked manually. Select **Materials** in your blueprint collection and enter the quantity and materials on hand to see what you still need.

**Shop.** In **Operations → Shop**, compare stores by price or select **All items quoted** to see stores with a quote for every item on your list. When your location is known, you can choose **Nearest first** or **Same system only**. Search **Player listings** by seller or location and filter for stock and listed prices. Confirm prices and stock with the seller.

**Phone.** View-only access includes market prices and reports for your shard. Enable **Threat notifications** in phone settings for new danger at your location, destination or mission target. On iPhone, open SCDeck from the Home Screen first. Turn notifications off at any time.

**Quick controls.** The shorter bar keeps one row in portrait mode. Swipe or tap the arrows to see more. A highlight means on. A question mark means the current state is unknown.

**Night vision.** With **Game Telemetry Actions** enabled, compatible seats get an extra night vision button without using a saved slot. For an unlisted pilot seat or manned turret, first turn night vision on in the game. Phone controls require permission on the PC.

**Layouts.** In the layout editor, select a scene and use the switch beside its name. Eight layouts are active by default. Turning off a scene keeps its widgets for later. Search the widget library by name, alias or abbreviation.

Use **Layout code** to copy a layout. Pick a scene and screen size before pasting a code. Review it in the editor before saving. The code leaves out personal data, controls and wallpaper.

**Emergency.** Add this widget to a flight layout. You need the pilot seat and **Game Telemetry Actions**. Phones also need separate **Eject and self-destruct** permission when pairing. Existing pairings keep their previous permissions.

- Hold **Eject** for 1.5 seconds to send the request. Release early to cancel.
- Hold **Self-destruct** for 3 seconds to start a 3-second countdown. Releasing during the countdown still sends the request. Tap **Cancel** before time runs out.

An accidental command can cost you your ship and cargo. SCDeck cannot recall a sent request. Check the outcome in the game.

**Chat captions.** On first use, switch to public chat. Select **Operations → Captions → Find chat** and return to the game within 15 seconds. Back in SCDeck, adjust the frame to exclude the input field and select **Apply and read**. Captions resume with that frame and language the next time you connect and enter the game.

Captions use nearby lines to recognize a message even if a word wraps, a space disappears or a letter drops out of a name. A clearer reading updates the same line. Similar names visible together keep separate entries. Translations appear above the original. Check names, locations, amounts and instructions in the game. SCDeck tries to exclude the input field before recognition. It can misjudge the boundary and read drafts. It may also read private messages inside the frame. Images, text and translations stay on this PC. Closing Operations keeps captions running. Select **Stop** before leaving public chat to stop reading and disable auto-start.

**Chinese in game.** Desktop captions work independently. If you have the Simplified Chinese pack from SC Toolbox, quit the game and open **Settings → Chinese in game**. **Public chat only** keeps the English interface and displays Chinese sent using the community input method. **Entire game** enables the original pack. Choose **Confirm change** and restart the game. Before uninstalling SCDeck, select **Off** and confirm to undo the changes. See [how the original pack is restored](PRIVACY.md#english).

**G-LOC countdown.** Enable it in **Connection options** to estimate G-force resistance from your most recent gear. Check the percentage against the one shown when you take your seat. You can enter it yourself. Keyboard pilots can enable flight key sensing to help identify the direction. The countdown appears on the flight widget only while piloting a ship. “If G acts down” assumes that downward load continues. This experimental option is off by default and lasts for one connection.

For future releases, go to **Settings → Check for updates**. Pause and resume downloads across restarts. Close the game, select **Quit and update**, then confirm in the installer.

Combat radar is on by default. You can turn it off in Settings. Experimental shield input is off by default. It can send keys even when game Actions are off, with a risk of unintended input or account penalties. Read the [feature and data notice](PRIVACY.md#english).

Requires Windows x64, Microsoft Edge WebView2 and Star Citizen LIVE. SCDeck is free, independent and unaffiliated with RSI or Cloud Imperium Games.
