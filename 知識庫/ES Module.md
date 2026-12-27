---
title: ES Module
created: 2026-11-21
updated: 2026-11-21
type: knowledge
domain: 全端/通用
source: 原始資料/ES Module.md
status: processed
verification: verified
confidence: high
tags:
  - javascript
  - module
  - frontend
  - backend
  - nuxt
aliases:
  - ESM
  - ECMAScript Module
---

> [!abstract] 核心摘要
> ES Module（ECMAScript Module，簡稱 ESM）是 JavaScript 官方標準化的模組系統（自 ES2015 起引入），透過 `import` 與 `export` 建立明確的依賴與介面管理機制。它同時原生支援現代瀏覽器與 Node.js，並因具備靜態結構特性，讓建置工具能有效執行 [[Tree-shaking]] 與 [[Code Splitting]]。

## 關鍵重點
- **官方標準與跨環境支援**：透過 `export` 與 `import` 將程式碼依功能拆分為獨立檔案，實現職責分離、程式碼重用與降低耦合，是現代 JavaScript、TypeScript、Node.js 與 Vue / Nuxt 4 的共通基礎。
- **兩種匯出模式**：支援多個具名匯出（Named Export）與單一預設匯出（Default Export），可依介面設計需求搭配使用。
- **靜態分析優勢**：相較於傳統 [[CommonJS]]（CJS）的動態 `require()`，靜態 `import` 讓 [[Vite]]、Rollup 等工具能在執行前分析依賴圖，進而實現 [[Tree-shaking]]；此外 ESM 亦原生支援 [[Top-level await]]。
- **按需載入能力**：透過 [[Dynamic Import]]（`import()`）可在執行期非同步載入模組，搭配打包工具實現延遲載入（Lazy Loading）與 [[Code Splitting]]，降低初始載入成本。

## 詳細內容

### 1. 為什麼需要 ES Module？
當系統包含多項功能（例如會員資料查詢、身分驗證、等級計算、API 呼叫與資料庫操作）時，將所有程式碼寫在單一檔案會導致難以維護。ESM 透過檔案級別的模組拆分，帶來三個核心效益：
- **職責分離（Separation of Concerns）**：每個檔案專注單一領域邏輯。
- **程式碼重用（Reusability）**：共用邏輯可抽離成獨立模組供多處引用。
- **降低耦合（Decoupling）**：透過明確的 `export` 公開介面隱藏內部實作細節。

### 2. Named Export 與 Default Export
ESM 提供兩種主要的匯出方式：

| 比較項目 | Named Export（具名匯出） | Default Export（預設匯出） |
| --- | --- | --- |
| 匯出語法 | `export const a = 1` / `export function fn() {}` | `export default a` |
| 匯入語法 | `import { a } from './x.js'` | `import myName from './x.js'` |
| 數量限制 | 每個模組可以有多個 | 每個模組最多只能有一個 |
| 命名規則 | 預設須對應匯出名稱（可用 `as` 重新命名） | 匯入時可自由命名 |

### 3. ES Module 與 CommonJS 的差異
在 Node.js 早期生態中，主流模組系統為 [[CommonJS]]（CJS）。兩者核心差異如下：

| 比較項目 | CommonJS (CJS) | ES Module (ESM) |
| --- | --- | --- |
| 匯入／匯出語法 | `require()` / `module.exports` | `import` / `export` |
| 支援環境 | 主要為 Node.js | 瀏覽器（`<script type="module">`）與 Node.js（`.mjs` 或 `"type": "module"`） |
| 載入與分析時機 | 執行期動態載入，靜態分析較困難 | 靜態 `import` 會被提升至頂層，支援編譯前靜態分析 |
| [[Tree-shaking]] | 較受限制 | 更容易進行無用程式碼消除最佳化 |
| [[Top-level await]] | 不原生支援 | 原生支援（ES2022） |

> [!note] 補充：Node.js 雙模組互通
> 雖然歷史上 CJS 與 ESM 存在相容性門檻，但現代 Node.js（如 20.19+ / 22.12+）已支援使用 `require()` 同步載入不含 [[Top-level await]] 的 ESM 模組。

