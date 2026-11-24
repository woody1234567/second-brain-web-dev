---
title: "RPO 與 RTO"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "後端"
aliases:
  - RPO
  - RTO
  - Recovery Point Objective
  - Recovery Time Objective
  - 復原點目標與復原時間目標
tags:
  - concept
  - architecture
  - high-availability
  - database
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> RPO（復原點目標）與 RTO（復原時間目標）是衡量系統高可用性與災難復原（DR）能力的兩項核心指標，分別定義「最多可容許遺失多久的資料」與「系統中斷後必須在多久內恢復服務」。

## 核心機制與特徵
- **RPO（Recovery Point Objective）**：從「系統發生故障的時間點」往回推算，業務上可接受的資料遺失時間範圍。
  - 例如：`RPO = 5 分鐘` 代表備份或複寫機制至少每 5 分鐘保留一次狀態；`RPO = 0` 代表已確認交易不可遺失（通常需同步複寫 Synchronous Replication）。
- **RTO（Recovery Time Objective）**：從「系統發生故障」到「服務恢復可用」之間，業務上可容許的最長停機時間。
  - 例如：`RTO = 1 分鐘` 通常需要自動故障切換（Auto Failover）與熱備援節點（Standby / Multi-Master）。

## 常見對比與誤區
- **與相近概念差異**：RPO 關注的是**資料損失量（時間維度的資料完整性）**；RTO 關注的是**服務中斷時間（系統可用性恢復速度）**，兩者共同決定備份頻率、[[Point-in-Time Recovery|PITR]] 與 HA 架構設計。
- **常見誤區**：將 RPO 與 RTO 一概追求「雙零」，卻忽略同步複寫會增加跨區交易延遲且大幅推高 TCO（總持有成本）；應依各業務系統等級（SLA）分級訂定。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：高可用性（High Availability）、災難復原（Disaster Recovery）
- **下層／相關技術（包含／延伸）**：[[Point-in-Time Recovery]]、[[知識庫/資料庫/Greenplum 與 EDB|Greenplum 與 EDB]]

## 參考來源
- [EDB High Availability Documentation](https://www.enterprisedb.com/docs/)
