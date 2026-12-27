---
title: JWKS
aliases:
  - JSON Web Key Set
  - JSON Web Key
tags:
  - Authentication
  - Authorization
  - Security
  - OAuth
  - OIDC
  - JWT
---

# JWKS（JSON Web Key Set）

## 1. 核心概念

JWKS 全名為 JSON Web Key Set，是一種以 JSON 格式表示及發布密碼學金鑰集合的標準，由 RFC 7517 定義。

廣泛應用於：
- [[OAuth]]
- [[OIDC]]
- [[JWT]]
- Authentication Server
- Distributed Systems
- Microservices

JWKS 的主要用途，是讓不同的應用程式及 Resource Server 能夠獨立驗證 Authentication Server 所簽發的 JWT，而不必每次向 Authentication Server 發送驗證請求。

> [!important] 核心觀念
> Authentication Server 集中管理私鑰及 Token 簽署權限，各個 Resource Server 透過 JWKS 取得公鑰，分散且獨立地驗證 JWT。

---

## 2. 為什麼需要 JWKS？

假設系統具有一個中央 Authentication Server，以及多個獨立的應用程式。

Authentication Server 持有一組非對稱式密碼學金鑰：

| 金鑰 | 用途 | 是否公開 |
|---|---|---|
| Private Key | 簽署 JWT | 否 |
| Public Key | 驗證 JWT 簽章 | 是 |

Authentication Server 使用 Private Key 簽署 JWT，並透過 JWKS Endpoint 公開 Public Key。

其他服務取得 Public Key 後，即可獨立驗證 JWT。

```mermaid
flowchart TB
    subgraph AUTH["Authentication Server"]
        PRI["Private Key"]
        PUB["Public Key"]

        PRI -->|Sign| JWT["JWT Token"]
        PUB --> JWKS["JWKS Endpoint"]
    end

    JWT --> A["Application A"]
    JWT --> B["Application B"]
    JWT --> C["Application C"]

    JWKS -.->|Public Key| A
    JWKS -.->|Public Key| B
    JWKS -.->|Public Key| C
```

即使其他服務取得 Public Key，也無法使用公鑰偽造有效的 JWT 簽章。

---

## 3. JWK、JWKS 與 JWT 的差異

| 名稱 | 全名 | 用途 |
|---|---|---|
| JWT | JSON Web Token | 傳遞身分及授權資訊 |
| JWK | JSON Web Key | 以 JSON 格式表示單一密碼學金鑰 |
| JWKS | JSON Web Key Set | 包含一個或多個 JWK 的集合 |

```mermaid
flowchart LR
    JWT["JWT"] -->|Signature Verification| JWK["JWK"]

    subgraph JWKS["JWKS"]
        JWK
        JWK2["JWK 2"]
        JWK3["JWK 3"]
    end
```

可以將 JWT 理解為數位憑證，而 JWKS 則是用來取得驗證金鑰的公開目錄。

---

## 4. JWKS 的資料結構

假設 Authentication Server 提供以下 Endpoint：

```http
GET https://auth.example.com/api/auth/jwks
```

