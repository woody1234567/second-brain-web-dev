---
title: DPoP
created: 2026-12-28
updated: 2026-12-28
type: concept
domain: 後端
aliases:
  - Demonstrating Proof of Possession
  - Sender-Constrained Token
tags:
  - concept
  - oauth
  - security
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> DPoP（Demonstrating Proof-of-Possession，RFC 9449）是一種應用層的 Sender-Constrained Token 機制，透過將 Access Token 與 Refresh Token 綁定至 Client 持有的非對稱金鑰對，防止憑證遭竊取後的重放攻擊。

## 核心機制與特徵
- **金鑰持有證明**：Client 在本地產生非對稱金鑰對，並在每次呼叫 Token Endpoint 或 Resource Server 時，於 HTTP `DPoP` 標頭附上簽署過的 JWT（DPoP Proof），證明自己持有對應私鑰。
- **Token 綁定**：Authorization Server 將該公鑰的指紋（`jkt`）寫入簽發的 [[Access Token]]（`cnf` claim）或與 [[Refresh Token]] 關聯。
- **防重放（Replay Protection）**：即使攻擊者攔截或竊取了 Token，若沒有 Client 本地的私鑰，也無法產生有效的 DPoP Proof 來使用該 Token。
- **RFC 9700 合規選項**：在 RFC 9700 中，Public Client 的 [[Refresh Token]] 必須採用 Refresh Token Rotation 或 Sender-Constrained Token（DPoP 或 mTLS）。

## 常見對比與誤區
- **與相近概念差異**：
  - **DPoP vs. Bearer Token**：傳統 Bearer Token「誰拿到誰就能用」；DPoP Token 要求「必須同時持有綁定的私鑰」。
  - **DPoP vs. mTLS（RFC 8705）**：mTLS 在傳輸層透過用戶端憑證綁定，適合 Server-to-Server；DPoP 在應用層透過 HTTP Header 與 WebCrypto 等機制運作，適合瀏覽器 SPA 與行動裝置。
- **常見誤區**：
  - **誤以為 PKCE 可以取代 DPoP**：[[PKCE]] 僅保護「授權碼換取 Token」的瞬間；DPoP 則持續保護 Token 核發後的每一次使用。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[OAuth]]
- **下層／相關技術（包含／延伸）**：[[Access Token]]、[[Refresh Token]]、[[PKCE]]

## 參考來源
- [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
