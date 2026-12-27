---
title: OSI 七層模型
aliases:
  - OSI Model
  - Open Systems Interconnection Model
  - 開放系統互連模型
tags:
  - 網路通訊
  - 網路架構
  - 資訊安全
  - OSI
  - Computer-Networking
---

## 1. 什麼是 OSI 七層模型？

OSI（Open Systems Interconnection Model，開放系統互連模型）是由國際標準化組織（ISO）提出的網路通訊參考模型。

它將設備之間的網路通訊過程拆解成七個不同的層級，每個層級負責不同的工作。

可以將 OSI 模型理解成一套「網路通訊的分工制度」。

### 設計目的

- 降低網路通訊系統的複雜度
- 建立標準化的通訊架構
- 讓不同廠商的設備能夠互相通訊
- 降低不同層級之間的耦合程度
- 方便網路技術的開發與維護
- 協助網路問題的定位與排查

> [!IMPORTANT]
> OSI 是一套參考模型，而不是單一網路通訊協定。
> 現代網際網路實際使用的協定架構更接近 TCP/IP 模型。

---

## 2. OSI 七層模型整體架構

```mermaid
flowchart TD
    L7["L7 應用層 Application Layer<br/>HTTP、DNS、SSH、SMTP"]
    L6["L6 表示層 Presentation Layer<br/>加密、編碼、壓縮"]
    L5["L5 會議層 Session Layer<br/>會話建立、維護、結束"]
    L4["L4 傳輸層 Transport Layer<br/>TCP、UDP、Port"]
    L3["L3 網路層 Network Layer<br/>IP、ICMP、Router"]
    L2["L2 資料鏈結層 Data Link Layer<br/>MAC、Ethernet、Switch"]
    L1["L1 實體層 Physical Layer<br/>光纖、網路線、無線電波"]

    L7 <--> L6
    L6 <--> L5
    L5 <--> L4
    L4 <--> L3
    L3 <--> L2
    L2 <--> L1

    classDef upper fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef transport fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef network fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef lower fill:#fce7f3,stroke:#db2777,color:#831843

    class L7,L6,L5 upper
    class L4 transport
    class L3 network
    class L2,L1 lower
```

### 七層模型總覽

| 層級 | 中文名稱 | 英文名稱 | 核心功能 | 代表技術 |
|---|---|---|---|---|
| L7 | 應用層 | Application | 提供網路應用服務 | HTTP、DNS、SSH |
| L6 | 表示層 | Presentation | 資料格式與加密 | UTF-8、TLS 相關功能 |
| L5 | 會議層 | Session | 管理通訊會話 | RPC 會話管理 |
| L4 | 傳輸層 | Transport | 端對端資料傳輸 | TCP、UDP |
| L3 | 網路層 | Network | IP 定址與路由 | IP、ICMP |
| L2 | 資料鏈結層 | Data Link | 鏈路上的資料傳遞 | Ethernet、MAC、VLAN |
| L1 | 實體層 | Physical | 實體訊號傳輸 | 光纖、網路線 |

### 上下層的關係

- 上層較接近使用者與應用程式。
- 下層較接近網路設備與實體硬體。
- 上層使用下層提供的服務。
- 發送資料時，由 L7 往 L1 處理。
- 接收資料時，由 L1 往 L7 處理。

---

## 3. 生活化理解：寄送包裹

假設今天要寄送一份文件給遠方的朋友，可以將 OSI 七層模型比喻為物流運送流程。

| OSI 層級 | 寄送包裹的比喻 |
|---|---|
| L7 應用層 | 決定要寄送什麼文件 |
| L6 表示層 | 翻譯、加密或整理文件 |
| L5 會議層 | 建立與維持雙方的聯絡關係 |
| L4 傳輸層 | 分批寄送並視需求確認文件完整送達 |
| L3 網路層 | 填寫目的地地址、規劃運送路線 |
| L2 資料鏈結層 | 不同物流站之間的包裹交接 |
| L1 實體層 | 使用卡車、道路等實體媒介運送 |

```mermaid
flowchart TD
    A["準備要寄送的文件<br/>L7 應用層"]
    B["整理與加密文件<br/>L6 表示層"]
    C["建立聯絡關係<br/>L5 會議層"]
    D["安排文件交付方式<br/>L4 傳輸層"]
    E["確認目的地與路線<br/>L3 網路層"]
    F["物流站之間交接<br/>L2 資料鏈結層"]
    G["實體交通工具運送<br/>L1 實體層"]
    H["收件者"]

    A --> B --> C --> D --> E --> F --> G --> H
```

這種將複雜工作拆解給不同層級負責的方式，就是分層架構（Layered Architecture）。

---

# 4. 各層級詳細介紹

## 4.1 L7 應用層（Application Layer）

> 核心問題：我想使用什麼網路服務？

應用層是最接近使用者應用程式的一層，負責提供應用程式所需的網路通訊協定與服務。

### 主要功能

- 網頁存取
- API 資料交換
- 網域名稱解析
- 電子郵件傳輸
- 遠端設備管理
- 檔案傳輸

### 常見協定

| 協定 | 用途 |
|---|---|
| [[HTTP]] | 網頁及 API 資料交換 |
| [[HTTPS]] | 加密的 HTTP 通訊 |
| [[DNS]] | 網域名稱解析 |
| [[SSH]] | 安全遠端連線 |
| [[SFTP]] | 安全檔案傳輸 |
| FTP | 檔案傳輸 |
| SMTP | 寄送電子郵件 |
| IMAP | 存取與同步電子郵件 |
| WebSocket | 持續雙向通訊 |
| MQTT | 物聯網訊息傳輸 |

### 運作示意

```mermaid
sequenceDiagram
    participant C as 瀏覽器 Client
    participant S as 網站伺服器 Server
    participant D as 資料庫 Database

    C->>S: HTTP GET Request
    S->>D: 查詢資料
    D-->>S: 回傳查詢結果
    S-->>C: HTTP Response
    Note over C: 顯示網頁內容
```