回傳資料如下：

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "key-2026-01",
      "use": "sig",
      "alg": "RS256",
      "n": "sX4abC8d...",
      "e": "AQAB"
    },
    {
      "kty": "RSA",
      "kid": "key-2026-02",
      "use": "sig",
      "alg": "RS256",
      "n": "zY7pqR2e...",
      "e": "AQAB"
    }
  ]
}
```

以上為簡化的示意資料，並非有效的完整 RSA 公鑰。

### 4.1 欄位說明

| 欄位 | 全名 | 說明 |
|---|---|---|
| keys | Key Set | 金鑰集合 |
| kty | Key Type | 金鑰類型，例如 RSA、EC、OKP |
| kid | Key ID | 金鑰識別碼 |
| use | Public Key Use | 金鑰用途 |
| alg | Algorithm | 金鑰預期使用的演算法 |
| n | Modulus | RSA 公鑰的模數 |
| e | Exponent | RSA 公鑰的公開指數 |

### 4.2 Key ID（kid）

`kid` 是金鑰的識別碼，讓 Resource Server 能夠從 JWKS 中選取對應的公鑰。

例如 JWT Header：

```json
{
  "alg": "RS256",
  "typ": "at+jwt",
  "kid": "key-2026-02"
}
```

Resource Server 會從 JWKS 中尋找 `kid` 為 `key-2026-02` 的金鑰。

> [!note]
> kid 本身並不代表 Token 可信任，只是協助驗證端選擇金鑰的識別資訊。

---

## 5. JWKS 如何驗證 JWT？

### 5.1 JWT 的結構

使用 JWS Compact Serialization 簽署的 JWT 由三個部分組成：

```text
Header.Payload.Signature
```

| 組成 | 功能 |
|---|---|
| Header | 描述演算法、Token 類型及金鑰識別碼 |
| Payload | 承載使用者身分、權限及其他 Claims |
| Signature | 驗證 Token 的完整性及簽署來源 |

### 5.2 JWT Header

```json
{
  "alg": "RS256",
  "typ": "at+jwt",
  "kid": "key-2026-02"
}
```

### 5.3 JWT Payload

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "scope": "profile:read",
  "iat": 1798358400,
  "exp": 1798359300
}
```

### 5.4 驗證流程

```mermaid
flowchart TD
    A["Receive JWT"] --> B["Read JWT Header"]
    B --> C["Extract kid"]
    C --> D["Search Cached JWKS"]

    D --> E{"Matching Key?"}

    E -->|Yes| F["Verify Signature"]
    E -->|No| G["Refresh JWKS"]

    G --> H{"Matching Key?"}

    H -->|Yes| F
    H -->|No| R["Reject Token"]

    F --> I{"Valid Signature?"}

    I -->|No| R
    I -->|Yes| J["Validate Claims"]

    J --> K{"Valid Claims?"}

    K -->|No| R
    K -->|Yes| L["Check Required Permissions"]

    L --> M{"Authorized?"}
    M -->|Yes| N["Allow Request"]
    M -->|No| O["Deny Request"]
```

### Step 1：讀取 Header

取得 JWT 的 `kid`，並確認演算法符合預先設定的安全政策。

### Step 2：尋找公鑰

從本地快取的 JWKS 尋找對應的 Public Key。

若無法找到，則依照快取與更新策略重新取得 JWKS。

### Step 3：驗證 Signature

使用 Public Key 驗證 JWT Signature，確認：

- 簽章是否有效。
- Token 是否由持有對應私鑰的一方簽署。
- JWT Header 與 Payload 是否遭到竄改。

### Step 4：驗證 Claims

即使 Signature 驗證成功，也不代表該 Token 一定可以被接受。

| Claim | 全名 | 驗證目的 |
|---|---|---|
| iss | Issuer | 是否由信任的 Authentication Server 簽發 |
| aud | Audience | 是否簽發給目前的應用程式或 API |
| exp | Expiration Time | Token 是否已經過期 |
| nbf | Not Before | Token 是否已經生效 |
| iat | Issued At | Token 的簽發時間 |
| sub | Subject | 使用者或主體的識別碼 |
| scope | Scope | Token 所具有的授權範圍 |
| jti | JWT ID | Token 的唯一識別碼 |

### Step 5：驗證授權

確認 Token 是否具有目前 API 所要求的 Scope 或其他權限。

> [!warning]
> Signature Verification 不等於完成 Authorization。
> 即使 Token 簽章有效，也必須確認 Claims、Token 類型及操作權限。

---

## 6. JWKS 與 Key Rotation

Key Rotation（金鑰輪替）是定期更換簽署金鑰的安全機制。

例如 Authentication Server 原本使用 Key A 簽署 JWT。

當系統切換至 Key B 時，如果直接移除 Key A 的公鑰，先前尚未過期的 JWT 就可能無法通過驗證。

因此 JWKS 必須允許新舊金鑰在過渡期間同時存在。

### 6.1 金鑰輪替流程

