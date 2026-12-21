## Vietnamese Localization · Launcher v1.2.0

This update adds **Startup Repair** for installations where the game stops before the translation loads.

- Detects incomplete startup from the BepInEx log.
- Checks for missing Unity libraries on the supported build.
- Loads libraries on demand and turns off the console in compatibility mode.
- Backs up the previous loader configuration before replacing it.

### Installation

Download **puao-Spell-Brigade-1.2.0.exe** under **Assets**. Close the game, run the launcher and choose **Cài Việt hóa**. For an existing installation that hangs, choose **••• → Sửa khởi động**. Then select **Chơi qua Steam**.

The launcher is for Steam on Windows x64. The translation was tested on build 27205166. Startup Repair changes shared BepInEx settings. The installer is unsigned. A SHA-256 checksum is included in **SHA256SUMS.txt**.

Community release by **puao**.
