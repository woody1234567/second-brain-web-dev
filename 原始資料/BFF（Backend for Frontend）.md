---
title: BFF（Backend for Frontend）
tags:
  - Software-Architecture
  - Backend
  - Authentication
  - Security
  - Nuxt
aliases:
  - Backend for Frontend
  - 前端專屬後端
---

# BFF（Backend for Frontend）

## 1. 基本概念

BFF 全名為 Backend for Frontend（前端專屬後端），是一種在前端應用程式與核心後端服務之間，建立專屬後端服務的架構設計模式。

其核心理念是：

> 讓不同的前端應用擁有符合自身需求的後端介面，不需要直接處理底層服務的複雜性。

BFF 常見於：

- Microservices Architecture
- Web Application
- Mobile Application
- [[OAuth 2.1]]
- [[OIDC]]
- [[SSO]]
- Nuxt / Next.js 全端應用程式

---

## 2. 傳統架構與 BFF 架構

### 2.1 傳統前後端分離架構

```mermaid
flowchart TD
    W[Web Application]
    M[Mobile Application]

    A[Auth API]
    U[User API]
    O[Order API]

    W --> A
    W --> U
    W --> O

    M --> A
    M --> U
    M --> O
```

前端直接與各個後端 API 溝通。

前端需要自行處理：

- Authentication
- Token Management
- API Request
- Data Aggregation
- Error Handling

當後端服務數量增加時，前端的開發與維護成本也可能隨之增加。

### 2.2 BFF 架構

```mermaid
flowchart TD
    W[Web Application]
    M[Mobile Application]

    WB[Web BFF]
    MB[Mobile BFF]

    A[Auth Service]
    U[User Service]
    O[Order Service]

    W --> WB
    M --> MB

    WB --> A
    WB --> U
    WB --> O

    MB --> A
    MB --> U
    MB --> O

    style WB fill:#0d9488,color:#fff
    style MB fill:#0d9488,color:#fff
```

前端只需要與自己的 BFF 溝通，由 BFF 負責串接與整合底層服務。

Web 與 Mobile 可以使用不同的 BFF，以符合各自的資料格式、效能與使用情境需求。

---

## 3. BFF 的主要職責

| 職責 | 說明 |
|---|---|
| API Aggregation | 整合多個後端 API |
| Data Transformation | 轉換資料格式 |
| Authentication | 處理登入與身分驗證流程 |
| Session Management | 管理使用者登入狀態 |
| Token Management | 管理 Access Token 與 Refresh Token |
| API Proxy | 代理後端 API 請求 |
| Error Handling | 統一錯誤回應 |
| Caching | 快取適合重複使用的資料 |

### API Aggregation 範例

假設會員首頁需要：

- 使用者資料
- 訂單紀錄
- 通知訊息

傳統架構需要由前端分別取得資料。

```mermaid
flowchart LR
    F[Frontend]
    F --> U[User API]
    F --> O[Order API]
    F --> N[Notification API]
```

使用 BFF 後，前端只需要呼叫單一 API。

```mermaid
flowchart LR
    F[Frontend] -->|GET /api/dashboard| B[BFF]
    B --> U[User API]
    B --> O[Order API]
    B --> N[Notification API]

    style B fill:#0d9488,color:#fff
```

BFF 負責整合各個服務的回應，再回傳前端所需要的資料。

---

## 4. BFF 與 OAuth / OIDC

在 OAuth 與 OIDC 架構中，BFF 的重要價值之一，是避免讓瀏覽器直接持有 OAuth Token。

相關技術：

- [[OAuth 2.1]]
- [[OIDC]]
- [[PKCE]]
- [[Access Token]]
- [[Refresh Token]]
- [[ID Token]]
- [[Session]]
- [[Cookie]]

### 4.1 不使用 BFF 的架構

```mermaid
flowchart TD
    subgraph Browser
        F[Frontend Application]
        AT[Access Token]
        RT[Refresh Token]
    end

    A[Authorization Server]
    R[Resource Server]

    F <-->|OAuth / OIDC| A
    F -->|Bearer Access Token| R

    style AT fill:#dc2626,color:#fff
    style RT fill:#dc2626,color:#fff
```

在此架構中，瀏覽器端應用程式本身就是 OAuth Public Client。