```mermaid
sequenceDiagram
    participant AS as Authentication Server
    participant J as JWKS Endpoint
    participant RS as Resource Server

    AS->>AS: 使用 Key A 簽署 Token
    AS->>J: 發布 Key A Public Key

    RS->>J: Fetch JWKS
    J-->>RS: Key A

    AS->>AS: 產生 Key B
    AS->>J: 發布 Key A + Key B

    RS->>J: Refresh JWKS
    J-->>RS: Key A + Key B

    AS->>AS: 開始使用 Key B 簽署 Token

    Note over AS,RS: 過渡期間，新舊 Token 皆可驗證

    AS->>AS: 等待 Key A 簽發的 Token 過期
    AS->>J: 移除 Key A

    RS->>J: Refresh JWKS
    J-->>RS: Key B
```

### 6.2 金鑰生命週期

```mermaid
stateDiagram-v2
    [*] --> Generated
    Generated --> Published
    Published --> Active
    Active --> Retired
    Retired --> Removed
    Removed --> [*]

    note right of Published
        提前發布公鑰
    end note

    note right of Active
        使用私鑰簽署 JWT
    end note

    note right of Retired
        停止簽署
        保留公鑰供驗證
    end note
```

### 6.3 不同階段的金鑰狀態

| 階段 | Key A | Key B |
|---|---|---|
| 輪替前 | 簽署及驗證 | 尚未產生 |
| 準備期間 | 簽署及驗證 | 提前發布公鑰 |
| 過渡期間 | 僅供驗證 | 簽署及驗證 |
| 輪替完成 | 移除 | 簽署及驗證 |

正常輪替時，舊公鑰的保留時間應考量：

- JWT 的最長有效期限。
- Clock Skew（時鐘誤差）。
- JWKS 快取與傳播時間。

> [!warning] Private Key Compromise
> 如果私鑰遭到外洩，應採取緊急撤銷及快取失效措施，而非等待正常金鑰輪替週期。

---

## 7. JWKS Cache

Resource Server 不應在每一次 API Request 時重新向 Authentication Server 取得 JWKS。

較合理的設計是在 Resource Server 建立 JWKS Cache。

```mermaid
flowchart TD
    A["API Request"] --> B["JWT Header"]
    B --> C["JWKS Cache"]

    C --> D{"Cache Valid and Key Found?"}

    D -->|Yes| E["Local JWT Verification"]
    D -->|No| F["Fetch Remote JWKS"]

    F --> G["Update Cache"]
    G --> H{"Matching Key?"}

    H -->|Yes| E
    H -->|No| I["Reject Token"]
```

### 快取的優點

- 降低網路延遲。
- 減少 Authentication Server 負載。
- 提升系統可擴展性。
- Authentication Server 暫時離線時，仍可使用有效的快取公鑰進行驗證。

### 快取設計注意事項

- 設定合理的 Cache TTL。
- 遇到未知的 `kid` 時，依策略重新取得 JWKS。
- 避免大量未知 `kid` 造成頻繁的 JWKS 請求。
- 設定網路 Timeout。
- 建立快取失效與緊急金鑰撤銷機制。
- 驗證失敗時，不可直接信任未驗證的 Token。

---

## 8. JWKS 與 OIDC Discovery

[[OIDC]] 提供 Discovery 機制，讓 Client 能夠自動取得 Authentication Server 的相關設定。

OIDC Discovery Endpoint：

```http
GET https://auth.example.com/.well-known/openid-configuration
```

回傳資料示意：

```json
{
  "issuer": "https://auth.example.com",
  "authorization_endpoint": "https://auth.example.com/authorize",
  "token_endpoint": "https://auth.example.com/token",
  "userinfo_endpoint": "https://auth.example.com/userinfo",
  "jwks_uri": "https://auth.example.com/api/auth/jwks",
  "id_token_signing_alg_values_supported": [
    "RS256"
  ]
}
```

其中 `jwks_uri` 指定 JWKS Endpoint 的位置。

### 8.1 Discovery 流程

