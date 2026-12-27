---
title: "CommonJS"
created: "2026-11-21"
updated: "2026-11-21"
type: concept
domain: "全端/通用"
aliases:
  - CJS
tags:
  - concept
  - javascript
  - nodejs
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> CommonJS（簡稱 CJS）是早期為伺服器端 JavaScript（特別是 Node.js）設計的同步模組系統，透過 `require()` 與 `module.exports` 來匯入與匯出模組。

## 核心機制與特徵
- **同步載入**：`require()` 在執行階段同步讀取並執行目標模組檔案，適合本地檔案系統（如 Node.js 後端），但不適合直接用於瀏覽器網路環境。
- **動態性高**：`require()` 是函式呼叫，可以放在條件判斷（`if`）或函式內部動態決定要載入的模組路徑。
- **值拷貝（淺拷貝）與快取**：匯出的是 `module.exports` 物件的參照，模組首次載入後會被快取（`require.cache`），之後重複 `require` 會直接回傳快取結果。

## 常見對比與誤區
- **與相近概念差異**：相較於官方標準的 [[ES Module]]（ESM），CommonJS 的依賴關係在執行期才能完全確定，因此較難在建置階段進行靜態分析與 [[Tree-shaking]]；且 CommonJS 不原生支援 [[Top-level await]]。
- **常見誤區**：誤以為現代 Node.js 完全不能使用 CommonJS，或兩者完全無法互通。實際上 Node.js 仍長期相容 CommonJS，且在較新版本（如 Node.js 20.19+ / 22.12+）已支援透過 `require()` 同步載入不含 Top-level await 的 ESM 模組。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：JavaScript 模組系統
- **下層／相關技術（包含／延伸）**：[[ES Module]]、[[Tree-shaking]]、[[Top-level await]]

## 參考來源
- [Node.js Documentation - Modules: CommonJS modules](https://nodejs.org/api/modules.html)
