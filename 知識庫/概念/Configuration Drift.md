---
title: "Configuration Drift"
created: "2026-11-26"
updated: "2026-11-26"
type: concept
domain: "DevOps"
aliases:
  - 組態漂移
  - Infrastructure Drift
tags:
  - concept
  - devops
  - iac
  - terraform
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Configuration Drift（組態漂移）是指實際運作中的基礎設施或系統環境狀態，因人為手動修改、緊急熱修或外部變更，逐漸偏離 [[Infrastructure as Code|IaC]] 設定檔所描述之期望狀態的現象。

## 核心機制與特徵
- **常見成因**：工程師直接登入雲端控制台調整規格（如手動調大記憶體或開放防火牆規則）、外部自動擴縮容變更、或未透過管線執行的緊急故障處置（Hotfix）。
- **偵測與處理方式**：在 [[知識庫/DevOps/Terraform|Terraform]] 中執行 `terraform plan` 時，Core 會比對實際資源與設定檔並標示出差異；團隊可選擇「修改設定檔以納管該變更」或「執行 `apply` 將資源恢復為原始期望狀態」。
- **定期巡檢**：標準 Terraform CLI 不會在背景自動監控或修復漂移，實務上需透過 CI/CD 排程定期跑 `plan` 並發出告警。

## 常見對比與誤區
- **與相近概念差異**：State Locking 只能防止多人同時執行 `apply`，**無法阻止**具備雲端控制台權限的人員直接手動改動資源而產生組態漂移。
- **常見誤區**：發現漂移後直接忽略不管——長期累積的組態漂移會導致災難復原時無法用 IaC 重建出一致環境，或在下一次正常部署時意外覆蓋掉線上已調整的關鍵設定。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：[[Infrastructure as Code]]
- **下層／相關技術（包含／延伸）**：[[知識庫/DevOps/Terraform|Terraform]]、[[Terraform State]]

## 參考來源
- [HashiCorp - Manage Resource Drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift)
