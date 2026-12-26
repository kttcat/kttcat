# kttcat

在空間資料與互動 3D 城市之間做作品的香港開源創作者。

Three.js · WebGL/WebGPU · GIS／空間資料 · MCP · 確定性 AI 工作流驗證器

English version: [README.md](README.md).

## 我做的東西

| 專案 | 問題 | 證明 / 快速開始 |
| --- | --- | --- |
| [ProjectGO](https://github.com/kttcat/ProjectGO) | 公開空間資料很難在 3D 裡走進去、核對與討論 | [尖沙咀 demo](https://kttcat.github.io/ProjectGO/tst/) — 460 棟真實建築已與 Open3Dhk / CSDI 資料對帳，148 處地面層 / 裙樓修補 |
| [workflow-skills](https://github.com/kttcat/workflow-skills) | AI agent 會跳過驗證、核准與交付紀律 | 為 AI agents 寫的九個工作流技能，都是吃過虧學來的 |
| [tiered-review](https://github.com/kttcat/tiered-review) | 一套核准規則套不下所有 agent 動作 | 三層：高風險先核准、低風險事後審查、日常工作留紀錄 |
| [sqlite-audit-log](https://github.com/kttcat/sqlite-audit-log) | agent 的工作沒有任何人能稽核的紙本軌跡 | 只追加的 SQLite 紀錄、受控詞彙、批次 issue 追蹤 |

Townplace 位於 ProjectGO 內，是 the-seed 的示範世界與聚會場所——不是販售的產品。[開啟 demo](https://kttcat.github.io/ProjectGO/townplace/)

## 開源貢獻

- [SAO 100 Floors](https://github.com/waterdolphinkiller/sao-100-floors) — 第 007 層層主：Lectio，一座階梯式山城。[已合併 PR](https://github.com/waterdolphinkiller/sao-100-floors/pulls?q=is%3Apr+author%3Akttcat+is%3Amerged)
- [the-seed](https://github.com/waterdolphinkiller/the-seed) — 貢獻了一篇 Web3D 世界包技法筆記（[#11](https://github.com/waterdolphinkiller/the-seed/pull/11)）。

## 我的做法

規格先行，配確定性驗證器。方向、設計決策、規格與驗收由我負責；工程實作與 AI 協作完成，產出以機器可讀規格、靜態檢查與合併前的稽核軌跡鎖定——見上方 workflow-skills、tiered-review 與 sqlite-audit-log。進度與量測的但書如實標示。
