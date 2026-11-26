---
title: "Infrastructure as Code"
created: "2026-11-26"
updated: "2026-11-26"
type: concept
domain: "DevOps"
aliases:
  - IaC
  - 基礎設施即程式碼
tags:
  - concept
  - devops
  - iac
  - automation
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Infrastructure as Code（IaC，基礎設施即程式碼）是指使用機器可讀的設定檔或程式碼來定義、布建與管理伺服器、網路、資料庫等 IT 基礎設施，而非透過管理後台手動點擊設定。

## 核心機制與特徵
- **宣告式 vs 命令式**：宣告式 IaC（如 [[知識庫/DevOps/Terraform|Terraform]]、OpenTofu）描述「期望的最終狀態」，由引擎計算差異；命令式腳本（如 Shell Script）則逐條撰寫「執行步驟」。
- **軟體工程實踐導入基礎設施**：支援 Git 版本控制、Pull Request 同儕審核、自動化語法與安全檢查（[[Policy as Code]]）、以及一致地複製出 DEV、UAT、PROD 等環境。
- **核心價值**：可重複建置（Reproducible）、減少人為手動設定失誤、具備完整變更稽核軌跡。

## 常見對比與誤區
- **與相近概念差異**：IaC（如 Terraform）側重於**基礎設施層的資源布建**（VM、VPC、DNS、託管資料庫）；組態管理（Configuration Management，如 Ansible）則側重於**主機內部作業系統、套件與服務設定**，兩者常搭配使用。
- **常見誤區**：誤以為導入 IaC 後仍可隨時登入雲端控制台「順手改一下」——未經 IaC 控管的手動修改會立刻引發 [[Configuration Drift]]，破壞程式碼作為單一事實來源（Source of Truth）的保證。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：DevOps、雲端基礎設施治理
- **下層／相關技術（包含／延伸）**：[[知識庫/DevOps/Terraform|Terraform]]、[[Terraform State]]、[[Configuration Drift]]、[[Policy as Code]]

## 參考來源
- [HashiCorp - What is Infrastructure as Code?](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/infrastructure-as-code)
