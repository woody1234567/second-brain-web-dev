---
title: Greenplum 與 EDB 資料庫介紹
tags:
  - Database
  - PostgreSQL
  - Greenplum
  - EDB
  - OLTP
  - OLAP
  - System-Architecture
  - Data-Warehouse
aliases:
  - Greenplum vs EDB
  - 企業級資料庫比較
  - 分析型與交易型資料庫
---

# Greenplum 與 EDB 資料庫介紹

## 1. 概述

Greenplum 與 EDB（EnterpriseDB）皆與 PostgreSQL 有密切的技術關係，但兩者的設計目標及主要使用情境不同。

- **Greenplum**：以分散式儲存及平行運算為特色，適合大型資料倉儲與資料分析。
- **EDB**：以 PostgreSQL 為基礎提供企業級資料庫產品，適合交易處理、重要業務系統及 Oracle 資料庫遷移。

兩者並非完全互相取代的競爭關係，而是可以在企業資訊架構中相互搭配。

```mermaid
flowchart TD
    PG["PostgreSQL<br/>共同技術基礎"]

    PG --> GP["Greenplum"]
    PG --> EDB["EDB"]

    GP --> G1["MPP 分散式平行運算"]
    GP --> G2["大型資料倉儲"]
    GP --> G3["OLAP 資料分析"]

    EDB --> E1["企業級資料庫功能"]
    EDB --> E2["Oracle 相容能力（EPAS）"]
    EDB --> E3["OLTP 業務交易"]

    classDef source fill:#475569,color:#fff,stroke:#334155
    classDef analytical fill:#4f46e5,color:#fff,stroke:#3730a3
    classDef transactional fill:#0f766e,color:#fff,stroke:#115e59

    class PG source
    class GP,G1,G2,G3 analytical
    class EDB,E1,E2,E3 transactional
```

> [!summary] 核心概念
> EDB 負責讓企業的日常業務順利運作，Greenplum 負責讓企業從大量業務資料中取得洞察。

---

## 2. OLTP 與 OLAP

在理解 Greenplum 與 EDB 之前，必須先認識兩種主要的資料庫工作負載。

### 2.1 OLTP（Online Transaction Processing）

線上交易處理，主要負責日常業務操作。

典型特徵：

- 大量使用者同時操作。
- 每次操作涉及的資料量通常較小。
- 頻繁執行 INSERT、UPDATE、DELETE、SELECT。
- 要求低延遲（Low Latency）。
- 要求高併發（High Concurrency）。
- 重視交易一致性與資料正確性。

常見應用：

- 銀行轉帳。
- 信用卡刷卡。
- 會員註冊。
- 會員資料更新。
- 電商訂單處理。
- 即時點數扣抵。

```mermaid
flowchart TD
    U1["客戶 A"]
    U2["客戶 B"]
    U3["客戶 C"]

    U1 -->|轉帳| API["應用程式 / API"]
    U2 -->|修改資料| API
    U3 -->|查詢餘額| API

    API --> DB[("EDB / PostgreSQL<br/>OLTP Database")]

    DB -->|即時回應| API

    classDef db fill:#0f766e,color:#fff,stroke:#115e59
    class DB db
```

### 2.2 OLAP（Online Analytical Processing）

線上分析處理，主要負責大量資料的統計、彙整及分析。

典型特徵：

- 單次查詢可能涉及大量資料。
- 頻繁使用 JOIN、GROUP BY、SUM、AVG 等運算。
- 通常以資料讀取與批次載入為主。
- 重視大量資料處理效率。
- 適合歷史資料分析。
- 常搭配商業智慧（BI）工具使用。

常見應用：

- 年度營收分析。
- 客戶消費行為分析。
- 信用風險分析。
- 歷史交易紀錄分析。
- 各分行業務績效分析。
- 精準行銷。

```mermaid
flowchart TD
    D1[("信用卡資料")]
    D2[("存款資料")]
    D3[("貸款資料")]
    D4[("會員資料")]

    D1 --> ETL["資料整合 ETL / ELT"]
    D2 --> ETL
    D3 --> ETL
    D4 --> ETL

    ETL --> DW[("Greenplum<br/>Data Warehouse")]

    DW --> BI["BI 報表"]
    DW --> RISK["風險分析"]
    DW --> MARKETING["客群分析"]

    classDef warehouse fill:#4f46e5,color:#fff,stroke:#3730a3
    class DW warehouse
```

### 2.3 OLTP 與 OLAP 比較

| 比較項目 | OLTP | OLAP |
|---|---|---|
| 中文名稱 | 線上交易處理 | 線上分析處理 |
| 主要目的 | 執行日常業務 | 分析資料、輔助決策 |
| 操作特性 | 頻繁新增、修改、查詢 | 大量讀取、彙整、運算 |
| 單次處理資料量 | 通常較小 | 通常較大 |
| 效能重點 | 低延遲、高併發 | 大量資料處理效率 |
| 查詢複雜度 | 通常較低 | 通常較高 |
| 資料特性 | 即時業務資料 | 歷史及整合資料 |
| 主要使用者 | 客戶、行員、應用程式 | 分析師、管理階層 |
| 代表資料庫 | PostgreSQL、EDB、Oracle | Greenplum、Snowflake、Redshift |
| 銀行應用 | 客戶轉帳 | 年度交易紀錄分析 |

---

## 3. Greenplum

### 3.1 Greenplum 是什麼？

Greenplum 是以 PostgreSQL 為基礎發展的分散式關聯式資料庫，主要針對大型資料倉儲（Data Warehouse）與資料分析需求進行設計。

其核心技術為：

**MPP（Massively Parallel Processing，大規模平行處理）**

透過多個運算節點共同儲存及處理資料，提升大量資料的分析效率。

---

### 3.2 MPP 運作原理

MPP 的基本概念是將原本需要由單一資料庫節點處理的工作，分配至多個節點同時執行。

假設銀行擁有 9 億筆歷史交易紀錄。

#### 集中式資料庫

