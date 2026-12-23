# DroidPilot · 安卓驾驶舱

<img src="assets/icon.png" width="96" align="right" alt="DroidPilot" />

**一个程序，接管你所有的安卓设备。** USB 插上就能用，Wi-Fi 也能连；屏幕镜像、键鼠远程控制、实体遥控器面板、应用与文件管理、终端与日志、性能监控、系统工具、开放 API，全在一个窗口里。

Windows 是一个单文件 `DroidPilot.exe`，macOS 是一个 `DroidPilot.app`（Apple Silicon）。**不用装 Python、不用装 Android SDK、不用配 adb 环境变量**——adb 37.0.3 与 scrcpy 5.1 都已经打包在里面了。

当前版本：**v1.4.0**

- **浏览器版 / Docker**：装进一台机器或一个容器，局域网里任何能开网页的设备——手机、平板、另一台电脑——打开浏览器就能看画面、点屏幕、装应用、敲命令，多设备不用装客户端
- 5 组 12 页的重新分类 + 全功能搜索（⌘K / Ctrl+K）
- **36 项能力矩阵**：连上设备先探系统版本，做不到的功能按钮直接置灰并写明原因（"需要 Android 11 及以上，当前是 Android 9"），不再让你点了报错才知道
- **开放 API + 专用 Skill**：本机 HTTP 接口 + 一个零依赖客户端，其他 AI / 脚本可以直接操作设备
- 真机全量实测：Android 14 模拟器 **84/84**，局域网 NVIDIA SHIELD 电视（Android 9）**84/84**

![概览](docs/screenshots/01-dashboard.png)

> 界面按 macOS 的视觉语言做：浅灰底、纯白卡片、16px 圆角、系统蓝，无边框自绘窗口 + 红黄绿窗口灯，浅色/深色双主题。

深色模式（跟随系统，或在设置里强制）：

![深色镜像页](docs/screenshots/13-dark.png)

---

## 一、它到底能干什么

左侧按"你要干什么"分成五组，不再是一长条列表：

| 分组 | 页面 | 你在这里做的事 |
| --- | --- | --- |
| 设备 | 概览 / 连接 / 镜像控制 / 性能 | 看状态、连设备、看屏幕并操作、看 CPU/内存/帧率 |
| 应用与文件 | 应用管理 / 文件管理 | 装卸应用（支持拖放）、推拉文件、看目录 |
| 操作与系统 | 工具箱 / 高级 | 截图录屏、分辨率、端口转发、激活、权限、冻结、多用户、Fastboot |
| 调试 | 终端 / 日志 | 跑 shell、看 logcat |
| 接入 | 开放 API / 设置 | 给别的程序/AI 开门、改主题与版本 |

搜索框输入"投屏""冻结""截图"任意词，直接跳页并高亮（⌘K / Ctrl+K 聚焦）。

### 1. 连接：USB、Wi-Fi、老设备、多设备

- USB 插入自动发现，状态分清 `device` / `unauthorized` / `offline`，不会只甩一句"连不上"
- 一键把 USB 设备切成无线（`adb tcpip`），自动探测设备 IP，拔线继续用
- Android 11+ 的"无线调试"支持配对码配对；也支持 mDNS 自动发现
- **局域网 TCP 直扫**：不依赖 mDNS，把本网段 5555 端口并发探一遍（/24 网段约 1 秒），电视盒子、车机、开发板、老手机都能扫出来，扫到一键 `adb connect`
- **设备簿 · 自动上线**：记住连过的设备（名称 / IP / 端口 / MAC），掉线自动重连；IP 被路由器换了，按 MAC 在同网段找回
- adb 服务诊断与自愈：5037 被 wslrelay、群控软件抢占时，能点名是谁占的，并自动换端口重新拉起 server
- 多设备下拉切换，互不干扰

![连接](docs/screenshots/02-connect.png)

### 2. 镜像控制：画面直接在本窗口里高帧跑

