---
title: Copy-on-Write
created: 2026-11-20
updated: 2026-11-20
type: concept
domain: 資料庫
aliases:
  - CoW
  - 寫時複製
tags:
  - concept
  - database
  - storage
  - architecture
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Copy-on-Write（寫時複製，簡稱 CoW）是一種資源最佳化策略：多個使用者或分支在僅讀取時共享同一份底層資料，唯有在某一方實際執行「寫入或修改」操作時，才針對被修改的資料區塊複製出新版本。

## 核心機制與特徵
- **零成本讀取共享**：建立副本或分支（Branch）時僅複製指標與中繼資料（Metadata），無須立即拷貝龐大的實體資料，因此建立時間幾乎為秒級且初始額外空間趨近於零。
- **按需分配寫入**：當任一分支進行寫入（`INSERT` / `UPDATE` / `DELETE`）時，儲存層才會將變動頁（Page）或區塊（Block）寫入新位置並更新該分支的指標，不影響原本的父分支或其它分支。
- **廣泛應用場景**：除 [[Neon]] 的資料庫分支外，也常見於現代檔案系統（ZFS、Btrfs、APFS）、容器映像檔分層（Docker OverlayFS）以及作業系統的 `fork()` 記憶體管理。

## 常見對比與誤區
- **與相近概念差異**：與傳統「完整複製（Full Copy / Snapshot Restore）」不同，Full Copy 需在建立時完整拷貝所有位元組，耗時與儲存成本隨資料量線性成長；CoW 的成本僅與「分岐後的變更量（Delta）」成正比。
- **常見誤區**：誤以為 CoW 分支完全不佔用任何空間。雖然建立當下幾乎不佔空間，但隨著分支與主線各自寫入不同的新資料，產生差異的分頁仍會消耗額外儲存容量。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：儲存引擎最佳化 / 系統架構模式
- **下層／相關技術（包含／延伸）**：[[Neon]]、[[Point-in-Time Recovery]]

## 參考來源
- Neon Official Documentation - Branching & Storage Architecture
