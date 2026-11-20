---
title: Vite
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 前端
aliases:
  - Vite Bundler
tags:
  - concept
  - bundler
  - frontend
  - tooling
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Vite 是一款現代化前端建置工具與開發伺服器，在 Nuxt 中作為預設的前端打包器（Builder），負責處理 `app/assets/` 靜態資源編譯、開發期熱模組替換（HMR）與生產環境打包。

## 核心機制與特徵
- **開發與打包效能優化**：開發時期利用原生 ESM（ES Modules）按需編譯模組，搭配極速 HMR，大幅縮短大型專案的啟動與更新時間。
- **Nuxt 預設 Builder**：Nuxt 官方支援 Vite（預設）、webpack 與 Rspack 等建置器；在 Nuxt 中負責編譯 Vue 元件、TypeScript 與 `app/assets/` 內的 SCSS、圖片等資源。
- **模組與外掛擴充性**：可透過 `nuxt.config.ts` 的 `vite` 選項，或 Nuxt Kit 的 `addVitePlugin` / `extendViteConfig` 進行客製化設定。

## 常見對比與誤區
- **與相近概念差異**：在 Nuxt 專案中，需經 Vite 編譯、壓縮與雜湊命名的資源應放於 `app/assets/`；不需要建置處理的靜態檔案則放於 `public/`。
- **常見誤區**：在 Nuxt 中將所有靜態檔案都放進 `app/assets/`。若檔案需要固定 URL 路徑（如 `robots.txt`、`favicon.ico`），放進 `app/assets/` 會導致檔名被加上雜湊或無法從根路徑直接存取，應改放於 `public/`。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：前端建置工具（Bundler）
- **下層／相關技術（包含／延伸）**：[[Nuxt 檔案架構]]

## 參考來源
- Nuxt 4 Official Documentation - Creating a Builder (`/docs/4.x/guide/going-further/builders`)
