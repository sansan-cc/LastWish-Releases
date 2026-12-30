# 服主配置 · Server settings

[中文首页](README.md) · [English home](README_EN.md) · [安装和备份 / Installation](INSTALL.md)

## 默认配置 · Defaults

首次启动后检查 `config/lastwish.json`。缺省字段沿用默认值，枚举值使用大写。Edit this file after first launch. Use uppercase enum values. Omitted fields use their defaults.

```json
{
  "clientPolicy": "OPTIONAL",
  "raidAccess": "FULL_CLIENT_REQUIRED",
  "allowVanillaOverworld": true,
  "allowVanillaHarbor": true,
  "allowVanillaTrading": true,
  "allowCompatibleVersions": true,
  "showClientRecommendation": true,
  "vanillaParticleQuality": "BALANCED",
  "maxRaidPlayers": 6,
  "downloadUrl": ""
}
```

## 谁能进入王庭

下表每行均从默认配置开始。老服已有自定义设置时，请先检查 `clientPolicy` 和 `allowVanillaOverworld`。只要前者为 `REQUIRED` 或后者为 `false`，原版客户端就无法新登录。

| 目标 | 设置 |
| --- | --- |
| 原版玩家探索主世界、参观月泊渡，完整端参加六幕远征 | 保留默认设置 |
| 原版玩家与完整端共同远征 | 仅把 `raidAccess` 改成 `OPEN`，保留 `clientPolicy` 为 `OPTIONAL`、`allowVanillaOverworld` 为 `true`。远征会经过港口 |
| 原版玩家仅限主世界 | 把 `raidAccess` 改为 `NO_VANILLA` |
| 仅允许完整端登录 | 把 `clientPolicy` 改为 `REQUIRED` |
| 减少参战席位 | 将 `maxRaidPlayers` 设为 1 到 6 的整数。每个世界同一时间一队，访客不占席位 |

开放六幕远征后，原版玩家通过私人消息阅读剧情，可在王庭内用 `/lastwish story` 回顾。专用字幕面板和角色拟声需要完整客户端。

**在战斗结束后修改准入规则或人数。** 收紧限制可能让部分成员返航。三级及以上管理员执行 `/lastwish reload`，再用 `/lastwish config` 核实设置，用 `/lastwish clients` 检查在线玩家模式。玩家可用 `/lastwish mode` 自查。登录规则在下次连接时检查。

- 当 `raidAccess` 为 `FULL_CLIENT_REQUIRED` 时，关闭 `allowVanillaHarbor` 可限制原版玩家参观月泊渡。
- 关闭 `allowVanillaTrading` 会限制原版玩家拆书、残页和碎片兑换。普通掉落和村民交易照常。
- `vanillaParticleQuality` 可选 `LOW`、`BALANCED` 或 `HIGH`。较低设置减少预警的装饰粒子，伤害范围保持一致。
- 关闭 `showClientRecommendation` 可取消自动提示。玩家仍能用 `/lastwish client` 查阅安装信息。若填写 `downloadUrl`，请使用可信的 HTTPS 发布页，游戏仅展示链接。
- 关闭 `allowCompatibleVersions` 要求完整端版本完全一致。开启时，跨补丁兼容仅限双方允许且协议、功能、内容和注册表编号都匹配的 0.15.x 版本。0.15.1 新增字幕通道和声音资源，0.15.0 完整端无法连接本版服务器。建议全队使用同一个 JAR。

重载失败时保留当前配置。若启动时文件无效，则沿用默认设置并保留原文件。先检查是否出现了未知字段、重复字段或引号包住的布尔值。

## Who can enter the Court

Each example starts from the defaults above. If you have custom settings, check `clientPolicy` and `allowVanillaOverworld` first. Vanilla logins are blocked when the former is `REQUIRED` or the latter is `false`.

| Goal | Setting |
| --- | --- |
| Vanilla visitors explore the Overworld and harbor, full clients join all six acts | Keep the defaults |
| Mixed expeditions | Set `raidAccess` to `OPEN`. Leave `clientPolicy` at `OPTIONAL` and `allowVanillaOverworld` at `true`. Expeditions pass through the harbor |
| Vanilla access to the Overworld only | Set `raidAccess` to `NO_VANILLA` |
| Full clients only | Set `clientPolicy` to `REQUIRED` |
| Smaller party | Set `maxRaidPlayers` to an integer from 1 to 6. A world supports one party at a time. Visitors use no slots |

Vanilla players admitted to the expedition receive dialogue in private messages and can review it with `/lastwish story` in the Court. The dedicated subtitle panel and character sounds require the client mod.

**Change access and party size between encounters.** Tighter limits may send players back to the Overworld. Admins with permission level 3 or higher can run `/lastwish reload`, then `/lastwish config` to verify the active settings. Use `/lastwish clients` to check online players' modes. Players can check their own with `/lastwish mode`. Login rules apply on the next connection.

- With `FULL_CLIENT_REQUIRED`, disable `allowVanillaHarbor` to block vanilla harbor visits.
- Disable `allowVanillaTrading` to restrict book dismantling and page or shard exchanges for vanilla clients. Normal drops and villager trades remain available.
- `vanillaParticleQuality` accepts `LOW`, `BALANCED` or `HIGH`. Lower settings reduce decorative particles while retaining attack boundaries.
- Disable `showClientRecommendation` to turn off automatic prompts. Players can still run `/lastwish client`. Leave `downloadUrl` empty or supply a trusted HTTPS release page. The player chooses whether to download.
- Disable `allowCompatibleVersions` to require identical versions. Cross-patch support requires both sides to opt in and use a 0.15.x build with matching protocol, features, content and registry IDs. The new caption channel and sound assets make 0.15.0 modded clients incompatible with a 0.15.1 server. Use the same JAR across the party whenever possible.

If a reload fails, the previous settings remain active. Starting with an invalid config keeps the file and applies defaults. Check for unknown or duplicate fields and booleans enclosed in quotation marks.
