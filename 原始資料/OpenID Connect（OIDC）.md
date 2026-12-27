---
title: OpenID Connect (OIDC)
aliases:
  - OIDC
  - OpenID Connect
tags:
  - Authentication
  - Authorization
  - Security
  - OAuth
  - Architecture
---

# OpenID Connect（OIDC）

## 1. OIDC 是什麼？

OpenID Connect（OIDC）是一套建立在 OAuth 2.0 之上的身分驗證協定
（Authentication Protocol）。

OAuth 主要負責授權（Authorization），而 OIDC 則補足身分驗證
（Authentication）的能力。

OIDC 透過標準化的 ID Token、UserInfo Endpoint 及 Discovery Mechanism，
讓不同應用程式能夠信任同一個身分提供者（Identity Provider）。

### 1.1 核心用途

- 第三方登入（Third-party Login）
- 單一登入（Single Sign-On, SSO）
- 集中式身分驗證
- 跨應用程式身分管理
- 聯合身分驗證（Identity Federation）

### 1.2 OAuth 與 OIDC 的差異

| 比較項目 | OAuth 2.0 | OIDC |
|---|---|---|
| 核心目的 | Authorization | Authentication |
| 解決問題 | 你可以做什麼？ | 你是誰？ |
| 核心憑證 | Access Token | ID Token |
| 使用者身分 | 未標準化 | 標準化 |
| 典型用途 | API 存取授權 | 使用者登入、SSO |
| 協定關係 | 底層授權框架 | 建立於 OAuth 之上 |

```mermaid
flowchart TD
    A["Application Layer<br/>Web / Mobile / Enterprise"]
    B["OpenID Connect<br/>Authentication"]
    C["OAuth 2.0<br/>Authorization"]
    D["HTTPS / TLS<br/>Secure Communication"]

    A --> B
    B --> C
    C --> D
```

> [!IMPORTANT]
> OIDC 並不是用來取代 OAuth，而是建立在 OAuth 之上，
> 提供標準化的身分驗證能力。

相關筆記：[[OAuth]]

---

## 2. OIDC 系統角色

| 角色 | 英文名稱 | 職責 |
|---|---|---|
| 使用者 | End User | 需要登入系統的人 |
| 身分提供者 | OpenID Provider（OP） | 驗證身分、簽發 Token |
| 應用程式 | Relying Party（RP） | 信任 OP 的身分驗證結果 |
| 資源伺服器 | Resource Server（RS） | 提供受保護的 API 或資源 |

- OpenID Provider（OP）通常由 Authorization Server 扮演。
- Relying Party（RP）是 OIDC 中對 Client 的稱呼。
- Identity Provider（IdP）是身分提供者的通用稱呼。

### 2.1 集中式身分驗證架構

```mermaid
flowchart TD
    U["End User"]

    subgraph Applications["Applications / Relying Parties"]
        A["Application A"]
        B["Application B"]
        C["Application C"]
    end

    subgraph Identity["Identity Provider / OpenID Provider"]
        AUTH["Authentication Server"]
        SESSION["SSO Session"]
        TOKEN["Token Service"]
        DB[("User Database")]

        AUTH --> SESSION
        AUTH --> TOKEN
        AUTH --> DB
    end

    U --> A
    U --> B
    U --> C

    A <-->|OIDC| AUTH
    B <-->|OIDC| AUTH
    C <-->|OIDC| AUTH

    A -->|Access Token| API["Resource Server"]
    B -->|Access Token| API
    C -->|Access Token| API
```

透過集中式身分驗證架構，各應用程式不需要自行管理使用者密碼，
而是將身分驗證交由中央 Authentication Server 處理。

---

## 3. OIDC 的三種 Token

OIDC 通常涉及以下三種 Token：

| Token | 主要用途 | 接收或使用對象 |
|---|---|---|
| ID Token | 證明使用者身分 | OIDC Client |
| Access Token | 存取受保護資源 | Resource Server |
| Refresh Token | 取得新的 Access Token | Authorization Server |

```mermaid
flowchart TD
    OP["OpenID Provider"]

    OP --> ID["ID Token"]
    OP --> AT["Access Token"]
    OP --> RT["Refresh Token<br/>Optional"]

    ID --> RP["Relying Party<br/>驗證使用者身分"]
    AT --> RS["Resource Server<br/>存取 API 資源"]
    RT --> TE["Token Endpoint<br/>更新 Token"]
```

