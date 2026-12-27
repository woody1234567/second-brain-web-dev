---
title: PKCE
aliases:
  - Proof Key for Code Exchange
tags:
  - OAuth
  - OIDC
  - Authentication
  - Security
  - WebArchitecture
---

# PKCE（Proof Key for Code Exchange）

## 1. 概念介紹

PKCE（Proof Key for Code Exchange，讀音為 Pixy）是 OAuth 2.0 Authorization Code Flow 的安全擴充機制，也是 OAuth 2.1 架構的重要安全機制。

主要目的是防止 Authorization Code Interception Attack（授權碼攔截攻擊）及授權碼遭到冒用。

PKCE 透過一次性的秘密字串，確保交換 Token 的一方持有發起授權請求時所綁定的秘密。

最初是為了解決 Public Client 無法安全保存 Client Secret 的問題，例如：

- SPA（Single Page Application）
- Mobile Application
- Desktop Application

現今也建議 Confidential Client 使用 PKCE。

---

## 2. 為什麼需要 PKCE？

### 傳統 Authorization Code Flow

```mermaid
sequenceDiagram
    actor U as User
    participant C as OAuth Client
    participant A as Authorization Server

    U->>C: 發起登入
    C->>A: Authorization Request
    U->>A: 身分驗證與授權
    A-->>C: Authorization Code（Redirect）
    C->>A: Authorization Code Exchange
    A-->>C: Access Token
```

Authorization Code 會透過瀏覽器重新導向傳回 Client。

如果攻擊者成功攔截 Authorization Code，而系統缺少有效的保護機制，攻擊者就可能搶先使用該 Code 交換 Access Token。

### Authorization Code Interception Attack

```mermaid
sequenceDiagram
    participant C as Legitimate Client
    participant A as Authorization Server
    participant H as Attacker

    C->>A: Authorization Request
    A-->>C: Authorization Code
    Note over C,H: Authorization Code 遭攔截
    H->>A: 使用被攔截的 Code
    A-->>H: Access Token
    Note over H: 攻擊成功
```

上述情境假設 Client 為 Public Client，且沒有 PKCE 或其他有效的授權碼保護機制。

---

## 3. PKCE 核心參數

| Parameter | 說明 |
| --- | --- |
| `code_verifier` | Client 產生的一次性高隨機性秘密字串 |
| `code_challenge` | Verifier 經過轉換後的結果 |
| `code_challenge_method` | Challenge 的轉換方式，建議使用 S256 |

### Code Verifier

由 Client 在每次 Authorization Request 前產生。

規格：

- 長度為 43 至 128 個字元。
- 具有足夠的隨機性。
- 建議使用 Cryptographically Secure Random Number Generator。
- 每次授權請求必須重新產生。
- 不應重複使用。
- 必須安全保存直到授權流程結束。

### Code Challenge

採用 S256 時，Code Challenge 由以下公式產生：

$$
Challenge = Base64URL(SHA256(Verifier))
$$

```mermaid
flowchart TD
    A["Code Verifier<br/>一次性秘密字串"]
    B["SHA-256<br/>單向雜湊"]
    C["Base64URL Encoding<br/>移除 Padding"]
    D["Code Challenge"]

    A --> B --> C --> D
```

由於 SHA-256 是單向雜湊函數，在 Verifier 具有足夠隨機性的情況下，攻擊者無法實際可行地透過 Challenge 反推出 Verifier。

> [!important]
> Base64URL 是編碼方式，不是加密方式。
> PKCE 的安全性來自高隨機性的 Verifier 與 SHA-256 單向雜湊。

---

## 4. PKCE 完整運作流程

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant C as OAuth Client
    participant A as Authorization Server

    U->>C: 發起登入

    Note over C: 生成 Code Verifier
    Note over C: 計算 Code Challenge

    C->>A: Authorization Request<br/>code_challenge<br/>code_challenge_method=S256

    U->>A: 身分驗證與授權

    Note over A: 產生 Authorization Code
    Note over A: 綁定 Code Challenge

    A-->>C: Redirect Callback<br/>Authorization Code

    C->>A: Token Request<br/>code + code_verifier

    Note over A: 重新計算 Code Challenge

    alt Challenge 一致且其餘驗證成功
        A-->>C: Access Token / ID Token
    else Challenge 不一致
        A-->>C: invalid_grant
    end