```mermaid
flowchart TD
    Q["SQL 分析查詢"]
    DB[("單一資料庫節點<br/>9 億筆交易紀錄")]
    R["查詢結果"]

    Q --> DB
    DB --> R

    classDef database fill:#475569,color:#fff,stroke:#334155
    class DB database
```

#### Greenplum MPP 資料庫

```mermaid
flowchart TD
    Q["SQL 分析查詢"]
    C["Coordinator<br/>解析與分派查詢"]

    Q --> C

    C --> S1[("Segment 1<br/>3 億筆資料")]
    C --> S2[("Segment 2<br/>3 億筆資料")]
    C --> S3[("Segment 3<br/>3 億筆資料")]

    S1 --> R["彙整運算結果"]
    S2 --> R
    S3 --> R

    R --> O["回傳查詢結果"]

    classDef coordinator fill:#0f766e,color:#fff,stroke:#115e59
    classDef segment fill:#4f46e5,color:#fff,stroke:#3730a3

    class C coordinator
    class S1,S2,S3 segment
```

三個 Segment 可以同時執行運算，再由 Coordinator 協調及彙整結果。

> [!note]
> 三個節點不代表效能一定提升三倍。實際效能仍受到資料分布、網路傳輸、磁碟 I/O、查詢計畫及跨節點資料交換等因素影響。

---

### 3.3 Greenplum 架構

```mermaid
flowchart TD
    U["使用者 / BI / Application"]

    U --> C["Coordinator<br/>SQL 解析、查詢規劃、工作分派"]

    C -.-> SC["Standby Coordinator<br/>備援節點"]

    C --> S1
    C --> S2
    C --> S3

    subgraph H1["Segment Host A"]
        S1[("Primary Segment 1")]
        M3[("Mirror Segment 3")]
    end

    subgraph H2["Segment Host B"]
        S2[("Primary Segment 2")]
        M1[("Mirror Segment 1")]
    end

    subgraph H3["Segment Host C"]
        S3[("Primary Segment 3")]
        M2[("Mirror Segment 2")]
    end

    S1 -.->|資料備援| M1
    S2 -.->|資料備援| M2
    S3 -.->|資料備援| M3

    S1 <-->|Interconnect| S2
    S2 <-->|Interconnect| S3
    S3 <-->|Interconnect| S1

    classDef coordinator fill:#0f766e,color:#fff,stroke:#115e59
    classDef primary fill:#4f46e5,color:#fff,stroke:#3730a3
    classDef standby fill:#64748b,color:#fff,stroke:#475569

    class C coordinator
    class S1,S2,S3 primary
    class SC,M1,M2,M3 standby
```

| 架構元件 | 功能 |
|---|---|
| Coordinator | 接收 SQL、規劃查詢、分派工作及彙整結果 |
| Segment | 儲存部分資料並執行實際查詢及運算 |
| Segment Host | 承載一個或多個 Segment 的主機 |
| Interconnect | 負責不同 Segment 之間的資料交換 |
| Standby Coordinator | 提供 Coordinator 備援能力 |
| Mirror Segment | 提供 Segment 的資料備援能力 |

---

### 3.4 Shared-Nothing Architecture

Greenplum 採用 Shared-Nothing（無共享）架構。

各個 Segment 具有獨立的運算及儲存資源，不需要所有節點共同依賴同一個儲存裝置。

```mermaid
flowchart TD
    C["Coordinator"]

    C --> A
    C --> B
    C --> D

    subgraph N1["Node 1"]
        A["Segment 1"]
        A --> CPU1["CPU"]
        A --> MEM1["Memory"]
        A --> DISK1[("Disk")]
    end

    subgraph N2["Node 2"]
        B["Segment 2"]
        B --> CPU2["CPU"]
        B --> MEM2["Memory"]
        B --> DISK2[("Disk")]
    end

    subgraph N3["Node 3"]
        D["Segment 3"]
        D --> CPU3["CPU"]
        D --> MEM3["Memory"]
        D --> DISK3[("Disk")]
    end
```

主要優點：

- 降低集中式資源的競爭。
- 支援分散式資料處理。
- 可透過增加節點提升運算能力。
- 適合大量資料的平行查詢。
- 降低單一運算節點的資源負擔。

---

### 3.5 Distribution Key（分布鍵）

Greenplum 需要將資料表中的資料分配至不同 Segment。

Distribution Key 決定資料如何分散。

例如：

```sql
CREATE TABLE transactions (
    transaction_id BIGINT,
    member_id BIGINT,
    amount NUMERIC(18, 2),
    transaction_date DATE
)
DISTRIBUTED BY (member_id);
```

上述資料表以 `member_id` 作為分布鍵。

Greenplum 可以根據分布鍵的雜湊結果，決定資料應儲存於哪一個 Segment。

```mermaid
flowchart TD
    T["交易紀錄"]
    H["Hash(member_id)"]

    T --> H

    H --> S1[("Segment 1<br/>部分會員資料")]
    H --> S2[("Segment 2<br/>部分會員資料")]
    H --> S3[("Segment 3<br/>部分會員資料")]
```

#### Data Skew（資料傾斜）

如果分布鍵選擇不當，可能造成部分 Segment 儲存過多資料。

```mermaid
flowchart TD
    subgraph GOOD["理想資料分布"]
        G1["Segment 1：33%"]
        G2["Segment 2：33%"]
        G3["Segment 3：34%"]
    end

    subgraph BAD["資料傾斜 Data Skew"]
        B1["Segment 1：80%"]
        B2["Segment 2：10%"]
        B3["Segment 3：10%"]
    end

    classDef good fill:#0f766e,color:#fff,stroke:#115e59
    classDef bad fill:#b45309,color:#fff,stroke:#92400e

    class G1,G2,G3 good
    class B1,B2,B3 bad
```

當某一個 Segment 的負載遠高於其他 Segment 時，整體查詢可能必須等待該節點完成運算。

因此，分布鍵設計是 Greenplum 效能調校的重要項目。

---

### 3.6 Greenplum 的主要特色

