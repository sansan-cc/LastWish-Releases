# 安装与存档升级 · Installation and world upgrades

[中文首页](README.md) · [English home](README_EN.md) · [服主配置 / Server settings](CONFIG.md) · [常见问题 / FAQ](FAQ.md)

**《最后一愿》0.15.1 Beta 1** · Minecraft Java Edition 26.3 · Fabric Loader 0.20.1+ · Java 25+

[下载 · Download `LastWish-0.15.1-mc26.3.jar`](https://github.com/sansan-cc/LastWish-Releases/releases/download/v0.15.1-beta.1/LastWish-0.15.1-mc26.3.jar)

**SHA-256**

```text
fd4c0355da15ed96f87486b8b0b8fd8bdd6a2bdb567de91739d69cc1ed181615
```

## 新建测试世界

1. 到本仓库的 **Releases**，找到标签 `v0.15.1-beta.1`。展开 **Assets**，下载上方的 JAR。页面自动生成的仓库压缩包里只有发行资料。
2. 确认要安装的一端使用 Java 25 或更新版本、Minecraft Java 版 26.3 和 Fabric Loader 0.20.1 或更新版本。退出游戏或关服，把 JAR 原样放入该实例的 `mods/` 文件夹。所需的 Fabric API 和 Polymer 组件已内置，无需解压或另装资源包。
3. 单人游玩只装在本地。联机推荐服务器和参战玩家使用同一份文件。只装服务器时，原版客户端默认可探索主世界和参观月泊渡。服主可[开放混合远征](CONFIG.md)。其他模组可能另有客户端要求。
4. 启动普通难度生存世界，开启「生成结构」。输入 `/lastwish version` 核对内部版本 `0.15.1`，再用 `/lastwish mode` 检查自己的模式和远征权限。
5. 从主世界输入 `/lastwish hint echo`，跟随线索寻找回声石窟。若只想体验副本，有指令权限的玩家可从主世界输入 `/lastwish trial` 进入王庭，获准参战后输入 `/lastwish kit` 领取试玩装备。试玩入口不改变主世界开门进度。

## 从旧版升级

**本次为预发行版。优先使用新世界。需要沿用进度时，请在旧档的独立副本上升级。**

1. 先正常保存并停服，单人游戏退出世界。将完整世界目录（所有维度、玩家数据、进度、数据包）、`mods/`、`config/` 和启动参数单独备份。核对备份能还原，再准备测试副本。
2. 在副本中移出旧版《最后一愿》、独立 Server 版和旧演示数据包。放入一份新 JAR，已装 0.15.0 的客户端必须同步更新到 0.15.1 并重启，原版玩家可以继续使用原版 26.3。保留世界目录内的旧副本维度和玩家数据。
3. 检查 `config/lastwish.json`。若原版客户端也要继续参加远征，请在测试服上先设好 `raidAccess` 为 `OPEN`，并核对[其余准入设置](CONFIG.md)。
4. 从 0.15.0 升级时保留王庭地形和原有角色位置，无需重新生成。若从更早版本的旧城迁移，上次在旧副本下线、仍可进入王庭的玩家，重新登录后会落在月泊渡。原远征进度保留，获准参战的成员可在非战斗时输入 `/lastwish catchup` 归队。用 `/lastwish leave` 返航。请核对开门进度、背包、绘签、队伍存档点和返航位置。
5. 如果需要回退，先关服或退出游戏，把世界、模组、配置和启动参数整套还原到升级前。直接移除模组或降级后打开已升级的存档可能损坏数据。

## Start a test world

1. In this repository's **Releases**, find `v0.15.1-beta.1` and download the JAR above from **Assets**. GitHub's automatic repository archives contain the release documentation.
2. Every installation needs Java 25 or later, Minecraft Java Edition 26.3 and Fabric Loader 0.20.1 or later. Close the game or stop the server and place the intact JAR in that instance's `mods/` directory. It includes Fabric API and the required Polymer components. No separate resource pack is needed.
3. Install locally for single-player. For full multiplayer features, use the same file on the server and each participating client. By default, vanilla clients can explore the Overworld and visit the harbor. Hosts can [enable mixed expeditions](CONFIG.md). Other mods may have additional client requirements.
4. Start a Survival world on Normal difficulty with structures enabled. Use `/lastwish version` to confirm the internal version `0.15.1`. Run `/lastwish mode` to check your mode and access.
5. Run `/lastwish hint echo` in the Overworld to find the first ruin. In a test world, players with command permission can enter the Court from the Overworld via `/lastwish trial` and use `/lastwish kit` for equipment after admission. This shortcut preserves gate progress.

## Upgrade an existing world

**For this beta, start fresh or upgrade an isolated copy.**

1. Save and stop the server, or exit your single-player world. Back up the entire world directory, including all dimensions, player data, advancements and data packs. Include `mods/`, `config/` and launch settings. Verify that you can restore the backup before upgrading a separate copy.
2. Remove older JARs of this mod, the standalone Server edition and any old demo data packs from the test instance. Add one new JAR. Clients running 0.15.0 must update to 0.15.1 as well and restart. Vanilla 26.3 clients can stay on vanilla. Keep the old dimension and player data in the save.
3. Check `config/lastwish.json`. If vanilla players need expedition access, set `raidAccess` to `OPEN` and [verify the other access settings](CONFIG.md) before they log in.
4. Upgrading from 0.15.0 preserves the Court and player positions. When migrating from earlier editions, players who logged out in the old dimension and still have access arrive at the new harbor. Expedition progress carries over. Admitted members can rejoin at a checkpoint with `/lastwish catchup` between encounters and return home with `/lastwish leave`. Check gate progress, inventories, charts, checkpoints and the return location.
5. To roll back, stop the server or close the game and restore the entire previous world, mods, settings and launch options together. Loading an upgraded save after a downgrade or removal can damage data.

## 核对下载文件 · Verify the download

在下载目录运行对应命令，将结果与本页顶部的 SHA-256 比对。Run the command for your system in the download directory and compare the result with the SHA-256 above.

**Windows PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 .\LastWish-0.15.1-mc26.3.jar
```

**macOS**

```sh
shasum -a 256 LastWish-0.15.1-mc26.3.jar
```

**Linux**

```sh
sha256sum LastWish-0.15.1-mc26.3.jar
```
