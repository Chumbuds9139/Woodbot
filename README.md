# Woodbot

WoodBot 是 Minecraft Java 版的 Fabric 客戶端模組，可自動採集、合成、批量熔煉、搭橋、探索與護衛。決策在本機執行，無需雲端 API 金鑰。

## [下載最新版](https://github.com/Chumbuds9139/Woodbot/releases/latest)

| Minecraft | 選擇一個 JAR | 測試使用的 Fabric API |
| --- | --- | --- |
| 26.3 | [多人版](https://raw.githubusercontent.com/Chumbuds9139/Woodbot/f6cd44eb881f822f03c639a4c97732d4e5b7993e/WoodBot-26.3-v0.21.3-mp.jar)，不含速通 | 0.169.4+26.3 |
| 26.4 | [完整版](https://raw.githubusercontent.com/Chumbuds9139/Woodbot/f6cd44eb881f822f03c639a4c97732d4e5b7993e/WoodBot-26.4-v0.21.3.jar)，含實驗性速通 | 0.169.3+26.4 |

1. 準備 Java 25、[Fabric Loader](https://fabricmc.net/use/installer/) 0.20.1 和對應遊戲版本的 [Fabric API](https://modrinth.com/mod/fabric-api)。
2. 關閉遊戲，移出舊版 WoodBot，將選好的 JAR 和 Fabric API 放進該設定檔的 `mods` 資料夾。伺服器端無需安裝。
3. 啟動 Fabric，進入測試世界後輸入 `/woodbot status`。按 **K** 或輸入 `/ai stop` 可停止任務並清空佇列。

## v0.21.3 乘車與跨維度護衛

- 搭礦車、手動划船或坐上別人的船時，保留原任務和待辦。下車後會從新位置重新規劃，不必重新輸入指令。
- 玩家保有手動駕船和下車的控制權。雙手空閒時，AI 可以近戰、擋箭和進食。AI 自行安排的渡海仍會自動駕船、靠岸。
- 啟動一次 `/ai guard` 後，在同一條連線內穿越地獄門或進出終界時，護衛會清除舊世界的目標，抵達後重新警戒。輸入 `/ai status` 可確認狀態。

按 **K** 或輸入 `/ai stop`、死亡、離開生存模式或斷線都會停止護衛。若伺服器透過傳送門把你轉到另一條連線，請抵達後再次輸入 `/ai guard`。一般採集、搭橋等位置相關任務遇到非預期的換維度仍會停止。

## 常用指令

| 指令 | 功能 |
| --- | --- |
| `/ai collect diamond 3` | 收集到背包有 3 顆鑽石，省略數量時預設 1 |
| `/ai explore` | 探索一段路 |
| `/ai guard` | 啟動護衛 |
| `/ai sethome` | 在目前位置設定基地 |
| `/ai queue home` | 在目前採集或探索任務完成後回家 |
| `/ai cleanup off` | 停止自動丟棄物品 |
| `/ai cleanup auto` | 恢復預設，一般任務保護出發時的存量 |

兩組指令前綴 `/ai` 和 `/woodbot` 共用 Tab 建議。多人遊戲請確認伺服器允許自動化。模組會改動地形、消耗物資及清理背包，丟棄物可能永久遺失。請先備份世界並收好貴重物品。護衛無法保證免傷。

此倉庫只提供使用說明與發行檔。請從 Release 說明中的連結下載 JAR，GitHub 自動產生的 Source code 壓縮檔只含公開倉庫文件。
