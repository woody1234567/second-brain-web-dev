---
title: XSS 與 CSRF
created: 2026-12-28
updated: 2026-12-28
type: concept
domain: 後端
aliases:
  - XSS
  - CSRF
  - Cross-Site Scripting
  - Cross-Site Request Forgery
tags:
  - concept
  - security
  - web
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> XSS（跨站腳本攻擊）是攻擊者在受害者瀏覽器中執行惡意 JavaScript；CSRF（跨站請求偽造）則是誘導已登入使用者的瀏覽器在不知情下對目標網站發送非預期請求。

## 核心機制與特徵
- **XSS（Cross-Site Scripting）**：
  - 惡意腳本與應用共享相同的 Origin 權限，可讀取 `localStorage`、`sessionStorage`、DOM 內容並呼叫 API（RFC 10017 將其列為瀏覽器端 OAuth 應用的核心威脅模型）。
  - 防護手段：嚴格輸出編碼、避免危險 DOM 操作、設定 Content Security Policy（CSP）與最小化第三方腳本權限。
- **CSRF（Cross-Site Request Forgery）**：
  - 利用瀏覽器會自動在跨站請求附帶 Cookie 的特性，偽造狀態變更請求；在 OAuth 授權流程中也可能發生登入/授權 CSRF。
  - 防護手段：`SameSite` Cookie、Anti-CSRF Token、驗證 `Origin`/`Referer`，以及在 OAuth/OIDC 流程中強制驗證 `state` 參數。

## 常見對比與誤區
- **與相近概念差異**：
  - **XSS 是「注入並執行程式碼」**，一旦發生，同源下的諸多防線（包含 CSRF Token）都可能被繞過；**CSRF 是「借用瀏覽器自動附帶的憑證發送請求」**，攻擊者無法讀取回應內容。
- **常見誤區**：
  - **誤以為導入 [[BFF（Backend for Frontend）|BFF]] 就能完全防禦 XSS**：BFF 能防止惡意腳本直接竊取 OAuth Token，但無法阻止惡意腳本以現有 Session Cookie 呼叫 BFF API。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[OAuth]]、[[BFF（Backend for Frontend）|BFF]]
- **下層／相關技術（包含／延伸）**：[[Session 與 Cookie]]、[[PKCE]]

## 參考來源
- [RFC 10017 — OAuth 2.0 for Browser-Based Applications](https://datatracker.ietf.org/doc/html/rfc10017)
- [OWASP Cross-Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss/)
- [OWASP Cross-Site Request Forgery (CSRF)](https://owasp.org/www-community/attacks/csrf)
