---
title: Refresh Token
created: 2026-12-28
updated: 2026-12-28
type: knowledge
domain: 後端
source: 原始資料/Refresh Token（更新權杖）.md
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
  - 更新權杖
---

> [!abstract] 核心摘要
> Refresh Token 是 [[OAuth]] 授權架構中的長效憑證，用於在短效 [[Access Token]] 過期後，無須使用者重新登入即可向 Authorization Server 換發新的 Access Token，藉此在安全性與使用者體驗之間取得平衡。

## 關鍵重點
- **嚴格隔離使用對象**：Refresh Token 僅能傳送至 Authorization Server 的 Token Endpoint，**絕不可傳送給 Resource Server**。
- **RFC 9700 強制保護**：Public Client 的 Refresh Token 必須採用 **Refresh Token Rotation** 或 **Sender-Constrained Token**（如 [[DPoP]] 或 mTLS），以防範重放攻擊。
- **Token Family 與 Reuse Detection**：搭配 Rotation 時，若偵測到已失效的舊 Refresh Token 再次被使用，Authorization Server 應立即撤銷整個 Token Family，迫使 Client 重新授權。
- **雙重效期控管**：建議同時設定 **Sliding Expiration（Idle Timeout）** 與 **Absolute Expiration（Token Family 最長上限）**，避免授權無限延長。
- **格式與儲存**：Authorization Server 端建議將 Refresh Token 實作為 Opaque Token 並儲存雜湊值（`token_hash`）；Web 應用應優先採用 [[BFF（Backend for Frontend）|BFF]] 將其加密儲存於伺服器端，避免暴露於瀏覽器 `localStorage` 遭 [[XSS 與 CSRF|XSS]] 竊取。

## 詳細內容

### 1. Access Token 與 Refresh Token 比較

| 比較項目 | [[Access Token]] | Refresh Token |
| --- | --- | --- |
| 主要用途 | 存取受保護 API | 向 AS 換發新的 Access Token |
| 典型效期 | 短效（如 15 分鐘） | 長效（如 7～30 天，受 Idle/Absolute 上限控管） |
| 接收對象 | Resource Server | Authorization Server |
| 建議格式 | JWT（如 `at+jwt`）或 Opaque | Opaque Token（便於集中追蹤 Rotation 與撤銷） |
| 儲存安全要求 | 高 | 極高（外洩將導致長期未授權存取） |

### 2. Refresh Token Rotation 與 Reuse Detection

```mermaid
sequenceDiagram
    autonumber
    participant C as Legitimate Client
    participant AS as Authorization Server
    participant A as Attacker

    Note over C,A: Attacker 竊取了已核發的 RT1
    C->>AS: POST /token (refresh_token=RT1)
    AS->>AS: 使 RT1 失效，核發 AT2 + RT2
    AS-->>C: AT2 + RT2

    A->>AS: POST /token (重放 RT1)
    AS->>AS: 偵測到 RT1 重複使用 (Reuse Detection)
    AS->>AS: 立即撤銷整個 Token Family (包含 RT2)
    AS-->>A: 400 invalid_grant

    C->>AS: POST /token (refresh_token=RT2)
    AS-->>C: 400 invalid_grant (須重新授權)
```

### 3. 資料庫設計與併發控制（Opaque Refresh Token）

- **核心欄位**：`id`、`token_hash`、`family_id`、`parent_token_id`、`user_id`、`client_id`、`session_id`、`scope`、`issued_at`、`expires_at`、`used_at`、`revoked_at`。
- **原子性與競態問題**：
  - Authorization Server 執行 Rotation 時須使用資料庫交易（Transaction），確保「標記舊 Token 已使用」與「核發新 Token」具備原子性。
  - BFF 或 Client 端若同時發出多個 API 請求且同時觸發 Token Refresh，應共用同一次更新鎖（Single-flight / Mutex），避免第二個請求使用舊 Refresh Token 誤觸發 Reuse Detection。

### 4. Session 與 Token 生命週期分離

- **Central Authentication Session**（IdP 登入狀態）、**Application Session**（各應用本地狀態）、**[[Access Token]]** 與 **Refresh Token** 各自獨立管理。
- 撤銷 Refresh Token（[[Token Introspection 與 Revocation|RFC 7009]]）可阻斷後續換發，但若 Resource Server 採用無狀態 [[JWKS]] 驗證 JWT Access Token，已核發的 Access Token 在到期前仍可能有效。

## 範例與實作細節

### 更新 Access Token 請求與回應（RFC 6749 Section 6）
```http
POST /oauth2/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&refresh_token=refresh_token_A
&client_id=app-a
```

```json
{
  "access_token": "access_token_B",
  "refresh_token": "refresh_token_B",
  "token_type": "Bearer",
  "expires_in": 900
}
```

> [!note] Confidential Client 驗證
> 若 Client 為 Confidential Client（如 BFF），呼叫 `/token` 與 `/revoke` 時仍須附上 Client Authentication（如 `client_secret_basic`、`private_key_jwt` 或 mTLS）。

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - **RFC 6749 Section 6**（Refresh Token 請求參數與 `scope` 不可超出原授權範圍）。
>   - **RFC 9700 Section 4.14**：Public Client 強制要求 Refresh Token Rotation 或 Sender-Constrained（[[DPoP]] RFC 9449 / mTLS）。
>   - **RFC 7009**：Token Revocation 端點與 `token_type_hint` 規範。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：無；範例中的有效期限（15 分鐘、30 天等）已明確標註為實務參考值而非規範強制值。

## 關聯筆記
- [[OAuth]]
- [[OpenID Connect（OIDC）]]
- [[PKCE]]
- [[BFF（Backend for Frontend）]]
- [[JWKS]]
- [[Access Token]]
- [[DPoP]]
- [[Token Introspection 與 Revocation]]
- [[Session 與 Cookie]]
- [[XSS 與 CSRF]]

## 參考來源
- [RFC 6749 — Section 6: Refreshing an Access Token](https://www.rfc-editor.org/rfc/rfc6749#section-6)
- [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
- [RFC 9449 — Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