### 3.1 ID Token

ID Token 是 OIDC 最核心的機制，其格式為 JWT
（JSON Web Token）。

ID Token 用於向 Client 傳達經身分提供者驗證的使用者身分資訊。

#### ID Token Payload 範例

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

#### Standard Claims

| Claim | 全名 | 說明 |
|---|---|---|
| iss | Issuer | Token 簽發者 |
| sub | Subject | 使用者唯一識別碼 |
| aud | Audience | 預期接收 Token 的對象 |
| exp | Expiration Time | Token 到期時間 |
| iat | Issued At | Token 簽發時間 |
| nonce | Nonce | 綁定原始身分驗證請求 |
| auth_time | Authentication Time | 使用者身分驗證時間 |
| azp | Authorized Party | 被授權的 Client |
| name | Name | 使用者名稱 |
| email | Email | 電子郵件 |
| email_verified | Email Verified | Email 是否已驗證 |
| acr | Authentication Context Class Reference | 身分驗證情境或等級 |
| amr | Authentication Methods References | 使用的驗證方式 |

必要 Claims：

- iss
- sub
- aud
- exp
- iat

其餘 Claims 是否出現，取決於請求內容、身分驗證流程及 Provider 設定。

> [!TIP]
> 應使用 `iss + sub` 作為外部身分的唯一識別依據，
> 而不是使用 Email，因為 Email 可能發生變更。
>
> 若 Provider 使用 Pairwise Subject Identifier，
> 同一使用者在不同 Client 或 Sector 中也可能具有不同的 sub。

### 3.2 Access Token

Access Token 用於存取受保護的 API。

```http
GET /api/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer <access_token>
```

Resource Server 負責確認：

- Token 是否有效
- Token 是否已經過期
- Token 是否適用於此 Resource Server
- Token 是否具有所需 Scope 或 Permission

Access Token 不一定是 JWT，也可能是不透明字串（Opaque Token）。

### 3.3 Refresh Token

Refresh Token 用於在 Access Token 過期後，
向 Authorization Server 申請新的 Access Token。

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Authorization Server
    participant RS as Resource Server

    C->>RS: Request with Access Token
    RS-->>C: Protected Resource

    Note over C,RS: Access Token expires

    C->>AS: Refresh Token Request
    AS->>AS: Validate Refresh Token
    AS-->>C: New Access Token
    C->>RS: Request with New Access Token
    RS-->>C: Protected Resource
```

Refresh Token 並非每次登入都一定會簽發。

相關筆記：[[Refresh Token]]

> [!WARNING]
> ID Token、Access Token 和 Refresh Token 具有不同用途。
>
> 不應使用 ID Token 作為一般 API 的存取憑證，
> 也不應將 Refresh Token 傳送給 Resource Server。

---

## 4. OIDC Authentication Flow

OIDC Core 定義了三種主要流程：

| Flow | 說明 | 現代應用建議 |
|---|---|---|
| Authorization Code Flow | 透過 Authorization Code 交換 Token | 推薦 |
| Implicit Flow | 從 Authorization Endpoint 直接回傳 Token | 不建議 |
| Hybrid Flow | 結合 Authorization Code 與部分 Token | 特殊情境使用 |

現代 Web Application 建議採用：

**Authorization Code Flow + PKCE + OIDC**

相關筆記：[[OAuth]]、[[PKCE]]

### 4.1 完整登入流程

```mermaid
sequenceDiagram
    autonumber

    actor U as End User
    participant B as Browser
    participant RP as Client / RP
    participant OP as OpenID Provider
    participant RS as Resource Server

    U->>B: Click Login
    B->>RP: Initiate Login

    RP->>RP: Generate State
    RP->>RP: Generate Nonce
    RP->>RP: Generate Code Verifier
    RP->>RP: Derive Code Challenge

    RP-->>B: Redirect to Authorization Endpoint

    B->>OP: Authorization Request
    Note over B,OP: scope=openid profile email<br/>state, nonce, code_challenge

    OP->>U: Request Authentication
    U->>OP: Password / Passkey / MFA

    OP->>OP: Authenticate User
    OP->>OP: Obtain Consent if Required
    OP->>OP: Generate Authorization Code

    OP-->>B: Redirect with Authorization Code and State
    B->>RP: Callback Request

    RP->>RP: Validate State

    RP->>OP: Token Request
    Note over RP,OP: Authorization Code<br/>Code Verifier

    OP->>OP: Validate Authorization Code
    OP->>OP: Validate PKCE
    OP-->>RP: ID Token + Access Token + Optional Refresh Token

    RP->>OP: Retrieve JWKS if Needed
    OP-->>RP: Public Keys

    RP->>RP: Validate ID Token
    RP->>RP: Create Application Session

    RP-->>B: Set Session Cookie
    B-->>U: Login Successful

    opt Access Protected Resource
        B->>RP: Application Request
        RP->>RS: Request with Access Token
        RS-->>RP: Protected Resource
        RP-->>B: Application Response
    end
