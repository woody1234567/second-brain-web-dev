---
title: "Idempotency"
created: "2026-11-24"
updated: "2026-11-24"
type: concept
domain: "全端/通用"
aliases:
  - 冪等性
  - 冪等
tags:
  - concept
  - architecture
  - backend
  - api
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Idempotency（冪等性）是指同一個操作或請求無論被執行一次還是重複執行多次，對系統狀態產生的最終結果都保持一致，不會引發重複扣款、重複寫入等副作用。

## 核心機制與特徵
- **重試安全（Retry Safety）**：在分散式系統、網路呼叫或批次檔案傳輸中，逾時或斷線會觸發重送機制；具備冪等性的接收端能安全消化重複請求或重複檔案。
- **常見實作策略**：
  - **唯一識別鍵（Idempotency Key）**：為每筆交易或請求附上唯一 ID，伺服器記錄已處理狀態並直接回傳先前的結果。
  - **檔案去重與狀態機**：在 [[知識庫/後端/SFTP|SFTP]] 批次交換中，透過檔案名稱流水號、內容雜湊（Checksum）與已處理紀錄表避免同一份對帳檔被重複匯入。
  - **HTTP 方法語意**：依 HTTP 規範，`GET`、`PUT`、`DELETE` 設計上應具冪等性，而 `POST` 預設不具冪等性（需額外透過 Idempotency Key 保證）。

## 常見對比與誤區
- **與相近概念差異**：冪等性強調「多次執行結果相同」，不同於「只執行一次（Exactly-once delivery）」——網路傳輸層通常只能保證 At-least-once（至少送達一次），正是透過接收端的冪等性才能達成邏輯上的 Exactly-once 效果。
- **常見誤區**：誤以為底層傳輸協定（如 SFTP 或 TCP）成功回傳就不會發生重複處理；實務上若在傳輸完成後、更新狀態前發生斷線或排程重跑，仍可能觸發重送，因此冪等性必須在業務應用層實作。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：分散式系統設計、系統可靠性工程
- **下層／相關技術（包含／延伸）**：[[知識庫/後端/SFTP|SFTP]]

## 參考來源
- [MDN Web Docs - Idempotent](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)
