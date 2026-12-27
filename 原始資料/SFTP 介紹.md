# SFTP（SSH File Transfer Protocol）

## 1. SFTP 簡介

SFTP（SSH File Transfer Protocol，SSH 檔案傳輸協定）是一種透過加密網路連線，安全地在不同電腦或伺服器之間傳輸及管理檔案的通訊協定。

簡單來說，SFTP 就像是一個具有身分驗證、加密保護及存取權限控制的遠端檔案總管。

透過 SFTP，可以操作遠端伺服器上的檔案，就像操作自己電腦中的資料夾一樣。

SFTP 支援以下操作：

- 上傳檔案（Upload）
- 下載檔案（Download）
- 刪除檔案（Delete）
- 重新命名檔案（Rename）
- 建立與管理目錄（Directory Management）
- 查詢檔案資訊（File Metadata）
- 修改檔案權限（Permission Management）

### 1.1 基本運作架構

```mermaid
flowchart LR
    A["SFTP Client<br/>使用者電腦"] <-->|"SSH 加密通道<br/>TCP Port 22"| B["SFTP Server<br/>遠端伺服器"]
    B <--> C[("File System<br/>檔案系統")]

    style A fill:#e3f2fd,stroke:#1565c0,color:#000
    style B fill:#e8f5e9,stroke:#2e7d32,color:#000
    style C fill:#fff3e0,stroke:#ef6c00,color:#000
```

SFTP 採用 Client-Server（客戶端與伺服器）架構，主要包含以下三個部分：

| 組成 | 功能 |
| --- | --- |
| SFTP Client | 發起連線、操作及傳輸檔案 |
| SFTP Server | 驗證身分、管理權限及執行檔案操作 |
| SSH Secure Channel | 提供安全的加密通訊通道 |

SFTP 預設使用 TCP Port 22，與 SSH 使用相同的預設連接埠，但實際連接埠可以依照伺服器設定調整。

---

## 2. 為什麼需要 SFTP？

假設有兩家銀行，需要每天交換一份交易明細檔案。

如果透過傳統 FTP 傳輸，帳號、密碼以及檔案內容都可能以明文的方式在網路上傳輸，導致資料遭到竊聽或篡改。

### 2.1 傳統 FTP：明文傳輸

```mermaid
flowchart LR
    A["銀行 A"] -->|"明文資料"| B["網路"]
    B -->|"明文資料"| C["銀行 B"]
    B -.->|"封包攔截"| D["第三方攻擊者"]
    D --> E["可能讀取帳號、密碼<br/>及交易資料"]

    style B fill:#fff3e0,stroke:#ef6c00,color:#000
    style D fill:#ffebee,stroke:#c62828,color:#000
    style E fill:#ffebee,stroke:#c62828,color:#000
```

傳統 FTP 的傳輸內容可能包含：

```text
username: bank_user
password: example_password
account: 123456789
amount: 100000
```

由於缺乏加密機制，第三方可能直接讀取傳輸內容。

### 2.2 SFTP：加密傳輸

```mermaid
flowchart LR
    A["銀行 A"] --> B["SSH 加密"]
    B -->|"加密封包"| C["網路"]
    C --> D["SSH 解密"]
    D --> E["銀行 B"]

    C -.->|"封包攔截"| F["第三方攻擊者"]
    F --> G["無法直接讀取原始資料"]

    style B fill:#e8f5e9,stroke:#2e7d32,color:#000
    style D fill:#e8f5e9,stroke:#2e7d32,color:#000
    style F fill:#ffebee,stroke:#c62828,color:#000
```

### 2.3 SFTP 的安全機制

SFTP 主要透過 SSH 提供以下安全機制：

| 安全機制 | 英文名稱 | 說明 |
| --- | --- | --- |
| 機密性 | Confidentiality | 加密傳輸內容，避免資料遭到竊聽 |
| 完整性 | Integrity | 偵測傳輸過程中的資料是否遭到竄改 |
| 身分驗證 | Authentication | 驗證使用者及伺服器的身分 |
| 存取控制 | Access Control | 由伺服器限制使用者可以操作的檔案及目錄 |

```mermaid
flowchart TD
    A["SFTP 安全機制"]

    A --> B["機密性<br/>Confidentiality"]
    A --> C["完整性<br/>Integrity"]
    A --> D["身分驗證<br/>Authentication"]
    A --> E["存取控制<br/>Access Control"]

    B --> B1["傳輸資料加密"]
    C --> C1["偵測資料竄改"]
    D --> D1["密碼或 SSH 金鑰"]
    E --> E1["檔案及目錄權限"]

    style A fill:#e3f2fd,stroke:#1565c0,color:#000
```