```mermaid
sequenceDiagram
    participant C as OIDC Client
    participant AS as Authentication Server
    participant J as JWKS Endpoint

    Note over C: 已設定可信任的 Issuer

    C->>AS: GET OpenID Configuration
    AS-->>C: Issuer and Endpoint Metadata

    C->>C: Validate Issuer
    C->>C: Extract jwks_uri

    C->>J: GET JWKS
    J-->>C: Public Key Set

    C->>C: Cache Public Keys
    C->>C: Verify JWT Locally
```

### 8.2 職責區分

| 技術 | 職責 |
|---|---|
| OIDC Discovery | 提供服務設定與 Endpoint 資訊 |
| JWKS | 提供密碼學金鑰集合 |
| JWT | 承載身分或授權資訊 |

> [!important]
> Discovery 必須以預先信任的 Issuer 為起點，不可直接信任任意 JWT 所指定的金鑰來源。

---

## 9. JWKS 與非對稱式簽章演算法

### 9.1 常見演算法

| 演算法 | 金鑰類型 | 說明 |
|---|---|---|
| RS256 | RSA | RSA PKCS#1 v1.5 + SHA-256 |
| PS256 | RSA | RSA-PSS + SHA-256 |
| ES256 | EC | ECDSA P-256 + SHA-256 |
| EdDSA | OKP | 常見實作為 Ed25519 |
| HS256 | Symmetric Key | HMAC + SHA-256 |

其中 HS256 使用對稱式密鑰，簽署及驗證皆使用同一把密鑰。

因此不適合透過公開 JWKS 發布驗證密鑰。

### 9.2 對稱式與非對稱式簽章

```mermaid
flowchart TB
    subgraph Symmetric["Symmetric: HS256"]
        S["Shared Secret"]
        S --> Sign1["Sign JWT"]
        S --> Verify1["Verify JWT"]
    end

    subgraph Asymmetric["Asymmetric: RS256 / ES256"]
        PRI["Private Key"]
        PUB["Public Key"]

        PRI --> Sign2["Sign JWT"]
        PUB --> Verify2["Verify JWT"]
        PUB --> JWKS["Public JWKS"]
    end
```

| 比較項目 | 對稱式簽章 | 非對稱式簽章 |
|---|---|---|
| 簽署與驗證金鑰 | 相同 | 不同 |
| 驗證金鑰是否可公開 | 否 | 是 |
| Resource Server 可否簽署 Token | 持有共享密鑰時可以 | 僅持有公鑰時不可以 |
| 跨服務驗證 | 密鑰管理較複雜 | 適合 |
| 公開 JWKS | 不適合 | 適合 |

---

## 10. 使用 JWKS 的系統架構

假設系統採用中央 Authentication Server 與多個 Resource Server。

```mermaid
flowchart TB
    U["User"]

    subgraph AS["Authentication Server"]
        LOGIN["Authentication"]
        TOKEN["Token Endpoint"]
        KEY["Private Key"]
        JWKS["JWKS Endpoint"]

        LOGIN --> TOKEN
        KEY -->|Sign| TOKEN
    end

    U --> LOGIN
    TOKEN -->|Access Token| U

    U -->|Bearer Token| RS1
    U -->|Bearer Token| RS2
    U -->|Bearer Token| RS3

    subgraph SERVICES["Resource Servers"]
        RS1["User API"]
        RS2["Payment API"]
        RS3["Content API"]
    end

    JWKS -.->|Public Keys| RS1
    JWKS -.->|Public Keys| RS2
    JWKS -.->|Public Keys| RS3
```

此架構的核心設計思想是：

- Centralized Authentication：集中式身分驗證。
- Centralized Token Issuance：集中式 Token 簽發。
- Distributed Token Verification：分散式 Token 驗證。
- Independent Authorization：各服務獨立判斷權限。

---

## 11. Better Auth + Nuxt 實作

### 11.1 Authentication Server

使用 Better Auth 的 JWT Plugin。

```typescript
import { betterAuth } from "better-auth";
import { jwt } from "better-auth/plugins";

export const auth = betterAuth({
  plugins: [
    jwt({
      jwks: {
        keyPairConfig: {
          alg: "RS256"
        }
      }
    })
  ]
});
```

預設 JWKS Endpoint：

```text
/api/auth/jwks
```

