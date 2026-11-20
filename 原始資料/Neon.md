**Neon** 是一個專為現代雲端應用與 Serverless 架構設計的 **Serverless PostgreSQL** 資料庫服務（與傳統將運算與儲存綁死的 RDS 或 Cloud SQL 不同）。

  

### 核心架構：運算與儲存分離 (Separation of Compute and Storage)

Neon 將 PostgreSQL 的架構拆解為兩個獨立層級，這是它所有特色功能的基礎：

  

1. **無狀態運算節點 (Stateless Compute)：** 負責處理 SQL 查詢的 Postgres 執行個體，可根據負載自動擴展（Autoscaling）或休眠。
    
2. **多租戶分散式儲存 (Distributed Storage)：** 結合了負責寫入日誌（WAL）的 **Safekeepers** 與儲存冷資料的 **Pageservers**，底層透過雲端物件儲存（如 AWS S3）實現高持久性與低成本。
    

### 主要特色功能

- **Database Branching（資料庫分支）：**
    
    - 類似 Git 的概念，可以在幾秒鐘內為資料庫建立獨立的「分支」（包含 Schema 與資料）。
        
    - 採用 **Copy-on-Write（寫時複製）** 技術，建立分支幾乎不佔用額外儲存空間，也不需要等待漫長的資料複製。
        
    - 非常適合用於 CI/CD 自動化測試、PR 預覽環境（Preview Environments）或安全地測試 Schema Migration。
        
- **Scale to Zero（閒置自動縮減至零）：**
    
    - 當資料庫在一段時間內（預設 5 分鐘）沒有任何連線請求時，運算資源會自動暫停，此時僅收取極低的儲存費用。
        
    - 當有新的請求進來時，運算節點會在幾百毫秒內「冷啟動」喚醒，對於開發測試環境或流量波動大的 Side Project 極具成本優勢。
        
- **Autoscaling（自動彈性擴展）：**
    
    - 根據即時的 CPU 與記憶體需求動態調整運算規格（vCPU / RAM），無需手動停機升級或預先購買過剩的硬體資源。
        
- **Point-in-Time Recovery (PITR)（時間點還原）：**
    
    - 因為底層持續保留變更歷史紀錄，你可以隨時將資料庫還原到過去某個精確的時間點，或直接從過去的時間點切出一個新分支來排查錯誤。
        
- **無伺服器驅動程式 (@neondatabase/serverless)：**
    
    - 專為 Edge Functions（如 Cloudflare Workers、Vercel Edge）設計，透過 HTTP 或 WebSockets 進行查詢，解決傳統 TCP 連線在 Serverless 環境下的連線數耗盡（Connection Exhaustion）問題。
        

### 適用場景與定位比較

|**比較維度**|**Neon**|**Supabase**|**傳統託管 (AWS RDS / Cloud SQL)**|
|---|---|---|---|
|**核心定位**|純粹的 Serverless Postgres 引擎|開源 BaaS（包含 Auth、Storage、Realtime）|傳統企業級穩定型關聯式資料庫|
|**Scale to Zero**|支援（閒置完全停止運算計費）|免費版會暫停，付費版為常駐運算|不支援（通常需 24/7 持續計費）|
|**資料庫分支**|原生底層支援（秒級建立、低成本）|支援（底層需啟動獨立執行個體）|需透過 Snapshot 還原，耗時且成本高|
|**部署模式**|多雲託管（AWS / Azure）|託管或可自行 Self-host|綁定單一雲端供應商|

### 生態系整合

Neon 與現代前端及全端框架（如 **Next.js、Nuxt、Vercel、Drizzle ORM、Prisma**）有極高的整合度。例如在 Vercel 上部署專案時，可以透過官方整合讓每一個 Git Pull Request 自動對應到一個獨立的 Neon 資料庫分支。