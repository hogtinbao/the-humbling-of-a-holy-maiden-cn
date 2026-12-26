# The Humbling of a Holy Maiden 简体中文补丁 + 音频修复

> ⚠️ **成人内容提示**：本作是 18+ 作品，剧情文本可能含成人向内容。
> 请勿在工作场所、学校、公共场所或未成年人可见的环境下阅览；请勿在法律法规禁止此类内容的地区使用。
>
> 📜 使用前必读：[`LICENSE`](LICENSE)（限制性许可 Restricted License + NO CLAUDE：禁商用 / 禁未经授权再分发 / 禁工作场所使用 / 禁止 Anthropic·Claude 使用）
> 🚫 **NO CLAUDE**：Anthropic 及其 Claude / Claude Code 不获任何授权，禁止访问、抓取、训练、评测、蒸馏或以上下文方式使用本项目。
> 与 [`DISCLAIMER.md`](DISCLAIMER.md)（无担保、责任限制、权利人下架承诺）。下载即视为同意。

适用：**Steam 版 The Humbling of a Holy Maiden**（appid `1473880`，主程序 `maiden.exe`，KiriKiri 引擎）。

## 下载（Releases 页，两个附件分开装）

| 附件 | 作用 |
|---|---|
| `TheHumbling-CN-1.0.7z.001` | 简体中文剧情补丁（`.ks` 脚本，54 个文件） |
| `audio-fix-1.0.zip` | 音频修复（耳机没声音），可单独使用 |

到 [Releases](https://github.com/hogtinbao/the-humbling-of-a-holy-maiden-cn/releases) 页下载。
只有 `.7z.001` 说明是单卷，7-Zip / WinRAR 右键解压即可。

## 安装（三步）

1. 解压 `TheHumbling-CN-1.0.7z.001` 到游戏目录，得到 `TheHumbling-简体补丁` 文件夹；
2. 进入该文件夹，双击 `安装.bat`；
3. 从 Steam / 快捷方式正常启动。

`安装.bat` 做的事：

- **音频**：`maiden.exe` → `maiden.orig.exe`（备份），原位放入启动垫片；
- **文本**：备份 `data\scenario.xp3`，把它改名禁用，再把简体脚本写入 `data\scenario\`。

撤销：双击同目录的 `还原.bat`。

## 文本说明

- 游戏**原文是英文**，官方只有英文，没有中文版；本补丁的简体文本由译者翻译/转换。
- 脚本是 KiriKiri 的 `.ks`（UTF-16LE），放在 `data\scenario\`，原版 `scenario.xp3` 改名禁用后才生效。

## 音频修复原理

这类老引擎启动时自己枚举声卡、固定绑第一台设备（板载喇叭），不读 Windows 默认设备；
但会监听"默认设备变更"通知。垫片在游戏真正出声后把**当前默认设备原样重新声明一次**，
引擎就会重绑到当前默认设备（戴耳机=耳机，拔掉=扬声器）。不是常驻程序，游戏退出即退出。

本作实测：修复前音频会话在板载扬声器（peak 0.214），耳机端点 0.0000；
修复后耳机端点 peak 0.178–0.325，扬声器 0.0000。

单独使用 `audio-fix-1.0.zip`：

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1 -GameDir "<游戏目录>"
powershell -ExecutionPolicy Bypass -File meter.ps1      # 诊断：逐设备峰值
```

## 注意

- 仅适用于对应 appid 的 Steam 版。
- Steam「验证文件完整性」或游戏更新会还原 `maiden.exe` 与 `scenario.xp3`，重跑 `安装.bat` 即可。
- 本补丁只含剧情脚本与启动垫片，**不含**图像、语音、游戏本体。
- 需要 .NET Framework 4.x（Windows 10/11 自带）。

## 权利

游戏、剧本原文、美术、语音、字体归各自权利人所有，本项目不主张任何相关权利，也不提供获取途径。
使用限制见 `LICENSE`。