JWT Plugin 可以提供：

- JWT 簽署。
- 非對稱式金鑰管理。
- JWKS Endpoint。
- 金鑰輪替相關設定。

> [!note]
> JWT Plugin 本身不等於完整的 OAuth 2.1 或 OIDC Server。
> 若要建立獨立 Authentication Server，仍需要 OAuth Provider Plugin、資料庫及相關授權流程設定。

### 11.2 Resource Server

在其他 Nuxt 應用程式中，可以使用 jose 套件驗證 JWT。

安裝套件：

```bash
pnpm add jose
```

建立：

```text
server/utils/verify-access-token.ts
```

```typescript
import {
  createRemoteJWKSet,
  jwtVerify
} from "jose";

const JWKS = createRemoteJWKSet(
  new URL(
    "https://auth.example.com/api/auth/jwks"
  )
);

export async function verifyAccessToken(
  token: string
) {
  const { payload } = await jwtVerify(
    token,
    JWKS,
    {
      issuer: "https://auth.example.com",
      audience: "https://api.example.com",
      algorithms: ["RS256"],
      typ: "at+jwt",
      requiredClaims: [
        "iss",
        "aud",
        "exp",
        "sub"
      ]
    }
  );

  return payload;
}
```

`createRemoteJWKSet` 負責遠端 JWKS 的取得、金鑰選擇及快取管理。

`jwtVerify` 負責 Token 簽章及指定 Claims 的驗證。

### 11.3 Nuxt Protected API

例如建立：

```text
server/api/profile.get.ts
```

```typescript
import {
  verifyAccessToken
} from "../utils/verify-access-token";

export default defineEventHandler(async (event) => {
  const authorization = getHeader(event, "authorization");

  const match = authorization?.match(/^Bearer\s+(\S+)$/i);

  if (!match) {
    throw createError({
      statusCode: 401,
      statusMessage: "Unauthorized"
    });
  }

  let payload;

  try {
    payload = await verifyAccessToken(match[1]);
  } catch {
    throw createError({
      statusCode: 401,
      statusMessage: "Invalid Access Token"
    });
  }

  const scopes =
    typeof payload.scope === "string"
      ? payload.scope.split(/\s+/)
      : [];

  if (!scopes.includes("profile:read")) {
    throw createError({
      statusCode: 403,
      statusMessage: "Insufficient Scope"
    });
  }

  return {
    userId: payload.sub
  };
});
```

> [!note]
> 此為架構示意，假設 Access Token 採用 RFC 9068 的 at+jwt 類型，且 Issuer、Audience、演算法及 Scope 均與 Authentication Server 實際設定一致。
> 尚未包含完整的 OAuth Provider、資料庫、監控及帳號狀態檢查機制。

---

## 12. JWKS 與 Token Introspection

Resource Server 驗證 Access Token 的常見方式有兩種：

1. JWT Local Verification。
2. Token Introspection。

### 12.1 JWKS Local Verification

```mermaid
sequenceDiagram
    participant C as Client
    participant RS as Resource Server
    participant AS as Authentication Server

    RS->>AS: Fetch JWKS
    AS-->>RS: Public Keys

    Note over RS: Cache JWKS

    C->>RS: API Request + Access Token
    RS->>RS: Verify Signature
    RS->>RS: Validate Claims and Permissions
    RS-->>C: API Response
```

### 12.2 Token Introspection

```mermaid
sequenceDiagram
    participant C as Client
    participant RS as Resource Server
    participant AS as Authentication Server

    C->>RS: API Request + Access Token

    RS->>AS: Introspection Request
    AS->>AS: Check Token Status

    AS-->>RS: Token Metadata and Active Status

    RS->>RS: Check Permissions
    RS-->>C: API Response
```

### 12.3 比較

