# Dania Character & Japanese Voice Mod for PUKEY GODDESS SHOT TRICK

An unofficial Windows mod for the Steam game. Play against Dania at the bar with new character art, cards and animated scenes. Install the visuals and Japanese voice pack together or separately.

| Windows download | Edition | Release notes |
| --- | --- | --- |
| **[v0.9.5 · Download ZIP](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.5/Dania-Mod-v0.9.5-win.zip)** | White fringe and bell bug fixes · 345 MiB | [v0.9.5 and SHA-256](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/tag/v0.9.5) |
| **[v0.9.4 · Download ZIP](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.4/Dania-Mod-v0.9.4-win.zip)** | Original release · 318 MiB | [v0.9.4 and SHA-256](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/tag/v0.9.4) |

**Already installed the earlier HD build?** Save and close the game. Disable its extra modules 95, 96 and 97 using the matching old installer before installing either edition above. The current v0.9.5 installer displays **白边修复与铃铛修复版**. If you have an earlier v0.9.5, download the ZIP again from the same link.

### What is included

- Dania’s character art and cards across 255 texture slots and 62 video segments in v0.9.5 (61 in v0.9.4), with 24 mouth shapes and placement corrections.
- Optional Japanese voice pack with 709 lines and reactions.
- v0.9.5 updates 85 textures and 51 clips from the original v0.9.4, with the same playback timing. Card 060 features a redrawn hand with a wider wrist motion. The handle and bell now turn together around the same axis. Four transition frames smooth the swing, with more consistent color across the 81-frame clip (24 fps) in module 93. No extra module 96 is needed. Both editions retain the opening, standalone coins and other player videos.

### Install or upgrade

The game is sold separately. Both editions target **Steam App 4150720, build 27263398** on Windows 10/11 with .NET Framework 4.8. The installers are unsigned and use a Chinese interface.

1. Close the game. Download one ZIP from the table and extract it to a new folder. Keep `资源.dsh` beside `达妮娅替换工具.exe`. GitHub’s automatic source archives do not include the installer.
2. Run the installer and select the game folder containing `PUKEY_GODDESS_SHOT_TRICK.exe`. Click **检查** (Check).
3. Select visuals, Japanese voice or both. Click **一键替换** (Install). After verification, start the game in Steam. For voice replacement, choose Japanese in the game.
4. To upgrade from the original v0.9.4 or the earlier v0.9.5 edge or grip build, install the v0.9.5 visuals directly. Only module 93 changes. The installer skips matching files in 92 and 94.

Close the game before switching versions. Use **停用所选** (Disable selected) to disable the current visuals before reinstalling v0.9.4. For an interrupted operation use **恢复中断** (Recover) in the same installer. The new installer keeps recovery files in the same Steam library under `steamapps\DSH-备份\4150720`.

The new build passed offline file, video timing and isolated installation checks. In-game lighting, thin edges and playback remain to be verified.

---

## 酒鬼女神的酒诡 · 达妮娅角色与日语换声 MOD

**[下载 0.9.5 白边修复与铃铛修复版](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.5/Dania-Mod-v0.9.5-win.zip)**　·　**[下载 0.9.4 首发原包](https://github.com/langjianfengkou-byte/Pukey-Goddess-Shot-Trick-Dania-Mod/releases/download/v0.9.4/Dania-Mod-v0.9.4-win.zip)**

0.9.5 从首发原稿清理发梢、星环和手部白边，压低偏亮的部分，调整背手站姿。更新 93 号画面包内的 85 张贴图和 51 段影片，保留 92 号日语换声、94 号口型与原有播放节拍。060「错乱之钟」按原握姿重画了手，修正铃柄和铃体错位，增大手腕和铃铛的转动幅度。补入四帧过渡，减轻跳帧感和颜色波动。全段 81 帧，3.375 秒。现在 93 号一共收录 62 段影片，无需另装 96 号。片头、独立硬币和其他玩家影片保持原样。

需要已安装的 Steam 本体，适配构建 **27263398**。非官方二次创作测试版，工具未签名。已核对隔离安装、游戏目录内的文件和影片时序，实机效果待验证。

1. 保存并退出游戏。若装过旧高清版，先用当时的工具停用旧 95、96、97 号。新版请认准「白边修复与铃铛修复版」。用过较早的 0.9.5 请从原链接重新下载。
2. 下载所选 ZIP，完整解压到新文件夹。保留「达妮娅替换工具.exe」和「资源.dsh」在同一目录。
3. 手填或浏览选择含 `PUKEY_GODDESS_SHOT_TRICK.exe` 的游戏根目录，点「检查」。勾选画面或日语换声，点「一键替换」。启用换声后在游戏内选择日语。
4. 首发 0.9.4 和此前的净边、修指 0.9.5 可直接升级。要退回首发版，先用新版工具「停用所选」停用画面，再用首发工具装回。安装意外中断时，用同一版工具选相同目录并点「恢复中断」。

可在下载目录用 PowerShell 核对文件。把结果与对应发布页中的 SHA256SUMS.txt 比较。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Dania-Mod-v0.9.5-win.zip
Get-FileHash -Algorithm SHA256 -LiteralPath .\Dania-Mod-v0.9.4-win.zip
```
