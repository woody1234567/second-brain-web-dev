---
title: "Chroot Jail"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "後端"
aliases:
  - chroot
  - ChrootDirectory
  - 根目錄隔離
tags:
  - concept
  - security
  - linux
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Chroot Jail（`change root` 隔離環境）是一種在類 Unix 系統中將特定程序或使用者的視角根目錄（`/`）鎖定至指定資料夾的機制，使其無法存取該目錄以外的檔案系統路徑。

## 核心機制與特徵
- **最小權限與路徑隔離**：在 [[知識庫/後端/SFTP|SFTP]] 等服務中，可將外部廠商或特定系統帳號限制在專屬目錄（如 `/sftp/%u`），防止使用者瀏覽 `/etc`、`/var` 或其他租戶資料。
- **OpenSSH 嚴格權限要求**：`sshd_config` 的 `ChrootDirectory` 規定該目錄及其所有上層父目錄都必須由 `root` 擁有，且不可讓任何其他使用者或群組擁有寫入權限；因此可寫入的目錄（如 `upload/`）必須建立在 Chroot 目錄底下的子目錄。
- **搭配 `internal-sftp`**：在 `sshd_config` 中搭配 `ForceCommand internal-sftp` 可由 SSH 程序內部直接處理 SFTP，無需在 Chroot 目錄內額外複製 `/bin`、`/lib` 等執行檔或共享函式庫。

## 常見對比與誤區
- **與相近概念差異**：Chroot 僅改變檔案系統的根目錄視角，**並不等同於完整的容器或虛擬機隔離**（不隔離網路、程序樹或核心資源，具備 root 權限的程序仍可能逃逸）。
- **常見誤區**：在 OpenSSH 中誤將 `ChrootDirectory` 的擁有者直接設為 SFTP 使用者本人，導致連線時被 `sshd` 基於安全檢查直接拒絕登入；正確做法是保持 `ChrootDirectory` 為 `root:root`（如 `755`），僅將內部子目錄授權給該使用者。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：存取控制（Access Control）、系統隔離技術
- **下層／相關技術（包含／延伸）**：[[知識庫/後端/SFTP|SFTP]]、[[SSH]]

## 參考來源
- [OpenBSD sshd_config(5) - ChrootDirectory](https://man.openbsd.org/sshd_config)