| 比較項目 | JWKS | Token Introspection |
|---|---|---|
| 驗證方式 | 本地密碼學驗證 | 遠端查詢 |
| 網路延遲 | 低 | 相對較高 |
| Auth Server 負載 | 低 | 相對較高 |
| 分散式架構 | 適合 | 可以使用 |
| 即時撤銷 | 單靠 JWKS 無法做到 | 可查詢最新狀態 |
| Token 類型 | 非對稱簽署 JWT | JWT 或 Opaque Token |
| 離線驗證 | 有效快取存在時可以 | 通常無法進行 |
| 撤銷狀態 | 需額外機制 | 由 Auth Server 管理 |

### 12.4 JWKS 的限制

即使用戶登出、帳號停權或 Refresh Token 遭到撤銷，先前簽發的 JWT 仍可能在有效期限內通過本地驗證。

可搭配以下機制改善：

- Short-lived Access Token。
- [[Refresh Token]] Rotation。
- Token Introspection。
- Token Denylist。
- Session Revocation。
- 高敏感操作額外檢查帳號狀態。

---

## 13. 與 BFF 架構整合

將 JWKS 與 [[BFF]]、[[OAuth]]、[[OIDC]]、[[PKCE]] 及 [[Refresh Token]] 整合。

```mermaid
flowchart TB
    subgraph FRONTEND["Frontend"]
        B["Browser / Nuxt Frontend"]
    end

    subgraph BACKEND["Backend For Frontend"]
        BFF["Nuxt Server / BFF"]
        SESSION["Session Management"]
        STORAGE["Token Storage"]

        BFF --> SESSION
        BFF --> STORAGE
    end

    subgraph AUTH["Authentication Server"]
        AUTHN["Authentication"]
        OAUTH["OAuth / OIDC Provider"]
        TOKEN["Token Endpoint"]
        PRI["Private Key"]
        JWKS["JWKS Endpoint"]

        AUTHN --> OAUTH
        OAUTH --> TOKEN
        PRI -->|Sign JWT| TOKEN
    end

    subgraph RESOURCE["Resource Server"]
        API["Business API"]
        VERIFY["JWT Verification"]
        CACHE["JWKS Cache"]

        API --> VERIFY
        CACHE --> VERIFY
    end

    B <-->|HttpOnly Session Cookie| BFF

    BFF <-->|OAuth / OIDC / PKCE| OAUTH
    BFF <-->|Access Token / Refresh Token| TOKEN

    BFF -->|Bearer Access Token| API

    JWKS -.->|Public Keys| CACHE
```

### 完整請求流程

```mermaid
sequenceDiagram
    participant U as Browser
    participant B as BFF
    participant A as Authentication Server
    participant R as Resource Server

    U->>B: 開始登入
    B-->>U: Redirect to Authorization Endpoint
    U->>A: User Authentication
    A-->>U: Redirect with Authorization Code

    U->>B: Authorization Code
    B->>A: Code + PKCE Verifier
    A-->>B: ID Token + Access Token + Refresh Token

    B->>B: Validate ID Token
    B->>B: Store Tokens and Create Session
    B-->>U: HttpOnly Session Cookie

    U->>B: Application Request
    B->>R: API Request + Access Token

    opt JWKS Cache Missing or Expired
        R->>A: Fetch JWKS
        A-->>R: Public Key Set
    end

    R->>R: Verify JWT Signature
    R->>R: Validate Claims and Authorization

    R-->>B: API Response
    B-->>U: Application Response

    opt Access Token Renewal Required
        B->>A: Refresh Token
        A-->>B: New Access Token
        B->>B: Update Token Storage
    end
```

### 各項技術的定位

| 技術 | 核心職責 |
|---|---|
| [[OAuth]] | 定義授權流程 |
| [[OIDC]] | 提供身分驗證 |
| [[PKCE]] | 保護 Authorization Code 交換流程 |
| [[JWT]] | 承載身分及授權資訊 |
| [[JWKS]] | 發布及管理密碼學金鑰 |
| [[Refresh Token]] | 取得新的 Access Token |
| [[BFF]] | 隔離瀏覽器與後端 Token 管理 |
| [[OIDC Discovery]] | 自動探索身分驗證服務設定 |
| [[Token Introspection]] | 查詢 Token 的有效狀態 |
| [[Key Rotation]] | 金鑰生命週期及輪替管理 |

---

## 14. 正式環境的安全設計原則