```

此流程假設 Client 具有 Server-side Backend，
例如 Nuxt SSR 或 BFF 架構。

### 4.2 Authorization Request

Client 將使用者重新導向 OpenID Provider 的 Authorization Endpoint。

```http
GET /authorize?
    response_type=code
    &client_id=app-a
    &redirect_uri=https://app-a.example.com/callback
    &scope=openid%20profile%20email
    &state=random-state
    &nonce=random-nonce
    &code_challenge=hashed-verifier
    &code_challenge_method=S256
```

| Parameter | 說明 |
|---|---|
| response_type | 指定使用 Authorization Code Flow |
| client_id | Client 識別碼 |
| redirect_uri | 身分驗證完成後的 Callback URL |
| scope | 要求的授權範圍 |
| state | 關聯原始請求與 Callback |
| nonce | 關聯原始請求與 ID Token |
| code_challenge | PKCE Challenge |
| code_challenge_method | PKCE Challenge 產生方式 |

其中最關鍵的參數為：

```text
scope=openid
```

當 Authorization Request 包含 `openid` Scope 時，
代表此次請求屬於 OIDC Authentication Request，
而非單純的 OAuth 授權請求。

### 4.3 Authorization Response

使用者完成身分驗證後，Provider 將使用者重新導向 Client。

```http
HTTP/1.1 302 Found
Location: https://app-a.example.com/callback?
    code=authorization-code
    &state=random-state
```

Authorization Code 應具有以下特性：

- 短效
- 一次性使用
- 與 Client 綁定
- 與 Redirect URI 綁定
- 使用 PKCE 時與 Code Challenge 綁定

### 4.4 Token Request

Client 取得 Authorization Code 後，
向 Token Endpoint 交換 Token。

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=authorization-code
&redirect_uri=https://app-a.example.com/callback
&client_id=app-a
&code_verifier=original-verifier
```

如果 Client 屬於 Confidential Client，
還需要依照註冊的 Client Authentication Method 進行驗證，
例如 `client_secret_basic` 或 `private_key_jwt`。

### 4.5 Token Response

```json
{
  "access_token": "example-access-token",
  "id_token": "example-id-token",
  "refresh_token": "example-refresh-token",
  "token_type": "Bearer",
  "expires_in": 900
}
```

其中 Refresh Token 為選擇性回傳，
此處的 Access Token 有效期限 900 秒僅為範例。

---

## 5. State、Nonce 與 PKCE

三種機制各自負責不同的安全目的。

| 機制 | 保護對象 | 主要用途 |
|---|---|---|
| State | Authorization Response | 請求關聯、防止 CSRF |
| Nonce | ID Token | 請求關聯、防止 Token Replay |
| PKCE | Authorization Code | 防止授權碼攔截及注入攻擊 |

```mermaid
flowchart LR
    A["Authorization Request"]

    A --> S["State"]
    A --> N["Nonce"]
    A --> P["Code Challenge"]

    S --> R["Authorization Response"]
    N --> I["ID Token"]
    P --> T["Token Request"]

    R --> V1["Validate State"]
    I --> V2["Validate Nonce"]
    T --> V3["Validate Code Verifier"]
```

三者都應使用具備足夠隨機性的值，
並且安全地與當次登入交易綁定。

相關筆記：[[PKCE]]、[[CSRF]]

---

## 6. OIDC Scopes

OIDC 使用 Scope 定義 Client 要求的身分資訊與授權範圍。

| Scope | 說明 |
|---|---|
| openid | 啟用 OIDC 身分驗證，必要 |
| profile | 基本個人資料 |
| email | Email 及驗證狀態 |
| address | 地址資訊 |
| phone | 電話號碼及驗證狀態 |
| offline_access | 要求離線存取能力 |

