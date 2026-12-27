---
title: Terraform 基礎設施即程式碼
aliases:
  - Terraform
  - Infrastructure as Code
  - IaC
tags:
  - DevOps
  - Terraform
  - IaC
  - Cloud
  - Infrastructure
  - Automation
---
## 1. 什麼是 Terraform？

Terraform 是由 HashiCorp 開發的基礎設施管理工具，主要用途是透過程式碼，自動建立、修改、管理及刪除 IT 基礎設施。

這種管理方式稱為：

**Infrastructure as Code（IaC，基礎設施即程式碼）**

傳統上，工程師需要登入不同平台的管理後台，手動建立伺服器、資料庫、網路及防火牆等資源。

使用 Terraform 後，工程師只需要撰寫設定檔，Terraform 就能透過各平台的 API 自動完成基礎設施建置。

> [!abstract] 核心概念
> Terraform 就像一位自動化的基礎設施工程師。
> 工程師負責提供設計藍圖，Terraform 負責依照藍圖完成建置。

### 傳統建置與 Terraform 建置比較

```mermaid
flowchart TB
    subgraph Traditional["傳統手動建置"]
        A1["IT 工程師"]
        A2["登入各平台管理後台"]
        A3["手動設定資源"]
        A4["完成基礎設施建置"]

        A1 --> A2 --> A3 --> A4
    end

    subgraph IaC["Terraform 自動化建置"]
        B1["IT 工程師"]
        B2["撰寫 Terraform 設定檔"]
        B3["Terraform Core"]
        B4["呼叫各平台 API"]
        B5["完成基礎設施建置"]

        B1 --> B2 --> B3 --> B4 --> B5
    end

    style B3 fill:#7B42BC,color:#fff
```

---

## 2. Terraform 可以做什麼？

| 核心功能 | 功能說明 |
|---|---|
| 自動化建置 | 自動建立伺服器、資料庫、網路等資源 |
| 自動化修改 | 調整主機規格及其他資源設定 |
| 自動化刪除 | 移除不再需要的基礎設施 |
| 多平台管理 | 統一管理不同雲端及服務平台 |
| 狀態追蹤 | 記錄已管理的基礎設施 |
| 變更預覽 | 執行前確認預計進行的變更 |
| 相依性管理 | 自動分析資源建置順序 |
| 版本控制 | 透過 Git 追蹤基礎設施設定變更 |
| 環境複製 | 建立規格一致的開發、測試與正式環境 |
| 模組化管理 | 封裝可重複使用的基礎設施設定 |
| 組態漂移偵測 | 偵測實際資源與期望設定之間的差異 |

### Terraform 功能心智圖

```mermaid
mindmap
  root((Terraform))
    基礎設施管理
      建立資源
      修改資源
      刪除資源
    自動化管理
      相依性分析
      API 操作
      執行計畫
    狀態管理
      State
      Remote State
      Drift Detection
    模組化
      Module
      Variables
      Outputs
    多平台管理
      AWS
      Azure
      GCP
      Cloudflare
      Docker
      Kubernetes
    企業治理
      Git 版本控制
      CI/CD
      變更審核
      環境標準化
```

---

## 3. 核心觀念：宣告式管理

Terraform 採用宣告式（Declarative）的管理方式。

工程師不需要逐一告訴 Terraform 如何執行每個步驟，而是描述基礎設施最終應該呈現的狀態。

Terraform 再自行分析目前狀態與期望狀態之間的差異，決定需要進行哪些操作。

### 命令式與宣告式比較

| 比較項目 | 命令式 Imperative | 宣告式 Declarative |
|---|---|---|
| 核心概念 | 告訴系統如何做 | 告訴系統想要什麼 |
| 關注重點 | 執行過程 | 最終狀態 |
| 執行順序 | 工程師自行安排 | 工具分析相依性 |
| 狀態管理 | 通常需要額外處理 | 由 Terraform 管理 |
| 常見工具 | Shell Script | Terraform |

### 實際情境

假設目前有兩台伺服器，希望增加到三台。

命令式管理：

- 新增一台伺服器。
- 設定新伺服器的網路。
- 設定相關權限。

宣告式管理：

- 宣告需要三台伺服器。
- Terraform 自行計算需要新增哪些資源。

```mermaid
flowchart TD
    A["目前狀態：2 台伺服器"]
    B["期望狀態：3 台伺服器"]
    C["Terraform 差異分析"]
    D["產生執行計畫：新增 1 台"]
    E["執行 Apply"]
    F["最終狀態：3 台伺服器"]

    A --> C
    B --> C
    C --> D --> E --> F

    style C fill:#7B42BC,color:#fff
    style F fill:#059669,color:#fff
```

> [!note] 宣告式管理
> Terraform 不會每次執行都重新建立所有資源，而是根據設定、狀態紀錄及實際資源資訊，計算需要進行的變更。

---

## 4. Terraform 整體運作架構

Terraform 的主要架構包含：

- Configuration：基礎設施設定檔。
- Core：Terraform 核心引擎。
- Provider：與外部平台溝通的外掛。
- State：基礎設施狀態紀錄。
- Infrastructure：實際存在的基礎設施。

```mermaid
flowchart TD
    User["開發人員 / DevOps 工程師"]

    Config["Terraform Configuration<br/>main.tf / variables.tf / outputs.tf"]

    Core["Terraform Core<br/>差異分析 / 相依性分析 / 執行計畫"]

    State[("Terraform State<br/>資源狀態紀錄")]

    User --> Config
    Config --> Core
    Core <--> State

    subgraph Providers["Terraform Providers"]
        AWS["AWS Provider"]
        Azure["Azure Provider"]
        GCP["GCP Provider"]
        CF["Cloudflare Provider"]
        Docker["Docker Provider"]
    end

    Core --> AWS
    Core --> Azure
    Core --> GCP
    Core --> CF
    Core --> Docker

    AWS <-->|API| AWSResource["EC2 / S3 / RDS"]
    Azure <-->|API| AzureResource["VM / VNet"]
    GCP <-->|API| GCPResource["Compute Engine / Cloud SQL"]
    CF <-->|API| CFResource["DNS / Tunnel"]
    Docker <-->|API| DockerResource["Container / Network"]

    style Core fill:#7B42BC,color:#fff
    style State fill:#D97706,color:#fff
```

