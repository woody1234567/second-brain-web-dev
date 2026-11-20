---
title: Tree-shaking
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 前端
aliases:
  - 搖樹優化
  - Dead Code Elimination
tags:
  - concept
  - frontend
  - performance
  - bundler
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Tree-shaking（搖樹優化）是一種基於 ES Modules（ESM）靜態分析的死碼消除（Dead Code Elimination）技術，能在建置打包時自動移除未被實際引用或執行的程式碼，以縮小最終產物體積。

## 核心機制與特徵
- **依賴 ESM 靜態結構**：ES Modules 的 `import` 與 `export` 語法必須位於模組頂層且為靜態可分析，使打包器（如 Rollup、[[Vite]]、webpack）能在編譯時期準確判斷哪些匯出從未被使用。
- **與 Auto-imports 相輔相成**：在 Nuxt 等現代框架中，雖然會自動掃描元件與 Composables，但實際建置時仍會透過 Tree-shaking 排除專案中未用到的自動匯入項目，避免套件肥大。

## 常見對比與誤區
- **與相近概念差異**：[[Code Splitting]] 是將程式碼拆分延後載入；Tree-shaking 則是直接將未使用的程式碼從輸出檔案中剔除。
- **常見誤區**：
  - 誤以為 CommonJS（`require` / `module.exports`）也能完整進行 Tree-shaking；由於 CommonJS 屬於動態載入，打包器難以靜態分析未使用的匯出。
  - 忽略模組的**副作用（Side Effects）**：若模組在頂層修改全域狀態，即使匯出未被使用，打包器為確保行為正確仍可能保留該程式碼，通常需透過 `package.json` 的 `"sideEffects": false` 明確標記。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：前端效能最佳化（Frontend Performance）
- **下層／相關技術（包含／延伸）**：[[Code Splitting]]、[[Vite]]、[[Nuxt 4 簡介與核心特色]]

## 參考來源
- Nuxt 4 Official Documentation - Introduction (`/docs/4.x/getting-started/introduction`)
- MDN Web Docs - Tree shaking
