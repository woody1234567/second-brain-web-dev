---
title: SSR
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 前端
aliases:
  - Server-Side Rendering
  - 伺服器端渲染
  - Universal Rendering
tags:
  - concept
  - rendering
  - seo
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> SSR（Server-Side Rendering，伺服器端渲染）是在伺服器端預先將前端元件（如 Vue／React）渲染成完整 HTML 字串回傳給瀏覽器，再由瀏覽器進行水合（Hydration）接管互動的渲染模式。

## 核心機制與特徵
- **首屏快速呈現**：瀏覽器收到伺服器回傳的完整 HTML 後即可立即繪製畫面，不需等待所有 JavaScript 下載與執行完畢。
- **水合（Hydration）接管**：HTML 顯示後，瀏覽器會在背景下載並執行同一份 JavaScript，將事件監聽器與響應式狀態綁定至現有 DOM，轉換為可互動的單頁應用。
- **SEO 友善**：搜尋引擎爬蟲可直接讀取完整的 HTML 內容，適合部落格、電商、行銷頁與內容型網站。

## 常見對比與誤區
- **與相近概念差異**：相較於 [[CSR]] 由瀏覽器從空白 HTML 與 JS 動態產生畫面，SSR 具備更佳的首屏速度與 SEO，但需要伺服器執行環境並承擔運算成本。
- **常見誤區**：誤以為在 SSR 模式下「所有程式碼都只在伺服器執行」。實際上在 Universal Rendering 中，元件初始化邏輯會**同時在伺服器與瀏覽器（水合時）各執行一次**，因此不可在頂層直接存取 `window` 或 `document` 等瀏覽器專屬 API，否則易引發 Hydration Mismatch。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：網頁渲染模式
- **下層／相關技術（包含／延伸）**：[[CSR]]、[[Nuxt 檔案架構]]

## 參考來源
- Nuxt 4 Official Documentation - Rendering Modes (`/docs/4.x/guide/concepts/rendering`)
