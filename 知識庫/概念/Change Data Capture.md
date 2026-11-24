---
title: "Change Data Capture"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "資料庫"
aliases:
  - CDC
  - 資料異動擷取
tags:
  - concept
  - database
  - data-engineering
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Change Data Capture（CDC，資料異動擷取）是一種即時或近即時捕捉來源資料庫中新增（INSERT）、修改（UPDATE）與刪除（DELETE）事件的技術，用於將增量異動同步至下游系統或資料倉儲。

## 核心機制與特徵
- **增量同步取代全表掃描**：常見實作是直接讀取資料庫交易日誌（如 PostgreSQL WAL / Logical Replication），在不額外加重業務查詢負載的前提下擷取變更。
- **搭配訊息佇列**：CDC Connector（如 Debezium）常將異動事件發佈至 Kafka 等 Message Broker，再由下游 Consumer 寫入資料倉儲（如 Greenplum）、搜尋引擎或微服務快取。
- **低延遲**：相較於每日排程一次的批次 ETL，CDC 可將 OLTP 與 OLAP 之間的資料延遲縮短至秒級或分鐘級。

## 常見對比與誤區
- **與相近概念差異**：CDC 與 ETL/ELT 並非互斥關係——CDC 專注於「如何擷取異動（Extract）」，常作為即時 ETL 或 ELT 管線的資料來源。
- **常見誤區**：誤以為導入 CDC 就能完全取代維運邏輯；實務上 CDC 管線仍須妥善處理事件順序性（Ordering）、結構變更（Schema Evolution）與下游消費端的 [[Idempotency|冪等性]]。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：資料整合（Data Integration）
- **下層／相關技術（包含／延伸）**：[[知識庫/資料庫/Greenplum 與 EDB|Greenplum 與 EDB]]、[[OLTP 與 OLAP]]、[[Idempotency]]

## 參考來源
- [PostgreSQL Logical Replication Documentation](https://www.postgresql.org/docs/current/logical-replication.html)
