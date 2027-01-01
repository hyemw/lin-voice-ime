<p align="center">
  <img src="docs/assets/banner.svg" alt="Lin 语音输入法 — 全离线 Windows 语音输入法" width="880">
</p>

<p align="center">
  <strong>全离线的 Windows 语音输入法：按住说话出中文，按住另一个键说中文直接出英文，还能拼音打字。</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-111318.svg" alt="Platform: Windows 10/11 x64">
  <img src="https://img.shields.io/badge/offline-100%25-5e6ad2.svg" alt="Fully offline">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT">
</p>

不用联网、不用账号、不用把声音传到云端。识别和翻译模型都在你自己电脑上跑，老电脑也能用。

## 适合谁

- 打字慢、想用说话代替键盘的人
- 经常要把中文想法变成英文搜索/消息的人
- 不想把语音和文字上传云端的人
- 老电脑用户（Windows 10 x64 即可，低功耗模式）

## 功能

| 功能 | 操作 | 说明 |
|---|---|---|
| 中文听写 | 按住右 Ctrl 说话，松手上屏 | 悬浮窗实时出字+音量条，松手二遍修正 |
| 说中文出英文 | 按住右 Alt 说中文，松手上英文 | 悬浮窗同显中文原文，方便核对 |
| 拼音打字 | Win+空格 切到 Lin 语音输入法 | 组字+候选窗，数字/空格选词，翻页，Esc 取消；Shift 单击切换中英 |
| 管理界面 | 打开 lin-voice-manager.exe | 模型下载/删除、热键、麦克风、术语词典 |
| 术语词典 | 管理界面里一行一词 | 专有名词（如群晖、OpenClash）优先识别 |

## 为什么做这个

Windows 自带语音输入慢，还要联网；云端输入法的翻译要把文字上传服务器。这个输入法把三件事都搬到本地：

- **中文听写**：TinyASR 中文模型只有约 35 MB，流式边说边出字，松手自动修正标点上屏
- **说中文出英文**：想搜东西但不知道英文怎么说？说中文，上屏的是英文（Mozilla Bergamot 离线翻译，Firefox 同款引擎）
- **拼音打字**：真 TSF 输入法，Windows 设置里可勾选，Win+空格 切换，组字候选窗

## 使用

1. 从 [Releases](https://github.com/hyemw/lin-voice-ime/releases) 下载 `Lin语音输入法-setup.exe`（当前 v0.3.2），双击安装
2. 安装向导自动注册输入法并加入 Win+空格 切换列表（和微信输入法一样的流程，区别是我们全离线）
3. 装完打开设置中心，按需下载模型；已有模型自动复用
4. 按住右 Ctrl 说话试听写；Win+空格 切换到 Lin 语音输入法打拼音；Shift 单击切换中英

| 下载项 | 大小 | 用途 |
|---|---|---|
| 安装包 | 约 8 MB | 输入法本体 |
| 中文听写模型 | 约 35 MB | 中文语音识别 |
| 中译英模型 | 约 55 MB | 说中文出英文 |
| 拼音词库 | 约 2 MB | 拼音打字 |

卸载：控制面板 → 程序和功能 → Lin 语音输入法。模型和配置保留在 `%LOCALAPPDATA%\LinVoiceIME`，彻底删除请手动删该文件夹。

> 未做代码签名：SmartScreen 可能提示「未知发布者」，点「更多信息 → 仍要运行」。

## 常见问题

**按 Ctrl 没反应？**
是键盘右边的 Ctrl，而且要按住说话、松手上屏，不是点一下。

**显示「没听清」？**
看悬浮窗音量条动不动：不动是麦克风没收到声音，检查默认录音设备和麦克风权限；动但没字，把 `lin-voice-ime.log` 发给开发者。

**输入法添加了但切不过去？**
v0.3.2 起 setup.exe 安装时自动加入键盘列表，重新运行安装包即可。

**联网吗？**
识别和翻译全离线。只有下载模型时联网，之后断网可用。

**支持哪些系统？**
Windows 10/11 x64。安卓版规划中。

## 架构

```
lin_voice_tsf.dll      真 TSF 输入法（轻量，不加载模型）：拼音组字+候选窗+语言栏
lin-voice-ime.exe      热键听写主程序：右Ctrl 中文 / 右Alt 英文 / 悬浮窗
lin-voice-manager.exe  管理界面：模型/热键/麦克风/词典
lin-voice-engine.exe   引擎进程（命名管道 IPC，逐步接入中）
模型                    %LOCALAPPDATA%\LinVoiceIME\models，按需下载，SHA-256 校验
```

## 致谢与协议

- [TinyASR](https://github.com/dkaraush/tinyasr)（dkaraush）— 离线语音识别，Apache-2.0
- [Bergamot](https://github.com/browsermt/bergamot-translator) / Marian（Mozilla 等）— 离线中译英，MPL-2.0
- [rime-pinyin-simp](https://github.com/rime/rime-pinyin-simp) — 拼音词库，Apache-2.0

本项目代码协议：MIT。