```

### Step 1：生成 Code Verifier

Client 在登入前產生一次性的 Code Verifier，並計算對應的 Code Challenge。

以 Nuxt 的 Node.js 伺服器端環境為例：

```typescript
import { randomBytes, createHash } from "node:crypto";

const codeVerifier = randomBytes(32)
  .toString("base64url");

const codeChallenge = createHash("sha256")
  .update(codeVerifier)
  .digest("base64url");
```

Client 必須將 Code Verifier 與本次登入交易安全綁定。

### Step 2：發起 Authorization Request

Client 將使用者透過瀏覽器重新導向至 Authorization Server。

```http
GET /authorize?
    response_type=code
    &client_id=app-a
    &redirect_uri=https://app-a.example.com/callback
    &scope=openid profile email
    &state=RANDOM_STATE
    &nonce=RANDOM_NONCE
    &code_challenge=CODE_CHALLENGE
    &code_challenge_method=S256
```

此階段會傳送：

- Client ID
- Redirect URI
- Scope
- State
- Nonce（OIDC）
- Code Challenge
- Code Challenge Method

> [!warning]
> 此階段不可以將 Code Verifier 傳送至 Authorization Endpoint。

### Step 3：使用者驗證與授權

Authorization Server 負責：

1. 驗證 Client 與 Redirect URI。
2. 驗證 Authorization Request。
3. 進行使用者身分驗證。
4. 處理使用者授權。
5. 產生 Authorization Code。
6. 將 Authorization Code 與 Code Challenge 綁定。

Authorization Server 概念上的資料結構：

```typescript
interface AuthorizationCode {
  code: string;
  clientId: string;
  userId: string;
  redirectUri: string;
  scopes: string[];
  codeChallenge: string;
  codeChallengeMethod: "S256";
  expiresAt: Date;
  used: boolean;
}
```

Authorization Code 必須具有：

- 短效性。
- 一次性使用限制。
- Client ID 綁定。
- Redirect URI 綁定。
- Code Challenge 綁定。

### Step 4：Redirect Callback

Authorization Server 將使用者重新導向至 Client。

```http
HTTP/1.1 302 Found

Location: https://app-a.example.com/callback
    ?code=AUTHORIZATION_CODE
    &state=RANDOM_STATE
```

Client 收到 Authorization Code 後，應驗證 State 是否與原始登入交易相符。

### Step 5：Token Exchange

Client 向 Token Endpoint 發出請求。

```http
POST /token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=AUTHORIZATION_CODE
&client_id=app-a
&redirect_uri=https://app-a.example.com/callback
&code_verifier=CODE_VERIFIER
```

此時才會將 Code Verifier 傳送至 Authorization Server。

如果是 Confidential Client，還必須進行適當的 Client Authentication，例如：

- Client Secret Basic
- Client Secret Post
- Private Key JWT

### Step 6：Authorization Server 驗證

Authorization Server 根據收到的 Code Verifier 重新計算 Code Challenge。

```typescript
const calculatedChallenge = createHash("sha256")
  .update(receivedCodeVerifier)
  .digest("base64url");

const isValid =
  calculatedChallenge === storedCodeChallenge;
```

```mermaid
flowchart TD
    A["收到 Authorization Code + Code Verifier"]
    B["查詢 Authorization Code"]
    C{"Code 是否有效？"}
    D["重新計算 Code Challenge"]
    E{"Challenge 是否一致？"}
    F["完成其餘驗證並原子性消耗 Code"]
    G["核發 Token"]
    H["拒絕請求：invalid_grant"]

    A --> B --> C
    C -->|Yes| D --> E
    C -->|No| H
    E -->|Yes| F --> G
    E -->|No| H
```

若驗證成功，Authorization Server 可以根據授權範圍核發：

- Access Token
- Refresh Token（若適用）
- ID Token（OIDC）

若驗證失敗，拒絕 Token Exchange：

```json
{
  "error": "invalid_grant"
}
```

> [!note]
> 上述程式碼僅用於解釋 PKCE 原理，並非完整的 OAuth Server 安全實作。

---

## 5. PKCE 如何防禦攻擊？

```mermaid
sequenceDiagram
    participant C as Legitimate Client
    participant A as Authorization Server
    participant H as Attacker

    C->>A: Authorization Request + Challenge
    A-->>C: Authorization Code

    Note over C,H: 攻擊者取得 Authorization Code

    H->>A: Authorization Code + Incorrect Verifier
    A-->>H: invalid_grant

    C->>A: Authorization Code + Correct Verifier
    A-->>C: Access Token

    Note over C: 合法 Client 成功取得 Token
