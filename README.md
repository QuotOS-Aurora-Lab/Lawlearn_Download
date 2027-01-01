<p align="center">
  <img src="docs/assets/icon.png" width="72" alt="">
</p>

<h1 align="center">Lawlearn 5.1.0</h1>

<p align="center">离线法库更新至 2027-01-01　·　<a href="#praxis51">Mac Praxis 5.1 从引文查到沿革</a></p>

<p align="center">
  <a href="https://quotos-aurora-lab.github.io/Lawlearn_Download/"><strong>前往下载页</strong></a>　·　<a href="#android">Android 下载</a>　·　<a href="#ios">iPhone 与 iPad 下载</a>　·　<a href="#install">Mac 安装</a>　·　<a href="#sideload">IPA 侧载教程</a>　·　<a href="#checksums">校验值</a>　·　<a href="#archive">历史存档</a>
</p>

<a id="下载"></a>

## 下载 macOS 版

两版都适用于 **Apple 芯片 Mac，macOS 14 或更高版本**。可并排安装，收藏、笔记和专题分别保存在本机。

> [!WARNING]
> **Mac 两版均采用临时签名，未经 Apple 公证。实测 Gatekeeper 拒绝运行，下载后可能无法打开。** 即使 SHA-256 一致，也无法据此验证开发者身份或排除恶意软件。若系统拦截或来源存疑，请停止安装。 [Apple 安全说明](https://support.apple.com/zh-cn/102445)

| 5.1.0 版本 | 适合的工作 | 下载 |
| --- | --- | --- |
| [Lawlearn 普通版](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v5.1.0) | 在法考范围内离线查法、对照阅读、做笔记、复制引注和整理专题 | [普通版 DMG · 40.7 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v5.1.0/Lawlearn-5.1.0.dmg) |
| [Lawlearn Praxis 满血版](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-praxis-v5.1.0) | 包含普通版功能，扩展法库，支持引文关联、历史全文对照、本机语音查法、Eaue 材料追问和模拟法庭 | [Praxis DMG · 502.0 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-praxis-v5.1.0/Lawlearn_Praxis-5.1.0.dmg) |

<a id="android"></a>

## 下载 Android 版

**[Lawlearn Praxis 5.1.0（510）· ARM64 APK · 728.0 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v5.1.0/Lawlearn_Praxis-5.1.0-Android-arm64.apk)**　·　[更新说明](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Android-v5.1.0)　·　[校验值](#checksums)

本次更新离线法库。适用于 **Android 8.0 及以上的 ARM64 手机、平板和折叠屏**。安装包内含 Eaue 本机模型。启用本机对话需要至少 6 GB 运行内存和约 640 MB 额外存储空间，内存不足仍可离线查法。

从 5.0.0 升级前请备份重要资料，核对校验值后打开 APK 覆盖安装。请勿先卸载或清除应用数据。

<a id="ios"></a>

## 下载 iPhone 与 iPad 体验版

**[Lawlearn Praxis 5.1.0 Preview 1 · 通用 IPA · 668.7 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/iOS-praxis-v5.1.0-preview.1/Lawlearn-Praxis-5.1.0-iOS.ipa)**　·　[侧载教程](#sideload)　·　[体验版说明](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/iOS-praxis-v5.1.0-preview.1)

本次更新离线法库。适用于 **iOS 17 或 iPadOS 17 及以上**。iPhone 和 iPad 共用一个**未签名 IPA**。在 Safari 里下载只会保存文件，需用电脑和自己的 Apple 账户签名侧载。

已内置 Eaue 端侧模型。本机生成需要至少 6 GB 运行内存，建议 8 GB。低于 6 GB 仍可离线查法，也可自行配置 API。

## 2027-01-01 法库更新

Mac 普通版按法考范围收录法律和相关司法解释。本次换用新版《商标法》，补齐《公司法》第 266 条第二款。

Mac、Android 和 iOS 版 Praxis 的离线法库将 8 部法律和 1 件司法解释标为现行有效，包括《商标法》《农业法》《注册会计师法》的新版本，以及《国家消防救援人员法》和涉外民事关系法律适用法解释（三）。

截至 1 月 1 日，Praxis 仍将《水法》修订本标为待施行（3 月 22 日），保留 2016 年修正本供查阅。《金融法》《银行业监督管理法》修订本和关于修改《中国人民银行法》的决定也标为待施行（4 月 1 日）。《中国人民银行法》此次仅补入修改决定，尚无修正后的整合全文。

<a id="praxis51"></a>

## Mac Praxis 5.1 从引文查到沿革

1. **从引文找到原文**　按 ⌘K 输入「《民法典》第五百一十一条第四项」。无法唯一定位到款或项时，Praxis 会保留整条，提示你核对。
2. **沿引用查上下文**　展开「关联与解释」，核对第 511 条中的「前条」和引用本条的第 602 条。在「关联链」中拖动关系球，点节点预览引文。
3. **对照旧版全文**　按 ⌥⌘V 查看沿革。在「全法」中还能读到与现行条号无法一一对应的旧条文。历史库覆盖 194 个法组、763 个版本。条号对应关系仅辅助定位，请结合施行日期和原文判断。
4. **回到材料核实**　合同审查分列原文风险、待人工确认和未匹配项目。案情检索区分买卖、租赁、承揽和运输，付款争议可回看凭证。

比较阅读可用 ⌘K 搜索「日本刑法199」或「18 U.S.C. § 39A」。收录范围为日本刑法本则和美国联邦法典第 18 编第一部分，两者均不用于国内实务推荐。

两个 Mac 版都可按 ⌘F 进入搜索框，在右端切换范围。输入多个关键词时，结果须全部命中。「设置 → 外观 → 界面语言」支持简体中文、繁體中文、English 和日本語，法条和笔记保留原文。

## 再见，老朋友。你好，Eaue。

<p align="center">
  <a href="https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/main/Characters/Cecil.md"><img src="assets/char-cecil.png" width="76" alt="谢辞希 · Cecil"></a>
  <a href="https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/main/Characters/Aetheria.md"><img src="assets/char-aetheria.png" width="76" alt="伊诗雅 · Aetheria"></a>
  <a href="https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/main/Characters/Nox.md"><img src="assets/char-nox.png" width="76" alt="罗亘斯 · Nox"></a>
  <a href="https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/main/Characters/Scheien.md"><img src="assets/char-scheien.png" width="76" alt="夏依恩 · Scheien"></a>
</p>

[谢辞希](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/main/Characters/Cecil.md)　·　[伊诗雅](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/main/Characters/Aetheria.md)　·　[罗亘斯](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/main/Characters/Nox.md)　·　[夏依恩](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/main/Characters/Scheien.md)

以后打开对话窗，听不到谢辞希那声「阁下」了。伊诗雅大概会说，桌子都擦了三遍，怎么还没写完？罗亘斯会慢半拍地回一句「收到」，夏依恩还在替我们改最后一个标点。

谢谢你们陪我们读过那么多页。也谢谢还记得他们的你。

从 5.0 起，四位初代角色告别对话窗，由 Eaue 接手。你们熟悉的紫发女孩一直代表 Eaue 对外活动。时间一久，大家都以为她就是 Eaue。画里那位红发男子，才是 Eaue 的造物主。

<p align="center">
  <a href="https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art/blob/63554861577793af1f4d5b9f4894c4ba150e66c4/Assets/Illustrations/Eaue与ウラ_书页间的午睡.png"><img src="docs/assets/eaue-ura.png" width="700" alt="Eaue 的造物主翻开书，发现团子猫ウラ睡在书页间"></a><br>
  <em>《书页间的午睡》 · <a href="https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art">Lawlearn Art</a></em>
</p>

旧角色的记忆会尽可能转入 Eaue。无法转换的记录保留在旧数据区，可从「设置 → Eaue 记忆」导出。

<a id="试试-50"></a>

## Mac 常用快捷键

- **直达原文**　按 ⌘K 输入「民法典509」，回车读第五百零九条。按 ⇧⌘C 复制引注，或按 ⌥⌘N 打开独立对照窗口。
- **整理研究稿**　按 ⇧⌘B 打开专题工作台。把条文归到同一争点下，标出支持、反对或背景，补上批注，导出 Word 或 Markdown。
- **用语音查法**　使用 Praxis 时按 ⌥⌘E，说「打开宪法第三十三条，然后下一条」。第一次可以先试用示例，无需麦克风。

<a id="install"></a>

## Mac 安装与升级

> **Mac 两版均采用临时签名，未经 Apple 公证。实测 Gatekeeper 拒绝运行，下载后可能无法打开。** 即使 SHA-256 一致，也无法据此验证开发者身份或排除恶意软件。若系统拦截或来源存疑，请停止安装。

1. 在苹果菜单的「关于本机」中确认芯片和系统版本。升级前请退出旧版，备份重要资料。从 Praxis 5.0 升级时请整包替换，保留原资料目录。请勿单独替换可执行文件。
2. 打开 DMG，把 `Lawlearn.app` 或 `Lawlearn Praxis.app` 拖入「应用程序」，然后推出磁盘映像。
3. 若系统允许打开应用，按 F1 查看使用指南。查法和整理专题可离线完成，云端功能需自行配置模型服务。请勿向第三方服务提交涉密材料。

<a id="sideload"></a>

## IPA 侧载教程

1. **准备电脑。** 在 Mac 或 Windows 电脑上[下载通用 IPA](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/iOS-praxis-v5.1.0-preview.1/Lawlearn-Praxis-5.1.0-iOS.ipa)，[核对校验值](#checksums)，无需解压。安装 [Sideloadly](https://sideloadly.io/)。Windows 用户还需按官网提示安装 iTunes 和 iCloud。
2. **连接设备。** 用数据线连接 iPhone 或 iPad，解锁设备。确认是自己的电脑后，按提示轻点「信任」。
3. **签名安装。** 在 Sideloadly 里选中设备，拖入 IPA，输入自己的 Apple 账户，点击「Start」并按提示完成验证。
4. **打开 Praxis。** 若提示开发者不受信任，请在「设置 → 通用 → VPN 与设备管理」中核对并信任自己的账户。若系统要求开启[开发者模式](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)，请前往「设置 → 隐私与安全」，阅读提示后重启并确认。

**如何续签？** 免费个人团队的[签名有效期为 7 天](https://developer.apple.com/help/account/basics/about-your-developer-account/)。到期前用同一账户在 Sideloadly 中刷新签名。建议先备份重要资料，续签时请保留已安装的应用。

体验版尚未完成第三方账户的真机侧载验证。请勿向他人提供密码或验证码。

<a id="checksums"></a>

## SHA-256 校验

在 Mac「终端」输入 `shasum -a 256`，加一个空格，拖入 DMG、APK 或 IPA 后回车。Windows 可运行 `certutil -hashfile "文件路径" SHA256`。请在签名前核对 IPA，若校验值不一致，请勿安装。

| 5.1.0 安装包 | SHA-256 |
| --- | --- |
| [`Lawlearn-5.1.0.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v5.1.0/Lawlearn-5.1.0.dmg) | `21fe0b3bbe1de328c9c2442cb6e555923e2f8bc8e6936e8d43eaf9046bf1e248` |
| [`Lawlearn_Praxis-5.1.0.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-praxis-v5.1.0/Lawlearn_Praxis-5.1.0.dmg) | `330127bcd3c9d159dcd6fbb748e37a416e8e1855c2450aedb427c5eb16a2e8b8` |
| [`Lawlearn_Praxis-5.1.0-Android-arm64.apk`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v5.1.0/Lawlearn_Praxis-5.1.0-Android-arm64.apk) | `5d81eabb3e4d59b4b4e75df2b1dec3a1803d816ff5dceb220be6ccf89be79e03` |
| [`Lawlearn-Praxis-5.1.0-iOS.ipa`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/iOS-praxis-v5.1.0-preview.1/Lawlearn-Praxis-5.1.0-iOS.ipa) | `a6ba0b034294258357132d84191d78a16e76249bb009c353e69e11f5e72567e8` |

旧版安装包的 [SHA-256 校验值](#archive-sums) 见历史存档。

<a id="archive"></a>

## 历史存档

这里保留 5.0.0 的四个安装包和更早的历史版本。旧版法库反映当时的收录情况。

[下载当前版本](#下载)　·　[查看全部发布记录](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases)

| 平台 | 版本 | 下载安装包 | 说明 |
| --- | --- | --- | --- |
| macOS 普通版 | [5.0.0](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v5.0.0) | [DMG · 78.7 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v5.0.0/Lawlearn-5.0.0.dmg) | Apple 芯片 · macOS 14 或更高版本 |
| macOS Praxis | [5.0.0](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-praxis-v5.0.0) | [DMG · 484.3 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-praxis-v5.0.0/Lawlearn_Praxis-5.0.0.dmg) | Apple 芯片 · macOS 14 或更高版本 |
| Android Praxis | [5.0.0（504）](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Android-v5.0.0) | [APK · 720.6 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v5.0.0/Lawlearn_Praxis-5.0.0-Android-arm64.apk?build=504) | Android 8.0 及以上 · ARM64 |
| iOS / iPadOS Praxis | [5.0.0 Preview 1](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/iOS-praxis-v5.0.0-preview.1) | [IPA · 652.4 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/iOS-praxis-v5.0.0-preview.1/Lawlearn-Praxis-5.0.0-iOS.ipa) | iOS 17 或 iPadOS 17 及以上 · 未签名侧载 |
| macOS | [4.6.2](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v4.6.2) | [普通版 · 75.6 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v4.6.2/Lawlearn-4.6.2.dmg)　[Alpha · 114.2 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-alpha-v4.6.2/Lawlearn-Alpha-4.6.2.dmg) | Apple 芯片 · macOS 14 或更高版本 |
| macOS | [3.14.0](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v3.14.0) | [DMG · 31.4 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v3.14.0/Lawlearn-3.14.0.dmg) | macOS 14 或更高版本 |
| macOS | [2.6.0](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v2.6.0) | [DMG · 18.8 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v2.6.0/Lawlearn-2.6.0.dmg) | 早期版本，可能不兼容新系统 |
| macOS | [1.2.3](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v1.2.3) | [DMG · 117.7 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v1.2.3/Lawlearn_v1.2.3_macOS.dmg) | 早期版本，可能不兼容新系统 |
| Android | [1.5.2](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Android-v1.5.2) | [APK · 35.0 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v1.5.2/Lawlearn_v1.5.2_android.apk) | Android 8.0 及以上 · ARM64 |
| Windows | [2.0.1](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Windows-v2.0.1) | [完整版 · 91.9 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v2.0.1/Lawlearn-Setup-2.0.1.exe) | Windows 10 1809（build 17763）及以上，64 位 |
| Windows | [1.5.1](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Windows-v1.5.1) | [完整版 · 205.8 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1/Lawlearn-Setup-1.5.1.exe)　[Lite · 136.3 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1-Lite/Lawlearn-Lite-Setup-1.5.1.exe) | Windows 7 SP1 及以上，64 位 |

<a id="archive-sums"></a>

<details>
<summary>查看存档安装包的 SHA-256</summary>

| 文件 | SHA-256 |
| --- | --- |
| [`Lawlearn-5.0.0.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v5.0.0/Lawlearn-5.0.0.dmg) | `0c38025eebd3b4805a71cd3ba2b0c5918f9a729cc3d4f9a58c943e6f1aaef8ac` |
| [`Lawlearn_Praxis-5.0.0.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-praxis-v5.0.0/Lawlearn_Praxis-5.0.0.dmg) | `5e06bee64dd3c6a0ac541047437b0fd94168ac7c99273401102be5e7a33a3e40` |
| [`Lawlearn_Praxis-5.0.0-Android-arm64.apk`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v5.0.0/Lawlearn_Praxis-5.0.0-Android-arm64.apk?build=504) | `8d48d2f097e3c95acbcb6c019b8252d8bb1ff80c4a711715bd96555c61bc1475` |
| [`Lawlearn-Praxis-5.0.0-iOS.ipa`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/iOS-praxis-v5.0.0-preview.1/Lawlearn-Praxis-5.0.0-iOS.ipa) | `3ac38bb764c6eb80dab2f49de66e3489847ca561bf0f029ce4e5ffe0334335fb` |
| [`Lawlearn-4.6.2.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v4.6.2) | `f2fd4685b1809c57d0f27b172511024f65e797d461c8e8fdd9a9a6853ec56303` |
| [`Lawlearn-Alpha-4.6.2.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-alpha-v4.6.2) | `68d570a8870ca39db00afa505445edd022ff0a4026b1d904b88e9da30c9fea06` |
| [`Lawlearn-3.14.0.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v3.14.0) | `74d9311f1d8895d0a62ab12cfcebf2668631cad6d87f234cb2fc1e0f3c651238` |
| [`Lawlearn-2.6.0.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v2.6.0) | `7cdb421c1168c248638c02812b8ca33fcbc30d960d9b1f57e5d98a1189dd3e9d` |
| [`Lawlearn_v1.2.3_macOS.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v1.2.3) | `c7bd7e0ce284862244bd53d1a32cee36753f0c77510c686de9a673881126597a` |
| [`Lawlearn_v1.5.2_android.apk`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Android-v1.5.2) | `41bd602cc9ee8c3f72b1256259c89cf788f5cd7b8957ac1dc566156929797271` |
| [`Lawlearn-Setup-2.0.1.exe`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Windows-v2.0.1) | `489a31e7cc991f29321d8b39d75c56acaa97f670ec1a9a13c37cb7f9843917d8` |
| [`Lawlearn-Setup-1.5.1.exe`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Windows-v1.5.1) | `58ef347b9b3805285bbe222b248dff7c6db5ae36b893805a9de88e0bda9507ac` |
| [`Lawlearn-Lite-Setup-1.5.1.exe`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Windows-v1.5.1-Lite) | `bc4f5d90029a293fedb745b50dd2ee6f2900d256b93e266bce2f03fc34f6823d` |

</details>

<a id="windows"></a>

### Windows 历史存档

> [!WARNING]
> **Windows 端开发停止声明（2026-11-15 15:02 CST）**
>
> 自本声明发布起，Lawlearn 放弃后续 Windows 端开发：Windows 端应用不再进行功能更新、缺陷修复、法条库升级与新安装包发布。现有 Windows 2.0.1、1.5.1 与 Lite 安装包仅作为历史存档保留，不再保证后续系统兼容性与维护。

Windows 版请运行 EXE，Windows 7 SP1 需先安装 UCRT（KB2999226）。

## 反馈与使用说明

请在 [Issues](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/issues) 提供版本号、操作步骤、预期与实际结果。请先移除个人信息、密钥和案卷内容。Windows 版已停止维护。

本仓库提供安装包和用户说明。安装包内含编译后的程序、法条数据与运行资源。请遵守随附的软件许可和第三方许可，未经授权请勿重新打包或移除版权声明后分发。

法条数据来自公开渠道，检索与解读结果仅供学习参考，不构成法律意见。

[返回下载](#下载)
