---
title: Access Token
created: 2026-12-28
updated: 2026-12-28
type: concept
domain: 後端
aliases:
  - 存取權杖
tags:
  - concept
  - oauth
  - authorization
  - security
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Access Token 是 OAuth 授權架構中用來代表授權範圍（Scope）與有效期限的憑證，由 Client 攜帶並向 Resource Server 請求存取受保護的 API 資源。

## 核心機制與特徵
- **用途與傳遞**：通常透過 HTTP `Authorization: Bearer <token>` 標頭傳送（RFC 6750）；RFC 9700 與 OAuth 2.1 明確禁止透過 URL Query String 傳遞。
- **格式彈性**：OAuth 不強制規定格式，實務上常見採用非對稱簽署的 [[JWT]]（如 RFC 9068 定義 `typ: "at+jwt"`）或 Opaque Token。
- **短效期設計**：為降低憑證外洩風險，通常設定較短的有效期限（例如 5～15 分鐘），過期後由 Client 透過 [[Refresh Token]] 換發新憑證。
- **權限檢查**：Resource Server 必須驗證簽章或狀態、有效期限、`iss`、`aud` 與所需的 `scope`／權限。

## 常見對比與誤區
- **與相近概念差異**：
  - **Access Token vs. ID Token**：Access Token 用於「授權存取 API」（給 Resource Server 驗證）；[[ID Token]] 用於「證明使用者身分」（給 OIDC Client 驗證），兩者不可混用。
  - **Access Token vs. Refresh Token**：Access Token 頻繁送往各 Resource Server；[[Refresh Token]] 僅送往 Authorization Server 換發新憑證，嚴禁送往 Resource Server。
- **常見誤區**：
  - **將 Access Token 存入瀏覽器 `localStorage`**：容易遭 [[XSS 與 CSRF|XSS]] 攻擊竊取；瀏覽器應用應優先考慮 [[BFF（Backend for Frontend）|BFF]] 架構或極短效期搭配嚴格安全防護。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[OAuth]]
- **下層／相關技術（包含／延伸）**：[[JWT]]、[[JWKS]]、[[Refresh Token]]、[[DPoP]]

## 參考來源
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