```

即使攻擊者取得 Authorization Code 或 Code Challenge，只要沒有取得正確的 Code Verifier，就無法通過 PKCE 驗證。

---

## 6. PKCE vs. Client Secret

| 比較項目 | Client Secret | PKCE |
| --- | --- | --- |
| 主要用途 | 驗證 Client 身分 | 驗證授權交易連續性 |
| 產生時機 | Client 註冊時 | 每次授權請求 |
| 有效期間 | 通常長期有效 | 單次授權流程 |
| 可否重複使用 | 可以 | 不應重複使用 |
| Public Client | 無法安全保存 | 適合 |
| Confidential Client | 適合 | 適合 |
| 防範目標 | Client 冒用 | Authorization Code 攔截與冒用 |

> [!important]
> PKCE 並不是 Client Secret 的替代品。
> Confidential Client 可以同時使用 Client Authentication 與 PKCE。

根據 RFC 9700：

- Public Client 必須使用 PKCE。
- Confidential Client 建議使用 PKCE。
- Authorization Server 必須支援 PKCE。

---

## 7. PKCE vs. State vs. Nonce

| Parameter | 主要用途 | 驗證時機 |
| --- | --- | --- |
| `state` | 防止 CSRF、關聯授權請求與回應 | Callback |
| `nonce` | 防止 ID Token 重放、綁定 OIDC 登入交易 | ID Token Validation |
| `code_verifier` | 防止 Authorization Code 遭攔截或冒用 | Token Exchange |
| `client_secret` | 驗證 Confidential Client 身分 | Client Authentication |

```mermaid
flowchart TD
    A["Authorization Request<br/>State + Nonce + Challenge"]
    B["Redirect Callback"]
    C["State Validation"]
    D["Token Exchange<br/>Code + Verifier"]
    E["PKCE Validation<br/>Client Authentication（如適用）"]
    F["Token Response"]
    G["ID Token Validation<br/>Signature + Issuer + Audience + Nonce"]
    H["建立本地 Application Session"]

    A --> B --> C --> D --> E --> F --> G --> H
```

這些參數並非相同的安全機制，而是在授權及身分驗證流程中提供不同層級的保護。

---

## 8. OAuth 2.1 與 OIDC 架構中的 PKCE

假設使用 Nuxt + Better Auth 建立一個獨立的 Authentication Server，供多個應用程式共用身分驗證服務。

```mermaid
flowchart TB
    subgraph AuthServer["Central Authentication Server"]
        AUTH["Nuxt + Better Auth"]
        OIDC["OAuth / OIDC Provider"]
        DB[("Identity Database")]

        AUTH --> OIDC
        AUTH --> DB
    end

    subgraph Applications["Applications"]
        A["Nuxt Web App<br/>Confidential Client"]
        B["Mobile App<br/>Public Client"]
        C["SPA Dashboard<br/>Public Client"]
    end

    A <-->|"Authorization Code + PKCE"| OIDC
    B <-->|"Authorization Code + PKCE"| OIDC
    C <-->|"Authorization Code + PKCE"| OIDC
```

### Authentication Server 職責

- User Authentication
- Identity Management
- Session Management
- Client Registration
- Authorization Code Issuance
- PKCE Validation
- Access Token Issuance
- Refresh Token Issuance
- ID Token Issuance
- JWKS Management

### OAuth Client 職責

- 產生 Code Verifier。
- 產生 Code Challenge。
- 發起 Authorization Request。
- 驗證 Callback State。
- 執行 Token Exchange。
- 驗證 ID Token。
- 安全管理 Token 與 Application Session。

---

## 9. PKCE 與 BFF 架構

對於 Nuxt SSR Application，建議採用 BFF（Backend for Frontend）架構。

由 BFF 負責 OAuth Client 的相關操作，而不是直接由瀏覽器管理 Token。

```mermaid
flowchart LR
    B["Browser"]

    subgraph Application["Nuxt Application"]
        N["Nuxt BFF"]
        S[("Session Store")]
        N <--> S
    end

    subgraph Identity["Authentication Server"]
        A["Better Auth<br/>OAuth / OIDC Provider"]
    end

    R["Resource Server / API"]

    B <-->|"Session Cookie"| N
    B <-->|"登入 Redirect"| A
    N <-->|"Code Exchange + PKCE"| A
    N <-->|"Access Token"| R
