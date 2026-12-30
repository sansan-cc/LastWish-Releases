# 常见问题 · FAQ

[中文首页](README.md) · [English home](README_EN.md) · [安装 / Install](INSTALL.md) · [服主配置 / Server settings](CONFIG.md)

## 游玩与排障

### 下载的压缩包里为什么没有模组？

在本仓库的 **Releases → v0.15.1-beta.1 → Assets** 中下载 `LastWish-0.15.1-mc26.3.jar`。GitHub 自动生成的压缩包只含发行资料。安装后用 `/lastwish version` 核对版本，显示 `0.15.1` 即为这一版的内部版本号。

### 原版玩家能走到哪里，能看到图里的龙吗？

先用 `/lastwish mode` 检查自己的模式。默认配置下，原版客户端可参观月泊渡。要参战，请安装与服务器相同的 JAR，或请服主[开放混合远征](CONFIG.md)。每个世界同时支持一支 1–6 人队伍，访客不占名额。原版玩家即使获准参战，也会看到替代模型。留意粒子范围和个人首领栏的提示，尤其是衔月的噬咬预警。

### 为什么角色说话听不懂？错过字幕还能回看吗？

角色使用短拟声，台词含义看中文字幕。完整端可在游戏声音设置里调节语音音量。原版玩家获准参战后会收到私人文字消息。队友听到的低语可能不同，解谜时请以战斗提示和报点为准。

在王庭输入 `/lastwish story` 回顾本轮最近完成的章节。加编号可回看已解锁的部分。序章为 0，第一至四幕为 1–4，第五幕的上、下层分别为 5 和 6，终幕为 7。回顾只显示文字，不会重复发奖。已通关的 0.15.0 存档升级后可直接用 `/lastwish story 7` 补读。

### 只在客户端安装，为什么联机时没有内容？

打开单人存档即可完整游玩。连接未安装《最后一愿》的外部服务器时，模组自动休眠，设置里仍会保留快捷键。

### 怎么找到第一座遗迹，拿到信物后又该做什么？

用开启「生成结构」的普通生存世界，在主世界输入 `/lastwish hint echo`，按提示寻找回声石窟。旧档世界边界过小或地形已经大范围生成时，可能找不到合适的位置。击败鸣石兽后，走过王城之门前的白虹桥，在左手边悬钟坛的悬浮图标下，对准金纹中心丢下回音石。每种信物全服只计一次。

### 宝箱空了，能不能靠重战刷新？

每座主世界遗迹有一个补给箱，另有 50% 概率出现一个秘藏箱。箱内物品全服共享，各箱独立计时。本轮首次打开后，过 **10 个主世界日**，下一次打开时新物资会替换余下物品。再次开箱、重战首领或重启服务器都不会重置计时。

### 独行和组队有什么区别？

独行时按提示依次完成机关，每场开始有两次自动复苏，倒地 3 秒后起身。组队时各人可能看到不同提示。队友倒地后，在 30 秒内靠近至 3 格，连续潜行 1.5 秒即可救起。

| 想做的事 | 远征队成员可用的操作 |
| --- | --- |
| 查看航图和下一步 | 按住 **N** 或输入 `/lastwish atlas`，用 `/lastwish raid` 查打法 |
| 报出自己看到的线索 | 按 **V** 或输入 `/lastwish call` |
| 追上队伍或返回主世界 | 非战斗时用 `/lastwish catchup` 归队，用 `/lastwish leave` 返航 |

默认快捷键需要完整客户端。原版玩家获准参战后可使用表中指令。

### 打完蚀月之瞳，为什么还显示完成了 4 幕？

蚀月井分上下两层，两层各有存档点和奖励。打完上层后，沿桥进入蚀月幻境，继续前往井底。击败下层的衔月才算完成第五幕。升级后从旧副本回到月泊渡的玩家，可用 `/lastwish raid` 查进度。

### 潮弦弩为什么带回主世界就不能用了？

潮弦弩只在王庭内生效，按住使用键即可连射光矢。想在主世界连射，可以给普通弩附上「连弩」。通关奖励「衔月轮」也能带回主世界使用。领取王庭奖励时如果背包已满，腾出空格后稍等片刻，系统会自动补发。

### 通关后想补收集，必须重打吗？