例如使用 Nuxt 開發網站時，前端透過 HTTP API 向後端取得資料，就涉及應用層的網路通訊。

> [!NOTE]
> 應用層不是指瀏覽器本身，而是指應用程式使用的網路通訊協定及服務。

---

## 4.2 L6 表示層（Presentation Layer）

又稱為表現層或呈現層。

> 核心問題：雙方如何正確理解資料內容？

表示層負責處理資料格式，確保傳送端與接收端能夠正確理解彼此傳送的資訊。

### 主要功能

- 資料格式轉換
- 字元編碼與解碼
- 資料加密與解密
- 資料壓縮與解壓縮
- 序列化與反序列化

### 相關技術

| 技術 | 功能 |
|---|---|
| UTF-8 | 字元編碼 |
| ASCII | 字元編碼 |
| JSON | 結構化資料表示 |
| XML | 結構化資料表示 |
| Protocol Buffers | 資料序列化 |
| Gzip | 資料壓縮 |
| TLS | 通訊加密與身分驗證 |
| JPEG、PNG | 圖片資料表示格式 |

### 資料處理流程

```mermaid
flowchart TD
    A["原始應用資料"]
    B["資料序列化"]
    C["字元編碼"]
    D["資料壓縮"]
    E["資料加密"]
    F["交由下層傳輸"]

    A --> B --> C --> D --> E --> F
```

上述流程為功能示意，實際系統不一定會執行所有步驟，處理順序也會依協定而異。

例如 HTTPS 透過 TLS 加密通訊內容，避免第三方直接讀取傳輸中的敏感資訊。

> [!NOTE]
> JSON、XML、UTF-8 等是資料表示相關技術，並不代表它們是獨立的 OSI 第六層通訊協定。
>
> TLS 在現代 TCP/IP 架構中也不嚴格屬於單一 OSI 層級，只是其加密功能經常被用來解釋表示層。

---

## 4.3 L5 會議層（Session Layer）

又稱為交談層或工作階段層。

> 核心問題：如何建立與維持雙方的通訊會話？

會議層負責管理兩個系統之間的通訊會話（Session）。

### 主要功能

- 建立通訊會話
- 維持通訊會話
- 管理通訊狀態
- 控制雙方的交談方式
- 同步通訊進度
- 結束通訊會話

### 運作示意

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: 請求建立會話
    S-->>C: 會話建立成功

    loop 會話持續期間
        C->>S: 傳送資料
        S-->>C: 回傳資料
    end

    C->>S: 請求結束會話
    S-->>C: 會話結束
```

### 相關應用

- 遠端程序呼叫（RPC）
- 遠端桌面通訊
- 長時間通訊的狀態管理
- 系統間的交談控制

> [!NOTE]
> 現代 TCP/IP 架構通常將會議層功能整合至應用層或其他協定。
>
> 網站登入使用的 Application Session、Cookie、JWT 等雖然涉及會話或登入狀態管理，但不能直接等同於 OSI 第五層。

---

## 4.4 L4 傳輸層（Transport Layer）

> 核心問題：如何將資料交付給對方設備上的正確應用程式？

傳輸層主要負責端對端（End-to-End）的資料傳輸，以及透過連接埠識別不同的網路服務。

最常見的傳輸層協定為 TCP 和 UDP。

### 主要功能

- 端對端資料傳輸
- 資料分段與重組
- 連接埠識別
- 多工與解多工
- 依協定提供可靠傳輸
- 依協定提供流量控制及壅塞控制

### TCP（Transmission Control Protocol）

TCP 是一種提供可靠、有序位元組串流的連線導向傳輸協定。

主要特色：

- 建立連線
- 確認機制（ACK）
- 遺失資料重傳
- 確保資料順序
- 流量控制
- 壅塞控制

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: TCP 三向交握

    C->>S: SYN
    S-->>C: SYN + ACK
    C->>S: ACK

    Note over C,S: TCP 連線建立

    C->>S: 傳送資料
    S-->>C: ACK 確認
    C->>S: 傳送下一段資料
    S-->>C: ACK 確認
```

常見應用：

- HTTP/1.1
- HTTP/2
- SSH
- SFTP
- 資料庫連線
- 電子郵件傳輸

### UDP（User Datagram Protocol）

UDP 是一種無連線、低額外負擔的資料報傳輸協定。

主要特色：

- 不需要預先建立連線
- 協定本身不保證資料送達
- 協定本身不保證資料順序
- 不提供遺失資料自動重傳
- 標頭較簡單

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: Datagram 1
    C-xS: Datagram 2 遺失
    C->>S: Datagram 3

    Note over S: 收到 Datagram 1 和 3
    Note over C,S: UDP 本身不會自動重傳遺失資料
```

常見應用：

- DNS 查詢
- 線上遊戲
- 即時語音通訊
- 即時影音串流
- QUIC
- WireGuard 的底層傳輸

### TCP 與 UDP 比較

| 比較項目 | TCP | UDP |
|---|---|---|
| 連線方式 | 連線導向 | 無連線 |
| 可靠性 | 提供可靠傳輸機制 | 不保證送達 |
| 資料順序 | 保證有序交付 | 不保證順序 |
| 遺失重傳 | 有 | 無 |
| 流量控制 | 有 | 無 |
| 壅塞控制 | 有 | 協定本身無 |
| 最小標頭大小 | 20 Bytes | 8 Bytes |
| 資料形式 | Byte Stream | Datagram |
| 常見用途 | 網頁、檔案、資料庫 | 即時通訊、遊戲、DNS |

> [!NOTE]
> UDP 不代表一定比 TCP 快。
> 實際效能取決於網路環境、應用需求，以及上層協定是否自行實作可靠傳輸機制。

### Port（連接埠）

同一台伺服器可能同時運行多種服務，因此需要透過 Port 區分不同的通訊端點。

```mermaid
flowchart LR
    C["Client"] --> S["Server IP<br/>203.0.113.10"]

    S --> P22["Port 22<br/>SSH"]
    S --> P80["Port 80<br/>HTTP"]
    S --> P443["Port 443<br/>HTTPS"]
    S --> P5432["Port 5432<br/>PostgreSQL"]
    S --> P6379["Port 6379<br/>Redis"]
