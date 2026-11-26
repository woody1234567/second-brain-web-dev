---
title: "Load Balancer"
created: "2026-11-26"
updated: "2026-11-26"
type: concept
domain: "後端"
aliases:
  - 負載平衡器
  - 負載平衡
  - L4 Load Balancer
  - L7 Load Balancer
tags:
  - concept
  - architecture
  - networking
  - backend
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Load Balancer（負載平衡器）是位於客戶端與後端伺服器叢集之間的流量調度元件，負責將進入的網路連線或請求依策略分配至多個健康節點，以提升系統吞吐量與高可用性。

## 核心機制與特徵
- **L4 Load Balancer（傳輸層）**：僅依據 IP 位址、Port 與傳輸層連線狀態轉發封包，無需解析應用層內容，延遲與運算開銷較低，適合 TCP/UDP 通用服務。
- **L7 Load Balancer（應用層）**：能解析 HTTP Host、URL Path（如 `/api/users` vs `/api/orders`）、Header 與 Cookie 進行精細路由、限流或 WAF 整合，處理開銷相對較高。
- **健康檢查（Health Check）**：定期探測後端節點狀態，自動將異常節點移出流量池，避免請求打到故障主機。

## 常見對比與誤區
- **與相近概念差異**：L7 Load Balancer 常結合 Reverse Proxy 與 [[TLS]] 終止（TLS Termination）功能——即在負載平衡器解密 HTTPS 流量後，再依內容決定轉發目標。
- **常見誤區**：誤以為導入 Load Balancer 就能自動實現高可用——若 Load Balancer 本身只有單一節點而未做備援（如 VIP / Multi-AZ），它反而會成為整個系統的單點故障（SPOF）。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：高可用架構、[[知識庫/OSI 七層模型|OSI 七層模型]]
- **下層／相關技術（包含／延伸）**：[[TCP 與 UDP]]、[[TLS]]

## 參考來源
- [NGINX - What Is Load Balancing?](https://www.nginx.com/resources/glossary/load-balancing/)