在王庭内用 `/lastwish chart` 查看 15 张绘签的收集进度。通关后执行 `/lastwish chart 7` 可回访第 7 张附近的支路，数字可换成 1–15。每找齐 5 张提升一阶星图祝福，右键绘签或用 `/lastwish chart bless` 激活。想重打六幕时，请当前远征队所有成员在一分钟内各输入一次 `/lastwish reset`。

## Playing and troubleshooting

### Why is there no mod in the ZIP?

In this repository's **Releases → v0.15.1-beta.1 → Assets**, download `LastWish-0.15.1-mc26.3.jar`. GitHub's automatic archives contain release materials only. The mod reports its internal version as `0.15.1` in `/lastwish version`.

### Why am I stuck at the harbor? Why does the dragon look different?

Check `/lastwish mode`. By default, vanilla clients can visit the harbor. To join the expedition, install the same JAR as the server or ask your host to [enable mixed parties](CONFIG.md). Each world supports one party of 1–6 players at a time. Visitors take no slots. Even with expedition access, vanilla clients see substitute models. Follow the particle boundaries and your private boss bar, especially during Xianyue's bite.

### What language do the characters speak? Can I replay a line?

The characters use nonverbal sounds with Chinese subtitles. Full clients can adjust the Voice volume. Vanilla players admitted to the expedition receive private text messages. Teammates may hear different whispers. Follow combat prompts and callouts during puzzles.

In the Court, use `/lastwish story` for the last chapter completed on this run. Add a number to read an unlocked chapter. Use 0 for the prologue, 1–4 for the first four acts, 5 and 6 for the two floors of Act V, and 7 for the finale. A recap displays text and grants no additional rewards. A completed 0.15.0 save can access `/lastwish story 7` after upgrading.

### Why is my client mod inactive online?

Local single-player worlds have full features. On an external server without the mod, the mod stays dormant. Key bindings remain visible in settings.

### How do I find my first ruin and offer the token?

Use a standard Survival world with structures enabled. Run `/lastwish hint echo` in the Overworld to find the cavern. A tight border or extensive pregeneration can leave older worlds without a suitable site. Defeat the Resonant Ram, cross the white bridge to the royal gate and look left for the bell altar. Drop the token on the gold pattern below the floating icon. Each distinct token counts once for the whole server.

### Do rematches refill empty chests?

Each Overworld ruin has one supply chest and a 50% chance of a hidden cache. All players share the contents. Each chest runs its own timer. Once **10 Overworld days** have passed since the first opening of a cycle, the next opening replaces anything left inside. Reopening, rematches and restarts leave the timer running.

### What changes when I play solo?

Complete the puzzle steps in sequence. Each encounter starts with two automatic revivals, each taking three seconds. In a party, players may see different clues. To revive a teammate within 30 seconds, crouch within three blocks of them for 1.5 seconds.

| Goal | Actions for expedition members |
| --- | --- |
| Find the route or current objective | Hold **N** or run `/lastwish atlas`. Use `/lastwish raid` for encounter instructions |
| Share your clue | Press **V** or run `/lastwish call` |
| Rejoin the party or return home | Use `/lastwish catchup` between encounters or `/lastwish leave` to return to the Overworld |

Key bindings require a full client. Admitted vanilla players can use the commands above. Many in-game instructions are in Chinese.

### Why do I still have four completed acts after defeating the Eclipse Eye?

The two floors of the well have separate checkpoints and rewards. Take the hidden crossing on the next bridge and descend into the well. Defeat Xianyue on the lower floor to complete Act V. If an upgrade brought you back to the harbor, check `/lastwish raid` for your saved progress.

### Why did my Tide Arbalest stop working in the Overworld?

The Tide Arbalest fires while you hold the use button inside the Court. For rapid fire in the Overworld, try the Repeater enchantment on an ordinary crossbow. The Mooncoil Ring earned at the end of the expedition also works in the Overworld. If your inventory was full at payout, free a slot and wait a moment for automatic delivery.

### Do I have to restart to collect missed charts?

Use `/lastwish chart` in the Court to see your collection. After completing all six acts, run `/lastwish chart 7` to revisit the path near chart 7. Choose any number from 1 to 15. Every five charts improve your blessing. Use a chart or run `/lastwish chart bless` to activate it. To restart the expedition after finishing, have every current party member run `/lastwish reset` within one minute.
