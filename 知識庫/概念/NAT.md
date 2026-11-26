---
title: "NAT"
created: "2026-11-26"
updated: "2026-11-26"
type: concept
domain: "全端/通用"
aliases:
  - Network Address Translation
  - 網路位址轉換
tags:
  - concept
  - networking
  - protocol
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> NAT（Network Address Translation，網路位址轉換）是一種在路由器或防火牆上改寫封包來源或目的 IP 位址（以及常見的 Port 號）的技術，常用於讓私有網路中的多台設備共用公開 IP 存取網際網路。

## 核心機制與特徵
- **位址與埠號轉換**：當內網主機（如 `192.168.1.10`）向外連線時，NAT 設備會將來源 IP 替換為公開 IP 並維護轉換對應表（若同時轉換 Port 則稱為 NAPT/PAT，涉及 [[知識庫/OSI 七層模型|OSI]] L3 與 L4）。
- **節約 IPv4 位址**：緩解公開 IPv4 位址不足的問題，同時提供一定程度的內網拓撲隱藏效果。
- **Inbound 連線限制**：外部主機預設無法主動連線至 NAT 後方的私有 IP，須透過 Port Forwarding 或反向隧道（如 Cloudflare Tunnel）建立通道。

## 常見對比與誤區
- **與相近概念差異**：在無 NAT 的純路由環境中，封包的來源與目的 IP 沿途維持不變（僅 MAC 逐跳改變）；在有 NAT 的環境中，IP Header 會在 NAT 邊界被改寫。
- **常見誤區**：誤以為 NAT 等同於防火牆安全防護——NAT 本身只是位址轉換機制，雖間接阻隔未對應的連入封包，但仍需搭配明確的防火牆規則（ACL / Stateful Firewall）控管存取。此外，[[FTPS]] 等雙連線協定在穿越 NAT 時常比單一連線的 [[知識庫/後端/SFTP|SFTP]] 更難設定。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[知識庫/OSI 七層模型|OSI 七層模型]]（L3 網路層 / L4 傳輸層）
- **下層／相關技術（包含／延伸）**：[[TCP 與 UDP]]、[[FTPS]]、[[知識庫/後端/SFTP|SFTP]]

## 參考來源
- [RFC 3022 - Traditional IP Network Address Translator (Traditional NAT)](https://www.rfc-editor.org/rfc/rfc3022)