範例：

```text
scope=openid profile email
```

若需要在使用者不在線時繼續存取資源：

```text
scope=openid profile email offline_access
```

`offline_access` 表示 Client 希望取得離線存取能力，
通常涉及 Refresh Token，但仍須符合 Provider 政策及使用者授權要求。

OIDC Scopes 與業務 API Scopes 可以共同存在，例如：

```text
scope=openid profile email orders:read orders:write
```

其中：

- openid、profile、email：身分資訊相關。
- orders:read、orders:write：業務資源存取權限。

---

## 7. OIDC Endpoints

一個 OIDC Provider 通常會提供以下 Endpoint：

| Endpoint 範例 | 用途 |
|---|---|
| /.well-known/openid-configuration | Provider Discovery |
| /authorize | 身分驗證及授權請求 |
| /token | Token 交換與更新 |
| /userinfo | 取得使用者資訊 |
| /jwks | 提供公開金鑰 |
| /revoke | 撤銷 Token |
| /introspect | 查詢 Token 有效狀態 |
| /logout | 結束登入 Session |

上述路徑為架構範例，實際 Endpoint 路徑由 Provider 決定。

其中 Token Revocation、Token Introspection 及 Logout
分別由相關的 OAuth / OIDC 延伸規範定義，
並非所有 OIDC Provider 都一定提供全部功能。

### 7.1 Discovery Endpoint

OIDC Discovery 允許 Client 自動取得 OpenID Provider 的設定。

```http
GET https://auth.example.com/.well-known/openid-configuration
```

簡化的 Response：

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

```mermaid
flowchart TD
    C["OIDC Client"]
    D["Discovery Endpoint<br/>.well-known/openid-configuration"]

    C -->|Fetch Metadata| D

    D --> A["Authorization Endpoint"]
    D --> T["Token Endpoint"]
    D --> U["UserInfo Endpoint"]
    D --> J["JWKS Endpoint"]
```

Client 只需要知道受信任的 Issuer，
便可以透過 Discovery 動態取得 Provider 的相關設定。

Client 仍須確認 Discovery 文件中的 Issuer
與預先信任的 Issuer 一致。

### 7.2 UserInfo Endpoint

UserInfo Endpoint 用於取得使用者相關資訊。

Client 使用 Access Token 發出請求：

```http
GET /userinfo HTTP/1.1
Host: auth.example.com
Authorization: Bearer <access_token>
```

Response：

```json
{
  "sub": "user-123456",
  "name": "Example User",
  "email": "user@example.com",
  "email_verified": true,
  "picture": "https://example.com/avatar.png"
}
```

Client 應確認 UserInfo Response 中的 `sub`
與已驗證 ID Token 中的 `sub` 完全一致。

### 7.3 JWKS Endpoint

JWKS（JSON Web Key Set）用於提供 Token 簽章驗證所需的公開金鑰。

Authentication Server 可以透過非對稱加密演算法，
例如 RS256，使用私密金鑰簽發 ID Token，
並透過 JWKS 公開相對應的公開金鑰。

```mermaid
flowchart TD
    subgraph OP["OpenID Provider"]
        K["Asymmetric Key Pair"]
        K --> PRI["Private Key"]
        K --> PUB["Public Key"]

        PRI -->|Sign| JWT["Signed ID Token"]
        PUB --> JWKS["JWKS Endpoint"]
    end

    subgraph RP["Relying Party"]
        V["Token Validator"]
        S["Application Session"]
    end

    JWT --> V
    JWKS -->|Public Key| V
    V -->|Validation Successful| S
```

優點：

- 各應用程式不需要持有 Authentication Server 的私密金鑰。
- Client 可以驗證 Token 的簽章。
- 支援金鑰輪替（Key Rotation）。
- 適合分散式系統架構。

相關筆記：[[JWT]]、[[JWS]]、[[JWK]]、[[JWKS]]

---

## 8. ID Token Validation

Client 收到 ID Token 後，必須完成適當的驗證，
而不是僅將 JWT Payload 解碼。

### 8.1 驗證項目

