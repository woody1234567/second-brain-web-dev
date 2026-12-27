# **ES Module（ESM）是什麼？有哪些用途？**

**ES Module（ECMAScript Module，簡稱 ESM）** 是 JavaScript 官方標準化的模組系統，主要用來將程式碼拆分成不同檔案，並透過 `import` 與 `export`，讓不同檔案能夠互相引用功能。

它是現代 JavaScript、TypeScript、Node.js，以及 Vue、Nuxt 4 等框架的重要基礎。

## **一、為什麼需要 ES Module？**

假設你正在開發一個銀行會員管理系統，裡面有以下功能：

- 會員資料查詢
    
- 會員身分驗證
    
- 會員等級計算
    
- API 呼叫
    
- 資料庫操作
    

如果所有程式碼都寫在同一個 JavaScript 檔案，隨著系統規模成長，維護會越來越困難。

ES Module 讓我們可以依照功能拆分檔案。

會員系統的模組化架構

這種設計帶來三個主要好處：**職責分離、程式碼重用，以及降低模組之間的耦合。**

## **二、ES Module 如何使用？**

ESM 最重要的兩個關鍵字是 `export` 和 `import`。

### **1. export：將功能提供給其他模組**

例如建立一個 `member.js`：

```
// member.js

export function getMemberName(member) {
  return member.name;
}

export function calculatePoints(amount) {
  return amount * 0.1;
}
```

這裡宣告了兩個可以被其他檔案使用的函式。

### **2. import：引入其他模組的功能**

在另一個檔案 `app.js`：

```
// app.js

import {
  getMemberName,
  calculatePoints
} from './member.js';

const member = { name: 'David' };

console.log(getMemberName(member)); // David
console.log(calculatePoints(1000)); // 100
```

這樣 `app.js` 不需要重新實作會員相關函式，只需要引入即可。

### **3. Default Export 與 Named Export**

ESM 主要有兩種匯出方式：

|類型|Named Export|Default Export|
|---|---|---|
|語法|`export const a = 1`|`export default a`|
|匯入|`import { a } from './x.js'`|`import a from './x.js'`|
|數量|可以有多個|每個模組只能有一個|
|名稱|預設須對應匯出名稱|匯入時可自行命名|

例如：

```
// member.js
export const memberType = 'VIP';

export default function getMember() {
  return { id: 1, name: 'David' };
}
```

```
// app.js
import getMember, { memberType } from './member.js';
```

## **三、ES Module 與 CommonJS 有什麼差別？**

在 Node.js 的歷史中，另一種常見的模組系統是 **CommonJS（CJS）**。

CommonJS

傳統 Node.js 常見

```
// math.cjs
module.exports = {
  add: (a, b) => a + b
};
```

```
const math =
  require('./math.cjs');
```

ES Module

現代 JavaScript 標準

```
// math.mjs
export const add =
  (a, b) => a + b;
```

```
import { add }
  from './math.mjs';
```

|比較項目|CommonJS|ES Module|
|---|---|---|
|匯入語法|`require()`|`import`|
|匯出語法|`module.exports`|`export`|
|主要環境|Node.js|瀏覽器與 Node.js|
|靜態分析|較不容易|支援|
|Tree Shaking|較受限制|更容易最佳化|
|Top-level await|不原生支援|支援|

ESM 的一大優勢是，使用一般靜態 `import` 時，工具可以在執行前分析模組之間的依賴關係。

這讓建置工具更容易做 Tree Shaking。

## **四、什麼是 Tree Shaking？**

假設一個模組中有三個功能：

```
// utils.js

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}
```

你的應用程式只使用：

```
import { add } from './utils.js';

console.log(add(2, 3));
```

建置工具（例如 Vite 或 Rollup）可以根據匯入與使用情況，嘗試排除沒有使用的 `subtract` 和 `multiply`。

注意：Tree Shaking 並非 ESM 自動執行，而是由打包工具進行最佳化。若模組包含副作用，未使用的程式碼也不一定能安全移除。

## **五、ES Module 在 Nuxt 4 中的實際用途**

以 Nuxt 4 開發會員系統為例，可以建立：

```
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

在 `shared/utils/member.ts`：

```
export function getMemberLevel(points: number) {
  if (points >= 1000) return 'VIP';
  return 'Normal';
}
```

在 Vue Component 中：

```
<script setup lang="ts">
import { getMemberLevel }
  from '#shared/utils/member';

const level = getMemberLevel(1500);
</script>

<template>
  <div>會員等級：{{ level }}</div>
</template>
```

Nuxt 也提供部分目錄的自動匯入（Auto Imports），讓開發者不必每次手動寫 `import`。但背後仍然建立在 JavaScript 模組化機制之上。

## **六、進階用途：Dynamic Import**

除了靜態匯入，ESM 也支援在程式執行期間才載入模組：

```
const module = await import('./report.js');

module.generateReport();
```

這稱為 **Dynamic Import（動態匯入）**，常用於延遲載入（Lazy Loading）和程式碼分割（Code Splitting）。

例如銀行後台有一個大型報表功能，使用者可能很少開啟。透過 Dynamic Import，可以在需要使用報表時才載入對應模組，而非一開始就下載所有功能。

因此，它可能有助於降低初始載入成本。

## **七、總結：什麼時候應該使用 ES Module？**

|使用情境|ESM 的價值|
|---|---|
|大型專案開發|將功能拆分為可維護的模組|
|多個功能共用程式碼|透過 import/export 重用|
|前端效能最佳化|方便 Tree Shaking 與 Code Splitting|
|Node.js 後端|採用標準化的模組管理方式|
|TypeScript / Nuxt 4|與現代框架和建置工具整合|
|套件開發|提供標準化的模組介面|

**最重要的觀念是：ES Module 不只是把 JavaScript 拆成多個檔案，而是建立一套明確的依賴與介面管理機制。**

如果你正在學習 Nuxt 4 或規劃大型系統架構，我會建議下一步深入理解 **ES Module、Dependency Injection（依賴注入）與模組解耦之間的關係**。這三者會直接影響系統能否有效進行單元測試、功能替換與長期維護。