```

### 常見服務連接埠

| 服務 | 預設 Port | 傳輸協定 |
|---|---:|---|
| SSH / SFTP | 22 | TCP |
| SMTP | 25 | TCP |
| DNS | 53 | TCP / UDP |
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP / UDP |
| MySQL | 3306 | TCP |
| PostgreSQL | 5432 | TCP |
| Redis | 6379 | TCP |
| RDP | 3389 | TCP / UDP |

HTTPS 通常使用 TCP 443；HTTP/3 則透過 QUIC 使用 UDP 443。

### IP 與 Port 的比喻

- IP Address：大樓的地址。
- Port：大樓內的房間號碼。
- IP 協助找到目的地網路端點。
- Port 協助找到該端點上的通訊服務。

相關筆記：[[TCP]]、[[UDP]]、[[Port]]

---

## 4.5 L3 網路層（Network Layer）

> 核心問題：如何讓資料跨越不同網路抵達目的地？

網路層主要負責邏輯定址（Logical Addressing）與路由（Routing）。

### 主要功能

- IP 位址識別
- 跨網路資料傳輸
- 路由選擇
- 封包轉送
- 網路可達性相關控制

### 相關技術

- IPv4
- IPv6
- ICMP
- Subnet
- Routing Table
- BGP
- OSPF
- IPsec

### 代表設備

Router（路由器）

路由器依據目的地 IP 位址與路由表，決定封包應該被轉送至哪一個下一站。

### 路由運作示意

```mermaid
flowchart LR
    C["使用者電腦"]
    R1["本地路由器"]
    R2["ISP 路由器"]
    R3["目的地網路路由器"]
    S["網站伺服器"]

    C --> R1 --> R2 --> R3 --> S
```

例如使用者從台灣存取位於美國的網站伺服器，封包可能經過多台路由器，最後抵達目的地。

這些跨網路轉送工作主要發生在第三層。

### 常見相關概念

| 技術 | 功能 |
|---|---|
| IP Address | 網路層邏輯定址 |
| Subnet | 劃分 IP 網路 |
| Default Gateway | 預設的跨網路轉送出口 |
| Routing Table | 儲存路由資訊 |
| ICMP | 網路控制與錯誤回報 |
| NAT | 網路位址轉換 |

NAT 若同時涉及 Port 轉換，也會涉及第四層。

相關筆記：[[IP Address]]、[[Router]]、[[NAT]]、[[ICMP]]

---

## 4.6 L2 資料鏈結層（Data Link Layer）

> 核心問題：如何將資料傳送至目前鏈路上的下一個設備？

資料鏈結層主要負責相鄰設備之間的資料傳遞，以及區域網路中的訊框交換。

### 主要功能

- 鏈路層定址
- 訊框封裝
- 區域網路資料傳輸
- 錯誤偵測
- 媒介存取控制
- 邏輯區域網路隔離

### 相關技術

- MAC Address
- Ethernet
- Wi-Fi MAC
- VLAN
- STP
- PPP

### 代表設備

Switch（交換器）

交換器會學習 MAC Address 與實體連接埠之間的對應關係，並建立 MAC Address Table。

### 區域網路運作示意

```mermaid
flowchart TD
    A["電腦 A<br/>MAC A"]
    B["電腦 B<br/>MAC B"]
    C["電腦 C<br/>MAC C"]
    S["Switch<br/>MAC Address Table"]

    A <-->|Port 1| S
    B <-->|Port 2| S
    C <-->|Port 3| S
```

### Switch 轉送流程

```mermaid
flowchart TD
    A["Switch 收到 Ethernet Frame"]
    B["學習來源 MAC Address"]
    C{"是否知道目的地 MAC 所在 Port"}
    D["轉送至對應 Port"]
    E["在相同 VLAN 內進行 Flooding"]

    A --> B --> C
    C -->|是| D
    C -->|否| E
```

以上以一般單播 Ethernet Frame 為例。

### L2 與 L3 的差異

| 比較項目 | L2 資料鏈結層 | L3 網路層 |
|---|---|---|
| 識別方式 | MAC Address 等鏈路位址 | IP Address |
| 傳輸範圍 | 區域鏈路 | 跨網路 |
| 代表設備 | Switch | Router |
| 資料單位 | Frame | Packet |
| 主要功能 | 鏈路上的資料交付 | 目的地定址與路由 |

> [!TIP]
> IP Address 用來判斷封包最終要去哪裡。
> MAC Address 則用於目前 Ethernet 或 Wi-Fi 鏈路上的資料交付。

相關筆記：[[MAC Address]]、[[Switch]]、[[VLAN]]

---

## 4.7 L1 實體層（Physical Layer）

> 核心問題：資料如何實際從一台設備傳送到另一台設備？

實體層是 OSI 模型的最底層，負責將位元轉換成可以透過實體媒介傳輸的訊號。

### 主要功能

- 位元傳輸
- 訊號編碼
- 訊號調變
- 訊號同步
- 實體媒介規格定義
- 傳輸速率相關規格

### 傳輸媒介

| 傳輸媒介 | 訊號形式 |
|---|---|
| 銅線 | 電訊號 |
| Ethernet 網路線 | 電訊號 |
| 光纖 | 光訊號 |
| Wi-Fi | 無線電波 |
| 4G / 5G | 無線電波 |
| 衛星通訊 | 電磁波 |

```mermaid
flowchart TD
    A["二進位資料<br/>01010110"]
    B["實體層訊號編碼或調變"]

    A --> B

    B --> C["電訊號"]
    B --> D["光訊號"]
    B --> E["無線電波"]

    C --> F["銅線與網路線"]
    D --> G["光纖"]
    E --> H["Wi-Fi 與行動網路"]

    F --> I["接收端"]
    G --> I
    H --> I