| 驗證項目 | 說明 |
|---|---|
| Signature | 驗證 Token 簽章 |
| Algorithm | 確認使用的簽章演算法符合預期 |
| Issuer | 確認 Token 由信任的 Provider 簽發 |
| Audience | 確認 Token 是簽發給自己的 Client |
| Expiration | 確認 Token 未過期 |
| Nonce | 確認與原始請求一致（若有提供） |
| Subject | 確認具有有效的使用者識別碼 |
| Issued At | 依安全政策檢查 Token 簽發時間 |
| Authorized Party | 依規範檢查 azp，例如多 Audience 情境 |

### 8.2 驗證流程

```mermaid
flowchart TD
    A["Receive ID Token"]
    B["Parse JWT Header and Payload"]
    C["Retrieve Trusted Public Key"]
    D{"Valid Signature and Algorithm?"}
    E{"Valid Issuer?"}
    F{"Valid Audience?"}
    G{"Token Not Expired?"}
    H{"Valid Nonce if Required?"}
    I{"Other Required Claims Valid?"}
    J["Create Application Session"]
    X["Reject Authentication"]

    A --> B
    B --> C
    C --> D

    D -->|Yes| E
    E -->|Yes| F
    F -->|Yes| G
    G -->|Yes| H
    H -->|Yes| I
    I -->|Yes| J

    D -->|No| X
    E -->|No| X
    F -->|No| X
    G -->|No| X
    H -->|No| X
    I -->|No| X
```

> [!WARNING]
> JWT Decoding 不等於 JWT Validation。
>
> 任何人都可以建立或修改未受信任的 JWT Payload。
> 必須驗證簽章、Claims 及相關安全條件後，
> 才能信任其中的使用者身分。

---

## 9. Single Sign-On（SSO）

OIDC 可以作為實現集中式單一登入的基礎。

假設企業具有以下系統：

- ERP：erp.example.com
- CMS：cms.example.com
- CRM：crm.example.com

所有系統共同使用：

- Identity Provider：auth.example.com

### 9.1 SSO Architecture

```mermaid
flowchart TD
    U["End User"]

    subgraph Apps["Independent Applications"]
        ERP["ERP<br/>Local Session"]
        CMS["CMS<br/>Local Session"]
        CRM["CRM<br/>Local Session"]
    end

    subgraph IdP["Central Identity Provider"]
        AUTH["Authentication Service"]
        SSO["Central SSO Session"]
        DB[("User Database")]

        AUTH --> SSO
        AUTH --> DB
    end

    U --> ERP
    U --> CMS
    U --> CRM

    ERP <-->|OIDC| AUTH
    CMS <-->|OIDC| AUTH
    CRM <-->|OIDC| AUTH
```

### 9.2 SSO Login Flow

```mermaid
sequenceDiagram
    autonumber

    actor U as User
    participant A as Application A
    participant B as Application B
    participant OP as OpenID Provider

    U->>A: Access Application A
    A-->>U: Redirect to OP

    U->>OP: Authorization Request
    OP->>U: Request Credentials
    U->>OP: Authenticate

    OP->>OP: Create Central SSO Session
    OP-->>U: Redirect with Authorization Code

    U->>A: Callback with Code
    A->>OP: Exchange Code for Tokens
    OP-->>A: ID Token and Access Token
    A->>A: Create Local Session
    A-->>U: Login Successful

    Note over U,OP: User visits Application B

    U->>B: Access Application B
    B-->>U: Redirect to OP

    U->>OP: Authorization Request
    OP->>OP: Check Existing SSO Session

    Note over OP: No new authentication needed<br/>if session and policy permit

    OP-->>U: Redirect with New Authorization Code
    U->>B: Callback with Code
    B->>OP: Exchange Code for Tokens
    OP-->>B: ID Token and Access Token
    B->>B: Create Independent Local Session
    B-->>U: Login Successful
```

SSO 背後的核心概念是：

- 中央 Authentication Server 保存 SSO Session。
- 每個應用程式具有獨立的 Application Session。
- 每個應用程式取得自己的授權結果。
- 若中央 Session 有效且政策允許，便不需要重新輸入密碼。

> [!IMPORTANT]
> SSO 並不代表所有應用程式共用同一個 Access Token 或 Cookie，
> 而是所有應用程式共同信任同一個身分驗證服務。

### 9.3 Single Logout（SLO）

Single Logout 並不是登入成功後自動具備的功能，
需要額外設計相關機制。

常見規範：

