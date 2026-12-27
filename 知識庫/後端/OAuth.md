---
title: OAuth
created: 2026-12-28
updated: 2026-12-28
type: knowledge
domain: 後端
source: 原始資料/OAuth.md
status: processed
verification: verified
confidence: high
tags:
  - oauth
  - authorization
  - security
  - backend
aliases:
  - OAuth 2.0
  - OAuth 2.1
  - Open Authorization
---

> [!abstract] 核心摘要
> OAuth 是一套**委派授權（Delegated Authorization）框架**，讓應用程式無須取得使用者的帳號密碼，即可在授權範圍（Scope）內存取受保護資源。OAuth 解決「可以存取什麼」的授權問題，而建立於其上的 [[OpenID Connect（OIDC）|OIDC]] 則解決「使用者是誰」的身分驗證問題。

## 關鍵重點
- **四個核心角色**：Resource Owner（資源擁有者）、Client（應用程式）、Authorization Server（AS，負責驗證與核發憑證）與 Resource Server（RS，負責驗證憑證並提供 API）。
- **標準授權流程**：現代 Web、SPA 與原生 App 應全面採用 **Authorization Code Flow + [[PKCE]]（`S256`）**，並搭配 `state` 防範 [[XSS 與 CSRF|CSRF]]。
- **三種憑證分工明確**：[[Access Token]] 用於存取 RS API；[[Refresh Token]] 僅送往 AS 更新 Access Token；[[ID Token]] 由 OIDC 定義，用於向 Client 證明使用者身分，不可替代 Access Token。
- **棄用不安全模式（RFC 9700 / OAuth 2.1）**：移除 Implicit Grant 與 Resource Owner Password Credentials（ROPC），要求 Redirect URI 精確比對，並禁止在 URL Query String 傳遞 Bearer Token。
- **規範現況**：OAuth 2.0 安全最佳實踐已正式發布為 **RFC 9700（BCP 240）**；OAuth 2.1 截至 2026 年 12 月仍為 IETF Internet-Draft（`draft-ietf-oauth-v2-1-18`）。

## 詳細內容

### 1. 系統角色與互動關係

```mermaid
flowchart TD
    U[Resource Owner] -->|使用應用程式| C[Client]
    U -->|登入與授權| AS[Authorization Server]
    C -->|請求授權與交換 Token| AS
    AS -->|Access Token| C
    C -->|攜帶 Access Token 呼叫 API| RS[Resource Server]
    RS -->|回傳受保護資源| C
```

| 角色 | 職責 | 常見實例 |
| --- | --- | --- |
| Resource Owner | 擁有或可授權存取資源的主體 | 終端使用者 |
| Client | 請求存取受保護資源的應用程式 | Web App / [[BFF（Backend for Frontend）\|BFF]] / Mobile App |
| Authorization Server (AS) | 驗證使用者、處理授權同意並簽發 Token | 中央身分驗證服務 |
| Resource Server (RS) | 提供受保護 API，驗證 Token 有效性與權限 | 後端業務 API |

### 2. 核心名詞與參數

| 名詞 | 說明 |
| --- | --- |
| `client_id` / `client_secret` | Client 的公開識別碼，以及僅限 Confidential Client 於伺服器端持有的機密憑證 |
| `redirect_uri` | 授權完成後瀏覽器返回 Client 的網址（依 RFC 9700 須採精確字串比對） |
| `scope` | 請求或獲准的權限範圍（如 `calendar.read`），Resource Server 須實際驗證 |
| Authorization Code | 短效、一次性使用的授權碼，用於向 Token Endpoint 換取 Token |
| `state` | 關聯授權請求與 Callback 回應，用於防範授權流程的 [[XSS 與 CSRF\|CSRF]] |
| [[PKCE]] | 透過 `code_verifier` 與 `code_challenge` 將授權碼綁定至發起請求的 Client 實例 |

### 3. Authorization Code Flow with PKCE

```mermaid
sequenceDiagram
    actor U as User / Browser
    participant C as Client
    participant AS as Authorization Server
    participant RS as Resource Server
    U->>C: 開始登入或授權
    Note over C: 產生 state、code_verifier 與 code_challenge (S256)
    C-->>U: Redirect to /authorize
    U->>AS: GET /authorize (challenge, scope, state)
    AS-->>U: 登入與同意授權
    U->>AS: 完成登入與授權
    AS-->>U: Redirect URI (code, state)
    U->>C: Callback (code, state)
    Note over C: 驗證 state
    C->>AS: POST /token (code, code_verifier)
    Note over AS: 驗證授權碼、PKCE 與 Client
    AS-->>C: Access Token / optional Refresh Token
    C->>RS: API request with Bearer Access Token
    RS-->>C: 受保護資源
```

