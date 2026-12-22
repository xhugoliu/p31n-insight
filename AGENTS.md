# P31n Insight — Agent Guide

原生 macOS 14+（Swift 6）菜单栏应用：通过 CoreBluetooth BLE GATT 采集 X.Tips P31n 的 31 键物理按键事件，写入本地 SQLite，提供次数/按住时长、热力图、7 日趋势与左右手负载分析。

## 按需阅读路由

- [docs/protocol.md](docs/protocol.md) — BLE GATT UUID、20 字节事件包 / 32 字节状态包格式、会话与计时回绕规则
- [protocol.json](protocol.json) — 机器可读协议契约（唯一字段真源）
- [docs/validation.md](docs/validation.md) — 技术路线、Telemetry Probe 真机验收步骤与边界说明
- [docs/validation-results.json](docs/validation-results.json) — 已归档真机验证结果

## 代码地图

```text
Sources/P31nInsightCore/          # 平台核心库（CoreBluetooth + sqlite3，零第三方依赖）
├── TelemetryCollector.swift      # BLE 连接、订阅、START/STOP 控制、自动重连与状态读取
├── CollectorStatus.swift         # 采集连接/权限/固件错误状态模型
├── TelemetryPacket.swift         # 20 字节事件包 & 32 字节 FirmwareStatus 解析
├── AppConfiguration.swift        # P31nGeometry（31 键坐标、pos 25 中央 1.5u 键与 HandGroup）
├── TelemetryEvent.swift          # 事件与单键统计模型
├── TelemetrySummary.swift        # 按住时长配对、uint32 回绕处理、7 日趋势与汇总计算
├── SQLiteDatabase.swift          # 本地 SQLite 读写与 CSV 导出查询
└── AppPaths.swift                # ~/Library/Application Support/P31n Insight/ 路径
Sources/P31nInsight/              # 菜单栏可执行目标（LSUIElement=true）
├── P31nInsightApp.swift / AppDelegate.swift / StatusBarController.swift  # 自管 NSStatusItem + NSPopover
├── AppState.swift / TelemetryEventBatcher.swift   # 运行时状态协调与事件批量落库
└── MenuView.swift / KeyboardLayoutView.swift / PanelMetricMode.swift     # 仪表盘与 31 键热力图
Tests/P31nInsightTests/           # 协议、几何、会话、SQLite 单测及离线夹具（Fixtures/verified-sessions.json）
Tools/TelemetryProbe/             # 独立真机验证 Probe（Sources/ + build.sh 含 --self-test）
protocol.json / scripts/          # 协议清单与 test.sh / package_app.sh
.github/workflows/ci.yml          # macOS CI 流水线
```

## 不可打破的硬边界

1. **仅采物理 BLE GATT 事件**：只通过 CoreBluetooth 读取遥测服务（`A0310000-5B5A-4B4D-9A6E-5033314E0001`）；**禁止**监听系统文本输入，禁止引入辅助功能（Accessibility）或输入监控（Input Monitoring）权限，日常运行不依赖 ZMK Studio。
2. **中央 1.5u 键单独统计**：物理位置 `25`（`row=2, col=5`）属于 `HandGroup.center`，热力图保留 1.5u 黑色键几何，负载统计中单独呈现，**不得**默认归入左手或右手。
3. **计时与会话边界严格保真**：按住时长仅用设备端 `uptime_ms`（按 uint32 无符号差处理约 49.7 天回绕），不用 Mac 收包时间；`boot_id`/`session` 变化或序号出现缺口时必须清除未完成配对，不得伪造缺失事件或声称支持离线补录。
4. **独立数据库**：数据目录固定在 `~/Library/Application Support/P31n Insight/p31n-insight.sqlite3`，与 `minix-insight` 完全隔离。
5. **单采集器独占会话**：`P31n Insight` 与 `P31n Telemetry Probe` 共用同一 GATT 控制特征与会话状态，同一时间只能运行一个。
6. **隐私与夹具卫生**：**禁止**提交日常打字日志、个人数据库或含本机用户名的绝对路径；受控测试夹具须替换 `boot_id` 并使用相对时间戳。
7. **协议四方同步**：修改字段或 UUID 时，必须同步更新 `protocol.json`、`docs/protocol.md`、`Sources/P31nInsightCore/TelemetryPacket.swift`、`Tools/TelemetryProbe/Sources/TelemetryProtocol.swift`，以及固件仓库 `xhugoliu/p31n` 的 `modules/p31n-telemetry/`。

## 验证命令（与 `.github/workflows/ci.yml` 对齐）

```sh
# 运行全部单元与夹具回归测试（自动适配 CLT 的 libTestingMacros.dylib）
./scripts/test.sh

# 构建并 ad-hoc 签名 dist/P31n Insight.app
./scripts/package_app.sh

# 构建、签名并执行独立 Probe 自检（--self-test）
./Tools/TelemetryProbe/build.sh
```
