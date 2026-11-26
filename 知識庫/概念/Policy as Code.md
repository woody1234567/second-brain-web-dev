---
title: "Policy as Code"
created: "2026-11-26"
updated: "2026-11-26"
type: concept
domain: "DevOps"
aliases:
  - PaC
  - 政策即程式碼
tags:
  - concept
  - devops
  - security
  - governance
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Policy as Code（PaC，政策即程式碼）是指將資訊安全、合規性與架構治理規範撰寫為可執行的程式碼，並在 CI/CD 管線或部署前自動驗證設定檔與變更計畫是否符合標準。

## 核心機制與特徵
- **自動化合規卡控**：在 [[知識庫/DevOps/Terraform|Terraform]] 的 `terraform plan` 產生執行計畫後、執行 `apply` 之前，自動檢查是否違反安全規則（例如：禁止 S3 Bucket 公開存取、禁止防火牆對 `0.0.0.0/0` 開放 SSH Port 22、強制資源加上成本標籤）。
- **可測試與可版本控制**：政策規則本身納入 Git 管理與審核，取代傳統仰賴人工逐頁檢視文件或口頭叮囑的稽核方式。
- **常見工具**：Open Policy Agent（OPA / Rego）、HashiCorp Sentinel、Checkov、tfsec / Trivy。

## 常見對比與誤區
- **與相近概念差異**：[[Infrastructure as Code]] 定義「要建置什麼基礎設施」，而 Policy as Code 定義「基礎設施必須遵守什麼安全與合規邊界」，兩者常在 CI/CD Pipeline 中串聯運作。
- **常見誤區**：誤以為導入 Policy as Code 即可取代 IAM 權限控管——政策檢查通常發生在 CI/CD 階段，若未同時落實最小權限原則（限制人員直接操作正式環境），仍可能繞過檢查造成風險。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：DevSecOps、企業 IT 治理
- **下層／相關技術（包含／延伸）**：[[Infrastructure as Code]]、[[知識庫/DevOps/Terraform|Terraform]]

## 參考來源
- [Open Policy Agent (OPA) Documentation](https://www.openpolicyagent.org/docs/latest/)
- [HashiCorp Sentinel Documentation](https://developer.hashicorp.com/sentinel)
