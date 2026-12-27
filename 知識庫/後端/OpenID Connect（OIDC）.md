---
title: OpenID Connect（OIDC）
created: 2026-12-28
updated: 2026-12-28
type: knowledge
domain: 後端
source: 原始資料/OpenID Connect（OIDC）.md
status: processed
verification: verified
confidence: high
tags:
  - oidc
  - authentication
  - oauth
  - security
  - backend
aliases:
  - OIDC
  - OpenID Connect
---

> [!abstract] 核心摘要
> OpenID Connect（OIDC）是建立在 [[OAuth]] 2.0 之上的標準化身分驗證（Authentication）協定。透過標準化的 [[ID Token]]（[[JWT]] 格式）、UserInfo Endpoint 與 Discovery 機制，讓不同應用程式（Relying Party）能安全信任同一個 OpenID Provider，並實現跨應用的 [[SSO]]。

## 關鍵重點
- **定位互補**：OAuth 2.0 解決「授權（你可以存取什麼）」，OIDC 解決「身分驗證（你是誰）」，透過在 `scope` 中包含 `openid` 啟用。
- **ID Token 驗證強制要求**：收到 ID Token 後不可僅解碼 Payload，必須透過 [[JWKS]] 驗證簽章與演算法白名單，並檢查 `iss`、`aud`、`exp`、`iat` 與 `nonce`（及多 `aud` 時的 `azp`）。
- **唯一身分識別**：應使用 `iss + sub` 識別使用者，不可使用可能變更的 `email`。
- **三層安全保護**：`state` 防範授權回應 [[XSS 與 CSRF|CSRF]]、`nonce` 防範 ID Token 重放、[[PKCE]] 防範授權碼攔截攻擊。
- **SSO 與登出分離**：[[SSO]] 讓各應用各自建立本地 [[Session 與 Cookie|Session]] 與專用 Token；跨應用同步登出（SLO）需額外實作 RP-Initiated / Front-Channel / Back-Channel Logout。

## 詳細內容

### 1. OIDC 角色與架構

| 角色 | 英文名稱 | 職責 |
| --- | --- | --- |
| 使用者 | End User | 需要登入系統的使用者 |
| 身分提供者 | OpenID Provider（OP / IdP） | 驗證身分、維護中央 SSO Session 並簽發 Token |
| 應用程式 | Relying Party（RP / Client） | 信任 OP 驗證結果並建立本地 Application Session |
| 資源伺服器 | Resource Server（RS） | 驗證 [[Access Token]] 並提供受保護 API |

### 2. 三種 Token 與 Claims

| Token | 用途 | 接收者 | 備註 |
| --- | --- | --- | --- |
| [[ID Token]] | 證明使用者身分 | Client (RP) | 必為 [[JWT]]，含 `iss`、`sub`、`aud`、`exp`、`iat`、`nonce` |
| [[Access Token]] | 存取受保護資源 | Resource Server | 可為 JWT 或 Opaque Token，搭配 `scope` 檢查 |
| [[Refresh Token]] | 更新 Access Token | Authorization Server | 可透過 `offline_access` scope 請求，視政策核發 |

### 3. 完整登入與驗證流程（Authorization Code + PKCE + OIDC）

```mermaid
sequenceDiagram
    autonumber
    actor U as End User
    participant B as Browser
    participant RP as Client / RP
    participant OP as OpenID Provider

    U->>B: Click Login
    B->>RP: Initiate Login
    RP->>RP: Generate state, nonce, code_verifier, code_challenge
    RP-->>B: Redirect to Authorization Endpoint
    B->>OP: GET /authorize (scope=openid profile email, state, nonce, code_challenge)
    OP->>U: Authenticate (Password / Passkey / MFA)
    OP-->>B: Redirect with Authorization Code + state
    B->>RP: Callback Request
    RP->>RP: Validate state
    RP->>OP: POST /token (code, code_verifier, Client Auth)
    OP-->>RP: ID Token + Access Token + Optional Refresh Token
    RP->>OP: Retrieve JWKS if needed
    RP->>RP: Validate ID Token (Signature, iss, aud, exp, nonce)
    RP->>RP: Create Application Session
    RP-->>B: Set Session Cookie
```

### 4. State、Nonce 與 PKCE 的防禦分工

| 參數 | 保護對象 | 驗證時機 | 核心目的 |
| --- | --- | --- | --- |
| `state` | Authorization Response | Callback 階段 | 關聯請求與回應、防止 CSRF |
| `nonce` | [[ID Token]] | ID Token 驗證階段 | 綁定原始登入請求、防止 ID Token 重放 |
| `code_verifier` / `code_challenge` | Authorization Code | Token Exchange 階段 | 防止授權碼遭攔截或注入冒用 |

### 5. 核心 Endpoints 與 Discovery

- **Discovery（`/.well-known/openid-configuration`）**：提供 `issuer`、`authorization_endpoint`、`token_endpoint`、`userinfo_endpoint`、`jwks_uri` 等中繼資料；Client 須驗證回傳的 `issuer` 與預先信任的 Issuer 完全一致。
- **UserInfo Endpoint（`/userinfo`）**：以 Access Token 呼叫取得額外使用者資料，Client 須確認回應的 `sub` 與已驗證 ID Token 的 `sub` 一致。
- **JWKS Endpoint**：提供公鑰集合供 Client 驗證 ID Token 簽章並支援金鑰輪替。

### 6. SSO 與身分／授權責任分離

- **Authentication（OP 負責）**：確認「你是誰」，維護中央 SSO Session。
- **Authorization（App / RS 負責）**：透過 Scope、RBAC（角色）或 ABAC（屬性）決定「你可以做什麼」。
- **Web 應用最佳實踐**：建議採用 [[BFF（Backend for Frontend）|BFF]] 模式，由伺服器端（如 Nuxt Nitro Server）作為 Confidential Client 執行 OIDC 流程並保存 Token，瀏覽器僅持有安全的 `HttpOnly` Session Cookie。

## 範例與實作細節

### OIDC Discovery 回應示意
```json
{
  "issuer": "https://auth.example.com",
  "authorization_endpoint": "https://auth.example.com/authorize",
  "token_endpoint": "https://auth.example.com/token",
  "userinfo_endpoint": "https://auth.example.com/userinfo",
  "jwks_uri": "https://auth.example.com/jwks",
  "response_types_supported": ["code"],
  "scopes_supported": ["openid", "profile", "email"],
  "code_challenge_methods_supported": ["S256"],
  "id_token_signing_alg_values_supported": ["RS256"]
}
```

### ID Token Payload 範例
```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123456",
  "aud": "app-a",
  "iat": 1798200000,
  "exp": 1798203600,
  "nonce": "random-nonce",
  "name": "Example User",
  "email": "user@example.com",
  "email_verified": true
}
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - OpenID Connect Core 1.0：必要 Claims（`iss`, `sub`, `aud`, `exp`, `iat`）、`iss + sub` 身分識別原則、`nonce` 驗證、Pairwise Subject Identifier 與 UserInfo `sub` 比對要求。
>   - OpenID Connect Discovery 1.0（`.well-known/openid-configuration`）與 RP-Initiated Logout 規範。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：無；原文已正確區分概念架構與特定函式庫（Better Auth）實作細節。

## 關聯筆記
- [[OAuth]]
- [[PKCE]]
- [[JWKS]]
- [[Refresh Token]]
- [[BFF（Backend for Frontend）]]
- [[ID Token]]
- [[Access Token]]
- [[JWT]]
- [[SSO]]
- [[Session 與 Cookie]]
- [[XSS 與 CSRF]]

## 參考來源
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
