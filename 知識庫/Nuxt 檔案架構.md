---
title: Nuxt 4 檔案架構與前後端分層
created: 2026-11-20
updated: 2026-11-20
type: knowledge
domain: 全端/通用
source: 個人紀錄
status: processed
verification: verified
confidence: high
tags:
  - nuxt4
  - architecture
  - fullstack
  - vue
  - nitro
aliases:
  - Nuxt 4 Directory Structure
---

> [!abstract] 核心摘要
> Nuxt 4 採用「約定優於配置」（Convention over Configuration），將前端 Vue 應用收斂至 `app/`、後端 Nitro 引擎置於 `server/`、前後端共用邏輯置於 `shared/`，藉此強化環境隔離、自動匯入（Auto-imports）與 TypeScript 型別推斷。

## 關鍵重點
- **三層核心架構**：`app/`（前端 Vue 應用）、`server/`（Nitro 後端引擎）、`shared/`（前後端共用型別與純函式）。
- **嚴格的自動匯入掃描範圍**：`app/composables/`、`app/utils/`、`shared/utils/` 與 `shared/types/` 預設**僅掃描第一層檔案**，巢狀子目錄不會自動匯入。
- **靜態資源分流**：不經建置處理的檔案（如 `favicon.ico`、`robots.txt`）放 `public/`；需經 Vite 編譯壓縮的資源放 `app/assets/`。
- **設定檔職責分離**：建置時期與機密環境變數（`runtimeConfig`）放 `nuxt.config.ts`；公開且具響應式的執行期設定放 `app/app.config.ts`。
- **相容舊版 Nuxt 3**：Nuxt 4 將前端目錄移入 `app/`，若需沿用根目錄結構可於 `nuxt.config.ts` 設定 `srcDir`。

## 詳細內容

### 整體專案目錄結構
```text
my-nuxt-app/
├── app/                  # 前端 Vue 應用程式核心目錄
│   ├── assets/           # 需經 Vite 編譯的靜態資源 (SCSS, 圖片, 字型)
│   ├── components/       # Vue 元件 (自動匯入)
│   ├── composables/      # 組合式函式 useXxx (自動匯入)
│   ├── layouts/          # 頁面共用版型框架
│   ├── middleware/       # 前端路由守衛 (頁面切換前執行)
│   ├── pages/            # 檔案系統路由 (自動生成 Vue Router)
│   ├── plugins/          # Vue 實體初始化外掛
│   ├── utils/            # 純工具函式 (自動匯入)
│   ├── app.config.ts     # 執行期公開應用設定 (支援響應式，不可放機密)
│   ├── app.vue           # 應用程式進入點根元件
│   └── error.vue         # 全域錯誤頁面 (如 404 / 500)
├── server/               # Nitro 伺服器端引擎 (API 與後端邏輯)
│   ├── api/              # 後端 API 端點 (自動對應 /api/* 路由)
│   ├── routes/           # 自訂伺服器端路由 (無 /api 前綴)
│   ├── middleware/       # 伺服器請求中介層 (攔截所有 HTTP 請求)
│   ├── plugins/          # Nitro 生命週期掛載外掛
│   └── utils/            # 僅限 server 端自動匯入的工具函式
├── shared/               # 前後端 (app 與 server) 共用的型別與純函式
│   ├── types/            # 共用 TypeScript 介面與型別 (自動匯入)
│   └── utils/            # 共用驗證邏輯或常數 (自動匯入)
├── public/               # 不經編譯、直接對應根路徑 (/) 的靜態檔案
├── modules/              # 專案專屬的本地 Nuxt 模組
├── layers/               # 擴充架構層 (跨專案共用配置)
├── .nuxt/                # 開發時期自動生成的虛擬檔案與型別定義 (勿手動修改)
└── nuxt.config.ts        # Nuxt 核心建置與模組設定檔
```

### 1. 前端核心層：`app/` 目錄
`app/` 內的所有程式碼都會被編譯進前端 Bundle（同時支援 [[SSR]] 與 [[CSR]] 水合）：