打开就是画面，**不弹第二个窗口**。画面是设备编码器直出的 H.264，程序内部自己解码后画进本页。

- **高帧通道（默认）**：`adb exec-out screenrecord --output-format=h264` → 内置 PyAV 解码 → 画进镜像画布。
  自测（Android 14 模拟器 720×1600、8 Mbps）：**连续滚动时 23~26 fps 实际显示、解码侧 31~40 fps**，此前"兼容模式"只有 1~3 fps。
- **内容自适应省流**：画面不动时设备编码器就不出帧（这是屏幕编码的正常行为），静止界面会停住最后一帧并给一句提示；一有变化立刻回到高帧。
- **首屏不空等**：开流同时先抓一张 PNG 垫上，静态页面也不会出现几秒黑屏。
- **画质 / 码率可选**：自动（推荐 720p）/ 流畅 480p / 标准 720p / 高清 1080p / 原始分辨率；码率 4 / 8 / 16 / 24 / 32 Mbps。
- **旋转自适配**：设备转横屏后自动按新的宽高比重开编码流（读 `mDisplayRotation`，不靠猜）。
- **长时续流**：`screenrecord` 单次上限 180 秒，这里 175 秒无缝续开（约 0.2 秒接缝），可以一直挂着看。
- **兼容通道**：老设备、老电视、编码器被占用的机器，一键切回 `screencap` 轮询（1~6 fps），至少能看能点。
- **声音转发**：勾「声音」，后台跑 `scrcpy --no-video` 纯音频（**不生成窗口**），Android 11+ 有效；不支持会在界面说明原因。
- **输入**：单击、双击、长按 650ms、拖动跟手、滚轮上下滑、物理键盘映射、文字直发；不支持的设备自动退回一次性滑动并提示一次。
- **全屏镜像**：F11 / Ctrl+F，自动收起左右栏，画面吃满。
- 快捷键条：返回 / 主页 / 多任务 / 电源 / 音量 / 亮度 / 媒体键 / 旋转 / 息屏唤醒 / 截图 / 录制 30 秒 / 修复连接
- **遥控器面板**：按键按实体遥控器的位置排——顶部电源/静音，中间方向键 + OK，下面返回/主页/菜单，再往下音量与频道；可切三种布局：**电视遥控器**、**媒体遥控器**、**极简导航**（给手机/平板/车机）
- **兼容性边界（说清楚，不糊弄）**：这一版画面与输入都走 adb 通道，所以只能单指操作，**不支持双指缩放/多点同时触控**——多指要自己实现 scrcpy 的服务端协议，本版没有做。需要多指的请等后续版本，或用别的工具。

![镜像控制](docs/screenshots/20-mirror-h264.png)

![全屏镜像](docs/screenshots/21-mirror-h264-fullscreen.png)

### 3. 应用与文件

- **拖上去就装**：把 APK 拖到窗口里任何位置——表格上、日志上、空白处都行——整个窗口亮起虚线框，直接告诉你"松手就装到 <设备名>"，松手就开始装
- 应用列表带**真实图标**、中文名、包名、版本、大小、系统/第三方分区；可选 `pm` / `cmd package` 两套解析
- 冻结 / 解冻、强制停止、清除数据、卸载（含卸载系统应用更新）、权限与 AppOps 细项开关
- **自动升级检查**：批量比对已安装版本与本地 APK 目录，列出可升级项
- **批量推送安装**：勾一批设备，一次装到所有机器上
- 文件管理：目录浏览、推送、拉取、重命名、新建文件夹、删除；APK 直接点装

![应用管理](docs/screenshots/05-apps.png)

![文件管理](docs/screenshots/06-files.png)

### 4. 性能与调试

- 实时 CPU / 内存 / 存储 / 温度采样，进程 Top 榜
- 终端：真 shell，命令历史、输出着色、长输出不断行
- 日志：logcat 实时流，级别过滤、关键词过滤、导出
- 一键截图 / 录屏 / bugreport / 诊断包