| 特色 | 說明 |
|---|---|
| MPP 平行處理 | 多個節點共同執行 SQL 運算 |
| Shared-Nothing | 運算節點具有獨立資源 |
| Scale-out | 可透過增加節點提升整體運算及儲存能力 |
| 分散式儲存 | 將大型資料表分散至不同 Segment |
| Row Store | 支援行式資料儲存 |
| Column Store | 支援特定表類型的列式資料儲存 |
| Data Compression | 降低大量資料所需的儲存空間 |
| PostgreSQL 相容性 | 支援大量 PostgreSQL 語法及相關工具，但並非完全相容 |
| 複雜資料分析 | 適合大量 JOIN、GROUP BY、SUM 等運算 |
| 高可用性 | 可配置 Coordinator 及 Segment 備援機制 |

---

### 3.7 Greenplum 的使用情境

| 使用情境 | 銀行應用案例 |
|---|---|
| Enterprise Data Warehouse（EDW） | 整合全行金融業務資料 |
| Business Intelligence（BI） | 提供 Power BI、Tableau 報表 |
| Customer Analytics | 客戶消費習慣與產品偏好分析 |
| Risk Management | 歷史違約率及信用風險分析 |
| Anti-Money Laundering（AML） | 大規模歷史交易及異常模式分析 |
| Marketing Analytics | 精準行銷及客群分類 |
| Management Reporting | 分行營收及獲利分析 |
| Regulatory Reporting | 金融監理報表資料彙整 |
| Historical Data Analysis | 多年度交易紀錄分析 |

---

### 3.8 Greenplum 的限制

- 不以高頻率、低延遲的單筆交易為主要設計目標。
- 分散式架構增加部署及維運複雜度。
- 跨節點資料交換會產生網路傳輸成本。
- 必須妥善設計 Distribution Key。
- 需要避免 Data Skew。
- 增加節點可能需要進行資料重新分布。
- 小型系統不一定能發揮 MPP 架構的效益。

> [!important]
> Greenplum 並非不能執行 INSERT、UPDATE、DELETE 或 ACID 交易，而是其架構主要針對大量資料分析進行最佳化。

---

## 4. EDB（EnterpriseDB）

### 4.1 EDB 是什麼？

EDB（EnterpriseDB）是一家提供企業級 PostgreSQL 資料庫產品、管理工具及技術支援服務的公司。

嚴格而言，EDB 並不是單一資料庫，而是一系列企業級 PostgreSQL 產品。

| 產品 | 定位 |
|---|---|
| PostgreSQL | 開源通用型關聯式資料庫，由 PostgreSQL 社群開發 |
| EDB Postgres Extended Server | 強化企業應用功能的 PostgreSQL 資料庫 |
| EDB Postgres Advanced Server（EPAS） | 提供進階企業功能及 Oracle 相容能力 |
| EDB Postgres Distributed（PGD） | 提供分散式複寫、高可用性及容錯能力 |

以下主要以 EDB Postgres Advanced Server（EPAS）作為介紹對象。

```mermaid
flowchart TD
    PG["PostgreSQL Core<br/>SQL、ACID、MVCC、Index"]

    PG --> EPAS["EDB Postgres Advanced Server"]

    EPAS --> F1["Oracle Compatibility"]
    EPAS --> F2["Enterprise Security"]
    EPAS --> F3["Database Management"]
    EPAS --> F4["Advanced SQL Features"]

    EPAS --> APP["企業級業務應用"]

    classDef core fill:#475569,color:#fff,stroke:#334155
    classDef enterprise fill:#0f766e,color:#fff,stroke:#115e59

    class PG core
    class EPAS,APP enterprise
```

---

### 4.2 EDB 的常見部署架構

EDB 可以採用單一資料庫節點，也可以搭配資料庫複寫、高可用性與故障切換機制。

以下為典型 Primary-Standby 主備架構。

```mermaid
flowchart TD
    A["網路銀行"]
    B["行動銀行"]
    C["會員管理系統"]

    A --> API["Application / API"]
    B --> API
    C --> API

    API --> LB["Database Endpoint / Proxy"]

    LB -->|讀取及寫入| P[("EDB Primary<br/>主要資料庫")]

    P -->|WAL Replication| S[("EDB Standby<br/>備援資料庫")]

    P --> BK[("Backup Storage<br/>備份儲存")]

    M["HA Manager<br/>監控及故障切換"]

    M -.-> P
    M -.-> S
    M -.-> LB

    classDef primary fill:#0f766e,color:#fff,stroke:#115e59
    classDef standby fill:#64748b,color:#fff,stroke:#475569

    class P primary
    class S,BK standby
```

#### 運作方式

1. 應用程式透過資料庫連線端點存取 Primary。
2. Primary 負責主要交易處理。
3. Primary 將資料變更透過 WAL 等複寫機制傳送至 Standby。
4. 高可用性管理工具持續監控資料庫狀態。
5. Primary 發生故障時，可將 Standby 提升為新的 Primary。
6. 應用程式重新連線至可用的資料庫節點。

> [!note]
> EDB 並不限於 Primary-Standby 架構，也可以透過 EDB Postgres Distributed 等產品建立多主節點架構。

---

### 4.3 Failover（故障切換）

```mermaid
sequenceDiagram
    participant App as Application
    participant P as Primary
    participant S as Standby
    participant HA as HA Manager

    App->>P: 執行業務交易
    P->>S: WAL Replication
    P-->>App: 交易完成

    Note over P: Primary 發生故障

    HA->>P: 健康狀態檢查
    P--xHA: 無法回應

    HA->>S: Promote to Primary

    Note over S: Standby 成為新的 Primary

    HA-->>App: 更新或重新取得連線端點

    App->>S: 恢復業務交易
    S-->>App: 交易完成
```

實際故障切換是否自動完成，以及是否可能發生資料遺失，取決於複寫模式、HA 工具及部署設定。

---

### 4.4 ACID 交易特性

ACID 是關聯式資料庫確保交易可靠性的重要機制。