---

## 5. Terraform 核心元件

### 5.1 Configuration（設定檔）

Configuration 用來描述期望的基礎設施狀態。

Terraform 通常使用 HCL（HashiCorp Configuration Language）撰寫設定檔，副檔名為 `.tf`。

HCL 具有容易閱讀、支援變數及模組化等特色。

#### HCL 範例

以下設定描述需要建立三台 AWS EC2 虛擬主機。

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

| 語法 | 意義 |
|---|---|
| resource | 宣告需要管理的資源 |
| aws_instance | AWS EC2 資源類型 |
| web | Terraform 內部資源名稱 |
| count | 資源數量 |
| ami | 虛擬主機的系統映像 |
| instance_type | 虛擬主機規格 |
| var.ami_id | 引用輸入變數 |

此為局部設定範例，實際執行仍需要 Provider、有效的 AMI ID 及 AWS 存取權限。

---

### 5.2 Terraform Core（核心引擎）

Terraform Core 是 Terraform 的核心運算及管理引擎。

主要負責：

- 解析 HCL 設定檔。
- 讀取 Terraform State。
- 透過 Provider 取得實際資源資訊。
- 分析資源相依性。
- 比較目前狀態與期望狀態。
- 產生執行計畫。
- 協調 Provider 執行資源變更。
- 更新 Terraform State。

```mermaid
flowchart TD
    A["讀取 Configuration"]
    B["讀取 Terraform State"]
    C["取得實際資源資訊"]

    D["Terraform Core"]

    E["差異分析"]
    F["相依性分析"]
    G["產生執行計畫"]
    H["執行資源變更"]
    I["更新 State"]

    A --> D
    B --> D
    C --> D

    D --> E
    D --> F

    E --> G
    F --> G
    G --> H --> I

    style D fill:#7B42BC,color:#fff
```

---

### 5.3 Provider（供應商外掛）

Provider 是 Terraform 與外部平台之間的溝通橋梁。

Terraform Core 不需要直接理解所有平台的 API，而是透過不同 Provider 進行資源管理。

```mermaid
flowchart TD
    Core["Terraform Core"]

    Core --> AWS["AWS Provider"]
    Core --> Azure["Azure Provider"]
    Core --> GCP["GCP Provider"]
    Core --> CF["Cloudflare Provider"]
    Core --> GH["GitHub Provider"]
    Core --> Docker["Docker Provider"]

    AWS <-->|API| A["AWS 資源"]
    Azure <-->|API| B["Azure 資源"]
    GCP <-->|API| C["GCP 資源"]
    CF <-->|API| D["Cloudflare 資源"]
    GH <-->|API| E["GitHub 資源"]
    Docker <-->|API| F["Docker 資源"]

    style Core fill:#7B42BC,color:#fff
```

#### 常見 Provider

| Provider | 可管理的資源 |
|---|---|
| AWS | EC2、S3、RDS、VPC |
| Microsoft Azure | VM、VNet、雲端資料庫 |
| Google Cloud | Compute Engine、Cloud SQL |
| Cloudflare | DNS、Tunnel、安全性設定 |
| Docker | Container、Image、Network |
| Kubernetes | Deployment、Service、Namespace |
| GitHub | Repository、團隊及權限 |
| Neon | PostgreSQL 專案及資料庫分支 |
| Vercel | 專案、網域及環境變數 |

實際支援範圍取決於各 Provider 的版本與功能。

> [!tip] Provider 的重要性
> Terraform 可以管理哪些資源，主要取決於 Provider 是否提供對應的資源類型及 API 操作能力。

---

### 5.4 Resource（資源）

Resource 代表 Terraform 所管理的基礎設施物件。

例如：

- 一台虛擬主機。
- 一個資料庫。
- 一筆 DNS 紀錄。
- 一個虛擬網路。
- 一個 GitHub Repository。
- 一個 Kubernetes Deployment。

```hcl
resource "資源類型" "資源名稱" {
  # 資源設定
}
```

Terraform Resource 通常對應到外部平台中可以透過 API 管理的物件。

---

### 5.5 State（狀態紀錄）

Terraform State 是 Terraform 最重要的機制之一。

預設儲存在：

`terraform.tfstate`

State 就像一份基礎設施資產管理帳冊。

主要記錄：

- Terraform 已管理哪些資源。
- 資源在外部平台的唯一識別碼。
- 資源的屬性及相關資訊。
- 資源之間的相依關係。
- Terraform 設定與實際資源的對應關係。

### Configuration、State 與 Infrastructure 的關係

| 元件 | 代表意義 |
|---|---|
| Configuration | 工程師希望達成的期望狀態 |
| State | Terraform 已知的資源狀態及對應關係 |
| Infrastructure | 外部平台目前的實際資源 |
| Plan | Terraform 計算出的變更計畫 |

```mermaid
flowchart TD
    Config["Configuration<br/>期望狀態：3 台 VM"]

    State[("Terraform State<br/>記錄：2 台 VM")]

    Actual["Actual Infrastructure<br/>實際狀態：2 台 VM"]

    Core["Terraform Core<br/>比較與分析"]

    Plan["Execution Plan<br/>新增 1 台 VM"]

    Apply["Terraform Apply"]

    New["實際狀態：3 台 VM"]

    Config --> Core
    State --> Core
    Actual --> Core

    Core --> Plan
    Plan --> Apply
    Apply --> New
    Apply -->|更新狀態| State

    style Core fill:#7B42BC,color:#fff
    style State fill:#D97706,color:#fff
```

> [!warning] State 安全性
> Terraform State 可能包含密碼、Token、連線字串等敏感資訊。
> 不應直接將 State 提交至 Git Repository。

---

### 5.6 Configuration Drift（組態漂移）

Configuration Drift 是指實際基礎設施的狀態，逐漸偏離 Terraform 設定檔所描述的期望狀態。

例如：