### Authentication Server

- 使用非對稱式簽章，例如 RS256 或 ES256。
- 私鑰必須儲存在受保護的環境。
- 可以考慮使用 KMS 或 HSM 管理私鑰。
- JWKS Endpoint 僅公開公鑰。
- 全程使用 HTTPS。
- 為每把金鑰設定唯一的 kid。
- 建立自動化 Key Rotation 機制。
- 建立私鑰外洩的緊急應變機制。
- 設定合理的 Access Token 有效期限。

### Resource Server

- 僅信任預先設定的 Issuer。
- 驗證 Signature。
- 驗證 Issuer、Audience 及 Expiration。
- 限制允許使用的簽章演算法。
- 驗證 Token Type。
- 驗證必要的 Scope 及 Permissions。
- 建立 JWKS Cache。
- 避免頻繁重新取得 JWKS。
- 驗證失敗時應拒絕請求。

### 常見錯誤

- 只解碼 JWT，未驗證 Signature。
- 驗證 Signature 後，未驗證 Claims。
- 未限制允許的簽章演算法。
- 將 ID Token 當成 Access Token 使用。
- 將私鑰或共享密鑰發布至公開 JWKS。
- 信任 JWT Header 任意指定的 jku 或 jwk。
- 輪替金鑰時立即刪除舊公鑰。
- 每一次 API Request 都重新取得 JWKS。
- 誤以為登出後 JWT 會立即失效。

---

## 15. 優點與缺點

### 優點

- 降低 Authentication Server 負載。
- 降低 Token 驗證的網路延遲。
- 支援分散式系統。
- 容易整合 Microservices。
- 支援 Key Rotation。
- Resource Server 不需要持有私鑰。
- Authentication Server 暫時離線時，仍可能使用快取公鑰完成驗證。

### 缺點

- 無法單獨提供即時 Token 撤銷機制。
- 必須管理 JWKS Cache。
- 必須處理金鑰輪替及生命週期。
- 私鑰外洩可能影響使用該私鑰簽署的所有 Token。
- 必須正確管理 Issuer、Audience、Algorithm 等信任設定。

---

## 16. 總結

> [!summary]
> JWKS 是中央身分驗證服務與分散式應用程式之間建立密碼學信任關係的關鍵機制。
>
> Authentication Server 集中管理私鑰與 Token 簽署權限，Resource Server 則透過 JWKS 取得公鑰，獨立驗證 JWT。

其核心架構可以歸納為：

```mermaid
flowchart LR
    A["Authentication Server"]
    B["Private Key"]
    C["Signed JWT"]
    D["JWKS"]
    E["Public Key"]
    F["Resource Server"]

    A --> B
    B -->|Sign| C
    A --> D
    D --> E

    C --> F
    E -->|Verify Signature| F
```

JWKS 本身不是身分驗證協定，也不負責使用者登入、權限管理或 Token 簽發。

它的主要職責是提供標準化的金鑰表示、發布及取得方式，使不同服務能夠安全地驗證 Token。

---

## 17. 延伸閱讀

### Related Notes

- [[OAuth]]
- [[OAuth 2.1]]
- [[OIDC]]
- [[OIDC Discovery]]
- [[PKCE]]
- [[JWT]]
- [[JWS]]
- [[JWE]]
- [[Refresh Token]]
- [[BFF]]
- [[Authentication Server]]
- [[Resource Server]]
- [[Token Introspection]]
- [[Token Revocation]]
- [[Key Rotation]]
- [[Asymmetric Cryptography]]
- [[Better Auth]]
- [[Nuxt]]

### 官方規範

- [RFC 7517 - JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 7518 - JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518)
- [RFC 7519 - JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 8725 - JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 9068 - JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
- [RFC 7662 - OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662)
- [RFC 7009 - OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)

### 開發工具

- [Better Auth - JWT Plugin](https://better-auth.com/docs/plugins/jwt)
- [Better Auth - OAuth Provider](https://better-auth.com/docs/plugins/oauth-provider)
- [jose - JavaScript JOSE Library](https://github.com/panva/jose)