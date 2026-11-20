Nuxt 採用「約定優於配置」（Convention over Configuration）的設計哲學，只要將檔案放進對應的資料夾，框架就會自動處理路由生成、元件與函式的自動匯入（Auto-imports），以及前後端環境隔離。


在目前的 **Nuxt 4** 標準架構中，官方將原本散落在根目錄的前端程式碼統一收斂進 `app/` 資料夾，與後端 `server/` 及共用層 `shared/` 明確切分，大幅提升大型專案的可維護性與 TypeScript 型別推斷效能。

  
Plaintext

```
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
│   ├── app.config.ts     # 執行期公開應用設定 (支援響應式)
│   ├── app.vue           # 應用程式進入點根元件
│   └── error.vue         # 全域錯誤頁面 (如 404 / 500)
├── server/               # Nitro 伺服器端引擎 (API 與後端邏輯)
│   ├── api/              # 後端 API 端點 (自動對應 /api/* 路由)
│   ├── routes/           # 自訂伺服器端路由 (無 /api 前綴)
│   ├── middleware/       # 伺服器請求中介層 (攔截所有 HTTP 請求)
│   ├── plugins/          # Nitro 生命週期掛載外掛
│   └── utils/            # 僅限 server 端自動匯入的工具函式
├── shared/               # 前後端 (app 與 server) 共用的型別與純函式
│   ├── types/            # 共用 TypeScript 介面與型別
│   └── utils/            # 共用驗證邏輯或常數
├── public/               # 不經編譯、直接對應根路徑 (/) 的靜態檔案
├── modules/              # 專案專屬的本地 Nuxt 模組
├── layers/               # 擴充架構層 (用於微前端或跨專案共用配置)
├── .nuxt/                # 開發時期自動生成的虛擬檔案與型別定義 (勿手動修改)
└── nuxt.config.ts        # Nuxt 核心建置與模組設定檔
```

## 1. 前端核心層：`app/` 目錄

`app/` 內的所有程式碼都會被編譯進前端 Bundle（同時支援 SSR 伺服器端渲染與 CSR 客戶端水合）：

  

|**目錄 / 檔案**|**核心職責與運作機制**|
|---|---|
|**`pages/`**|**檔案系統路由**。例如 `pages/users/[id].vue` 會自動註冊為 `/users/:id`。若專案完全不需要路由切換，移除此資料夾並只用 `app.vue` 即可減少打包體積。|
|**`components/`**|**自動匯入元件**。模板中可直接使用，無需手動 `import`。子資料夾會自動成為前綴，例如 `components/base/Button.vue` 在模板中寫作 `<BaseButton/>`。|
|**`composables/`**|**狀態與邏輯複用**。僅掃描第一層檔案（如 `composables/useAuth.ts`），內部透過 `export` 匯出的函式可在全站直接呼叫。|
|**`layouts/`**|**版型框架**。透過 `<slot />` 包裹頁面內容，搭配 `<NuxtLayout>` 使用（如區分 `default.vue` 前台與 `admin.vue` 後台版型）。|
|**`middleware/`**|**路由導航守衛**。在進入特定頁面之前執行驗證（例如檢查登入狀態、權限重導向），可透過 `definePageMeta({ middleware: 'auth' })` 綁定。|
|**`plugins/`**|**Vue 執行期外掛**。在建立 Vue 實例時自動載入，常用於註冊第三方套件、全域指令或自訂 `$fetch` 攔截器。|
|**`utils/`**|**純工具函式**。與 `composables/` 同樣具備自動匯入特性，適合放置無狀態的格式化函式（如日期轉換、金額千分位）。|
|**`assets/`**|**建置處理資源**。放置 SCSS/CSS 變數、SVG 或圖片，透過 `~/assets/...` 引用時會經過 Vite 壓縮與雜湊命名。|

## 2. 後端與共用層：`server/` 與 `shared/`

Nuxt 內建 **Nitro** 伺服器引擎，讓你能在同一個專案中開發全端應用：

  

- **`server/api/`**：放置 API 處理器（使用 `defineEventHandler`）。檔名可加上 HTTP Method 後綴精準限制請求方式，例如 `server/api/orders.post.ts` 僅接受 `POST /api/orders`。
    
- **`server/middleware/`**：在每個伺服器請求進入路由前執行（無回傳值），適合處理日誌紀錄、解析 Token 並掛載至 `event.context`。
    
- **`server/utils/`**：獨立於前端的自動匯入區，專門放置資料庫連線實例或後端加密工具，確保敏感邏輯絕不會被打包進瀏覽器端。
    
- **`shared/`**：解決全端開發最常見的型別重複定義問題。放在 `shared/types/` 或 `shared/utils/` 的程式碼，可同時在 `app/` 與 `server/` 兩端自動匯入並共享型別。
    

## 3. 根目錄設定與擴充層

- **`public/` vs `assets/`**：`public/` 內的檔案（如 `robots.txt`、`favicon.ico`）不會經過 Vite 編譯，直接透過 `/favicon.ico` 存取；需要打包優化的圖片或樣式表則應放在 `app/assets/`。
    
- **`nuxt.config.ts` vs `app.config.ts`**：
    
    - `nuxt.config.ts` 掌管建置時期（Build-time）設定，如註冊 Nuxt Modules、設定 Vite、Proxy、環境變數（`runtimeConfig`）。
        
    - `app.config.ts` 掌管執行時期（Runtime）公開設定，如主題色票、網站標題，支援透過 `useAppConfig()` 在前端動態修改。
        
- **`layers/` 與 `modules/`**：當專案規模擴大時，`layers/` 允許你將一組完整的 Nuxt 目錄結構抽離成獨立子專案並透過 `extends` 繼承共用（非常適合多品牌系統或企業級設計系統抽離）。
    

> **補充提示**：如果你參考的是舊版 Nuxt 3 教學文章，會發現 `pages/`、`components/` 等資料夾直接位於根目錄；Nuxt 4 已將它們預設移入 `app/` 下，若要相容舊結構可透過 `nuxt.config.ts` 的 `srcDir` 調整，但新專案強烈建議直接採用 `app/` 標準結構。