```

### 相關概念

- Bandwidth（頻寬）
- Frequency（頻率）
- Frequency Band（頻段）
- Bit Rate（位元速率）
- Signal Strength（訊號強度）
- Interference（訊號干擾）
- Modulation（調變）

實體層不需要理解正在傳輸的是圖片、網頁、影片或銀行交易資料，只需按照通訊規格傳送與接收訊號。

相關筆記：[[網路頻寬]]、[[網路頻段]]、[[Wi-Fi]]

---

# 5. 資料封裝與解封裝

## 5.1 什麼是資料封裝？

封裝（Encapsulation）是指資料從上層往下層傳送時，各層依據通訊協定加入必要控制資訊的過程。

這些控制資訊通常包含：

- Header（標頭）
- Trailer（尾部資訊）

例如：

- TCP Header：來源 Port、目的 Port、序列編號。
- IP Header：來源 IP、目的 IP、TTL 等。
- Ethernet Header：來源 MAC、目的 MAC 等。
- Ethernet Trailer：FCS 錯誤偵測資訊。

## 5.2 封裝過程

```mermaid
flowchart TD
    A["L7-L5：Data<br/>應用資料"]
    B["L4：TCP Segment<br/>TCP Header + Data"]
    C["L3：IP Packet<br/>IP Header + TCP Segment"]
    D["L2：Ethernet Frame<br/>Ethernet Header + IP Packet + FCS"]
    E["L1：Bits<br/>轉換為實體訊號"]

    A -->|"加入 TCP Header"| B
    B -->|"加入 IP Header"| C
    C -->|"加入 Ethernet Header 與 Trailer"| D
    D -->|"訊號編碼"| E
```

上述以 TCP、IP、Ethernet 為例，其他協定的封裝方式可能不同。

### 封裝結構示意

```text
L7-L5 應用資料
[ Data ]

L4 傳輸層
[ TCP Header ][ Data ]

L3 網路層
[ IP Header ][ TCP Header ][ Data ]

L2 資料鏈結層
[ Ethernet Header ][ IP Header ][ TCP Header ][ Data ][ FCS ]

L1 實體層
01010110 11001010 00110101 ...
```

這就像將原始文件依序裝入不同的信封與包裹，每一層包裝都有自己的用途。

## 5.3 資料解封裝

解封裝（Decapsulation）是封裝的反向過程。

接收端會依序解析各層的控制資訊，最終取得應用資料。

```mermaid
flowchart TD
    A["L1：接收實體訊號"]
    B["L2：解析 Ethernet Frame"]
    C["L3：解析 IP Packet"]
    D["L4：解析 TCP Segment"]
    E["L5-L7：處理應用資料"]

    A --> B
    B -->|"取得 IP Packet"| C
    C -->|"取得 TCP Segment"| D
    D -->|"取得應用資料"| E
```

## 5.4 發送端與接收端完整架構

```mermaid
flowchart LR
    subgraph Sender["發送端：封裝"]
        direction TB
        S7["L7 應用層"]
        S6["L6 表示層"]
        S5["L5 會議層"]
        S4["L4 傳輸層"]
        S3["L3 網路層"]
        S2["L2 資料鏈結層"]
        S1["L1 實體層"]

        S7 --> S6 --> S5 --> S4 --> S3 --> S2 --> S1
    end

    subgraph Receiver["接收端：解封裝"]
        direction BT
        R1["L1 實體層"]
        R2["L2 資料鏈結層"]
        R3["L3 網路層"]
        R4["L4 傳輸層"]
        R5["L5 會議層"]
        R6["L6 表示層"]
        R7["L7 應用層"]

        R1 --> R2 --> R3 --> R4 --> R5 --> R6 --> R7
    end

    S1 -->|"網路傳輸"| R1
```

## 5.5 PDU（Protocol Data Unit）

PDU 是指各層協定所處理的資料單位。

| OSI 層級 | PDU | 中文名稱 |
|---|---|---|
| L7-L5 | Data | 資料 |
| L4 TCP | Segment | 區段 |
| L4 UDP | Datagram | 資料報 |
| L3 | Packet | 封包 |
| L2 | Frame | 訊框 |
| L1 | Bit | 位元 |

```mermaid
flowchart LR
    A["Data"] --> B["Segment / Datagram"]
    B --> C["Packet"]
    C --> D["Frame"]
    D --> E["Bits"]
```

> [!IMPORTANT]
> 日常使用的 Packet（封包）有時泛指網路上傳輸的資料。
> 但在嚴格的分層教學中，通常會區分 Segment、Datagram、Packet 與 Frame。

---

# 6. 實際案例：瀏覽器開啟 HTTPS 網站

假設使用者在瀏覽器輸入：

`https://example.com`

以下以沒有快取或既有連線，且使用 TCP 的 HTTPS 網站為例。

整個過程通常涉及：

1. DNS 網域名稱解析。
2. TCP 三向交握。
3. TLS 交握。
4. HTTP Request 傳輸。
5. 伺服器處理請求。
6. HTTP Response 回傳。
7. 瀏覽器解析並顯示內容。

## 6.1 HTTPS 完整通訊流程

```mermaid
sequenceDiagram
    participant C as 瀏覽器
    participant D as DNS Resolver
    participant S as HTTPS Server

    Note over C,D: DNS 網域名稱解析

    C->>D: 查詢 example.com
    D-->>C: 回傳伺服器 IP

    Note over C,S: TCP 三向交握

    C->>S: SYN
    S-->>C: SYN + ACK
    C->>S: ACK

    Note over C,S: TLS 交握

    C->>S: ClientHello
    S-->>C: ServerHello 與憑證等資訊
    Note over C,S: 驗證身分並建立通訊金鑰
    C->>S: Finished 等交握訊息

    Note over C,S: 加密通訊開始

    C->>S: 加密的 HTTP GET Request
    S-->>C: 加密的 HTTP Response

    Note over C: 解密並顯示網頁
```

