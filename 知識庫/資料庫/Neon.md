---
title: Neon Serverless PostgreSQL
created: 2026-11-20
updated: 2026-11-20
type: knowledge
domain: 資料庫
source: 個人紀錄
status: processed
verification: verified
confidence: high
tags:
  - database
  - postgresql
  - serverless
  - neon
  - edge
aliases:
  - Neon
  - Neon Postgres
---

> [!abstract] 核心摘要
> Neon 是專為雲端與 Serverless 架構設計的開源 Serverless PostgreSQL 服務，透過「運算與儲存分離」架構實現秒級 [[Copy-on-Write|Copy-on-Write]] 資料庫分支、閒置 [[Scale to Zero]] 與自動彈性擴展，並提供支援 HTTP / WebSockets 的 `@neondatabase/serverless` 驅動程式以解決 Edge 環境的連線限制。

## 關鍵重點
- **運算與儲存分離**：將無狀態 Postgres 運算節點（Stateless Compute）與分散式儲存層（Safekeepers + Pageservers + 物件儲存）解耦，兩者可獨立擴展。
- **秒級資料庫分支（Database Branching）**：底層採用 [[Copy-on-Write]] 機制，可在幾秒內建立包含 Schema 與資料的獨立分支，幾乎不佔用額外儲存空間。
- **閒置縮減至零（[[Scale to Zero]]）**：預設無連線請求達 5 分鐘後自動暫停運算資源，僅計儲存費用；新請求進入時約 300～500 毫秒內冷啟動喚醒。
- **Edge 與 Serverless 友善**：`@neondatabase/serverless` 透過 HTTP（`neon()`）或 WebSockets（`Pool` / `Client`）執行查詢，避開傳統 TCP 連線數耗盡與 Edge Runtime 限制。
- **時間點還原（[[Point-in-Time Recovery|PITR]]）**：因持續保留 WAL 與不可變歷史分層，可隨時還原至過去特定時間點或從歷史時間點切出新分支除錯。

## 詳細內容

### 核心架構：運算與儲存分離（Separation of Compute and Storage）
傳統託管資料庫（如 AWS RDS、Cloud SQL）將運算與本機磁碟綁定；Neon 則將 PostgreSQL 拆解為三個協作層級：

1. **無狀態運算層（Stateless Compute）**
   - 經過修改的標準 PostgreSQL 執行個體，負責處理 SQL 查詢解析與交易執行，不在本機磁碟保存持久狀態。
   - 支援依據 CPU 與記憶體負載動態調整規格（Autoscaling），或在閒置時直接暫停而不遺失資料。
2. **分散式儲存引擎（Neon Storage Engine）**
   - **Safekeepers（WAL 可靠性服務）**：透過類 Paxos 共識協定跨可用區（AZ）接收並持久化儲存運算節點串流過來的 Write-Ahead Log（WAL），確保交易寫入的持久性。
   - **Pageservers（分頁快取與索引引擎）**：運行於高效能 SSD 上，負責消化來自 Safekeepers 的 WAL、建立頁面歷史索引，並在運算節點快取未命中時即時重組並回傳資料頁（Data Pages）。
3. **雲端物件儲存（Cloud Object Storage）**
   - Pageservers 會定期將不可變的歷史資料分層（如基礎備份與較舊的壓縮層）卸載至低成本物件儲存（如 AWS S3），實現無本機磁碟上限的長期持久化儲存。

### 主要特色功能
- **Database Branching（資料庫分支）**：如同 Git 分支般建立獨立的資料庫環境，採用 [[Copy-on-Write]] 作為中繼資料操作（Metadata Operation），適合 CI/CD 測試、PR 預覽環境與 Schema Migration 驗證。
- **[[Scale to Zero]]**：Free 與 Launch 方案預設閒置 **5 分鐘**（300 秒）後暫停運算節點，冷啟動喚醒時間通常為 **300～500 毫秒**（Scale 等級以上付費方案可調整逾時或停用此功能）。
- **Autoscaling（自動彈性擴展）**：依即時負載自動調整 vCPU 與 RAM 上下限，無需手動停機升級。
- **[[Point-in-Time Recovery|PITR]]（時間點還原）**：支援從過去任意時間點還原或建立分支以排查問題。

### 定位比較：Neon vs. Supabase vs. 傳統託管

