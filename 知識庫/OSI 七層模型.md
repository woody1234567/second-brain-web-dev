---
title: "OSI 七層模型（OSI Model）"
created: "2026-11-26"
updated: "2026-11-26"
type: knowledge
domain: "全端/通用"
source: "原始資料/OSI 七層模型（OSI Model）.md"
status: processed
verification: verified
confidence: high
tags:
  - networking
  - osi-model
  - protocol
  - security
  - troubleshooting
aliases:
  - OSI Model
  - Open Systems Interconnection Model
  - 開放系統互連模型
---

> [!abstract] 核心摘要
> OSI（Open Systems Interconnection）七層模型是由 ISO 提出的網路通訊分層參考模型，將網路通訊拆解為實體層（L1）至應用層（L7），協助降低系統耦合、定義架構邊界與排查故障。現代網際網路實務採用更精簡的 **TCP/IP 四層模型**（將 L5–L7 整併為應用層、L1–L2 整併為網路存取層），許多現代技術（如 [[TLS]]、QUIC、Cloudflare Tunnel）亦常橫跨多個 OSI 層級。

## 關鍵重點
- **參考模型而非單一協定**：OSI 用於概念分析與架構溝通；實際傳輸由 TCP、UDP、IP、HTTP 等具體協定執行。
- **封裝與解封裝（Encapsulation / Decapsulation）**：發送端由 L7 → L1 逐層加上標頭（Header）與尾部（Trailer，如 Ethernet FCS）；接收端由 L1 → L7 逐層解析。各層對應 PDU 分別為 Data（L7–L5）、Segment/Datagram（L4）、Packet（L3）、Frame（L2）、Bit（L1）。
- **IP 與 MAC 的接力**：跨網路路由時（無 [[NAT]] 情境），來源與目的 **IP 位址**維持不變（僅 TTL/Hop Limit 遞減），而 **MAC 位址**會在每一段 Ethernet/Wi-Fi 鏈路重新封裝並替換為下一跳設備位址。
- **架構與資安分層**：L4 與 L7 [[Load Balancer]] 分別依「IP/Port」與「HTTP Host/Path/Header」分配流量；DDoS 與防護亦依層級區分（L3 ICMP Flood、L4 SYN/UDP Flood、L7 HTTP Flood 與 WAF）。
- **由下而上的故障排查（Bottom-Up Troubleshooting）**：從實體連線（`ethtool` / `ip link`）→ IP 路由（`ping` / `traceroute` / `ip route`）→ 傳輸埠（`nc` / `ss`）→ 加密憑證（`openssl s_client`）→ 應用服務（`dig` / `curl -v`）逐層定位根本原因。

## 詳細內容

### 1. 七層總覽與 TCP/IP 模型對照

```mermaid
flowchart LR
    subgraph OSI["OSI 七層模型"]
        direction TB
        L7["L7 應用層 Application"]
        L6["L6 表示層 Presentation"]
        L5["L5 會議層 Session"]
        L4["L4 傳輸層 Transport"]
        L3["L3 網路層 Network"]
        L2["L2 資料鏈結層 Data Link"]
        L1["L1 實體層 Physical"]
    end

    subgraph TCPIP["TCP/IP 四層模型"]
        direction TB
        T4["Application Layer"]
        T3["Transport Layer"]
        T2["Internet Layer"]
        T1["Link Layer"]
    end

    L7 --> T4
    L6 --> T4
    L5 --> T4
    L4 --> T3
    L3 --> T2
    L2 --> T1
    L1 --> T1
```

| 層級 | 名稱 | 核心問題 | PDU | 代表協定與設備 |
|---|---|---|---|---|
| **L7** | 應用層（Application） | 使用什麼網路服務？ | Data | HTTP/HTTPS、DNS、[[SSH]]、[[知識庫/後端/SFTP\|SFTP]]、SMTP、WAF |
| **L6** | 表示層（Presentation） | 如何正確理解與保護資料？ | Data | 字元編碼（UTF-8）、序列化（JSON/Protobuf）、壓縮（Gzip）、[[TLS]] 加密功能 |
| **L5** | 會議層（Session） | 如何建立與維持通訊會話？ | Data | RPC 會話控制（註：Application Session / JWT 不等同於 L5） |
| **L4** | 傳輸層（Transport） | 如何交付給正確應用程式？ | Segment / Datagram | [[TCP 與 UDP]]、Port、L4 [[Load Balancer]] |
| **L3** | 網路層（Network） | 如何跨網路找到目的地？ | Packet | IPv4/IPv6、ICMP、[[NAT]]、Router |
| **L2** | 資料鏈結層（Data Link） | 如何交付給鏈路下一站？ | Frame | Ethernet、MAC Address、VLAN、Switch |
| **L1** | 實體層（Physical） | 如何以實體訊號傳送？ | Bit | 網路線、光纖、Wi-Fi 無線電波 |

