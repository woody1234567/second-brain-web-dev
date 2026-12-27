---
aliases:
  - OAuth 2.0
  - OAuth 2.1
  - Open Authorization
tags:
  - authentication
  - authorization
  - security
  - software-architecture
created: 2026-12-26
---

# OAuth — Open Authorization

> [!abstract] 核心概念
> OAuth 是一套**委派授權（Delegated Authorization）框架**，讓應用程式無須取得使用者的帳號密碼，即可在授權範圍內存取受保護資源。OAuth 解決「可以存取什麼」的問題；[[OIDC]] 則解決「使用者是誰」的問題。

## 1. 為什麼需要 OAuth？

例如，第三方行事曆應用程式需要讀取 Google Calendar：

- 傳統方式：使用者將 Google 帳密交給應用程式，容易造成過度授權與帳密外洩。
- OAuth：使用者在 Google 的授權服務登入並同意授權，應用程式只取得限定範圍的 Access Token。
- 使用者可以撤銷對特定應用程式的授權，而不必更改原始帳密。

## 2. 四個核心角色

| 角色 | 職責 | 行事曆範例 |
| --- | --- | --- |
| Resource Owner | 擁有或能授權存取資源 | 使用者 |
| Client | 請求存取受保護資源的應用程式 | Nuxt 行事曆 App |
| Authorization Server (AS) | 驗證使用者、處理授權並簽發 Token | Google 授權服務 |
| Resource Server (RS) | 提供受保護 API，驗證 Token 與權限 | Google Calendar API |

```mermaid
flowchart TD
    U[Resource Owner] -->|使用應用程式| C[Client]
    U -->|登入與授權| AS[Authorization Server]
    C -->|請求授權與交換 Token| AS
    AS -->|Access Token| C
    C -->|攜帶 Access Token 呼叫 API| RS[Resource Server]
    RS -->|回傳受保護資源| C
```

AS 與 RS 是邏輯角色，可以分開部署，也可以由同一服務提供。

## 3. 核心名詞

| 名詞 | 說明 |
| --- | --- |
| Client ID | Client 的公開識別碼 |
| Client Secret | 機密型 Client 可使用的驗證憑證，不應放在瀏覽器或公開 App 中 |
| Redirect URI | 授權完成後，瀏覽器返回 Client 的網址 |
| Scope | 請求或獲准的權限範圍 |
| Authorization Code | 短效、一次性使用的授權碼 |
| Access Token | 存取受保護 API 的憑證 |
| [[Refresh Token]] | 用來交換新的 Access Token |
| State | 關聯授權請求與回應，可用於防範 CSRF |
| [[PKCE]] | 將授權碼與發起請求的 Client 實例綁定，防止授權碼遭不當兌換 |

### Scope 範例

以下為自訂 API 的示意權限名稱：

```text
calendar.read
calendar.write
profile.read
orders.read
orders.write
```

只取得 `calendar.read` 的 Client 不應能新增或刪除行事曆資料。Resource Server 必須實際執行權限檢查。

## 4. Authorization Code Flow with PKCE

現代 Web、SPA 與原生 App 的主要授權流程。

```mermaid
sequenceDiagram
    actor U as User / Browser
    participant C as Client
    participant AS as Authorization Server
    participant RS as Resource Server
    U->>C: 開始登入或授權
    Note over C: 產生 state、code_verifier 與 code_challenge
    C-->>U: Redirect to authorization endpoint
    U->>AS: GET /authorize (challenge, scope, state)
    AS-->>U: 登入與同意授權（視需要）
    U->>AS: 完成登入與授權
    AS-->>U: Redirect URI (code, state)
    U->>C: Callback (code, state)
    Note over C: 驗證 state
    C->>AS: POST /token (code, verifier)
    Note over AS: 驗證授權碼、PKCE 與 Client
    AS-->>C: Access Token / optional Refresh Token
    C->>RS: API request with Access Token
    RS-->>C: 受保護資源
```

### Step 1：發起授權請求

Client 產生隨機 `state`、`code_verifier`，並使用 S256 計算 `code_challenge`：

```text
code_challenge = BASE64URL(SHA256(code_verifier))
```

透過瀏覽器導向 AS（端點與參數值為示意）：

```http
GET /authorize?
  response_type=code
  &client_id=my-app
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
  &scope=calendar.read
  &state=RANDOM_STATE
  &code_challenge=CHALLENGE
  &code_challenge_method=S256
```

### Step 2：使用者登入並授權

AS 驗證使用者身分，視需要取得授權同意。Client 不會接觸使用者在 AS 輸入的密碼。

### Step 3：回傳 Authorization Code

```http
HTTP/1.1 302 Found
Location: https://app.example.com/callback?code=AUTH_CODE&state=RANDOM_STATE
```

Client 驗證回傳的 `state`，確認回應對應原先的請求。

### Step 4：交換 Token

```http
POST /token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=AUTH_CODE&client_id=my-app&redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback&code_verifier=ORIGINAL_VERIFIER
```

機密型 Client 另外依其設定執行客戶端驗證，例如使用 Client Secret 或私鑰。

### Step 5：取得 Token

```json
{
  "access_token": "ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "REFRESH_TOKEN",
  "scope": "calendar.read"
}
```

Refresh Token 是否簽發取決於伺服器政策。上述有效期限只是示例。

### Step 6：存取受保護資源

```http
GET /api/calendar
Authorization: Bearer ACCESS_TOKEN
```

RS 驗證 Token 的有效性、適用資源與 Scope 後，才回傳資料。