1. Terraform 設定伺服器記憶體為 4 GB。
2. 工程師登入雲端管理後台。
3. 手動將記憶體改為 8 GB。
4. 實際狀態與 Terraform Configuration 不一致。
5. Terraform 在後續 Plan 時可能偵測到差異。

```mermaid
flowchart TD
    A["Terraform Configuration<br/>記憶體 4 GB"]
    B["實際伺服器<br/>記憶體 4 GB"]
    C["工程師手動修改雲端資源"]
    D["實際伺服器<br/>記憶體 8 GB"]
    E["Configuration Drift"]
    F["執行 Terraform Plan"]
    G{"如何處理差異？"}

    H["修改 Configuration<br/>接受 8 GB 設定"]
    I["執行 Apply<br/>恢復為 4 GB"]

    A --> B
    B --> C --> D --> E
    A --> E

    E --> F --> G
    G -->|接受變更| H
    G -->|恢復期望狀態| I

    style E fill:#DC2626,color:#fff
    style F fill:#7B42BC,color:#fff
```

> [!note]
> Terraform 並不會預設在背景持續監控或修復資源。
> 通常需要定期執行 Plan，或搭配 CI/CD、排程及其他自動化平台進行漂移偵測。

---

### 5.7 Module（模組）

Module 可以將一組基礎設施設定封裝成可重複使用的元件。

例如，公司每次建立新系統都需要：

- 虛擬網路。
- 虛擬主機。
- 資料庫。
- 防火牆。
- 負載平衡器。

這些設定可以封裝成一個 Web Application Module。

```mermaid
flowchart TD
    subgraph Module["Web Application Module"]
        VPC["虛擬網路"]
        VM["虛擬主機"]
        DB["資料庫"]
        FW["防火牆"]
        LB["負載平衡器"]
    end

    Module --> DEV["DEV 開發環境"]
    Module --> UAT["UAT 驗收測試環境"]
    Module --> PROD["PROD 正式環境"]

    DEV --> D["小型主機 / 測試資料庫"]
    UAT --> U["測試規格 / 驗收資料庫"]
    PROD --> P["正式規格 / 正式資料庫"]
```

#### Module 的優點

- 提高程式碼重用性。
- 統一企業基礎設施規格。
- 減少重複設定。
- 降低人為設定錯誤。
- 提升不同環境的一致性。
- 方便團隊共同維護。

---

### 5.8 Variables（輸入變數）

Variables 可以讓 Terraform 設定更加彈性。

例如，不同環境可能需要不同數量的伺服器。

```hcl
variable "server_count" {
  description = "伺服器數量"
  type        = number
  default     = 2
}
```

在 Resource 中引用：

```hcl
resource "aws_instance" "web" {
  count         = var.server_count
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

不同環境可以傳入不同參數。

| 環境 | server_count |
|---|---:|
| DEV | 1 |
| UAT | 2 |
| PROD | 5 |

---

### 5.9 Outputs（輸出值）

Outputs 可以在基礎設施建立後，輸出重要的資源資訊。

例如：

- 伺服器 IP Address。
- 資料庫連線端點。
- 負載平衡器網址。
- 資源識別碼。

```hcl
output "server_public_ips" {
  value = aws_instance.web[*].public_ip
}
```

```mermaid
flowchart LR
    A["Variables<br/>輸入參數"]
    B["Terraform Module"]
    C["Infrastructure<br/>建立基礎設施"]
    D["Outputs<br/>輸出資源資訊"]

    A --> B
    B --> C
    C --> D

    style B fill:#7B42BC,color:#fff
```

---

### 5.10 Data Source（資料來源）

Data Source 可以讓 Terraform 查詢已存在的外部資源，而不必由 Terraform 建立該資源。

例如：

- 查詢既有的虛擬網路。
- 查詢 AWS AMI。
- 查詢既有 DNS Zone。
- 查詢雲端帳戶資訊。

| 比較項目 | Resource | Data Source |
|---|---|---|
| 主要用途 | 建立及管理資源 | 查詢既有資源 |
| 是否管理資源生命週期 | 是 | 否 |
| 是否可能修改資源 | 是 | 通常否 |
| HCL 關鍵字 | resource | data |

```mermaid
flowchart LR
    TF["Terraform"]
    DS["Data Source"]
    RS["Resource"]

    Existing["已存在的外部資源"]
    Managed["Terraform 管理的資源"]

    TF --> DS
    DS -->|查詢| Existing

    TF --> RS
    RS -->|建立 / 修改 / 刪除| Managed
```

---

## 6. Terraform 標準工作流程

Terraform 的標準工作流程主要分成：

1. Write：撰寫設定檔。
2. Init：初始化專案。
3. Format：格式化設定檔。
4. Validate：驗證設定檔。
5. Plan：預覽資源變更。
6. Review：人工審核執行計畫。
7. Apply：執行資源變更。
8. Update State：更新狀態紀錄。

```mermaid
flowchart TD
    A["Write<br/>撰寫 HCL 設定檔"]
    B["Init<br/>terraform init"]
    C["Format<br/>terraform fmt"]
    D["Validate<br/>terraform validate"]
    E["Plan<br/>terraform plan"]
    F{"審核變更計畫"}
    G["Apply<br/>terraform apply"]
    H["透過 Provider 呼叫 API"]
    I["建立 / 修改 / 刪除資源"]
    J["更新 Terraform State"]

    A --> B --> C --> D --> E --> F

    F -->|核准| G
    F -->|需要修改| A

    G --> H --> I --> J

    J -.下一次變更.-> A

    style E fill:#2563EB,color:#fff
    style F fill:#D97706,color:#fff
    style G fill:#7B42BC,color:#fff
    style J fill:#059669,color:#fff
```

### 6.1 Terraform Init

```bash
terraform init
```

主要功能：

- 初始化 Terraform 專案。
- 下載所需 Provider。
- 下載 Module。
- 初始化 State Backend。

### 6.2 Terraform Format

```bash
terraform fmt
```

將 HCL 設定檔調整為標準格式。

### 6.3 Terraform Validate

```bash
terraform validate
```

驗證 Terraform 設定檔的語法及內部一致性。

Validate 不代表所有雲端 API 操作一定能成功。

### 6.4 Terraform Plan

```bash
terraform plan
```

分析目前狀態與期望狀態，預覽即將發生的變更。

#### 執行結果示意

```diff
Terraform will perform the following actions:

