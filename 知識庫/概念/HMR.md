---
title: HMR
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 前端
aliases:
  - Hot Module Replacement
  - 熱模組替換
tags:
  - concept
  - frontend
  - tooling
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> HMR（Hot Module Replacement，熱模組替換）是一種開發期機制，允許應用程式在執行過程中即時替換、新增或移除已修改的模組，而無須重新載入整個頁面，藉此保留目前的應用程式狀態。

## 核心機制與特徵
- **局部更新不重整**：相較於傳統 Live Reload（整頁重新整理，會重置表單輸入或元件狀態），HMR 只更新變更的模組與其相依邊界，大幅縮短修改到預覽的回饋時間。
- **保留應用狀態**：在調整 UI 樣式或元件邏輯時，能維持當前的路由、表單資料與前端狀態（如 Pinia / Vue 響應式狀態）。
- **與建置工具整合**：現代開發伺服器（如 [[Vite]]）透過原生 ESM 與 WebSocket 通知瀏覽器精準更新異動模組，使更新速度不受專案整體規模擴大而明顯變慢。

## 常見對比與誤區
- **與相近概念差異**：Live Reload 會在檔案儲存後觸發瀏覽器整頁刷新；HMR 則是在執行環境內熱抽換模組。
- **常見誤區**：誤以為 HMR 會出現在生產環境中。HMR 僅用於**開發環境（Development）**以提升開發體驗，生產環境打包時不會包含 HMR 執行期程式碼。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：前端開發工具鏈（Frontend Tooling）
- **下層／相關技術（包含／延伸）**：[[Vite]]、[[Nuxt 4 簡介與核心特色]]

## 參考來源
- Nuxt 4 Official Documentation - Introduction (`/docs/4.x/getting-started/introduction`)
- Vite Official Documentation - Features (HMR)
