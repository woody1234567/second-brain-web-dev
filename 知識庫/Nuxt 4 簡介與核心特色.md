---
title: Nuxt 4 簡介與核心特色
created: 2026-11-20
updated: 2026-11-20
type: knowledge
domain: 全端/通用
source: https://nuxt.com/docs/4.x/getting-started/introduction
status: processed
verification: verified
confidence: high
tags:
  - nuxt4
  - vue
  - fullstack
  - ssr
  - nitro
aliases:
  - Get Started with Nuxt v4
  - Nuxt 4 Introduction
---

> [!abstract] 核心摘要
> Nuxt 4 是基於 Vue.js 的開源全端網頁應用框架，透過「約定優於配置」的目錄結構與自動化機制（檔案路由、自動匯入、零配置 TypeScript 與預設 [[Vite]] 打包），預設提供 [[SSR]] 能力並藉由 [[Nitro]] 引擎實現無供應商鎖定（No Vendor Lock-in）的跨平台與邊緣部署。

## 關鍵重點
- **自動化與開發體驗（DX）**：內建檔案系統路由（`app/pages/`）、[[Code Splitting]]、元件與 Composables 自動匯入（搭配 [[Tree-shaking]]）、SSR 相容的資料擷取工具、零配置 TypeScript 支援與預設 [[Vite]]（支援 [[HMR]]）。
- **靈活的渲染模式**：預設啟用 [[SSR]] 以提升首屏載入速度、SEO、低階裝置效能、無障礙存取與快取效率；同時支援 `nuxt generate` 靜態生成、`ssr: false` 切換為全域 [[CSR]]，或透過 `routeRules` 實現混合渲染。
- **[[Nitro]] 伺服器引擎**：開發期使用 Rollup 與 Node.js workers 隔離執行環境，並自動對應 `server/api/` 與 `server/middleware/`；建置後產出輕量化且不依賴外部 `node_modules`（僅含必要 polyfills）的 `.output` 目錄，可部署至 Node.js、Deno、Serverless、Workers、Edge 或純靜態環境。
- **模組化與核心套件架構**：透過模組系統擴充第三方整合，底層由 `nuxt`、`@nuxt/cli`、`nitro`、`@nuxt/kit` 以及多種建置器（`@nuxt/vite-builder`、`@nuxt/rsbuild-builder`、`@nuxt/webpack-builder`）組成。

## 詳細內容

### 自動化與開發慣例（Automation and Conventions）
Nuxt 4 透過約定式目錄結構減少重複設定（仍可透過設定檔覆寫預設行為）：
- **檔案系統路由（File-based Routing）**：依據 `app/pages/` 目錄結構自動生成路由，無須手動維護路由表。
- **[[Code Splitting]]**：自動將程式碼切分為較小的區塊（Chunks），縮短初始載入時間。
- **自動匯入（Auto-imports）**：於約定目錄撰寫的 Vue 元件與 Composables 可直接使用而無須手動 `import`，並結合 [[Tree-shaking]] 優化打包體積。
- **資料擷取工具**：提供與 [[SSR]] 相容的資料擷取 Composables（支援多種渲染與快取策略）。
- **零配置 TypeScript**：自動產生型別定義與 `tsconfig.json`，開箱即享型別安全。
- **預設建置工具**：預設整合 [[Vite]] 提供開發期極速 [[HMR]] 與生產環境最佳化打包。

### 伺服器端渲染（SSR）與混合渲染優勢
Nuxt 預設提供開箱即用的 [[SSR]]（無須自行架設獨立伺服器），帶來以下優勢：
1. **更快的初始頁面呈現**：瀏覽器直接收到已渲染的完整 HTML，縮短可感知的載入時間。
2. **更佳的 SEO**：搜尋引擎爬蟲不需等待客戶端 JavaScript 執行即可索引完整內容。
3. **友善低階裝置**：減少客戶端需下載與執行的 JavaScript 負擔。
4. **更佳的無障礙性（Accessibility）**：螢幕閱讀器與輔助技術在首次載入即可取得內容。
5. **更容易快取**：可在伺服器端快取已生成的頁面以進一步提升效能。

除了預設 SSR，開發者亦可依情境調整渲染策略：
- **純靜態生成（SSG）**：執行 `nuxt generate` 輸出靜態網站。
- **純客戶端渲染（[[CSR]]）**：設定 `ssr: false` 全域關閉 SSR。
- **混合渲染（Hybrid Rendering）**：透過 `routeRules` 針對不同路由個別指定渲染與快取策略。

### [[Nitro]] 伺服器引擎與跨平台部署
- **開發期**：使用 Rollup 與 Node.js workers 隔離伺服器端程式碼與執行環境；自動掃描 `server/api/` 建立 API 端點，並讀取 `server/middleware/` 作為伺服器中介層。
- **生產環境建置**：將前端應用與後端伺服器統一打包至輕量化的 `.output` 目錄（已最小化並移除多餘的 `node_modules` 相依性，僅保留必要 polyfills）。
- **無供應商鎖定（No Vendor Lock-in）**：可部署於任何支援 JavaScript 的執行環境，包括 Node.js、Deno、Serverless、Workers、Edge-side rendering 或純靜態託管。

### 核心套件架構（Core Packages）
Nuxt 本身由多個職責分離的核心套件構成：
- **核心引擎**：`nuxt`
- **建置器（Bundlers）**：`@nuxt/vite-builder`（預設）、`@nuxt/rsbuild-builder`、`@nuxt/webpack-builder`
- **命令列工具**：`@nuxt/cli`
- **伺服器引擎**：`nitro`
- **模組開發套件**：`@nuxt/kit`

## 範例與實作細節
Nuxt 設定檔（`nuxt.config.ts`）中切換渲染模式與路由規則的常見設定方向：
```ts
// nuxt.config.ts
export default defineNuxtConfig({
  // 若需全域關閉 SSR（切換為純 CSR）
  // ssr: false,

  // 透過 routeRules 設定混合渲染策略
  routeRules: {
    '/': { prerender: true },
    '/api/**': { cors: true },
  },
})
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - ✅ **已確認**：經比對 Nuxt 4 官方文件（`/docs/4.x/getting-started/introduction`），Nuxt 4 核心特性、預設 Vite 建置器、Nitro 引擎 `.output` 輸出機制、渲染模式選項（`nuxt generate`、`ssr: false`、`routeRules`）以及核心套件清單（含 `@nuxt/rsbuild-builder`）皆與官方文件完全一致。
> - ⚠️ **待查證 / 疑點**：無
> - 🔧 **已修正錯誤 / 版本差異**：無（原始剪報已對應 Nuxt 4.x 官方文件）

## 關聯筆記
- [[Nuxt 檔案架構]]
- [[SSR]]
- [[CSR]]
- [[Nitro]]
- [[Vite]]
- [[HMR]]
- [[Code Splitting]]
- [[Tree-shaking]]

## 參考來源
- [Nuxt 4 Official Documentation - Introduction](https://nuxt.com/docs/4.x/getting-started/introduction)
