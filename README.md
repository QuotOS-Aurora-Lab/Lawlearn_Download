**[前往 Lawlearn 下载页](https://quotos-aurora-lab.github.io/Lawlearn_Download/)**

![Lawlearn 限时活动：圣诞节主题](https://raw.githubusercontent.com/QuotOS-Aurora-Lab/Lawlearn_Art/931839d033c91a512c64616275888375054e0c1c/Assets/Brand/lawlearn-christmas-2026.png)

<div align="center">

<img src="assets/icon.png" width="64" alt="法法典 Lawlearn 图标" />

# 法法典 Lawlearn

离线查阅中文法律条文与司法解释，整理收藏和笔记。macOS 版还提供智能解释与案情分析。

<sub>Apple 芯片 Mac · macOS 14+ &nbsp;·&nbsp; Android 8.0+（最终版） &nbsp;·&nbsp; Windows 历史存档</sub>

[仓库内的安装包](#下载)　·　[安装](#install)　·　[历史存档](#archive)　·　[校验值](#checksums)

</div>

> [!TIP]
> **macOS 4.6.2 已发布**
>
> 检索可以按法律效力筛选，跨法结果显示出处和命中上下文。阅读页支持键盘导航和独立对照窗口，窄栏下的搜索选项会自动换行。

<a name="下载"></a>

## 🎁 下载

### macOS 版

| 平台 | 版本 | 技术栈 | 系统要求 | 安装包 |
| :--- | :--- | :--- | :--- | :--- |
| macOS | **4.6.2** | Swift · SwiftUI | Apple 芯片 · macOS 14 及以上 | [Lawlearn-4.6.2.dmg](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v4.6.2/Lawlearn-4.6.2.dmg) · 76 MB |
| macOS Alpha | **4.6.2 Alpha** | Swift · SwiftUI | Apple 芯片 · macOS 14 及以上 | [Lawlearn-Alpha-4.6.2.dmg](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-alpha-v4.6.2/Lawlearn-Alpha-4.6.2.dmg) · 114 MB |

### 版本怎么选

- **macOS** 支持离线检索、司法解释关联、法律术语手册、收藏和笔记。联网配置第三方 API 后可使用智能解释和 Casus® 案情分析。
- **macOS Alpha** 在上述功能之外提供本地模型、法条关联链、历史条文对照、法律制度沙盒和模拟法庭案卷库。两版可以并排安装，各自保存用户数据。
- **Android / Windows** 已停止更新，安装包见[历史存档](#archive)。

![法法典 Lawlearn 主界面](assets/screenshot-main.png)

[查看全部发布版本](../../releases) · [旧版 macOS 安装包 1.2.3](../../releases/tag/macOS-v1.2.3) · [旧版 macOS 安装包 2.6.0](../../releases/tag/macOS-v2.6.0)

<a name="install"></a>

## 安装

### macOS

1. 确认使用 Apple 芯片 Mac，系统为 macOS 14 或更新版本。
2. 打开下载的 DMG，将 `Lawlearn.app` 或 `Lawlearn Alpha.app` 拖入「应用程序」。
3. 首次打开如提示无法验证开发者，可先用下方的 SHA-256 核对下载文件，再到「系统设置 → 隐私与安全性」选择「仍要打开」。

### Android

1. 下载 `.apk` 后点击安装，需要在系统设置里允许「安装未知来源应用」。
2. 使用相同签名的 APK 覆盖升级可保留本地记录。卸载应用会清除本机收藏、笔记和浏览记录。

### Windows

打开 EXE 按向导安装。Windows 7 SP1 需先安装 UCRT（KB2999226）。

<a name="archive"></a>

## ❄️ 历史存档

### Android 最终版

> [!WARNING]
> **Android 端停止更新声明（2026-12-05 CST）**
>
> 自本声明发布起，Lawlearn 放弃后续 Android 端开发：Android 端应用不再进行功能更新、缺陷修复、法条库升级与新安装包发布。**1.5.2 是最后一个正式版本**，安装包与校验值保留在本仓库的 `Android-v1.5.2` 发布页，源码仓库 `Lawlearn_Android` 已归档为只读。后续的法条更新、功能迭代与问题修复只在 macOS 端提供，Android 端不再保证与后续法条库格式的兼容性。

| 版本 | 下载 | 说明 |
| :--- | :--- | :--- |
| 1.5.2 最终版 | [Lawlearn_v1.5.2_android.apk](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v1.5.2/Lawlearn_v1.5.2_android.apk) · 35 MB | Android 8.0 及以上，ARM64 |

### Windows 历史存档

> [!WARNING]
> **Windows 端开发停止声明（2026-11-15 15:02 CST）**
>
> 自本声明发布起，Lawlearn 放弃后续 Windows 端开发：Windows 端应用不再进行功能更新、缺陷修复、法条库升级与新安装包发布。现有 Windows 2.0.1、1.5.1 与 Lite 安装包仅作为历史存档保留，不再保证后续系统兼容性与维护；后续版本更新以 macOS 端为准（Android 端已于 2026-12-05 停止更新，见上一节）。

| 版本 | 下载 | 说明 |
| :--- | :--- | :--- |
| 2.0.1 完整版 | [Lawlearn-Setup-2.0.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v2.0.1/Lawlearn-Setup-2.0.1.exe) · 92 MB | Windows 10 1809（build 17763）及以上，64 位 |
| 1.5.1 完整版 | [Lawlearn-Setup-1.5.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1/Lawlearn-Setup-1.5.1.exe) · 206 MB | Windows 7 SP1 及以上（64 位） |
| Lite 1.5.1 | [Lawlearn-Lite-Setup-1.5.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1-Lite/Lawlearn-Lite-Setup-1.5.1.exe) · 136 MB | 同上 |

## 🔔 发布与帮助

<a name="checksums"></a>

### 校验值

下载后可以对比 SHA-256，确认文件没有损坏或被动过。macOS 上执行 `shasum -a 256 文件名`，Windows 上执行 `certutil -hashfile 文件名 SHA256`。

<details>
<summary>展开查看全部 SHA-256</summary>

| 文件 | SHA-256 |
| :--- | :--- |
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

### 版本说明

每个版本的改动记录写在对应 Release 的说明里，点进 [Releases](../../releases) 即可查看。

macOS 普通版与 Alpha **4.6.0** 搜索优先显示标题完整命中的条文，三栏阅读常用操作集中到顶部工具栏。Alpha 新增历史版本时间轴和制度推演预设案例。[普通版发布说明](../../releases/tag/macOS-v4.6.0) · [Alpha 发布说明](../../releases/tag/macOS-alpha-v4.6.0)

Android 1.5.2 与 Windows 2.0.1 已停止更新，历史说明保留在 [Releases](../../releases)。

### 关于源代码

本仓库提供安装包和用户说明。macOS 与 Android 应用源码由项目维护者在各自仓库维护；Android 源码仓库自 1.5.2 后不再更新。

安装包包含编译后的程序、法条数据与运行资源。可以自由使用本软件，但不允许反编译、二次打包或剥离版权声明后分发。

### 问题反馈

在 [Issues](../../issues) 里提交，附上版本号、操作步骤、预期与实际结果；Windows 与 Android 存档版本不再接收反馈。

### 数据说明

法条数据来自公开渠道整理，检索与解读结果仅供学习参考，不构成法律意见。涉及真实案件的，请咨询执业律师。

---

<div align="center">

[返回下载](#下载)

</div>