需要注意的是，SFTP 主要保護傳輸中的資料（Data in Transit），並不會自動加密儲存在伺服器硬碟上的檔案（Data at Rest）。

---

## 3. SFTP 與 SSH 的關係

理解 SFTP 最重要的一個觀念是：

> SFTP 並不是在 FTP 上增加加密，而是建立在 SSH 之上的另一套檔案傳輸協定。

SSH（Secure Shell）本身是一種安全的遠端通訊協定，可以支援多種不同的用途。

### 3.1 SSH 協定架構

```mermaid
flowchart TD
    subgraph Application["應用功能"]
        A["SSH Shell<br/>遠端指令操作"]
        B["SFTP<br/>遠端檔案管理"]
        C["SCP<br/>遠端檔案複製"]
        D["Port Forwarding<br/>連接埠轉發"]
    end

    A --> E
    B --> E
    C --> E
    D --> E

    E["SSH Protocol<br/>加密、身分驗證、完整性保護"]
    E --> F["TCP<br/>預設 Port 22"]
    F --> G["IP / Network"]

    style B fill:#e8f5e9,stroke:#2e7d32,color:#000
    style E fill:#e3f2fd,stroke:#1565c0,color:#000
```

### 3.2 SSH 與 SFTP 的功能差異

| 技術 | 主要用途 |
| --- | --- |
| SSH Shell | 遠端登入伺服器並執行指令 |
| SFTP | 上傳、下載及管理遠端檔案 |
| SCP | 在不同電腦之間安全複製檔案 |
| SSH Port Forwarding | 透過 SSH 建立連接埠轉發通道 |

例如，使用 SSH 可以登入遠端伺服器：

```bash
ssh user@192.168.1.100
```

使用 SFTP 則可以操作遠端伺服器上的檔案：

```bash
sftp user@192.168.1.100
```

當 Linux 伺服器已經安裝 OpenSSH Server，通常就已經具備提供 SFTP 服務的能力，不需要另外架設 FTP Server。

不過，仍須確認 SFTP 子系統以及使用者權限設定。

---

## 4. SFTP 如何建立連線？

### 4.1 連線循序圖

```mermaid
sequenceDiagram
    autonumber

    participant C as SFTP Client
    participant S as SSH Server
    participant F as File System

    C->>S: 建立 TCP 連線（Port 22）
    C->>S: 交換 SSH 版本及演算法資訊
    S-->>C: 回傳協商資訊與主機金鑰
    Note over C,S: 金鑰交換與伺服器身分驗證
    Note over C,S: 建立 SSH 加密通道

    C->>S: 使用密碼或 SSH 金鑰驗證
    S-->>C: 使用者驗證成功

    C->>S: 請求啟動 SFTP Subsystem
    S-->>C: 啟動 SFTP Session

    C->>S: 發送檔案操作請求
    S->>F: 執行檔案操作
    F-->>S: 回傳檔案或操作結果
    S-->>C: 透過加密通道回傳結果
```

### 4.2 連線流程說明

1. 建立 TCP 連線

   Client 連線至 Server 的 SSH 服務連接埠，預設為 Port 22。

2. 建立 SSH 安全通道

   雙方協商加密演算法並進行金鑰交換，同時由 Client 驗證 Server 的主機金鑰。

3. 使用者身分驗證

   Server 透過密碼或 SSH 金鑰確認 Client 是否為合法使用者。

4. 啟動 SFTP 子系統

   在 SSH 連線中建立 SFTP Session。

5. 操作檔案

   Client 發送上傳、下載、刪除或查詢目錄等請求。

6. 回傳結果

   Server 執行檔案操作，並透過加密通道回傳資料。

### 4.3 加密機制

SSH 通常會結合以下密碼學技術：

| 技術 | 用途 |
| --- | --- |
| 金鑰交換 | 建立雙方共同使用的工作階段金鑰 |
| 非對稱密碼學及數位簽章 | 驗證伺服器或使用者身分 |
| 對稱式加密 | 加密大量實際傳輸資料 |
| MAC 或 AEAD | 提供資料完整性及驗證保護 |

```mermaid
flowchart LR
    A["金鑰交換"] --> B["建立 Session Keys"]
    C["主機金鑰及數位簽章"] --> D["驗證伺服器身分"]

    B --> E["SSH 加密通道"]
    D --> E

    E --> F["對稱式加密"]
    E --> G["資料完整性保護"]

    F --> H["SFTP 資料傳輸"]
    G --> H
```

