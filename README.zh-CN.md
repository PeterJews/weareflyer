<p align="center">
  <img src="https://dl.weareflyer.com/site/github/2026-12/logo.png" width="96" alt="WeAreFlyer 图标">
</p>

<h1 align="center">WeAreFlyer</h1>

<p align="center">
  宝可梦 GO 的 iPhone 改定位工具：说明文档、演示和免费资料。<br>
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <b>简体中文</b> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a>
</p>

WeAreFlyer 是一款 iPhone 宝可梦 GO 飞人工具（Pokémon GO spoofer）。它在 Mac、Windows 电脑或 Android 手机上运行，通过蓝牙修改 iPhone 的定位，不用越狱，iPhone 上也不用装任何东西。这个仓库放的是应用的说明文档、简短演示，以及一些不管用哪个改定位工具都能用上的资料。

## 演示

iPhone 上的游戏和电脑上的 WeAreFlyer 同步录屏。

<table>
  <tr>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/teleport.gif" width="220" alt="宝可梦 GO 瞬移"><br>瞬移</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/goplus-v2.gif" width="220" alt="虚拟 GO Plus"><br>虚拟 GO Plus</td>
    <td align="center" width="33%"><img src="https://dl.weareflyer.com/site/github/2026-12/routes-joystick.gif" width="220" alt="路线和摇杆"><br>路线和摇杆</td>
  </tr>
</table>

## 仓库里的免费资料

| 文件夹 | 内容 |
|---|---|
| [`gpx/`](gpx) | 纽约中央公园、东京上野公园、新加坡滨海湾、悉尼环形码头的步行环线，标准 GPX 格式。 |
| [`nextdns/`](nextdns) | 两份 NextDNS 屏蔽清单，防止 iOS 把定位拉回真实位置，附设置步骤（英文）。 |
| [`data/`](data) | 按距离计算的瞬移冷却时间，[CSV](data/cooldown.csv) 和 [JSON](data/cooldown.json) 两种格式（玩家社区估算）。 |

## 功能

- **瞬移**：点地图、搜索地点或粘贴坐标，出发前就显示距离和冷却时间。
- **摇杆**：用键盘或屏幕上的圆环走路，可选步行、骑车、开车速度。
- **路线**：放几个点或导入 GPX 文件，可以循环，也可以来回走。
- **虚拟 GO Plus**：在电脑或 Android 手机上运行，边走边自动抓宝、转补给站，两项可以分开开关，并统计捕获率。
- **扫描**：不移动位置，先看某个地方的实时宝可梦、团战和任务，再飞过去或走过去。
- **自动刷**：自动生成串起附近好宝可梦的步行路线，或者绕附近补给站最短的一圈。
- **最多 3 部 iPhone**，一台电脑同时控制。
- 七种语言：English、日本語、简体中文、한국어、Español、Français、Deutsch。

## 开始使用

需要一部 iPhone，加一台有蓝牙的 Mac、Windows 10/11 电脑或 Android 手机。

1. 下载 [Mac 版](https://weareflyer.com/zh-hans/download/mac)、[Windows 版](https://weareflyer.com/zh-hans/download/windows) 或 [Android 版](https://weareflyer.com/zh-hans/download/android)。
2. 用 Discord 登录，用蓝牙和 iPhone 配对一次。
3. 在地图上选个地方，飞过去或走过去。

各平台详细步骤：[快速上手](https://weareflyer.com/zh-hans/quick-start) · [兼容性](https://weareflyer.com/zh-hans/compatibility)

## 常见问题

**需要越狱 iPhone 吗？** 不需要。WeAreFlyer 在电脑或 Android 手机上运行，通过蓝牙和 iPhone 通信。

**定位被拉回来了，为什么？** iOS 会用附近的 Wi-Fi 向苹果的定位服务器核对位置。看 [`nextdns/`](nextdns) 和[排查指南](https://weareflyer.com/zh-hans/fix-location)。

**长距离瞬移后要等多久？** 看 [`data/cooldown.csv`](data/cooldown.csv)。WeAreFlyer 也会自动倒计时。

**会上传我的位置吗？** 不会。定位只在你自己的设备上生成。

**完全没有风险吗？** 任何改定位工具都做不到。按冷却时间玩，用自然速度走，别在各大洲之间来回跳。

更多：[weareflyer.com/zh-hans/faq](https://weareflyer.com/zh-hans/faq) · 提问：[Discussions](../../discussions) 或 [Discord](https://discord.gg/kWRRspduz7)

## 说明

应用本身不开源，只在 [weareflyer.com](https://weareflyer.com/zh-hans/download) 发布。`gpx/`、`nextdns/`、`data/` 里的文件可以免费使用；GPX 地图数据 © OpenStreetMap 贡献者（ODbL）。

<sub>WeAreFlyer 是独立产品，与 Niantic、The Pokémon Company、Nintendo 无任何关联，也未获得其授权或赞助。所有商标归各自所有者所有。</sub>
