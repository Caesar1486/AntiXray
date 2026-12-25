# AntiXray-MultiMode

双模式反矿透：模式 A 发假方块包，模式 C 做射线视线检测，两种可以单独开，也可以叠着用。

模式 A 把矿石方块改写成普通方块（默认石头）再发给客户端，透视看到的全是石头。模式 C 从玩家眼睛往外发一条射线，只有被挡住、本来就看不见的矿石才伪装，直接可见的矿石保持真实——正常玩家看到的矿不受影响。

伪装前先做六面暴露判据：任意一面贴着空气、水或岩浆，说明这矿本来就露在外面，不伪装。方块被挖掉或放下后，相邻的矿石会重新排队，避免假矿状态过期。每个玩家每 tick 最多处理 `tick-budget` 个矿石，TPS 低于 `tps-guard` 时暂停调度。

## English

**AntiXray-MultiMode — packet-level ore hiding for Nukkit-MOT, two modes that stack.**

Mode A rewrites ore blocks to a plain fake block (stone by default) before sending them to clients. Mode C ray-casts from the player's eye and only fakes ores that are actually occluded. Ores exposed on any face to air, water or lava are left alone; breaking or placing a block re-queues its neighbours; a per-tick budget and a TPS guard keep the cost bounded.

[![Release](https://img.shields.io/github/v/release/Caesar1486/AntiXray)](https://github.com/Caesar1486/AntiXray/releases)
![Nukkit-MOT](https://img.shields.io/badge/Nukkit--MOT-2026--12--25%20snapshot-blue)
![Java](https://img.shields.io/badge/Java-17%2B-orange)

## 安装

1. 把 `AntiXray-MultiMode-1.0.2.jar` 放进服务端 `plugins/`
2. 重启服务端，日志出现 `Enabling AntiXray-MultiMode v1.0.2`
3. 按需改 `plugins/AntiXray-MultiMode/config.yml`，`/antixray reload` 或重启生效

Linux 服务端一条命令：

```bash
cd /path/to/server && curl -fL -o /tmp/AntiXray.zip https://github.com/Caesar1486/AntiXray/releases/latest/download/AntiXray-MultiMode-1.0.2.zip && unzip -o /tmp/AntiXray.zip '*.jar' -d plugins/ && rm /tmp/AntiXray.zip
```

## 环境要求

| 项 | 要求 |
| --- | --- |
| 服务端 | Nukkit-MOT（2026-12-25 快照实测，git 9f7f41f） |
| plugin api | 1.0.9 |
| Java | 17+ |
| 前置 | 无 |

## 命令

| 命令 | 说明 |
| --- | --- |
| `/antixray help` | 查看帮助 |
| `/antixray reload` | 重载配置 |
| `/antixray debug [on\|off]` | 开关调试日志 |
| `/antixray status` | 查看两种模式状态与队列计数 |

权限：`antixray.use`（默认 true，可用命令）、`antixray.admin`（默认 OP，重载/调试/状态）、`antixray.bypass`（默认 false，绕过伪装看到真实矿石）。

## 配置

文件在 `plugins/AntiXray-MultiMode/config.yml`。

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `anti-xray.enabled` | `true` | 总开关 |
| `anti-xray.mode-a-fake-packet` | `true` | 模式 A：假数据包 |
| `anti-xray.mode-c-raytrace` | `true` | 模式 C：射线追踪 |
| `anti-xray.max-distance` | `24` | 检测半径（格） |
| `anti-xray.scan-y-min` / `scan-y-max` | `0` / `64` | 检测高度范围 |
| `anti-xray.tick-budget` | `30` | 每玩家每 tick 最多处理多少个矿石 |
| `anti-xray.ore-list` | 煤/铁/金/钻石/红石/青金石/绿宝石/铜/石英/远古残骸 | 要保护的矿石 |
| `anti-xray.fake-block` | `stone` | 模式 A 的伪装方块 |
| `anti-xray.bypass-permission` | `antixray.bypass` | 绕过权限节点 |
| `anti-xray.debug` | `false` | 调试日志 |
| `anti-xray.tps-guard` | `12.0` | TPS 低于此值暂停调度 |
| `prefix` | 见配置 | 消息前缀 |

## 更新记录

### 1.0.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git 9f7f41f），重新编译并实测启动
2. 假数据包按玩家所在客户端版本取方块运行时 ID（`GlobalBlockPalette.getOrCreateRuntimeId(player.getGameVersion(), ...)`），不同协议版本的客户端都拿到正确的方块 ID

### 1.0.1
1. 伪装前做六面暴露判据，已暴露矿石不伪装
2. 方块破坏/放置后把相邻矿石重新排队，并补发真实方块包
3. 修复 `BlockPlaceEvent` 误用 `getBlocks()`
4. 队列消费周期由每 tick 调整为每 2 tick

## 已知限制

- 只影响服务端下发的方块包，不改真实世界数据
- 反矿透只能提高作弊成本，无法完全阻止
- 与其他直接改写区块包的插件可能冲突

## 许可

闭源发布。下载的压缩包可自由用于自己的服务器，不要二次分发或转卖。