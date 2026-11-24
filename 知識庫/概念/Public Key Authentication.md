---
title: "Public Key Authentication"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "後端"
aliases:
  - 公鑰驗證
  - SSH Key Authentication
  - 非對稱金鑰驗證
tags:
  - concept
  - security
  - authentication
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Public Key Authentication（公鑰驗證）是一種基於非對稱密碼學的身分驗證機制，由 Client 持有私鑰（Private Key）產生數位簽章，Server 則使用預先登錄的公鑰（Public Key）驗證簽章，無需在網路上傳送私鑰或密碼。

## 核心機制與特徵
- **金鑰配對（Key Pair）**：包含需嚴格保密的私鑰（如 `~/.ssh/id_ed25519`，權限通常設為 `600`）與可公開分發的公鑰（如 `~/.ssh/id_ed25519.pub`）。
- **驗證流程**：Client 向 Server 發起驗證請求並以私鑰對會話資料簽章；Server 檢查公鑰是否位於授權清單（如 `~/.ssh/authorized_keys`）中，再以該公鑰驗章。
- **自動化友善**：適合用於 CI/CD、排程批次傳輸（如 `sftp -b`）與跨系統服務介接，大幅降低暴力破解與明文密碼寫死在腳本中的風險。

## 常見對比與誤區
- **與相近概念差異**：相較於密碼驗證（Password Authentication），公鑰驗證不依賴人類記憶的高熵密碼，也較難被字典攻擊破解；與 TLS mTLS 相比，SSH 公鑰驗證通常直接管理公鑰指紋或 `authorized_keys`，不強制依賴 CA 憑證鏈。
- **常見誤區**：誤以為公鑰驗證會在連線時把「私鑰」傳給伺服器比對；事實上私鑰永遠只留在 Client 端本地，網路上傳輸的僅是公開資訊與數位簽章。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：身分驗證（Authentication）
- **下層／相關技術（包含／延伸）**：[[SSH]]、[[知識庫/後端/SFTP|SFTP]]

## 參考來源
- [RFC 4252 - SSH Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252)
- [OpenBSD ssh-keygen(1) Manual](https://man.openbsd.org/ssh-keygen)
