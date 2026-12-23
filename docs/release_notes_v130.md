# DroidPilot v1.3.0

**一句话：现在可以把它装在一台机器（或一个容器）里，局域网里任何浏览器打开就能调设备；Windows 单文件 exe 也补上了。**

## 这版新增了什么

### 1. 浏览器版（不装客户端也能用）

桌面程序加了一个启动开关，跑起来就是一个网页服务：

```bash
# macOS
/Applications/DroidPilot.app/Contents/MacOS/DroidPilot --web --web-port 8080
# Windows
DroidPilot.exe --web --web-port 8080
```

浏览器打开 `http://这台机器的IP:8080/?token=启动时打印的口令`，左边是设备实时画面，右边四个页签：

| 页签 | 能干什么 |
| --- | --- |
| 应用 | 过滤 / 上传 APK 安装 / 逐条卸载 |
| 终端 | 真的 `adb shell`，输入命令看输出 |
| 日志 | 实时 logcat，关键词过滤、暂停 |
| 系统 | 设备信息（型号/序列号/系统/ABI/连接方式）+ 36 项能力矩阵（不支持置灰并给原因） |

画面交互：点击=轻触、拖动=滑动、双击、右键=长按、键盘方向键/回车/退格映射按键；顶部键位条有返回、主页、多任务、电源、音量±、输入文字。「全屏画面」或 `?zen=1` 只留屏幕。

### 2. Docker 镜像（多设备/多人共用最省事）

两个架构的镜像都以 `docker load` 形式提供，不依赖 Docker Hub：

```bash
gunzip -c DroidPilot-Web-docker-arm64-v1.3.0.tar.gz | docker load   # Apple Silicon / ARM
gunzip -c DroidPilot-Web-docker-amd64-v1.3.0.tar.gz | docker load   # Intel / AMD

docker run -d --name droidpilot -p 8080:8080 \
  -e DP_TOKEN=换成你自己的口令 droidpilot-web:1.3.0
```

接设备的三种姿势：

- **网络**：设备先 `adb tcpip 5555` 或开无线调试，网页顶部输入 `IP:5555` 点连接
- **USB 直通**：`--privileged -v /dev/bus/usb:/dev/bus/usb`
- **借宿主 adb**：`-e ADB_SERVER_SOCKET=tcp:host.docker.internal:5037`（Linux 加 `--add-host=host.docker.internal:host-gateway`）

镜像里带 adb、tini、Pillow，大小 58MB（压缩后）。

### 3. 一个设备只采一份画面，多观众共享

每台设备一个采集线程，把最新一帧分发给所有观众。十个浏览器同时看只占一份 adb 带宽；谁关掉页面，只要还有人看就继续采，最后一个人离开才停。

### 4. Windows exe 交叉编译

这次不在 Windows 机器上打包：macOS 侧用 PyArmor 生成 Windows x64 加固代码，再由 Windows 版 CPython 3.11 在 Wine 容器里跑 PyInstaller 打成单文件。

验证到哪一步：

- ✅ `PE32+ executable (GUI) x86-64`，图标与版本资源（1.3.0）写进去了
- ✅ 归档清单核对：`adb.exe`、`AdbWinApi/UsbApi.dll`、`scrcpy`（含 SDL3.dll）、`PySide6/plugins/platforms/qwindows.dll`、`styles`、`imageformats`、`assets/` 全在
- ✅ Wine 里跑 `--api`：`/v1/health` 返回 1.3.0，无 token 时正确 401，`/v1/devices` 在 adb 不可用时给 503 中文原因
- ❌ **图形界面没能在 Wine 里验证**：Wine 6 跑不起 Qt 6.8 的 Windows 窗口栈，最小 `QLabel` 也会崩（`abnormal program termination`），这不是包的问题，是 Wine 没有 Windows 的图形子系统
- ⏳ 所以：界面需要你在真 Windows 上第一次打开时确认。有异常直接开 Issue 贴报错，我按日志修

> 保守起见：v1.1.0 是原生 Windows 机器打的 exe，如果新版启动异常，可以先用它。

## 发布前实测（本版新增部分）

| 测试 | 内容 | 结果 |
| --- | --- | --- |
| 容器内真机全链路 | Docker 里对 Android 14 设备执行：健康检查 / 设备列表 / 截图 / shell / input tap / logcat / APK 上传安装 / 卸载 / 应用列表 | 全部通过 |
| 双观众并发 | 两个浏览器同时拉流（480px、720px）各 5 秒 | 各 14 帧；容器内存 45MB、CPU 25% |
| 双架构镜像 | arm64 与 amd64 镜像分别构建并实跑，amd64 通过宿主 adb server 看到设备并返回设备信息 | 通过 |
| 界面回归 | 仪表盘 / 全屏 / 应用 / 终端 / 日志 / 系统六个视图逐张截图核对，无裁切、无叠字、无溢出 | 通过（图见 README） |
| 打包产物 | `.app` 内 `--web` 起服务、健康检查返回 1.3.0、MJPEG 拉流有帧 | 通过 |

## 已知边界（不粉饰）

- **网页版是 MJPEG 兼容投屏**，不是 scrcpy 的 H.264 硬解通道。实测在模拟器/普通设备上约 3~7 fps；弱设备单帧 `screencap` 要 1 秒以上时会更低。要 30~60fps 请用桌面版的「高清镜像」。
- **网页版没有声音转发**，也没有 UHID 键鼠注入（需要 scrcpy 通道与 Android 11+）。桌面版有。
- **令牌就是设备的最高权限**。默认监听 `0.0.0.0` 且自动生成随机令牌；不要把端口映射到公网，外网请套 HTTPS 反向代理。
- **Windows exe 未做商业代码签名**，SmartScreen 会提示「未知发布者」；macOS 包是 ad-hoc 签名、未公证，首次需右键打开。

## 下载

| 平台 | 文件 |
| --- | --- |
| Windows x64 | `DroidPilot-Windows-x64-v1.3.0.exe` |
| macOS Apple Silicon | `DroidPilot-macOS-arm64-v1.3.0.zip` |
| Docker（ARM / Apple Silicon） | `DroidPilot-Web-docker-arm64-v1.3.0.tar.gz` |
| Docker（Intel / AMD） | `DroidPilot-Web-docker-amd64-v1.3.0.tar.gz` |

SHA256 见 Release 附件说明或 `SHA256SUMS.txt`。