| 特性 | 中文名稱 | 說明 |
|---|---|---|
| Atomicity | 原子性 | 一筆交易中的操作必須全部成功或全部取消 |
| Consistency | 一致性 | 交易前後必須符合資料庫定義的完整性規則 |
| Isolation | 隔離性 | 同時執行的交易不應產生不合理的相互干擾 |
| Durability | 持久性 | 已確認完成的交易應能在故障後保留 |

#### 銀行轉帳案例

假設 A 帳戶向 B 帳戶轉帳 1,000 元。

```mermaid
flowchart TD
    A["開始轉帳<br/>BEGIN"]
    B["A 帳戶扣款 1,000 元"]
    C["B 帳戶入帳 1,000 元"]
    D{"所有操作成功？"}

    A --> B
    B -->|成功| C
    B -->|失敗| F

    C --> D

    D -->|Yes| E["COMMIT<br/>確認交易"]
    D -->|No| F["ROLLBACK<br/>取消全部操作"]

    E --> G["轉帳成功"]
    F --> H["恢復原始狀態"]

    classDef success fill:#0f766e,color:#fff,stroke:#115e59
    classDef failure fill:#b91c1c,color:#fff,stroke:#991b1b

    class E,G success
    class F,H failure
```

SQL 概念示範：

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 'A';

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 'B';

COMMIT;
```

如果交易發生錯誤，可以執行：

```sql
ROLLBACK;
```

> [!warning]
> 上述 SQL 僅用於示範交易原子性。實際金融轉帳系統還必須處理餘額驗證、併發控制、冪等性、帳務平衡、錯誤處理及交易稽核等問題。

> [!note]
> ACID 並非 EDB 獨有的功能。原生 PostgreSQL 與 Greenplum 亦支援 ACID 交易機制。

---

### 4.5 Oracle Compatibility（Oracle 相容性）

Oracle 相容性是 EDB Postgres Advanced Server 的代表性特色之一。

許多大型企業過去採用 Oracle Database，並累積大量：

- SQL 程式。
- PL/SQL 程式。
- Stored Procedure。
- Function。
- Package。
- Trigger。
- Oracle 特有資料型別。
- Oracle 特有內建函式。

EDB EPAS 提供部分 Oracle 相容能力，協助企業降低資料庫遷移成本。

| Oracle 功能 | EDB EPAS |
|---|---|
| PL/SQL | 提供相容的程序語言能力 |
| Stored Procedure | 支援 |
| Function | 支援 |
| Package | 提供相容功能 |
| Trigger | 支援 |
| Oracle 資料型別 | 支援部分型別 |
| Oracle 內建函式 | 支援部分函式 |
| Oracle SQL 語法 | 提供部分相容語法 |

```mermaid
flowchart TD
    O[("Oracle Database")]

    O --> A["Migration Assessment<br/>相容性評估"]

    A --> B["Schema Conversion<br/>資料表結構轉換"]

    A --> C["Code Conversion<br/>SQL / PL/SQL 轉換"]

    A --> D["Data Migration<br/>資料遷移"]

    B --> E[("EDB EPAS")]
    C --> E
    D --> E

    E --> T["功能、效能及資料一致性測試"]

    T --> Q{"驗證通過？"}

    Q -->|Yes| P["Production Cutover<br/>正式切換"]
    Q -->|No| F["修正不相容功能"]

    F --> T

    classDef source fill:#b91c1c,color:#fff,stroke:#991b1b
    classDef destination fill:#0f766e,color:#fff,stroke:#115e59

    class O source
    class E,P destination
```

> [!important]
> Oracle 相容性不代表百分之百相容。資料庫遷移仍須進行 SQL、資料型別、預存程序、交易行為及效能的完整驗證。

---

### 4.6 High Availability（高可用性）

EDB 可透過不同產品及工具建立企業級高可用性架構。

| 機制 | 功能 |
|---|---|
| Replication | 資料庫複寫 |
| Streaming Replication | 持續傳送 WAL 資料 |
| Failover | 故障切換 |
| Backup & Recovery | 資料備份及復原 |
| PITR | Point-in-Time Recovery，時間點復原 |
| Multi-Master Replication | 多主節點複寫，需搭配相應產品 |
| Disaster Recovery | 異地災難復原 |

企業通常需要定義以下兩項指標。

#### RPO（Recovery Point Objective）

復原點目標，表示系統最多可以接受遺失多少時間範圍內的資料。

例如：

- RPO = 5 分鐘：最多容許遺失 5 分鐘的資料。
- RPO = 0：目標是不遺失已確認完成的交易。

#### RTO（Recovery Time Objective）

復原時間目標，表示系統發生故障後，最多可以接受中斷多久。

例如：

- RTO = 10 分鐘：系統應在 10 分鐘內恢復服務。
- RTO = 1 小時：系統應在 1 小時內恢復服務。

```mermaid
flowchart LR
    A["最近可復原資料點"]
    B["系統故障"]
    C["服務恢復"]

    A -->|RPO<br/>可接受資料遺失範圍| B
    B -->|RTO<br/>可接受服務中斷時間| C

    classDef failure fill:#b91c1c,color:#fff,stroke:#991b1b
    classDef recovery fill:#0f766e,color:#fff,stroke:#115e59

    class B failure
    class C recovery
