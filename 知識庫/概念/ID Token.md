---
title: ID Token
created: 2026-12-28
updated: 2026-12-28
type: concept
domain: 後端
aliases:
  - 身分權杖
tags:
  - concept
  - oidc
  - authentication
  - security
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> ID Token 是 OpenID Connect（OIDC）定義的 JWT 格式憑證，由 OpenID Provider 簽發給 Client（Relying Party），用來證明使用者已完成身分驗證並提供核心身分聲明。

## 核心機制與特徵
- **固定格式**：必須是 [[JWT]]（通常以 JWS 簽署，亦可選擇性加密）。
- **必要 Claims**：包含 `iss`（簽發者）、`sub`（使用者唯一識別碼）、`aud`（目標 Client ID）、`exp`（過期時間）與 `iat`（簽發時間）；搭配 Authorization Code Flow 時應驗證 `nonce` 以防重放攻擊。
- **身分識別依據**：應以 `iss + sub` 組合識別外部使用者，而非使用可能變更的 `email`。
- **完整驗證要求**：Client 必須透過 [[JWKS]] 驗證簽章與允許的演算法，並比對 `iss`、`aud`、`exp`、`nonce`（及多 `aud` 時的 `azp`）。

## 常見對比與誤區
- **與相近概念差異**：
  - **ID Token vs. Access Token**：ID Token 的受眾（`aud`）是 Client 應用程式本身，用來建立本地 [[Session 與 Cookie|Session]]；[[Access Token]] 的受眾是 Resource Server，用來存取受保護 API。
- **常見誤區**：
  - **拿 ID Token 當 Bearer Token 呼叫後端 API**：違反 OIDC 規範與權限隔離原則，容易導致 confused deputy 風險；後端 API 應驗證 `typ: "at+jwt"` 或專屬 `aud` 的 Access Token。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[OpenID Connect（OIDC）|OIDC]]
- **下層／相關技術（包含／延伸）**：[[JWT]]、[[JWKS]]、[[SSO]]

## 參考來源
- [OpenID Connect Core 1.0 — Section 2: ID Token](https://openid.net/specs/openid-connect-core-1_0.html#IDToken)