瀏覽器可能需要管理：

- Access Token
- Refresh Token（若有核發）
- PKCE Code Verifier
- Token Expiration
- Token Refresh

如果發生 [[XSS]] 攻擊，瀏覽器中的 Token 可能遭到竊取。

尤其不應將具有高度敏感性的長效憑證任意儲存在 Local Storage 中。

### 4.2 使用 BFF 的架構

```mermaid
flowchart TD
    F[Browser / Frontend]

    subgraph BFF[Backend for Frontend]
        S[Session Management]
        T[Token Management]
        P[API Proxy]
    end

    A[Authorization Server]
    R[Resource Server]
    DB[(Session Store)]

    F <-->|HttpOnly Session Cookie| BFF
    BFF <-->|OAuth / OIDC| A
    BFF -->|Bearer Access Token| R
    BFF <--> DB

    style BFF fill:#0d9488,color:#fff
```

在此架構下：

- BFF 本身是 OAuth Confidential Client。
- OAuth Client Secret 或其他客戶端憑證保留於伺服器端。
- Access Token 與 Refresh Token 由 BFF 管理。
- Browser 只持有應用程式的 Session Cookie。
- Browser 不直接呼叫受保護的 Resource Server。
- BFF 代表使用者向 Resource Server 發送請求。

> BFF 將 OAuth Token 管理與瀏覽器端的 Session 管理解耦。

---

## 5. BFF 完整登入流程

### 5.1 Authorization Code Flow + PKCE

假設：

- Frontend：Vue
- BFF：Nuxt Nitro Server
- Authorization Server：Better Auth
- Resource Server：Backend API
- Session Store：Redis

```mermaid
sequenceDiagram
    autonumber

    actor U as User
    participant B as Browser
    participant F as BFF
    participant A as Authorization Server
    participant S as Session Store

    U->>B: Click Login
    B->>F: GET /api/auth/login

    F->>F: Generate State
    F->>F: Generate Nonce
    F->>F: Generate PKCE Parameters

    F-->>B: Redirect to Authorization Endpoint
    B->>A: Authorization Request

    A-->>B: Display Login Page
    U->>B: Authenticate
    B->>A: Submit Credentials

    A-->>B: Redirect with Authorization Code
    B->>F: GET /api/auth/callback

    F->>F: Validate State
    F->>A: Exchange Code with PKCE and Client Authentication

    A-->>F: Access Token, ID Token, Refresh Token

    F->>F: Validate ID Token and Nonce
    F->>S: Create Session and Store Tokens

    F-->>B: Set Session Cookie and Redirect

    B-->>U: Login Success
```

### 5.2 登入流程說明

1. 使用者點擊登入。
2. Browser 向 BFF 發送登入請求。
3. BFF 產生 State、Nonce 與 PKCE 參數。
4. BFF 將 Browser 導向 Authorization Server。
5. 使用者於中央登入服務完成身分驗證。
6. Authorization Server 回傳 Authorization Code。
7. Browser 將 Authorization Code 傳回 BFF Callback Endpoint。
8. BFF 驗證 State。
9. BFF 使用 Authorization Code、Code Verifier 與客戶端憑證交換 Token。
10. BFF 驗證 ID Token。
11. BFF 建立伺服器端 Session 並儲存 Token。
12. BFF 將 Session Cookie 傳回 Browser。

在此過程中，OAuth Token 不需要暴露給前端 JavaScript。

---

## 6. BFF 的 API 存取流程

當使用者完成登入後，Browser 透過 Session Cookie 向 BFF 發送 API 請求。

```mermaid
sequenceDiagram
    autonumber

    participant B as Browser
    participant F as BFF
    participant S as Session Store
    participant R as Resource Server

    B->>F: GET /api/orders + Session Cookie

    F->>S: Verify Session
    S-->>F: Session Data and Access Token

    F->>R: GET /orders + Bearer Token

    R->>R: Validate Access Token
    R->>R: Check Permissions

    R-->>F: Order Data
    F-->>B: Order Data
```

### Browser 與 BFF

```http
GET /api/orders HTTP/1.1
Host: app.example.com
Cookie: session_id=SESSION_ID
```

### BFF 與 Resource Server

```http
GET /orders HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN
```

Browser 不需要知道真正的 Access Token，也不需要知道內部 Resource Server 的位置。