SSH 金鑰交換與身分驗證所使用的金鑰，並不等同於實際加密檔案傳輸內容的工作階段金鑰。

---

## 5. SFTP 的身分驗證方式

SFTP 常見的身分驗證方式有：

- Password Authentication（密碼驗證）
- Public Key Authentication（公鑰驗證）

### 5.1 Password Authentication

最直覺的方式，如同登入一般網站，需要提供帳號與密碼。

```mermaid
sequenceDiagram
    participant C as SFTP Client
    participant S as SFTP Server

    Note over C,S: 已建立 SSH 加密通道

    C->>S: 傳送帳號及密碼
    S->>S: 驗證使用者帳密

    alt 驗證成功
        S-->>C: Authentication Success
        C->>S: 啟動 SFTP Session
    else 驗證失敗
        S-->>C: Authentication Failed
    end
```

連線範例：

```bash
sftp user@192.168.1.100
```

接著輸入密碼：

```text
user@192.168.1.100's password:
```

優點：

- 設定簡單。
- 容易理解。
- 不需要事先管理 SSH 金鑰。

缺點：

- 可能遭受暴力破解攻擊。
- 存在密碼外洩風險。
- 不適合直接將密碼寫入自動化腳本。
- 需要管理密碼更新及有效期限。

### 5.2 Public Key Authentication

公鑰驗證是企業系統及自動化檔案傳輸較常採用的方式。

使用者會持有一組 SSH Key Pair：

| 金鑰 | 存放位置 | 用途 |
| --- | --- | --- |
| Private Key（私鑰） | Client | 產生數位簽章 |
| Public Key（公鑰） | Server | 驗證數位簽章 |

```mermaid
flowchart LR
    subgraph Client["SFTP Client"]
        A["Private Key<br/>私鑰"]
        B["產生數位簽章"]
        A --> B
    end

    subgraph Server["SFTP Server"]
        C["Public Key<br/>公鑰"]
        D["驗證數位簽章"]
        C --> D
    end

    B -->|"傳送數位簽章"| D

    D --> E{"驗證成功？"}
    E -->|"是"| F["允許登入"]
    E -->|"否"| G["拒絕登入"]

    style A fill:#fff3e0,stroke:#ef6c00,color:#000
    style C fill:#e3f2fd,stroke:#1565c0,color:#000
    style F fill:#e8f5e9,stroke:#2e7d32,color:#000
    style G fill:#ffebee,stroke:#c62828,color:#000
```

### 5.3 公鑰驗證循序圖

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C: 持有 Private Key
    Note over S: 已登錄 Public Key
    Note over C,S: 已建立 SSH 加密通道

    C->>S: 提出公鑰驗證請求
    C->>C: 使用私鑰對驗證資料產生簽章
    C->>S: 傳送公鑰資訊及數位簽章

    S->>S: 確認公鑰是否獲得授權
    S->>S: 使用公鑰驗證數位簽章

    alt 簽章有效且公鑰已獲授權
        S-->>C: Authentication Success
    else 驗證失敗
        S-->>C: Authentication Failed
    end
```

Client 透過私鑰產生數位簽章，Server 使用事先登錄的公鑰驗證簽章，以確認 Client 確實持有對應的私鑰。

整個過程不需要將私鑰傳送給 Server。

### 5.4 建立 SSH 金鑰

產生 Ed25519 SSH 金鑰：

```bash
ssh-keygen -t ed25519
```

預設會產生以下兩個檔案：

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

| 檔案 | 說明 |
| --- | --- |
| id_ed25519 | 私鑰，必須妥善保管 |
| id_ed25519.pub | 公鑰，可以提供給伺服器管理者 |

將公鑰加入遠端伺服器：

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@192.168.1.100
```

伺服器通常會將公鑰儲存在：

```text
~/.ssh/authorized_keys
```

使用私鑰建立 SFTP 連線：

```bash
sftp -i ~/.ssh/id_ed25519 user@192.168.1.100
```

### 5.5 兩種驗證方式比較

| 比較項目 | 密碼驗證 | 公鑰驗證 |
| --- | --- | --- |
| 設定難度 | 低 | 中 |
| 暴力破解風險 | 較高 | 較低 |
| 自動化作業 | 較不適合 | 適合 |
| 憑證管理 | 帳號及密碼 | 公鑰及私鑰 |
| 主要風險 | 密碼外洩 | 私鑰外洩 |
| 企業系統介接 | 可以使用 | 通常較推薦 |

---

## 6. SFTP 實際操作方式

### 6.1 建立連線

