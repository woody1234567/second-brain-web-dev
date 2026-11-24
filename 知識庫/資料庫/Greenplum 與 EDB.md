---
title: "Greenplum 與 EDB 資料庫介紹"
created: "2026-11-24"
updated: "2026-11-24"
type: knowledge
domain: "資料庫"
source: "原始資料/GreenPlum 以及 EDB 資料庫 介紹.md"
status: processed
verification: verified
confidence: high
tags:
  - database
  - postgresql
  - greenplum
  - edb
  - architecture
aliases:
  - Greenplum vs EDB
  - 企業級資料庫比較
  - 分析型與交易型資料庫
---

> [!abstract] 核心摘要
> Greenplum 與 EDB（EnterpriseDB）皆以 PostgreSQL 為技術基礎，但分別針對不同的企業工作負載設計：**EDB**（以 EDB Postgres Advanced Server 為代表）聚焦於高併發、低延遲的 **OLTP 業務交易**與 **Oracle 相容遷移**；**Greenplum** 則透過 **[[MPP]]（大規模平行處理）與 Shared-Nothing 架構**，專注於大型資料倉儲（EDW）與 **OLAP 批次分析**。在企業架構中兩者並非互斥，常搭配 [[Change Data Capture|CDC]] 或 ETL/ELT 組成「交易與分析分離」的雙層架構。

## 關鍵重點
- **工作負載定位（[[OLTP 與 OLAP]]）**：EDB 擅長高頻、低延遲的單筆讀寫交易（OLTP）；Greenplum 擅長跨多節點掃描數億筆歷史資料的聚合運算（OLAP）。
- **Greenplum MPP 與分布鍵**：由 Coordinator 負責 SQL 解析與 GPORCA 查詢規劃（不存使用者資料），Segments 平行儲存與運算；須妥善設計 `DISTRIBUTED BY` 分布鍵以避免 Data Skew（資料傾斜）並實現 Co-located Join。
- **EDB 產品線分工**：包含 **EPAS**（EDB Postgres Advanced Server，含 Oracle 相容層與 TDE）、**PGE**（EDB Postgres Extended Server，接近社群版 PostgreSQL 的企業強化版）與 **PGD**（EDB Postgres Distributed，基於 BDR 的多主節點高可用架構）。
- **儲存格式差異（[[Column Store]] vs Row Store）**：EDB 主要採用 Row Store 利於單筆紀錄 CRUD；Greenplum 除 Row Store 外亦透過 Append-Optimized（AO）表支援 `orientation=column` 列式儲存，利於少數欄位的大規模聚合與壓縮。
- **高可用與資料治理**：企業設計須定義 [[RPO 與 RTO]]、支援 [[Point-in-Time Recovery|PITR]]，並在系統整合層（OLTP → CDC/ETL → OLAP）明確定義 **Source of Truth（權威資料來源）**，避免分析庫反向覆寫業務庫。

## 詳細內容

### 1. OLTP 與 OLAP 定位差異

```mermaid
flowchart TD
    PG["PostgreSQL<br/>共同技術基礎"]
    PG --> GP["Greenplum"]
    PG --> EDB["EDB"]

    GP --> G1["MPP 分散式平行運算"]
    GP --> G2["大型資料倉儲（OLAP）"]

    EDB --> E1["企業級高可用（OLTP）"]
    EDB --> E2["Oracle 相容能力（EPAS）"]
```

| 比較項目 | Greenplum | EDB（EPAS） |
| --- | --- | --- |
| 主要工作負載 | OLAP（分析型） | OLTP（交易型） |
| 典型架構 | [[MPP]] + Shared-Nothing | Primary-Standby（WAL 複寫）或 PGD 多主節點 |
| 擴充模式 | Scale-out（增加 Segment Host） | Scale-up 為主（PGD 支援多區分散） |
| 儲存方式 | Row Store / [[Column Store]]（AO 表） | Row Store 為主 |
| Oracle 相容性 | 非主要特色 | EPAS 核心特色（PL/SQL、Package、資料型別） |
| 維運重點 | 分布鍵設計、避免 Data Skew、查詢計畫 | 交易效能、鎖定/MVCC、複寫延遲、索引 |
| 典型銀行應用 | EDW、BI 報表、AML、風險與客群分析 | 會員中心、轉帳交易、CRM、Oracle 遷移 |

> [!info] 查證狀態：verified
> 已核實 Broadcom VMware Tanzu Greenplum 官方架構文件（Coordinator/Segment、`DISTRIBUTED BY`、GPORCA）與 EnterpriseDB 官方產品文件（EPAS、PGE、PGD）。需注意開源 `greenplum-db/gpdb` 儲存庫已於 2024 年封存為 `gpdb-archive`，Greenplum 後續以 Broadcom 商業發行版為主（社群另有 Apache Cloudberry 分支）。

