---
title: Point-in-Time Recovery
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 資料庫
aliases:
  - PITR
  - 時間點還原
tags:
  - concept
  - database
  - backup
  - reliability
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Point-in-Time Recovery（時間點還原，簡稱 PITR）是一種資料庫備份與復原機制，允許管理員將資料庫狀態精確還原至過去某個特定時間點（甚至秒級或特定交易），而不限於定期快照的時間點。

## 核心機制與特徵
- **基礎備份 + 連續交易日誌**：傳統 PITR 結合「定期完整備份（Base Backup）」與持續歸檔的「預寫式日誌（WAL / Binlog）」，透過重播（Replay）日誌將資料推進至目標時間點。
- **日誌保留視窗（Retention Window）**：可回溯的時間範圍取決於系統保留 WAL 與歷史變更分層的天數或小時數（通常依方案等級而定）。
- **分支除錯結合**：在支援儲存層分支的系統（如 [[Neon]]）中，可直接以過去某個時間點為基準建立新分支（Branching from history），無需覆蓋線上正式環境即可重現並排查誤刪資料或異常 Bug。

## 常見對比與誤區
- **與相近概念差異**：一般定期快照（Scheduled Snapshot，例如每日凌晨備份）的還原粒度受限於備份週期，最壞情況會遺失一整天的資料；PITR 透過連續日誌可將資料遺失風險（RPO）降至秒級。
- **常見誤區**：誤以為啟用 PITR 就能即時在原庫「一鍵倒轉」。在多數傳統資料庫中，執行 PITR 通常會建立一個全新的復原執行個體並耗時重播日誌；僅在如 Neon 等基於不可變儲存分層的架構上才能做到秒級切出歷史分支。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：資料庫高可用與災難復原（Backup & Disaster Recovery）
- **下層／相關技術（包含／延伸）**：[[Neon]]、[[Copy-on-Write]]

## 參考來源
- PostgreSQL Official Documentation - Continuous Archiving and Point-in-Time Recovery (PITR)
- Neon Official Documentation - Point-in-time restore
