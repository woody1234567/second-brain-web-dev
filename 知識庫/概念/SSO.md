---
title: SSO
created: 2026-12-28
updated: 2026-12-28
type: concept
domain: 後端
aliases:
  - Single Sign-On
  - 單一登入
tags:
  - concept
  - authentication
  - architecture
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> SSO（Single Sign-On，單一登入）是一種身分驗證架構，讓使用者在中央身分提供者（IdP）登入一次後，即可免重複輸入帳密存取多個彼此獨立的信任應用程式。

## 核心機制與特徵
- **中央 SSO Session 與本地 Session 分離**：IdP 維護中央登入狀態（SSO Session），各應用程式（Relying Party）仍維護各自獨立的本地 [[Session 與 Cookie|Application Session]] 與專用 Token。
- **靜默重新授權流程**：當使用者開啟第二個應用時，應用導向 IdP；IdP 確認中央 SSO Session 仍有效且政策允許後，直接核發新的 Authorization Code 供該應用換取自己的 [[ID Token]] 與 [[Access Token]]。
- **常見協定**：現代 Web 與行動應用多基於 [[OpenID Connect（OIDC）|OIDC]]（建構於 [[OAuth]] 之上）或企業環境的 SAML 2.0 實作。

## 常見對比與誤區
- **與相近概念差異**：
  - **SSO vs. Single Logout（SLO）**：登入串聯不代表登出自動同步；跨應用同步登出需額外實作 RP-Initiated Logout、Front-Channel Logout 或 Back-Channel Logout。
- **常見誤區**：
  - **誤以為 SSO 是所有系統共用同一個 Cookie 或 Access Token**：正確設計下，每個應用各自註冊為獨立 Client，擁有獨立的 Session 與 Token，彼此隔離以降低橫向移動風險。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[OpenID Connect（OIDC）|OIDC]]
- **下層／相關技術（包含／延伸）**：[[BFF（Backend for Frontend）|BFF]]、[[Session 與 Cookie]]、[[ID Token]]

## 參考來源
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
