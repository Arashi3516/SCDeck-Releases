# SCDeck 1.2.0

把《星际公民》的仪表放到副屏或手机。起飞看护盾，途中查目的地战况，靠港按货单卸货。SCDeck 会随飞行阶段切换布局，每个场景都能自己排。

**[下载 Windows x64 安装程序](https://github.com/Arashi3516/SCDeck-Releases/releases/latest/download/SCDeck-Setup.exe)** · [版本说明和校验值](https://github.com/Arashi3516/SCDeck-Releases/releases/latest) · [安装与隐私](PRIVACY.md) · [问题反馈](https://github.com/Arashi3516/SCDeck-Releases/issues/new) · [私密安全报告](SECURITY.md)

## 第一次使用

1. 退出游戏和旧版 SCDeck。核对发布页的 SHA-256，打开 `SCDeck-Setup.exe`。**Beta 用户只需手动升级这一次**，原来的布局和偏好会保留。
2. 在游戏里开启 **Game Telemetry**，重启游戏。只看仪表时关闭 **Game Telemetry Actions**，保持一键调盾关闭，手机选「仅查看」。
3. 打开 SCDeck，口令留空，点「连接游戏」。需要手填时请用遥测口令，别填账号密码。
4. 想用手机时，让两台设备连上同一可信局域网，点「移动端」，按提示配对。

## 底栏与夜视

手机和竖屏上的底栏更矮了。按键保持一行，左右滑动或点箭头查看其余按键。高亮表示已开启，问号表示当前状态未知。

开启 **Game Telemetry Actions** 后，支持夜视的座位会自动显示「夜视」，不占常用键名额。首次使用未收录的驾驶位或有人炮塔时，先在游戏里打开一次夜视。手机需要「查看和操作」权限。

## 选择布局

点「编辑布局」选场景，在场景名旁切换「自动切换」。默认启用八套布局。关掉切换会保留你排好的组件。点组件库里的放大镜，可以用中文、英文或简称搜索。

## 过载失控倒计时

在「连接选项」开启，自动按最近装备估算。请核对入座时显示的抗荷百分比，可手动修正。使用键盘飞行时，可以同时开启飞行方向键辅助。只有驾驶飞船时的飞行卡会显示倒计时。「若向下」表示仅在持续向下受力时的估算。此功能为实验功能，默认关闭，仅本次连接有效。

## 下次更新

在「设置」里点「检查更新」。下载可以暂停，重开应用后能接着下。退出游戏，点「退出并更新」，在安装器中确认升级。

战况雷达默认开启，可在设置中关闭。实验性一键调盾默认关闭，启用后即使关闭游戏 Actions 仍能发送按键，存在误操作和账号处罚风险。详见[功能说明与数据使用](PRIVACY.md)。

需要 Windows x64、Microsoft Edge WebView2 和 Star Citizen LIVE。SCDeck 免费且独立开发，未获 RSI 或 Cloud Imperium Games 背书。

## English

SCDeck puts your Star Citizen instruments, shield alerts and cargo list on a second screen or phone. Layouts change as you fly. You can edit each one.

**[Download for Windows x64](https://github.com/Arashi3516/SCDeck-Releases/releases/latest/download/SCDeck-Setup.exe)** · [Release notes and SHA-256](https://github.com/Arashi3516/SCDeck-Releases/releases/latest) · [Setup and privacy](PRIVACY.md#english) · [Feedback](https://github.com/Arashi3516/SCDeck-Releases/issues/new) · [Private security reports](SECURITY.md)

1. Quit the game and SCDeck. Check the published SHA-256 and run `SCDeck-Setup.exe`. **Coming from a beta?** Upgrade manually once. Your layouts and preferences carry over.
2. Enable **Game Telemetry** in Star Citizen and restart the game. For a read-only display, leave **Game Telemetry Actions** and experimental shield input off and keep the phone in view-only mode.
3. Select **Connect game** with the passphrase blank. If prompted, use the telemetry passphrase. Never enter your RSI password.
4. For a phone display, connect both devices to the same trusted network and start pairing on the PC.

**Quick controls.** The shorter bar keeps one row in portrait mode. Swipe or tap the arrows to see more. A highlight means on. A question mark means the current state is unknown.

**Night vision.** With **Game Telemetry Actions** enabled, compatible seats get an extra night vision button without using a saved slot. For an unlisted pilot seat or manned turret, first turn night vision on in the game. Phone controls require permission on the PC.

**Layouts.** In the layout editor, select a scene and use the switch beside its name. Eight layouts are active by default. Turning off a scene keeps its widgets for later. Search the widget library by name, alias or abbreviation.

**G-LOC countdown.** Enable it in **Connection options** to estimate G-force resistance from your most recent gear. Check the percentage against the one shown when you take your seat. You can enter it yourself. Keyboard pilots can enable flight key sensing to help identify the direction. The countdown appears on the flight widget only while piloting a ship. “If G acts down” assumes that downward load continues. This experimental option is off by default and lasts for one connection.

For future releases, go to **Settings → Check for updates**. Pause and resume downloads across restarts. Close the game, select **Quit and update**, then confirm in the installer.

Combat radar is on by default. You can turn it off in Settings. Experimental shield input is off by default. It can send keys even when game Actions are off, with a risk of unintended input or account penalties. Read the [feature and data notice](PRIVACY.md#english).

Requires Windows x64, Microsoft Edge WebView2 and Star Citizen LIVE. SCDeck is free, independent and unaffiliated with RSI or Cloud Imperium Games.
