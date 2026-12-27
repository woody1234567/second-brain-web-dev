---
title: "Dynamic Import"
created: "2026-11-21"
updated: "2026-11-21"
type: concept
domain: "全端/通用"
aliases:
  - 動態匯入
  - import()
tags:
  - concept
  - javascript
  - performance
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Dynamic Import（`import()`）是 ECMAScript 2020（ES2020）標準化的類函式語法，允許程式在執行階段非同步且按需載入 JavaScript 模組。

## 核心機制與特徵
- **回傳 Promise**：呼叫 `import(specifier)` 會回傳一個 `Promise`，待模組下載並評估完成後，解析為包含該模組所有匯出項的 Module Namespace Object（若為 Default Export 則位於 `.default` 屬性）。
- **隨時隨地呼叫**：不同於必須寫在檔案頂層的靜態 `import` 宣告，Dynamic Import 可以寫在函式、事件監聽器或條件判斷式內，甚至支援動態組合路徑（儘管打包工具對動態路徑的分析能力有限）。
- **驅動效能最佳化**：打包工具（如 [[Vite]]、Rollup、webpack）會將 `import()` 作為分割點，自動將目標模組拆分為獨立的 chunk，實現延遲載入（Lazy Loading）與 [[Code Splitting]]。

## 常見對比與誤區
- **與相近概念差異**：靜態 `import` 會在模組執行前就先解析並載入所有依賴，利於打包工具做 [[Tree-shaking]]；而 Dynamic Import 則是執行到該處才發起載入，適合非首屏必要或體積龐大的功能（如報表、編輯器）。
- **常見誤區**：`import()` 雖然長得像函式，但在語法規範中它是一個特殊的運算子／關鍵字，不能像一般函式一樣被當作值傳遞（例如 `const fn = import` 是不合法的）。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[ES Module]]
- **下層／相關技術（包含／延伸）**：[[Code Splitting]]、[[Vite]]

## 參考來源
- [MDN Web Docs - import()](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Operators/import)
