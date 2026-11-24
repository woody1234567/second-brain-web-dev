---
title: "MPP"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "資料庫"
aliases:
  - Massively Parallel Processing
  - 大規模平行處理
  - Shared-Nothing Architecture
tags:
  - concept
  - database
  - distributed-systems
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> MPP（Massively Parallel Processing，大規模平行處理）是一種將大型資料集分散至多個獨立運算節點，並讓所有節點同時平行執行查詢與聚合運算的分散式資料庫架構。

## 核心機制與特徵
- **Shared-Nothing（無共享）架構**：每個運算節點（如 Greenplum 的 Segment）擁有獨立的 CPU、Memory 與磁碟儲存，彼此不共享磁碟或記憶體，降低集中式資源競爭並支援水平擴充（Scale-out）。
- **協調與平行運算**：由 Coordinator 節點接收 SQL 並產生分散式執行計畫，將任務分派給所有節點平行處理（Local Aggregation），最後再由 Coordinator 彙整回傳（Final Aggregation）。
- **資料分布（Distribution Key）**：資料透過雜湊、隨機或複製策略分散至各節點；若分布鍵選擇不當會引發 **Data Skew（資料傾斜）**，使整體查詢被單一過載節點拖慢。

## 常見對比與誤區
- **與相近概念差異**：MPP 與「主備複寫（Primary-Standby）」不同——備援節點主要用於高可用容錯，通常不分攤同一筆查詢的平行算力；而與 Hadoop/Spark 等大數據批次框架相比，MPP 資料庫仍提供標準 SQL 與 ACID 交易語意。
- **常見誤區**：誤以為節點數翻倍效能就一定線性翻倍；實務上仍受限於網路跨節點資料交換（Interconnect Motion）、磁碟 I/O 與資料傾斜程度。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：分散式系統架構、[[OLTP 與 OLAP]]
- **下層／相關技術（包含／延伸）**：[[知識庫/資料庫/Greenplum 與 EDB|Greenplum 與 EDB]]、[[Column Store]]

## 參考來源
- [Greenplum Database Architecture Documentation](https://github.com/greenplum-db/gpdb-archive)
