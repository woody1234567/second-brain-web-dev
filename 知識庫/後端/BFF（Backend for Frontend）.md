---
title: BFF（Backend for Frontend）
created: 2026-12-28
updated: 2026-12-28
type: knowledge
domain: 後端
source: 原始資料/BFF（Backend for Frontend）.md
status: processed
verification: verified
confidence: high
tags:
  - architecture
  - backend
  - oauth
  - security
  - nuxt
aliases:
  - Backend for Frontend
  - 前端專屬後端
---

> [!abstract] 核心摘要
> BFF（Backend for Frontend，前端專屬後端）是在特定前端應用與核心後端微服務之間建立專屬後端層的架構模式。在現代 [[OAuth]] / [[OpenID Connect（OIDC）|OIDC]] 系統中，BFF（RFC 10017 推薦模式）作為 Confidential Client 將 OAuth Token 保留於伺服器端，瀏覽器僅透過安全的 `HttpOnly` [[Session 與 Cookie|Session Cookie]] 與 BFF 互動，大幅降低 Token 遭 [[XSS 與 CSRF|XSS]] 竊取的風險。

## 關鍵重點
- **架構定位**：每個前端（Web、Mobile）可擁有各自專屬的 BFF，負責 API Aggregation、資料格式轉換、認證授權、Session 管理與 API Proxy。
- **隔離瀏覽器與 OAuth Token**：依 **RFC 10017（BCP 212）**，瀏覽器環境面臨惡意 JavaScript（XSS）威脅；導入 BFF 後，[[Access Token]]、[[Refresh Token]]、`client_secret` 與 [[PKCE]] `code_verifier` 皆不暴露於瀏覽器 JavaScript。
- **與 API Gateway 互補**：API Gateway 負責集中式流量管理、路由與限流；BFF 貼近特定前端需求並管理使用者 Session 與 Token，兩者常搭配使用。
- **全端框架整合（Nuxt Nitro）**：Nuxt 的 [[Nitro]] Server 可直接扮演 Web BFF，無須額外維護獨立的 BFF 服務。
- **安全邊界**：BFF 雖能防止 OAuth Token 外洩，但**無法完全消除 XSS**（惡意腳本仍可利用瀏覽器自動附帶的 Session Cookie 呼叫 BFF），因此仍須實作 CSP、輸入驗證與 CSRF 防護。

## 詳細內容

### 1. BFF 與 OAuth / OIDC 整合架構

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
    DB[(Session Store / Redis)]

    F <-->|HttpOnly Session Cookie| BFF
    BFF <-->|OAuth / OIDC + PKCE| A
    BFF -->|Bearer Access Token| R
    BFF <--> DB

    style BFF fill:#0d9488,color:#fff
```

1. **登入階段**：Browser 呼叫 `/api/auth/login` → BFF 產生 `state`、`nonce` 與 PKCE 參數並導向 Auth Server → Callback 回傳授權碼後，BFF 驗證 `state` 並於伺服器端以 `code_verifier` 與 Client 憑證換取 Token → 驗證 [[ID Token]] 後建立伺服器端 Session，僅回傳 `HttpOnly` Session Cookie 給瀏覽器。
2. **API 存取與更新階段**：Browser 攜帶 Session Cookie 呼叫 BFF API → BFF 從 Session Store 取出對應 [[Access Token]] 代理呼叫 Resource Server；若 Access Token 過期，由 BFF 在後端使用 [[Refresh Token]] 換發新憑證。

### 2. BFF vs. API Gateway

| 比較項目               | BFF                                | API Gateway            |
| ------------------ | ---------------------------------- | ---------------------- |
| 服務對象               | 特定前端應用（如 Web BFF、Mobile BFF）       | 多個應用及跨服務流量             |
| API Aggregation    | 核心職責之一                             | 視需求而定                  |
| Session 與 Token 管理 | 經常負責（作為 OAuth Confidential Client） | 通常不負責 Session，多負責驗證或轉送 |
| 部署特性               | 與特定前端應用緊密耦合                        | 集中式基礎設施                |

### 3. 企業多應用 + 中央 Auth Server + SSO

- 企業內部多系統（如 ERP、CRM、Admin Portal）應**各自擁有獨立 BFF 與 Session Store**，並註冊為獨立的 OAuth Client。
- 各系統透過中央 Auth Server 的 SSO Session 實現 [[SSO]]，但彼此**不共用 Access Token 與 Session Cookie**。

### 4. 安全設計檢核要點
- **Session Cookie**：使用 `__Host-` 前綴搭配 `HttpOnly; Secure; SameSite=Lax; Path=/`（`__Host-` 強制要求 `Secure`、`Path=/` 且不可設 `Domain`）。
- **其他防護**：CSRF Protection、驗證 OAuth `state` / OIDC `nonce`、PKCE `S256`、Session Fixation 防護、限制 API Proxy 目標白名單（防範 SSRF）、避免記錄敏感 Token 至 Log。

## 範例與實作細節

### Nuxt Nitro 作為 Web BFF 的 API Proxy 示意
```typescript
// server/api/orders.get.ts
export default defineEventHandler(async (event) => {
  const session = await requireSession(event);
  const accessToken = await getValidAccessToken(session);

  return await $fetch("https://api.example.com/orders", {
    headers: {
      Authorization: `Bearer ${accessToken}`,
    },
  });
});
```

```typescript
// Vue Frontend：完全不接觸 Access Token
const { data } = await useFetch("/api/orders");
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - **RFC 10017（OAuth 2.0 for Browser-Based Applications，BCP 212）**：正式將 Backend-for-Frontend (BFF) 列為應對瀏覽器 XSS 威脅模型的推薦架構模式。
>   - **`__Host-` Cookie 前綴規範**：強制 `Secure`、`Path=/` 且不得包含 `Domain` 屬性。
>   - **Nuxt Nitro Server**：原生支援 `server/api/` 路由與 `defineEventHandler`，適合直接承擔 Web BFF。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：無。

## 關聯筆記
- [[OAuth]]
- [[OpenID Connect（OIDC）]]
- [[PKCE]]
- [[Refresh Token]]
- [[JWKS]]
- [[Access Token]]
- [[ID Token]]
- [[Session 與 Cookie]]
- [[XSS 與 CSRF]]
- [[SSO]]
- [[Nitro]]

## 參考來源
- [IETF RFC 10017 — OAuth 2.0 for Browser-Based Applications](https://datatracker.ietf.org/doc/html/rfc10017)
- [OAuth 2.1 — IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [Nuxt Documentation](https://nuxt.com/docs)
- [Better Auth Documentation](https://www.better-auth.com/docs)
