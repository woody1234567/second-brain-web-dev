---
title: "Terraform 基礎設施即程式碼"
created: "2026-11-26"
updated: "2026-11-26"
type: knowledge
domain: "DevOps"
source: "原始資料/Terraform.md"
status: processed
verification: verified
confidence: high
tags:
  - devops
  - iac
  - terraform
  - cloud
  - automation
aliases:
  - Terraform
  - IaC
---

> [!abstract] 核心摘要
> Terraform 是由 HashiCorp 開發的 [[Infrastructure as Code|IaC（基礎設施即程式碼）]] 工具，透過宣告式 HCL 設定檔描述基礎設施的期望狀態，由 Core 引擎比對 Configuration、[[Terraform State]] 與外部平台實際資源的差異後產生執行計畫（Plan），再透過各式 Provider 呼叫平台 API 自動完成建立、修改與刪除。實務上常搭配 Remote State、CI/CD 審核流程與 [[Policy as Code]] 治理多環境基礎設施。

## 關鍵重點
- **宣告式管理（Declarative）**：工程師只需描述「最終想要的資源狀態」，Terraform Core 會自動分析隱含／明確相依性（DAG）並計算最小變更計畫，而非編寫命令式步驟。
- **核心五大組件**：Configuration（`.tf` HCL 設定）、Core（差異與相依性分析）、Provider（對接 AWS/GCP/Cloudflare/Neon/Docker 等 API）、[[Terraform State]]（`terraform.tfstate` 資產帳冊）與實際 Infrastructure。
- **標準工作流**：`Write` → `terraform init` → `terraform fmt` → `terraform validate` → `terraform plan`（審核）→ `terraform apply`（更新 State）。
- **State 安全與鎖定**：State 可能含密碼與連線字串，**不可提交至 Git**；團隊協作應使用支援加密與 State Locking 的 Remote Backend（如 S3 自 Terraform 1.10 起原生支援 `use_lockfile = true`，不再強制依賴 DynamoDB）。
- **與其他 DevOps 工具分工**：Terraform 負責基礎設施布建（Provisioning），與 Ansible（組態管理）、Docker（容器化）、Coolify/Kubernetes（應用部署與編排）相輔相成，而非互相取代。

## 詳細內容

### 1. 整體運作架構與三態比對

```mermaid
flowchart TD
    Config["Configuration<br/>期望狀態（.tf）"] --> Core["Terraform Core<br/>差異與相依性分析"]
    State[("Terraform State<br/>已知狀態紀錄")] <--> Core
    Actual["Actual Infrastructure<br/>透過 Provider API 查詢"] <--> Core

    Core --> Plan["Execution Plan<br/>+ 新增 / ~ 修改 / - 刪除"]
    Plan --> Apply["terraform apply"]
    Apply -->|更新實際資源| Actual
    Apply -->|更新紀錄| State
```

- **Resource（`resource`）vs Data Source（`data`）**：`resource` 由 Terraform 完整管理生命週期（CRUD）；`data` 僅唯讀查詢外部已存在資源（如既有 VPC、AMI），不負責建立或刪除。
- **相依性管理**：優先透過資源屬性引用建立「隱含相依」（如 `subnet_id = aws_subnet.public.id`），僅在無直接屬性引用時使用 `depends_on`。
- **[[Configuration Drift]]（組態漂移）**：Terraform 預設不會在背景持續修復漂移，須定期透過 CI/CD 執行 `terraform plan` 偵測雲端後台的人為手動變更。

> [!info] 查證狀態：verified
> 已核實 HashiCorp Terraform 官方文件（HCL 語法、`lifecycle` meta-arguments、宣告式 `import` block、S3 backend `use_lockfile`）。註：HashiCorp 於 2023 年將 Terraform 授權改為 BSL 1.1，社群亦因此分支出開源的 OpenTofu。

