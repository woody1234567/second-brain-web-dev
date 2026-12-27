---
title: "Top-level await"
created: "2026-11-21"
updated: "2026-11-21"
type: concept
domain: "全端/通用"
aliases:
  - TLA
  - 頂層 await
tags:
  - concept
  - javascript
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Top-level await（頂層 `await`）是 ECMAScript 2022（ES2022）引入的標準特性，允許在 [[ES Module]] 的最頂層作用域直接使用 `await` 關鍵字，而不必包裹在 `async` 函式內。

## 核心機制與特徵
- **模組層級的非同步依賴**：當一個模組使用 Top-level await 時，該模組本身會被視為一個非同步資源；任何靜態 `import` 此模組的父模組，都會暫停執行直到該模組的 `await` 操作完成並就緒。
- **常見應用場景**：動態載入設定檔、在模組初始化階段建立資料庫連線、搭配 [[Dynamic Import]] 根據執行環境條件載入不同模組。
- **ESM 專屬特性**：僅能在 ES Module 環境（如 `<script type="module">`、`.mjs` 或 `"type": "module"`）中使用，傳統腳本與 [[CommonJS]] 並不支援。

## 常見對比與誤區
- **與相近概念差異**：在沒有 Top-level await 之前，開發者必須使用立即執行非同步函式（Async IIFE：` (async () => { ... })() `）來處理頂層的非同步初始化，但外部模組無法得知該初始化何時完成；Top-level await 則能確保依賴模組在匯出就緒前阻塞下游執行。
- **常見誤區**：過度在共用模組中使用 Top-level await，可能會阻塞整個應用程式的啟動或造成模組圖（Module Graph）載入延遲；此外，在 Node.js 中若嘗試用 `require()` 載入含有 Top-level await 的 ESM 模組，會因同步載入限制而拋出錯誤。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[ES Module]]
- **下層／相關技術（包含／延伸）**：[[Dynamic Import]]、[[CommonJS]]

## 參考來源
- [MDN Web Docs - JavaScript modules (Top level await)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules#top_level_await)