- RP-Initiated Logout
- Front-Channel Logout
- Back-Channel Logout

需要分別考慮：

- 中央 SSO Session
- 各應用程式 Local Session
- Access Token
- Refresh Token

登出不一定代表先前簽發的 Access Token 立即失效，
需視 Token 型態、有效期限與撤銷機制而定。

---

## 10. Nuxt + Better Auth Authentication Server

在 Nuxt + Better Auth 的架構中，
可以將 Authentication Server 設計成獨立服務，
並透過 OAuth / OIDC Provider 相關功能支援外部 Client。

> [!NOTE]
> 以下為概念性架構，並非 Better Auth 特定版本的 API 實作。
> 實際開發時應確認套件版本及 OAuth Provider 的功能與設定。

### 10.1 System Architecture

```mermaid
flowchart TB
    U["End User"]

    subgraph Apps["Application Layer"]
        subgraph AppA["Application A"]
            UIA["Nuxt Frontend"]
            BFFA["BFF / Nuxt Server"]
            SA[("Application Session")]

            UIA --> BFFA
            BFFA --> SA
        end

        subgraph AppB["Application B"]
            UIB["Nuxt Frontend"]
            BFFB["BFF / Nuxt Server"]
            SB[("Application Session")]

            UIB --> BFFB
            BFFB --> SB
        end
    end

    subgraph AuthServer["Independent Authentication Server"]
        AUTH["Nuxt + Better Auth"]

        LOGIN["Authentication<br/>Password / Passkey / MFA"]
        OP["OAuth / OIDC Provider"]
        CLIENT["Client Management"]
        TOKEN["Token Management"]
        KEYS["Key Management / JWKS"]
        SESSION["SSO Session Management"]

        AUTH --> LOGIN
        AUTH --> OP
        OP --> CLIENT
        OP --> TOKEN
        TOKEN --> KEYS
        LOGIN --> SESSION

        DB[("Identity Database")]

        LOGIN --> DB
        CLIENT --> DB
        SESSION --> DB
        TOKEN --> DB
    end

    subgraph Resources["Resource Servers"]
        APIA["Application A API"]
        APIB["Application B API"]
    end

    U --> UIA
    U --> UIB

    BFFA <-->|OIDC + PKCE| OP
    BFFB <-->|OIDC + PKCE| OP

    BFFA -->|Access Token| APIA
    BFFB -->|Access Token| APIB
```

### 10.2 Responsibility Separation

| 責任層 | 主要功能 |
|---|---|
| Identity Management | 使用者帳號、密碼、Passkey、MFA |
| Authentication | 使用者身分驗證、SSO Session |
| OAuth / OIDC Provider | Client 管理、授權、Token 簽發 |
| Key Management | Signing Key、JWKS、Key Rotation |
| Application Session | 各應用程式的登入狀態管理 |
| Application Authorization | RBAC、ABAC、業務權限 |
| Resource Server | 驗證 Access Token、提供 API |

### 10.3 BFF Architecture

對於 Nuxt Web Application，
可以使用 Backend for Frontend（BFF）管理 Token。

```mermaid
flowchart LR
    B["Browser"]
    BFF["Nuxt BFF"]
    OP["Authentication Server"]
    API["Resource Server"]
    DB[("Session / Token Storage")]

    B <-->|HttpOnly Session Cookie| BFF
    BFF <-->|OIDC + PKCE| OP
    BFF <-->|Access Token| API
    BFF <-->|Session and Tokens| DB
```

在此架構中：

- Browser 主要持有 Application Session Cookie。
- BFF 負責 OIDC Authorization Code Flow。
- BFF 負責保存 Access Token 與 Refresh Token。
- BFF 代表使用者呼叫 Resource Server。
- Token 不需要直接暴露給 Browser JavaScript。

Session Cookie 應考慮：

- HttpOnly
- Secure
- SameSite
- Session Expiration
- CSRF Protection

相關筆記：[[BFF]]、[[Session]]、[[Cookie]]

---

## 11. Authentication 與 Authorization 的責任劃分

中央 Authentication Server 負責確認使用者是誰，
各應用程式或 Resource Server 則負責決定使用者可以做什麼。