---

## 7. Refresh Token 更新機制

當 Access Token 到期時，BFF 可以使用 Refresh Token 向 Authorization Server 取得新的 Access Token。

```mermaid
sequenceDiagram
    autonumber

    participant B as Browser
    participant F as BFF
    participant S as Session Store
    participant A as Authorization Server
    participant R as Resource Server

    B->>F: API Request + Session Cookie
    F->>S: Get Session

    S-->>F: Access Token and Refresh Token

    alt Access Token Still Valid
        F->>R: API Request + Access Token
    else Access Token Expired
        F->>A: Refresh Token Request
        A-->>F: New Access Token
        F->>S: Update Tokens
        F->>R: API Request + New Access Token
    end

    R-->>F: API Response
    F-->>B: API Response
```

若 Authorization Server 採用 Refresh Token Rotation，BFF 也必須同步更新新的 Refresh Token。

若 Refresh Token 已經失效，則需要終止或重新驗證 Session，並要求使用者重新登入。

相關筆記：[[Refresh Token]]

---

## 8. BFF 與 API Gateway 的差異

| 比較項目 | BFF | API Gateway |
|---|---|---|
| 服務對象 | 特定前端應用 | 多個應用及服務 |
| 主要目的 | 配合前端需求 | 統一 API 存取入口 |
| API Aggregation | 主要功能之一 | 視需求而定 |
| Session Management | 經常負責 | 通常不負責 |
| Token Management | 可負責 | 通常負責驗證或轉送 |
| Rate Limiting | 可實作 | 常見功能 |
| OAuth Client | 可擔任 | 並非必要 |
| 部署方式 | 應用程式專屬 | 集中式部署較常見 |

BFF 與 API Gateway 並不是互相排斥的架構，可以同時存在。

```mermaid
flowchart TD
    W[Web Application]
    M[Mobile Application]

    WB[Web BFF]
    MB[Mobile BFF]

    A[Authorization Server]
    G[API Gateway]

    U[User Service]
    O[Order Service]
    P[Payment Service]

    W --> WB
    M --> MB

    WB <--> A
    MB <--> A

    WB --> G
    MB --> G

    G --> U
    G --> O
    G --> P

    style WB fill:#0d9488,color:#fff
    style MB fill:#0d9488,color:#fff
    style G fill:#7c3aed,color:#fff
```

- BFF：負責前端應用程式的需求。
- API Gateway：負責統一管理底層 API 的流量與存取。

相關筆記：[[API Gateway]]

---

## 9. 使用 Nuxt 實作 BFF

Nuxt 的 Nitro Server 可以直接承擔 Web BFF 的角色，不一定需要另外建立 Express 或 NestJS Server。

### 9.1 專案結構

```text
nuxt-app/
├── app/
│   ├── pages/
│   ├── components/
│   └── composables/
│
├── server/
│   ├── api/
│   │   ├── auth/
│   │   │   ├── login.get.ts
│   │   │   ├── callback.get.ts
│   │   │   ├── session.get.ts
│   │   │   └── logout.post.ts
│   │   ├── users.get.ts
│   │   └── orders.get.ts
│   │
│   ├── middleware/
│   └── utils/
│       ├── oauth.ts
│       ├── session.ts
│       └── token.ts
│
└── nuxt.config.ts
```

### 9.2 Nuxt 的架構定位

```mermaid
flowchart TD
    subgraph NuxtApplication[Nuxt Application]
        V[Vue Frontend]
        N[Nitro Server / BFF]

        V <-->|Session Cookie| N
    end

    A[Better Auth Server]
    R[Resource Server]
    D[(Redis Session Store)]

    N <--> A
    N --> R
    N <--> D
```

### 9.3 Frontend 呼叫 BFF

```typescript
const { data } = await useFetch('/api/orders')
```

Frontend 不需要自行管理 Access Token。

### 9.4 BFF 呼叫 Resource Server

```typescript
// server/api/orders.get.ts

export default defineEventHandler(async (event) => {
  const session = await requireSession(event)

  const accessToken = await getValidAccessToken(session)

  return await $fetch('https://api.example.com/orders', {
    headers: {
      Authorization: `Bearer ${accessToken}`
    }
  })
})
```

其中：

