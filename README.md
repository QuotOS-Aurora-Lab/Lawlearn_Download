**[前往 Lawlearn 下载页](https://quotos-aurora-lab.github.io/Lawlearn_Download/)**

![Lawlearn 限时活动：圣诞节主题](https://raw.githubusercontent.com/QuotOS-Aurora-Lab/Lawlearn_Art/931839d033c91a512c64616275888375054e0c1c/Assets/Brand/lawlearn-christmas-2026.png)

<div align="center">

<img src="assets/icon.png" width="64" alt="法法典 Lawlearn 图标" />

# 法法典 Lawlearn

离线查阅中文法律条文与司法解释，整理收藏和笔记。macOS 版还提供智能解释与案情分析。

<sub>Apple 芯片 Mac · macOS 14+ &nbsp;·&nbsp; Android 8.0+（最终版） &nbsp;·&nbsp; Windows 历史存档</sub>

[仓库内的安装包](#下载)　·　[使用指南](#guide)　·　[历史存档](#archive)　·　[校验值](#checksums)

</div>

> [!TIP]
> **🎄 圣诞节主题**
>
> macOS 普通版与 Alpha **4.5.5** 均可在「设置 → 外观 → 主题」选择「圣诞节」，随时切回「默认」。

<a name="下载"></a>

## 🎁 下载

### macOS 版

| 平台 | 版本 | 技术栈 | 系统要求 | 安装包 |
| :--- | :--- | :--- | :--- | :--- |
| macOS | **4.5.5** | Swift · SwiftUI | Apple 芯片 · macOS 14 及以上 | [Lawlearn-4.5.5.dmg](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-v4.5.5/Lawlearn-4.5.5.dmg) · 34 MB |
| macOS Alpha | **4.5.5 Alpha** | Swift · SwiftUI | Apple 芯片 · macOS 14 及以上 | [Lawlearn-Alpha-4.5.5.dmg](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/macOS-alpha-v4.5.5/Lawlearn-Alpha-4.5.5.dmg) · 73 MB |

### 已停更版本

| 平台 | 版本 | 技术栈 | 系统要求 | 安装包 |
| :--- | :--- | :--- | :--- | :--- |
| Android | **1.5.2** 最终版 | Kotlin · Jetpack Compose | Android 8.0 及以上 · ARM64 | [Lawlearn_v1.5.2_android.apk](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Android-v1.5.2/Lawlearn_v1.5.2_android.apk) · 35 MB |
| Windows | **2.0.1** 历史存档 | C# · WinUI 3 | Windows 10 1809（build 17763）及以上，64 位 | [Lawlearn-Setup-2.0.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v2.0.1/Lawlearn-Setup-2.0.1.exe) · 92 MB |
| Windows | **1.5.1** 完整版 | Python · PySide2 | Windows 7 SP1 及以上（64 位）<br>Windows 7 需 UCRT（KB2999226） | [Lawlearn-Setup-1.5.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1/Lawlearn-Setup-1.5.1.exe) · 206 MB |
| Windows | **1.5.1 Lite** | Python · PySide2 | Windows 7 SP1 及以上（64 位）<br>Windows 7 需 UCRT（KB2999226） | [Lawlearn-Lite-Setup-1.5.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1-Lite/Lawlearn-Lite-Setup-1.5.1.exe) · 136 MB |

### 版本怎么选

- **macOS** 支持离线检索、司法解释关联、法律术语手册、收藏和笔记。联网配置第三方 API 后可使用智能解释和 Casus® 案情分析。
- **macOS Alpha** 在上述功能之外提供本地模型、法条关联链、历史条文对照、法律制度沙盒和模拟法庭案卷库。两版可以并排安装，各自保存用户数据。
- **Android** 支持离线查法条和司法解释，提供收藏分组、标签笔记、条文浏览记录和检索历史。应用内的 AI Ultimate 入口可体验升级流程演示。1.5.2 为最终版本，此后不再更新。

![法法典 Lawlearn 主界面](assets/screenshot-main.png)

[查看全部发布版本](../../releases) · [旧版 macOS 安装包 1.2.3](../../releases/tag/macOS-v1.2.3) · [旧版 macOS 安装包 2.6.0](../../releases/tag/macOS-v2.6.0)

<a name="guide"></a>

## ✨ 使用指南

### macOS · Aether 对话伙伴

在 macOS 的「设置 → 智能」中选择角色，按 ⌥⌘A 打开 Aether 对话小窗。内置对话支持离线检索本机法条。

| <img src="assets/char-cecil.png" width="80"><br>**谢辞希** | <img src="assets/char-aetheria.png" width="80"><br>**伊诗雅** | <img src="assets/char-nox.png" width="80"><br>**罗亘斯** | <img src="assets/char-scheien.png" width="80"><br>**夏依恩** |
| :---: | :---: | :---: | :---: |
| 冷静可靠的赛博管家，理性、克制、护短，习惯称你一声「阁下」。 | 傲娇却靠谱的女仆，嘴上不饶人，关键时刻把你护得好好的。 | 住在电脑里的粉紫色小幽灵，软软糯糯、慢半拍，却一句话点到关键。 | 獬豸化形的大小姐，傲娇毒舌、讲究格式，遇上不公第一个替你出头。 |

角色设定、插画和漫画见 [Lawlearn Art](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Art)。

### 安装说明

#### macOS

1. 确认使用 Apple 芯片 Mac，系统为 macOS 14 或更新版本。
2. 打开下载的 DMG，将 `Lawlearn.app` 或 `Lawlearn Alpha.app` 拖入「应用程序」。
3. 首次打开如提示无法验证开发者，可先用下方的 SHA-256 核对下载文件，再到「系统设置 → 隐私与安全性」选择「仍要打开」。

#### Android

1. 下载 `.apk` 后点击安装，需要在系统设置里允许「安装未知来源应用」。
2. 使用相同签名的 APK 覆盖升级可保留本地记录。卸载应用会清除本机收藏、笔记和浏览记录。

### 使用说明（macOS 版）

⌘ 是 Command 键，⇧ 是 Shift，⌥ 是 Option。

#### 收录了什么

内置 47 部法律及相关法规文本、92 份司法解释，共 10,153 条条文。数据按核心法、附加法、国际法和司法解释分卷保存，可离线查阅。

#### 界面怎么用

打开软件，你会看到三块区域：

- **左边**：所有法律的列表，按类别分组（宪法、民法、刑法……）；列表最上方是《法律术语速查手册》。顶部搜索框可以直接输入法律名字，也认拼音，比如 `mfd` 找到《民法典》、`xzxkf` 找到《行政许可法》。
- **中间**：点一部法律，这里列出它的全部条文；搜索时这里显示搜索结果。
- **右边**：条文正文。有的条文下面会自动列出相关的司法解释，并标注是「补充细化」「解释适用」还是「例外排除」。

#### 怎么找条文

左栏用来找法律，中栏用来查该法的条文或在指定范围内检索。

| 输入位置 | 示例 | 结果 |
| :--- | :--- | :--- |
| 左栏 | `民法典`、`mfd`、`xingzhengxuke` | 按法名、拼音首字母或全拼查法律 |
| 中栏 | `586`、`第五百八十六条` | 按条号查条文 |
| 中栏 | `第一百三十三条之一`、`133之一` | 精确定位附加条号 |
| 中栏 | `第三人`、`定金`、`帮信罪` | 按关键词检索，可用设置里的口语映射 |

在中栏可切换「当前单法」和「指定范围」。通过「设置 → 检索范围」选择跨法检索的法律。

#### 法律术语速查手册

左栏最上方的《法律术语速查手册》收录 3,099 条术语，覆盖法条概念与学理术语。点开条目后，右栏以中文名词为条标，给出完整中文释义、英文与日文译名，并保留复制、查看法条等工具键。术语库支持条号、中文数字、模糊与多词检索，输入 `542`、`第五百四十二条` 或直接输入词名都能定位。

#### 常用快捷键

| 按键 | 做什么 |
| :--- | :--- |
| ⌘S | 收藏当前条文 |
| ⌘N | 给当前条文写笔记 |
| ⌘R | 随机看一条 |
| ⌘E | 将当前检索结果导出为 Markdown |
| ⌘, | 打开设置 |
| ↑ ↓ 或 ⌘← ⌘→ | 上一条 / 下一条 |
| ⇧⌘S | 打开收藏夹 |
| ⇧⌘N | 打开笔记本 |
| ⇧⌘L | 查看最近浏览 |
| ⌘J | 智能解释（选中文字或整条） |
| ⇧⌘K | 案情分析 |
| ⌥⌘A | 打开对话小窗 |
| Esc / 回车 | 关闭解释窗口 |

#### 智能解释

在条文中选中文字后按 ⌘J，可解释选中片段。直接按 ⌘J 可解释当前条文。

- 回答的详细程度分五档，在设置里调，从「只解释字面」到「讲清楚构成要件和边界情况」。
- 回答边生成边显示，随时可以点「停止」；关掉小窗也会立刻中断。
- 完成后可以直接「复制」「导出」成文本，或者接着「追问」。
- 同一条条文、同一个模型、同一档位，24 小时内再问会直接复用上次结果，不重复消耗。
- **普通版**在「设置 → 智能」填写第三方 API Key，应用会尝试识别服务商。
- **Alpha** 在「设置 → 智能 → 云端 API」选择服务商并填写密钥。也可以在「本地大模型」下载模型，再用本机执行智能解释。

#### Casus® 案情分析

配置云端 API 后按 ⇧⌘K，把案情描述或题目粘贴进去。Casus® 会按输入类型组织分析：

- **选择题**：按「答案 / 解析 / 考点 / 易错点」作答，法考风格。
- **带倾向的提问**（比如「这样是不是就算正当防卫了？」）：按「结论 / 依据 / 理由 / 前提与风险」作答，会保留反例。
- **案情陈述**：按办案的完整思路分析——事实梳理、争议焦点、责任评估、赔偿核算、下一步建议。

分析保持中立：结论会带条件和适用范围，不会说「一定能赢」。

#### 对话小窗

按 ⌥⌘A 打开一个独立的小聊天窗，两种用法：

- **内置对话**：软件自带一个对话页面，有几个角色可选。**没联网、没填密钥时也能用**——它会直接翻本地法条库，把相关条文列给你。
- **网页版 AI**：也可以让这个小窗打开 DeepSeek、ChatGPT 等网页（选一个即可），登录状态会保留，下次打开不用重新登录。

#### 收藏、笔记、最近浏览

- **收藏**（⌘S）：可以分组管理，最多 5 个组。
- **笔记**（⌘N）：记在某条条文上，可以打标签。双击笔记进入阅读模式，点「编辑」才能改。
- **最近浏览**（⇧⌘L）：自动记录你看过的条文，点一下就能跳回去。

#### 设置里能调什么

按 ⌘, 打开设置：三栏字号各自独立调，外观跟系统深浅色、左栏分组顺序可拖动、检索范围勾选、口语简称映射可自己增删、AI 密钥与本地模型配置、阅读行距与段距（带预览）。

#### Alpha 的阅读工具与模拟法庭

- **关联链和历史版本**可从法条右栏打开，查看关联条文或对照已收录的历史文本。
- **法律制度沙盒**可从「窗口」菜单打开，调整制度参数并保存实验方案。
- **模拟法庭**可从「窗口 → 模拟法庭」打开。案情、材料、发言和草稿在本机自动保存。TXT、Markdown 和 CSV 可离线导入，PDF 和 DOCX 通过支持文档识别的云端服务导入。
- **案卷管理和备份**在「模拟法庭 → 案卷 → 全部案卷」。案卷库支持按名称查找、排序和分文件夹整理。「备份」菜单可导出所选或全部案卷，再从备份恢复。庭审窗口还可导出 Markdown 供阅读和分享。

#### 你的数据在哪

- 普通版数据在 `~/Library/Application Support/Lawlearn/`，Alpha 数据在 `~/Library/Application Support/Lawlearn Alpha/`。
- 收藏、笔记、浏览记录和 Alpha 案卷保存在本机。调用云端智能功能时，所分析的内容会发送给已配置的服务商。
- 移除应用程序后，这些数据仍保存在对应的应用支持目录中。

#### 数据更新与已知问题

- 搜索主要按字匹配，「合理价格」搜不到「价格合理」这种换了语序的词。遇到搜不到的情况，换个词试试，或者在设置里自己加一条口语映射。
- 当前版本的法条更新需要下载新版本安装包，软件不会自动更新条文；Windows 存档包不再提供新版安装包，Android 也停在 1.5.2。
- 版本相关的已知问题见发布说明。[普通版 4.5.5](../../releases/tag/macOS-v4.5.5) · [Alpha 4.5.5](../../releases/tag/macOS-alpha-v4.5.5)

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

1.5.2 更新四卷离线法条库、重做条文阅读界面，首页搜索可实时显示法律与条文，支持条号、关键词和常见简称。签名证书与 1.5.1 一致，从旧版覆盖升级可以保留本机收藏、笔记与浏览记录。

继续使用 1.5.1 或更早版本也可以，只是法条库停在对应版本；升级到 1.5.2 之后，这个版本就是终点，后续法条更新不再下发到 Android。

### Windows 历史存档

> [!WARNING]
> **Windows 端开发停止声明（2026-11-15 15:02 CST）**
>
> 自本声明发布起，Lawlearn 放弃后续 Windows 端开发：Windows 端应用不再进行功能更新、缺陷修复、法条库升级与新安装包发布。现有 Windows 2.0.1、1.5.1、Lite 与 4.0.0 Beta 测试包仅作为历史存档保留，不再保证后续系统兼容性与维护；后续版本更新以 macOS 端为准（Android 端已于 2026-12-05 停止更新，见上一节）。

| 版本 | 下载 | 说明 |
| :--- | :--- | :--- |
| 2.0.1 完整版 | [Lawlearn-Setup-2.0.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v2.0.1/Lawlearn-Setup-2.0.1.exe) · 92 MB | Windows 10 1809（build 17763）及以上，64 位 |
| 1.5.1 完整版 | [Lawlearn-Setup-1.5.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1/Lawlearn-Setup-1.5.1.exe) · 206 MB | Windows 7 SP1 及以上（64 位） |
| Lite 1.5.1 | [Lawlearn-Lite-Setup-1.5.1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v1.5.1-Lite/Lawlearn-Lite-Setup-1.5.1.exe) · 136 MB | 同上 |

2.0.1 使用 WinUI 3。Windows 7 SP1 和 Windows 8.1 用户可选择 1.5.1 完整版或 Lite 版。打开对应的 EXE，按向导安装。完整版数据位于 `%APPDATA%\lawlearn`，Lite 版使用 `%APPDATA%\lawlearn\db-lite`。

历史发布页还保留了 [Windows 1.2.6](../../releases/tag/Windows-v1.2.6) 与 [Windows 1.2.5](../../releases/tag/Windows-v1.2.5)。

<details>
<summary>查看 Windows 2.0.1 实机画面</summary>

下面是已存档的 Windows 2.0 系列（WinUI 3，版本 2.0.1）在 Windows 11 上真实运行的截图：搜索「正当防卫」，中栏给出检索结果，右栏显示《民法典》第一百八十一条正文与关联司法解释，左栏是按大组折叠的法律库。

![Lawlearn 2.0 Windows 实机画面](assets/screenshot-windows-2.0.png)

</details>

<details>
<summary>Windows 4.0.0 Beta 测试存档</summary>

> 这是已取消的预览版，功能与界面未完成，可能不稳定。Windows 端停更后，该测试路线不再提供后续构建。

Windows 端 4.0.0 原计划更换技术栈（PySide6 + Python 3.13），现有三个测试包仅作历史存档：

| 类型 | 说明 | 安装包 |
| :--- | :--- | :--- |
| Beta1 安装版 | 较早的测试构建 | [Lawlearn-Setup-4.0.0-Beta1.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v4.0.0-Beta1/Lawlearn-Setup-4.0.0-Beta1.exe) · 42 MB |
| Beta2 安装版 | 稍晚的测试构建 | [Lawlearn-Setup-4.0.0-Beta2.exe](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v4.0.0-Beta2/Lawlearn-Setup-4.0.0-Beta2.exe) · 98 MB |
| 免安装版 | 解压后直接运行，不写系统、不产生卸载项 | [Lawlearn-Portable-4.0.0-Beta.zip](https://github.com/QuotOS-Aurora-Lab/Lawlearn_Download/releases/download/Windows-v4.0.0-Beta-Portable/Lawlearn-Portable-4.0.0-Beta.zip) · 53 MB |

- 免安装版解压后运行 `Lawlearn/Lawlearn.exe`，可以把整个文件夹放在 U 盘里带走。
- Beta 版与 2.0.1（或 1.5.1）可以同时安装，但请装在不同的目录下，避免数据文件互相覆盖。
- **4.0.0 Beta 不提供源代码。** 本节之外为已发布的正式版本存档。
- Beta1 与 Beta2 并非同一份构建；这些测试包不再接收问题修复或后续更新。

</details>

### 版本演进

<p align="center">
  <img src="assets/version-evolution.png" alt="Lawlearn 版本演进：PySide6 → SwiftUI 4.0；Windows PySide2 → WinUI 3，Lite 版保留轻量路线" width="1000">
</p>

macOS 端从 PySide6 原型起步，依次走过 SwiftUI 2.0、3.0，之后迭代到 SwiftUI 4.0；Windows 端历史上从 PySide2 分支走向 WinUI 3 标准版，Lite 版保留轻量路线，该路线自 2026-11-15 起停止更新；Android 端使用 Kotlin 和 Jetpack Compose，停在 1.5.2，自 2026-12-05 起停止更新。
## 🔔 发布与帮助

<a name="checksums"></a>

### 校验值

下载后可以对比 SHA-256，确认文件没有损坏或被动过。macOS 上执行 `shasum -a 256 文件名`，Windows 上执行 `certutil -hashfile 文件名 SHA256`。

<details>
<summary>展开查看全部 SHA-256</summary>

| 文件 | SHA-256 |
| :--- | :--- |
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
| `Lawlearn-Setup-4.0.0-Beta1.exe` | `97b4690b4c86d50550d7a83d79e024a75bb3bfb912a590d1291a23586047d299` |
| `Lawlearn-Setup-4.0.0-Beta2.exe` | `d62188e7f3ac111917cf2c69b61076bf33b921d3013cc374b76ee401623573e0` |
| `Lawlearn-Portable-4.0.0-Beta.zip` | `9f574fd4701f7050bf53ba257314eb84f0ede5566bdeb0ddccf6ee39dec9cce5` |

</details>

### 版本说明

每个版本的改动记录写在对应 Release 的说明里，点进 [Releases](../../releases) 即可查看。

macOS 普通版与 Alpha **4.5.5** 修复了部分已知问题，并提升本地数据读取与智能匹配速度、改进 iPad 端阅读与设置体验。[普通版发布说明](../../releases/tag/macOS-v4.5.5) · [Alpha 发布说明](../../releases/tag/macOS-alpha-v4.5.5)

Android **1.5.2** 为最终版本，更新四卷离线法条库，重做条文阅读界面。首页搜索可实时显示法律与条文，支持条号、关键词和常见简称。签名证书与 1.5.1 一致，可直接覆盖升级。此后 Android 端不再更新。[Android 发布说明](../../releases/tag/Android-v1.5.2)

Windows **2.0.1** 为最终存档版本，调整了首页设置入口，补齐字号快捷键，并修复模型下载页按钮裁切。[2.0.1 发布说明](../../releases/tag/Windows-v2.0.1) · [2.0.0 发布说明](../../releases/tag/Windows-v2.0.0)

### 关于源代码

本仓库提供安装包和用户说明。macOS 与 Android 应用源码由项目维护者在各自仓库维护；Android 源码仓库自 1.5.2 后不再更新。

安装包包含编译后的程序、法条数据与运行资源。可以自由使用本软件，但不允许反编译、二次打包或剥离版权声明后分发。

### 问题反馈

在 [Issues](../../issues) 里提交。以下反馈仅针对当前 macOS 版本；Windows 存档包与 Android 1.5.2 不再接收功能请求、缺陷修复或兼容性适配。

请说明：

- 使用的平台与版本号（在「关于」里可以看到）
- 具体的操作步骤
- 期望的结果与实际的结果
- 如有截图或错误提示，一并附上

### 数据说明

法条数据来自公开渠道整理，检索与解读结果仅供学习参考，不构成法律意见。涉及真实案件的，请咨询执业律师。

---

<p align="center">
  <img src="assets/christmas-footer.png" width="520" alt="覆雪的法典与金色天平，两侧是松枝和冬青" />
</p>

<div align="center">

[返回下载](#下载)

</div>