> [!info] 查證狀態：verified
> 已核對 ISO/IEC 7498-1（OSI 參考模型）與網際網路協定堆疊（TCP/IP、HTTP/2 over TLS、HTTP/3 over QUIC/UDP 443）及 Linux `iproute2`/`ss`/`openssl` 標準工具用途。

### 2. HTTPS 連線與協定堆疊實例
以無快取且採用 TCP 的 `https://example.com` 為例：
1. **DNS 解析**（L7 應用協定，底層常走 UDP/TCP Port 53）取得伺服器 IP。
2. **TCP 三向交握**（L4：`SYN` → `SYN+ACK` → `ACK`）建立可靠連線。
3. **[[TLS]] 交握**（驗證憑證、協商工作階段金鑰）。
4. **HTTP Request / Response** 經加密通道傳輸。

*註：HTTP/3 則改採 **QUIC over UDP（Port 443）**，將 TLS 1.3 整合進 QUIC 傳輸層，無需 TCP 三向交握。*

### 3. 常見網路技術與系統架構定位
- **L4 vs L7 負載平衡（[[Load Balancer]]）**：L4 僅檢視 IP 與 Port，處理開銷低；L7 可依 URL Path、Host、Header 路由，但 HTTPS 內容路由通常須執行 TLS 終止（解密）。
- **跨層特性**：現代服務（如 Cloudflare Tunnel、WireGuard、Container Bridge）常同時跨越 L2–L7，分類應以核心職責為準。
- **表象 vs 根因**：應用層出現 `HTTP 502 Bad Gateway` 時，根本原因可能是底層 TCP 連線失敗（L4）、DNS 解析異常（L7）或 TLS 憑證過期。

## 範例與實作細節

### 依 OSI 層級由下而上排查指令速查
```bash
# L1-L2：檢查網路介面、鏈路狀態與鄰居 MAC（ARP/NDP）
ip link
ip neigh

# L3：檢查 IP 位址、路由表、ICMP 連通性與路徑
ip addr
ip route
ping example.com
traceroute example.com

# L4：檢查本機監聽 Port 與遠端 TCP Port 連通性
ss -tuln
nc -vz example.com 443

# L6：檢查 TLS 憑證與交握細節
openssl s_client -connect example.com:443 -servername example.com

# L7：檢查 DNS 解析與 HTTP 詳細標頭/狀態
dig example.com
curl -v https://example.com

# 跨層封包擷取分析
tcpdump -i any
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - OSI 七層順序、PDU 名稱（Data / Segment / Datagram / Packet / Frame / Bit）與 TCP/IP 四層對應關係正確。
>   - HTTP/3 採用 QUIC over UDP（預設 Port 443）並整合 TLS 1.3；TCP 最小標頭為 20 Bytes、UDP 為 8 Bytes。
>   - Linux 診斷指令（`ip link`、`ip neigh`、`ip route`、`ss -tuln`、`nc -vz`、`openssl s_client`、`dig`、`tcpdump`）語法與對應層級正確。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：修正原稿章節編號由 `# 16` 跳至 `# 18` 的結構問題，並將原稿內過多未建檔的雙向連結收斂為高價值核心概念連結。

## 關聯筆記
- [[TCP 與 UDP]]
- [[TLS]]
- [[Load Balancer]]
- [[NAT]]
- [[SSH]]
- [[知識庫/後端/SFTP|SFTP]]

## 參考來源
- [ISO/IEC 7498-1 - Open Systems Interconnection Basic Reference Model](https://www.iso.org/standard/20269.html)
- [RFC 9114 - HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [RFC 8446 - TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
