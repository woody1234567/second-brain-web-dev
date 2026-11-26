---
title: "TLS"
created: "2026-11-26"
updated: "2026-11-26"
type: concept
domain: "後端"
aliases:
  - Transport Layer Security
  - SSL/TLS
  - 傳輸層安全性協定
tags:
  - concept
  - security
  - networking
  - protocol
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> TLS（Transport Layer Security，傳輸層安全性協定）是一種為網路通訊提供資料加密、完整性保護與伺服器／客戶端身分驗證的密碼學協定，也是 HTTPS 與 [[FTPS]] 的安全基礎。

## 核心機制與特徵
- **TLS 交握（Handshake）**：透過 `ClientHello` / `ServerHello` 協商加密套件，利用 X.509 數位憑證（CA 憑證鏈）驗證伺服器身分，並透過金鑰交換產生對稱式工作階段金鑰（TLS 1.3 大幅簡化交握往返次數至 1-RTT）。
- **三大安全保證**：機密性（對稱加密）、完整性（AEAD / MAC 防竄改）與身分驗證（憑證簽章）。
- **協定堆疊定位**：在 TCP/IP 中通常位於應用協定（如 HTTP）與傳輸層（TCP）之間；在 HTTP/3 中則直接內嵌於基於 UDP 的 QUIC 協定內。

## 常見對比與誤區
- **與相近概念差異**：TLS 透過 CA 憑證鏈驗證身分，不同於 [[SSH]] 常見的主機金鑰指紋（`known_hosts`）與公鑰驗證；在 [[知識庫/OSI 七層模型|OSI 七層模型]] 中，TLS 的加密與會話功能常跨越多層（L5–L6 相關功能），不嚴格隸屬單一層級。
- **常見誤區**：仍習慣以「SSL」稱呼現代加密機制——SSL（2.0/3.0）早已因嚴重漏洞被全面棄用，現行標準為 TLS 1.2 與 TLS 1.3。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：網路安全協定
- **下層／相關技術（包含／延伸）**：[[知識庫/OSI 七層模型|OSI 七層模型]]、[[TCP 與 UDP]]、[[FTPS]]、[[Load Balancer]]

## 參考來源
- [RFC 8446 - The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
