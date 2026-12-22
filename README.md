<a id="zh"></a>

# P31n Insight

<p align="center"><a href="#en">English</a></p>

原生 macOS 菜单栏应用，通过蓝牙采集 X.Tips P31n 的物理按键事件，保存到本地 SQLite，展示按键次数、按住时长、热力图、七日趋势和左右手负载。

P31n Insight 是 [minix-insight](https://github.com/xhugoliu/minix-insight) 的姊妹项目，复用其存储与仪表盘设计，采集层改为 ZMK BLE GATT。日常使用无需运行 ZMK Studio，不读取系统文本输入，也不需要辅助功能或输入监控权限；首次运行需允许蓝牙访问。

## 实物布局

31 键：左右各 `3×5` 白色键，中间底排一颗 **1.5u 黑色键**。中央键的物理位置是 `25`，矩阵位置是 `row=2, col=5`。热力图保留其尺寸和颜色；中央键单独统计，不默认归入左手或右手。键面字母是位置参考，不表示当前层实际输出。

![界面示例，使用合成统计数据](docs/screenshots/dashboard-preview.png)

## 键盘固件

P31n 固件源码和 GitHub Actions 构建入口在独立的固件仓库。默认固件关闭遥测。使用 Insight 前，将 `boards/shields/p31n/p31n.conf` 中的 `CONFIG_P31N_TELEMETRY` 改为 `y`，再构建并刷入生成的 UF2。[P31n 固件与构建说明](https://github.com/xhugoliu/p31n#蓝牙遥测)

## 构建和运行

需要 macOS 14+、Swift 6+ 和 Apple Command Line Tools 或 Xcode。

```sh
./scripts/test.sh
./scripts/package_app.sh
open "dist/P31n Insight.app"
```

首次运行前退出 Telemetry Probe，用蓝牙连接 P31n。菜单栏面板支持暂停/继续、断连自动恢复、按次数/时长切换指标、CSV 导出和定位数据库。遇到蓝牙权限或固件问题时，面板显示对应原因并提供重新连接。

数据目录：`~/Library/Application Support/P31n Insight/`，数据库为 `p31n-insight.sqlite3`。它与 Minix Insight 的数据库独立。采集应用未运行期间不记录，也不从键盘补录离线历史。

## 验证与调试

- [技术路线及真机验证步骤](docs/validation.md)
- [协议及会话规则](docs/protocol.md)，[机器可读协议](protocol.json)
- [2026 年 10 月 10 日真机验证结果](docs/validation-results.json)
- [P31n Telemetry Probe 源码](Tools/TelemetryProbe/Sources)
- 受控测试事件保存在 `Tests/P31nInsightTests/Fixtures/`，可离线重放；普通打字日志不进入仓库。

运行独立 Probe：

```sh
./Tools/TelemetryProbe/build.sh
open "dist/P31n Telemetry Probe.app"
```

同一时间使用一个采集程序。使用 Probe 前退出 P31n Insight，使用正式面板前退出 Probe；两者使用同一遥测服务和采集控制命令。

## 当前验证范围

纯蓝牙连接、A 键精确计数、B＋N 并击、Q 的短按/长按计时及断电自动重连已通过真机验证。自动测试还覆盖 31 键映射、中央 1.5u 几何、计时回绕、会话切换、丢事件后的时长处理及 SQLite 读写。续航影响、长期运行、Mac 睡眠恢复和蓝牙档位切换仍需后续测量。

初始统计和界面来源于 minix-insight 提交 `d2857e0`。固件遥测模块通过 ZMK 的外部模块机制集成，未修改 ZMK 上游。

## 许可证

[MIT](./LICENSE)

---

<a id="en"></a>

# P31n Insight

<p align="center"><a href="#zh">简体中文</a></p>

Native macOS menu bar app that collects physical key events from the X.Tips P31n over Bluetooth, stores them in local SQLite, and displays key counts, hold durations, heatmaps, 7-day trends, and left/right hand load.

P31n Insight is a sister project to [minix-insight](https://github.com/xhugoliu/minix-insight), reusing its storage and dashboard design while swapping the capture layer to ZMK BLE GATT. Daily use does not require ZMK Studio, never reads system text input, and needs no Accessibility or Input Monitoring permissions; Bluetooth permission is requested on first launch.

## Physical Layout

31 keys: `3×5` white keys on each side plus a centered bottom-row **1.5u black key**. The center key has physical position `25` and matrix coordinates `row=2, col=5`. The heatmap preserves its size and color; the center key is tracked separately rather than grouped into left or right hand by default. Keycap legends serve as positional references and do not reflect active layer output.

![Dashboard preview using synthetic statistics](docs/screenshots/dashboard-preview.png)

## Keyboard Firmware

P31n firmware sources and GitHub Actions builds live in a separate firmware repository. Telemetry is disabled by default. Before using Insight, set `CONFIG_P31N_TELEMETRY=y` in `boards/shields/p31n/p31n.conf`, then build and flash the generated UF2. [P31n Firmware & Build Guide](https://github.com/xhugoliu/p31n#bluetooth-telemetry)

## Build & Run

Requires macOS 14+, Swift 6+, and Apple Command Line Tools or Xcode.

```sh
./scripts/test.sh
./scripts/package_app.sh
open "dist/P31n Insight.app"
```

Quit Telemetry Probe before first launch and connect P31n over Bluetooth. The menu bar popover supports pause/resume, automatic reconnect, toggling between press count and hold duration, CSV export, and revealing the database. On Bluetooth permission or firmware issues, the panel explains the cause and offers a reconnect button.

Data directory: `~/Library/Application Support/P31n Insight/` with database `p31n-insight.sqlite3` (independent from Minix Insight). Events are not recorded while the app is closed, nor backfilled from offline keyboard history.

## Validation & Debugging

- [Technical approach and hardware validation steps](docs/validation.md)
- [Protocol and session rules](docs/protocol.md) and [machine-readable protocol](protocol.json)
- [2026-10-10 hardware validation results](docs/validation-results.json)
- [P31n Telemetry Probe source](Tools/TelemetryProbe/Sources)
- Controlled test events live under `Tests/P31nInsightTests/Fixtures/` for offline replay; everyday typing logs are never committed.

Run the standalone Probe:

```sh
./Tools/TelemetryProbe/build.sh
open "dist/P31n Telemetry Probe.app"
```

Run only one collector at a time. Quit P31n Insight before running Probe, and quit Probe before running the main menu bar app; both share the same telemetry service and capture control commands.

## Current Verification Scope

Bluetooth-only connection, exact `A` key counting, `B+N` combos, short/long hold timing on `Q`, and auto-reconnect after power cycling are verified on hardware. Automated tests cover the 31-key mapping, center 1.5u geometry, timer wraparound, session switching, duration handling across dropped events, and SQLite read/write. Battery impact, long-running stability, Mac sleep/wake recovery, and Bluetooth profile switching remain to be measured.

Initial analytics and UI were derived from `minix-insight` commit `d2857e0`. The firmware telemetry module integrates via ZMK's external module mechanism without modifying upstream ZMK.

## License

[MIT](./LICENSE)
