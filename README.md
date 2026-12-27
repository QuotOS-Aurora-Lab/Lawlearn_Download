<p align="center">
  <img src="docs/assets/icon.png" width="72" alt="">
</p>

<h1 align="center">Lawlearn 5.0.0</h1>

<p align="center">离线查阅中文法律和司法解释，把不同法律的条文按争点整理成研究稿。</p>

<p align="center">
  <a href="https://quotos-aurora-lab.github.io/Lawlearn_Download/"><strong>前往下载页</strong></a>　·　<a href="#android">Android 下载</a>　·　<a href="#ios">iPhone 与 iPad 下载</a>　·　<a href="#install">Mac 安装</a>　·　<a href="#sideload">IPA 侧载教程</a>　·　<a href="#checksums">校验值</a>　·　<a href="#archive">历史存档</a>
</p>

<a id="下载"></a>

## 下载 macOS 版

两版都适用于 **Apple 芯片 Mac，macOS 14 或更高版本**。可并排安装，收藏、笔记和专题分别保存在本机。

| 5.0.0 版本 | 适合的工作 | 下载 |
| --- | --- | --- |
| [Lawlearn 普通版](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v5.0.0) | 离线查法、对照阅读、做笔记、复制引注、整理专题 | [普通版 DMG](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v5.0.0/Lawlearn-5.0.0.dmg) · 78.7 MiB |
| [Lawlearn Praxis 满血版](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-praxis-v5.0.0) | 包含普通版功能，另有本机语音查法、历史条文对照、Eaue 材料追问、本地模型与模拟法庭 | [Praxis DMG](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-praxis-v5.0.0/Lawlearn_Praxis-5.0.0.dmg) · 484.3 MiB |

<a id="android"></a>

## 下载 Android 版