上述 TLS 交握為簡化示意，實際交換內容及順序會依 TLS 版本與連線狀態而異。

## 6.2 HTTPS 與 OSI 層級的關係

| 層級 | HTTPS 通訊中的相關功能 |
|---|---|
| L7 | HTTP Request、HTTP Response、DNS |
| L6 | TLS 加密與資料格式相關功能 |
| L5 | 通訊會話狀態管理 |
| L4 | TCP 傳輸、Port 443 |
| L3 | IP 定址與跨網路路由 |
| L2 | Ethernet 或 Wi-Fi 訊框傳輸 |
| L1 | 電訊號、光訊號或無線電波 |

```mermaid
flowchart TD
    A["HTTP Request<br/>應用資料"]
    B["TLS<br/>加密通訊"]
    C["TCP<br/>可靠傳輸"]
    D["IP<br/>網路定址與路由"]
    E["Ethernet / Wi-Fi<br/>鏈路傳輸"]
    F["Physical Medium<br/>實體訊號"]

    A --> B --> C --> D --> E --> F
```

> [!NOTE]
> 上圖呈現使用 TCP 的 HTTPS 協定堆疊，並非七個 OSI 層級各自執行一次的實際程序。
>
> HTTP/3 使用 QUIC，而 QUIC 建立於 UDP 之上，因此不需要 TCP 三向交握。

## 6.3 HTTP/2 與 HTTP/3 協定堆疊

```mermaid
flowchart TB
    subgraph HTTP2["HTTP/2 over TLS"]
        direction TB
        A1["HTTP/2"]
        A2["TLS"]
        A3["TCP"]
        A4["IP"]
        A5["Ethernet / Wi-Fi"]

        A1 --> A2 --> A3 --> A4 --> A5
    end

    subgraph HTTP3["HTTP/3"]
        direction TB
        B1["HTTP/3"]
        B2["QUIC<br/>整合 TLS 1.3"]
        B3["UDP"]
        B4["IP"]
        B5["Ethernet / Wi-Fi"]

        B1 --> B2 --> B3 --> B4 --> B5
    end
```

---

# 7. 路由器如何跨網路轉送資料？

假設電腦需要存取另一個網路中的伺服器。

```mermaid
flowchart LR
    A["Client<br/>192.168.1.10"]
    R1["Router A"]
    R2["Router B"]
    B["Server<br/>203.0.113.10"]

    A -->|"Frame 1"| R1
    R1 -->|"Frame 2"| R2
    R2 -->|"Frame 3"| B
```

## 7.1 IP 與 MAC 的變化

在一般沒有 NAT 或額外通道封裝的 IP 路由環境中：

- 來源 IP 通常維持不變。
- 目的 IP 通常維持不變。
- IP Header 中的 TTL 或 Hop Limit 會隨路由轉送而減少。
- Ethernet Frame 會在每一段鏈路重新建立。
- 來源 MAC 與目的 MAC 會依當前鏈路而改變。

```mermaid
flowchart TD
    subgraph H1["第一段 Ethernet 鏈路"]
        A["來源 MAC：Client<br/>目的 MAC：Router A<br/>目的 IP：Server"]
    end

    subgraph H2["第二段 Ethernet 鏈路"]
        B["來源 MAC：Router A<br/>目的 MAC：Router B<br/>目的 IP：Server"]
    end

    subgraph H3["第三段 Ethernet 鏈路"]
        C["來源 MAC：Router B<br/>目的 MAC：Server<br/>目的 IP：Server"]
    end

    A --> B --> C
```

> [!TIP]
> IP 主要關注最終網路目的地。
> MAC 主要關注目前 Ethernet 鏈路上的下一個接收端。

---

# 8. OSI 七層模型與 TCP/IP 模型

OSI 模型主要用於網路通訊的概念分析。

TCP/IP 模型則更接近現代網際網路實際使用的協定架構。

## 8.1 模型對照

```mermaid
flowchart LR
    subgraph OSI["OSI 七層模型"]
        direction TB
        L7["L7 應用層"]
        L6["L6 表示層"]
        L5["L5 會議層"]
        L4["L4 傳輸層"]
        L3["L3 網路層"]
        L2["L2 資料鏈結層"]
        L1["L1 實體層"]

        L7 ~~~ L6
        L6 ~~~ L5
        L5 ~~~ L4
        L4 ~~~ L3
        L3 ~~~ L2
        L2 ~~~ L1
    end

    subgraph TCPIP["TCP/IP 四層模型"]
        direction TB
        T4["應用層<br/>Application"]
        T3["傳輸層<br/>Transport"]
        T2["網際網路層<br/>Internet"]
        T1["網路存取層<br/>Link"]

        T4 ~~~ T3
        T3 ~~~ T2
        T2 ~~~ T1
    end

    L7 --> T4
    L6 --> T4
    L5 --> T4
    L4 --> T3
    L3 --> T2
    L2 --> T1
    L1 --> T1
```

## 8.2 模型對照表

| OSI 七層模型 | TCP/IP 四層模型 |
|---|---|
| L7 應用層 | Application Layer |
| L6 表示層 | Application Layer |
| L5 會議層 | Application Layer |
| L4 傳輸層 | Transport Layer |
| L3 網路層 | Internet Layer |
| L2 資料鏈結層 | Link Layer |
| L1 實體層 | Link Layer |

## 8.3 模型特色比較

