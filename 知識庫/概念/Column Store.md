---
title: "Column Store"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "資料庫"
aliases:
  - Columnar Storage
  - Column-Oriented Storage
  - 列式儲存
  - 行式儲存與列式儲存
tags:
  - concept
  - database
  - performance
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Column Store（列式儲存）是將資料表中「相同欄位（Column）」的數值連續儲存在一起的儲存格式，能大幅減少分析查詢時不必要的磁碟 I/O 並提升資料壓縮率。

## 核心機制與特徵
- **按欄位讀取**：當執行 `SELECT AVG(balance) FROM members` 這類僅需少數欄位的聚合查詢時，系統只需讀取 `balance` 欄位的區塊，跳過其餘欄位。
- **高壓縮比**：同一欄位內的資料型別一致且重複度高（如日期、地區代碼、狀態），極適合套用字典編碼、Run-Length Encoding（RLE）等壓縮演算法，進一步降低 I/O 成本。
- **與 Row Store 對比**：Row Store（行式儲存）將同一筆紀錄的所有欄位連續存放，適合 `SELECT * WHERE id = ?` 或高頻單筆 `INSERT/UPDATE`。

## 常見對比與誤區
- **與相近概念差異**：Row Store 為 OLTP 的標準選擇；Column Store 則是 OLAP 資料倉儲（如 Greenplum Append-Optimized Column-Oriented 表、ClickHouse、Parquet 格式）的核心基礎。
- **常見誤區**：誤以為所有查詢在 Column Store 上都更快——若需頻繁更新單筆紀錄的多個欄位，Column Store 必須分散寫入多個欄位區塊，成本反而遠高於 Row Store。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：資料庫儲存引擎、[[OLTP 與 OLAP]]
- **下層／相關技術（包含／延伸）**：[[知識庫/資料庫/Greenplum 與 EDB|Greenplum 與 EDB]]、[[MPP]]

## 參考來源
- [Greenplum Database Storage Models](https://github.com/greenplum-db/gpdb-archive)
