---
title: "FTPS"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "後端"
aliases:
  - FTP over TLS
  - FTP over SSL
  - FTP-SSL
tags:
  - concept
  - network
  - protocol
  - security
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> FTPS（FTP over TLS/SSL）是在傳統 FTP 協定之上加入 TLS 加密層的檔案傳輸協定，用來解決傳統 FTP 明文傳輸帳號密碼與檔案內容的安全風險。

## 核心機制與特徵
- **兩種連線模式**：
  - **Explicit FTPS（FTPES）**：預設使用 Port 21，Client 先建立一般 FTP 連線後再發出 `AUTH TLS` 指令升級為加密通道。
  - **Implicit FTPS**：預設使用 Port 990，從連線建立起即強制使用 TLS 握手。
- **雙連線架構**：沿用傳統 FTP 設計，將「控制連線（Control Connection）」與「資料連線（Data Connection）」分離（支援 Active / Passive 模式）。
- **憑證驗證**：採用與 HTTPS 相同的 X.509 TLS 憑證機制驗證伺服器身分。

## 常見對比與誤區
- **與相近概念差異**：FTPS 與 [[知識庫/後端/SFTP|SFTP]] 皆可加密傳輸檔案，但底層完全不同——FTPS 是「FTP + TLS」，需處理被動埠範圍（Passive Ports）與雙連線，穿越防火牆與 NAT 較繁瑣；SFTP 則是「建立在 [[SSH]] 上的協定」，僅需單一 TCP Port 22 連線。
- **常見誤區**：常有人將名稱相近的 FTPS 與 SFTP 混淆，甚至誤以為兩者互通；實際上 FTPS Client 無法連線至 SFTP Server，反之亦然。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：檔案傳輸協定
- **下層／相關技術（包含／延伸）**：[[知識庫/後端/SFTP|SFTP]]

## 參考來源
- [RFC 4217 - Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217)