| 比較項目 | OSI | TCP/IP |
|---|---|---|
| 層數 | 7 層 | 通常為 4 層 |
| 性質 | 網路通訊參考模型 | 網路通訊協定架構 |
| 分層方式 | 較細緻 | 較簡化 |
| 主要用途 | 教學、架構分析、故障定位 | 實際網際網路通訊 |
| 代表技術 | 概念性的功能分類 | TCP、UDP、IP、HTTP 等 |

部分教材也會使用五層網路模型，將 TCP/IP 的網路存取層拆分為資料鏈結層與實體層。

---

# 9. 常見網路技術與 OSI 模型

## 9.1 技術對照表

| 網路技術 | 主要相關層級 | 功能 |
|---|---|---|
| HTTP API | L7 | 系統間資料交換 |
| REST API | L7 | 應用程式介面設計 |
| WebSocket | L7 | 持續雙向通訊 |
| SSH | L7 | 安全遠端管理 |
| SFTP | L7 | 安全檔案傳輸 |
| DNS | L7 | 網域名稱解析 |
| WAF | L7 | 網頁應用程式防護 |
| HTTP Reverse Proxy | L7 | HTTP 反向代理 |
| TLS | L5-L6 相關功能 | 通訊加密與身分驗證 |
| TCP | L4 | 可靠、有序傳輸 |
| UDP | L4 | 無連線資料報傳輸 |
| L4 Load Balancer | L4 | 傳輸層流量分配 |
| Port Forwarding | L3-L4 | 網路位址及 Port 轉送 |
| WireGuard | 主要 L3 | 加密 IP 通道 |
| Tailscale | 主要 L3 | Overlay Network |
| IP | L3 | 網路定址與路由 |
| ICMP | L3 | 網路控制與錯誤回報 |
| Router | 主要 L3 | 路由轉送 |
| VLAN | L2 | 邏輯區域網路隔離 |
| Switch | 主要 L2 | 訊框交換 |
| Ethernet | L1-L2 | 實體及鏈路通訊 |
| Wi-Fi | L1-L2 | 無線網路通訊 |
| 光纖 | L1 | 光訊號傳輸 |
| 網路線 | L1 | 電訊號傳輸 |

> [!NOTE]
> 現代網路技術可能同時涉及多個層級。
> 上述分類主要依照該技術提供的核心功能，而不是其所有實作細節。

---

# 10. OSI 模型在系統架構上的應用

## 10.1 L4 與 L7 負載平衡

負載平衡（Load Balancing）常見的分類為第四層負載平衡與第七層負載平衡。

### L4 Load Balancer

主要依據 IP、Port 及傳輸層連線資訊分配流量。

```mermaid
flowchart TD
    C["Client"]
    L["L4 Load Balancer<br/>IP / Port"]

    C --> L

    L --> S1["Server 1"]
    L --> S2["Server 2"]
    L --> S3["Server 3"]
```

### L7 Load Balancer

能夠根據 HTTP Host、URL Path、Header 等應用層資訊決定流量去向。

```mermaid
flowchart TD
    C["Client"]
    L["L7 Load Balancer<br/>HTTP Routing"]

    C --> L

    L -->|"Path: /api/users"| S1["User Service"]
    L -->|"Path: /api/orders"| S2["Order Service"]
    L -->|"Path: /api/payments"| S3["Payment Service"]
```

### L4 與 L7 比較

| 比較項目 | L4 Load Balancer | L7 Load Balancer |
|---|---|---|
| 判斷依據 | IP、Port、連線資訊 | HTTP Host、Path、Header |
| 理解 HTTP 內容 | 不需要 | 可以 |
| TLS 終止 | 非必要，視產品功能而定 | HTTPS 內容路由通常需要解密 |
| 路由彈性 | 相對較低 | 較高 |
| 處理開銷 | 通常較低 | 通常較高 |
| 常見用途 | TCP / UDP 服務 | 網站、API、微服務 |

---

## 10.2 網站部署架構

以下以 Cloudflare Tunnel、Coolify、Nuxt 與 PostgreSQL 為例。

```mermaid
flowchart TD
    U["使用者瀏覽器"]
    CF["Cloudflare Edge<br/>HTTPS / WAF"]
    CT["Cloudflare Tunnel"]
    RP["Coolify Reverse Proxy"]
    APP["Nuxt Application"]
    DB["PostgreSQL Database"]

    U <-->|HTTPS| CF
    CF <-->|加密 Tunnel| CT
    CT <-->|HTTP 或 HTTPS| RP
    RP <-->|HTTP 或 HTTPS| APP
    APP <-->|PostgreSQL Protocol / TCP| DB
```

### 各元件與 OSI 層級的關係

| 元件 | 主要相關層級 |
|---|---|
| 瀏覽器 HTTP 通訊 | L7 |
| Cloudflare WAF | L7 |
| TLS 加密 | L5-L6 相關功能 |
| Cloudflare Tunnel | 跨多個層級 |
| Reverse Proxy | L7 或 L4 |
| Nuxt HTTP API | L7 |
| PostgreSQL 通訊協定 | L7 |
| TCP / UDP | L4 |
| 容器 IP 與路由 | L3 |
| Virtual Ethernet / Bridge | L2 |
| 網路卡與實體訊號 | L1-L2 |

每個元件可能同時使用多層網路技術，而非只運作於單一層級。

---

# 11. OSI 模型在資訊安全上的應用

不同類型的網路攻擊可能影響不同層級的資源。

## 11.1 DDoS 攻擊分類

```mermaid
flowchart TD
    A["DDoS Attack"]

    A --> B["L3 網路層攻擊"]
    A --> C["L4 傳輸層攻擊"]
    A --> D["L7 應用層攻擊"]

    B --> B1["ICMP Flood"]
    B --> B2["消耗網路頻寬或設備資源"]

    C --> C1["SYN Flood"]
    C --> C2["UDP Flood"]
    C --> C3["消耗連線狀態或傳輸資源"]

    D --> D1["HTTP Flood"]
    D --> D2["大量 API 請求"]
    D --> D3["消耗應用程式與資料庫資源"]
```

