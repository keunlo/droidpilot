# DroidPilot · 安卓驾驶舱

<img src="assets/icon.png" width="96" align="right" alt="DroidPilot" />

**一个程序，接管你的安卓设备。** USB 插上就能用，Wi-Fi 也能连；屏幕镜像、鼠标键盘远程控制、应用与文件管理、终端与日志、性能监控、系统工具，全在一个窗口里。

Windows 是一个 75 MB 的单文件 `DroidPilot.exe`，macOS 是一个 48 MB 的 `DroidPilot.app`（Apple Silicon）。**不用装 Python、不用装 Android SDK、不用配 adb 环境变量**——adb 1.0.41 与 scrcpy 5.1 都已经打包在里面了。

当前版本：**v1.0.0**（首个对外正式版）

![概览](docs/screenshots/01-dashboard.png)

> 界面按 macOS 的视觉语言做：浅灰底、纯白卡片、16px 圆角、系统蓝，无边框自绘窗口 + 红黄绿窗口灯，浅色/深色双主题。

深色模式（跟随系统，或在设置里强制）：

![深色镜像页](docs/screenshots/11-dark-mirror.png)

---

## 一、它到底能干什么

### 1. 连接：USB、Wi-Fi、老设备、多设备

- USB 插入自动发现，状态分清 `device` / `unauthorized` / `offline`，不会只甩一句"连不上"
- 一键把 USB 设备切成无线（`adb tcpip`），自动探测设备 IP，拔线继续用
- Android 11+ 的"无线调试"支持配对码配对；也支持 mDNS 自动发现
- **局域网 TCP 直扫**：不依赖 mDNS，把本网段 5555 端口并发探一遍（/24 网段约 1 秒），电视盒子、车机、开发板、老手机都能扫出来，扫到一键 `adb connect`
- **设备簿 · 自动上线**：记住连过的设备（名称 / IP / 端口 / MAC），掉线自动重连；IP 被路由器换了，按 MAC 在同网段找回
- adb 服务诊断与自愈：5037 被 wslrelay、群控软件抢占时，能点名是谁占的，并自动换端口重新拉起 server
- 多设备下拉切换，互不干扰

![连接](docs/screenshots/02-connect.png)

### 2. 镜像控制：看得到，也点得动

不装 scrcpy 也能用：内置兼容模式自己取帧、自己注入触摸。

- 单击、**双击**、**长按 650ms**、**拖动跟手**（`input motionevent` 逐帧注入，Android 10+ 真跟手；老系统自动退回一次性滑动）、滚轮上下滑
- **全屏镜像**：F11 或 Ctrl+F，进全屏自动收起左侧边栏和右侧设置栏，画面吃满
- 物理键盘映射：回车 / 退格 / Esc / 方向键直接发给手机，另有文本框批量输入
- 快捷键条：返回 / 主页 / 多任务 / 电源 / 音量 / 亮度 / 媒体键 / 旋转 / 息屏唤醒 / 截图 / 录制 30 秒
- **高清镜像（内置 scrcpy 5.1）**：H.264 硬解 30~60fps、**双指缩放与多点触控**、**声音转发**（Android 11+）、剪贴板同步、全屏启动、保持常亮

![镜像控制](docs/screenshots/03-mirror.png)

### 3. 应用与文件

- 应用：用户/系统筛选、搜索、安装（含 split 多包）、卸载、强制停止、清数据、启动、禁用/启用、**把手机里已装的 APK 导出到电脑**
- 文件：目录浏览、上传、下载、新建文件夹、重命名、删除，文件夹优先排序，路径可手输

![应用管理](docs/screenshots/04-apps.png)

![文件管理](docs/screenshots/05-files.png)

### 4. 调试：终端、日志、性能

- 终端：命令历史（↑/↓）、工作目录跟随、常用命令一键插入
- 日志：logcat 流式、按级别与关键字过滤、8 色着色、崩溃缓冲单独看、一键导出
- 性能：CPU / 内存双折线 + 环形占比、电量与温度、网络流量、进程 Top12，2 秒刷新，纯 `/proc` + `dumpsys`，**不需要 root**

![终端](docs/screenshots/06-shell.png)

![日志](docs/screenshots/07-logcat.png)

![性能](docs/screenshots/08-perf.png)

### 5. 系统工具

- 分辨率 / DPI 读取、修改、一键恢复默认；0/90/180/270 旋转与自动旋转
- 端口转发增删查（`adb forward`）
- 8 个系统设置页直达（设置、开发者选项、应用列表、电池、Wi-Fi、语言输入法、显示、存储）
- 重启到系统 / Recovery / Bootloader / Fastbootd / 关机
- 环境自检：adb 版本、路径、服务端口、scrcpy 是否可用

