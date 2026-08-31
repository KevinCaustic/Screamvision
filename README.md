# ScreamVision

> 面向办公与设计人员的 Windows 桌面效率工具 — 全局快捷键触发屏幕选区，通过对接API/本地多模态模型（例如Unlimited-OCR）进行 OCR 文字识别、图像自然语言描述、Stable Diffusion 提示词反推。完全本地运行，保护隐私，无主窗口，托盘常驻。
>
> A Windows desktop efficiency tool for office workers and designers — global hotkeys trigger screen region selection, then model (such as Unlimited-OCR) performs OCR text extraction, natural language image captioning, and Stable Diffusion prompt reverse engineering. 100% local processing for privacy, no main window, runs silently in the system tray.

---

## 📌 目录 / Table of Contents

- [功能特性 / Features](#-功能特性--features)
- [默认快捷键 / Default Hotkeys](#-默认快捷键--default-hotkeys)
- [系统要求 / System Requirements](#-系统要求--system-requirements)
- [快速开始 / Quick Start](#-快速开始--quick-start)
  - [方式一：直接运行发布版 / Option 1: Use the Pre-built Binary](#方式一直接运行发布版--option-1-use-the-pre-built-binary)
  - [方式二：从源码编译 / Option 2: Build from Source](#方式二从源码编译--option-2-build-from-source)
- [配置 llama.cpp 本地服务 / Configure llama.cpp Local Service](#-配置-llamacpp-本地服务--configure-llamacpp-local-service)
- [识别模式说明 / Recognition Modes](#-识别模式说明--recognition-modes)
- [配置与主题 / Settings & Themes](#-配置与主题--settings--themes)
- [项目结构 / Project Structure](#-项目结构--project-structure)
- [技术栈 / Tech Stack](#-技术栈--tech-stack)
- [常见问题 / FAQ](#-常见问题--faq)
- [License](#-license)

---

## ✨ 功能特性 / Features

| 功能 / Feature | 说明 / Description |
|---|---|
| 🖱️ **全局快捷键 / Global Hotkeys** |
| 🎯 **智能屏幕选区 / Smart Region Selection** | 
| 📸 **三种识别模式 / 3 Recognition Modes** |
| 🎬 **录制识别 / Recording Recognition** | 
| 🪟 **结果浮窗 / Result Popup** | 
| 🔄 **模式切换右键菜单 / Right-click Mode Switcher** | 
| 🎨 **主题自定义 / Theme Customization** | 
| 🔒 **纯本地处理 / Local-only Processing** | 
| 🖥️ **多显示器 + DPI 适配 / Multi-monitor + DPI** | 
| ⏳ **加载状态 / Loading States** | 
| 🛡️ **资源释放 / Resource Cleanup** | 
| 🔌 **插件扩展接口 / Plugin Interfaces** | 

---

## ⌨️ 默认快捷键 / Default Hotkeys

| 快捷键 / Hotkey | 模式 / Mode | 识别类型 / Recognition Type |
|---|---|---|
| `Alt + Shift + S`或者尝试默认`Ctrl + Shift + P` | 截图 Screenshot | 📝 **OCR** — 文字提取 |
| `Ctrl + Shift + P` | 截图 Screenshot | 🖼️ **Image Caption** — 自然语言图像描述 |
| `Ctrl + Shift + R` | 录制 Recording | 📝 **OCR** — 文字提取 |
| `Ctrl + Shift + T` | 录制 Recording | 🖼️ **Image Caption** — 自然语言图像描述 |
| **鼠标右键** / `RightMouse` | 录制停止 / Stop Recording | — |

> 💡 停止录制键支持修改为任意键盘按键（如 `F8`）。前往托盘菜单 **设置 → 快捷键** Tab 自定义。  
> 💡 The stop trigger can also be any keyboard key (e.g. `F8`). Go to tray menu **Settings → Hotkeys** tab to customize.

### 结果浮窗快捷键 / Result Popup Shortcuts

| 快捷键 | 功能 |
|---|---|
| `Esc` | 取消识别 / 关闭浮窗 Cancel or Close |
| `Ctrl + C` | 复制结果 Copy result |
| `F2` | 重新生成 Regenerate |
| `Ctrl + Z` / `Ctrl + Y` | 撤销 / 重做文本编辑 Undo / Redo text edits |
| **右键浮窗任意处**（录制中） | 停止录制并识别 Stop recording & recognize |

---

## 💻 系统要求 / System Requirements

| 项目 / Item | 最低要求 / Minimum | 推荐 / Recommended |
|---|---|---|
| **操作系统 / OS** | Windows 10 21H2+ | Windows 11 22H2+ |
| **.NET 运行时** | .NET 10 Desktop Runtime（x64） | 自包含发布版本已内置（无需单独安装）<br> Self-contained publish already bundles it |
| **内存 / RAM** | 16 GB | 32 GB+（模型加载需要 / Required by model loading） |
| **GPU（推荐）** | — | NVIDIA RTX 3060 12GB 或更高 <br>（llama.cpp 支持 CUDA / Vulkan / CPU 后端） |
| **磁盘 / Disk** | 500 MB（程序本体 + 运行时） | + 5~30 GB（模型文件 / GGUF model files） |
| **本地服务** | llama.cpp `llama-server` 运行于 `127.0.0.1:8080` | 同左 / Same as left |

---

## 🚀 快速开始 / Quick Start

### 方式一：直接运行发布版 / Option 1: Use the Pre-built Binary

本仓库 `./publish` 目录已包含 win-x64 自包含单文件发布版本，可直接运行：

The `./publish` directory in this repo already contains a self-contained single-file publish for win-x64 — run it directly:

```powershell
# 1. 配置本地 llama.cpp 服务（见下一章）
#    Start local llama.cpp service (see next section)

# 2. 运行 ScreenVision
cd E:\AI\ScreamVision\publish
.\ScreenVision.exe

# 3. 程序启动后最小化至托盘，无主窗口。
#    按下 Ctrl+Shift+O 即可开始截图 OCR。
#    App starts minimized to the tray with no main window.
#    Press Ctrl+Shift+O to begin screenshot OCR.
```

---

## 🤖 配置 llama.cpp 本地服务 / Configure llama.cpp Local Service

ScreenVision 通过 **OpenAI 兼容的 Chat Completions API** 与 llama.cpp 通信。端点默认：  
ScreenVision talks to llama.cpp via the **OpenAI-compatible Chat Completions API**. Default endpoint:

```
http://127.0.0.1:8080/v1/chat/completions
```


###  在 ScreenVision 中验证 / Verify Inside ScreenVision

托盘右键 → **设置** → **识别服务** Tab：
- **API 地址**：`http://127.0.0.1:8080`
- **模型名称**：`unlimited-ocr`（或自定义名，仅作标识）
- 点击保存，然后按 `Ctrl+Shift+O` 测试截图识别。

Tray right-click → **Settings** → **Recognition Service** tab:
- **API Base URL**: `http://127.0.0.1:8080`
- **Model Name**: `unlimited-ocr` (or any label you prefer; cosmetic only)
- Save, then press `Ctrl+Shift+O` to test screenshot recognition.

---

## 🎯 识别模式说明 / Recognition Modes

| 模式 / Mode | 默认提示词（节选）/ Default Prompt (excerpt) |

> 📝 三种提示词均可在 **设置 → 识别服务** Tab 中完全自定义并持久化保存到 `settings.json`。  
> 📝 All three prompts are fully customizable under **Settings → Recognition Service** and persist to `settings.json`.

### API 请求格式 / API Request Format

ScreenVision 严格按如下结构发送 POST 请求（可用于自定义兼容服务端）：

ScreenVision strictly follows this request body structure (useful when writing custom-compatible servers):

```json
{
  "model": "unlimited-ocr",
  "messages": [
    {
      "role": "user",
      "content": [
        { "type": "text", "text": "<PROMPT>" },
        { "type": "image_url", "image_url": { "url": "data:image/png;base64,<BASE64>" } }
      ]
    }
  ],
  "temperature": 0.2,
  "max_tokens": 2048
}
```

响应解析：`choices[0].message.content`

Response parse target: `choices[0].message.content`

---

## 🎨 配置与主题 / Settings & Themes

### 配置文件位置 / Config File Location

```
%AppData%\ScreenVision\settings.json
```

首次运行自动生成。可在设置窗口中修改并即时生效（或重启生效，取决于具体字段）。

Auto-generated on first run. Edits via the Settings window apply immediately (or after restart, depending on the field).

### 主要配置节 / Key Config Sections

| 节 / Section | 字段示例 / Example Fields |
|---|---|
| `Hotkeys` | `ScreenshotOcr`, `ScreenshotDescribe`, `RecordOcr`, `RecordDescribe`, `StopRecording` |
| `Recognition` | `ApiBaseUrl`, `ModelName`, `Temperature`, `MaxTokens`, `TimeoutSeconds`, `Prompts{OCR, ImageCaption, PromptGenerator}` |
| `Recording` | `FrameIntervalMs` (default 500), `MaxDurationSeconds` (default 30), `CaptureStrategy` (LastFrame / FirstFrame / MiddleFrame / AllFrames) |
| `Theme` | `BackgroundColor`, `ForegroundColor`, `BorderColor`, `BorderThickness`, `CornerRadius`, `ShadowBlur`, `Opacity`, `FontFamily`, `FontSize` |
| `App` | `StartMinimized` (default true), `CheckUpdateOnStart` |

### 主题预设 / Theme Presets

设置窗口 **外观主题** Tab 内置 5 个一键预设按钮：

5 one-click presets in the **Appearance Theme** tab of Settings:

| 预设 / Preset | 说明 / Description |
|---|---|
| 🌞 Default Light | 半透明白底 + 黑色文字，圆角 10px |
| 🌙 Dark | 深色半透明 + 白色文字 |
| ♿ High Contrast | 纯黑底 + 亮绿文字，最大对比度，弱视友好 |
| 💧 Aqua | 水蓝色系 + 青色描边 |
| 🔄 Reset | 恢复 ThemeConfig 默认值 |

---

## 🛠️ 技术栈 / Tech Stack

| 层 / Layer | 技术 / Technology | 版本 / Version |
|---|---|---|
| 语言 / Language | C# | 14 (.NET 10) |
| UI 框架 / UI Framework | WPF (Windows Presentation Foundation) | net10.0-windows |
| 应用模型 / App Model | `WinExe` + `ShutdownMode=OnExplicitShutdown`（托盘常驻无主窗口） | |
| 全局快捷键 / Global Hotkeys | [NHotkey.Wpf](https://github.com/thoemmi/NHotkey) | 4.0.0 |
| 托盘图标 / Tray Icon | [Hardcodet.NotifyIcon.Wpf](https://github.com/hardcodet/wpf-notifyicon) | 1.1.0 |
| 屏幕捕获 / Screen Capture | GDI+ `Graphics.CopyFromScreen` + `user32.dll` P/Invoke (cursor, physical cursor pos) | 原生 built-in |
| JSON 序列化 / JSON Serialization | `System.Text.Json`（.NET 10 内置） | 9.0+ implicit |
| 多模态推理 / Multimodal Inference | [llama.cpp](https://github.com/ggerganov/llama.cpp) `llama-server` OpenAI 兼容 API | Any recent (supports `/v1/chat/completions`) |
| 推荐模型 / Suggested Model | Unlimited-OCR (GGUF + mmproj) | v1+ |
| DPI 感知 / DPI Awareness | **双声明**：csproj `<ApplicationHighDpiMode>PerMonitorV2</ApplicationHighDpiMode>` + `app.manifest` SMI/2005 `dpiAware=true/PM` + SMI/2016 `dpiAwareness=PerMonitorV2, PerMonitor` | Win10+ & Win11 全覆盖 |
| 构建格式 / Build Format | win-x64 self-contained **single-file** (`PublishSingleFile=true` + `IncludeNativeLibrariesForSelfExtract=true`) | |

---

## ❓ 常见问题 / FAQ

### Q1. 启动后完全看不到窗口？ / No window after launching?
A. 正常行为。ScreenVision 设计为托盘常驻。检查右下角系统托盘是否有蓝色 **S** 圆形图标；双击该图标或右键 → **设置** 即可打开设置窗口。  
A. This is by design. ScreenVision runs from the tray. Look for the blue **S** circle icon in the bottom-right system tray; double-click it or right-click → **Settings** to open the settings window.

### Q2. 按下快捷键没反应？ / Hotkeys have no effect?
1. 确认其他程序没有占用（常见：截图工具、聊天软件的 `Ctrl+Shift+O/P/R/T`）。
2. 打开托盘气球提示会在启动时告知是否有快捷键冲突，前往设置自定义即可。
3. 若使用管理员权限运行某些全屏程序，可能需要以管理员身份启动 ScreenVision。

1. Confirm the combo isn't taken by other apps (screenshot tools, chat clients often grab `Ctrl+Shift+O/P/R/T`).
2. The tray balloon on startup reports hotkey registration failures — reassign in Settings.
3. If you run other fullscreen programs as Administrator, try launching ScreenVision as Administrator too.

### Q3. 提示 "⚠ 识别失败：连接失败"？ / "⚠ Recognition Failed: Connection refused"?
A. llama.cpp 服务未启动或端口不对。执行 `netstat -ano | findstr :8080` 查看 `llama-server.exe` 是否在监听 `127.0.0.1:8080`。前往 **设置 → 识别服务** 核对 API 地址。  
A. llama.cpp service isn't running or wrong port. Run `netstat -ano | findstr :8080` to check `llama-server.exe` listening on `127.0.0.1:8080`. Validate in **Settings → Recognition Service**.

### Q4. 录制期间如何停止？ / How to stop recording?
A. 默认鼠标右键点击屏幕任意处即可。若已改为键盘停止键（如 `F8`），直接按下即可。停止后浮窗会显示"数据处理中…"，随后展示最后一帧的识别结果。  
A. Default: right-click anywhere on screen. If you changed Stop to a keyboard key (e.g. `F8`), press it. After stopping, the popup says "Processing…" then shows recognition of the last frame.

### Q5. 浮窗位置可以拖动吗？ / Can I drag the result popup?
A. 可以。按住浮窗顶部 10px 的 DragBar（透明区域，光标会变为 Hand）即可拖动。  
A. Yes. Grab the 10px transparent DragBar at the very top of the popup (cursor turns to Hand) and move.

### Q6. 截图/录制内容会被上传吗？ / Are screenshots / recordings uploaded?
A. **绝不会**。所有 API 请求仅访问 `127.0.0.1`，图像以 `data:image/png;base64,` 内联方式发往本机 llama.cpp。关闭任何程序后屏幕捕获数据立即从内存释放。  
A. **Never.** All API traffic targets `127.0.0.1` only; images are inlined as `data:image/png;base64,` to the local llama.cpp. All screen-capture data is freed from memory immediately when windows close.

### Q7. 如何完全卸载？ / How to fully uninstall?
1. 删除 `ScreenVision.exe` 所在目录。
2. 没有安装注册表项、没有服务、没有驱动。

1. Delete the directory containing `ScreenVision.exe`.
2. No registry entries, no services, no drivers are installed.

---

## 📄 License

本项目代码遵循 [MIT License](LICENSE)。  
第三方 NuGet 包遵循其各自许可证：
- NHotkey.Wpf → Apache-2.0
- Hardcodet.NotifyIcon.Wpf → CPOL / Ms-PL（详见其 NuGet 包内 LICENSE）

This project's source code is under the [MIT License](LICENSE) (default MIT if no separate LICENSE file is present in the repo).
Third-party NuGet packages follow their own licenses:
- NHotkey.Wpf → Apache-2.0
- Hardcodet.NotifyIcon.Wpf → CPOL / Ms-PL (see LICENSE inside each NuGet package for details)

---

## 🎗️ Roadmap / 后续方向

目前未载入视频反推提示词的功能，请各位等待或提出建议
Please suggest