```bash
sftp user@192.168.1.100
```

如果使用自訂 Port：

```bash
sftp -P 2222 user@192.168.1.100
```

如果需要指定私鑰：

```bash
sftp -i ~/.ssh/id_ed25519 user@192.168.1.100
```

連線成功後，會進入 SFTP 的互動式指令環境。

```text
Connected to 192.168.1.100.
sftp>
```

### 6.2 本機與遠端檔案系統

```mermaid
flowchart LR
    subgraph Local["本機電腦"]
        A["Local File System"]
        A1["report.csv"]
        A2["document.pdf"]
        A --> A1
        A --> A2
    end

    subgraph Remote["遠端伺服器"]
        B["Remote File System"]
        B1["/upload"]
        B2["/download"]
        B --> B1
        B --> B2
    end

    A1 -->|"put：上傳"| B1
    B2 -->|"get：下載"| A

    style A fill:#e3f2fd,stroke:#1565c0,color:#000
    style B fill:#e8f5e9,stroke:#2e7d32,color:#000
```

### 6.3 常見操作指令

| 指令 | 用途 |
| --- | --- |
| `ls` | 查看遠端檔案 |
| `lls` | 查看本機檔案 |
| `pwd` | 查看遠端目前路徑 |
| `lpwd` | 查看本機目前路徑 |
| `cd` | 切換遠端目錄 |
| `lcd` | 切換本機目錄 |
| `put report.csv` | 上傳檔案 |
| `get report.csv` | 下載檔案 |
| `put -r folder` | 遞迴上傳資料夾 |
| `get -r folder` | 遞迴下載資料夾 |
| `mkdir backup` | 建立遠端資料夾 |
| `rm report.csv` | 刪除遠端檔案 |
| `rmdir backup` | 刪除遠端空資料夾 |
| `rename old.csv new.csv` | 重新命名檔案 |
| `chmod 600 report.csv` | 修改檔案權限 |
| `help` | 查看可用指令 |
| `exit` | 結束連線 |

### 6.4 上傳檔案範例

```bash
sftp user@192.168.1.100

lcd /home/user/documents
cd /upload

put report.csv

exit
```

### 6.5 下載檔案範例

```bash
sftp user@192.168.1.100

lcd /home/user/downloads
cd /reports

get report.csv

exit
```

### 6.6 自動化批次傳輸

建立批次指令檔案 `batch.txt`：

```text
cd /upload
put report.csv
exit
```

執行 SFTP Batch Mode：

```bash
sftp \
  -b batch.txt \
  -i ~/.ssh/id_ed25519 \
  user@192.168.1.100
```

```mermaid
flowchart TD
    A["排程系統<br/>Cron / Scheduler"]
    A --> B["執行批次程式"]
    B --> C["讀取 SFTP Batch File"]
    C --> D["建立 SSH 連線"]
    D --> E["上傳或下載檔案"]
    E --> F{"傳輸成功？"}

    F -->|"成功"| G["記錄成功 Log"]
    F -->|"失敗"| H["記錄錯誤 Log"]
    H --> I["告警或重試機制"]
```

正式環境應妥善管理私鑰、主機金鑰驗證及程式執行權限。

### 6.7 圖形化操作工具

除了使用終端機，也可以透過 GUI 工具操作 SFTP。

| 工具 | 支援平台 | 官方網站 |
| --- | --- | --- |
| WinSCP | Windows | https://winscp.net/ |
| FileZilla | Windows、macOS、Linux | https://filezilla-project.org/ |
| Cyberduck | Windows、macOS | https://cyberduck.io/ |

通常需要設定以下連線資訊：

| 設定項目 | 範例 |
| --- | --- |
| Protocol | SFTP |
| Host | 192.168.1.100 |
| Port | 22 |
| Username | user |
| Authentication | Password 或 Private Key |

---

## 7. FTP、FTPS、SFTP 與 HTTPS 比較

### 7.1 通訊協定架構比較

```mermaid
flowchart TD
    subgraph FTPStack["FTP"]
        A1["FTP"]
        A2["TCP"]
        A1 --> A2
    end

    subgraph FTPSStack["FTPS"]
        B1["FTP"]
        B2["TLS"]
        B3["TCP"]
        B1 --> B2 --> B3
    end

    subgraph SFTPStack["SFTP"]
        C1["SFTP"]
        C2["SSH"]
        C3["TCP"]
        C1 --> C2 --> C3
    end

    subgraph HTTPSStack["HTTPS"]
        D1["HTTP"]
        D2["TLS"]
        D3["TCP"]
        D1 --> D2 --> D3
    end

    style C1 fill:#e8f5e9,stroke:#2e7d32,color:#000
    style C2 fill:#e8f5e9,stroke:#2e7d32,color:#000
```

