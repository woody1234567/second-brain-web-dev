---
title: Refresh Token
aliases:
  - 更新權杖
tags:
  - Authentication
  - Authorization
  - OAuth
  - OIDC
  - Security
---

# Refresh Token（更新權杖）

## 1. 基本概念

Refresh Token 是 OAuth 授權架構中的一種憑證，主要用途是在 Access Token 過期後，不需要使用者重新登入，即可向 Authorization Server 取得新的 Access Token。

其核心設計目的是在安全性與使用者體驗之間取得平衡。

- Access Token 採用較短的有效期限，以降低憑證外洩的風險。
- Refresh Token 採用較長的有效期限，以維持使用者的授權狀態。
- 使用者不需要頻繁重新輸入帳號及密碼。

## 2. Access Token 與 Refresh Token 的差異

| 比較項目 | Access Token | Refresh Token |
|---|---|---|
| 主要用途 | 存取受保護的 API | 取得新的 Access Token |
| 有效期限範例 | 15 分鐘 | 30 天 |
| 使用頻率 | 高 | 低 |
| 接收對象 | Resource Server | Authorization Server |
| 儲存安全要求 | 高 | 極高 |
| 格式 | JWT 或 Opaque Token | JWT 或 Opaque Token |
| 撤銷方式 | 視驗證機制而定 | 通常由授權伺服器管理 |

> [!IMPORTANT]
> Refresh Token 不應傳送至 Resource Server，而應僅用於與 Authorization Server 交換新的 Token。

## 3. 系統角色

| 角色 | 職責 |
|---|---|
| Resource Owner | 使用者或資源擁有者 |
| Client | 代表使用者請求授權的應用程式 |
| Authorization Server | 驗證授權、發行及更新 Token |
| Resource Server | 提供受保護的 API 或資源 |

```mermaid
flowchart LR
    U["Resource Owner<br>使用者"]
    C["Client<br>應用程式"]
    AS["Authorization Server<br>授權伺服器"]
    RS["Resource Server<br>資源伺服器"]

    U --> C
    C <-->|Authorization Code / Token| AS
    C -->|Access Token| RS
    RS -->|Protected Resource| C
```

## 4. Refresh Token 運作流程

### 4.1 初次授權

使用者透過 Authorization Code Flow + PKCE 完成授權後，Authorization Server 可以發行：

- Access Token
- Refresh Token
- ID Token（使用 OIDC 時）

### 4.2 Token 更新流程

當 Access Token 即將過期或已經過期時，Client 可以使用 Refresh Token 向 Authorization Server 請求新的 Access Token。

```mermaid
sequenceDiagram
    autonumber

    actor U as User
    participant C as Client
    participant AS as Authorization Server
    participant RS as Resource Server

    U->>C: 進入應用程式
    C->>AS: Authorization Request + PKCE
    AS->>U: 使用者身分驗證
    U->>AS: 完成登入及授權
    AS-->>C: Authorization Code
    C->>AS: Authorization Code + Code Verifier
    AS-->>C: Access Token + Refresh Token + ID Token

    C->>RS: Request + Access Token
    RS-->>C: 200 OK

    Note over C,RS: Access Token 過期

    C->>RS: Request + Expired Access Token
    RS-->>C: 401 Unauthorized

    C->>AS: Refresh Token Request
    AS->>AS: 驗證 Refresh Token
    AS-->>C: New Access Token + New Refresh Token

    C->>RS: Request + New Access Token
    RS-->>C: 200 OK
```

Client 也可以在 Access Token 即將過期時主動更新，不一定要等到 API 回傳 401 才執行。

## 5. HTTP Request 實作方式

### 5.1 初次取得 Token

Authorization Server 回傳：

```json
{
  "access_token": "access_token_A",
  "refresh_token": "refresh_token_A",
  "id_token": "eyJhbGciOiJSUzI1NiJ9...",
  "token_type": "Bearer",
  "expires_in": 900
}
```

其中：

- `access_token`：用於存取受保護的 API。
- `refresh_token`：用於更新 Access Token。
- `id_token`：提供使用者身分驗證相關資訊。
- `token_type`：Access Token 的類型。
- `expires_in`：Access Token 的有效秒數。

