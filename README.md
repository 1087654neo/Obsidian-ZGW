# Obsidian & Crimson | ZGW Suits, Orbs & the Gloom Core
## 曜黑与绯红 · ZGW 胶衣、变装胶球与瘴气核心

**Windows x64 · TotK 1.4.3 · Recomp 0.5.3+63570a36 · ZGW required · EN / 简体中文**

**Mature themes** — Latex outfits, restraints, forced outfit changes, restricted movement and struggle sounds. Please check the gameplay notes before installing.

[**Download EN / 下载中文版**](https://github.com/1087654neo/Obsidian-ZGW/releases/latest) · [简体中文说明](#下载前请确认) · [Installation and updates](#installation-and-updates)

### Before you download

You need your own working **ZGW - Tears of Ecstasy** native-flat installation. The tested export is marked 1.0.8 and its runtime plugin reports 1.1.0. Load a save in ZGW first. Keep the matching build-kit, build-cache, game files and shader cache. Allow at least 5 GB free. This release supports the specified Windows build only. Switch, emulators, stock Recomp and other builds are unsupported.

Download **one** file. Choose **EN** for US or UK English, or **ZH** for Simplified Chinese. Both include all features and share item IDs and chest flags. The game and ZGW are separate requirements.

### What changes in Hyrule

Find two new chests near the beds in Lookout Landing’s Emergency Shelter. Each holds a full outfit with a contrasting hood, monoglove, high ponytail and moving bells. The hood and audio share a two-second cycle. While riding, the upper body and glove move together and the legs retain their riding pose.

- **Escape in 20 presses.** An intact suit equips automatically after the current event. Walk slowly with the left stick, click it to crouch and look around with the right stick. Other gameplay buttons count toward escape. Release before pressing again. Holding counts once. Climbing is disabled. Your previous gear returns when the final motion ends.
- **Watch your hearts.** After 60 seconds, you lose a quarter heart every four seconds until you escape, unless the Gloom Core has awakened. Each escape leaves a torn suit in Materials.
- **Watch enemy throws.** Bokoblins, Boss Bokoblins and Moblins can throw colored orbs. Block direct hits and avoid the patches they leave on the ground.
- **Talk to Mubs.** Trade 30 torn suits in any color combination to unlock the nearby chest. Use the reusable Wardrobe Orb from Materials with A to receive a random suit. Ask about the Legendary Gloom Core for a separate quest without a map marker. Carry the core and accumulate two hours in either suit to awaken it. It grants four rechargeable Gloom Guard hearts. Wearing a suit also grants lightning immunity and turns periodic damage into healing.

### Installation and updates

1. Before updating, escape, equip normal gear and save. If a legacy version stores torn suits in Key Items, sell those first using that version. Keep torn suits in Materials.
2. Close the game. Back up the entire `runtime\profile\save` folder. Move old `Obsidian` and `ObsidianBokoText` folders out of `runtime\mods`. Disable BokoCombat. Repeat this clean install when switching languages.
3. Extract one ZIP into `runtime\mods`. Check that the launcher is exactly `runtime\mods\Obsidian\Start-Obsidian.cmd`. Enable Obsidian and ZGW, with Obsidian taking priority.
4. **Run Start-Obsidian.cmd every time.** First launch verifies local assets, uses the matching kit’s Python 3.14, zstd 1.5.7 and LLVM, then creates the overlay, Veil.exe and a separate shader cache locally. Wait for setup to finish. The original executable skips essential gameplay logic.
5. If verification fails, check the build and folder names. Other mods editing the player, enemies, Lookout Landing, dialogue, equipment or save definitions may conflict. First-time shader compilation can briefly hide a material. To uninstall, close the game, move Obsidian out of mods, return to the original launcher and restore the pre-install save.

### RideFit update

Closer fit at both underarms, improved mounted struggle performance, a moving glove tip and a fix for drifting attachments. Also includes smoother hood looping, quieter bells, restored Ascend confirmation after escape and bilingual text wrapping.

### Credits and references

I supplied the design, Cobalt v8 and Onyx projects, hood audio, visual direction and playtesting. I photographed some of the outfit references myself. Others were publicly viewable images online, including Stockroom Arm Binder photos used to study strap placement. Reference photos are not included. OpenAI Codex assisted with programming, modeling, animation, writing and tests. Thanks to the ZGW creators for the required base mod, the TotK Recomp team for the framework and Nintendo for the original game. This is an independent, unofficial add-on.

---

### 下载前请确认

**成人主题提示**　包含胶衣、束缚、强制换装、行动受限及挣扎音效。

请先自行安装 **ZGW - Tears of Ecstasy**，确认能正常读档。仅支持 Windows x64、游戏 1.4.3 和基于 TotK Recomp 0.5.3+63570a36 的匹配版 ZGW native-flat 环境。测试所用导出包标记为 1.0.8，运行时插件报告 1.1.0。请保留 build-kit、build-cache、游戏数据和着色器缓存，预留至少 5 GB。游戏本体和 ZGW 均需自备。当前版本不支持 Switch、模拟器、原版 Recomp 或其他构建。

**两个完整包只选一个。** 简体中文用 ZH，美式或英式英语用 EN。两包共用道具编号和宝箱记录，不能同时安装。

### 从监视堡垒开始

避难壕开放后，到床铺附近寻找两个 ZGW 宝箱。曜黑和绯红两套胶衣配有撞色头套、单手套、高马尾和随动作摆动的铃铛。头套与音效同步循环。骑乘时上身和手套一起摆动，双腿保持骑姿。

- **挣脱需要 20 次有效按键。** 完整胶衣入包后会在当前事件结束时自动穿上。左摇杆慢走，按下左摇杆蹲伏，右摇杆转动视角。其他操作键触发挣扎，按住只算一次，松开再按才会继续计数。穿戴期间无法攀爬。最后一次动作结束后恢复原装备，材料栏增加一件同色损坏胶衣。
- **注意生命值。** 核心未激活时，穿戴满 60 秒后开始扣除四分之一颗心，此后每 4 秒扣一次，直至挣脱。
- **留意怪物投掷的胶球。** 波克布林、首领波克布林和莫力布林都可能投球。成功格挡可防止直接命中换装，也要避开胶球落地留下的污染区。
- **找杂货摊商人。** 两色损坏胶衣合计 30 件可解锁摊旁宝箱。退出手持模式，在材料栏选中变装胶球按 A，即可随机获得一种颜色的胶衣，球可重复使用。另有无地图标记的迷你挑战「传说中的瘴气核心」。取得核心后，累计穿戴两小时可激活四格可充能的瘴气防护。穿着胶衣时还可防雷，原先的周期扣血变成回血。

### 安装、升级与卸载

1. 升级前先挣脱、换回普通装备并存档。若旧版损坏胶衣位于重要物品栏，请先在旧版出售。材料栏里的可以保留。
2. 退出游戏，完整备份 `runtime\profile\save`。将旧的 `Obsidian`、`ObsidianBokoText` 移出 `runtime\mods`，停用 BokoCombat。切换语言也须先移出旧目录。
3. 将一个压缩包解压到 `runtime\mods`。检查路径为 `runtime\mods\Obsidian\Start-Obsidian.cmd`，避免多套一层目录。启用 Obsidian 和 ZGW，让 Obsidian 优先加载。
4. **每次都用 Start-Obsidian.cmd 启动。** 首次会校验本地文件，调用匹配工具包中的 Python 3.14、zstd 1.5.7 和 LLVM，生成模组文件、Veil.exe 与独立着色器缓存。请等待完成。直接运行原版程序会跳过关键玩法逻辑。
5. 校验失败先检查版本和目录名。修改玩家、敌人、监视堡垒、对话、装备或存档定义的模组可能冲突。首次编译着色器时局部材质可能短暂消失。卸载时退出游戏，将 Obsidian 移出 mods，恢复原启动方式和安装前的存档备份。

### 本次更新

收窄两色胶衣前后腋下间隙，优化骑乘挣扎性能，修复手套末端不动和部件漂移。包含头套循环、铃声音量、挣脱后通天术确认键和中英文文本换行修复。

### 制作与参考

本人提供创意、Cobalt v8 与 Onyx 工程、头套音频、造型指导和实机反馈。胶衣造型参考一部分由本人拍摄，另一部分来自网络公开图片，其中肩带走向参考了 Stockroom 的 Arm Binder 产品照片。发布包不含参考照片。OpenAI Codex 协助代码、建模、动作、文案和测试。感谢 ZGW 团队提供前置模组、TotK Recomp 团队提供重编译框架、Nintendo 制作原作。本模组为独立非官方作品。

---

### Verify your download / 校验下载文件

In PowerShell, open the folder containing the ZIP and run the command below. Compare the hash for your file with the matching entry.

在压缩包所在文件夹打开 PowerShell，运行下面的命令，按文件名核对 SHA-256。若数值不符，请重新下载。

```powershell
Get-FileHash -Algorithm SHA256 .\Obsidian-ZGW-1.4.3-RideFit-*.zip | Format-List Path, Hash
```

```text
520a84d17a639d54a34651e3559f4d2bede75a93806fa7a6c6ccc08243b6714a  Obsidian-ZGW-1.4.3-RideFit-ZH.zip
2695cd4a359e2f715ca99ed17095772ba8dd77d0d02ade1baa847dcaead0f30a  Obsidian-ZGW-1.4.3-RideFit-EN.zip
```

