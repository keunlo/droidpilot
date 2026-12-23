## DroidPilot v1.2.0 · 看得见的兼容性，开得出去的 API

这一版解决三件老大难：**功能太多找不到**、**点了没反应却不知道是系统不支持**、**想让别的程序/AI 接管设备却没有门**。

### 1. 左侧重排：5 组 12 页

设备（概览 / 连接 / 镜像控制 / 性能）· 应用与文件（应用管理 / 文件管理）· 操作与系统（工具箱 / 高级）· 调试（终端 / 日志）· 接入（开放 API / 设置）。

`⌘K` / `Ctrl+K` 唤起搜索，输入「投屏」「冻结」「截图」直接跳页并高亮。

### 2. 能力矩阵：不支持的按钮直接置灰

连上设备先读 `ro.build.version.sdk`，36 项功能逐条比对版本与依赖（adb / scrcpy / 多用户 / root）：

- 能用：正常显示
- 不能用：按钮变灰虚线、点不动，悬停说明原因，例如
  - `需要 Android 11（API 30）及以上，当前是 Android 9（API 28）`
  - `需要 scrcpy 2.0+，当前没检测到 scrcpy`

**功能点不了，先看它为什么灰。**

### 3. 开放 API + 专用 Skill

「接入 → 开放 API」打开开关即得 `http://127.0.0.1:8765` 与 token：仅本机回环、Bearer 鉴权、23 个端点、统一 `{"ok":…,"data":…}`。仓库内 `skill/droidpilot/` 是开箱即用的零依赖客户端，其他 AI 工具接入后可直接查设备、装应用、截屏、点按、读日志、投屏、做高级操作。

### 4. 真机实测：两台设备各 84/84

| 设备 | 系统 | 连接 | 结果 |
| --- | --- | --- | --- |
| Android 模拟器 | Android 14 / API 34 / arm64 | 本机 | **84/84** |
| NVIDIA SHIELD 电视 | Android 9 / API 28 / 1920×1080 | 局域网 Wi-Fi ADB | **84/84** |

覆盖设备信息、截图/raw 帧缓冲/录屏、应用装卸启停清数据、权限授予、多用户、设备管理员、TCP/IP 无线切换、Fastboot、scrcpy 录制、全部 API 端点与鉴权。

测试中真实修掉：`input motionevent` 在 API 28 不存在（自动退回 swipe 并提示）、`svc power stayon` 在电视上被 kill（退出码 137，兜底 `stay_on_while_plugged_in`）、电视不支持多用户时英文报错直抛（改为中文说明）、能力矩阵首枪因 adb server 未就绪全灰、应用名退化成包名末段。

### 5. 下载

- **Windows x64**：`DroidPilot-Windows-x64-v1.2.0.exe`（⚠️ 打包机本次离线，exe 稍后追加到本页；已加壳产物与脚本就绪）。Windows 用户可先用 v1.1.0 的 exe
- **macOS Apple Silicon**：`DroidPilot-macOS-arm64-v1.2.0.zip`，解压拖进"应用程序"；首次被拦：右键 → 打开，或 `xattr -dr com.apple.quarantine /Applications/DroidPilot.app`

内置 adb 37.0.3 + scrcpy 5.1，不用装 Python / SDK / 配环境变量。

### 6. 限制与责任（务必读）

- 兼容模式投屏在弱设备/慢网络上帧率很低（电视实测 0.2~5 fps），要流畅请用「高清镜像」（scrcpy H.264）
- 声音转发、UHID、摄像头投射需 Android 11+；`motionevent` 需 Android 8+，更老的设备拖动退化为一次性滑动
- 免 root 能力有边界：冻结/停用、AppOps、权限授予取决于系统；不做改系统分区、删预装这类 root 操作
- Fastboot / Recovery 操作有变砖风险；无线 ADB 是明文通道，别在公共 Wi-Fi 开 `adb tcpip`
- 程序直接执行高权限命令，**误操作可能丢数据、系统异常、无法开机**；请自行备份并确认目标设备，作者不承担任何损失责任；操作他人设备请先取得授权

**本仓库只发布编译好的程序，不含源码；程序做了代码保护。**
