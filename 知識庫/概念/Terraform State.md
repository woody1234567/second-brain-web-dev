---
title: "Terraform State"
created: "2026-11-26"
updated: "2026-11-26"
type: concept
domain: "DevOps"
aliases:
  - State
  - Remote State
  - State Locking
  - tfstate
tags:
  - concept
  - devops
  - terraform
  - iac
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Terraform State（預設檔名 `terraform.tfstate`）是 [[知識庫/DevOps/Terraform|Terraform]] 用來記錄「設定檔中的資源」與「外部平台實際資源」之間對應關係、屬性與相依性的狀態帳冊。

## 核心機制與特徵
- **差異計算基礎**：每次執行 `terraform plan` 或 `apply` 時，Terraform Core 會結合 Configuration、State 與實際雲端資源狀態，判斷需要新增、修改、替換或刪除哪些資源。
- **Remote State（遠端狀態）**：團隊與 CI/CD 協作時，應將 State 集中存放於支援加密與版本控制的遠端 Backend（如 Amazon S3、GCS、Azure Blob、HCP Terraform），避免本地檔案遺失或版本衝突。
- **State Locking（狀態鎖定）**：防止多名工程師或自動化管線同時寫入同一份 State 導致損毀（註：Terraform 1.10.0 起 `s3` backend 原生支援 `use_lockfile = true` 建立 `.tflock` 鎖定，不再強制依賴 DynamoDB）。

## 常見對比與誤區
- **與相近概念差異**：Local State 僅適合個人學習或單機測試；正式團隊環境應依 DEV / UAT / PROD 隔離獨立的 Remote State，降低單一 State 檔案的爆炸半徑（Blast Radius）。
- **常見誤區**：誤將 `terraform.tfstate` 提交至 Git Repository——State 檔案常以明文包含資料庫密碼、API Token 與連線字串（即使變數設為 `sensitive = true` 亦然），提交至 Git 會造成嚴重機密外洩風險。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[Infrastructure as Code]]
- **下層／相關技術（包含／延伸）**：[[知識庫/DevOps/Terraform|Terraform]]、[[Configuration Drift]]

## 參考來源
- [Terraform State Documentation](https://developer.hashicorp.com/terraform/language/state)
- [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3)
