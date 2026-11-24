---
title: "SFTP（SSH File Transfer Protocol）"
created: "2026-11-24"
updated: "2026-11-24"
type: knowledge
domain: "後端"
source: "原始資料/SFTP 介紹.md"
status: processed
verification: verified
confidence: high
tags:
  - backend
  - security
  - network
  - protocol
  - system-integration
aliases:
  - SSH File Transfer Protocol
  - SFTP
---

> [!abstract] 核心摘要
> SFTP（SSH File Transfer Protocol）是建立在 [[SSH]] 安全通道之上的檔案傳輸與遠端檔案管理協定，預設使用 TCP Port 22，透過單一連線同時完成身分驗證、指令操作與加密傳輸。相較於傳統 FTP（明文）與 [[FTPS]]（FTP over TLS，需分離控制與資料連線），SFTP 更容易穿越防火牆與 NAT，在金融、企業批次資料交換與跨系統介接中廣泛應用，但本身不負責硬碟靜態加密（Data at Rest）與業務層 ACK／[[Idempotency]]。

## 關鍵重點
- **協定本質**：SFTP 並非「FTP 加上加密」，而是透過 [[SSH]] Subsystem 執行的獨立檔案傳輸協定，預設與 SSH 共用 TCP Port 22 並僅需單一連線。
- **安全邊界**：SSH 提供傳輸層的機密性（對稱式加密）、完整性（MAC / AEAD）、身分驗證與伺服器主機金鑰驗證，但**不會自動加密伺服器硬碟上的檔案（Data at Rest）**。
- **驗證方式**：支援密碼驗證與 [[Public Key Authentication]]（推薦用於自動化與企業介接），使用 `-b` 批次模式時必須搭配非互動式驗證（如 SSH 金鑰）。
- **伺服器隔離實務**：透過 OpenSSH `sshd_config` 的 `Match Group`、`ForceCommand internal-sftp` 與 `ChrootDirectory` 可建立僅限 SFTP 的 [[Chroot Jail]]；其中 `ChrootDirectory` 及其上層目錄必須由 `root` 擁有且不可被其他使用者或群組寫入。
- **企業介接定位**：SFTP 適合大量、非即時的批次檔案交換（報表、對帳、ETL），常與 REST API（即時查詢）互補；業務層仍需自行設計 Checksum、暫存檔改名（`.tmp` → 正式檔名）、ACK/NACK 與 [[Idempotency]] 機制。

## 詳細內容

### 1. SFTP 架構與連線流程
SFTP 採用 Client-Server 架構，當 Linux 伺服器安裝 OpenSSH Server 時通常已內建支援（無需額外架設 FTP Server）。

```mermaid
sequenceDiagram
    autonumber
    participant C as SFTP Client
    participant S as SSH Server
    participant F as File System

    C->>S: 建立 TCP 連線（預設 Port 22）
    C->>S: 協商 SSH 版本與演算法、交換金鑰
    S-->>C: 回傳主機金鑰與協商資訊
    Note over C,S: 驗證伺服器身分並建立 SSH 加密通道

    C->>S: 使用者身分驗證（密碼或 SSH 公鑰）
    S-->>C: 驗證成功

    C->>S: 請求啟動 SFTP Subsystem
    S-->>C: 啟動 SFTP Session

    C->>S: 發送檔案操作請求（put / get / ls / rename 等）
    S->>F: 執行檔案系統操作
    F-->>S: 回傳結果
    S-->>C: 透過加密通道回傳
```

> [!info] 查證狀態：verified
> 已核實 OpenBSD `sftp(1)`、`sshd_config(5)` 官方手冊與 RFC 4252/4253/4254（SSH 協定族）。需注意 SFTP 本身並未成為正式 IETF RFC 標準，主流實作（如 OpenSSH）皆採用 IETF SecSH Internet-Draft（`draft-ietf-secsh-filexfer` v3）。

### 2. 身分驗證機制比較

| 比較項目 | 密碼驗證（Password） | 公鑰驗證（[[Public Key Authentication]]） |
| --- | --- | --- |
| 設定難度 | 低 | 中 |
| 暴力破解風險 | 較高 | 較低 |
| 自動化批次作業 | 不適合（需寫入密碼或依賴額外工具） | 適合（搭配無密碼保護或安全託管的私鑰） |
| 憑證管理 | 帳號與密碼 | Client 持有 Private Key；Server 登錄 `~/.ssh/authorized_keys` |
| 主要風險 | 密碼外洩 | 私鑰外洩（建議設 `chmod 600`） |

### 3. FTP、FTPS、SFTP 與 HTTPS 比較

