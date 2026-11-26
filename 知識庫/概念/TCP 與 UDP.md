---
title: "TCP 與 UDP"
created: "2026-11-26"
updated: "2026-11-26"
type: concept
domain: "全端/通用"
aliases:
  - TCP
  - UDP
  - Transmission Control Protocol
  - User Datagram Protocol
tags:
  - concept
  - networking
  - protocol
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> TCP（傳輸控制協定）與 UDP（使用者資料報協定）是 [[知識庫/OSI 七層模型|OSI]] 傳輸層（L4）的兩大核心協定：TCP 透過連線建立、確認與重傳提供可靠有序的位元組串流，UDP 則以無連線、低開銷的方式傳送獨立資料報。

## 核心機制與特徵
- **TCP（Transmission Control Protocol）**：
  - **連線導向**：須經三向交握（`SYN` → `SYN+ACK` → `ACK`）建立連線。
  - **可靠性與控制**：具備 ACK 確認、遺失重傳、順序重組、流量控制與壅塞控制；最小標頭為 20 Bytes。
  - **典型應用**：HTTP/1.1、HTTP/2、[[SSH]]、[[知識庫/後端/SFTP|SFTP]]、資料庫連線。
- **UDP（User Datagram Protocol）**：
  - **無連線資料報**：直接發送 Datagram，協定本身不保證送達、不保證順序且無重傳；最小標頭為 8 Bytes。
  - **典型應用**：DNS 查詢、即時語音／視訊、線上遊戲、WireGuard、QUIC（HTTP/3 底層）。

## 常見對比與誤區
- **與相近概念差異**：TCP 適合不能容忍資料缺漏的傳輸；UDP 適合對延遲敏感或需由應用層自行定義傳輸語意（如 QUIC）的場景。
- **常見誤區**：誤以為「UDP 一定比 TCP 快」或「UDP 無法做可靠傳輸」——實際上如 HTTP/3（QUIC over UDP）便是在 UDP 之上自行實作可靠傳輸、串流多工與 [[TLS]] 1.3 加密，以避開 TCP 的隊頭阻塞（Head-of-Line Blocking）。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[知識庫/OSI 七層模型|OSI 七層模型]]（L4 傳輸層）
- **下層／相關技術（包含／延伸）**：[[TLS]]、[[Load Balancer]]、[[NAT]]

## 參考來源
- [RFC 9293 - Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 - User Datagram Protocol (UDP)](https://www.rfc-editor.org/rfc/rfc768)