Refresh Token 並非所有 OAuth 授權流程都一定會發行。

在 OIDC 中，可以透過 `offline_access` scope 請求離線存取能力，但是否發行 Refresh Token 仍取決於 Authorization Server 的政策及授權條件。

### 5.2 使用 Access Token 呼叫 API

```http
GET /api/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer access_token_A
```

### 5.3 更新 Access Token

當 Access Token 過期時，Client 向 Token Endpoint 發送 Refresh Request。

以下為 Public Client 的請求範例：

```http
POST /oauth2/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&refresh_token=refresh_token_A
&client_id=app-a
```

參數說明：

| 參數 | 用途 |
|---|---|
| grant_type | 指定使用 refresh_token 授權類型 |
| refresh_token | 目前持有的 Refresh Token |
| client_id | 識別 Client |
| scope | 選填，不得超出原始授權範圍 |

如果使用 Confidential Client，還需要依照設定的方式進行 Client Authentication。

例如：

- Client Secret Basic
- Client Secret Post
- Private Key JWT
- Mutual TLS

### 5.4 Authorization Server 回應

```json
{
  "access_token": "access_token_B",
  "refresh_token": "refresh_token_B",
  "token_type": "Bearer",
  "expires_in": 900
}
```

Client 應儲存新的 Access Token。

若 Authorization Server 同時回傳新的 Refresh Token，Client 應以新的 Refresh Token 取代舊的 Refresh Token。

## 6. Refresh Token Rotation

### 6.1 定義

Refresh Token Rotation（更新權杖輪替）是一種防止 Refresh Token 被重複使用及冒用的安全機制。

每次 Client 使用 Refresh Token 更新 Access Token 時，Authorization Server 會：

1. 驗證目前的 Refresh Token。
2. 發行新的 Access Token。
3. 發行新的 Refresh Token。
4. 使舊的 Refresh Token 失效。
5. 保留 Token 之間的關聯，以便偵測重放攻擊。

```mermaid
flowchart TD
    A["Access Token 1<br>Refresh Token 1"]
    B["Access Token 2<br>Refresh Token 2"]
    C["Access Token 3<br>Refresh Token 3"]

    A -->|使用 Refresh Token 1| B
    B -->|使用 Refresh Token 2| C

    A -.-> D["Refresh Token 1 失效"]
    B -.-> E["Refresh Token 2 失效"]
    C -.-> F["Refresh Token 3 有效"]

    style D fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style E fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style F fill:#dcfce7,stroke:#16a34a,color:#166534
```

### 6.2 Token Family

Token Family 是指由同一次授權所衍生的一系列 Refresh Token。

```mermaid
flowchart LR
    R1["RT1<br>Revoked"]
    R2["RT2<br>Revoked"]
    R3["RT3<br>Revoked"]
    R4["RT4<br>Active"]

    R1 --> R2 --> R3 --> R4

    style R1 fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style R2 fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style R3 fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style R4 fill:#dcfce7,stroke:#16a34a,color:#166534
```

這些 Refresh Token 彼此存在繼承關係，並可由共同的 Family ID 識別。

## 7. Refresh Token Reuse Detection

### 7.1 基本概念

Refresh Token Reuse Detection（更新權杖重複使用偵測）是透過偵測已失效的 Refresh Token 是否被再次使用，判斷憑證是否可能遭到竊取。

假設攻擊者竊取了 Refresh Token 1，而正常使用者已完成 Rotation。

```mermaid
sequenceDiagram
    autonumber

    participant C as Legitimate Client
    participant AS as Authorization Server
    participant A as Attacker

    Note over C,A: Attacker 持有遭竊的 RT1

    C->>AS: Refresh Token 1
    AS->>AS: Invalidate RT1
    AS-->>C: Access Token 2 + Refresh Token 2

    A->>AS: Reuse Refresh Token 1
    AS->>AS: Detect Token Reuse
    AS->>AS: Revoke Token Family
    AS-->>A: invalid_grant

    C->>AS: Refresh Token 2
    AS-->>C: invalid_grant

    Note over C,AS: Client 必須重新進行授權
```