**[下载 Lawlearn Praxis 5.0.0（504）APK · 720.6 MiB](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v5.0.0/Lawlearn_Praxis-5.0.0-Android-arm64.apk?build=504)**　·　[更新说明](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/Android-v5.0.0)　·　[校验值](#checksums)

Android 版已恢复更新。适用于 **Android 8.0 及以上的 ARM64 手机、平板和折叠屏**。安装包内含离线法库和 Eaue 本机模型。启用本机对话需要至少 6 GB 运行内存和约 640 MB 额外存储空间，内存不足仍可离线查法。

本次发布已替换原 5.0.0（502）。打开「设置 → 关于」，显示 **5.0.0（504）** 即为新版。

从 1.5.2 或此前的 5.0.0 升级时，请先备份重要资料，再打开 APK 直接覆盖安装。请勿先卸载或清除应用数据。

<a id="ios"></a>

## 下载 iPhone 与 iPad 体验版

**[下载 Lawlearn Praxis 5.0.0 通用 IPA（652.4 MiB）](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/iOS-praxis-v5.0.0-preview.1/Lawlearn-Praxis-5.0.0-iOS.ipa)**　·　[侧载教程](#sideload)　·　[体验版说明](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/iOS-praxis-v5.0.0-preview.1)

适用于 **iOS 17 或 iPadOS 17 及以上**。iPhone 和 iPad 共用同一个未签名安装包。在 Safari 里下载只会保存文件，还需要用电脑和自己的 Apple 账户签名安装。

已内置离线法库和 Eaue 端侧模型。本机生成需要至少 6 GB 运行内存，建议 8 GB。低于 6 GB 仍可离线查法，也可自行配置 API。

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

## 试试 5.0

- **直达原文**　按 ⌘K 输入「民法典509」，回车读第五百零九条。按 ⇧⌘C 复制引注，或按 ⌥⌘N 打开独立对照窗口。
- **整理研究稿**　按 ⇧⌘B 打开专题工作台。把条文归到同一争点下，标出支持、反对或背景，补上批注，导出 Word 或 Markdown。
- **用语音查法**　使用 Praxis 时按 ⌥⌘E，说「打开宪法第三十三条，然后下一条」。第一次可以先试用示例，无需麦克风。

<a id="install"></a>

## Mac 安装与升级

1. 在苹果菜单的「关于本机」中确认芯片和系统版本。升级前请退出旧版，备份重要资料。Praxis 沿用旧版 Alpha 的资料目录。
2. 打开 DMG，把 `Lawlearn.app` 或 `Lawlearn Praxis.app` 拖入「应用程序」，然后推出磁盘映像。
3. 从「应用程序」打开，按 F1 查看使用指南。查法和整理专题可离线完成，云端功能需自行配置模型服务。请勿向第三方服务提交涉密材料。

两版均采用临时签名，未经 Apple 公证。若 macOS 提示无法验证开发者，请先确认来源并核对校验值。

<a id="sideload"></a>

## IPA 侧载教程

1. **准备电脑。** 在 Mac 或 Windows 电脑上[下载通用 IPA](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/iOS-praxis-v5.0.0-preview.1/Lawlearn-Praxis-5.0.0-iOS.ipa)，[核对校验值](#checksums)，无需解压。安装 [Sideloadly](https://sideloadly.io/)。Windows 用户还需按官网提示安装 iTunes 和 iCloud。
2. **连接设备。** 用数据线连接 iPhone 或 iPad，解锁设备。确认是自己的电脑后，按提示轻点「信任」。
3. **签名安装。** 在 Sideloadly 里选中设备，拖入 IPA，输入自己的 Apple 账户，点击「Start」并按提示完成验证。
4. **打开 Praxis。** 若提示开发者不受信任，请在「设置 → 通用 → VPN 与设备管理」中核对并信任自己的账户。若系统要求开启[开发者模式](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)，请前往「设置 → 隐私与安全」，阅读提示后重启并确认。

**如何续签？** 免费个人团队的[签名有效期为 7 天](https://developer.apple.com/help/account/basics/about-your-developer-account/)。到期前用同一账户在 Sideloadly 中刷新签名。建议先备份重要资料，续签时请保留已安装的应用。

体验版尚未完成第三方账户的真机侧载验证。请勿向他人提供密码或验证码。

<a id="checksums"></a>

## SHA-256 校验

在 Mac「终端」输入 `shasum -a 256`，加一个空格，拖入 DMG、APK 或 IPA 后回车。Windows 可运行 `certutil -hashfile "文件路径" SHA256`。请在签名前核对 IPA，若校验值不一致，请勿安装。

| 文件 | SHA-256 |
| --- | --- |
| [`Lawlearn-5.0.0.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v5.0.0/Lawlearn-5.0.0.dmg) | `0c38025eebd3b4805a71cd3ba2b0c5918f9a729cc3d4f9a58c943e6f1aaef8ac` |
| [`Lawlearn_Praxis-5.0.0.dmg`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-praxis-v5.0.0/Lawlearn_Praxis-5.0.0.dmg) | `5e06bee64dd3c6a0ac541047437b0fd94168ac7c99273401102be5e7a33a3e40` |
| [`Lawlearn_Praxis-5.0.0-Android-arm64.apk`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v5.0.0/Lawlearn_Praxis-5.0.0-Android-arm64.apk?build=504) | `8d48d2f097e3c95acbcb6c019b8252d8bb1ff80c4a711715bd96555c61bc1475` |
| [`Lawlearn-Praxis-5.0.0-iOS.ipa`](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/iOS-praxis-v5.0.0-preview.1/Lawlearn-Praxis-5.0.0-iOS.ipa) | `3ac38bb764c6eb80dab2f49de66e3489847ca561bf0f029ce4e5ffe0334335fb` |

<details>
<summary>历史安装包校验值</summary>

| 文件 | SHA-256 |
| --- | --- |
| `Lawlearn-4.6.2.dmg` | `f2fd4685b1809c57d0f27b172511024f65e797d461c8e8fdd9a9a6853ec56303` |
| `Lawlearn-Alpha-4.6.2.dmg` | `68d570a8870ca39db00afa505445edd022ff0a4026b1d904b88e9da30c9fea06` |
| `Lawlearn-4.6.0.dmg` | `885bfeb9c94b5c4616cfb493549897390c9d0356521e36a85837cac850f003de` |
| `Lawlearn-Alpha-4.6.0.dmg` | `36b007300decaa6bef167a06dc4531ff0fc299068614a520fcc25779178ceb7b` |
| `Lawlearn-4.5.6.dmg` | `5cb263e8a93de16bd54257e2015254d36f67de43b7fea8f90037e8df7bb80315` |
| `Lawlearn-Alpha-4.5.6.dmg` | `55eb07837bd4e942592b3ec3a090a0f72f3e08262459da211585b37d4172983d` |
| `Lawlearn-4.5.5.dmg` | `9d17d571f11ef89c3379124e7225dee25d0cd2b91ed8609b9c0d2cd1b612e3b2` |
| `Lawlearn-Alpha-4.5.5.dmg` | `6707b94a686ec70ed53c3f55a6d1e016d30c88d9ecfa21dbe91e661fd23b8323` |
| `Lawlearn-4.5.4.dmg` | `06950f6c02283c5d298e1c03f04e71b7769c2e70e7db257a753ececb46da8fb1` |
| `Lawlearn-Alpha-4.5.4.dmg` | `60692afb533c23b9b3310774dfafaa57b8392ceba1a6d87233704476e8967917` |
| `Lawlearn-4.5.3.dmg` | `82bf2d2a753169e438f031a88f8913673efbaf13263ddc677ebe1d788a63b6e9` |
| `Lawlearn-Alpha-4.5.3.dmg` | `24e21dc7963f0a1385d481f6b4b079389526e5d45c3299bfb38afc2aba53f063` |
| `Lawlearn-4.5.1.dmg` | `18d154bf0f99753496fcd71c40703b820aee9123a765c491edbb4f72d87a5b82` |
| `Lawlearn-4.4.0.dmg` | `eb17c15ad759d92b61af023ac180ada07b836c9c3beeb93ae9de926cc0802a97` |
| `Lawlearn-Alpha-4.5.0.dmg` | `9954465fd9280ba0ee2eec71fd8cb9312aeffeb9fdbbbdd2c8d9c08523d63cfb` |
| `Lawlearn-4.1.0.dmg` | `85d2f6a32a1f49e2b4f9bfcbea1cfe0d2f3531f8c0f8c49b994ead787593d0da` |
| `Lawlearn-4.0.2.dmg` | `0469b57867280637d82668331edf56dd9428c57e23332ec1cd41bedd47fe990d` |
| `Lawlearn-4.0.1.dmg` | `0febe56546638497720fb06d440eb626acfab98bbb326f3ec1dfd5e8fd0acebd` |
| `Lawlearn-3.14.0.dmg` | `74d9311f1d8895d0a62ab12cfcebf2668631cad6d87f234cb2fc1e0f3c651238` |
| `Lawlearn-3.13.1.dmg` | `de33a0562d7acce9100706a9feb45aacaa928fa37326b7e643c078eab145fe99` |
| `Lawlearn-3.13.0.dmg` | `f69800952895258c6e6c5863829405bf8ced8dc3d68f7b8987e7f613094cd43c` |
| `Lawlearn-3.12.1.dmg` | `eaa9ffdaa013fda069f8c602ac0f9ea92ac390bfca79d3cbd48a0d4d2901ac73` |
| `Lawlearn-3.12.0.dmg` | `c6401a7defdeef4fc5ea6b4218648a66a7f9345978c47e24619747f80ce4ae90` |
| `Lawlearn-3.11.0.dmg` | `87cbd8f0fa1eb609b8b68b153c5705647f6dc781893a4c49872d40deced201f5` |
| `Lawlearn-3.10.1.dmg` | `d82e5d2ee1824244743ca4e3d4c80cc54a2b1cef7a48d6116e64563440e2fb2d` |
| `Lawlearn-3.10.0.dmg` | `0e49ff57b36f0e3a264546a54f6c5127d360cecd68f7304b4bc1e4157b4cdd21` |
| `Lawlearn-3.9.0.dmg` | `1d7e6db3dcc52dc788910ccf130a71de8c319b93809f51c43d935b9136711066` |
| `Lawlearn-Setup-2.0.1.exe` | `489a31e7cc991f29321d8b39d75c56acaa97f670ec1a9a13c37cb7f9843917d8` |
| `Lawlearn-Setup-2.0.0.exe` | `b1ad8264758299b4d6c29f6b747ae4aa12bdd2772e178868134f9e63db7131b9` |
| `Lawlearn-Setup-1.5.1.exe` | `58ef347b9b3805285bbe222b248dff7c6db5ae36b893805a9de88e0bda9507ac` |
| `Lawlearn-Lite-Setup-1.5.1.exe` | `bc4f5d90029a293fedb745b50dd2ee6f2900d256b93e266bce2f03fc34f6823d` |
| `Lawlearn-Setup-1.2.6.exe` | `45fe683fd088ac9edd3ba1ed9f8b86d4fc0b8a1ff463265b73f3775124061dbc` |
| `Lawlearn-Lite-Setup-1.2.6.exe` | `b04001b6ff022024df35ad9843e22d438e37cce7c37543f864340859f1c35a3c` |
| `Lawlearn_v1.5.2_android.apk` | `41bd602cc9ee8c3f72b1256259c89cf788f5cd7b8957ac1dc566156929797271` |
| `Lawlearn_v1.5.1_android.apk` | `b0892ba9e98a3df1b1680b8a7893e67d645dfca477423d3dfc25f5b21a678016` |
| `Lawlearn_v1.5.0_android.apk` | `3190caecc21826c40a060caedde092f81c57f0c2c939571559560ec77b0a8788` |
| `Lawlearn_v1.3.2_android.apk` | `e2a7993c2ac6c0cf43f8f6f6fd4fc9de9b1b4685228339453243ef7397cc11d0` |

</details>

<a id="archive"></a>

## 历史存档

[macOS 4.6.2 普通版](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-v4.6.2) · [macOS 4.6.2 Alpha](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/tag/macOS-alpha-v4.6.2) · [全部发布版本](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases)

### Android 历史版本

[下载当前 Android 版](#android)

| 版本 | 下载 | 说明 |
| :--- | :--- | :--- |
| 1.5.2 | [Lawlearn_v1.5.2_android.apk](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v1.5.2/Lawlearn_v1.5.2_android.apk) · 35 MB | Android 8.0 及以上，ARM64 |

### Windows 历史存档

> [!WARNING]
> **Windows 端开发停止声明（2026-11-15 15:02 CST）**
>
> 自本声明发布起，Lawlearn 放弃后续 Windows 端开发：Windows 端应用不再进行功能更新、缺陷修复、法条库升级与新安装包发布。现有 Windows 2.0.1、1.5.1 与 Lite 安装包仅作为历史存档保留，不再保证后续系统兼容性与维护。

| 版本 | 下载 | 说明 |
| :--- | :--- | :--- |
| 2.0.1 完整版 | [Lawlearn-Setup-2.0.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v2.0.1/Lawlearn-Setup-2.0.1.exe) · 92 MB | Windows 10 1809（build 17763）及以上，64 位 |
| 1.5.1 完整版 | [Lawlearn-Setup-1.5.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1/Lawlearn-Setup-1.5.1.exe) · 206 MB | Windows 7 SP1 及以上（64 位） |
| Lite 1.5.1 | [Lawlearn-Lite-Setup-1.5.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1-Lite/Lawlearn-Lite-Setup-1.5.1.exe) · 136 MB | 同上 |

Windows 版请运行 EXE，Windows 7 SP1 需先安装 UCRT（KB2999226）。

## 反馈与使用说明

请在 [Issues](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/issues) 提供版本号、操作步骤、预期与实际结果。请先移除个人信息、密钥和案卷内容。Windows 版已停止维护。

本仓库提供安装包和用户说明。安装包内含编译后的程序、法条数据与运行资源。请遵守随附的软件许可和第三方许可，未经授权请勿重新打包或移除版权声明后分发。

法条数据来自公开渠道，检索与解读结果仅供学习参考，不构成法律意见。

[返回下载](#下载)
