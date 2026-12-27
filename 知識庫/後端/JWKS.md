---
title: JWKS
created: 2026-12-28
updated: 2026-12-28
type: knowledge
domain: 後端
source: 原始資料/JWKS（JSON Web Key Set）.md
status: processed
verification: verified
confidence: high
tags:
  - jwt
  - security
  - oauth
  - oidc
  - backend
aliases:
  - JSON Web Key Set
  - JSON Web Key
  - JWK
---

> [!abstract] 核心摘要
> JWKS（JSON Web Key Set，RFC 7517）是以 JSON 格式公開密碼學公鑰集合的標準格式。Authentication Server 集中以私鑰簽署 [[JWT]] 並透過 JWKS Endpoint 發布公鑰，讓各個 Resource Server 與 Client 能夠在本地快取公鑰、分散且獨立地驗證 Token 簽章。

## 關鍵重點
- **信任分離架構**：私鑰僅保存於中央 Authentication Server，Resource Server 僅取得公開 JWKS 即可獨立驗章，降低授權伺服器負載與驗證延遲。
- **僅適用非對稱式簽章**：`RS256`、`PS256`、`ES256`、`EdDSA` 等非對稱演算法適合透過公開 JWKS 發布公鑰；對稱式演算法（如 `HS256`）絕不可發布至公開 JWKS。
- **完整驗證五步驟**：讀取 Header `kid` 與演算法白名單 → 查詢本地 JWKS 快取 → 驗證 Signature → 驗證必要 Claims（`iss`、`aud`、`exp`、`typ` 等）→ 驗證 Scope／業務權限。
- **金鑰輪替（Key Rotation）**：切換新金鑰時，須先在 JWKS 同時發布新舊公鑰，待舊簽署 Token 皆過期並考量 Clock Skew 與快取 TTL 後，才移除舊公鑰。
- **即時撤銷限制**：單靠 JWKS 本地驗證無法即時感知使用者登出或帳號停權，須搭配短效 [[Access Token]]、[[Refresh Token]] 輪替或 [[Token Introspection 與 Revocation|Token Introspection]]。

## 詳細內容

### 1. JWK、JWKS 與 JWT 關係與結構

| 名稱 | 全名 | 職責 |
| --- | --- | --- |
| [[JWT]] | JSON Web Token | 承載使用者身分或授權 Claims 的憑證（常見為 `Header.Payload.Signature`） |
| JWK | JSON Web Key | 以 JSON 表示單一密碼學金鑰（含 `kty`, `kid`, `use`, `alg` 與公鑰參數如 `n`/`e`） |
| JWKS | JSON Web Key Set | 包含 `{ "keys": [...] }` 的金鑰集合，常透過 [[OpenID Connect（OIDC）\|OIDC]] Discovery 的 `jwks_uri` 取得 |

- **`kid`（Key ID）**：僅用於從 JWKS 中索引對應公鑰，本身不代表 Token 可信任。
- **安全警告**：切勿信任 JWT Header 中任意傳入的 `jku` 或 `jwk` 欄位；Client 與 RS 只能從預先信任的 Issuer（或經驗證的 Discovery）取得 `jwks_uri`。

### 2. JWKS 快取與 Key Rotation 流程

```mermaid
sequenceDiagram
    participant AS as Authentication Server
    participant J as JWKS Endpoint
    participant RS as Resource Server

    AS->>AS: 產生 Key B，保留 Key A 簽署
    AS->>J: 發布 Key A + Key B 公鑰
    RS->>J: Refresh JWKS (Cache Miss / TTL)
    J-->>RS: Key A + Key B
    AS->>AS: 切換使用 Key B 簽署新 Token
    Note over AS,RS: 過渡期間，Key A 與 Key B 簽署的 Token 皆可驗證
    AS->>AS: 等待 Key A Token 全數過期
    AS->>J: 移除 Key A
```

- **快取設計**：Resource Server 應快取 JWKS（例如使用 `jose` 的 `createRemoteJWKSet`），避免每次 API 請求皆遠端抓取，同時限制未知 `kid` 觸發重新抓取的頻率（防範 DoS）並設定網路 Timeout。
- **私鑰外洩應變**：若私鑰外洩，須立即緊急撤銷受影響金鑰並強制更新／清空快取，不可等待正常輪替週期。

### 3. JWKS 本地驗證 vs. Token Introspection

| 比較項目 | JWKS 本地驗證 | [[Token Introspection 與 Revocation\|Token Introspection]] |
| --- | --- | --- |
| 驗證方式 | 本地密碼學驗證 | 遠端查詢 Authorization Server |
| 延遲與負載 | 低延遲、Auth Server 負載低 | 較高延遲、Auth Server 負載較高 |
| Token 格式 | 非對稱簽署 [[JWT]] | JWT 或 Opaque Token |
| 即時撤銷能力 | 無法單獨即時感知 | 可即時查詢 `active` 狀態 |

## 範例與實作細節

### 1. Better Auth（Authentication Server）設定 JWT Plugin
```typescript
import { betterAuth } from "better-auth";
import { jwt } from "better-auth/plugins";

export const auth = betterAuth({
  plugins: [
    jwt({
      jwks: {
        keyPairConfig: {
          alg: "RS256",
        },
      },
    }),
  ],
});
// 預設 JWKS Endpoint：/api/auth/jwks
```

### 2. Nuxt Resource Server 使用 `jose` 驗證 Access Token
```typescript
// server/utils/verify-access-token.ts
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://auth.example.com/api/auth/jwks")
);

export async function verifyAccessToken(token: string) {
  const { payload } = await jwtVerify(token, JWKS, {
    issuer: "https://auth.example.com",
    audience: "https://api.example.com",
    algorithms: ["RS256"],
    typ: "at+jwt", // 依 RFC 9068 限制 Access Token 類型，防範跨類型 Token 混用
    requiredClaims: ["iss", "aud", "exp", "sub"],
  });

  return payload;
}
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - **RFC 7517（JWK/JWKS）**、**RFC 8725（JWT BCP）**、**RFC 9068（`at+jwt`）**。
>   - **`jose` 函式庫**：`createRemoteJWKSet` 與 `jwtVerify` 支援 `issuer`、`audience`、`algorithms`、`typ`（強制檢查 Header `typ`）與 `requiredClaims` 選項。
>   - **Better Auth**：`jwt` plugin 支援 `jwks.keyPairConfig` 設定非對稱演算法（如 `RS256`、`ES256`、`EdDSA`），預設曝露 `/api/auth/jwks` 端點。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：無。

## 關聯筆記
- [[JWT]]
- [[OAuth]]
- [[OpenID Connect（OIDC）]]
- [[Access Token]]
- [[Refresh Token]]
- [[BFF（Backend for Frontend）]]
- [[Token Introspection 與 Revocation]]
- [[TLS]]

## 參考來源
- [RFC 7517 — JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
- [Better Auth — JWT Plugin](https://better-auth.com/docs/plugins/jwt)
- [jose — JavaScript JOSE Library](https://github.com/panva/jose)