由於 Authorization Server 無法僅憑 Token 重複使用判斷哪一方才是真正的攻擊者，因此會撤銷相關的有效 Refresh Token。

但已發行的 Access Token 是否立即失效，仍取決於 Resource Server 的驗證及撤銷機制。

### 7.2 RFC 9700 安全規範

根據 RFC 9700 OAuth 2.0 Security Best Current Practice，Public Client 的 Refresh Token 必須採用下列其中一種安全機制：

- Refresh Token Rotation
- Sender-Constrained Refresh Token

Sender-Constrained Token 可透過下列技術實現：

- [[DPoP]]
- Mutual TLS（mTLS）

其目的皆為防止 Token Replay Attack。

## 8. Authorization Server 驗證邏輯

Authorization Server 收到 Refresh Request 後，應檢查以下項目：

- Refresh Token 是否存在。
- Refresh Token 是否過期。
- Refresh Token 是否已撤銷。
- Refresh Token 是否曾經被使用。
- Refresh Token 是否與目前 Client 綁定。
- Client Authentication 是否符合要求。
- 新請求的 Scope 是否超出原始授權範圍。
- Token Family 是否仍然有效。

```mermaid
flowchart TD
    A["收到 Refresh Request"]
    B{"Client 與 Token 是否匹配？"}
    C{"Refresh Token 是否已被使用？"}
    D{"Token 與 Family 是否有效？"}
    E["發行新的 Access Token"]
    F["發行新的 Refresh Token"]
    G["使舊 Refresh Token 失效"]
    H["拒絕請求"]
    I["Reuse Detection"]
    J["撤銷有效的 Token Family"]
    K["回傳 invalid_grant"]
    L["回傳新 Token"]

    A --> B
    B -->|否| H
    B -->|是| C

    C -->|是| I
    I --> J
    J --> K

    C -->|否| D
    D -->|否| K
    D -->|是| E

    E --> F
    F --> G
    G --> L

    H --> K

    style L fill:#dcfce7,stroke:#16a34a,color:#166534
    style K fill:#fee2e2,stroke:#dc2626,color:#991b1b
```

> [!NOTE]
> 上述流程為採用 Refresh Token Rotation 的概念性設計，實際驗證邏輯需配合 Client Authentication、資料庫交易及安全政策。

## 9. Refresh Token 資料庫設計

若採用 Opaque Refresh Token，可以透過資料庫管理其生命週期。

建議資料欄位：

| 欄位 | 用途 |
|---|---|
| id | Token 紀錄識別碼 |
| token_hash | Refresh Token 的雜湊值 |
| family_id | Token Family 識別碼 |
| parent_token_id | 前一代 Token 識別碼 |
| user_id | 使用者識別碼 |
| client_id | Client 識別碼 |
| session_id | 相關 Session 識別碼 |
| scope | 原始授權範圍 |
| issued_at | Token 發行時間 |
| expires_at | Token 過期時間 |
| used_at | Token 使用時間 |
| revoked_at | Token 撤銷時間 |

```mermaid
erDiagram
    USER ||--o{ TOKEN_FAMILY : owns
    OAUTH_CLIENT ||--o{ TOKEN_FAMILY : authorizes
    TOKEN_FAMILY ||--o{ REFRESH_TOKEN : contains

    USER {
        string id PK
    }

    OAUTH_CLIENT {
        string id PK
    }

    TOKEN_FAMILY {
        string id PK
        string user_id FK
        string client_id FK
        string scope
        datetime created_at
        datetime last_used_at
        datetime expires_at
        datetime revoked_at
    }

    REFRESH_TOKEN {
        string id PK
        string family_id FK
        string parent_token_id FK
        string token_hash
        datetime issued_at
        datetime expires_at
        datetime used_at
        datetime revoked_at
    }
```

### 資料庫安全原則

- 使用具密碼學安全性的隨機數產生 Token。
- Authorization Server 優先儲存 Token Hash，而非明文 Token。
- 使用 Database Transaction 確保 Rotation 的原子性。
- 防止多個請求同時使用相同 Refresh Token。
- 保留必要的 Token Family 紀錄，以支援 Reuse Detection。
- 避免將 Token 寫入 Application Log。