- `requireSession()`：驗證使用者的 Session。
- `getValidAccessToken()`：取得有效的 Access Token，必要時執行 Token Refresh。
- `$fetch()`：向 Resource Server 發送請求。

上述程式碼僅為架構示意，輔助函式及正式環境的安全機制需要另外實作。

---

## 10. BFF 的安全設計

### 10.1 Session Cookie

Browser 與 BFF 之間使用 Session Cookie。

```http
Set-Cookie: __Host-session=SESSION_ID;
    HttpOnly;
    Secure;
    SameSite=Lax;
    Path=/
```

| Cookie 屬性 | 用途 |
|---|---|
| HttpOnly | 防止 JavaScript 直接讀取 Cookie |
| Secure | 僅允許透過 HTTPS 傳輸 |
| SameSite | 限制跨站請求攜帶 Cookie |
| Path | 限制 Cookie 的適用路徑 |
| Max-Age / Expires | 控制 Cookie 存續時間 |

`__Host-` 前綴要求 Secure、Path=/，且不能設定 Domain 屬性。

### 10.2 安全防護措施

- 使用 HTTPS
- 使用 HttpOnly Cookie
- 使用適當的 SameSite 設定
- 實作 [[CSRF]] Protection
- 使用 [[PKCE]] S256
- 驗證 OAuth State
- 驗證 OIDC Nonce
- 驗證 ID Token Signature 與 Claims
- 安全儲存 OAuth Token
- 實作 Session Expiration
- 實作 Session Revocation
- 使用 Refresh Token Rotation（若支援）
- 限制 API Proxy 的目標服務
- 避免在 Log 中記錄敏感 Token
- 防止 Session Fixation

### 10.3 BFF 並不能完全消除 XSS

BFF 可以降低 OAuth Token 遭到瀏覽器端惡意 JavaScript 直接竊取的風險。

但惡意 JavaScript 仍可能利用使用者目前的登入狀態，向 BFF 發送請求。

因此仍需要：

- Content Security Policy（CSP）
- Input Validation
- Output Encoding
- Dependency Security
- Resource Server Authorization

---

## 11. BFF 的優點與缺點

### 優點

- 降低 OAuth Token 外洩風險。
- 降低前端開發複雜度。
- 集中管理使用者 Session。
- 隱藏內部微服務的實作細節。
- 同源部署時可減少 CORS 問題。
- 可以根據不同前端需求設計 API。
- 允許前端與核心後端獨立演進。
- 適合與中央身分驗證服務整合。

### 缺點

- 增加一層網路延遲。
- 增加伺服器負載。
- 增加 Session Store 管理成本。
- 需要額外維護後端程式。
- 需要防範 CSRF。
- 可能造成不同 BFF 之間的重複開發。
- 需要考慮水平擴展與服務可用性。

---

## 12. 中央 Authentication Server + BFF 架構

假設企業內部有多個獨立應用程式：

- ERP
- CRM
- Admin Portal

各應用程式都擁有自己的 BFF，並共用中央 Authorization Server。

```mermaid
flowchart TD
    subgraph IdentityPlatform[Central Identity Platform]
        A[Better Auth]
        U[(User Database)]
        A <--> U
    end

    subgraph ERP[ERP Application]
        E1[ERP Frontend]
        E2[ERP BFF]
        E3[(ERP Session Store)]
        E1 <-->|Cookie| E2
        E2 <--> E3
    end

    subgraph CRM[CRM Application]
        C1[CRM Frontend]
        C2[CRM BFF]
        C3[(CRM Session Store)]
        C1 <-->|Cookie| C2
        C2 <--> C3
    end

    subgraph Admin[Admin Portal]
        P1[Admin Frontend]
        P2[Admin BFF]
        P3[(Admin Session Store)]
        P1 <-->|Cookie| P2
        P2 <--> P3
    end

    E2 <-->|OAuth / OIDC| A
    C2 <-->|OAuth / OIDC| A
    P2 <-->|OAuth / OIDC| A

    E2 --> G[API Gateway]
    C2 --> G
    P2 --> G

    G --> R[Resource Servers]
```

### 架構設計原則