+ aws_instance.web
~ aws_db_instance.database
- aws_instance.old_server

Plan: 1 to add, 1 to change, 1 to destroy.
```

| 符號 | 意義 |
|---|---|
| + | 建立資源 |
| ~ | 就地修改資源 |
| - | 刪除資源 |
| -/+ | 先刪除舊資源，再建立替代資源 |
| +/- | 先建立替代資源，再刪除舊資源 |

### 6.5 Terraform Apply

```bash
terraform apply
```

執行基礎設施變更，並更新 Terraform State。

也可以先儲存執行計畫：

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

這樣可以執行先前產生及審核過的計畫。

但如果外部資源或狀態發生變化，執行仍可能失敗。

### 6.6 Terraform Destroy

```bash
terraform destroy
```

刪除目前 Terraform 設定及 State 所管理的資源。

> [!danger] 危險操作
> Terraform Destroy 可能刪除正式環境的伺服器、資料庫及網路資源。
> 執行前必須確認環境、權限、State、備份及預計刪除的資源。

---

## 7. Terraform 執行時的完整互動流程

```mermaid
sequenceDiagram
    actor Engineer as DevOps 工程師
    participant CLI as Terraform CLI
    participant Core as Terraform Core
    participant State as Terraform State
    participant Provider as Terraform Provider
    participant Cloud as 雲端平台 API

    Engineer->>CLI: terraform init
    CLI->>CLI: 初始化 Provider / Module / Backend

    Engineer->>CLI: terraform plan
    CLI->>Core: 讀取 Configuration

    Core->>State: 讀取已管理資源
    State-->>Core: 回傳資源狀態

    Core->>Provider: 查詢實際資源
    Provider->>Cloud: 呼叫查詢 API
    Cloud-->>Provider: 回傳實際資源資訊
    Provider-->>Core: 回傳資源狀態

    Core->>Core: 差異及相依性分析
    Core-->>CLI: 產生 Execution Plan
    CLI-->>Engineer: 顯示預計變更

    Engineer->>CLI: terraform apply
    CLI->>Core: 執行計畫

    Core->>Provider: 執行資源操作
    Provider->>Cloud: 呼叫資源管理 API
    Cloud-->>Provider: 回傳執行結果
    Provider-->>Core: 回傳資源資訊

    Core->>State: 更新資源狀態
    Core-->>CLI: 回傳執行結果
    CLI-->>Engineer: 顯示完成資訊
```

---

## 8. 資源相依性管理（Dependency Management）

Terraform 可以根據資源之間的引用關係，自動分析建置及刪除順序。

例如，虛擬主機必須建立在子網路中，而子網路必須建立在虛擬網路內。

```mermaid
flowchart TD
    VPC["Virtual Private Cloud"]
    Subnet["Subnet"]
    SG["Security Group"]
    VM1["Web Server 1"]
    VM2["Web Server 2"]
    DB["Database"]
    LB["Load Balancer"]

    VPC --> Subnet
    VPC --> SG

    Subnet --> VM1
    Subnet --> VM2
    Subnet --> DB

    SG --> VM1
    SG --> VM2
    SG --> DB

    VM1 --> LB
    VM2 --> LB
```

Terraform 會依照相依關係建立資源。

彼此沒有相依性的資源，則可能平行建立。

### 隱含相依性

Terraform 可以從資源引用中推導相依關係。

```hcl
subnet_id = aws_subnet.public.id
```

代表目前資源依賴 `aws_subnet.public`。

### 明確相依性

在無法透過引用表達相依關係時，可以使用：

```hcl
depends_on = [
  aws_instance.web
]
```

通常應優先使用自然的資源引用，避免不必要的明確相依性。

---

## 9. Terraform State 的儲存方式

### 9.1 Local State（本地狀態）

將 State 儲存在本地電腦。

```mermaid
flowchart LR
    Engineer["工程師"]
    TF["Terraform CLI"]
    State[("本地 terraform.tfstate")]
    Cloud["雲端資源"]

    Engineer --> TF
    TF <--> State
    TF <--> Cloud
```

優點：

- 設定簡單。
- 適合個人學習。
- 不需要額外儲存服務。

缺點：

- 不適合多人協作。
- 檔案遺失可能影響後續資源管理。
- 容易發生版本不一致。
- 需要自行保護敏感資訊。

### 9.2 Remote State（遠端狀態）

將 State 集中儲存在遠端 Backend。

常見方式：

- Amazon S3。
- Azure Blob Storage。
- Google Cloud Storage。
- HCP Terraform。

```mermaid
flowchart TD
    A["工程師 A"]
    B["工程師 B"]
    C["CI/CD Pipeline"]

    TA["Terraform CLI"]
    TB["Terraform CLI"]
    TC["Terraform Runner"]

    State[("Remote State Backend")]
    Cloud["Cloud Infrastructure"]

    A --> TA
    B --> TB
    C --> TC

    TA <--> State
    TB <--> State
    TC <--> State

    TA <--> Cloud
    TB <--> Cloud
    TC <--> Cloud

    style State fill:#D97706,color:#fff
```

### 9.3 State Locking（狀態鎖定）

State Locking 可以避免多個工程師或 CI/CD Pipeline 同時修改同一份 State。

```mermaid
sequenceDiagram
    participant A as Terraform Runner A
    participant B as Terraform Runner B
    participant S as State Backend

    A->>S: 申請 State Lock
    S-->>A: 成功取得鎖定

    B->>S: 申請 State Lock
    S-->>B: State 已鎖定

    A->>A: 執行 Terraform Apply
    A->>S: 更新 State
    A->>S: 釋放 State Lock

    B->>S: 重新申請 State Lock
    S-->>B: 成功取得鎖定