| 比較項目 | FTP | [[FTPS]] | SFTP | HTTPS |
| --- | --- | --- | --- | --- |
| 底層安全機制 | 無（明文） | TLS | [[SSH]] | TLS |
| 預設連接埠 | 21 | 21（Explicit）/ 990（Implicit） | 22 | 443 |
| 連線數量與穿透性 | 控制＋資料雙連線（防火牆設定複雜） | 控制＋資料雙連線（防火牆設定複雜） | 單一連線（易於 NAT / 防火牆管理） | 單一連線（HTTP/3 改用 QUIC over UDP） |
| 驗證方式 | 帳密 | 帳密 / TLS 憑證 | 帳密 / SSH 金鑰 | Token / OAuth / mTLS 等 |
| 典型應用 | 傳統內網檔案交換（不建議） | 合規要求下的安全檔案交換 | 安全檔案交換、批次作業 | Web 服務、即時 REST API |

### 4. 企業級系統介接設計要點
SFTP 僅保證「檔案安全送達伺服器目錄」，不代表接收端業務系統已成功驗證或匯入資料，因此企業介接（如銀行對帳、ETL、跨機構資料交換）通常會搭配以下機制：
1. **原子化寫入避免讀到半成品**：Client 先上傳 `.tmp` 暫存檔，寫入完成後再透過 `rename` 改為正式檔名，避免接收端輪詢到未寫完的檔案。
2. **完整性與去重**：隨檔附帶 `.sha256` 校驗檔，接收端驗證 Checksum 與格式後，依檔名或流水號確保處理的 [[Idempotency]]（避免重送造成重複入帳或重複匯入）。
3. **業務層回覆**：由接收端產生 `.ack` / `.nack` 回覆檔供發送端確認結果，並搭配 Audit Log 與告警機制。
4. **與 REST API 混合架構**：即時查詢、狀態更新走 REST API / gRPC；大量歷史資料移轉與每日批次對帳走 SFTP。

## 範例與實作細節

### 常見 SFTP CLI 操作與批次模式
```bash
# 產生 Ed25519 SSH 金鑰並部署公鑰
ssh-keygen -t ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@192.168.1.100

# 連線（-P 指定自訂 Port，-i 指定私鑰）
sftp -P 2222 -i ~/.ssh/id_ed25519 user@192.168.1.100

# 互動式常用指令：ls / lls / cd / lcd / put [-r] / get [-r] / rename / rm / chmod
# 批次模式（-b 讀取指令檔，必須搭配非互動式驗證）
sftp -b batch.txt -i ~/.ssh/id_ed25519 user@192.168.1.100
```

### OpenSSH 限制僅允許 SFTP 的 Chroot 設定
於 `/etc/ssh/sshd_config` 中設定群組隔離，搭配 `internal-sftp` 即可在不額外複製系統函式庫的情況下啟用 [[Chroot Jail]]：

```sshconfig
Match Group sftpusers
    ChrootDirectory /sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
    PermitTTY no
```

```bash
# Chroot 目錄（如 /sftp 與 /sftp/user-a）須為 root:root 擁有且不可讓群組/其他人寫入
# 可寫入的子目錄（如 /sftp/user-a/upload）再授權給對應使用者
sudo sshd -t && sudo systemctl reload ssh
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - **已確認**：
>   - `sftp(1)` 參數 `-P port`、`-b batchfile`、`-i identity_file` 及互動指令 `put [-r]`、`get [-r]` 與 OpenBSD 官方手冊一致。
>   - `sshd_config(5)` 指令 `ChrootDirectory`（須全程由 `root` 擁有且不可被其他使用者/群組寫入）、`ForceCommand internal-sftp`（內建 SFTP 模組，chroot 時無需額外支援檔案）、`AllowTcpForwarding no`、`X11Forwarding no`、`PermitTTY no` 與官方手冊一致。
>   - SFTP 為單一 SSH 連線（預設 TCP 22），與 FTP/FTPS 分離控制與資料連線之架構差異明確。
> - **待查證 / 疑點**：無（已排除原稿未解釋的無關標籤 `#Coolify`、`#Cloudflare`）。
> - **已修正錯誤 / 版本差異**：原稿章節編號由 `## 8` 跳至 `## 10`，已重新整理為原子化結構；並補充說明 SFTP 協定實務上依循 IETF Internet-Draft v3 而非正式 RFC。

## 關聯筆記
- [[SSH]]
- [[FTPS]]
- [[Public Key Authentication]]
- [[Chroot Jail]]
- [[Idempotency]]

## 參考來源
- [OpenBSD sftp(1) Manual](https://man.openbsd.org/sftp)
- [OpenBSD sshd_config(5) Manual](https://man.openbsd.org/sshd_config)
- [RFC 4252 - SSH Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252)
- [RFC 4253 - SSH Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253)
- [RFC 4254 - SSH Connection Protocol](https://www.rfc-editor.org/rfc/rfc4254)