![性能](docs/screenshots/04-perf.png)

![终端](docs/screenshots/09-shell.png)

![日志](docs/screenshots/10-logcat.png)

### 5. 工具箱与高级（都需要设备配合，做不到会说原因）

- **工具箱**：截图、录屏、重启（系统 / Recovery / Bootloader）、端口转发、分辨率与 DPI、强制旋转、系统设置入口、电池信息、快充状态
- **高级**：一键激活（Shizuku、黑阈 Brevent、冰箱 IceBox、小黑屋、黑洞、太极、FreezeYou、第二空间、空调狗、绿色守护，全部落到真实组件与命令）、设备管理员管理、权限授予/撤销、AppOps、冻结解冻、多用户与账户、全屏沉浸、屏幕常亮、Fastboot 刷机
- 所有写操作先判成功、再判失败原因、最后判"已经是目标状态"；失败回显设备原话 + 中文建议，绝不假装成功

![工具箱](docs/screenshots/07-tools.png)

![高级](docs/screenshots/08-advanced.png)

### 6. 兼容所有 Android 版本：不支持就置灰

连上设备先读 `ro.build.version.sdk`，36 项功能逐条比对版本与依赖（adb 版本、scrcpy 版本、设备是否多用户……）：

- **能用的**：正常显示
- **不能用的**：按钮变灰虚线、点不动，鼠标悬停给出原因，例如
  - `需要 Android 11（API 30）及以上，当前是 Android 9（API 28）`
  - `需要 scrcpy 2.0+，当前没检测到 scrcpy`
  - `需要先连接设备`

也就是说：**功能突然点不了，先看它为什么灰，而不是怀疑软件坏了。**

![设置与能力](docs/screenshots/12-settings.png)

---

## 二、开放 API：让别的程序 / AI 直接开你的设备

「接入 → 开放 API」打开开关，得到 `http://127.0.0.1:8765` 与一枚 token。只监听本机回环，必须带 Bearer token，请求体/返回体都是 JSON。

```bash
curl -s -H "Authorization: Bearer $DP_TOKEN" http://127.0.0.1:8765/v1/health
curl -s -H "Authorization: Bearer $DP_TOKEN" http://127.0.0.1:8765/v1/capabilities
curl -s -X POST -H "Authorization: Bearer $DP_TOKEN" -H 'Content-Type: application/json' \
     -d '{"cmd":"getprop ro.build.version.release"}' http://127.0.0.1:8765/v1/shell
```

端点：`/v1/{health,devices,device,device/select,device/refresh,capabilities,connect,disconnect,tcpip,shell,install,uninstall,apps,screenshot,input,logcat,files/push,files/pull,advanced,mirror/start,mirror/status,mirror/stop}`。

仓库里 `skill/droidpilot/` 是一个**开箱即用的 Skill**：`SKILL.md` 教 AI 怎么用，`dp.py` 是零依赖客户端（只用标准库），丢给任何支持 Skill 的 AI 工具即可，它就能自己查设备、装应用、截屏、点按、读日志、投屏、做高级操作。

```bash
python skill/droidpilot/dp.py caps --json
python skill/droidpilot/dp.py shot -o /tmp/s.png
python skill/droidpilot/dp.py adv freeze --args '{"package":"com.foo"}'
```

![开放 API](docs/screenshots/11-api.png)

---

## 三、浏览器版 / Docker（v1.3.0 新增）

不想装客户端，或者要给多台设备、多个人一起用，就把 DroidPilot 跑成网页服务：一台机器（Mac / Windows / Linux / NAS / 服务器）装上去，同一局域网里任何浏览器打开地址就能调试设备。

![Web 版仪表盘](docs/screenshots/14-web-dashboard.png)