上圖以常見的 HTTP/1.1 及 HTTP/2 over TLS 架構為例。
HTTP/3 則採用 QUIC over UDP。

### 7.2 功能比較

| 比較項目 | FTP | FTPS | SFTP | HTTPS |
| --- | --- | --- | --- | --- |
| 底層安全機制 | 無 | TLS | SSH | TLS |
| 預設連接埠 | 21 | 21 / 990 | 22 | 443 |
| 傳輸加密 | 否 | 是 | 是 | 是 |
| 帳密驗證 | 支援 | 支援 | 支援 | 視應用而定 |
| 公鑰或憑證驗證 | 無 | TLS 憑證 | SSH 金鑰 | TLS 憑證等 |
| 遠端檔案管理 | 支援 | 支援 | 支援 | 視應用而定 |
| 網路連線管理 | 較複雜 | 較複雜 | 較簡單 | 較簡單 |
| 主要用途 | 傳統檔案交換 | 安全檔案交換 | 安全檔案交換 | 網站、API |

### 7.3 SFTP 與 FTPS 的差異

雖然 SFTP 和 FTPS 都可以進行安全的檔案傳輸，但兩者是完全不同的協定。

- FTPS：在傳統 FTP 協定上加入 TLS 加密機制。
- SFTP：在 SSH 通訊架構上提供檔案操作協定。

FTP 和 FTPS 通常需要分別建立控制連線與資料連線，因此防火牆及 NAT 設定相對複雜。

SFTP 則通常可以透過單一 SSH 連線完成檔案操作及資料傳輸。

```mermaid
flowchart LR
    subgraph FTPS["FTP / FTPS"]
        A1["Client"]
        A2["Server"]

        A1 <-->|"Control Connection"| A2
        A1 <-->|"Data Connection"| A2
    end

    subgraph SFTP["SFTP"]
        B1["Client"]
        B2["Server"]

        B1 <-->|"Single SSH Connection"| B2
    end
```

### 7.4 SFTP 與 HTTPS 的差異

HTTPS 與 SFTP 沒有絕對的安全性高低之分。

兩者主要差異在於：

- 應用場景。
- 身分驗證機制。
- 通訊協定架構。
- 資源操作方式。
- 系統介接設計。

SFTP 適合遠端檔案操作，而 HTTPS 更適合網頁服務、API 呼叫及 Web Application。

---

## 8. SFTP 在銀行及企業系統中的應用

以銀行 IT 系統的角度來看，SFTP 是系統間批次資料交換相當常見的一種介接方式。

例如銀行與保險公司需要每日交換客戶資料、交易紀錄、對帳明細等檔案。

### 8.1 跨機構批次檔案交換架構

```mermaid
flowchart LR
    subgraph Bank["銀行 A"]
        A1["核心業務系統"]
        A2["Batch Scheduler"]
        A3["產生 CSV / XML 檔案"]
        A4["SFTP Client"]

        A1 --> A2 --> A3 --> A4
    end

    subgraph Partner["合作機構 B"]
        B1["SFTP Server"]
        B2["檔案接收目錄"]
        B3["驗證及匯入程式"]
        B4["目標業務系統"]

        B1 --> B2 --> B3 --> B4
    end

    A4 -->|"SSH 加密傳輸"| B1

    style A4 fill:#e3f2fd,stroke:#1565c0,color:#000
    style B1 fill:#e8f5e9,stroke:#2e7d32,color:#000
```

### 8.2 常見應用場景

| 應用場景 | 傳輸內容 |
| --- | --- |
| 銀行跨機構介接 | 清算檔、交易明細、對帳資料 |
| 批次作業（Batch Job） | 每日營業報表、結算檔案 |
| ETL 資料處理 | CSV、XML、固定長度文字檔 |
| 系統整併 | 客戶主檔、會員資料、歷史資料 |
| 備份與災難復原 | 資料庫備份、系統備份 |
| 監理申報 | 依主管機關指定規格產生的申報檔案 |
| 資料倉儲 | Data Warehouse 批次匯入 |
| 跨企業系統整合 | ERP、CRM、金融業務資料 |

### 8.3 完整的企業級檔案交換流程

SFTP 傳輸成功，不代表接收方已成功處理檔案。

因此企業系統通常還需要設計：

- ACK（Acknowledgement）回覆機制。
- 檔案完整性校驗。
- 檔案格式驗證。
- 重送機制。
- 冪等性（Idempotency）。
- 稽核紀錄（Audit Log）。
- 異常告警機制。
- 檔案保存及清除政策。