![工具箱](docs/screenshots/09-tools.png)

### 6. 设置

- 工具链路径（adb / scrcpy）手动指定，找不到会告诉你找过哪些位置
- 导出目录、下载目录、adb 自定义端口、深浅主题、自动连接开关
- 关于页写明版本、依赖来源与各自许可

![设置](docs/screenshots/10-settings.png)

---

## 二、下载与运行

| 平台 | 文件 | 大小 | 说明 |
|---|---|---|---|
| Windows 10/11 x64 | `DroidPilot.exe` | 75.5 MB | 双击即用，免安装、免依赖 |
| macOS 11+（Apple Silicon / M 系列） | `DroidPilot-macOS-arm64-v1.0.0.zip` | 48 MB | 解压得 `DroidPilot.app`，拖进“应用程序”即用 |

到 [Releases](../../releases) 里下载对应版本。

**校验值**（下载后可比对，确认没被篡改）

| 文件 | SHA256 |
|---|---|
| `DroidPilot.exe` | `665AA7AB2AF39E23AA73CFEF1189281C70F14AF14DBA9945E0100882F924FEAB` |
| `DroidPilot-macOS-arm64-v1.0.0.zip` | `1F1C1F1D738739D4D0F8530810AF8D0465CA97C6E2B5B128D547E85F9D81DD92` |

**Windows**
1. 下载 `DroidPilot.exe`，放到任意目录（不要放 C 盘根目录，避免权限问题）
2. 双击，等 3~5 秒自解压启动
3. 手机开 USB 调试，插线，手机上点"允许"

**macOS（Apple Silicon）**
1. 解压 `DroidPilot-macOS-arm64-v1.0.0.zip`，得到 `DroidPilot.app`，拖进“应用程序”
2. 首次打开：在 Finder 里**右键 → 打开 → 再点“打开”**（一次即可，之后双击正常）
3. 如果提示“已损坏，无法打开”（因为没买 Apple 开发者证书，只做了本地 ad-hoc 签名）：

   ```bash
   xattr -dr com.apple.quarantine /Applications/DroidPilot.app
   open /Applications/DroidPilot.app
   ```

4. 首次连手机会弹系统授权（允许程序访问设备），点允许；手机端记得勾“始终允许使用这台计算机进行调试”

> macOS 版目前只提供 **arm64（Apple Silicon / M1~M4）**。Intel Mac 未打包。

**手机侧准备**
1. 设置 → 关于手机 → 连点"版本号"7 次，打开开发者选项
2. 开发者选项里开"USB 调试"；Android 11+ 还可开"无线调试"
3. USB 连接后在手机上勾选"始终允许使用这台计算机进行调试"
4. 想脱离数据线：先 USB 连上 → 连接页点"自动获取 IP" → "切换为无线调试"

**只想看界面**：Windows 用 `DroidPilot.exe --demo`，macOS 用 `/Applications/DroidPilot.app/Contents/MacOS/DroidPilot --demo`，进演示模式，不需要任何设备。

---

### macOS 版实拍（DroidPilot.app，Apple Silicon）

同一套界面在 macOS 上跑，红黄绿窗口灯、PingFang 中文字形、深浅主题都按系统规范走。以下截图全部取自 **v1.0.0 正式打包的 `.app`**（不是源码直跑）。

概览页：设备信息、电量存储、快捷操作一屏看完

![mac 概览](docs/screenshots-mac/01-dashboard-mac.png)

连接页：USB 与 Wi-Fi 设备同列，状态、型号、类型一眼分清（这张是 Mac 上插着真机的实拍）

![mac 连接（真机）](docs/screenshots-mac/12-real-device-mac.png)

镜像控制：内置 scrcpy 5.1 直接可用，无需 `brew install scrcpy`

![mac 镜像](docs/screenshots-mac/03-mirror-mac.png)

应用管理、文件管理

![mac 应用](docs/screenshots-mac/04-apps-mac.png)

![mac 文件](docs/screenshots-mac/05-files-mac.png)

终端、日志、性能

![mac 终端](docs/screenshots-mac/06-shell-mac.png)

![mac 日志](docs/screenshots-mac/07-logcat-mac.png)

![mac 性能](docs/screenshots-mac/08-perf-mac.png)

工具箱、设置（含内嵌 adb / scrcpy 路径与版本）

![mac 工具箱](docs/screenshots-mac/09-tools-mac.png)

