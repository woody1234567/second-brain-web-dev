---
title: Nitro
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 後端
aliases:
  - Nitro Server Engine
  - UnJS Nitro
tags:
  - concept
  - backend
  - server
  - nuxt
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Nitro 是由 Nuxt 團隊打造（現屬 UnJS 生態系）的跨平台 TypeScript 伺服器引擎，負責為 Nuxt 提供後端 API 路由、伺服器中介層、混合渲染以及可部署至多種執行環境的輕量產出。

## 核心機制與特徵
- **底層採用 h3**：內部使用極簡高效能的 HTTP 框架 `h3`，在 `server/api/` 或 `server/routes/` 中可直接回傳物件／陣列並自動序列化為 JSON 回應。
- **跨平台通用輸出（`.output/`）**：建置時會將應用與伺服器編譯為不依賴 `node_modules`（僅含必要 Polyfill）的精簡 `.output` 目錄，可無縫部署至 Node.js、Serverless、Edge Workers 或純靜態環境。
- **開發期上下文隔離**：開發模式下利用 Rollup 與 Node.js Workers 隔離伺服器端程式碼，並提供熱重載（HMR）與檔案系統自動掃描（`server/api/`、`server/middleware/`、`server/utils/`）。

## 常見對比與誤區
- **與相近概念差異**：與傳統 Express/Fastify 需手動註冊路由並綁定 Node.js 執行環境不同，Nitro 採檔案約定路由並抽象化底層 Runtime，使其能同時支援 Node.js 與 Edge 環境。
- **常見誤區**：誤以為 Nitro 只能綁定 Nuxt 使用。雖然它是 Nuxt 的預設伺服器引擎，但本身已是獨立的開源專案，也可單獨用於建立伺服器應用或其他全端框架。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：伺服器引擎 / UnJS 生態系
- **下層／相關技術（包含／延伸）**：[[Nuxt 檔案架構]]、[[SSR]]

## 參考來源
- Nuxt 4 Official Documentation - Server Engine (`/docs/4.x/guide/concepts/server-engine`, `/docs/4.x/getting-started/server`)