### 4. Grant Types（授權模式）比較

| Grant Type | 適用情境 | 現代安全建議 |
| --- | --- | --- |
| Authorization Code + PKCE | Web、SPA、Mobile App | **推薦**（RFC 9700 強制 Public Client 使用） |
| Client Credentials | Server-to-Server、機器對機器 | **推薦**（代表 Client 自身，非終端使用者） |
| Device Authorization | 智慧電視、CLI、輸入受限裝置 | 特定情境（RFC 8628） |
| Refresh Token | 延長授權、換發 Access Token | 搭配 Rotation 或 Sender-Constrained（[[DPoP]] / mTLS） |
| Implicit Grant | 早期 SPA | **已棄用／移除** |
| Resource Owner Password Credentials | Client 直接收集使用者帳密 | **不得用於新設計** |

### 5. OAuth 2.0、RFC 9700 與 OAuth 2.1

| 比較項目 | OAuth 2.0（RFC 6749） | RFC 9700 / OAuth 2.1 |
| --- | --- | --- |
| PKCE | 後續擴充（RFC 7636） | 強制 Public Client 使用（`S256`），強烈建議所有 Client 使用 |
| Implicit / ROPC | 支援 | 棄用並移除 |
| Redirect URI 比對 | 允許部分彈性 | 要求精確比對（原生 App Loopback Port 另有特定規範） |
| Query String 傳遞 Bearer Token | 曾允許（不建議） | 明確禁止 |
| Refresh Token 防護 | 未強制 | Public Client 須採 Rotation 或 Sender-Constrained |

### 6. 與 OIDC 及 BFF 的分工

```mermaid
flowchart TD
    OIDC[OpenID Connect - 身分驗證] --> OAuth[OAuth - 委派授權]
    OAuth --> TLS[HTTPS / TLS - 安全傳輸]
```

- 在企業多應用架構中，由中央 Auth Server 集中管理登入與 Token 簽發；各 Web 應用可採 [[BFF（Backend for Frontend）|BFF]] 架構作為 Confidential Client，將 [[Access Token]] 與 [[Refresh Token]] 保留於伺服器端，瀏覽器僅持有 `HttpOnly` [[Session 與 Cookie|Session Cookie]]。
- [[SSO]] 是各應用透過中央 SSO Session 各自取得專用 Token，而非所有應用共用同一個 Token。

## 範例與實作細節

### 發起授權與交換 Token（HTTP 示意）
```http
GET /authorize?
  response_type=code
  &client_id=my-app
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
  &scope=calendar.read
  &state=RANDOM_STATE
  &code_challenge=CHALLENGE
  &code_challenge_method=S256 HTTP/1.1
Host: auth.example.com
```

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=AUTH_CODE&client_id=my-app&redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback&code_verifier=ORIGINAL_VERIFIER
```

```json
{
  "access_token": "ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "REFRESH_TOKEN",
  "scope": "calendar.read"
}
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - **RFC 9700（BCP 240，2025 年 1 月發布）**：正式確立強制 PKCE（`S256`）、棄用 Implicit 與 ROPC、精確 Redirect URI 比對，以及 Public Client Refresh Token Rotation / Sender-Constrained 要求。
>   - **OAuth 2.1**：截至 2026 年 12 月仍為 IETF Internet-Draft（`draft-ietf-oauth-v2-1-18`），尚未正式成為 RFC，核定後將取代 RFC 6749 與 RFC 6750。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：保留原筆記對 OAuth 2.1 草案狀態的精確說明，並補充 RFC 9700 已正式發布為 BCP 240 與最新草案版本資訊。

## 關聯筆記
- [[OpenID Connect（OIDC）]]
- [[PKCE]]
- [[Refresh Token]]
- [[BFF（Backend for Frontend）]]
- [[JWKS]]
- [[Access Token]]
- [[ID Token]]
- [[JWT]]
- [[DPoP]]
- [[XSS 與 CSRF]]
- [[TLS]]

## 參考來源
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 7636 — PKCE](https://www.rfc-editor.org/rfc/rfc7636)
- [RFC 8628 — Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628)
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
- [OAuth 2.1 — IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
