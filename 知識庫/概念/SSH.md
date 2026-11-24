---
title: "SSH"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "後端"
aliases:
  - Secure Shell
  - SSH Protocol
tags:
  - concept
  - security
  - network
  - protocol
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> SSH（Secure Shell）是一種建立在 TCP（預設 Port 22）之上的加密網路通訊協定，用於在不安全的網路中提供安全的遠端登入、指令執行、檔案傳輸（SFTP/SCP）與連接埠轉發通道。

## 核心機制與特徵
- **三層協定架構（RFC 4251–4254）**：由 Transport Layer（主機金鑰驗證、金鑰交換、對稱加密與完整性保護）、User Authentication Layer（密碼或公鑰驗證）與 Connection Layer（多工通道，支援 Shell、SFTP Subsystem、Port Forwarding）組成。
- **密碼學組合**：透過金鑰交換協商工作階段金鑰（Session Keys），以非對稱密碼學驗證主機與使用者身分，再以對稱式加密與 MAC/AEAD 保護實際傳輸資料的機密性與完整性。
- **常見應用**：遠端終端機管理（`ssh`）、安全檔案傳輸（[[知識庫/後端/SFTP|SFTP]]、`scp`）、SSH Tunneling / Port Forwarding、Git over SSH。

## 常見對比與誤區
- **與相近概念差異**：SSH 是底層安全通訊協定，而 [[知識庫/後端/SFTP|SFTP]] 與 SCP 則是運行於 SSH 之上的檔案傳輸功能；TLS/HTTPS 則是透過憑證鏈（CA）驗證伺服器，SSH 則常見透過主機金鑰指紋（`known_hosts`）驗證。
- **常見誤區**：誤以為 SFTP 與 SSH 是兩套完全獨立的服務——在 OpenSSH 架構下，只要啟動 `sshd` 並開啟 SFTP Subsystem 即可提供 SFTP 服務，且若未透過 `ForceCommand internal-sftp` 與 `PermitTTY no` 限制，擁有 SSH 帳號的使用者預設也可能取得遠端 Shell 權限。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：網路安全通訊協定（TCP/IP 應用層）
- **下層／相關技術（包含／延伸）**：[[知識庫/後端/SFTP|SFTP]]、[[Public Key Authentication]]、[[Chroot Jail]]

## 參考來源
- [RFC 4253 - The Secure Shell (SSH) Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253)
- [OpenSSH Official Site](https://www.openssh.com/)