```mermaid
sequenceDiagram
    autonumber

    participant A as 發送端業務系統
    participant C as SFTP Client
    participant S as SFTP Server
    participant B as 接收端業務系統

    A->>A: 產生批次資料檔
    A->>A: 計算檔案 Checksum
    A->>C: 提交待傳輸檔案

    C->>S: 上傳暫存檔案
    S-->>C: 檔案寫入成功
    C->>S: 重新命名為正式檔名
    S-->>C: 檔案傳輸完成

    B->>S: 讀取正式檔案
    S-->>B: 回傳檔案

    B->>B: 驗證 Checksum
    B->>B: 驗證資料格式
    B->>B: 檢查是否重複處理

    alt 資料驗證成功
        B->>B: 匯入業務系統
        B->>S: 產生 ACK 成功回覆檔
    else 資料驗證失敗
        B->>S: 產生 NACK 或錯誤回覆檔
    end

    C->>S: 下載回覆檔
    S-->>C: 回傳 ACK / NACK
    C-->>A: 回報業務處理結果
```

### 8.4 檔案命名及狀態管理

企業系統通常會定義明確的檔案命名規則，例如：

```text
MEMBER_20261124_001.csv
MEMBER_20261124_001.sha256
MEMBER_20261124_001.ack
MEMBER_20261124_001.nack
```

| 副檔名 | 用途 |
| --- | --- |
| .csv | 實際資料檔案 |
| .tmp | 尚未完成傳輸的暫存檔 |
| .sha256 | 檔案雜湊校驗值 |
| .ack | 成功處理回覆 |
| .nack | 處理失敗回覆 |

上述命名方式屬於企業應用層的介接規格，並不是 SFTP 協定本身的強制標準。

### 8.5 檔案處理生命週期

```mermaid
stateDiagram-v2
    [*] --> Generated
    Generated --> Uploading
    Uploading --> Uploaded: 傳輸完成
    Uploading --> Failed: 傳輸失敗
    Uploaded --> Validating
    Validating --> Processing: 驗證成功
    Validating --> Rejected: 驗證失敗
    Processing --> Completed: 匯入成功
    Processing --> Failed: 匯入失敗
    Failed --> Uploading: 符合重試條件
    Rejected --> [*]
    Completed --> Archived
    Archived --> [*]
```

### 8.6 SFTP 與 REST API 比較

SFTP 與 REST API 並非互相取代的技術，而是兩種不同的系統介接模式。

| 比較項目 | SFTP | REST API |
| --- | --- | --- |
| 交換單位 | 檔案 | Request / Response |
| 常見處理模式 | 批次處理 | 即時處理 |
| 系統耦合程度 | 通常較低 | 視 API 設計而定 |
| 大量歷史資料交換 | 適合 | 可能需要分頁或分批 |
| 即時會員查詢 | 較不適合 | 適合 |
| 每日交易對帳 | 適合 | 亦可實現 |
| 傳輸成功的含義 | 檔案已傳輸 | 依 API 業務語意而定 |
| 錯誤回覆 | 需設計回覆檔或其他機制 | HTTP Status Code 及 Response |
| 身分驗證 | SSH 金鑰或密碼 | Token、OAuth、mTLS 等 |
| 資料格式 | CSV、XML、JSON 等 | JSON、XML 等 |

### 8.7 SFTP 與 REST API 的混合架構

以銀行會員系統整併為例：

```mermaid
flowchart LR
    A["既有會員系統"]
    B["新會員系統"]

    A -->|"REST API<br/>即時會員查詢及更新"| B
    A -->|"SFTP<br/>大量歷史會員資料移轉"| B

    B --> C[("Member Database")]
    B --> D["資料驗證及對帳"]

    style A fill:#e3f2fd,stroke:#1565c0,color:#000
    style B fill:#e8f5e9,stroke:#2e7d32,color:#000
```

REST API 適合即時業務需求，而 SFTP 適合大量歷史資料移轉及定期批次交換。

---

## 10. SFTP 安全性最佳實務

### 10.1 最小權限原則

不應讓所有 SFTP 使用者都具有完整伺服器操作權限。

可以為每一個應用系統建立專用的 SFTP 帳號，並限制其存取目錄。