| 攻擊層級 | 攻擊類型 | 主要影響 |
|---|---|---|
| L3 | ICMP Flood | 網路頻寬、路由設備 |
| L4 | SYN Flood | 連線狀態資源 |
| L4 | UDP Flood | 網路頻寬、設備資源 |
| L7 | HTTP Flood | Web Server 資源 |
| L7 | API Flood | 應用程式及資料庫資源 |

攻擊也可能跨層影響資源，例如 UDP Flood 雖使用第四層協定，實際上可能造成第三層網路頻寬耗盡。

## 11.2 安全防護技術

```mermaid
flowchart TD
    L7["L7 應用層<br/>WAF、API Rate Limiting"]
    L6["L6 表示層相關功能<br/>加密、資料格式驗證"]
    L5["L5 會話相關功能<br/>會話安全管理"]
    L4["L4 傳輸層<br/>Stateful Firewall、連線限制"]
    L3["L3 網路層<br/>IP Filtering、IPsec"]
    L2["L2 資料鏈結層<br/>VLAN、Port Security"]
    L1["L1 實體層<br/>實體設備與線路保護"]

    L7 --- L6 --- L5 --- L4 --- L3 --- L2 --- L1
```

| 層級 | 相關防護措施 |
|---|---|
| L7 | WAF、API Gateway、Rate Limiting |
| L6 | TLS 加密、資料格式驗證 |
| L5 | 會話狀態管理、會話逾時 |
| L4 | Stateful Firewall、連線限制 |
| L3 | IP ACL、IPsec、網路層流量過濾 |
| L2 | VLAN、Port Security、DHCP Snooping |
| L1 | 機房門禁、線路及硬體保護 |

部分安全措施橫跨多個層級，以上僅為主要功能的概念性分類。

相關筆記：[[DDoS 攻擊]]、[[防火牆]]、[[WAF]]、[[TLS]]

---

# 12. 如何使用 OSI 模型排查網路問題？

當網站或系統無法正常存取時，可以透過 OSI 模型逐層檢查。

這種方式稱為 Bottom-Up Troubleshooting（由下而上的故障排查）。

## 12.1 故障排查流程

```mermaid
flowchart TD
    A["網站或服務無法存取"]

    A --> L1{"L1：實體連線是否正常？"}

    L1 -->|否| E1["檢查網路線、Wi-Fi、網卡"]
    L1 -->|是| L2{"L2：區域鏈路是否正常？"}

    L2 -->|否| E2["檢查 MAC、VLAN、Switch"]
    L2 -->|是| L3{"L3：IP 與路由是否正常？"}

    L3 -->|否| E3["檢查 IP、Gateway、Routing"]
    L3 -->|是| L4{"L4：傳輸層連線是否正常？"}

    L4 -->|否| E4["檢查 Port、防火牆、服務監聽"]
    L4 -->|是| L5{"L5：通訊會話是否正常？"}

    L5 -->|否| E5["檢查通訊狀態與逾時"]
    L5 -->|是| L6{"L6：加密與資料格式是否正常？"}

    L6 -->|否| E6["檢查 TLS 憑證與編碼"]
    L6 -->|是| L7{"L7：應用服務是否正常？"}

    L7 -->|否| E7["檢查 DNS、HTTP、API、Logs"]
    L7 -->|是| Z["檢查間歇性故障與相依服務"]
```

此流程是一種排查策略，不代表所有問題都必須從 L1 開始。

## 12.2 各層常見問題與排查工具

| 層級 | 常見問題 | 排查工具或方式 |
|---|---|---|
| L1 | 網路線未連接、訊號不良 | 設備燈號、ethtool |
| L2 | VLAN 錯誤、鏈路不通 | ip link、ip neigh、bridge |
| L3 | IP 錯誤、路由不通 | ping、traceroute、ip route |
| L4 | Port 未開啟、防火牆阻擋 | nc、ss、netstat |
| L5 | 會話中斷、通訊逾時 | Session Logs、應用日誌 |
| L6 | TLS 憑證錯誤、資料格式不符 | openssl、curl -v |
| L7 | DNS、HTTP、API 錯誤 | dig、nslookup、curl、Logs |

## 12.3 常用 Linux 網路診斷指令

### 檢查網路介面

```bash
ip link
ip addr
```

### 檢查鄰居與鏈路層位址

```bash
ip neigh
```

### 檢查 IP 可達性

```bash
ping example.com
```

注意：Ping 失敗不一定代表主機離線，也可能是 ICMP 被防火牆阻擋，或網域名稱解析失敗。

### 檢查封包路由

```bash
traceroute example.com
ip route
```

### 檢查 TCP Port 是否可連線

```bash
nc -vz example.com 443
```

### 檢查本機服務監聽狀態

```bash
ss -tuln
```

### 檢查 TLS 憑證與交握

```bash
openssl s_client -connect example.com:443 -servername example.com
```

### 檢查 DNS 解析

```bash
dig example.com
nslookup example.com
```

### 檢查 HTTP 通訊

```bash
curl -v https://example.com
```

### 擷取網路封包

```bash
tcpdump -i any
```

也可以使用 Wireshark 進行跨層級的網路封包分析。

---

# 13. 常見網路故障案例

| 問題現象 | 優先排查方向 |
|---|---|
| 網路線未連接 | L1 |
| Wi-Fi 訊號過弱 | L1-L2 |
| VLAN 設定錯誤 | L2 |
| Default Gateway 設定錯誤 | L3 |
| 無法路由至目的地 IP | L3 |
| TCP Connection Refused | L4 與服務監聽狀態 |
| TCP Connection Timeout | L3-L4 與防火牆 |
| TLS 憑證過期 | TLS 相關功能 |
| 通訊會話逾時 | 會話管理與應用層 |
| DNS 無法解析 | L7 與底層連通性 |
| HTTP 404 Not Found | L7 |
| HTTP 500 Internal Server Error | L7 |
| HTTP 502 Bad Gateway | L7 與上游服務連通性 |
| HTTP 504 Gateway Timeout | L7 與上游服務回應狀態 |