1. 中央化身分驗證（Centralized Authentication）
2. 各應用程式獨立管理 Session。
3. 每個 BFF 註冊為獨立的 OAuth Client。
4. OAuth Token 保留於各自的伺服器端。
5. 不同應用程式不需要共用 Access Token。
6. 不同應用程式不需要共用 Session Cookie。
7. 透過 OIDC 實現 SSO。
8. Resource Server 獨立驗證 Access Token 與存取權限。

---

## 13. SSO 單一登入流程

當使用者已經登入 ERP，接著開啟 CRM 時，可以利用中央 Authentication Server 既有的登入狀態完成 SSO。

```mermaid
sequenceDiagram
    autonumber

    actor U as User
    participant E as ERP BFF
    participant A as Central Auth Server
    participant C as CRM BFF

    U->>E: Login to ERP
    E-->>U: Redirect to Auth Server
    U->>A: Authenticate
    A->>A: Create Identity Session
    A-->>U: Redirect with Authorization Code
    U->>E: Deliver Authorization Code
    E->>A: Exchange Authorization Code
    A-->>E: Tokens
    E->>E: Create ERP Session
    E-->>U: ERP Login Success

    U->>C: Open CRM
    C-->>U: Redirect to Auth Server
    U->>A: Authorization Request

    A->>A: Check Existing Identity Session
    Note over U,A: 通常不需要重新輸入帳號密碼

    A-->>U: Redirect with Authorization Code
    U->>C: Deliver Authorization Code
    C->>A: Exchange Authorization Code
    A-->>C: Tokens

    C->>C: Create CRM Session
    C-->>U: CRM Login Success
```

ERP 與 CRM 雖然共用中央登入服務，但各自擁有獨立的 Session 與 Token。

是否需要重新驗證，仍取決於中央登入服務的 Session 狀態、授權政策與應用程式要求。

---

## 14. 各項技術的架構定位

| 技術 | 架構定位 |
|---|---|
| Better Auth | 中央身分驗證及授權服務 |
| [[OAuth 2.1]] | 資源授權框架 |
| [[OIDC]] | 使用者身分驗證協定 |
| [[PKCE]] | 保護授權碼交換流程 |
| [[Access Token]] | 存取受保護的 API |
| [[Refresh Token]] | 更新 Access Token |
| [[ID Token]] | 向 Client 提供使用者身分資訊 |
| [[JWKS]] | 提供公開金鑰以供 Token 簽章驗證 |
| BFF | 前端專屬後端及 Token 管理者 |
| [[Session]] | 維持應用程式登入狀態 |
| [[Cookie]] | 傳遞 Session 識別資訊 |
| [[Redis]] | 伺服器端 Session 儲存選項 |
| [[API Gateway]] | 集中管理 API 存取與流量 |
| [[Resource Server]] | 提供受保護的資源 |

---

## 15. 核心觀念總結

> BFF 是前端應用程式的一部分，但運行於伺服器端。

在 OAuth 與 OIDC 架構中，BFF 將瀏覽器與 OAuth Token 隔離，使瀏覽器使用 Session Cookie 維持登入狀態，而由伺服器負責管理 Token 與存取後端資源。

推薦的 Web Application 架構：

- 中央化身分驗證
- 分散式 Session 管理
- 伺服器端 Token 管理
- 前端專屬 API
- 標準化資源授權

---

## 16. 相關筆記

### Authentication & Authorization

- [[Authentication]]
- [[Authorization]]
- [[OAuth 2.0]]
- [[OAuth 2.1]]
- [[OIDC]]
- [[PKCE]]
- [[Access Token]]
- [[Refresh Token]]
- [[ID Token]]
- [[JWT]]
- [[JWKS]]
- [[SSO]]
- [[Session]]
- [[Cookie]]

### Security

- [[XSS]]
- [[CSRF]]
- [[CORS]]
- [[Content Security Policy]]

### Software Architecture

- [[API Gateway]]
- [[Microservices Architecture]]
- [[Reverse Proxy]]
- [[Nuxt]]
- [[Nitro]]
- [[Better Auth]]
- [[Redis]]

---

## 17. 參考資料

- [IETF RFC 10017 — OAuth 2.0 for Browser-Based Applications](https://datatracker.ietf.org/doc/html/rfc10017)
- [OAuth 2.1 Specification Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [Nuxt Documentation](https://nuxt.com/docs)
- [Better Auth Documentation](https://www.better-auth.com/docs)