### 2. 團隊協作、State 管理與環境隔離
- **Remote State 與 State Locking**：將 State 存放於 S3、GCS、Azure Blob 或 HCP Terraform，避免多人或 CI/CD 並發執行 `apply` 造成狀態毀損。
- **專案目錄分層**：將可重用基礎設施封裝於 `modules/`（透過 `variables.tf` 與 `outputs.tf` 傳遞參數），並以 `environments/`（`dev`、`uat`、`prod`）作為獨立 Root Module 隔離各環境的 State、雲端帳戶與憑證。
- **版本鎖定**：應將 `.terraform.lock.hcl` 提交至 Git 鎖定 Provider 版本與校驗碼；`.terraform/`、`*.tfstate*`、`*.tfplan` 與含機密的 `*.tfvars` 則應加入 `.gitignore`。
- **CI/CD 治理**：Pull Request 階段自動執行 `fmt -check`、`validate`、`plan` 與 [[Policy as Code]] 檢查，經人工審核與核准後再於受控 Runner 執行 `apply`。

## 範例與實作細節

### 宣告式 `import` 與 `lifecycle` 保護範例
```hcl
# Terraform 1.10+ S3 Backend 原生 State Locking（無需額外 DynamoDB Table）
terraform {
  required_version = ">= 1.10.0"
  backend "s3" {
    bucket       = "my-company-terraform-state"
    key          = "environments/prod/terraform.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
    encrypt      = true
  }
}

# Lifecycle 控制資源替換順序與刪除保護
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = true
  }
}

# Terraform 1.5+ 宣告式導入既有資源（取代舊式單純 CLI import）
import {
  to = aws_instance.web
  id = "i-0123456789abcdef0"
}
```

> [!warning] `prevent_destroy` 與 `sensitive` 的安全邊界
> - `prevent_destroy = true` 可阻擋導致刪除的 `plan` 或 `destroy`，但**若直接從 `.tf` 設定檔中移除整個 `resource` 區塊，該保護將不再生效**。
> - 將變數標記為 `sensitive = true` 僅遮蔽 CLI 輸出顯示，敏感資料仍可能以明文存在於 `tfstate` 或 `tfplan` 檔案中，因此必須加密並嚴格控管 State 存取權限。

### 常用 CLI 指令速查
```bash
terraform init                  # 初始化專案、下載 Provider 與 Module
terraform fmt -check            # 檢查 HCL 格式（CI 常用）
terraform validate              # 驗證語法與內部一致性
terraform plan -out=tfplan      # 產生並儲存可審核的執行計畫
terraform apply tfplan          # 依已審核的計畫執行變更
terraform state list            # 列出 State 中已管理的資源
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - `lifecycle` 支援 `create_before_destroy`、`prevent_destroy`、`ignore_changes`、`replace_triggered_by`，且 `prevent_destroy` 在整個 resource block 被移除時不具防護效果。
>   - 宣告式 `import { to = ... id = ... }` 語法正確（Terraform 1.5+）。
>   - Terraform 1.10.0 起 `s3` backend 新增 `use_lockfile = true` 支援原生 `.tflock` 鎖定，傳統 `dynamodb_table` 參數已標記為棄用方向。
> - **待查證 / 疑點**：無。
> - **已修正錯誤 / 版本差異**：補充說明 Terraform 1.10+ S3 原生 State Locking（`use_lockfile`）與 `prevent_destroy` / `sensitive` 的實務邊界，並加註 BSL 授權與 OpenTofu 分支背景。

## 關聯筆記
- [[Infrastructure as Code]]
- [[Terraform State]]
- [[Configuration Drift]]
- [[Policy as Code]]

## 參考來源
- [Terraform Documentation](https://developer.hashicorp.com/terraform)
- [Terraform Lifecycle Meta-Argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [Terraform Import Block](https://developer.hashicorp.com/terraform/language/import)
- [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [OpenTofu](https://opentofu.org/)