```

> [!important]
> Remote State 是否支援鎖定、加密及版本控制，取決於所選擇的 Backend 與設定方式。
> State Locking 也無法阻止其他人直接登入雲端平台手動修改資源。

---

## 10. Terraform 與其他 DevOps 工具的差異

| 工具 | 主要定位 | 核心功能 |
|---|---|---|
| Terraform | Infrastructure Provisioning | 建立及管理基礎設施 |
| Ansible | Configuration Management | 安裝軟體及設定主機 |
| Docker | Containerization | 將應用程式容器化 |
| Kubernetes | Container Orchestration | 編排及管理容器 |
| Coolify | Self-hosted PaaS | 部署及管理應用程式 |
| GitHub Actions | CI/CD | 自動化測試、建置與部署 |
| Prometheus | Monitoring | 蒐集及監控系統指標 |
| Grafana | Visualization | 資料視覺化及監控儀表板 |

### DevOps 工具分層架構

```mermaid
flowchart TB
    subgraph Infrastructure["基礎設施層"]
        TF["Terraform"]
        Resource["VM / Network / Database / Firewall"]
        TF --> Resource
    end

    subgraph Configuration["系統組態層"]
        Ansible["Ansible"]
        OS["作業系統 / 套件 / 服務設定"]
        Ansible --> OS
    end

    subgraph Container["容器化層"]
        Docker["Docker"]
        Image["Container Image"]
        Docker --> Image
    end

    subgraph Application["應用程式管理層"]
        K8S["Kubernetes"]
        Coolify["Coolify"]
        App["Application"]
        K8S --> App
        Coolify --> App
    end

    subgraph Monitoring["監控層"]
        Prometheus["Prometheus"]
        Grafana["Grafana"]
        Prometheus --> Grafana
    end

    Infrastructure --> Configuration
    Configuration --> Container
    Container --> Application
    Application -.監控指標.-> Monitoring

    CI["CI/CD Pipeline"]

    CI -.自動化.-> TF
    CI -.自動化.-> Ansible
    CI -.建置.-> Docker
    CI -.部署.-> Application

    style TF fill:#7B42BC,color:#fff
```

上述分層是依據工具的主要職責進行概念分類，並非所有系統都必須採用這些工具，也不代表工具之間完全沒有功能重疊。

---

## 11. 實際應用：Nuxt + Coolify + Cloudflare + Neon

假設需要建立一套網站應用程式，使用以下技術：

- Nuxt：網站應用程式框架。
- Docker：應用程式容器化。
- Coolify：應用程式部署平台。
- VPS：伺服器運算資源。
- Cloudflare Tunnel：對外服務連線。
- Cloudflare DNS：網域管理。
- Neon：PostgreSQL 資料庫。
- GitHub：原始碼版本控制。

### 基礎設施管理架構

```mermaid
flowchart TD
    Engineer["DevOps 工程師"]
    Git["GitHub Repository<br/>Terraform Configuration"]
    TF["Terraform"]

    Engineer --> Git
    Git --> TF

    TF --> VP["VPS Provider"]
    TF --> CP["Cloudflare Provider"]
    TF --> NP["Neon Provider"]

    VP --> VPS["VPS 虛擬主機"]
    VP --> FW["雲端防火牆"]

    CP --> DNS["Cloudflare DNS"]
    CP --> Tunnel["Cloudflare Tunnel 資源"]

    NP --> DB[("Neon PostgreSQL")]

    Setup["安裝腳本 / Ansible"]

    Setup --> Coolify
    Setup --> Connector

    subgraph Server["VPS 執行環境"]
        Coolify["Coolify"]
        Connector["cloudflared Connector"]
        Coolify --> Docker["Docker Container"]
        Docker --> Nuxt["Nuxt Application"]
    end

    VPS --- Server

    Tunnel --- Connector
    Nuxt <-->|SQL Connection| DB

    style TF fill:#7B42BC,color:#fff
    style DB fill:#059669,color:#fff
    style Tunnel fill:#EA580C,color:#fff
```

### 網站實際請求流程

```mermaid
flowchart LR
    User["使用者瀏覽器"]
    DNS["DNS 解析"]
    CF["Cloudflare Edge"]
    Tunnel["Cloudflare Tunnel"]
    Connector["cloudflared"]
    Proxy["Coolify Reverse Proxy"]
    App["Nuxt Application"]
    DB[("Neon PostgreSQL")]

    User -.查詢網域.-> DNS
    DNS -.回傳解析資訊.-> User

    User <-->|HTTPS| CF
    CF <-->|Tunnel| Tunnel
    Tunnel <--> Connector
    Connector <--> Proxy
    Proxy <--> App
    App <-->|SQL / TLS| DB

    style CF fill:#EA580C,color:#fff
    style DB fill:#059669,color:#fff
```

### 各項工作的負責工具

| 工作事項 | 負責工具 |
|---|---|
| 建立 VPS 主機 | Terraform |
| 設定雲端防火牆 | Terraform |
| 建立 Cloudflare DNS | Terraform |
| 建立 Cloudflare Tunnel 資源 | Terraform |
| 建立 Neon 資料庫專案 | Terraform |
| 安裝 Coolify | 安裝腳本 / Ansible |
| 安裝並啟動 cloudflared | 安裝腳本 / Ansible |
| 建置 Nuxt 應用程式 | Docker |
| 部署新版 Nuxt | Coolify / CI/CD |
| 管理資料庫 Schema | Drizzle ORM / Migration |
| 監控系統運作 | Prometheus / Grafana |

> [!tip] Terraform 與 Coolify
> Terraform 不需要取代 Coolify。
> Terraform 主要負責基礎設施的建立與管理，而 Coolify 負責應用程式的部署及生命週期管理。

---

## 12. Terraform 與 CI/CD 整合

企業通常不會讓工程師直接在個人電腦上任意修改正式環境，而是透過 Git 與 CI/CD Pipeline 進行變更控管。

```mermaid
flowchart TD
    A["工程師修改 Terraform Configuration"]
    B["建立 Git Branch"]
    C["提交 Pull Request"]
    D["CI Pipeline"]

    E["terraform fmt -check"]
    F["terraform validate"]
    G["terraform plan"]
    H["資安政策檢查"]

    I{"人工審核"}
    J["合併至 Main Branch"]
    K["產生並審核正式環境 Plan"]
    L{"正式環境部署核准"}
    M["terraform apply"]
    N["更新正式環境"]
    O["更新 Remote State"]
    P["保存執行紀錄及稽核資訊"]

    A --> B --> C --> D
    D --> E --> F --> G --> H --> I

    I -->|退回修改| A
    I -->|核准| J

    J --> K --> L

    L -->|未核准| K
    L -->|核准| M

    M --> N --> O --> P

    style D fill:#2563EB,color:#fff
    style I fill:#D97706,color:#fff
    style L fill:#D97706,color:#fff
    style M fill:#7B42BC,color:#fff
    style N fill:#059669,color:#fff