- 左侧是设备实时画面（MJPEG），右侧四个页签：**应用 / 终端 / 日志 / 系统**
- 画面支持：点击=轻触、拖动=滑动、双击、右键=长按、键盘方向键 / 回车 / 退格映射成按键；键位条有返回 / 主页 / 多任务 / 电源 / 音量
- 「全屏画面」只留屏幕，其余全部隐藏（Esc 退出）；也可以直接访问 `?zen=1` 进全屏
- 应用页可以直接上传 APK 安装、逐条卸载；终端页是真的 `adb shell`；日志页实时 logcat（可过滤、可暂停）；系统页是设备信息 + 36 项能力矩阵（不支持的置灰并写明原因）
- **一个设备只采一份画面，可以同时开很多浏览器看**：服务端每台设备只跑一个取帧线程，N 个观众共享，不会因为谁没关页面把别人挤成黑屏

![全屏画面](docs/screenshots/15-web-zen.png)

应用页（上传安装 / 卸载）：

![Web 应用](docs/screenshots/16-web-apps.png)

终端、日志、系统：

![Web 终端](docs/screenshots/17-web-shell.png)

![Web 日志](docs/screenshots/18-web-logs.png)

![Web 系统与能力矩阵](docs/screenshots/19-web-sys.png)

### 三种起法

**1）桌面版顺手开（不装 Docker）**

```bash
# macOS：在应用包里跑；Windows 用 DroidPilot.exe --web ...
/Applications/DroidPilot.app/Contents/MacOS/DroidPilot --web --web-port 8080
# 打开 http://本机IP:8080/?token=终端里打印的那串
```

**2）Docker，只走网络连设备（推荐给 NAS / 服务器）**

```bash
gunzip -c DroidPilot-Web-docker-arm64-v1.3.0.tar.gz | docker load   # Apple Silicon / ARM
gunzip -c DroidPilot-Web-docker-amd64-v1.3.0.tar.gz | docker load   # Intel / AMD

docker run -d --name droidpilot -p 8080:8080 \
  -e DP_TOKEN=换成你自己的口令 droidpilot-web:1.3.0
```

> amd64 的镜像标签是 `droidpilot-web:1.3.0-amd64`，上面命令里的镜像名按你加载的那个换。

设备要先用无线调试或 `adb tcpip 5555` 暴露到网络上，然后在网页顶部输入 `IP:5555` 点「连接」。

**3）Docker，要直接读 USB 插着的设备**

```bash
docker run -d --name droidpilot --privileged \
  -v /dev/bus/usb:/dev/bus/usb \
  -p 8080:8080 -e DP_TOKEN=换成你自己的口令 droidpilot-web:1.3.0
```

宿主机本来就在跑 `adb`（比如装了 Android SDK）的话，容器可以省掉 USB 直通，直接借宿主的 adb server：

```bash
# Linux 记得加 --add-host=host.docker.internal:host-gateway
docker run -d --name droidpilot -p 8080:8080 \
  -e DP_TOKEN=口令 -e ADB_SERVER_SOCKET=tcp:host.docker.internal:5037 \
  droidpilot-web:1.3.0
```

### 安全提醒（这条别跳过）

- 服务默认监听 `0.0.0.0`，也就是**同一网段的人都能访问**。默认会随机生成令牌并打印在启动日志里；令牌可走 `Authorization: Bearer`、`X-DP-Token`、`?token=` 或 cookie
- 想完全关掉鉴权：`--web-token none`；或者 `-e DP_TOKEN=` 留空（不推荐）
- 不要把端口直接映射到公网。要给外网用，请套一层带 HTTPS 与登录的反向代理（Nginx / Caddy / Cloudflare Tunnel）
- 一个令牌等于设备的完全控制权（能 shell、能装应用、能卸载）。谁拿到令牌，谁就拥有这台手机的管理员级操作能力

## 四、发布前实测（不是"应该能用"）

