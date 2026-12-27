---
title: Session 與 Cookie
created: 2026-12-28
updated: 2026-12-28
type: concept
domain: 後端
aliases:
  - Session
  - Cookie
  - HttpOnly Cookie
tags:
  - concept
  - authentication
  - security
  - web
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Session 是在伺服器端（或加密憑證中）維持使用者狀態的機制，而 Cookie 則是瀏覽器與伺服器之間自動傳遞該狀態識別碼（Session ID）的標準 HTTP 載體。

## 核心機制與特徵
- **安全 Cookie 屬性**：用於傳遞登入狀態的 Cookie 應設定 `HttpOnly`（禁止 JavaScript 讀取，降低 [[XSS 與 CSRF|XSS]] 直接竊取風險）、`Secure`（僅限 HTTPS 傳輸）、`SameSite=Lax` 或 `Strict`（減緩 CSRF）。
- **`__Host-` 前綴**：強制要求同時具備 `Secure`、`Path=/` 且不可設定 `Domain` 屬性，防止子網域覆寫 Cookie（Cookie Tossing）。
- **Session Fixation 防護**：使用者完成登入或權限變更時，必須重新產生並輪替 Session ID。
- **在 BFF 架構中的角色**：[[BFF（Backend for Frontend）|BFF]] 將瀏覽器互動簡化為 `HttpOnly` Session Cookie，而將 [[Access Token]] 與 [[Refresh Token]] 安全保留於伺服器端 Session Store（如 Redis）。

## 常見對比與誤區
- **與相近概念差異**：
  - **Session Cookie vs. Token（localStorage）**：`HttpOnly` Cookie 無法被 JavaScript 讀取，能避免直接外洩原始憑證，但需要防範 CSRF；`localStorage` 不會自動隨跨站請求送出，但完全暴露於 XSS 攻擊下。
- **常見誤區**：
  - **誤以為 `HttpOnly` 能完全免疫 XSS**：雖然惡意腳本無法讀取 Cookie 值，但仍可利用瀏覽器自動附帶 Cookie 的特性，以受害者身分向同源 API 發送請求。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[BFF（Backend for Frontend）|BFF]]
- **下層／相關技術（包含／延伸）**：[[XSS 與 CSRF]]、[[SSO]]、[[TLS]]

## 參考來源
- [MDN Web Docs — Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