```

---

### 4.7 EDB 的主要特色

| 特色 | 說明 |
|---|---|
| PostgreSQL 核心 | 以 PostgreSQL 為技術基礎 |
| ACID | 提供可靠的交易管理 |
| MVCC | 多版本併發控制 |
| Oracle Compatibility | EPAS 提供部分 Oracle 相容功能 |
| High Availability | 可建立高可用性架構 |
| Replication | 支援資料庫複寫 |
| Backup & Recovery | 資料備份及復原 |
| Enterprise Security | 提供企業級安全相關功能 |
| Database Auditing | 可提供資料庫操作稽核能力 |
| Monitoring | 搭配工具進行效能及狀態監控 |
| Enterprise Support | 提供商業技術支援 |

實際功能與授權條件取決於採用的 EDB 產品及版本。

---

### 4.8 EDB 的使用情境

| 使用情境 | 實際案例 |
|---|---|
| Membership System | 會員註冊、會員資料及狀態管理 |
| Financial Transaction | 金融交易、支付、帳務處理 |
| CRM | 客戶關係及服務紀錄 |
| ERP | 企業資源及業務流程管理 |
| E-Commerce | 訂單、付款、庫存管理 |
| API Backend | 儲存應用程式的業務資料 |
| Oracle Migration | 既有 Oracle 系統遷移 |
| High Availability System | 需要持續提供服務的業務系統 |

---

### 4.9 EDB 的限制

- 部分企業級功能需要商業授權。
- Oracle 相容性並非百分之百。
- 傳統 Primary-Standby 架構不等同於 MPP 架構。
- 備援節點通常不是用於分攤同一筆查詢的平行運算工作。
- 面對超大型資料倉儲及複雜分析時，傳統部署未必具有 Greenplum 的架構優勢。
- 高可用性架構仍須考慮複寫延遲、故障切換及資料一致性。

---

## 5. Row Store 與 Column Store

### 5.1 基本概念

假設存在以下會員資料表：

| Member ID | Name | Age | Balance |
|---|---|---|---|
| 001 | Amy | 25 | 100000 |
| 002 | Ben | 30 | 200000 |
| 003 | Cindy | 35 | 300000 |

資料庫可以採用不同方式儲存這些資料。

### 5.2 Row Store（行式儲存）

將同一筆紀錄的不同欄位儲存在一起。

```mermaid
flowchart TD
    T["Members Table"]

    T --> R1["001 / Amy / 25 / 100000"]
    T --> R2["002 / Ben / 30 / 200000"]
    T --> R3["003 / Cindy / 35 / 300000"]

    classDef row fill:#0f766e,color:#fff,stroke:#115e59
    class R1,R2,R3 row
```

適合情境：

- 查詢特定會員的完整資料。
- 新增一筆完整紀錄。
- 修改特定會員的多個欄位。
- 頻繁執行單筆資料操作。

例如：

```sql
SELECT *
FROM members
WHERE member_id = '001';
```

### 5.3 Column Store（列式儲存）

將相同欄位的不同紀錄集中儲存。

```mermaid
flowchart TD
    T["Members Table"]

    T --> C1["Member ID<br/>001 / 002 / 003"]
    T --> C2["Name<br/>Amy / Ben / Cindy"]
    T --> C3["Age<br/>25 / 30 / 35"]
    T --> C4["Balance<br/>100000 / 200000 / 300000"]

    classDef column fill:#4f46e5,color:#fff,stroke:#3730a3
    class C1,C2,C3,C4 column
```

適合情境：

- 計算所有會員的平均存款。
- 統計大量交易的總金額。
- 分析特定欄位的資料分布。
- 讀取大量資料中的少數欄位。

例如：

```sql
SELECT AVG(balance)
FROM members;
```

此查詢只需要使用 Balance 欄位，因此列式儲存可以減少不必要的資料讀取。

### 5.4 儲存方式比較

| 比較項目 | Row Store | Column Store |
|---|---|---|
| 儲存方式 | 同一筆紀錄集中儲存 | 同一欄位集中儲存 |
| 單筆完整紀錄查詢 | 通常較適合 | 未必具有優勢 |
| 大量資料彙整 | 視查詢而定 | 通常較適合 |
| 單筆資料修改 | 通常較適合 | 成本可能較高 |
| 資料壓縮 | 視資料特性而定 | 通常較容易壓縮 |
| 典型應用 | OLTP | OLAP |
| EDB EPAS | 主要儲存方式 | 非傳統部署的主要方式 |
| Greenplum | 支援 | 支援特定表類型 |

---

## 6. Greenplum 與 EDB 完整比較

| 比較項目 | Greenplum | EDB（EPAS） |
|---|---|---|
| 技術基礎 | PostgreSQL | PostgreSQL |
| 主要定位 | 分散式分析型資料庫 | 企業級通用關聯式資料庫 |
| 典型工作負載 | OLAP | OLTP |
| 典型架構 | MPP | 單節點、主備或其他叢集方案 |
| 資料分布 | 分散至不同 Segment | 傳統主備架構以資料複寫為主 |
| 大量資料分析 | 擅長 | 視規模及部署架構而定 |
| 高頻單筆交易 | 非主要設計目標 | 擅長 |
| 高併發交易 | 非主要設計目標 | 擅長 |
| 批次資料處理 | 擅長 | 支援 |
| ACID | 支援 | 支援 |
| SQL | 支援 | 支援 |
| Row Store | 支援 | 主要儲存方式 |
| Column Store | 支援特定表類型 | 非傳統部署的主要方式 |
| Oracle 相容性 | 非主要特色 | EPAS 的主要特色之一 |
| 水平擴充 | MPP 架構的主要特色 | 視產品及部署方案而定 |
| 垂直擴充 | 支援 | 支援 |
| 高可用性 | Coordinator / Segment 備援 | Replication / Failover 等機制 |
| 維運重點 | 資料分布、查詢計畫、節點資源 | 交易效能、複寫、可用性、索引 |
| 典型應用 | EDW、BI、風險分析 | 會員、CRM、交易、ERP |

---

## 7. Scale-up 與 Scale-out

### 7.1 Scale-up（垂直擴充）

透過提高單一主機的硬體規格，提升系統效能。

例如：

- 增加 CPU 核心數。
- 增加 Memory。
- 提升儲存裝置速度。
- 增加磁碟容量。

```mermaid
flowchart LR
    A["Database Server<br/>4 CPU<br/>16 GB RAM"]
    B["Database Server<br/>16 CPU<br/>64 GB RAM"]
    C["Database Server<br/>32 CPU<br/>128 GB RAM"]

    A -->|Upgrade| B
    B -->|Upgrade| C

    classDef server fill:#0f766e,color:#fff,stroke:#115e59
    class A,B,C server