```

### CI/CD 整合的優點

- 基礎設施版本控制。
- 工程師同儕審核。
- 自動化語法驗證。
- 資訊安全政策檢查。
- 正式環境部署核准。
- 變更紀錄與稽核追蹤。
- 降低未經授權的基礎設施變更。
- 提升部署流程的一致性。

---

## 13. Terraform 在銀行及企業 IT 的應用

銀行等高度重視資訊安全與內部控制的企業，可以將 Terraform 整合至既有 IT 治理流程。

| 應用情境 | Terraform 的作用 |
|---|---|
| 基礎設施標準化 | 統一主機、網路及資料庫規格 |
| 系統環境建置 | 自動建立 DEV、SIT、UAT、PROD |
| 變更管理 | 提供可審核的基礎設施變更計畫 |
| 權限管理 | 搭配 IAM 及服務帳戶進行權限控管 |
| 資訊安全 | 搭配 Policy as Code 檢查設定 |
| 稽核管理 | 搭配 Git、CI/CD 保存變更紀錄 |
| 災難復原 | 根據設定重新建置基礎設施 |
| 雲端治理 | 管理資源標籤、區域及允許的服務 |
| 成本管理 | 搭配成本分析工具預估基礎設施費用 |

### 企業基礎設施治理架構

```mermaid
flowchart TD
    SA["系統分析師 SA"]
    Architect["系統架構師"]
    DevOps["DevOps 工程師"]
    Security["資訊安全團隊"]
    Manager["變更核准人員"]

    SA --> Requirement["系統需求與架構規格"]
    Architect --> Requirement

    Requirement --> DevOps
    DevOps --> Git["Terraform Git Repository"]

    Git --> CI["CI/CD Pipeline"]
    CI --> Plan["Terraform Plan"]

    Security --> Policy["Policy as Code<br/>資安政策檢查"]
    Plan --> Policy

    Policy --> Approval["變更審核"]
    Manager --> Approval

    Approval --> Apply["Terraform Apply"]

    Apply --> DEV["DEV"]
    Apply --> SIT["SIT"]
    Apply --> UAT["UAT"]
    Apply --> PROD["PROD"]

    Apply --> Audit[("變更紀錄 / 稽核紀錄")]
    Apply --> State[("Remote State")]

    style Apply fill:#7B42BC,color:#fff
    style Policy fill:#DC2626,color:#fff
    style Approval fill:#D97706,color:#fff
```

> [!note]
> Terraform 本身不等於完整的企業治理平台。
> 仍需搭配 IAM、CI/CD、變更管理制度、資安政策、稽核紀錄及備份機制。

---

## 14. Terraform 與環境隔離

企業系統通常需要不同的執行環境。

| 環境 | 英文名稱 | 用途 |
|---|---|---|
| DEV | Development | 開發環境 |
| SIT | System Integration Testing | 系統整合測試 |
| UAT | User Acceptance Testing | 使用者驗收測試 |
| PROD | Production | 正式營運環境 |
| DR | Disaster Recovery | 災難復原環境 |

Terraform 可以透過共用 Module 及不同參數，建立各自隔離的基礎設施環境。

```mermaid
flowchart TD
    Module["共用 Terraform Modules"]

    Module --> DEV["DEV Configuration"]
    Module --> SIT["SIT Configuration"]
    Module --> UAT["UAT Configuration"]
    Module --> PROD["PROD Configuration"]

    DEV --> D["DEV Infrastructure"]
    SIT --> S["SIT Infrastructure"]
    UAT --> U["UAT Infrastructure"]
    PROD --> P["PROD Infrastructure"]

    DEV <--> DS[("DEV State")]
    SIT <--> SS[("SIT State")]
    UAT <--> US[("UAT State")]
    PROD <--> PS[("PROD State")]

    style Module fill:#7B42BC,color:#fff
    style PROD fill:#DC2626,color:#fff
```

環境隔離除了使用不同 State，也應考慮：

- 不同雲端帳戶或專案。
- 不同存取憑證。
- 不同網路。
- 不同資料庫。
- 不同部署權限。
- 不同資安政策。

---

## 15. Terraform 專案目錄結構

```text
terraform-project/
├── README.md
├── .gitignore
├── modules/
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── compute/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── database/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── environments/
    ├── dev/
    │   ├── main.tf
    │   ├── providers.tf
    │   ├── versions.tf
    │   ├── backend.tf
    │   ├── variables.tf
    │   └── terraform.tfvars
    ├── uat/
    │   ├── main.tf
    │   ├── providers.tf
    │   ├── backend.tf
    │   └── terraform.tfvars
    └── prod/
        ├── main.tf
        ├── providers.tf
        ├── backend.tf
        └── terraform.tfvars
```

各環境作為獨立的 Root Module，初始化後也會產生自己的 Provider Lock File。

### 檔案用途

| 檔案或目錄 | 用途 |
|---|---|
| main.tf | 主要資源及 Module 設定 |
| providers.tf | Provider 設定 |
| variables.tf | 宣告輸入變數 |
| outputs.tf | 宣告輸出值 |
| versions.tf | 限制 Terraform 與 Provider 版本 |
| backend.tf | 設定 State Backend |
| terraform.tfvars | 提供實際輸入參數 |
| .terraform.lock.hcl | 鎖定 Provider 版本及校驗資訊 |
| modules/ | 可重複使用的模組 |
| environments/ | 不同環境的獨立設定 |
| .gitignore | 排除不應提交至 Git 的檔案 |
| README.md | 專案操作及架構說明 |

Terraform 並不強制使用上述檔案名稱及目錄結構，這是一種方便團隊維護的常見組織方式。

### Git Ignore 範例

```gitignore
.terraform/

