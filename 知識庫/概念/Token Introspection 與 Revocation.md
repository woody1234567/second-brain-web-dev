---
title: Token Introspection 與 Revocation
created: 2026-12-28
updated: 2026-12-28
type: concept
domain: 後端
aliases:
  - Token Introspection
  - Token Revocation
  - 權杖內省
  - 權杖撤銷
tags:
  - concept
  - oauth
  - security
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Token Introspection（RFC 7662）讓 Resource Server 向授權伺服器查詢 Token 的即時有效狀態與中繼資料；Token Revocation（RFC 7009）則讓 Client 主動通知授權伺服器撤銷特定 Access Token 或 Refresh Token。

## 核心機制與特徵
- **Token Introspection（RFC 7662）**：
  - 透過 `POST /introspect` 傳送 Token，授權伺服器回傳 `{ "active": true/false, "scope": "...", "sub": "...", "exp": ... }`。
  - 適用於 Opaque Token 或需要即時檢查撤銷狀態的高敏感操作，但會增加網路延遲與 Authorization Server 負載。
- **Token Revocation（RFC 7009）**：
  - 透過 `POST /revoke` 傳送 `token` 與選填 `token_type_hint`，用於使用者登出、修改密碼、取消授權或偵測到 Token 重複使用（Reuse Detection）時。
  - Confidential Client 呼叫這兩個端點時須完成 Client Authentication。

## 常見對比與誤區
- **與相近概念差異**：
  - **JWKS 本地驗證 vs. Token Introspection**：透過 [[JWKS]] 驗證 [[JWT]] 延遲低且支援離線快取，但無法即時感知撤銷；Introspection 具備即時性，但依賴遠端查詢。
- **常見誤區**：
  - **誤以為撤銷 Refresh Token 會自動讓已簽發的 JWT Access Token 立即失效**：若 Resource Server 僅做無狀態 JWT 本地驗證，Access Token 在過期前仍可能有效，因此通常需搭配短效 Access Token（如 5～15 分鐘）。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[OAuth]]、[[Refresh Token]]
- **下層／相關技術（包含／延伸）**：[[JWKS]]、[[Access Token]]

## 參考來源
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662)
- [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
