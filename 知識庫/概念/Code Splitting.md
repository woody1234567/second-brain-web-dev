---
title: Code Splitting
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 前端
aliases:
  - 程式碼分割
tags:
  - concept
  - frontend
  - performance
  - bundler
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Code Splitting（程式碼分割）是建置工具將單一龐大的 JavaScript Bundle 拆分為多個較小區塊（Chunks），讓瀏覽器僅在需要時按需載入（Lazy Loading）的效能最佳化技術。

## 核心機制與特徵
- **縮短首屏載入時間**：減少初始下載與解析的 JavaScript 體積，讓使用者更快看到並操作主要畫面。
- **常見分割策略**：
  - **依路由分割（Route-based）**：如 Nuxt 依據 `app/pages/` 自動為每個頁面建立獨立 Chunk，瀏覽該頁面時才載入對應程式碼。
  - **動態匯入（Dynamic `import()`）**：將大型元件或第三方函式庫延後至觸發條件時才載入。
- **善用瀏覽器快取**：將變動頻率低的第三方依賴（Vendor Chunks）與業務邏輯分離，避免每次小改動都讓整個快取失效。

## 常見對比與誤區
- **與相近概念差異**：[[Tree-shaking]] 是「移除未使用的程式碼」，而 Code Splitting 是「將仍會使用的程式碼拆分成多個檔案延後或平行載入」，兩者常搭配使用。
- **常見誤區**：過度細碎地分割檔案。雖然分割能降低單檔大小，但若切出過多極小的 Chunks，反而可能增加 HTTP 請求與模組協調開銷。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：前端效能最佳化（Frontend Performance）
- **下層／相關技術（包含／延伸）**：[[Tree-shaking]]、[[Vite]]、[[Nuxt 4 簡介與核心特色]]

## 參考來源
- Nuxt 4 Official Documentation - Introduction (`/docs/4.x/getting-started/introduction`)
- MDN Web Docs - Code splitting