```

### 7.2 Scale-out（水平擴充）

透過增加主機或運算節點，提升整體系統能力。

```mermaid
flowchart TD
    C["Coordinator"]

    C --> S1["Segment Host 1"]
    C --> S2["Segment Host 2"]
    C --> S3["Segment Host 3"]

    C -.-> S4["新增 Segment Host 4"]
    C -.-> S5["新增 Segment Host 5"]

    classDef existing fill:#4f46e5,color:#fff,stroke:#3730a3
    classDef added fill:#0f766e,color:#fff,stroke:#115e59

    class S1,S2,S3 existing
    class S4,S5 added
```

| 比較項目 | Scale-up | Scale-out |
|---|---|---|
| 擴充方式 | 提高單一主機規格 | 增加節點 |
| 架構複雜度 | 通常較低 | 通常較高 |
| 硬體限制 | 受單機規格限制 | 可分散至多部主機 |
| 資料分布 | 不一定需要重新分布 | 可能需要重新分布 |
| 典型案例 | 傳統 PostgreSQL / EDB | Greenplum MPP |

> [!note]
> 增加備援節點與增加平行運算節點是不同概念。前者主要改善可用性，後者主要增加分散式運算或儲存能力。

---

## 8. 銀行資訊系統整合架構

在銀行資訊系統中，EDB 與 Greenplum 可以分別扮演業務資料庫及企業資料倉儲的角色。

```mermaid
flowchart TD
    subgraph CHANNEL["Channel Layer 通路層"]
        WEB["網路銀行"]
        MOBILE["行動銀行"]
        BRANCH["分行系統"]
        APP["其他金融服務"]
    end

    subgraph SERVICE["Application Layer 應用層"]
        API["API Gateway"]
        MEMBER["會員服務"]
        TXN["交易服務"]
        CRM["客戶管理服務"]
    end

    subgraph OLTP["Operational Data Layer 業務資料層"]
        EDB1[("EDB<br/>會員資料庫")]
        EDB2[("交易資料庫")]
        EDB3[("CRM 資料庫")]
    end

    subgraph INTEGRATION["Data Integration Layer 資料整合層"]
        CDC["CDC"]
        ETL["ETL / ELT"]
        MQ["Kafka / Message Broker<br/>選用元件"]
        DQ["Data Quality<br/>資料品質檢查"]
    end

    subgraph OLAP["Analytical Data Layer 分析資料層"]
        GP[("Greenplum<br/>Enterprise Data Warehouse")]

        GP --> DM1[("會員 Data Mart")]
        GP --> DM2[("風險 Data Mart")]
        GP --> DM3[("行銷 Data Mart")]
    end

    subgraph CONSUMPTION["Data Consumption Layer 資料應用層"]
        BI["BI Dashboard"]
        RISK["Risk Analytics"]
        MARKETING["精準行銷"]
        REPORT["經營管理報表"]
    end

    WEB --> API
    MOBILE --> API
    BRANCH --> API
    APP --> API

    API --> MEMBER
    API --> TXN
    API --> CRM

    MEMBER --> EDB1
    TXN --> EDB2
    CRM --> EDB3

    EDB1 --> CDC
    EDB2 --> CDC
    EDB3 --> ETL

    CDC --> MQ
    MQ --> ETL

    ETL --> DQ
    DQ --> GP

    DM1 --> BI
    DM1 --> MARKETING
    DM2 --> RISK
    DM3 --> MARKETING
    GP --> REPORT

    classDef transactional fill:#0f766e,color:#fff,stroke:#115e59
    classDef analytical fill:#4f46e5,color:#fff,stroke:#3730a3
    classDef integration fill:#b45309,color:#fff,stroke:#92400e

    class EDB1,EDB2,EDB3 transactional
    class GP,DM1,DM2,DM3 analytical
    class CDC,ETL,MQ,DQ integration
```

> [!info]
> 上述架構為銀行資訊系統的概念性範例，並非特定銀行的實際系統架構。

### 8.1 各層功能

| 系統層級 | 主要功能 |
|---|---|
| Channel Layer | 提供客戶及行員操作介面 |
| Application Layer | 執行業務邏輯及 API 服務 |
| Operational Data Layer | 儲存即時業務資料 |
| Data Integration Layer | 擷取、傳輸、轉換及整合資料 |
| Analytical Data Layer | 儲存整合後的分析資料 |
| Data Consumption Layer | 提供報表、分析及決策支援 |

---

## 9. ETL、ELT 與 CDC

### 9.1 ETL（Extract, Transform, Load）

先擷取資料，再進行資料轉換，最後載入目的資料庫。

```mermaid
flowchart LR
    A[("Source Database")]
    B["Extract<br/>擷取"]
    C["Transform<br/>轉換"]
    D["Load<br/>載入"]
    E[("Data Warehouse")]

    A --> B --> C --> D --> E
```

常見用途：

- 每日批次資料處理。
- 資料清洗。
- 欄位格式標準化。
- 跨系統資料整合。

### 9.2 ELT（Extract, Load, Transform）

先擷取資料並載入目的資料庫，再利用目的資料庫的運算能力進行轉換。

```mermaid
flowchart LR
    A[("Source Database")]
    B["Extract<br/>擷取"]
    C["Load<br/>載入"]
    D[("Data Warehouse<br/>Raw Data")]
    E["Transform<br/>庫內轉換"]
    F[("Processed Data")]

    A --> B --> C --> D --> E --> F
```

適合運用 Greenplum 等分析型資料庫的平行運算能力，執行大量資料轉換。

### 9.3 CDC（Change Data Capture）

CDC 是捕捉來源資料庫異動的技術。

不需要每次重新讀取整張資料表，而是擷取新增、修改及刪除等變更。

```mermaid
sequenceDiagram
    participant App as Application
    participant EDB as EDB Database
    participant CDC as CDC Connector
    participant MQ as Message Broker
    participant GP as Greenplum

    App->>EDB: UPDATE Member Profile
    EDB-->>App: Transaction Committed

    EDB-->>CDC: Database Change Event
    CDC->>MQ: Publish Change Event
    MQ->>GP: Consume and Apply Changes

    Note over GP: 分析資料更新