## 10. Refresh Token 儲存方式

| 儲存方式 | 建議程度 | 主要風險 |
|---|---|---|
| Local Storage | 不建議 | XSS |
| Session Storage | 不建議 | XSS |
| JavaScript Memory | 視情況 | XSS、重新整理後遺失 |
| HttpOnly Cookie | 視架構而定 | CSRF |
| Backend Server | 優先推薦 | 伺服器端憑證管理 |

> [!WARNING]
> Refresh Token 通常比 Access Token 具有更長的有效期限，因此一旦遭到竊取，可能造成持續性的未授權存取。

HttpOnly Cookie 可以防止 JavaScript 直接讀取 Cookie，但不能完全消除 XSS 的影響，也需要額外考量 CSRF 防護。

## 11. BFF 架構中的 Refresh Token

BFF（Backend for Frontend）是一種讓應用程式後端代替瀏覽器管理 OAuth Token 的架構。

以 Nuxt + Better Auth + OAuth + OIDC 為例：

```mermaid
flowchart TD
    B["Browser<br>Nuxt Frontend"]
    BFF["Nuxt Server<br>Backend for Frontend"]
    AS["Authentication / Authorization Server<br>Better Auth + OIDC Provider"]
    RS["Resource Server<br>Business API"]
    DB1[("BFF Session Store")]
    DB2[("Authorization Server Database")]

    B <-->|HttpOnly Session Cookie| BFF
    BFF <-->|Authorization Code / Token Refresh| AS
    BFF <-->|Bearer Access Token| RS

    BFF <--> DB1
    AS <--> DB2

    style BFF fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style AS fill:#dcfce7,stroke:#16a34a,color:#166534
```

### 11.1 職責分配

#### Browser

- 持有 Session Cookie。
- 發送一般 HTTP Request。
- 不直接持有 OAuth Access Token。
- 不直接持有 OAuth Refresh Token。

#### Nuxt Server（BFF）

- 管理應用程式 Session。
- 安全儲存 Access Token。
- 安全儲存 Refresh Token。
- 執行 Token Refresh。
- 代理 Resource Server 的 API Request。
- 處理 Token 更新失敗及重新授權。

#### Authorization Server

- 執行使用者身分驗證。
- 發行 Access Token。
- 發行 Refresh Token。
- 執行 Refresh Token Rotation。
- 執行 Reuse Detection。
- 撤銷 Token。
- 管理中央登入 Session。

#### Resource Server

- 驗證 Access Token。
- 驗證 Issuer、Audience、Scope 和有效期限。
- 判斷 Client 是否具有資源存取權限。
- 回傳受保護的資源。

### 11.2 BFF Token 更新流程

```mermaid
sequenceDiagram
    autonumber

    participant B as Browser
    participant BFF as Nuxt BFF
    participant AS as Authorization Server
    participant RS as Resource Server

    B->>BFF: Request + Session Cookie
    BFF->>BFF: Retrieve Session and Tokens

    alt Access Token 有效
        BFF->>RS: Request + Access Token
        RS-->>BFF: Protected Resource
        BFF-->>B: Response
    else Access Token 即將過期或已過期
        BFF->>AS: Refresh Token Request
        AS->>AS: Validate Refresh Token

        alt Refresh Token 有效
            AS-->>BFF: New Access Token + Refresh Token
            BFF->>BFF: Update Token Store
            BFF->>RS: Request + New Access Token
            RS-->>BFF: Protected Resource
            BFF-->>B: Response
        else Refresh Token 無效
            AS-->>BFF: invalid_grant
            BFF->>BFF: Invalidate Application Session
            BFF-->>B: Require Authorization
        end
    end
```

### 11.3 BFF 的優點

- 避免將 OAuth Token 直接暴露給瀏覽器。
- 降低 XSS 直接竊取 Token 的風險。
- 集中管理 Token Lifecycle。
- 支援 Confidential Client。
- 統一 API 存取及安全政策。
- 更容易整合獨立 Authentication Server。

### 11.4 BFF 的注意事項

