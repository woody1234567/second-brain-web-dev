---
title: JWT
created: 2026-12-28
updated: 2026-12-28
type: concept
domain: 後端
aliases:
  - JSON Web Token
  - JWS
  - JSON Web Signature
tags:
  - concept
  - authentication
  - authorization
  - security
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> JWT（JSON Web Token，RFC 7519）是一種以 JSON 格式安全傳遞聲明（Claims）的開放標準，通常透過 JWS（RFC 7515）進行數位簽章以確保資料完整性與來源可信度。

## 核心機制與特徵
- **三段式結構（JWS Compact Serialization）**：由 `Header.Payload.Signature` 以 `.` 連接並經 Base64URL 編碼組成。
  - **Header**：描述簽章演算法（`alg`，如 `RS256`、`ES256`、`EdDSA`）、Token 類型（`typ`，如 `JWT` 或 RFC 9068 的 `at+jwt`）與金鑰識別碼（`kid`）。
  - **Payload**：承載標準聲明（Registered Claims，如 `iss`、`sub`、`aud`、`exp`、`nbf`、`iat`、`jti`）與自訂業務聲明。
  - **Signature**：以密鑰或私鑰對 Header 與 Payload 簽章，防止內容遭竄改。
- **無狀態與分散式驗證**：搭配非對稱式簽章與 [[JWKS]]，Resource Server 可在本地快取公鑰直接驗證 JWT，無須每次回呼 Authorization Server。
- **驗證不等於解碼**：必須同時驗證簽章、允許演算法白名單、`iss`、`aud`、`exp`、`typ` 等 Claims，不可僅做 Base64URL 解碼。

## 常見對比與誤區
- **與相近概念差異**：
  - **JWT vs. Opaque Token**：JWT 本身攜帶可解析且可驗證的 Claims；Opaque Token 為不透明隨機字串，需透過 [[Token Introspection 與 Revocation|Token Introspection]] 向授權伺服器查詢狀態。
  - **JWT vs. JWS / JWE**：JWT 是資料格式規範；實際應用通常以 JWS（簽章，確保完整性，Payload 僅編碼未加密）或 JWE（加密，確保機密性）承載。
- **常見誤區**：
  - **誤以為 JWT 內容是加密的**：JWS 格式的 JWT 僅經 Base64URL 編碼，任何人都可解碼讀取 Payload，不應在其中存放機密資訊。
  - **誤以為登出後 JWT 會立即失效**：在無狀態驗證下，已簽發的 JWT 在 `exp` 到期前仍可通過簽章驗證，需搭配短效期、Denylist 或帳號狀態檢查。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[OAuth]]、[[OpenID Connect（OIDC）|OIDC]]
- **下層／相關技術（包含／延伸）**：[[JWKS]]、[[Access Token]]、[[ID Token]]

## 參考來源
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 7515 — JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