> [!important] 為什麼不直接回傳 Access Token？
> 將授權碼透過瀏覽器回傳，再以 PKCE 交換 Token，可減少 Token 暴露於前端重新導向流程的風險。即使授權碼被攔截，缺少正確的 `code_verifier` 也無法直接兌換 Token。

## 5. 三種 Token 的差異

| Token | 接收與使用者 | 功能 |
| --- | --- | --- |
| Access Token | Client → Resource Server | 存取受保護 API |
| Refresh Token | Client → Authorization Server | 更新 Access Token |
| ID Token | OIDC Provider → Client | 驗證登入使用者的身分 |

- Access Token 可採 JWT 或 Opaque Token，OAuth 不限制其格式。
- ID Token 由 [[OIDC]] 定義，不應拿來替代 Access Token 呼叫一般受保護 API。
- [[JWKS]] 可用於取得驗證已簽署 JWT 所需的公開金鑰；Opaque Token 則可能透過 Token Introspection 驗證。

## 6. Grant Types（授權模式）

| Grant Type | 情境 | 現代使用建議 |
| --- | --- | --- |
| Authorization Code + PKCE | Web、SPA、Mobile App | 推薦 |
| Client Credentials | Server-to-Server、機器對機器 | 推薦於適當情境 |
| Device Authorization | 智慧電視、CLI、輸入受限裝置 | 特定情境（RFC 8628 擴充） |
| Refresh Token | 更新 Access Token | 視政策使用 |
| Implicit Grant | 早期 SPA | 不建議 |
| Resource Owner Password Credentials | Client 直接取得使用者帳密 | 不得用於新設計 |

Authorization Code 通常代表使用者委派授權；Client Credentials 則代表 Client 自身取得授權，不代表某位登入使用者。

## 7. OAuth 2.0 vs. OAuth 2.1

| 比較項目 | OAuth 2.0 原始規範 | OAuth 2.1 |
| --- | --- | --- |
| PKCE | 後續擴充 | 整合至授權碼流程 |
| Implicit Grant | 支援 | 移除 |
| Password Grant | 支援 | 移除 |
| Redirect URI | 原始規範較有彈性 | 嚴格比對（原生 App loopback port 有特定例外） |
| Refresh Token | 原始安全要求 | 加強重放防護，例如輪替或發送方綁定 |

> [!note] 規範狀態
> 截至 2026-12-26，OAuth 2.1 仍為 IETF Internet-Draft。新系統可依循 RFC 9700 的正式安全最佳實踐，而非將尚未定稿的 OAuth 2.1 草案視為已發布 RFC。

## 8. OAuth vs. OIDC

| | OAuth | OIDC |
| --- | --- | --- |
| 核心問題 | 可以存取什麼？ | 使用者是誰？ |
| 類型 | Authorization | Authentication |
| 主要憑證 | Access Token | ID Token |
| 典型用途 | API 授權 | 登入、聯合身分驗證 |

```mermaid
flowchart TD
    OIDC[OpenID Connect - 身分驗證] --> OAuth[OAuth - 委派授權]
    OAuth --> TLS[HTTPS / TLS - 安全傳輸]
```

## 9. Nuxt + Better Auth：獨立登入服務架構

```mermaid
flowchart TD
    U[User / Browser] --> A[App A]
    U --> B[App B]
    U --> C[App C]
    A -->|OAuth Client / OIDC RP| AS[Central Auth Server - Nuxt + Better Auth]
    B -->|OAuth Client / OIDC RP| AS
    C -->|OAuth Client / OIDC RP| AS
    AS --> DB[(Identity DB / Sessions / Grants)]
    A -->|Access Token| APIA[Resource Server A]
    B -->|Access Token| APIB[Resource Server B]
    C -->|Access Token| APIC[Resource Server C]
```

- Auth Server：集中管理註冊、登入、MFA、Session、Client、授權及 Token 簽發。
- 各 App：獨立註冊為 OAuth Client / OIDC Relying Party，管理自己的應用程式 Session。
- Resource Server：驗證 Access Token 與權限。
- SSO：透過中央登入服務的 Session 重複進行授權流程，必要時重新取得各 App 專用的 Token；不代表所有 App 共用同一個 Token。
- [[BFF]]：Nuxt 可採 BFF 架構，將 OAuth Token 保留於伺服器端，瀏覽器透過安全 Session Cookie 與 BFF 互動。
- 實作時需依採用的 Better Auth 版本確認 OAuth/OIDC Provider 設定與支援事項。

## 10. 學習路徑

- [ ] Authentication / Authorization / Session / Cookie
- [ ] OAuth 核心角色與 Grant Types
- [ ] Authorization Code Flow
- [ ] [[PKCE]] / State / CSRF
- [ ] JWT / JWS / [[JWKS]]
- [ ] [[OIDC]] / ID Token / Nonce
- [ ] [[Refresh Token]] / Token Rotation
- [ ] SSO / Identity Provider
- [ ] RBAC / ABAC / Scope
- [ ] [[BFF]] / Nuxt + Better Auth 實作

## 11. 延伸筆記

- [[OIDC]]
- [[PKCE]]
- [[Refresh Token]]
- [[JWT]]
- [[JWKS]]
- [[BFF]]
- [[SSO]]
- [[Authentication Server]]

## 12. 參考規範

- [RFC 6749 — OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749)
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 7636 — PKCE](https://www.rfc-editor.org/rfc/rfc7636)
- [RFC 8628 — Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628)
- [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [OAuth 2.1 — IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