### 2. Greenplum 核心架構與資料分布
- **Coordinator 與 Standby Coordinator**：單一連線入口與全域 Catalog 管理，利用 GPORCA 建立平行執行計畫並分派至各 Segment。
- **Primary / Mirror Segments 與 Interconnect**：各節點具備獨立 CPU、Memory 與磁碟（Shared-Nothing），透過 Interconnect 交換跨節點運算資料，並以交叉配置 Mirror Segment 提供節點容錯。
- **分布策略**：
  - `DISTRIBUTED BY (col)`：依雜湊值分散（應選高基數或常用於 JOIN 的欄位，達成 Co-located Join 並避免 Data Skew）。
  - `DISTRIBUTED RANDOMLY`：隨機輪詢分散。
  - `DISTRIBUTED REPLICATED`：將小型維度表完整複製到所有 Segment，減少跨節點資料搬移。

### 3. EDB（EnterpriseDB）產品線與高可用機制
- **EDB Postgres Advanced Server（EPAS）**：在 PostgreSQL 核心上增加 Oracle 相容層（PL/SQL、Package、觸發器與部分型別/函式）、TDE 透明資料加密與稽核能力。*注意：Oracle 相容性並非 100%，遷移仍須完整測試。*
- **EDB Postgres Extended Server（PGE）**：原 2ndQuadrant Postgres，不含 Oracle 相容層，提供接近社群版 PostgreSQL 的企業安全性與長期支援。
- **EDB Postgres Distributed（PGD）**：基於 Bi-Directional Replication（BDR）的多主節點（Active-Active）分散式架構，透過 Commit Scopes 與 CAMO 提供秒級故障切換。
- **高可用指標**：依業務需求設定 [[RPO 與 RTO]]，並搭配 WAL Streaming Replication 與 [[Point-in-Time Recovery|PITR]]。

### 4. 企業整合架構：交易與分析分離
在銀行或大型企業系統中，通常以 EDB 作為 **Source of Truth** 處理即時交易，再透過 **[[Change Data Capture|CDC]]**（捕捉 WAL 異動事件送入 Kafka 等 Broker）或批次 **ETL / ELT** 將資料同步至 Greenplum 資料倉儲：
- **ETL**：擷取 → 外部轉換 → 載入（適合資料清洗與標準化）。
- **ELT**：擷取 → 載入原始資料 → 利用 Greenplum MPP 算力進行庫內轉換。
- **CDC**：增量捕捉異動，可大幅降低同步延遲，但需處理事件順序與重送冪等性。

## 範例與實作細節

### Greenplum 分布鍵（Distribution Key）建表範例
```sql
-- 以高基數且常作為 JOIN 條件的 member_id 作為分布鍵，避免 Data Skew
CREATE TABLE transactions (
    transaction_id BIGINT,
    member_id BIGINT,
    amount NUMERIC(18, 2),
    transaction_date DATE
)
DISTRIBUTED BY (member_id);
```

### OLTP vs OLAP 典型 SQL 對比
```sql
-- EDB（OLTP）：高頻、低延遲的單筆點查與交易更新（搭配索引與 ACID）
BEGIN;
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 'A';
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 'B';
COMMIT;

-- Greenplum（OLAP）：大規模歷史資料掃描與 MPP 兩階段聚合（Local -> Final Aggregation）
SELECT
    branch_id,
    COUNT(*) AS transaction_count,
    SUM(amount) AS total_amount
FROM transactions
WHERE transaction_date >= '2026-01-01'
  AND transaction_date < '2027-01-01'
GROUP BY branch_id
ORDER BY total_amount DESC;
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - Greenplum 7+ 已將 Master 正式更名為 Coordinator，透過 `DISTRIBUTED BY` / `RANDOMLY` / `REPLICATED` 控制資料分布，並使用 GPORCA 最佳化器與 AO Column-Oriented 資料表。
>   - EDB 產品線 EPAS（含 Oracle 相容性與 TDE）、PGE（原 2ndQuadrant Postgres）及 PGD（BDR 多主架構）之定位與功能與官方文件一致。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：補充說明開源 `greenplum-db/gpdb` 已封存為 `gpdb-archive`（2024 年 Broadcom 收購 VMware 後轉為商業發行版路線）。

## 關聯筆記
- [[OLTP 與 OLAP]]
- [[MPP]]
- [[Column Store]]
- [[Change Data Capture]]
- [[RPO 與 RTO]]
- [[Point-in-Time Recovery|PITR]]

## 參考來源
- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/)
- [Greenplum Database Archived Repository (gpdb-archive)](https://github.com/greenplum-db/gpdb-archive)
- [EDB Official Documentation](https://www.enterprisedb.com/docs/)
- [EDB Postgres Advanced Server Documentation](https://www.enterprisedb.com/docs/epas/)
- [EDB Postgres Distributed Documentation](https://www.enterprisedb.com/docs/pgd/)