> [!WARNING]
> 錯誤訊息出現的層級不一定等於根本原因所在的層級。
>
> 例如 HTTP 502 是應用層的錯誤訊息，但根本原因可能是 TCP 連線失敗、DNS 解析錯誤、TLS 異常或後端程式停止運作。

---

# 14. OSI 七層模型知識心智圖

```mermaid
mindmap
    root((OSI 七層模型))
        L7 應用層
            HTTP
            HTTPS
            DNS
            SSH
            SFTP
            SMTP
            WAF
        L6 表示層
            資料格式
            加密解密
            壓縮解壓縮
            字元編碼
            序列化
        L5 會議層
            建立會話
            維持會話
            同步狀態
            結束會話
        L4 傳輸層
            TCP
                可靠傳輸
                三向交握
                流量控制
                壅塞控制
            UDP
                無連線
                Datagram
            Port
        L3 網路層
            IPv4
            IPv6
            Router
            ICMP
            Routing
            Subnet
        L2 資料鏈結層
            MAC Address
            Ethernet
            Switch
            VLAN
            Frame
        L1 實體層
            網路線
            光纖
            無線電波
            頻寬
            頻段
            Bits
```

---

# 15. 常見觀念釐清

## 15.1 OSI 模型是一種通訊協定嗎？

不是。

OSI 是一套網路通訊參考模型，用來描述不同層級應負責的功能。

TCP、UDP、IP、HTTP 才是具體的通訊協定。

## 15.2 每種網路技術都只能屬於一個層級嗎？

不是。

現代網路技術可能跨越多個層級，例如：

- TLS 涉及加密、身分驗證與通訊狀態。
- Ethernet 涉及實體層與資料鏈結層。
- 防火牆可能檢查 L3、L4 或 L7。
- QUIC 運作於 UDP 之上，並提供可靠傳輸、加密等功能。

OSI 分類應以核心功能為主，不需要強制將所有技術歸類至唯一層級。

## 15.3 Router 與 Switch 有什麼不同？

- Router：主要根據 IP Address 與路由表轉送封包。
- Switch：主要根據 MAC Address Table 轉送訊框。

不過，Layer 3 Switch 也可以提供 IP 路由功能。

## 15.4 MAC Address 與 IP Address 有什麼不同？

- MAC Address：主要用於 Ethernet、Wi-Fi 等區域鏈路上的設備識別。
- IP Address：用於網路層邏輯定址與跨網路通訊。

## 15.5 TCP 連線成功是否代表網站正常？

不一定。

TCP 連線成功只能表示該傳輸層連線已建立。

網站仍可能發生：

- TLS 交握失敗
- HTTP 錯誤
- API 執行異常
- 資料庫連線失敗
- 應用程式邏輯錯誤

---


# 16. 重點總結

## 16.1 七層核心記憶表

| 層級 | 核心關鍵字 | 核心問題 |
|---|---|---|
| L7 應用層 | HTTP、DNS | 要使用什麼服務？ |
| L6 表示層 | 加密、編碼 | 資料如何被理解？ |
| L5 會議層 | Session | 如何維持通訊會話？ |
| L4 傳輸層 | TCP、UDP、Port | 如何交付給正確的應用程式？ |
| L3 網路層 | IP、Router | 如何找到目的地？ |
| L2 資料鏈結層 | MAC、Switch | 如何交付給下一站？ |
| L1 實體層 | Bit、Signal | 如何實際傳送訊號？ |

## 16.2 英文記憶口訣

由 L7 到 L1：

**All People Seem To Need Data Processing.**

| 單字 | 對應層級 |
|---|---|
| All | Application |
| People | Presentation |
| Seem | Session |
| To | Transport |
| Need | Network |
| Data | Data Link |
| Processing | Physical |

## 16.3 建立網路分層思維

```mermaid
flowchart TD
    A["遇到一項網路技術"]
    B["判斷主要運作層級"]
    C["理解該層要解決的問題"]
    D["理解與其他層級的依賴關係"]
    E["理解實際系統架構"]
    F["應用於設計、維運及故障排查"]

    A --> B --> C --> D --> E --> F
```

> [!IMPORTANT] 核心觀念
> OSI 七層模型真正的價值，不在於背誦七個層級的名稱，而在於建立一套分析網路通訊的思考框架。
>
> 學習任何網路技術時，都可以先思考以下三個問題：
>
> 1. 這項技術主要運作在哪一個層級？
> 2. 它解決了該層級的什麼問題？
> 3. 它如何與其他層級互相配合？

---

# 18. 延伸閱讀

## 網路基礎

- [[TCP-IP 模型]]
- [[TCP]]
- [[UDP]]
- [[IP Address]]
- [[MAC Address]]
- [[Port]]
- [[DNS]]
- [[Router]]
- [[Switch]]
- [[VLAN]]
- [[NAT]]
- [[網路頻寬]]
- [[網路頻段]]

## 網路通訊與安全

- [[HTTP]]
- [[HTTPS]]
- [[TLS]]
- [[SSH]]
- [[SFTP]]
- [[WebSocket]]
- [[QUIC]]
- [[HTTP3]]
- [[VPN]]
- [[WireGuard]]
- [[Tailscale]]
- [[DDoS 攻擊]]
- [[WAF]]
- [[防火牆]]

## 系統架構與部署

- [[Reverse Proxy]]
- [[Load Balancer]]
- [[API Gateway]]
- [[微服務架構]]
- [[微前端架構]]
- [[Cloudflare Tunnel]]
- [[Coolify]]
- [[Docker Network]]
- [[Kubernetes Network]]
- [[Wireshark]]