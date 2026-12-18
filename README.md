# Woodbot

WoodBot 是 Minecraft Java 版的 Fabric 客戶端模組，可自動採集、合成、批量熔煉、搭橋、探索與護衛。決策在本機執行，無需雲端 API 金鑰。

## [下載最新版](https://github.com/Chumbuds9139/Woodbot/releases/latest)

| Minecraft | 選擇一個 JAR | 測試使用的 Fabric API |
| --- | --- | --- |
| 26.3 | [多人版](https://raw.githubusercontent.com/Chumbuds9139/Woodbot/0263ccfd178d8ee30e612c50004cee4957a5afce/WoodBot-26.3-v0.21.2-mp.jar)，不含速通 | 0.169.4+26.3 |
| 26.4 | [完整版](https://raw.githubusercontent.com/Chumbuds9139/Woodbot/0263ccfd178d8ee30e612c50004cee4957a5afce/WoodBot-26.4-v0.21.2.jar)，含實驗性速通 | 0.169.3+26.4 |

1. 準備 Java 25、[Fabric Loader](https://fabricmc.net/use/installer/) 0.20.1 和對應遊戲版本的 [Fabric API](https://modrinth.com/mod/fabric-api)。
2. 關閉遊戲，移出舊版 WoodBot，將選好的 JAR 和 Fabric API 放進該設定檔的 `mods` 資料夾。伺服器端無需安裝。
3. 啟動 Fabric，進入測試世界後輸入 `/woodbot status`。按 **K** 或輸入 `/ai stop` 可停止任務並清空佇列。

## 常用指令

| 指令 | 功能 |
| --- | --- |
| `/ai collect diamond 3` | 收集到背包有 3 顆鑽石，省略數量時預設 1 |
| `/ai explore` | 探索一段路 |
| `/ai guard` | 啟動護衛 |
| `/ai cleanup off` | 停止自動丟棄物品 |
| `/ai cleanup auto` | 恢復預設，一般任務保護出發時的存量 |

兩組指令前綴 `/ai` 和 `/woodbot` 共用 Tab 建議。多人遊戲請確認伺服器允許自動化。模組會改動地形、消耗物資及清理背包，丟棄物可能永久遺失。請先備份世界並收好貴重物品。護衛無法保證免傷。

此倉庫只提供使用說明與發行檔。請從 Release 說明中的連結 下載 JAR，GitHub 自動產生的 Source code 壓縮檔只含公開倉庫文件。