| 测试 | 内容 | 结果 |
| --- | --- | --- |
| 真机全功能矩阵 | Android 14 模拟器（API 34，arm64）跑 10 组 84 项：设备信息、截图/录屏、应用装卸启停清数据、权限授予、多用户、管理员、TCP/IP 切换、Fastboot、scrcpy 录制、全部 API 端点 | **84/84** |
| 真机全功能矩阵 | 局域网 NVIDIA SHIELD 电视（Android 9 / API 28，1920×1080，走 Wi-Fi ADB）同一套矩阵 | **84/84** |
| 能力矩阵灰化 | mock 出 API 21/23/26/29/30/33/34/35，逐版本核对哪些功能被置灰 | 通过（21 灰 4 项、23 灰 1、26/29 各灰 1、30+ 全开） |
| API 回归 | 全部端点 + 鉴权 + 错误码 | **50/50** |
| 命令级回归 | mock adb 设备，60 项写操作与失败分支 | **60/60** |
| 界面自检 | 12 页全部按钮可点、弹窗可开、无运行时异常 | **177 按钮 / 15 弹窗 / 0 异常** |
| 浏览器版（容器内真机） | Docker 里对真机跑：健康检查、设备列表、截图、shell、input tap、logcat、APK 上传安装、卸载、应用列表 | **全部通过** |
| 浏览器版并发 | 两个浏览器同时拉流（480px / 720px）各 5 秒 | 各 14 帧、内存 45MB、CPU 25% |
| 双架构镜像 | arm64 与 amd64 镜像分别构建并实跑（amd64 通过宿主 adb server 看到设备） | 通过 |

测试中真实修掉的问题包括：`input motionevent` 在 API 28 不存在（改为自动退回 swipe）、`svc power stayon` 在电视上被 kill（退出码 137，改走 `stay_on_while_plugged_in`）、电视不支持建用户（改成明确中文拒绝）、能力矩阵首次调用因 adb server 未就绪返回全灰、应用名解析退化成包名末段。

---

## 五、安装

### Windows
下载 `DroidPilot-Windows-x64-v1.4.0.exe`，双击运行（单文件，免安装）。首次 SmartScreen 提示选「更多信息 → 仍要运行」。

> 这个 exe 是在 macOS 上交叉编译出来的：Windows 侧代码同样做了加固处理，再由 Windows 版 CPython 在 Wine 容器里打成单文件。
>
> **已经验到的**：PE 结构正确（x86-64 GUI 子系统）、`adb.exe` / `scrcpy` / Qt 平台插件 / 图标字体全部在包内、启动后 `--api` 模式正常返回 `/v1/health` 与鉴权错误码。
> **没验到的**：图形界面。Wine 6 跑不起 Qt 6.8 的窗口栈（连一个空 `QLabel` 都会崩），所以界面只能在你真的 Windows 上第一次打开时确认。如果打不开或哪里不对劲，把报错发到 Issue，我按你机器的日志修。急用可以先回退上一版原生编译的 v1.1.0 exe。

### macOS（Apple Silicon）
下载 `DroidPilot-macOS-arm64-v1.4.0.zip`，解压得到 `DroidPilot.app`，拖进"应用程序"。首次打开若被 Gatekeeper 拦住：右键 → 打开，或

```bash
xattr -dr com.apple.quarantine /Applications/DroidPilot.app
```

### 手机侧
设置 → 关于手机 → 连点"版本号"打开开发者选项 → 打开 **USB 调试**（无线用法还要"无线调试"）。插线后手机上点"允许"。

---

## 六、利弊、限制、责任（请在用之前读完）

**好处**

- 一个窗口覆盖 adb 日常 90% 的活，不用记命令、不用装 SDK
- 双端一致：Windows 与 macOS 界面与功能对齐
- 做不到会明说：能力矩阵置灰 + 中文原因，写操作失败回显设备原话
- 可被自动化：本地 API + Skill，方便接入自己的脚本或 AI
- 离线可用：不联网、不上传任何设备数据，adb/scrcpy 全在包内