- Session Cookie 應設定 HttpOnly、Secure 及適當的 SameSite。
- 需要設計 CSRF 防護機制。
- 需要保護伺服器端儲存的 OAuth Token。
- BFF 必須能取得 Refresh Token 原始值以進行交換，因此可採用加密儲存，而不只是雜湊。
- 多個同時發出的 API Request 應共用同一次 Token Refresh，避免 Rotation 競態問題。

## 12. Token Lifecycle

Token 的生命週期應分別管理，而非全部使用相同的有效期限。

以下為一般企業 Web Application 的初始設計參考。

| 項目 | 建議初始設定 |
|---|---|
| Authorization Code | 60 秒 |
| Access Token | 15 分鐘 |
| Refresh Token | 30 天 |
| Refresh Token Idle Timeout | 7 天 |
| Token Family Absolute Timeout | 90 天 |
| Refresh Token Rotation | Enabled |
| Reuse Detection | Enabled |
| Token Revocation | Enabled |

上述數值並非 OAuth 強制規範，應根據應用程式的安全需求及風險進行調整。

### 12.1 Access Token 與 Refresh Token 生命週期

```mermaid
gantt
    title Token Lifecycle Example
    dateFormat YYYY-MM-DD HH:mm
    axisFormat %H:%M

    section Access Tokens
    Access Token 1 :a1, 2026-01-01 09:00, 15m
    Access Token 2 :a2, after a1, 15m
    Access Token 3 :a3, after a2, 15m

    section Refresh Tokens
    Refresh Token 1 :r1, 2026-01-01 09:00, 15m
    Refresh Token 2 :r2, after r1, 15m
    Refresh Token 3 :r3, after r2, 15m

    section Events
    Refresh Event 1 :milestone, after a1, 0m
    Refresh Event 2 :milestone, after a2, 0m
```

此圖顯示 Refresh Token 因 Rotation 而結束使用的時間，而非其原本設定的過期時間。

### 12.2 Sliding Expiration

Sliding Expiration（滑動式有效期限）是指使用者持續進行授權活動時，閒置期限可以隨之更新。

例如：

- Idle Timeout：7 天。
- 使用者在第 5 天更新 Token。
- 閒置期限重新計算。

### 12.3 Absolute Expiration

Absolute Expiration（絕對有效期限）是指無論使用者是否持續活動，授權都必須在指定時間後終止。

例如：

- Token Family 最長有效期限為 90 天。
- 即使使用者每天更新 Refresh Token，第 90 天仍需要重新進行授權。

> [!TIP]
> 建議搭配 Idle Timeout 與 Absolute Timeout，避免 Refresh Token Rotation 造成授權無限延長。

## 13. Token Revocation

Token Revocation（權杖撤銷）可以主動使相關 Token 失效。

常見使用情境：

- 使用者登出。
- 使用者修改密碼。
- 帳號遭到停用。
- 使用者取消對應用程式的授權。
- 偵測到 Token Reuse。
- 管理員執行安全性處置。

RFC 7009 定義了 OAuth Token Revocation Endpoint。

```http
POST /oauth2/revoke HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

token=refresh_token_B
&token_type_hint=refresh_token
```

Confidential Client 仍需要進行相應的 Client Authentication。

> [!IMPORTANT]
> 撤銷 Refresh Token 不一定會立即使已發行的 JWT Access Token 失效。
>
> 若 Resource Server 採用離線 JWT 驗證，Access Token 可能持續有效至過期時間，除非額外實作撤銷清單或其他即時失效機制。

## 14. JWT 與 Opaque Refresh Token

Refresh Token 不一定需要使用 JWT 格式。

### JWT Refresh Token

- 可包含簽章與 Claims。
- 可以驗證 Token 是否遭到竄改。
- 若要支援 Rotation、Revocation 和 Reuse Detection，通常仍需要伺服器端狀態管理。

### Opaque Refresh Token

- 為不具可直接解析內容的隨機字串。
- Client 不需要理解 Token 內容。
- Authorization Server 透過資料庫查詢 Token 狀態。
- 適合集中管理 Rotation、Revocation 和 Token Family。

### 建議架構