*.tfstate
*.tfstate.*

*.tfvars
*.tfvars.json

tfplan
*.tfplan

crash.log
crash.*.log

override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

一般應將 `.terraform.lock.hcl` 提交至 Git，以維持 Provider 版本的一致性。

不含敏感資訊的 tfvars 檔案，也可以依團隊政策選擇納入版本控制。

---

## 16. Terraform Resource 生命週期

Terraform 管理資源時，可能執行以下操作：

- Create：建立。
- Read：讀取。
- Update：修改。
- Delete：刪除。
- Replace：替換。

```mermaid
stateDiagram-v2
    [*] --> NotCreated

    state "尚未建立" as NotCreated
    state "已建立資源" as Created
    state "資源修改" as Updated
    state "資源替換" as Replaced
    state "資源刪除" as Destroyed

    NotCreated --> Created: Create
    Created --> Created: Read
    Created --> Updated: Update
    Updated --> Created: 完成修改
    Created --> Replaced: Replace
    Replaced --> Created: 完成替換
    Created --> Destroyed: Delete
    Destroyed --> [*]
```

### Lifecycle 設定

Terraform 可以透過 Lifecycle 調整特定資源的管理行為。

| 設定 | 用途 |
|---|---|
| create_before_destroy | 優先建立替代資源，再刪除舊資源 |
| prevent_destroy | 防止執行會刪除資源的計畫 |
| ignore_changes | 忽略指定屬性的部分變更 |
| replace_triggered_by | 根據其他指定資源或屬性的變更觸發替換 |

例如：

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

> [!warning]
> create_before_destroy 不保證服務完全不中斷，仍需考慮網路、負載平衡、資料同步及平台資源限制。
>
> prevent_destroy 也不是完整的刪除防護機制，例如移除整個 Resource 設定後，該限制可能不再生效。

---

## 17. Terraform Import（既有資源導入）

如果企業已經存在大量手動建立的基礎設施，不一定需要刪除並重新建立。

Terraform 可以透過 Import 將既有資源納入 State 管理。

```mermaid
flowchart TD
    A["已存在的雲端資源"]
    B["撰寫對應的 Terraform Configuration"]
    C["Terraform Import"]
    D[("Terraform State")]
    E["Terraform Plan"]
    F{"設定是否符合預期？"}
    G["調整 Configuration"]
    H["正式納入 Terraform 管理"]

    A --> C
    B --> C
    C --> D
    D --> E
    B --> E

    E --> F
    F -->|否| G
    G --> E

    F -->|是| H

    style C fill:#7B42BC,color:#fff
    style D fill:#D97706,color:#fff
```

例如：

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

也可以使用宣告式 Import Block：

```hcl
import {
  to = aws_instance.web
  id = "i-0123456789abcdef0"
}
```

Import 的主要用途是建立 Terraform 資源位址與既有外部資源之間的對應關係。

導入後仍須確認 Configuration 是否正確，避免下一次 Apply 意外修改或替換既有資源。

---

## 18. Terraform 的優缺點

### 優點

| 優點 | 說明 |
|---|---|
| 自動化 | 減少人工操作基礎設施 |
| 可重複性 | 可以依照相同設定重複建置 |
| 可版本控制 | 可以透過 Git 管理變更 |
| 多平台支援 | 統一管理不同平台資源 |
| 模組化 | 提高設定重用性 |
| 可審核性 | 執行前可以預覽變更 |
| 可追蹤性 | 搭配 Git、State 及 CI/CD 追蹤資源變更 |
| 環境一致性 | 降低不同環境的組態差異 |
| 災難復原 | 協助重新建置基礎設施 |
| 企業治理 | 可以整合權限、審核及政策管理 |

### 缺點與限制

| 缺點 | 說明 |
|---|---|
| 學習成本 | 需要理解 HCL、Provider、State 等概念 |
| State 管理 | 必須妥善保護狀態紀錄 |
| Provider 相依性 | 功能受 Provider 支援程度限制 |
| 誤刪風險 | 錯誤設定可能導致重要資源被刪除 |
| 導入成本 | 既有資源需要規劃 Import |
| 版本相容性 | Provider 升級可能需要調整設定 |
| 無通用回滾機制 | 不保證可以一鍵恢復所有基礎設施 |
| 執行失敗風險 | API、權限或資源限制可能造成部分操作失敗 |
| 非持續監控 | 預設不會持續偵測及修復組態漂移 |

---

## 19. Terraform 安全性與最佳實務

> [!warning] 正式環境注意事項
> Terraform 擁有建立、修改及刪除基礎設施的能力，因此錯誤的設定或過大的權限可能造成重大影響。

### 安全性最佳實務

- 使用具備適當加密及權限控管的 Remote State。
- 啟用 Backend 支援的 State Locking。
- 不要將 State 提交至 Git。
- 不要將密碼及 API Token 寫死在設定檔。
- 使用 Secret Manager 或適當的敏感資訊管理機制。
- 採用最小權限原則（Least Privilege）。
- 隔離 DEV、UAT、PROD 的帳戶、憑證及 State。
- 執行 Apply 前必須審核 Plan。
- 正式環境透過 CI/CD 及核准流程部署。
- 固定 Terraform 與 Provider 的版本範圍。
- 建立資料庫與重要資源的備份機制。
- 定期偵測 Configuration Drift。
- 避免未經控管地手動修改 Terraform 管理的資源。

```mermaid
mindmap
  root((Terraform 安全治理))
    State Security
      Remote State
      Encryption
      State Locking
      Access Control
    Identity Management
      IAM
      Least Privilege
      Service Account
      Short-lived Credentials
    Secret Management
      Secret Manager
      避免寫死密碼
      保護敏感輸出
    Change Management
      Git
      Pull Request
      Plan Review
      Apply Approval
    Environment Isolation
      DEV
      UAT
      PROD
    Disaster Recovery
      State Backup
      Database Backup
      Infrastructure Recovery
```

