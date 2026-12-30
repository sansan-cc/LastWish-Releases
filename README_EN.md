# 最后一愿

**0.15.1 Beta 1** · Minecraft Java Edition 26.3 · Fabric · Solo or co-op for up to six players

[简体中文](README.md) · [Installation and world upgrades](INSTALL.md) · [Server settings](CONFIG.md) · [FAQ](FAQ.md) · [Changelog](CHANGELOG.md)

> “My orders end here. If you hear my voice again, don’t trust it.” — The Queen

[Download JAR](https://github.com/sansan-cc/LastWish-Releases/releases/download/v0.15.1-beta.1/LastWish-0.15.1-mc26.3.jar) · [Release & checksums](https://github.com/sansan-cc/LastWish-Releases/releases/tag/v0.15.1-beta.1) · [17-second gameplay preview](https://github.com/sansan-cc/LastWish-Releases/releases/download/v0.15.1-beta.1/LastWish-0.15.1-Preview.mp4) · [Send feedback](https://github.com/sansan-cc/LastWish-Releases/issues/new/choose)

![Full-body model of Xianyue, the Wish-Eater](screenshots/dragon.jpg)

The Queen sends you to rescue two priestesses and slay **Xianyue**, the dragon who granted her wish. In the first courtyard, you hear her voice again. This time she orders you to kill the priestess you came to save.

最后一愿 is a survival adventure that starts in five Overworld ruins. Bring the tokens home, open the royal gate and cross into the **Sunken Moon Court**. Every encounter has a solo route. **Many in-game clues and callouts are in Chinese.** The Chinese place names below match the in-game map.

**Download** `LastWish-0.15.1-mc26.3.jar` from this repository's **Releases → v0.15.1-beta.1 → Assets**. [Check the file and back up your world](INSTALL.md). For this beta, use a new world or an isolated copy.

## Who did you hear?

![The Queen’s orders appear below the center of the screen at the landing](screenshots/subtitles.png)

On a full client, eight nonverbal voice clips convey the identities and emotions of six characters. Read their lines in Chinese subtitles. Deep in the well, ask a teammate whose voice they heard. Solo players can hear both whispers too. Combat cues remain separate from the dialogue.

Use `/lastwish story` in the Court to read the last chapter you completed on this run. Use `/lastwish story 0` for the Queen’s orders. **The story and dialogue are still in development during this beta.** Update modded clients and the server together. Worlds from 0.15.0 keep their existing Court.

## Six acts in the Sunken Moon Court

![The reflecting pools of 镜水庭, the first encounter](screenshots/court.jpg)

**I · 镜水庭**　Call out the directions you see and light the plates of Miko, Keeper of Mirrors. Follow the gold trail past the colored plate to the archway. Stand together in the circle beneath it for a full second before the outer ring closes.

**II · 咏叹塔**　When Seran pauses for breath, take turns crouching on the notes to restore the score. Redirect three beams of light to help her reclaim her voice. Traveling alone? Tune them one at a time.

![The broken span at 断冠桥, guarded by Jaro](screenshots/bridge.jpg)

**III · 断冠桥**　Carry a moon shard too long and you'll turn to stone. Pass it to a teammate at the center of the bridge and bait Jaro, City Bearer, into striking a pier. When the red circle locks, scatter. The impact shatters his shoulder crystal.

**IV · 三相秘库**　Your teammate at the mirror needs a clue. Defeat the guards and spot the sigil missing from the mirrors. Pick up the seal on the matching outer plate and bring it back to the center of the vault.

**V · 蚀月井**　Break the formation around the Eclipse Eye to open the way down. Deep in the well, the party splits between the pillars and a reflection inside the dragon's heart. Trade clues about pillars and glowing eyes, dodge Xianyue's bite and return to purify the seals.

**VI · 归心廊**　Eight beacons guide you home. When the next runner takes the dragon heart, you slip into a chamber beneath the bridge. Crouch in the gold ring and break the seal to buy the runner **15 extra seconds**.

Three hidden crossings lie between the islands. Signal the other boat across the water, race to cool an overheating mirror and watch for a reflection that reverses your next note. Away from the main path, **15 Cloudsea Charts** await across eight islands and seven bridges.

*The three scenery shots were staged in 0.15.0 with the HUD hidden. The subtitle screenshot and video come from a 0.15.1 test world. The preview uses staged camera moves and a remix of in-game voice clips. Custom models require the mod on your client.*

## Your first night

Wherever you install the mod, use **Fabric Loader 0.20.1+ and Java 25+**. Place the same JAR in each instance's `mods/` folder. Fabric API and the required Polymer components are bundled.

| Setup | What to expect |
| --- | --- |
| Single-player | A local installation gives you the full expedition. The mod stays dormant on external servers without the mod |
| Server and players install the mod | Custom models, equipment art, voice effects, subtitles and combat cues. Hold **N** for the map and press **V** to share a clue |
| Server alone installs the mod | By default, vanilla 26.3 clients can explore ruins, fight Overworld bosses, open chests, forge gear and visit the harbor. Hosts can [change `raidAccess` from `FULL_CLIENT_REQUIRED` to `OPEN`](CONFIG.md) to allow all six acts. Vanilla players see substitute models and receive dialogue in private Chinese messages |

Create a Survival world on Normal difficulty with structures enabled. In the Overworld, check `/lastwish mode` and use `/lastwish hint echo` to find the first ruin. Defeat the guardian and drop its token on the gold pattern at the bell altar by the royal gate. Once all five altars are lit, step through the cyan ring.

Before you leave a ruin, look for its chests. Tempering Wax repairs the gear in your other hand and Starlit Dew can clear Poison. Archers can hunt for enchanted books at Starfall Observatory. Repeater reloads and fires a crossbow while you hold the use button. Cloudpiercer increases bow damage. Ruin and epic enchantments can reach **level IV**.

Want to try an encounter first? Players with command permission can use `/lastwish trial` in the Overworld and claim test gear with `/lastwish kit` after admission. Inside the Court, use `/lastwish raid` for your next objective.

## Playtest the beta

Our first **14-day** feedback round aims to hear from **10–20 players and 2–3 independent test servers**. Download the beta and try it at your own pace. Hosts are welcome to run an isolated test instance.

- For crashes, disconnects, blocked progress or missing rewards, choose **Issues → New issue → Bug report** and include your location in the game, party size and steps.
- For voice effects, subtitles, story, visuals, difficulty or guidance, choose **Playtest feedback**. Which clue saved your party? Which attack caught you despite the warning?

Issues are public. Redact names, addresses, chat, account details and local paths. Keep complete logs and world saves private.

最后一愿 is an unofficial, closed-source Minecraft mod developed with AI assistance. The compiled JAR is distributed via Releases. This repository hosts release materials and feedback. [Third-party notices](THIRD_PARTY.md)
