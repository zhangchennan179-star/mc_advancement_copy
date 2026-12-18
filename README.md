# advancement_copy

多人游戏中，任意玩家获得进度（成就）时，自动把该进度复制给服务器内其他所有在线玩家。

In multiplayer, whenever a player earns an advancement, it is automatically copied to every other online player.

- 游戏版本 / Minecraft: **1.16.1**
- 加载器 / Loader: **Fabric Loader 0.14.14+**
- 依赖 / Dependency: **Fabric API**（`0.18.0+build.387-1.16.1` 测试通过 / tested with this build）
- 当前版本 / Version: **1.0**

---

## 中文

### 功能

- 任意玩家完成进度后，该进度立即同步给服务器内所有其他在线玩家：进度界面、toast 弹窗正常显示，进度附带的奖励（经验、战利品、函数等）按原版流程发给每个收到进度的玩家。
- 原版的所有获取途径都会被覆盖：正常条件触发、`/advancement grant` 命令、配方解锁。
- 同步范围包含全部进度（含没有图标的配方解锁类进度），因此别的玩家解锁的配方也会同步解锁。
- 保留原版聊天公告（`announceAdvancements` 规则开启时），每个收到进度的玩家会各自播报一条。
- 只做实时同步：新加入的玩家不会补发服务器上已经发生过的进度。

### 安装

1. 安装 Fabric Loader（0.14.14 或更高）与 Fabric API。
2. 把 `advancement_copy-1.0.jar` 放进 `mods/` 目录。
3. 逻辑运行在服务端：专用服务器只需装在服务端；单人/局域网联机需装在客户端（内置服务端同样会生效）。

### 构建

```bash
./gradlew build
```

产物位于 `build/libs/advancement_copy-1.0.jar`。

### 说明

- 无需任何配置，也没有新增命令或物品。
- 同步由原版 `PlayerAdvancementTracker#grantCriterion` 触发：进度完成的同一 tick 内即复制，不依赖轮询。

---

## English

### Features

- When any player completes an advancement, it is immediately copied to every other online player: the advancement screen and toast show up normally, and the advancement rewards (experience, loot, functions, etc.) are applied to each recipient through the vanilla flow.
- Covers every vanilla way of earning an advancement: regular criteria, `/advancement grant`, and recipe unlocks.
- All advancements are synced, including display-less recipe advancements, so recipes unlocked by one player are unlocked for everyone.
- Vanilla chat announcements are kept (when the `announceAdvancements` gamerule is on), so each recipient announces the advancement once.
- Live sync only: players who join later do not receive advancements that already happened on the server.

### Installation

1. Install Fabric Loader (0.14.14 or newer) and Fabric API.
2. Drop `advancement_copy-1.0.jar` into the `mods/` folder.
3. The logic runs on the logical server: a dedicated server only needs it server-side; for single-player / LAN, install it on the client (the integrated server will apply it as well).

### Build

```bash
./gradlew build
```

The artifact is `build/libs/advancement_copy-1.0.jar`.

### Notes

- No configuration, no new commands or items.
- Syncing is triggered by vanilla `PlayerAdvancementTracker#grantCriterion`, so the copy happens within the same tick the advancement completes — no polling involved.

---

## License / 许可证

All-Rights-Reserved