![mac 设置](docs/screenshots-mac/10-settings-mac.png)

深色模式

![mac 深色](docs/screenshots-mac/11-dark-mirror-mac.png)

**macOS 侧实测记录（v1.0.0 打包产物，Apple Silicon / macOS 27.2）**

| 项目 | 结果 |
|---|---|
| 十页界面自检 | 10 页 / 104 个按钮全点一遍，**0 处文字截断、0 个运行时异常** |
| 内置 adb | 37.0.3（`adb 1.0.41`），打包在 `.app` 内，解包即用 |
| 内置 scrcpy | 5.1 aarch64，镜像页显示“程序内置副本 · 可用” |
| 真机 e2e（USB） | MI 9 / Android 15 / 1080×2340：取帧 15 KB / 294 ms（约 3.3 fps）、tap / drag / HOME 注入全部 OK |
| 拖动跟手 | `input motionevent` 可用（Android 10+ 逐帧注入） |
| 镜像交互 | 单击 / 双击 / 长按 650 ms / 拖动 / 滚轮 / F11 全屏 |
| 退出 | 关闭窗口退出码 0，无残留进程 |

> 说明：镜像里如果是全黑画面，先确认手机自己亮着屏——`adb exec-out screencap` 拿到黑屏时，程序只会忠实显示黑屏，不会伪造画面。

---

## 三、设备自动上线，和"IP 变了怎么办"

连接页底部是**设备簿 · 自动上线**：

1. 连上设备后点"记住当前设备"，程序把它写进 `~/.droidpilot/devices.json`（名称 / IP / 端口 / MAC）
2. 后台守护线程每 8 秒巡检：设备掉线自动 `adb connect`，回来即上线（实测断开后 1.3 秒拉回）
3. 设备被路由器换了 IP：先查系统 ARP 表按 MAC 找；查不到就把本网段打一遍刷新 ARP，再按 MAC 反查新 IP，改完自动连——不用你手填新地址
4. 也能手动点"按 MAC 找回""立即巡检"

**限制（界面上同样写着）**：MAC 追踪靠 ARP，**只在同一广播域/同一网段有效**，跨路由器拿不到；设备开了随机 MAC 或深度休眠时可能取不到 MAC，那就退回按 IP 重连。关掉"自动连接"开关后，守护只记录不动手。

---

## 四、局域网扫不到设备？

`adb mdns services` 只能看见"开着无线调试的 Android 11+"。老手机、电视盒子、车机、开发板用 `adb tcpip 5555` 开出来的端口不会广播，所以额外加了一条通道：

**连接页 → 局域网扫描**：直接并发探测本网段 TCP 端口（默认 `/24` × `5555`，约 1 秒），扫到开放端口就 `adb connect`，成功即进设备列表。不经过 mDNS，也不依赖组播。

扫不到时按顺序排查：设备是否在同一网段 → 设备是否真开了 5555 → 电脑防火墙是否放行 → 路由器是否开了 AP 隔离。

---

## 五、老实说：优点与缺点

**它值的地方**

- 一个文件搞定，交接给同事不用教他配环境
- 老设备友好：Android 7~9 的盒子、电视、车机也能连、能扫、能控（自动降级）
- 没有云、没有账号、没有遥测，设备簿就一个本地 JSON
- 兼容模式与 scrcpy 双通道，谁可用走谁

**它不完美的地方（先说清楚）**

- **兼容模式受限于截图速度**：1080p 走 Wi-Fi 时单帧 1~2 秒、约 0.5~1.3 fps，只适合看状态和偶尔点一下；要顺滑请用右侧"高清镜像"（scrcpy 硬解）
- **拖动跟手要 Android 10+**：`input motionevent` 是 Android 10 才有的，更老的系统只能"松手后一次性滑动"，这是系统限制，不是开关问题
- **声音转发要 Android 11+**，且部分 ROM 关闭了音频捕获；低于 11 只有画面
- **多点触控只在高清镜像（scrcpy）里有**，兼容模式是单点
- **没有 root 能力**：不做提权、不做分区操作、不绕锁屏
- **不做批量群控**：一台一台来，没有多机同步操作
- **没有 iOS 支持**，也不打算有
- 首次启动有 3~5 秒自解压时间（单文件打包的代价）
- 签名是自签的，Windows SmartScreen / macOS Gatekeeper 会提示"未知开发者"，属于正常现象

---

## 六、责任边界（请一定读）

这个工具只做一件事：**把你对自有设备的操作，从命令行搬到窗口里**。它的能力边界，就是 adb 的边界。