```

上述流程為概念示意，實際架構可能需要額外的 Consumer、Sink Connector 或批次寫入服務。

### 9.4 ETL、ELT、CDC 比較

| 技術 | 全名 | 核心概念 |
|---|---|---|
| ETL | Extract, Transform, Load | 先轉換再載入 |
| ELT | Extract, Load, Transform | 先載入再轉換 |
| CDC | Change Data Capture | 捕捉資料異動 |

| 比較項目 | 批次 ETL / ELT | CDC |
|---|---|---|
| 資料傳輸方式 | 定期批次 | 增量異動 |
| 資料延遲 | 取決於批次頻率 | 通常可做到較低延遲 |
| 傳輸資料量 | 視全量或增量設計而定 | 主要傳輸異動資料 |
| 維運複雜度 | 視流程而定 | 需處理事件順序、重送等問題 |
| 常見用途 | 每日報表、資料整合 | 近即時資料同步 |

> [!note]
> CDC 與 ETL 並非互相排斥的技術。CDC 可以作為 ETL 或 ELT 流程中的資料擷取機制。

---

## 10. 實際 SQL 使用情境

### 10.1 EDB：查詢單一會員資料

```sql
SELECT
    member_id,
    name,
    email
FROM members
WHERE member_id = 'M000001';
```

特性：

- 查詢條件明確。
- 回傳資料量小。
- 可能需要高頻率執行。
- 適合搭配索引。

### 10.2 EDB：更新會員資料

```sql
UPDATE members
SET email = 'new@example.com'
WHERE member_id = 'M000001';
```

特性：

- 即時修改業務資料。
- 需要確保交易一致性。
- 需要重視併發控制。
- 需要低延遲回應。

### 10.3 Greenplum：分析客群年度消費金額

```sql
SELECT
    customer_segment,
    COUNT(DISTINCT member_id) AS member_count,
    SUM(amount) AS total_amount,
    AVG(amount) AS avg_amount
FROM transactions
WHERE transaction_date >= '2026-01-01'
  AND transaction_date < '2027-01-01'
GROUP BY customer_segment;
```

特性：

- 可能掃描數億筆交易資料。
- 涉及大量 GROUP BY 及聚合運算。
- 適合利用 MPP 進行平行處理。
- 通常不需要毫秒級單筆交易回應。

### 10.4 Greenplum：分析各分行年度績效

```sql
SELECT
    branch_id,
    COUNT(*) AS transaction_count,
    SUM(amount) AS total_amount,
    AVG(amount) AS average_amount
FROM transactions
WHERE transaction_date >= '2026-01-01'
  AND transaction_date < '2027-01-01'
GROUP BY branch_id
ORDER BY total_amount DESC;
```

可能的平行運算流程：

```mermaid
flowchart TD
    Q["SQL Query<br/>分析各分行交易金額"]

    Q --> C["Coordinator<br/>建立分散式查詢計畫"]

    C --> S1["Segment 1<br/>Local Aggregation"]
    C --> S2["Segment 2<br/>Local Aggregation"]
    C --> S3["Segment 3<br/>Local Aggregation"]

    S1 --> M["資料交換及彙整"]
    S2 --> M
    S3 --> M

    M --> F["Final Aggregation"]

    F --> SORT["排序及回傳結果"]

    classDef segment fill:#4f46e5,color:#fff,stroke:#3730a3
    class S1,S2,S3 segment
```

實際執行計畫會依資料分布、統計資訊及查詢最佳化結果而有所不同。

---

## 11. 資料庫選型決策

```mermaid
flowchart TD
    A["開始評估資料庫需求"]

    A --> B{"主要工作負載？"}

    B -->|即時交易| C{"是否需要 Oracle 相容能力？"}

    C -->|Yes| E["評估 EDB EPAS"]

    C -->|No| P["評估 PostgreSQL<br/>或 EDB 其他產品"]

    B -->|大量資料分析| D{"是否需要分散式平行運算？"}

    D -->|Yes| G["評估 Greenplum"]

    D -->|No| H["評估 PostgreSQL<br/>或其他分析型資料庫"]

    B -->|交易與分析並存| I["分離 OLTP 與 OLAP 工作負載"]

    I --> J["EDB / PostgreSQL<br/>業務資料庫"]

    I --> K["Greenplum<br/>分析資料庫"]

    classDef transactional fill:#0f766e,color:#fff,stroke:#115e59
    classDef analytical fill:#4f46e5,color:#fff,stroke:#3730a3

    class E,P,J transactional
    class G,K analytical
```

### 11.1 實際需求與選型建議

| 業務需求 | 建議評估的資料庫 | 原因 |
|---|---|---|
| 會員註冊及資料修改 | EDB | 高頻率單筆資料讀寫 |
| 即時會員點數扣抵 | EDB | 需要原子性及交易一致性 |
| 金融交易處理 | EDB | 重視可靠性及低延遲 |
| Oracle 系統轉型 | EDB EPAS | Oracle 相容能力 |
| 分析十年信用卡消費紀錄 | Greenplum | 大量歷史資料分析 |
| 建立企業資料倉儲 | Greenplum | MPP 分散式架構 |
| 分析會員點數使用習慣 | Greenplum | 大量分組及聚合運算 |
| 建立會員服務與分析平台 | EDB + Greenplum | 分離交易及分析工作負載 |

上述選型是依據典型工作負載提出的初步方向，正式選型仍需進行效能測試、成本評估及維運能力評估。

---

## 12. System Analyst（SA）的評估角度

在銀行會員系統整併或企業資料架構設計中，SA 不僅需要理解資料庫功能，也需要考慮整體業務需求及非功能性需求（NFR）。

| 評估面向 | 需要考慮的問題 |
|---|---|
| Source of Truth | 哪個系統是資料的權威來源？ |
| Data Ownership | 哪個系統或部門負責管理資料？ |
| Workload | 是即時交易還是大量分析？ |
| Data Volume | 現有資料量及未來成長速度？ |
| Concurrency | 同時操作資料庫的使用者數量？ |
| Latency | 可接受的交易及查詢延遲？ |
| Consistency | 是否允許分析資料與業務資料存在時間差？ |
| Synchronization | 使用批次 ETL、ELT 或 CDC？ |
| SLA | 系統服務水準及可用性要求？ |
| RPO | 最多可以接受遺失多少資料？ |
| RTO | 最多可以接受中斷多久？ |
| Security | 如何進行權限控管、加密及稽核？ |
| Data Governance | 如何管理資料品質、血緣及保存期限？ |
| Migration | 是否涉及 Oracle 或其他既有資料庫？ |
| Scalability | 未來如何擴充系統資源？ |
| TCO | 授權、硬體、維運及遷移的總持有成本？ |

### 12.1 Source of Truth（權威資料來源）

同一筆業務資料可能存在於多個系統，但應明確定義由哪個系統負責維護其權威狀態。

```mermaid
flowchart TD
    U["會員資料修改"]

    U --> API["Member Service"]

    API --> EDB[("EDB<br/>Authoritative Data Source")]

    EDB --> SYNC["CDC / ETL"]

    SYNC --> GP[("Greenplum<br/>Analytical Copy")]

    GP --> BI["BI / Analytics"]

    classDef source fill:#0f766e,color:#fff,stroke:#115e59
    classDef analytical fill:#4f46e5,color:#fff,stroke:#3730a3

    class EDB source
    class GP analytical
