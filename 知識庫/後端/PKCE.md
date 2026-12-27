---
title: PKCE
created: 2026-12-28
updated: 2026-12-28
type: knowledge
domain: 後端
source: 原始資料/PKCE（Proof Key for Code Exchange).md
status: processed
verification: verified
confidence: high
tags:
  - oauth
  - oidc
  - security
  - authentication
  - backend
aliases:
  - Proof Key for Code Exchange
---

> [!abstract] 核心摘要
> PKCE（Proof Key for Code Exchange，RFC 7636）是 [[OAuth]] Authorization Code Flow 的安全擴充機制。透過每次授權請求產生的一次性高熵秘密 `code_verifier` 與其單向雜湊 `code_challenge`，防止授權碼在瀏覽器重導向過程中遭攔截與冒用。

## 關鍵重點
- **核心防禦目標**：即使攻擊者攔截到 Authorization Code，若沒有發起授權請求時綁定的 `code_verifier`，在 Token Endpoint 兌換 Token 時將被拒絕（`invalid_grant`）。
- **強制 `S256` 方法**：`code_challenge = BASE64URL(SHA256(code_verifier))`；RFC 9700 已棄用 `plain` 方法，並強制所有 Public Client 必須使用 PKCE、強烈建議 Confidential Client 一併啟用。
- **不可取代 Client Secret**：`client_secret` 驗證的是「Client 應用程式身分」；PKCE 驗證的是「授權交易的連續性」，Confidential Client 應同時使用兩者。
- **與 `state` / `nonce` 互補**：`state` 防範授權回應 [[XSS 與 CSRF|CSRF]]、`nonce` 防範 [[ID Token]] 重放、PKCE 保護授權碼交換；三者各司其職。
- **安全邊界**：PKCE 無法單獨保護已核發的 [[Access Token]] 與 [[Refresh Token]]，仍須搭配 [[TLS|HTTPS]]、[[BFF（Backend for Frontend）|BFF]] 或 [[DPoP]] 等機制。

## 詳細內容

### 1. 參數規格與轉換機制

| 參數 | 說明 | 規格要求 |
| --- | --- | --- |
| `code_verifier` | 每次授權請求產生的一次性密碼學隨機字串 | 長度 43～128 字元，使用 CSPRNG 產生，不可重複使用 |
| `code_challenge` | 由 `code_verifier` 單向雜湊產生的挑戰值 | `BASE64URL(SHA256(code_verifier))`（移除 Padding `=`） |
| `code_challenge_method` | 轉換演算法 | 必須使用 `S256`（`plain` 已不安全並遭棄用） |

### 2. 運作流程與防禦機制

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant C as OAuth Client
    participant A as Authorization Server

    U->>C: 發起登入
    Note over C: 生成 code_verifier 與 code_challenge (S256)
    C->>A: GET /authorize (code_challenge, code_challenge_method=S256, state)
    U->>A: 身分驗證與授權
    Note over A: 產生 Authorization Code 並綁定 code_challenge
    A-->>C: Redirect Callback (code, state)
    Note over C: 驗證 state
    C->>A: POST /token (code, code_verifier)
    Note over A: 計算 SHA256(code_verifier) 並比對儲存的 code_challenge
    alt Challenge 一致且授權碼未曾使用
        A-->>C: Access Token / ID Token / Refresh Token
    else Challenge 不一致或授權碼無效
        A-->>C: 400 invalid_grant
    end
```

- **授權端安全要求**：Authorization Code 必須短效、一次性使用（原子性消耗），並與 `client_id`、`redirect_uri` 及 `code_challenge` 嚴格綁定，同時防止 PKCE Downgrade Attack（禁止未帶 `code_challenge` 或降級為 `plain`）。
- **嚴禁提早傳送 Verifier**：`code_verifier` 絕不可出現在 `/authorize` 請求中，僅能在最後向 `/token` 交換憑證時傳送，交換完成後應立即清除。

### 3. PKCE vs. Client Secret vs. State / Nonce

| 機制 | 產生時機 | 主要防範目標 | 驗證時機 |
| --- | --- | --- | --- |
| `code_verifier`（PKCE） | 每次授權請求 | Authorization Code 攔截與注入攻擊 | Token Exchange |
| `client_secret` | Client 註冊時 | Confidential Client 身分冒用 | Client Authentication |
| `state` | 每次授權請求 | 授權流程 CSRF | Callback |
| `nonce` | 每次登入請求 | [[ID Token]] 重放攻擊 | ID Token Validation |

## 範例與實作細節

### Node.js（伺服器端 / BFF）產生與驗證 PKCE
```typescript
import { randomBytes, createHash } from "node:crypto";

// 1. Client 端產生 Verifier 與 Challenge
const codeVerifier = randomBytes(32).toString("base64url");
const codeChallenge = createHash("sha256")
  .update(codeVerifier)
  .digest("base64url");

// 2. Authorization Server 端驗證
const calculatedChallenge = createHash("sha256")
  .update(receivedCodeVerifier)
  .digest("base64url");

const isValid = calculatedChallenge === storedCodeChallenge;
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - RFC 7636：`code_verifier` 長度 43～128 字元、`S256` 計算方式與 Base64URL 無 padding 規範。
>   - RFC 9700（BCP 240）：Public Client 強制使用 PKCE（`S256`）、Confidential Client 強烈建議使用，Authorization Server 須防範 PKCE Downgrade Attack。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：無。

## 關聯筆記
- [[OAuth]]
- [[OpenID Connect（OIDC）]]
- [[BFF（Backend for Frontend）]]
- [[Refresh Token]]
- [[Access Token]]
- [[ID Token]]
- [[DPoP]]
- [[XSS 與 CSRF]]

## 參考來源
- [RFC 7636 — Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636.html)
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