**你可以用它做**：调试自己拥有或明确获得授权的设备；给家人朋友的手机排查问题（对方在场同意）；公司内部测试机的批量维护；教学演示。

**请不要用它做**：

- 操作**不属于你、也没有得到授权**的设备。未经授权访问他人设备，在《中华人民共和国刑法》第 285 条（非法侵入计算机信息系统、非法获取计算机信息系统数据）及各地司法实践中都可能构成犯罪，不是"技术无罪"能兜住的
- 绕过锁屏、破解应用、去除 DRM、伪造设备信息以骗取平台权益
- 监控他人行踪、窃取聊天记录、相册、账号密码
- 在未经许可的设备上安装、卸载、清数据

**风险自担**：本程序直接调用 adb 与 scrcpy，你输入的每一条命令、每一次"清数据/卸载/重启到 Bootloader/改分辨率"都会**立即真实执行**。改 DPI、改分辨率可能导致设备黑屏或无法操作（可用"恢复默认"救回，但极端情况需进 Recovery）；重启到 Bootloader 后部分设备会清空数据。**因使用本程序造成的设备损坏、数据丢失、业务中断、法律纠纷，作者不承担任何责任。** 重要设备请先备份。

**无担保**：软件按"现状"提供，不承诺适用于任何特定用途，不承诺无缺陷。

**第三方组件**：内置 `adb`（Android SDK Platform-Tools，Apache-2.0）与 `scrcpy`（Apache-2.0），二者是独立程序，本项目只调用不分叉其源码，相应许可文本随包附带。若你二次分发本程序，请一并保留这些许可文件。

---

## 七、隐私

- 不联网上报任何数据，没有统计 SDK，没有账号体系
- 唯一落盘的个人数据是 `~/.droidpilot/devices.json`（你主动"记住"的设备名称、IP、MAC），删掉文件即彻底清除
- 截图/录屏/导出的 APK 只存在你指定的本地目录
- 程序会读系统 ARP 表（`arp -a`）用于按 MAC 找回设备，仅在本机使用

---

## 八、许可（重要：这不是开源软件）

**本程序是免费分发的闭源软件。** 公开发布的是加壳编译后的可执行文件，**不提供源代码**。

你可以：免费下载、在自己或授权设备上无限使用、原样转发安装包给朋友（附上本说明）。

你不可以：反编译、反汇编、脱壳、修改后二次分发；将本程序或其修改版用于商业销售、租赁、捆绑进自己的产品；移除版权与免责声明。

"免费"不等于"开源"，也不等于"放弃权利"。违反上述条款，作者保留追究的权利。

---

## 九、常见问题

**Q：连上了但列表是空的？**
A：多半是没在手机上点"允许"，或 adb 服务被别的软件占了。点连接页右侧"诊断服务"，它会告诉你是谁占着 5037。

**Q：电视/盒子扫不到？**
A：先确认它真的在 5555 上监听（`adb connect IP:5555` 手动试一次），再确认电脑和它同一网段、路由器没开 AP 隔离。

**Q：镜像一卡一卡？**
A：用的是兼容模式（截图流）。切右侧"高清镜像"，走 scrcpy 硬解，会顺得多。

**Q：提示"未知开发者/已损坏"？**
A：程序没买商业代码签名证书。Windows 点"更多信息 → 仍要运行"；macOS 右键 → 打开，或执行 `xattr -dr com.apple.quarantine`。

**Q：会不会偷偷上传我的设备信息？**
A：不会。程序没有任何联网上报代码，可以断网使用（同一局域网内连设备除外）。

**Q：为什么版本号从 1.0.0 开始，之前没见过？**
A：内部迭代过多个版本，对外统一从 v1.0.0 起算。历史版本不对外发布。

---

## 十、版本

| 版本 | 日期 | 内容 |
|---|---|---|
| v1.0.0 | 2026-12-18 | 首个对外正式版：10 个功能页、USB/Wi-Fi 双通道、设备簿自动上线与 MAC 找回、局域网直扫、镜像双击/长按/拖动/全屏、内置 scrcpy 高清镜像与声音转发；同时提供 Windows x64 单文件与 macOS arm64 应用包 |

详细变更见 [CHANGELOG.md](CHANGELOG.md)。

---

## 十一、反馈

发现问题请开 [Issue](../../issues)，附上：系统版本、设备型号与 Android 版本、复现步骤、截图。涉及具体设备的兼容问题，写清"USB 还是 Wi-Fi""是不是盒子/电视/车机"，能省很多来回。

---

*DroidPilot 与 Google、Android 无任何关联。Android 是 Google LLC 的商标。*
