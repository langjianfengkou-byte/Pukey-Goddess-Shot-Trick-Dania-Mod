# Dania Character & Japanese Voice Mod for PUKEY GODDESS SHOT TRICK

**[Download the Windows installer · v0.9.5 beta · 97 included · 446 MiB](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.5/Dania-Mod-v0.9.5-win.zip)**　|　[Release notes and SHA-256](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/tag/v0.9.5)

An unofficial fan mod for the Steam edition of **PUKEY GODDESS SHOT TRICK**. Play against Dania at the bar with new character art, cards and animated scenes. Install the visuals and Japanese voice pack together or separately.

| Module | Contents |
| --- | --- |
| Dania visuals | 255 texture slots and 61 video segments, including card art and character actions |
| Dialogue | 24 mouth shapes and placement corrections, installed with the visuals |
| Japanese voice | 709 dialogue lines and reactions |
| 95 · Bar counter fix | Corrects finger and halo clipping, hair highlights and contour edges in two poses |
| 96 · Bell animation | Replaces the 060 card’s player animation with a 3.375-second clip based on seven poses |
| 97 · Visual polish | Adjusts bar-scene exposure and mouth shading, cleans up hand and hair edges, and reduces speckles in flat colours. Updates 107 textures and 51 clips in the base visuals. |

The opening, standalone coins and all other player videos keep their original appearance. The game is sold separately. This beta targets **Windows 10/11**, **.NET Framework 4.8** and **Steam App 4150720, build 27263398**. Other builds have not been verified.

### Install

1. Save and close the game. Download **Dania-Mod-v0.9.5-win.zip** from [Releases](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/tag/v0.9.5). GitHub's automatic source archives do not include the installer.
2. Extract the entire ZIP. Keep `资源.dsh` next to `达妮娅替换工具.exe`. The installer is unsigned and uses a Chinese interface.
3. Open the installer. Enter the folder containing `PUKEY_GODDESS_SHOT_TRICK.exe` or use **浏览** (Browse). Click **检查** (Check).
4. Select the desired modules, then **一键替换** (Install). Wait for verification to finish. Start from Steam and choose Japanese in the game's voice settings to hear the voice pack.

### Upgrade from an earlier build

**The version number and download link are unchanged.** If you downloaded v0.9.5 before module 97 appeared, download it again and extract it into a new folder. The current installer has a **97** checkbox. The archive SHA-256 starts with `4aa10a0f868a2bb5`.

- With v0.9.5 already installed, select only **97**, then **一键替换** (Install).
- With v0.9.4 installed, select **95**, **96** and **97**. The tool skips identical files.
- To undo this revision, select only **97** in the new installer and click **停用所选**. Disabling the base visuals turns off all three add-ons.

The fixes have been checked offline. The exact in-game visibility, timing and background key of the new scenes are still under test.

### Disable or recover

Close the game and use **停用所选** (Disable selected). The tool moves those files into a dated `DSH-已停用-…` folder under the game root. To enable them again, use **一键替换**. If installation was interrupted, reopen the installer, select the same folder and click **恢复中断** (Recover) before launching.

The installer checks the game build and conflicting files before writing. If checks fail, stop and check the game version or other mods. Keep the installation records until you have verified the result.

---

## 酒鬼女神的酒诡 · 达妮娅角色与日语换声 MOD

**[下载 Windows 安装包](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.5/Dania-Mod-v0.9.5-win.zip)**　|　[版本说明与校验文件](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/tag/v0.9.5)

非官方测试版，需已安装 Steam 游戏本体，适配构建 **27263398**。画面和日语换声可分别勾选，口型修正随画面安装。片头、独立硬币及其他玩家影片保留原版。

1. 保存进度并退出游戏。完整解压 **Dania-Mod-v0.9.5-win.zip**，将「资源.dsh」和「达妮娅替换工具.exe」放在同一目录。
2. 打开工具，手填或浏览选择含 `PUKEY_GODDESS_SHOT_TRICK.exe` 的游戏根目录。点「检查」，勾选模块后点「一键替换」。
3. 校验成功后从 Steam 启动。使用换声包时请在游戏中选择日语语音。
4. 需要停用时，退出游戏后点「停用所选」。安装意外中断时，选择相同目录，先点「恢复中断」。版本不符或检测到冲突时，请先核对提示。

### 从旧包升级

**版本号和下载链接不变。** 已下载过 v0.9.5 的用户请重新下载，解压到新目录。新版界面有 **97 号** 选项，压缩包 SHA-256 前 16 位为 `4aa10a0f868a2bb5`。

- 已安装上一包 v0.9.5 时，只勾选 **97 号**，点「一键替换」。要撤下本次精修，只勾选 **97 号**，点「停用所选」。
- **97 号**更新原有 107 张贴图与 51 段影片。压低吧台角色亮度，同步口型遮挡色，修正手指、发丝和动作里的残留白底，清理平涂杂色。

- 使用新版工具，从 v0.9.4 升级时请勾选 95、96、97 并点「一键替换」，同版文件自动跳过。
- **95 号**修正趴吧台动作的指尖与星环截断、发丝泛白和边缘锯齿。**96 号**为「错乱之钟」出牌动画。离线检查通过，实机显示和节拍待验证。
- 如铃铛异常，请只勾选 96 后点「停用所选」。要回退至 v0.9.4，只勾选 95、96、97 后停用。停用基础画面也会同时停用这三个模块。请使用精修版工具管理 97 号。

工具未签名。可在下载目录中用 PowerShell 核对压缩包，结果应与 [SHA256SUMS.txt](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.5/SHA256SUMS.txt) 第一列相同。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Dania-Mod-v0.9.5-win.zip
```