```mermaid
flowchart TD
    A["SFTP Server"]

    A --> B["System A Account"]
    A --> C["System B Account"]
    A --> D["Backup Account"]

    B --> B1["/sftp/system-a"]
    C --> C1["/sftp/system-b"]
    D --> D1["/sftp/backup"]

    B1 --> B2["Read / Write"]
    C1 --> C2["Read / Write"]
    D1 --> D2["依備份需求授權"]

    style A fill:#e3f2fd,stroke:#1565c0,color:#000
```

### 10.2 安全控制措施

| 安全措施 | 說明 |
| --- | --- |
| SSH Key Authentication | 優先採用公鑰驗證 |
| Disable Password Authentication | 視需求停用密碼登入 |
| Disable Root Login | 禁止直接使用 root 登入 |
| Chroot Jail | 限制使用者可存取的檔案系統範圍 |
| ForceCommand internal-sftp | 限制帳號只能使用 SFTP |
| Disable Port Forwarding | 避免 SFTP 帳號建立不必要的轉發通道 |
| IP Allowlist | 限制允許連線的來源 IP |
| Firewall | 控制網路存取範圍 |
| Fail2ban | 偵測並封鎖異常登入嘗試 |
| Audit Log | 記錄登入及檔案操作事件 |
| Key Rotation | 定期或依事件更新 SSH 金鑰 |
| Host Key Verification | 驗證伺服器身分，降低中間人攻擊風險 |
| Encryption at Rest | 保護儲存在硬碟上的敏感檔案 |

### 10.3 Linux 檔案權限

SFTP 使用者的檔案操作權限，通常仍受 Linux 檔案系統權限及伺服器設定控制。

Linux 常見權限包含：

| 權限 | 英文 | 數值 |
| --- | --- | --- |
| r | Read | 4 |
| w | Write | 2 |
| x | Execute | 1 |

常見權限設定：

| 權限 | Owner | Group | Others |
| --- | --- | --- | --- |
| 600 | rw- | --- | --- |
| 644 | rw- | r-- | r-- |
| 700 | rwx | --- | --- |
| 755 | rwx | r-x | r-x |
| 770 | rwx | rwx | --- |

例如，保護 SSH 私鑰：

```bash
chmod 600 ~/.ssh/id_ed25519
```

設定目錄只有擁有者可以存取：

```bash
chmod 700 /path/to/directory
```

目錄的 Execute 權限代表可以穿越或存取該目錄中的路徑，而不只是執行程式。

### 10.4 建立僅允許 SFTP 的帳號

OpenSSH Server 可以透過 `sshd_config` 限制特定群組的使用者僅能使用 SFTP。

設定檔位置通常為：

```text
/etc/ssh/sshd_config
```

設定範例：

```sshconfig
Match Group sftpusers
    ChrootDirectory /sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
    PermitTTY no
```

上述設定代表：

| 設定 | 功能 |
| --- | --- |
| Match Group | 套用至指定使用者群組 |
| ChrootDirectory | 限制使用者的檔案系統根目錄 |
| ForceCommand internal-sftp | 僅允許使用 SFTP |
| AllowTcpForwarding no | 禁止 TCP Port Forwarding |
| X11Forwarding no | 禁止 X11 Forwarding |
| PermitTTY no | 禁止分配互動式終端機 |

ChrootDirectory 本身及其上層目錄必須符合 OpenSSH 的擁有者與權限要求，通常由 root 擁有，且不得讓一般使用者具有寫入權限。

因此應在 Chroot 目錄下另外建立可寫入的子目錄。

```mermaid
flowchart TD
    A["/sftp<br/>root:root"]
    A --> B["/sftp/user-a<br/>root:root"]
    A --> C["/sftp/user-b<br/>root:root"]

    B --> D["upload<br/>user-a"]
    B --> E["download"]
    C --> F["upload<br/>user-b"]
    C --> G["download"]

    style A fill:#e3f2fd,stroke:#1565c0,color:#000
    style B fill:#e3f2fd,stroke:#1565c0,color:#000
    style C fill:#e3f2fd,stroke:#1565c0,color:#000
    style D fill:#e8f5e9,stroke:#2e7d32,color:#000
    style F fill:#e8f5e9,stroke:#2e7d32,color:#000
```

修改 SSH 設定後，應先驗證設定檔是否正確：

```bash
sudo sshd -t
```

確認無誤後，再依 Linux 發行版重新載入 SSH 服務。

```bash
sudo systemctl reload ssh
```

部分 Linux 發行版的服務名稱為 `sshd`。

修改遠端 SSH 設定時，建議保留既有管理連線，避免因設定錯誤而無法重新登入。

---

## 11. SFTP 的優點與限制

### 11.1 優點