**代价与限制（真实存在，不粉饰）**

- **兼容模式投屏帧率受设备与网络限制**。老电视/弱设备 `screencap` 单帧可能要 3~5 秒，兼容模式会只有 0.2~1 fps；要流畅请用「高清镜像」（scrcpy H.264）
- **声音转发、UHID 键鼠、摄像头投射需要 Android 11+**；`input motionevent` 需要 Android 8+，更老的设备拖动会退化成一次性滑动（不跟手）
- **免 root 的能力有边界**：冻结/停用、AppOps、权限授予依赖系统允许；改系统分区、删预装应用、真正 root 才有的操作不做
- **Fastboot / Recovery 操作有变砖风险**，尤其厂商锁定的机器
- **无线 ADB 是明文通道**：同一局域网内理论可被挟持。不要在公共 Wi-Fi 上开 `adb tcpip`，用完执行 `adb usb` 关掉
- macOS 包只签了 ad-hoc，**未做 Apple 公证**，首次需要右键打开；Windows 包未买代码签名证书，SmartScreen 会提示未知发布者

**责任**

本工具直接对设备执行高权限命令，**误操作可能造成数据丢失、系统异常、设备无法开机**。请自行备份、自行确认命令与目标设备。作者不对任何直接或间接损失负责。用于他人设备前请取得明确授权；批量控制、绕过应用限制等用途请自行确认当地法律与雇主规定。

---

## 七、版本历史

| 版本 | 日期 | 主要变化 |
| --- | --- | --- |
| v1.4.0 | 2026-12-24 | **高帧镜像搬进主窗口**：去掉弹窗式 scrcpy，改用 `screenrecord` H.264 + 内置解码直接画在本页（实测 23~26 fps，解码侧 31~40 fps）；画质/码率档位、旋转自适配、175 秒无缝续流、静态帧提示、设备端残留清理 |
| v1.3.0 | 2026-12-23 | 新增**浏览器版 / Docker**：网页里投屏 + 触控 + 按键 + 上传装应用 + shell + logcat + 能力矩阵，多观众共享一路取帧；桌面程序加 `--web`；提供 arm64 / amd64 双架构镜像；Windows exe 改为在本机交叉编译产出 |
| v1.2.0 | 2026-12-23 | 5 组 12 页重新分类 + 全局搜索；36 项能力矩阵与按钮置灰（不支持就点不动并说明原因）；开放 API（23 个端点，Bearer 鉴权，仅本机）+ 零依赖 Skill；真机矩阵 84/84 ×2（Android 14 模拟器、Android 9 电视）；修掉 motionevent / 常亮 / 多用户 / 首枪能力矩阵 / 应用名解析等真实兼容问题 |
| v1.1.0 | 2026-12-23 | 新增「高级」页：一键激活、设备管理员、权限与 AppOps、冻结解冻、多用户、系统微调、截图录屏、Fastboot；写操作失败回显设备原话 |
| v1.0.4 | 2026-12-22 | 拖放安装 APK（整窗高亮 + 进度 + 结果）；双端重新出包 |
| v1.0.3 | 2026-12-21 | 应用图标、自动升级检查、批量推送安装 |
| v1.0.2 | 2026-12-20 | 遥控器面板（电视 / 媒体 / 极简三种布局）、全屏镜像、双击与长按 |
| v1.0.1 | 2026-12-19 | 局域网扫描、设备簿自动上线、按 MAC 找回换 IP 的设备 |
| v1.0.0 | 2026-12-18 | 首个正式版：连接、镜像、应用、文件、终端、日志、性能、工具箱 |

完整变更见 [CHANGELOG.md](CHANGELOG.md)。

---

## 八、说明

本仓库**只提供编译好的可执行程序**与使用文档，不包含源码；程序做了代码保护。请勿反编译、二次打包或用于商业分发。反馈与问题请开 Issue。