```

在這個範例中：

- EDB 是會員業務資料的權威來源。
- Greenplum 儲存供分析使用的資料副本。
- 會員資料應透過會員服務修改。
- Greenplum 的分析資料不應任意反向覆寫業務資料。
- 分析端資料可能存在同步延遲。

> [!important]
> Source of Truth 是業務及資料治理層面的設計決策，而非由資料庫產品本身決定。

---

## 13. 常見名詞整理

| 縮寫 | 英文全名 | 中文名稱 |
|---|---|---|
| RDBMS | Relational Database Management System | 關聯式資料庫管理系統 |
| OLTP | Online Transaction Processing | 線上交易處理 |
| OLAP | Online Analytical Processing | 線上分析處理 |
| MPP | Massively Parallel Processing | 大規模平行處理 |
| EDB | EnterpriseDB | 企業級 PostgreSQL 產品及服務供應商 |
| EPAS | EDB Postgres Advanced Server | EDB 進階資料庫產品 |
| PGD | Postgres Distributed | PostgreSQL 分散式資料庫相關產品 |
| EDW | Enterprise Data Warehouse | 企業資料倉儲 |
| BI | Business Intelligence | 商業智慧 |
| ETL | Extract, Transform, Load | 擷取、轉換、載入 |
| ELT | Extract, Load, Transform | 擷取、載入、轉換 |
| CDC | Change Data Capture | 資料異動擷取 |
| WAL | Write-Ahead Logging | 預寫式日誌 |
| MVCC | Multi-Version Concurrency Control | 多版本併發控制 |
| HA | High Availability | 高可用性 |
| DR | Disaster Recovery | 災難復原 |
| PITR | Point-in-Time Recovery | 時間點復原 |
| RPO | Recovery Point Objective | 復原點目標 |
| RTO | Recovery Time Objective | 復原時間目標 |
| SLA | Service Level Agreement | 服務水準協議 |
| NFR | Non-Functional Requirement | 非功能性需求 |
| SA | System Analyst | 系統分析師 |
| AML | Anti-Money Laundering | 洗錢防制 |
| TCO | Total Cost of Ownership | 總持有成本 |

---

## 14. 總結

```mermaid
flowchart LR
    A["業務活動<br/>註冊、轉帳、消費"]

    A --> B[("EDB<br/>OLTP")]

    B --> C["ETL / ELT / CDC"]

    C --> D[("Greenplum<br/>OLAP")]

    D --> E["資料分析"]

    E --> F["商業洞察"]

    F --> G["企業決策"]

    G -.->|改善業務策略| A

    classDef transactional fill:#0f766e,color:#fff,stroke:#115e59
    classDef analytical fill:#4f46e5,color:#fff,stroke:#3730a3
    classDef integration fill:#b45309,color:#fff,stroke:#92400e

    class B transactional
    class D analytical
    class C integration
```

- **PostgreSQL**：通用型關聯式資料庫，也是兩者的共同技術基礎。
- **EDB**：提供企業級 PostgreSQL 產品及服務，典型應用為重要業務系統及交易處理。
- **Greenplum**：強化 PostgreSQL 的分散式資料儲存及平行運算能力，適合大型資料倉儲及資料分析。

> [!tip] 一句話記憶
> OLTP 負責產生及維護業務資料；OLAP 負責分析業務資料。
>
> EDB 讓企業順利執行業務，Greenplum 讓企業理解業務。

---

## 15. 相關知識連結

- [[PostgreSQL]]
- [[OLTP 與 OLAP]]
- [[ACID]]
- [[MVCC]]
- [[MPP]]
- [[Shared-Nothing Architecture]]
- [[Data Warehouse]]
- [[Data Mart]]
- [[ETL 與 ELT]]
- [[Change Data Capture]]
- [[Apache Kafka]]
- [[Database Replication]]
- [[Write-Ahead Logging]]
- [[High Availability]]
- [[Disaster Recovery]]
- [[RPO 與 RTO]]
- [[Data Governance]]
- [[Source of Truth]]
- [[Scale-up 與 Scale-out]]
- [[System Analysis]]
- [[Non-Functional Requirements]]

## 16. 參考資源

- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/)
- [Greenplum Database GitHub Repository](https://github.com/greenplum-db/gpdb-archive)
- [EDB Official Documentation](https://www.enterprisedb.com/docs/)
- [EDB Postgres Advanced Server Documentation](https://www.enterprisedb.com/docs/epas/)
- [EDB Postgres Distributed Documentation](https://www.enterprisedb.com/docs/pgd/)
- [Mermaid Documentation](https://mermaid.js.org/)