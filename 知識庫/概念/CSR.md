---
title: CSR
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 前端
aliases:
  - Client-Side Rendering
  - 客戶端渲染
tags:
  - concept
  - rendering
  - spa
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> CSR（Client-Side Rendering，客戶端渲染）是由伺服器僅回傳基礎 HTML 殼層與 JavaScript Bundle，再由使用者瀏覽器下載、解析並動態產生所有頁面 DOM 與互動邏輯的渲染模式。

## 核心機制與特徵
- **開發與部署單純**：程式碼完全在瀏覽器環境執行，不需處理伺服器端相容性問題，可直接存取 `window`、`localStorage` 等瀏覽器 API。
- **靜態託管成本低**：建置後為純靜態檔案（HTML/CSS/JS），可直接部署於 CDN 或靜態空間，不需維持 Node.js 等伺服器常駐。
- **適合高互動內部系統**：透過瀏覽器快取可跳過後續訪問的資源下載，適合 SaaS 後台、管理系統或無需搜尋引擎索引的應用。

## 常見對比與誤區
- **與相近概念差異**：相較於 [[SSR]]，CSR 在初次載入時必須等待 JS 下載與執行完成才會顯示內容，且對搜尋引擎爬蟲索引較不利；但在 Nuxt 中可透過 `nuxt.config.ts` 設定 `ssr: false` 切換為純 CSR。
- **常見誤區**：誤以為 CSR 網站完全無法被 Google 索引。現代部分爬蟲雖能執行 JavaScript，但索引延遲與資源消耗仍高於直接提供完整 HTML 的 [[SSR]]。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：網頁渲染模式
- **下層／相關技術（包含／延伸）**：[[SSR]]、[[Nuxt 檔案架構]]

## 參考來源
- Nuxt 4 Official Documentation - Rendering Modes (`/docs/4.x/guide/concepts/rendering`)