| Token | 建議格式 |
|---|---|
| Access Token | JWT 或 Opaque Token，依需求決定 |
| Refresh Token | Opaque Token |
| ID Token | JWT |
| Application Session ID | Opaque Token |

此方式能兼顧 Resource Server 的驗證效率與長期授權憑證的可控性。

## 15. Authentication Session 與 Token 的差異

在獨立登入服務及 SSO 架構中，以下幾個生命週期應分開管理：

| 項目 | 用途 |
|---|---|
| Authentication Session | 維持中央登入服務的登入狀態 |
| Application Session | 維持特定應用程式的登入狀態 |
| Access Token | 存取受保護的資源 |
| Refresh Token | 延續特定 Client 的授權 |
| ID Token | 向 Client 提供身分驗證資訊 |

```mermaid
flowchart TD
    U["User"]
    SSO["Central Authentication Session"]

    A["Application A Session"]
    B["Application B Session"]

    AT1["Access Token A"]
    RT1["Refresh Token A"]

    AT2["Access Token B"]
    RT2["Refresh Token B"]

    U --> SSO
    SSO -->|OIDC Authorization| A
    SSO -->|OIDC Authorization| B

    A --> AT1
    A --> RT1

    B --> AT2
    B --> RT2

    RT1 -.->|Refresh| AT1
    RT2 -.->|Refresh| AT2
```

重要觀念：

- Access Token 過期不代表使用者登出。
- Refresh Token 過期不代表中央登入 Session 失效。
- Application A 登出不一定代表 Application B 登出。
- 中央 SSO Session 失效也不一定會自動撤銷所有已發行 Token。
- 不同 Client 應分別管理各自的 Refresh Token，不應共用 Refresh Token。

若需要實現 Single Logout，必須額外設計 Session 與 Token 的撤銷機制。

## 16. OAuth、OIDC、PKCE 與 Refresh Token 的關係

| 技術 | 解決的問題 |
|---|---|
| [[OAuth]] | 如何安全地授權資源存取 |
| [[OIDC]] | 如何驗證使用者身分 |
| [[PKCE]] | 如何防止 Authorization Code 遭到冒用 |
| [[Access Token]] | 如何存取受保護的 API |
| [[ID Token]] | 如何向 Client 提供身分驗證資訊 |
| [[Refresh Token]] | 如何在不重新登入的情況下延續授權 |
| [[JWKS]] | 如何提供公鑰以驗證 Token 簽章 |
| [[BFF]] | 如何將 Token 管理移至應用程式後端 |
| [[DPoP]] | 如何將 Token 與持有者的金鑰綁定 |
| Token Rotation | 如何偵測及防範 Refresh Token Replay |
| Token Revocation | 如何主動終止 Token 的有效性 |

## 17. 核心設計原則

1. Access Token 應採用較短的有效期限。
2. Refresh Token 應受到比一般 Access Token 更嚴格的保護。
3. Refresh Token 不應傳送至 Resource Server。
4. Public Client 應採用 Token Rotation 或 Sender-Constrained Token。
5. Authorization Server 應支援 Token Revocation。
6. 採用 Rotation 時應設計 Reuse Detection。
7. 應避免 Refresh Token 無限延長授權。
8. Web Application 優先考慮 BFF 架構。
9. Authentication Session、Application Session 與 Token 應分開管理。
10. 所有 Token 交換皆應透過 TLS 保護。
11. 不同 Client 應擁有獨立的授權及 Refresh Token。
12. Token Refresh 應處理並行請求及資料庫交易一致性問題。

## 18. 總結

Refresh Token 的核心價值，是將短期資源存取權限與長期授權狀態分離。

透過 Access Token、Refresh Token、Token Rotation、Reuse Detection、Revocation 及 BFF 架構，可以建立兼顧安全性、使用者體驗與可管理性的 Authentication and Authorization System。

## References

- [RFC 6749 — OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
- [RFC 6749 — Section 6: Refreshing an Access Token](https://www.rfc-editor.org/rfc/rfc6749#section-6)
- [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [RFC 9700 — Section 4.14: Refresh Token Protection](https://www.rfc-editor.org/rfc/rfc9700#section-4.14)
- [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
- [RFC 9449 — Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)