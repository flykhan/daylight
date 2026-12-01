# Daylight

**中文** | [English](README.en.md) | [Deutsch](README.de.md)

一个不了解你数据的安卓心情日记。没有账号、没有服务器、没有统计、没有广告，也没有联网权限。一切都留在你的设备上。

<p align="center">
  <img src="docs/screenshots/en/heute.png" width="30%" alt="今天：选一个心情，回看以前的日子">
  <img src="docs/screenshots/en/editor.png" width="30%" alt="记录：分组的心情与活动">
  <img src="docs/screenshots/en/kalender.png" width="30%" alt="日历：一天一个心情">
</p>
<p align="center">
  <img src="docs/screenshots/en/einblicke.png" width="30%" alt="洞察：平均值、趋势与心情分布">
  <img src="docs/screenshots/en/pixel.png" width="30%" alt="洞察：一年一像素">
  <img src="docs/screenshots/en/verlauf.png" width="30%" alt="历史：可搜索全部记录">
</p>

<sub>所有截图使用的都是内置示例数据。</sub>

## 亮点

- 🔒 **完全离线。** Daylight 没有联网权限。你的记录存在本机数据库里，只有你自己分享备份时才会离开设备。[Exodus Privacy 报告](https://reports.exodus-privacy.eu.org/en/reports/de.behla.daylight/latest/)在 Play 版本中没有发现任何追踪器。
- ⚡ **几秒钟就能记完。** 点一个心情，勾上做了什么，结束。备注、自定义数值（比如体重）和每天一张照片都是可选的。
- 📦 **换 App 不费劲。** Daylight 可以完整导入其它 App 的心情日记，无论是 CSV 导出还是带照片的备份。它也支持导出 CSV；给医生或心理咨询师的话，可以在设备上直接生成包含心情、睡眠、数值和活动的 PDF 报告。
- 📊 **看见自己的规律。** 趋势、按星期、按月份与你本人的常态区间对照，一年一像素，活动／数值／睡眠／步数与好日子坏日子的关联检验（也包括对第二天的影响），以及备注里的高频词。始终是对你记录的描述，从不下诊断。
- 🌅 **转折点。** 标记改变了什么的日子，比如换工作或搬家，然后对比之前和之后。
- 🧪 **自我实验。** 连着几周做一件事，比如下午两点后不喝咖啡，然后把自己的记录前后并排对比。样本太少、或者差异还在你日常波动范围内时，Daylight 会如实告诉你。
- 🏆 **坚持有奖。** 连续记录的天数和周数、备注、照片、活动、睡眠、步数都能拿星章。只奖励记录行为本身，从不奖励某天过得好不好。
- 🔭 **诚实的展望。** Daylight 会估计未来七天，但只在你自己的数据上确实比瞎猜更准的地方才给。达不到时，它会退回去并如实说明。
- ❤️ **需要的话，接入健康数据。** 可以从 Health Connect（比如智能手表）读取步数、睡眠、静息心率和运动。只读，而且只在你同意之后。
- 🌙 **夜晚的深色模式。** 一套跟随系统、也可以固定浅色或深色的夜蓝配色，心情色和一年一像素都针对深色背景调过。季节主题也跟着来。
- 🛡️ **有保护。** 可以用设备锁屏给 App 上锁，上锁时不截屏，也不上安卓云备份。可选的晚间提醒不会透露日记里的任何内容。

应用支持英语、德语、西班牙语、葡萄牙语（巴西）、法语、意大利语、荷兰语、波兰语、土耳其语、印尼语和简体中文。

## 安装

最省事的是从 [Google Play](https://play.google.com/store/apps/details?id=de.behla.daylight) 装。

没有 Google 账号的话，用本仓库每个 [Release](https://github.com/flykhan/daylight/releases/latest) 里附的 APK。在手机上下载后打开，安卓会问一次是否允许浏览器安装应用。

> 本仓库的 APK 由 fork 自行签名，和 Play 版、上游版都不是同一个密钥，覆盖安装会冲突，装之前先把旧的卸载掉。

想让 APK 自动保持最新，可以用 [Obtainium](https://github.com/ImranR98/Obtainium) 直接从 releases 抓：

[<img src="docs/badges/obtainium.png" alt="从 Obtainium 获取" height="48">](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22de.behla.daylight%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fflykhan%2Fdaylight%22%2C%22author%22%3A%22Paul%20Behla%22%2C%22name%22%3A%22Daylight%22%7D)

本仓库的 APK 都用同一把密钥签名。要验证，比对证书的 SHA-256 指纹（`apksigner verify --print-certs daylight-X.Y.Z.apk`）：

```
2D:44:A0:F8:89:85:36:BF:57:1E:1B:36:FB:0A:8F:7D:DB:6F:9F:BA:38:3B:B7:F1:54:E7:4E:B5:6D:80:41:39
```

Daylight 不是医疗器械，也不能替代建议或治疗。如果你已经低落了一段时间，找个信任的人聊聊，或者拨打当地的心理支持热线；[findahelpline.com](https://findahelpline.com/) 按国家列出了免费热线。

## 它是怎么来的

大部分代码是在我的指导下由 AI 编程助手（Claude Code）写的。做什么由我决定，每一处改动我都审查和测试，应用也由我维护。

## 开发

安装、架构和发布流程写在 [`docs/development.md`](docs/development.md)（德语）。我一般不接受 pull request，但欢迎以 issue 的形式报告 bug，见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。