```

### BFF Authentication Flow

```mermaid
sequenceDiagram
    autonumber
    actor B as Browser
    participant N as Nuxt BFF
    participant A as Auth Server
    participant R as Resource Server

    B->>N: GET /login

    Note over N: 生成 State、Nonce、Verifier、Challenge
    Note over N: 安全保存登入交易資訊

    N-->>B: Redirect to Authorization Endpoint
    B->>A: Authorization Request + Challenge

    Note over A: 使用者完成登入與授權

    A-->>B: Redirect with Authorization Code
    B->>N: Callback + Code + State

    Note over N: 驗證 State

    N->>A: Token Exchange + Code Verifier
    A-->>N: Access Token + ID Token

    Note over N: 驗證 ID Token
    Note over N: 安全保存 Token 並建立 Session

    N-->>B: HttpOnly Session Cookie

    B->>N: API Request + Session Cookie
    N->>R: API Request + Access Token
    R-->>N: Response
    N-->>B: Response
```

### BFF 架構的安全優點

- Access Token 不需要暴露給瀏覽器 JavaScript。
- Refresh Token 可保存在伺服器端。
- Client Secret 不會暴露至前端。
- Code Verifier 可由伺服器端安全管理。
- 瀏覽器只需持有 Session Cookie。
- 可集中處理 Token 更新及 Session 管理。

Session Cookie 建議依部署架構適當設定：

- `HttpOnly`
- `Secure`
- `SameSite`

同時仍須實作 CSRF 防護、Session 過期機制及 XSS 防護。

---

## 10. PKCE 安全實作注意事項

- [ ] 每次授權請求重新產生 Code Verifier。
- [ ] 使用具備密碼學安全性的隨機數產生器。
- [ ] 使用 S256，而不是 Plain。
- [ ] 安全保存 Verifier 並綁定該次登入交易。
- [ ] Authorization Code 僅允許使用一次。
- [ ] Authorization Code 設定短效期限。
- [ ] 嚴格驗證 Redirect URI。
- [ ] 驗證 Client ID。
- [ ] 驗證 State。
- [ ] OIDC 使用 Nonce 驗證登入交易。
- [ ] 防止 PKCE Downgrade Attack。
- [ ] 使用 HTTPS。
- [ ] 不將 Token 或 Verifier 寫入應用程式 Log。
- [ ] Token Exchange 完成後清除登入交易的秘密資訊。
- [ ] Confidential Client 實作適當的 Client Authentication。

---

## 11. PKCE 的安全限制

PKCE 並不能解決所有 OAuth 安全問題。

PKCE 無法單獨防止：

- Access Token 發行後遭竊取。
- Refresh Token 遭竊取。
- Client Secret 洩漏。
- 惡意程式取得 Code Verifier。
- Session Hijacking。
- XSS 攻擊。
- 所有類型的 CSRF 攻擊。

因此仍須搭配：

- HTTPS / TLS
- State
- Nonce（OIDC）
- Client Authentication
- Secure Session Management
- Token Validation
- Refresh Token Rotation（適用時）
- DPoP 或 mTLS（需要 Sender-Constrained Token 時）

---

## 12. 重點總結

PKCE 的本質是利用一次性的秘密字串，將 Authorization Request 與 Token Exchange 綁定在同一個授權交易中。

> Authorization Code 證明使用者已完成授權，而 Code Verifier 證明交換 Token 的一方持有發起該次授權時所綁定的秘密。

在現代 OAuth / OIDC 架構中，建議採用：

```mermaid
flowchart TD
    A["OAuth 2.1 + OIDC"]
    A --> B["Authorization Code Flow"]
    A --> C["PKCE S256"]
    A --> D["State / Nonce"]
    A --> E["HTTPS / TLS"]
    A --> F["Secure Token Management"]

    F --> G["BFF Architecture"]
    F --> H["Refresh Token Rotation"]
    F --> I["ID Token Validation"]
```

---

## 13. 延伸筆記

- [[OAuth]]
- [[OAuth 2.1]]
- [[OIDC]]
- [[Authorization Code Flow]]
- [[BFF]]
- [[Access Token]]
- [[Refresh Token]]
- [[ID Token]]
- [[JWT]]
- [[JWKS]]
- [[DPoP]]
- [[Authentication Server]]
- [[Better Auth]]

---

## 14. References

- [RFC 7636 — Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636.html)
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749.html)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OAuth 2.1 Specification](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)