| 比較維度 | Neon | Supabase | 傳統託管（AWS RDS / Cloud SQL） |
| --- | --- | --- | --- |
| **核心定位** | 純粹的 Serverless Postgres 引擎 | 開源 BaaS（含 Auth、Storage、Realtime 等） | 傳統企業級穩定型關聯式資料庫 |
| **[[Scale to Zero]]** | 支援（閒置完全停止運算計費） | 免費版閒置會暫停，付費版為常駐運算 | 不支援（通常需 24/7 持續計費） |
| **資料庫分支** | 原生儲存層支援（[[Copy-on-Write]]，秒級建立且含資料） | 支援（底層建立獨立專案執行個體，預設僅含 Schema 不含正式資料） | 需透過 Snapshot 還原，耗時且成本較高 |
| **雲端託管基礎** | 僅支援 **AWS** 多區域託管（Azure 區域已於 2026 年停用） | 託管於 AWS 或可自行 Self-host | 綁定單一雲端供應商 |

### 生態系整合
Neon 與現代全端框架及 ORM（如 Next.js、Nuxt、Drizzle ORM、Prisma）整合度高。透過官方 **Vercel 整合**（包含 Vercel-Managed 與 Neon-Managed 兩種模式），每次 Git Pull Request 建立 Preview Deployment 時，可自動對應建立一個獨立的 Neon 資料庫分支並自動注入 `DATABASE_URL` 等環境變數，便於隔離測試 Migration。

## 範例與實作細節

在 Edge Runtime（如 Cloudflare Workers、Vercel Edge Functions）中使用 `@neondatabase/serverless`：

```ts
// 1. HTTP 模式：適合單次查詢與無狀態 Edge Function（單次往返延遲最低）
import { neon } from '@neondatabase/serverless';

const sql = neon(process.env.DATABASE_URL!);

export default async function handler() {
  const posts = await sql`SELECT id, title FROM posts LIMIT 10`;
  return Response.json(posts);
}
```

```ts
// 2. WebSocket 模式：適合需要互動式交易（Transaction）或相容 node-postgres (pg) 的場景
import { Pool } from '@neondatabase/serverless';

const pool = new Pool({ connectionString: process.env.DATABASE_URL });

export default async function handler() {
  const client = await pool.connect();
  try {
    const { rows } = await client.query('SELECT id, email FROM users');
    return Response.json(rows);
  } finally {
    client.release();
  }
}
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - ✅ **已確認**：
>   - Neon 採運算與儲存分離架構（Stateless Compute、Safekeepers 負責 WAL 共識、Pageservers 負責 SSD 頁面快取與索引、S3 物件儲存負責歷史冷資料分層）。
>   - Scale to Zero 預設閒置時間為 5 分鐘（300 秒），冷啟動喚醒時間約 300～500 毫秒。
>   - `@neondatabase/serverless` 同時支援 HTTP（`neon()`）與 WebSockets（`Pool` / `Client`），可於不支援原始 TCP Socket 的 Edge 環境執行。
>   - Vercel 官方整合支援為每個 PR Preview 自動建立 Neon 分支與環境變數注入。
>   - Supabase Branching 底層會建立獨立專案執行個體且預設不包含正式環境資料，與 Neon 的儲存層 Copy-on-Write 機制不同。
> - ⚠️ **待查證 / 疑點**：無
> - 🔧 **已修正錯誤 / 版本差異**：
>   - **雲端供應商支援修正**：原始筆記提及「多雲託管（AWS / Azure）」，經查證 Neon 的 Azure 區域（曾為預覽整合）已於 2026 年停用（2026 年 4 月停止建立新 Azure 專案），目前官方僅支援 **AWS** 託管區域。
>   - **Pageservers 職責補充**：原始筆記將 Pageservers 簡稱為「儲存冷資料」，實際上 Pageservers 運行於高效能 SSD 上負責處理 WAL 索引與熱／溫資料頁供應，真正用於長期低成本冷資料歸檔的是底層的雲端物件儲存（AWS S3）。

## 關聯筆記
- [[Copy-on-Write]]
- [[Scale to Zero]]
- [[Point-in-Time Recovery]]

## 參考來源
- Neon Official Documentation - Architecture (`/docs/introduction/architecture-overview`)
- Neon Official Documentation - Compute lifecycle & Scale to Zero (`/docs/introduction/scale-to-zero`)
- Neon Official Documentation - Serverless driver (`@neondatabase/serverless`)
- Neon Official Documentation - Regions & Vercel Integration
- Supabase Official Documentation - Branching