> [!important]
> 將 Terraform 變數標記為 sensitive，主要是限制部分 CLI 顯示，並不代表敏感資料一定不會出現在 State 或 Plan 檔案中。

---

## 20. 常用 Terraform 指令

| 指令 | 功能 |
|---|---|
| terraform version | 查看 Terraform 版本 |
| terraform init | 初始化專案 |
| terraform fmt | 格式化設定檔 |
| terraform fmt -check | 檢查設定格式 |
| terraform validate | 驗證設定檔 |
| terraform plan | 預覽資源變更 |
| terraform plan -out=tfplan | 儲存執行計畫 |
| terraform apply | 執行資源變更 |
| terraform apply tfplan | 執行已儲存的計畫 |
| terraform destroy | 刪除受管理資源 |
| terraform import | 導入既有資源 |
| terraform show | 顯示 State 或 Plan 資訊 |
| terraform output | 查看輸出資訊 |
| terraform state list | 列出已管理資源 |
| terraform state show | 查看指定資源狀態 |
| terraform graph | 產生資源相依關係圖 |
| terraform providers | 查看 Provider 資訊 |
| terraform console | 開啟互動式運算環境 |

---

## 21. Terraform 完整知識架構

```mermaid
mindmap
  root((Terraform))
    基礎概念
      Infrastructure as Code
      Declarative
      Desired State
      Actual State
      Configuration Drift
    核心元件
      HCL
      Configuration
      Core
      Provider
      Resource
      Data Source
      State
      Module
      Variable
      Output
    標準流程
      Write
      Init
      Format
      Validate
      Plan
      Review
      Apply
    資源生命週期
      Create
      Read
      Update
      Delete
      Replace
      Import
    狀態管理
      Local State
      Remote State
      Backend
      State Locking
    DevOps 整合
      Git
      CI/CD
      Docker
      Kubernetes
      Ansible
      Coolify
    企業應用
      環境標準化
      基礎設施治理
      變更管理
      權限管理
      災難復原
      稽核追蹤
    安全性
      Secret Management
      Least Privilege
      Policy as Code
      Plan Review
      Environment Isolation
```

---

## 22. 核心名詞速查

| 名詞 | 中文名稱 | 核心意義 |
|---|---|---|
| IaC | 基礎設施即程式碼 | 透過程式碼管理基礎設施 |
| HCL | HashiCorp 設定語言 | 描述期望的基礎設施 |
| Declarative | 宣告式管理 | 描述最終期望狀態 |
| Configuration | 設定檔 | 定義基礎設施規格 |
| Core | 核心引擎 | 負責分析及協調資源變更 |
| Provider | 供應商外掛 | 與外部平台 API 溝通 |
| Resource | 資源 | Terraform 管理的外部物件 |
| Data Source | 資料來源 | 查詢既有資源 |
| State | 狀態紀錄 | 追蹤資源狀態及對應關係 |
| Backend | 狀態儲存後端 | 決定 State 的儲存方式 |
| State Locking | 狀態鎖定 | 避免同時修改同一份 State |
| Module | 模組 | 可重複使用的基礎設施設定 |
| Variable | 輸入變數 | 提供彈性設定參數 |
| Output | 輸出值 | 輸出重要資源資訊 |
| Plan | 執行計畫 | 預覽即將進行的變更 |
| Apply | 執行變更 | 實際調整基礎設施 |
| Destroy | 刪除資源 | 移除受管理資源 |
| Import | 資源導入 | 將既有資源納入 State 管理 |
| Drift | 組態漂移 | 實際狀態偏離期望設定 |
| Provisioning | 資源布建 | 建立及配置基礎設施 |

---

## 23. 核心觀念總結

```mermaid
flowchart LR
    A["Infrastructure as Code"]
    B["HCL Configuration"]
    C["Terraform Core"]
    D["Plan"]
    E["Review"]
    F["Apply"]
    G["Provider API"]
    H["Infrastructure"]
    I[("Terraform State")]

    A --> B --> C --> D --> E --> F --> G --> H

    C <--> I
    H -.資源資訊.-> G
    G -.回傳資源狀態.-> C
    F -.更新狀態.-> I

    style C fill:#7B42BC,color:#fff
    style D fill:#2563EB,color:#fff
    style E fill:#D97706,color:#fff
    style F fill:#7B42BC,color:#fff
    style H fill:#059669,color:#fff
```

> [!summary] 一句話理解 Terraform
> Terraform 是一套透過宣告式設定檔描述基礎設施的期望狀態，分析目前狀態與期望狀態之間的差異，再透過 Provider 呼叫 API，自動執行基礎設施變更的工具。

Terraform 最重要的價值，不只是節省人工建置的時間，而是讓 IT 基礎設施具備以下特性：

- 可程式化（Programmable）
- 可自動化（Automated）
- 可重複建置（Reproducible）
- 可版本控制（Version-controlled）
- 可審核（Auditable）
- 可追蹤（Traceable）
- 可標準化（Standardized）
- 可模組化（Modular）

---

## 24. 延伸閱讀

### 相關知識主題

- [[Infrastructure as Code]]
- [[DevOps]]
- [[Ansible]]
- [[Docker]]
- [[Kubernetes]]
- [[Coolify]]
- [[Cloudflare Tunnel]]
- [[CI-CD]]
- [[GitOps]]
- [[Policy as Code]]
- [[Cloud Computing]]
- [[Virtual Private Cloud]]
- [[Identity and Access Management]]
- [[Secret Management]]
- [[Disaster Recovery]]
- [[OpenTofu]]

### 官方參考資料

- [Terraform 官方文件](https://developer.hashicorp.com/terraform)
- [Terraform Language Documentation](https://developer.hashicorp.com/terraform/language)
- [Terraform CLI Documentation](https://developer.hashicorp.com/terraform/cli)
- [Terraform Registry](https://registry.terraform.io/)
- [Terraform Tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [OpenTofu 官方網站](https://opentofu.org/)