### 4. Tree Shaking 與副作用注意
建置工具（如 [[Vite]] 或 Rollup）能根據 ESM 的靜態 `import` / `export` 關係，在打包時排除未被使用到的匯出函式或變數（即 [[Tree-shaking]]）。
- **重要觀念**：Tree Shaking 並非由 ESM 語法自動執行，而是打包工具的最佳化能力。若模組內包含全域狀態修改等副作用（Side Effects），未使用的程式碼不一定能安全移除。

### 5. 進階用途：Dynamic Import（動態匯入）
除了檔案頂層的靜態 `import`，ES2020 標準化的 [[Dynamic Import]]（`import()`）允許在程式執行期間按需非同步載入模組，常用於大型功能（如後台報表模組）的延遲載入與 [[Code Splitting]]，有助於縮減首屏載入體積。

## 範例與實作細節

### 基本 Named Export 與 Default Export
```js
// member.js
export const memberType = 'VIP';

export function getMemberName(member) {
  return member.name;
}

export function calculatePoints(amount) {
  return amount * 0.1;
}

export default function getMember() {
  return { id: 1, name: 'David' };
}
```

```js
// app.js
import getMember, { memberType, getMemberName, calculatePoints } from './member.js';

console.log(memberType); // VIP
console.log(getMemberName(getMember())); // David
console.log(calculatePoints(1000)); // 100
```

### Dynamic Import 延遲載入
```js
// 在事件觸發或 async 函式中按需載入（若於 ESM 模組頂層亦可搭配 Top-level await 使用）
async function openReport() {
  const reportModule = await import('./report.js');
  reportModule.generateReport();
}
```

### 在 Nuxt 4 中的實際應用
在 Nuxt 4 專案結構中，可將前後端共用的純邏輯放在 `shared/` 目錄下，讓 `app/` 與 [[Nitro]] 伺服器（`server/`）共同引用：

```text
project/
├── app/
│   ├── pages/
│   │   └── member.vue
│   └── composables/
│       └── useMember.ts
├── shared/
│   └── utils/
│       └── member.ts
└── nuxt.config.ts
```

```ts
// shared/utils/member.ts（須為純邏輯，不可引入 Vue 或 Nitro 專屬 API）
export function getMemberLevel(points: number) {
  if (points >= 1000) return 'VIP';
  return 'Normal';
}
```

```vue
<!-- app/pages/member.vue -->
<script setup lang="ts">
// 透過 Nuxt 4 內建的 #shared 路徑別名手動匯入（註：shared/utils/ 第一層亦支援 Auto-imports）
import { getMemberLevel } from '#shared/utils/member';

const level = getMemberLevel(1500);
</script>

<template>
  <div>會員等級：{{ level }}</div>
</template>
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - ✅ **已確認**：
>   - ESM `export` / `import`、Named Export 與 Default Export 語法規則、[[Dynamic Import]]（ES2020）與 [[Top-level await]]（ES2022）皆與 MDN 及 ECMAScript 規範一致。
>   - Tree Shaking 依賴打包工具且受模組副作用影響之說明準確。
>   - Nuxt 4 專案目錄結構中的 `#shared` 路徑別名（如 `#shared/utils/member`）已對照 Nuxt 官方文件確認無誤。
> - ⚠️ **待查證 / 疑點**：無。
> - 🔧 **已修正錯誤 / 版本差異**：
>   - 補充 Nuxt 4 `shared/utils/` 第一層檔案本身即支援 Auto-imports（`#shared` 別名特別適用於 `shared/` 根目錄或更深層子目錄的手動匯入），且 `shared/` 內必須為不依賴 Vue/Nitro 專屬 API 的純邏輯。
>   - 補充 `await import(...)` 在非模組或函式內部需於 `async` 函式中使用，在 ESM 模組頂層則可搭配 [[Top-level await]]。

## 關聯筆記
- [[CommonJS]]
- [[Dynamic Import]]
- [[Top-level await]]
- [[Tree-shaking]]
- [[Code Splitting]]
- [[Vite]]
- [[Nuxt 檔案架構]]

## 參考來源
- 原始筆記：`原始資料/ES Module.md`
- [MDN Web Docs - JavaScript modules](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Guide/Modules)
- [MDN Web Docs - import()](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Operators/import)
- [Nuxt 4 Documentation - shared/ Directory](https://nuxt.com/docs/guide/directory-structure/shared)
