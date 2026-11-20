---
title: Scale to Zero
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 全端/通用
aliases:
  - 縮減至零
  - 閒置自動暫停
tags:
  - concept
  - serverless
  - architecture
  - cost-optimization
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Scale to Zero 是 Serverless 架構的核心彈性機制：當服務或資料庫在設定的閒置時間內沒有任何請求時，自動將運算實例（Compute）縮減至 0（完全暫停並停止運算計費），待有新請求到達時再自動喚醒。

## 核心機制與特徵
- **按實際使用計費**：閒置期間僅需負擔持久化狀態或程式碼的儲存費用，無須為 24/7 常駐的閒置 CPU 與記憶體付費。
- **無狀態運算前提**：要讓資料庫等有狀態服務實現 Scale to Zero，必須將運算與儲存分離（如 [[Neon]] 的 Stateless Compute 與分散式儲存），才能在不遺失資料的前提下安全暫停運算節點。
- **自動喚醒（Auto-wake）**：連線代理層或閘道器會攔截進入的請求，若目標實例處於暫停狀態，則觸發冷啟動（Cold Start）並於準備就緒後轉發請求。

## 常見對比與誤區
- **與相近概念差異**：傳統 Autoscaling（自動擴展）通常設有最小實例數（`min_replicas >= 1`），即使完全沒有流量仍會保留至少一台常駐機器；Scale to Zero 則允許最小實例數降至 `0`。
- **常見誤區**：忽略冷啟動延遲（Cold Start Latency）。從 0 喚醒運算節點通常需要數百毫秒至數秒（例如 Neon 約 300～500 毫秒），對於極度要求低延遲的正式環境核心服務，通常會選擇關閉 Scale to Zero 或維持最小常駐實例。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：Serverless 架構 / 彈性運算（Elasticity）
- **下層／相關技術（包含／延伸）**：[[Neon]]

## 參考來源
- Neon Official Documentation - Scale to Zero (`/docs/introduction/scale-to-zero`)