- 提供安全的加密檔案傳輸。
- 支援密碼及 SSH 金鑰驗證。
- 通常只需要單一 TCP 連線。
- 支援完整的遠端檔案操作。
- 容易與批次排程系統整合。
- 適合跨企業及跨機構資料交換。
- 支援大型檔案傳輸。
- 技術成熟，具有廣泛的跨平台支援。

### 11.2 限制

- 不適合所有即時業務查詢場景。
- 不會自動驗證業務資料格式。
- 不保證接收端已成功處理資料。
- 不具備內建的業務 ACK 機制。
- 不具備完整的資料版本控制功能。
- 不具備訊息佇列的消費者管理功能。
- 需要自行設計重送及冪等性機制。
- 不會自動加密儲存在硬碟上的檔案。
- 需要管理帳號、SSH 金鑰及伺服器權限。

---

## 12. 如何選擇系統介接技術？

```mermaid
flowchart TD
    A["系統介接需求"]
    A --> B{"是否需要同步、即時回應？"}

    B -->|"是"| C["REST API / gRPC"]
    B -->|"否"| D{"主要交換的是什麼？"}

    D -->|"大型檔案或批次資料"| E["SFTP / Object Storage"]
    D -->|"事件或訊息"| F["Message Queue / Kafka"]
    D -->|"遠端指令操作"| G["SSH"]

    E --> H{"是否需要遠端檔案管理？"}
    H -->|"是"| I["SFTP"]
    H -->|"否"| J["SFTP 或 Object Storage<br/>依需求評估"]

    style I fill:#e8f5e9,stroke:#2e7d32,color:#000
```

以上為概略的技術選擇方式。實際架構仍需考量資料量、延遲需求、安全規範、維運成本及既有系統限制。

| 技術 | 核心定位 | 典型應用 |
| --- | --- | --- |
| SFTP | 安全檔案交換 | 批次資料、對帳、報表 |
| REST API | 應用系統服務介面 | 即時查詢、交易操作 |
| gRPC | 高效率 RPC 通訊 | 微服務間呼叫 |
| Kafka | 事件串流平台 | 即時事件、資料串流 |
| Message Queue | 非同步訊息傳遞 | 任務排程、系統解耦 |
| Object Storage | 物件儲存服務 | 大型檔案、備份、靜態資源 |
| SSH | 安全遠端通訊 | 遠端管理、Port Forwarding |

---

## 13. 總結

SFTP 的核心價值並不只是加密上傳與下載檔案，而是提供一套成熟、標準化且容易自動化的安全檔案交換機制。

```mermaid
mindmap
    root((SFTP))
        底層協定
            SSH
            TCP
            Port 22
        安全機制
            加密傳輸
            完整性保護
            身分驗證
            存取控制
        身分驗證
            Password
            Public Key
            Private Key
        檔案操作
            Upload
            Download
            Rename
            Delete
            Directory Management
        企業應用
            Batch Job
            ETL
            銀行跨機構介接
            系統整併
            資料備份
        安全管理
            Least Privilege
            Chroot Jail
            Audit Log
            Key Rotation
            Host Key Verification
```

可以透過以下方式記住相關技術：

- SSH：安全地遠端操作電腦。
- SFTP：安全地遠端操作及傳輸檔案。
- SCP：安全地複製檔案。
- HTTPS：安全地進行 HTTP 網路通訊。
- REST API：讓不同應用系統依照定義好的介面交換資料。
- Kafka：提供分散式事件串流及資料傳遞能力。

即使 REST API、Kafka、Object Storage 等系統介接技術已經相當普及，SFTP 仍然在銀行、金融機構及大型企業的資訊架構中占有重要地位。

---

## 14. 延伸閱讀

- OpenSSH 官方網站：https://www.openssh.com/
- OpenSSH SFTP Manual：https://man.openbsd.org/sftp
- OpenSSH Server Configuration：https://man.openbsd.org/sshd_config
- SSH Transport Layer Protocol（RFC 4253）：https://www.rfc-editor.org/rfc/rfc4253
- SSH Authentication Protocol（RFC 4252）：https://www.rfc-editor.org/rfc/rfc4252
- SSH Connection Protocol（RFC 4254）：https://www.rfc-editor.org/rfc/rfc4254
- Cloudflare Zero Trust Documentation：https://developers.cloudflare.com/cloudflare-one/
- Coolify Documentation：https://coolify.io/docs/
- Mermaid Documentation：https://mermaid.js.org/

---

**Tags:** #SFTP #SSH #Network #CyberSecurity #SystemIntegration #BankingIT #Coolify #Cloudflare #BatchProcessing #KnowledgeManagement