| 目錄 / 檔案 | 核心職責與運作機制 |
| --- | --- |
| `pages/` | **檔案系統路由**。例如 `pages/users/[id].vue` 自動註冊為 `/users/:id`。若專案不需要多頁路由，移除此資料夾並只用 `app.vue` 可減少打包體積。 |
| `components/` | **自動匯入元件**。模板中可直接使用，子資料夾會自動成為元件前綴（如 `components/base/Button.vue` 對應 `<BaseButton />`）。 |
| `composables/` | **狀態與邏輯複用**。預設僅掃描第一層檔案（如 `composables/useAuth.ts`），透過具名匯出或預設匯出即可全站自動匯入。 |
| `layouts/` | **版型框架**。透過 `<slot />` 包裹頁面內容，搭配 `<NuxtLayout>` 切換不同版型（如前台 `default.vue` 與後台 `admin.vue`）。 |
| `middleware/` | **路由導航守衛**。在進入特定頁面之前執行驗證（如登入檢查、權限重導向），可透過 `definePageMeta({ middleware: 'auth' })` 綁定。 |
| `plugins/` | **Vue 執行期外掛**。建立 Vue 實例時自動載入，常用於註冊第三方套件、全域指令或自訂 `$fetch` 攔截器。 |
| `utils/` | **純工具函式**。具備自動匯入特性，適合無狀態的格式化函式（如日期轉換、金額格式化）。 |
| `assets/` | **建置處理資源**。放置 SCSS/CSS、SVG 或圖片，透過 `~/assets/...` 引用時會由 [[Vite]] 進行壓縮與雜湊命名。 |

### 2. 後端與共用層：`server/` 與 `shared/`
Nuxt 內建 [[Nitro]] 伺服器引擎，支援在同一個專案中開發全端應用：

- **`server/api/`**：放置 API 處理器（使用 `defineEventHandler`）。檔名可加上 HTTP Method 後綴精準限制請求方式，例如 `server/api/orders.post.ts` 僅接受 `POST /api/orders`。
- **`server/routes/`**：自訂伺服器端路由，與 `server/api/` 相同，但路徑不含 `/api` 前綴。
- **`server/middleware/`**：在每個伺服器請求進入路由前執行（不應直接回傳內容），適合處理請求日誌、解析 Token 並掛載至 `event.context`。
- **`server/utils/`**：獨立於前端的自動匯入區，專門放置資料庫連線實例或後端加密工具，確保敏感邏輯不會被打包進瀏覽器端。
- **`shared/`**：自 Nuxt v3.14+ 提供，可於 `app/` 與 `server/` 兩端共用。
  - **隔離限制**：`shared/` 內的程式碼**不可匯入任何 Vue（如 `useNuxtApp`）或 Nitro 專屬程式碼**。
  - **匯入方式**：僅 `shared/utils/` 與 `shared/types/` 第一層會自動匯入；其餘檔案或巢狀子目錄需透過 `#shared/...` 別名手動匯入。

### 3. 根目錄設定與擴充層
- **`public/` vs `app/assets/`**：`public/` 內的檔案直接透過根路徑（如 `/favicon.ico`）存取，不經 Vite 編譯；需打包優化的資源應放於 `app/assets/`。
- **`nuxt.config.ts` vs `app/app.config.ts`**：
  - `nuxt.config.ts`：掌管建置時期（Build-time）設定，如 Nuxt Modules、Vite 設定、以及透過 `runtimeConfig` 管理私密環境變數。
  - `app/app.config.ts`：掌管執行時期（Runtime）公開設定（如主題色票、網站標題），可透過 `useAppConfig()` 讀取並用 `updateAppConfig()` 動態修改。**切勿在此存放任何金鑰或機密資訊**，因為內容會暴露於前端 Bundle。
- **`layers/` 與 `modules/`**：當專案規模擴大時，`layers/` 允許將一組完整的 Nuxt 目錄結構抽離成獨立子專案並透過 `extends` 繼承共用（適合多品牌系統或企業級設計系統）。

## 範例與實作細節
若需要在 `app/composables/` 或 `shared/utils/` 啟用巢狀子目錄的自動匯入，可在 `app/composables/index.ts` 重新匯出（官方推薦），或於 `nuxt.config.ts` 擴充掃描路徑：

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  imports: {
    dirs: [
      '~/composables',
      '~/composables/*/index.{ts,js,mjs,mts}',
      '~/composables/**',
    ],
  },
})
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - ✅ **已確認**：已核對 Nuxt 4 官方文件（`/docs/4.x/directory-structure/app/composables`、`/docs/4.x/directory-structure/shared`、`/docs/4.x/directory-structure/app/app-config`、`/docs/4.x/directory-structure/server`），確認 `app/`、`server/`、`shared/`（Nuxt v3.14+ 引入）分層、第一層掃描規則、`#shared` 別名及 `app.config.ts` 不可存放機密等規範皆與官方一致。
> - ⚠️ **待查證 / 疑點**：無
> - 🔧 **已修正錯誤 / 版本差異**：補充說明 `shared/` 僅 `shared/utils/` 與 `shared/types/` 第一層支援自動匯入，其餘檔案須使用 `#shared` 別名手動匯入，且不可混用 Vue 或 Nitro 執行期程式。

## 關聯筆記
- [[Nuxt 4]]
- [[Nitro]]
- [[Vite]]
- [[SSR]]
- [[CSR]]
- [[Auto-imports]]

## 參考來源
- Nuxt 4 Official Documentation - Directory Structure (`composables`, `shared`, `server`, `app.config.ts`)