```mermaid
flowchart TD
    U["User"]

    U --> AUTH["Authentication Server"]
    AUTH -->|Identity| ID["Verified User Identity"]

    ID --> APP["Application"]
    APP --> POLICY["Authorization Policy"]

    POLICY --> RBAC["RBAC<br/>Role-Based Access Control"]
    POLICY --> ABAC["ABAC<br/>Attribute-Based Access Control"]

    RBAC --> DECISION{"Access Decision"}
    ABAC --> DECISION

    DECISION -->|Allow| RESOURCE["Protected Resource"]
    DECISION -->|Deny| FORBIDDEN["403 Forbidden"]
```

Authentication：

- 確認使用者身分。
- 驗證使用者憑證。
- 建立登入狀態。

Authorization：

- 確認使用者權限。
- 判斷使用者能否執行特定操作。
- 控制受保護資源的存取。

---

## 12. Security Best Practices

設計 OIDC 系統時，應考慮以下安全措施。

### Authentication Flow

- 使用 Authorization Code Flow。
- 使用 PKCE S256。
- 使用具備足夠隨機性的 State 與 Nonce。
- Authorization Code 必須短效且僅能使用一次。
- 對 Redirect URI 進行嚴格比對。
- Confidential Client 應使用適當的 Client Authentication。

### Token Management

- Access Token 採用較短的有效期限。
- Refresh Token 必須受到安全保護。
- 依 Client 類型採用 Refresh Token Rotation 或 Sender-Constrained Token。
- 驗證所有必要的 ID Token Claims。
- 不使用 ID Token 呼叫一般業務 API。
- 不將 Token 寫入公開日誌。

### Key Management

- 使用適當的非對稱簽章演算法。
- 安全保存 Private Key。
- 透過 JWKS 公布 Public Key。
- 實作 Key Rotation。
- 驗證受信任的 Issuer 與簽章演算法。

### Session Management

- 使用 HTTPS / TLS。
- 設定安全的 Session Cookie。
- 登入後更新 Session Identifier。
- 設定合理的 Session 有效期限。
- 實作 CSRF Protection。
- 規劃 Logout 與 Token Revocation 機制。

---

## 13. 核心概念總結

| 技術 | 核心責任 |
|---|---|
| OAuth | 資源存取授權 |
| OIDC | 使用者身分驗證 |
| PKCE | 保護 Authorization Code 交換 |
| JWT | 表達 Claims 的 Token 格式 |
| JWS | 保護資料完整性與簽章驗證 |
| JWKS | 公布可用於 Token 驗證的公開金鑰 |
| Access Token | 存取受保護資源 |
| ID Token | 傳達身分驗證結果 |
| Refresh Token | 更新授權憑證 |
| Session | 維持使用者登入狀態 |
| SSO | 跨應用程式單一登入 |
| BFF | 在 Backend 管理 Token 及前端 API 介面 |
| RBAC | 以角色為基礎的權限控制 |
| ABAC | 以屬性為基礎的權限控制 |

```mermaid
mindmap
  root((Identity and Access Management))
    Authentication
      OIDC
      ID Token
      Password
      Passkey
      MFA
    Authorization
      OAuth
      Access Token
      Scope
      RBAC
      ABAC
    Security
      PKCE
      State
      Nonce
      JWT
      JWKS
      HTTPS
    Session Management
      Session Cookie
      Refresh Token
      SSO
      Single Logout
    Architecture
      Identity Provider
      Authentication Server
      Resource Server
      Relying Party
      BFF
```

> [!SUMMARY]
> OAuth 負責授權，OIDC 負責身分驗證，
> PKCE 負責保護授權碼交換，JWKS 支援 Token 簽章驗證，
> 而 SSO 則透過中央身分驗證與 Session 管理，
> 實現跨應用程式的登入體驗。

---

## 14. Related Notes

- [[Authentication]]
- [[Authorization]]
- [[OAuth]]
- [[PKCE]]
- [[JWT]]
- [[JWS]]
- [[JWK]]
- [[JWKS]]
- [[Access Token]]
- [[ID Token]]
- [[Refresh Token]]
- [[Session]]
- [[SSO]]
- [[BFF]]
- [[RBAC]]
- [[ABAC]]
- [[Better Auth]]
- [[Nuxt]]

---

## 15. References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [OpenID Connect RP-Initiated Logout](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
- [RFC 6749 - OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
- [RFC 7636 - Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636)
- [RFC 7519 - JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 7517 - JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 9700 - Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
- [Better Auth Documentation](https://www.better-auth.com/docs)