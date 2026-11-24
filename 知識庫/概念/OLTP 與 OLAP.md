---
title: "OLTP 與 OLAP"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "資料庫"
aliases:
  - OLTP
  - OLAP
  - Online Transaction Processing
  - Online Analytical Processing
  - 線上交易處理與線上分析處理
tags:
  - concept
  - database
  - architecture
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> OLTP（線上交易處理）與 OLAP（線上分析處理）代表兩種截然不同的資料庫工作負載：前者聚焦於高併發、低延遲的日常單筆交易讀寫，後者專注於大量歷史資料的複雜統計、彙整與決策分析。

## 核心機制與特徵
- **OLTP（Online Transaction Processing）**：
  - 頻繁執行短小的 `INSERT`、`UPDATE`、`DELETE` 與主鍵查詢，強調 ACID 交易一致性、MVCC 併發控制與毫秒級回應。
  - 通常採用 Row Store（行式儲存），代表系統如 PostgreSQL、EDB、Oracle、MySQL。
- **OLAP（Online Analytical Processing）**：
  - 以大量讀取與批次載入為主，頻繁執行全表掃描、多表 `JOIN`、`GROUP BY` 與聚合運算，重視整體吞吐量而非單筆延遲。
  - 常搭配 [[Column Store]] 與 [[MPP]] 架構，代表系統如 Greenplum、Snowflake、Amazon Redshift。

## 常見對比與誤區
- **與相近概念差異**：OLTP 產生並維護即時業務資料（常作為 Source of Truth），OLAP 則承接整合後的歷史資料副本以支援 BI 報表與風險分析。
- **常見誤區**：在規模成長後仍試圖用同一套 OLTP 資料庫直接執行大規模報表分析，容易導致鎖表、I/O 爭搶並拖慢線上交易；實務上應透過 [[Change Data Capture|CDC]] 或 ETL/ELT 將兩者工作負載分離。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：資料庫系統架構、資料工程
- **下層／相關技術（包含／延伸）**：[[知識庫/資料庫/Greenplum 與 EDB|Greenplum 與 EDB]]、[[Column Store]]、[[MPP]]、[[Change Data Capture]]

## 參考來源
- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/)
