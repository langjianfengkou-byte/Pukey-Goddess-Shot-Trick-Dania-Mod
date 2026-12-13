# Dania Character & Japanese Voice Mod for PUKEY GODDESS SHOT TRICK

**[Download the Windows installer · v0.9.4 beta · 318 MiB](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.4/Dania-Mod-v0.9.4-win.zip)**　|　[Release notes and SHA-256](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/tag/v0.9.4)

An unofficial fan mod for the Steam edition of **PUKEY GODDESS SHOT TRICK**. Play against Dania at the bar with new character art, cards and animated scenes. Install the visuals and Japanese voice pack together or separately.

| Module | Contents |
| --- | --- |
| Dania visuals | 255 texture slots and 61 video segments, including card art and character actions |
| Dialogue | 24 mouth shapes and placement corrections, installed with the visuals |
| Japanese voice | 709 dialogue lines and reactions |

The opening, standalone coins and player videos keep their original appearance. The game is sold separately. This beta targets **Windows 10/11**, **.NET Framework 4.8** and **Steam App 4150720, build 27263398**. Other builds have not been verified.

### Install

1. Save and close the game. Download **Dania-Mod-v0.9.4-win.zip** from [Releases](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/tag/v0.9.4). GitHub's automatic source archives do not include the installer.
2. Extract the entire ZIP. Keep `资源.dsh` next to `达妮娅替换工具.exe`. The installer is unsigned and uses a Chinese interface.
3. Open the installer. Enter the folder containing `PUKEY_GODDESS_SHOT_TRICK.exe` or use **浏览** (Browse). Click **检查** (Check).
4. Select the desired modules, then **一键替换** (Install). Wait for verification to finish. Start from Steam and choose Japanese in the game's voice settings to hear the voice pack.

### Disable or recover

Close the game and use **停用所选** (Disable selected). The tool moves those files into a dated `DSH-已停用-…` folder under the game root. To enable them again, use **一键替换**. If installation was interrupted, reopen the installer, select the same folder and click **恢复中断** (Recover) before launching.

The installer checks the game build and conflicting files before writing. If checks fail, stop and check the game version or other mods. Keep the installation records until you have verified the result.

---

## 双相酒馆 · 达妮娅角色与日语换声 MOD

**[下载 Windows 安装包](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.4/Dania-Mod-v0.9.4-win.zip)**　|　[版本说明与校验文件](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/tag/v0.9.4)

非官方测试版，需已安装 Steam 游戏本体，适配构建 **27263398**。画面和日语换声可分别勾选，口型修正随画面安装。片头、独立硬币和玩家影片保留原版。

1. 保存进度并退出游戏。完整解压 **Dania-Mod-v0.9.4-win.zip**，将「资源.dsh」和「达妮娅替换工具.exe」放在同一目录。
2. 打开工具，手填或浏览选择含 `PUKEY_GODDESS_SHOT_TRICK.exe` 的游戏根目录。点「检查」，勾选模块后点「一键替换」。
3. 校验成功后从 Steam 启动。使用换声包时请在游戏中选择日语语音。
4. 需要停用时，退出游戏后点「停用所选」。安装意外中断时，选择相同目录，先点「恢复中断」。版本不符或检测到冲突时，请先核对提示。

工具未签名。可在下载目录中用 PowerShell 核对压缩包，结果应与 [SHA256SUMS.txt](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.4/SHA256SUMS.txt) 第一列相同。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Dania-Mod-v0.9.4-win.zip
```

