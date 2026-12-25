# 'AntiXray-MultiMode

下载：[AntiXray-MultiMode-1.0.2.zip](https://github.com/Caesar1486/AntiXray/releases/latest)

适用核心：Nukkit-MOT 2026-12-25 快照（api 1.0.9）

## 功能
- 模式A（假数据包）：把矿石伪装成石头等普通方块下发给客户端
- 模式C（射线追踪）：只伪装被遮挡、看不见的矿石，直接可见的保持真实

## 命令
| 命令 | 说明 |
|---|---|
| `/antixray help` | 查看帮助 |
| `/antixray reload` | 重载配置 |
| `/antixray debug [on|off]` | 调试日志 |
| `/antixray status` | 查看运行状态 |

权限：`antixray.use`（默认 true）、`antixray.admin`（默认 OP）、`antixray.bypass`（默认 false，绕过伪装）

## 配置
`anti-xray.enabled`、`mode-a-fake-packet`、`mode-c-raytrace`、`max-distance`(24)、`scan-y-min/max`、`tick-budget`(30)、`ore-list`、`fake-block`(stone)、`tps-guard`(12.0)

## 安装
1. 把 `AntiXray-MultiMode-1.0.2.jar` 放进 `plugins/`
2. 重启，日志出现 `Enabling AntiXray-MultiMode v1.0.2`
3. 选择模式与伪装方块后重启或 `/antixray reload`

## 更新记录

### 1.0.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git-9f7f41f），重新编译并通过服务端启动验证
2. 假数据包按玩家所在客户端版本取方块运行时 ID（`GlobalBlockPalette.getOrCreateRuntimeId(player.getGameVersion(), ...)`），不同协议版本的客户端都拿到正确的方块 ID

### 1.0.1
1. 伪装前先做六面暴露判据：任意一面接触空气/水/岩浆就放行，已暴露矿石不伪装
2. 方块破坏/放置后把相邻矿石重新排队，并补发真实方块包
3. 修复 `BlockPlaceEvent` 误用 `getBlocks()`，改用 `event.getBlock()`
4. 队列消费周期由每 tick 调整为每 2 tick，降低空转开销

## 已知限制
- 只影响服务端下发的方块包，不改变真实世界数据
- 与其它直接改写区块包的插件可能冲突；反矿透只能提高作弊成本，无法完全阻止作弊
