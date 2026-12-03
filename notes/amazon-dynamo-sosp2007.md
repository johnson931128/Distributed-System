# Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007 論文精讀與翻譯筆記)

本筆記依原論文章節順序整理並翻譯 *Dynamo: Amazon's Highly Available Key-value Store* (Giuseppe DeCandia et al., Amazon.com, SOSP '07, October 2007, 原始檔案位於 [reference/amazon-dynamo-sosp2007.pdf](../reference/amazon-dynamo-sosp2007.pdf)). 內容以易讀性與完整技術推演為優先, 保留關鍵英文專有名詞與原始圖表, 略過冗長的歷史致謝與背景鋪陳; 凡論文涉及本課程既有概念者, 均於詞彙旁附上對應章節筆記或 [全課程名詞大全](glossary.md) 的傳送連結, 並於原論文未附圖的關鍵機制補繪流程與拓樸圖解.

---

## Abstract (摘要)

在大規模環境下維持系統可靠性 (Reliability) 是全球最大電商平台之一 Amazon.com 面臨的核心挑戰; 即便是極短暫的服務中斷 (Outage), 也會造成重大財務損失並傷害顧客信任. Amazon.com 的基礎設施由遍布全球多座資料中心 (Data Centers) 的數萬台伺服器與網路元件構成. 在此規模下, 大小軟硬體元件隨時都在持續發生故障, 因此 **如何在元件故障下管理持久化狀態 (Persistent State)**, 直接決定了軟體系統的可靠性與可擴展性 (Scalability).

本論文介紹 **Dynamo** 的設計與實作: 一套高可用性 (Highly Available) 的鍵值儲存系統 (Key-Value Storage System), 供 Amazon 多項核心服務用來提供 "永遠在線 (always-on)" 的使用者體驗. 為了達成此等級的可用性, Dynamo 在特定故障情境下選擇犧牲強一致性 ([Ch05: CAP 定理與最終一致性](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)), 並大量運用 **物件版本控制 (Object Versioning)** 與 **應用程式輔助的衝突解決 (Application-Assisted Conflict Resolution)**, 為開發者提供了一種新穎的儲存操作介面.

---

## 1. Introduction (簡介)

Amazon 的全球電商平台在尖峰時段透過分布於世界各地的數萬台伺服器服務數千萬名顧客, 對系統效能, 可靠性, 效率與持續擴展能力都有嚴格的營運要求. 從長期維運經驗中, Amazon 歸納出一項關鍵教訓: **系統的可靠性與可擴展性, 取決於其應用程式狀態 (Application State) 如何被管理**.

Amazon 採用高度去中心化, 鬆耦合的服務導向架構 (Service-Oriented Architecture, SOA), 由數百個獨立服務組成. 在此環境下, 許多核心服務迫切需要 "永遠可用 (always available)" 的儲存技術. 以購物車服務 (Shopping Cart Service) 為例: 即使底層硬碟損毀, 網路路由抖動 (flapping), 甚至整座資料中心遭遇天災, 顧客仍必須能檢視購物車並加入商品. 因此, 購物車服務的儲存層必須保證 **永遠可寫且可讀**, 且資料需跨多座資料中心保存. 在由數百萬個元件構成的基礎設施中, 部分故障 ([Ch00: Partial Failure](glossary.md#chapter-00--course-introduction-p1p17)) 是日常運作的常態而非例外, 軟體系統必須將故障處理視為正常路徑 (Normal Case), 且不得影響可用性或效能.

相較於廣為人知的 Amazon S3, Dynamo 是專為另一類服務打造的分散式資料儲存系統: 這些服務對可靠性要求極高, 且需要對 **可用性 (Availability), 一致性 (Consistency), 成本效益 (Cost-Effectiveness) 與效能 (Performance)** 之間的取捨進行精細控制. Amazon 平台上有大量服務 (如暢銷榜, 購物車, 顧客偏好設定, Session 管理, 銷售排行, 商品目錄) 只需要 **主鍵存取 (Primary-Key Access)**, 若套用傳統關聯式資料庫 (RDBMS), 不僅帶來過多無用功能造成資源低效, 也會受限於擴展性與可用性.

為此, Dynamo 整合了多項經典分散式系統技術, 形成一套完全去中心化, 極低人工維運成本的系統 (新增或移除儲存節點皆無須手動分區或重新分配資料):

- **資料分區與複寫**: 採用 **一致雜湊 (Consistent Hashing)** ([Ch04: Chord 雜湊環](04-peer-to-peer-gossip.md#6-chord-ring-finger-table-與完整-lookup)).
- **一致性與版本追蹤**: 透過 **物件版本控制 (Object Versioning)** 與 **向量時鐘 (Vector Clocks)** ([Ch01: Vector Clock](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史)) 處理寫入衝突.
- **更新與副本同步**: 結合類法定人數 (**Quorum-like**) 技術 ([Ch02: Majority Quorum](02-fault-tolerance-paxos-raft.md#4-majority-quorum-相交為何必要而不充分)) 與去中心化副本同步協定 (**Anti-Entropy** ([Ch04: Gossip 與 Anti-Entropy](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件))).
- **成員管理與故障偵測**: 採用基於 **Gossip** ([Ch04: Gossip 傳播](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)) 的分散式成員與故障偵測協定.

論文核心貢獻在於展示如何將這些技術有機組合並調校, 證明一套 **最終一致性 (Eventually Consistent)** ([Ch05: Eventual Consistency](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)) 的儲存系統確實能在極端嚴苛的生產環境中穩定運行 (例如在節慶購物高峰期間, 購物車服務單日處理數千萬次請求與超過 300 萬筆結帳, Session 服務同時承載數十萬個活躍會話, 全程零停機).

---

## 2. Background (背景)

Amazon 電商平台由數百個透過網路介面協作的服務構成 (涵蓋推薦系統, 訂單履行, 詐欺偵測等), 分為兩類:
- **無狀態服務 (Stateless Services)**: 主要負責彙整 (aggregate) 其他服務的回應.
- **有狀態服務 (Stateful Services)**: 讀取保存於持久化儲存中的狀態, 執行商業邏輯並產生回應.

傳統系統慣用關聯式資料庫 (RDBMS) 儲存狀態, 但對於僅需主鍵讀寫的服務而言問題重重: 多餘的關聯查詢與管理功能需要昂貴硬體與高階 DBA 維護; 現有複寫技術多半選擇犧牲可用性換取一致性; 且水平擴展 (Scale-out) 與智慧分區負載平衡非常困難. Dynamo 正是為了解決這類服務的需求而生: 介面極簡 (Key/Value), 高可用且具備明確界定的一致性視窗, 資源高效且易於水平擴展. **每個使用 Dynamo 的服務都會執行各自獨立的 Dynamo 實例 (Instance)**.

### 2.1 System Assumptions and Requirements (系統假設與需求)

Dynamo 的設計建立在以下四組明確的假設與系統需求之上:

1. **查詢模型 (Query Model)**:
   - 僅支援透過唯一鍵 (Key) 對單一資料項目執行簡單的讀取 (`get`) 與寫入 (`put`).
   - 狀態以二進位大型物件 (Binary Objects / Blobs) 形式儲存, 無須關聯綱要 (Relational Schema), 亦不支援跨多個資料項目的操作.
   - 目標物件尺寸較小, 通常 **小於 1 MB**.
2. **ACID 特性 ([Ch05: ACID 與 Isolation](05-consistency-replication-transactions.md#4-從單一變數複寫跨入分散式交易-acid-與深入剖析-isolation))**:
   - 工業界與學術界已廣泛證實, 提供完整 ACID 保證的資料儲存通常可用性較差.
   - Dynamo 鎖定的是願意接受較弱一致性 (放寬 ACID 中的 "C" 與副本強一致性; 關於兩者差異見 [Ch05: ACID 的 C 與 CAP 的 C](05-consistency-replication-transactions.md#42-consistency-acid-一致性-與-cap-一致性的嚴格區分)) 以換取高可用性的應用.
   - **Dynamo 不提供任何隔離性 (Isolation) 保證** ([Ch05: Isolation](05-consistency-replication-transactions.md#43-isolation-隔離性-隱藏未提交的中間狀態)), 且僅允許單鍵更新 (Single-key updates).
3. **效率 (Efficiency)**:
   - 必須能在一般商用硬體 (Commodity Hardware) 上運作, 並滿足 Amazon 嚴苛的 **第 99.9 百分位數 (99.9th percentile, p99.9)** 延遲 SLA.
   - 各服務可依據自身對效能, 成本效益, 可用性與持久性 (Durability) 的取捨, 自行配置 Dynamo 參數.
4. **其他假設 (Other Assumptions)**:
   - Dynamo 僅供 Amazon 內部服務使用, 假設運行環境為 **非惡意/可信任環境 (Non-hostile / Trusted)**, 不處理身份驗證 (Authentication) 或授權 (Authorization) 等安全需求.
   - 因各服務各自運行獨立 Dynamo 實例, 初始設計目標規模為 **最多數百台儲存節點**.

### 2.2 Service Level Agreements (SLA) (服務層級協議)

為了讓最上層應用程式在有限時間內回應使用者, 呼叫鏈上的每一個相依元件都必須遵守更嚴格的時間界限. 用戶端與服務之間會簽訂正式的 **服務層級協議 (Service Level Agreement, SLA)**, 明定在特定請求速率分佈下 API 必須達到的回應延遲, 例如: "在尖峰負載每秒 500 次請求下, 99.9% 的請求必須在 300 ms 內回應".

在 Amazon 的去中心化 SOA 架構中, 使用者請求一個電商網頁, 頁面渲染引擎 (Page Rendering Components) 通常必須呼叫 **超過 150 個後端服務**, 且許多服務本身又有多層次相依關係 (Call Graph). 如下圖 Figure 1 所示, 頁面渲染元件透過請求路由層 (Request Routing) 呼叫無狀態的聚合服務 (Aggregator Services, 通常大量搭配快取) 及底層有狀態服務; 各服務各自管理其專屬資料儲存 (Dynamo 實例, Amazon S3 或其他資料庫), 儲存層僅限該服務邊界內存取.

![Figure 1: Service-oriented architecture of Amazon's platform](../assets/diagrams/dynamo-fig1-soa-architecture.png)
> 來源: 論文原圖 Figure 1 (p. 207) — Amazon 平台的服務導向架構 (SOA) 抽象視圖, 展示從 Client Requests 經由 Page Rendering Components, Aggregator Services 到個別服務專屬 Dynamo Instances / S3 / 其他儲存層的呼叫拓樸.

**為何選擇 99.9th Percentile 而非平均值 (Mean) 或中位數 (Median)?**
業界常以平均延遲, 中位數與預期變異數定義 SLA, 但 Amazon 發現這遠遠不夠. 若目標是讓 **所有顧客** 都獲得良好體驗, 平均值會掩蓋長尾問題: 例如在高度個人化的系統中, **購買紀錄最長, 歷史資料最豐富的忠實老客戶**, 其請求往往需要更多運算而落在延遲分佈的高端 (Tail). 若只優化平均值或中位數, 受害的正是這群最重要的顧客. 至於為何定在 99.9% 而非 99.99% 或更高, 則是基於成本效益分析 — 超過 99.9% 後每提升一點點效能所需投入的硬體與工程成本會急劇飆升. 因此, 全篇論文的所有工程設計與優化 (例如寫入協調者的負載平衡選擇) 都直指 **控制 99.9th percentile 延遲**, 而非僅看平均數字.

### 2.3 Design Considerations (設計考量)

傳統商業資料庫的複寫演算法透過 **同步副本協調 (Synchronous Replica Coordination)** 提供強一致性 ([Ch05: Strict Consistency 與 Linearizability](05-consistency-replication-transactions.md#21-strict-consistency-與-linearizability)); 代價是一旦發生網路故障或分區, 系統寧可拒絕服務 (犧牲可用性) 也不願冒著回傳不確定資料的風險. 早期分散式資料庫研究與 CAP 定理 ([Ch05: CAP 定理](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)) 早已確立: 在可能發生網路故障的環境下, **強一致性與高可用性無法同時兼得**.

為提升容錯下的可用性, Dynamo 採用 **樂觀複寫 (Optimistic Replication)**: 允許更新在背景非同步傳播至其他副本, 並容忍節點失聯期間的並行寫入, 使系統成為 **最終一致性 (Eventually Consistent)** 資料儲存 (所有更新最終都會抵達所有副本). 然而樂觀複寫會產生寫入衝突, 必須回答兩個根本設計問題:

1. **何時解決衝突 (When to resolve conflicts)? — 推遲至讀取階段 (Read-time Resolution)**
   - 傳統資料儲存選擇在 **寫入時 (Write-time)** 解決衝突, 以維持讀取邏輯簡單; 但若寫入時無法聯繫全部或多數副本, 寫入請求就會被拒絕.
   - Dynamo 鎖定 **"永遠可寫 (Always Writeable)"** 的設計空間. 對購物車等服務而言, 拒絕顧客加入商品會直接損失訂單. 因此 Dynamo 將衝突解決的複雜度 **全部推遲到讀取階段 (Reads)**, 確保寫入請求幾乎永不遭到拒絕.

2. **由誰解決衝突 (Who resolves conflicts)? — 交由應用程式或回退至儲存層預設策略**
   - 若由 **資料儲存層** 解決, 因不了解資料語意 (Schema), 只能套用如 **"最後寫入勝出 (Last Write Wins, LWW)"** ([Ch05: Conflict Detection vs Resolution](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)) 等簡單策略 (可能靜默丟失並行更新).
   - 若交由 **應用程式** 解決, 應用程式懂資料語意, 可以採用最符合使用者體驗的做法 — 例如購物車服務可將兩個分歧版本的購物車 **聯集合併 (Merge)** 成單一購物車. 當然, 若某些應用開發者不想自寫合併邏輯, 仍可選擇交給 Dynamo 套用 LWW 等內建策略.

此外, Dynamo 堅守四項核心架構原則:
- **漸進式擴展 (Incremental Scalability)**: 能夠一次僅增加一台儲存主機 (以下稱為 "節點 / node"), 且對系統與維運人員的衝擊降到最低.
- **對稱性 (Symmetry)**: 叢集中每個節點承擔完全相同的職責, 不存在擔任特殊主控角色或額外責任的節點 (Masterless), 大幅簡化部署與維運.
- **去中心化 (Decentralization)**: 延伸自對稱性, 優先採用去中心化的 P2P 技術取代集中式控制 (Amazon 過往經驗顯示集中式控制常導致大規模停機).
- **異質性 (Heterogeneity)**: 系統須能善用硬體異質性, 依各伺服器實際處理能力按比例分配工作負載, 讓團隊能無縫加入更高規格的新節點而無須一次升級全體主機.

---

## 3. Related Work (相關研究)

*(註: 本節依原文脈絡精要整理各類分散式系統與 Dynamo 的關鍵技術差異, 略去非核心細節.)*

### 3.1 Peer to Peer Systems (對等網路系統)

- **非結構化 P2P (Unstructured P2P)** ([Ch04: Napster 與 Gnutella](04-peer-to-peer-gossip.md#2-從-multicast-napster-到-gnutella)): 如 Freenet, Gnutella 等第一代檔案分享系統, 節點間覆疊連線 ([Ch04: Overlay Network](04-peer-to-peer-gossip.md#1-從一個檔案請求看懂-p2p-與-overlay)) 任意建立, 查詢需透過網路泛洪 (Flooding) 搜尋.
- **結構化 P2P (Structured P2P)** ([Ch04: DHT](04-peer-to-peer-gossip.md#4-dht-把查找問題放進可維護的座標空間)): 如 Pastry 與 **Chord** ([Ch04: Chord](04-peer-to-peer-gossip.md#6-chord-ring-finger-table-與完整-lookup)), 透過全域一致的路由協定在有界跳數 (如 $O(\log N)$ hops) 內找到目標節點. 另有如 Beehive 等系統提供 $O(1)$ 路由, 每個節點在本地保存足夠路由資訊以常數跳數直達目標.
- **建構於覆疊網路上的儲存系統**: OceanStore 針對不受信任的廣域環境提供全域序列化更新與衝突解決 (替更新排出全序後原子套用); PAST 則在 Pastry 之上提供不可變 (Immutable) 持久化物件抽象.

### 3.2 Distributed File Systems and Databases (分散式檔案系統與資料庫)

| 系統類別與代表 | 核心特性與設計重點 | 與 Dynamo 的關鍵差異 |
| --- | --- | --- |
| **Ficus / Coda / Bayou** | 支援斷線操作 (Disconnected Operations) 與網路分區容錯, 提供最終一致性; Coda/Ficus 採系統層級衝突解決, Bayou 支援應用層級解決. | Dynamo 同樣在分區下允許讀寫並提供最終一致性與彈性衝突解決, 但介面簡化為純 Key-Value 並強調低 p99.9 延遲. |
| **GFS** ([Ch07: HDFS 架構](07-hdfs-mapreduce-yarn-spark.md#21-控制面與資料面分離-namenode-datanode-與-data-pipelining)) | Google 分散式檔案系統, 採單一 Master 管理全量中繼資料, 資料切分為 Chunk 存於 Chunkservers. | 支援階層式命名空間與大檔; Dynamo 採平坦鍵空間, 無單一 Master, 針對 $< 1\text{ MB}$ 小物件. |
| **FAB** | 分散式區塊儲存, 將大物件切為小區塊並高可用保存. | Dynamo 針對 $< 1\text{ MB}$ 小物件且可按個別應用彈性配置 $(N, R, W)$, Key-Value 較適合. |
| **Antiquity** | 廣域儲存, 使用安全日誌與 **拜占庭容錯 (Byzantine Fault Tolerance)** ([Ch02: Fault Models](02-fault-tolerance-paxos-raft.md#2-fault-models-與-failure-detection)) 防範惡意節點. | Dynamo 運行於單一可信內部管理域, 不負擔 BFT 與安全驗證開銷. |
| **Bigtable** ([Ch06: HBase 寬欄與分區](06-leveldb-hbase.md#52-分區策略-為什麼-hbase-選-range-partitioning-而不是-dht)) | 維護稀疏多維排序映射表 (Sparse Multi-dimensional Sorted Map), 支援多屬性存取. | Dynamo 僅需單純 Key-Value 存取, 核心優先級為分區與故障下仍 "永遠可寫". |
| **傳統複寫關聯式資料庫** | 提供強一致性與便利的程式模型. | 擴展性與可用性受限, 面對網路分區時無法維持寫入可用性. |

### 3.3 Discussion (討論: Dynamo 的四大定位與 Zero-hop DHT)

總結而言, Dynamo 與上述去中心化系統有四項核心差異:
1. **永遠可寫 (Always Writeable)**: 絕不因節點故障或並行寫入而拒絕更新.
2. **單一可信管理域**: 假設所有節點皆可信任, 專注於非惡意故障容錯.
3. **無階層命名空間與複雜綱要**: 不需檔案系統目錄樹或關聯式 Schema.
4. **Zero-hop DHT (零跳躍分散式雜湊表)**: 由於 Dynamo 服務對延遲極度敏感 (99.9% 請求須在數百毫秒內完成), **必須徹底避免 Chord 或 Pastry 常見的多跳路由 (Multi-hop Routing)**. 多跳路由會放大回應時間的變異數, 嚴重拉高高百分位數 (p99.9) 延遲. 因此 Dynamo 設計為 **Zero-hop DHT**: 每個節點都在本地維護完整的路由資訊, 能將任何鍵的請求 **直接路由至負責節點**, 不必逐跳轉送.

---

## 4. System Architecture (系統架構)

生產級儲存系統涵蓋眾多子系統 (負載平衡, 過載保護, 狀態轉移, 排程, 監控告警等). 本章聚焦於 Dynamo 最核心的分散式系統技術: **分區 (Partitioning), 複寫 (Replication), 版本控制 (Versioning), 成員管理 (Membership), 故障處理 (Failure Handling) 與擴展 (Scaling)**.

### Table 1: Dynamo 核心技術與優勢總覽

*(整理自論文 Table 1, p. 209)*

| 面對的問題 (Problem) | 採用的技術 (Technique) | 核心優勢 (Advantage) |
| --- | --- | --- |
| **資料分區 (Partitioning)** | **Consistent Hashing** ([Ch04: Chord 雜湊環](04-peer-to-peer-gossip.md#6-chord-ring-finger-table-與完整-lookup)) | 支援漸進式水平擴展 (Incremental Scalability). |
| **寫入高可用性 (High Availability for writes)** | **Vector Clocks** ([Ch01: Vector Clock](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史)) 搭配讀取時調和 (Reconciliation during reads) | 版本中繼資料大小與更新頻率解耦 (Version size is decoupled from update rates). |
| **處理暫時性故障 (Handling temporary failures)** | **Sloppy Quorum** 與 **Hinted Handoff** | 當部分副本暫時不可用時, 仍能維持高可用性與持久性保證. |
| **從永久性故障恢復 (Recovering from permanent failures)** | 採用 **Merkle Trees** ([Ch09: Merkle Tree](09-blockchain-foundations.md#32-雜湊串鏈-全節點儲存分層與-merkle-tree-輕節點驗證)) 的 **Anti-Entropy** ([Ch04: Anti-Entropy](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)) | 在背景高效率地同步分歧的副本. |
| **成員管理與故障偵測 (Membership and failure detection)** | 基於 **Gossip** ([Ch04: Gossip](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)) 的成員協定與故障偵測 | 維持節點對稱性, 避免使用集中式註冊中心 (Centralized Registry) 保存成員與存活狀態. |

### 4.1 System Interface (系統介面)

Dynamo 僅對外暴露兩個極簡 API:

- `get(key)`: 在儲存系統中定位與該 `key` 相關的物件副本, 回傳 **單一物件**, 或在存在衝突版本時回傳 **多個衝突物件的清單**, 並連帶回傳一個 **`context`**.
- `put(key, context, object)`: 依據 `key` 決定副本應放置的節點位置, 並將物件副本寫入磁碟.

**關於 `context` 與雜湊定位**:
- `context` 封裝了系統層級的中繼資料 (例如物件的版本資訊 / Vector Clock), 對呼叫端而言是 **不透明物件 (Opaque)** — 應用程式只需在 `get()` 取得後原封不動於後續 `put()` 傳回. 系統會將 `context` 與物件一同儲存, 以便驗證 `put()` 請求所附帶 `context` 的合法性.
- Dynamo 將呼叫端傳入的 `key` 與 `object` 皆視為不透明的位元組陣列 (Opaque Array of Bytes). 系統對 `key` 套用 **MD5 雜湊演算法** 產生 **128-bit 識別碼**, 用於決定由哪些儲存節點負責該鍵.

### 4.2 Partitioning Algorithm (資料分區演算法)

為了達成漸進式擴展, Dynamo 採用 **一致雜湊 (Consistent Hashing)** ([Ch04: Consistent Hashing](04-peer-to-peer-gossip.md#6-chord-ring-finger-table-與完整-lookup)) 動態將資料分區至多台儲存主機:

1. **基本雜湊環 (Consistent Hashing Ring)**:
   - 將雜湊函數的輸出值域視為一個首尾相接的圓環 ("Ring", 最大雜湊值繞回最小雜湊值).
   - 系統中每個節點都被分配環上的一個隨機數值作為其 "位置 (Position)".
   - 每個資料鍵經雜湊後得到環上位置, **沿順時針方向前進所遇到的第一個位置大於該鍵的節點**, 即負責儲存該鍵.
   - 因此, 每個節點負責其自身位置與逆時針前驅節點 (Predecessor) 之間的區間.
   - **最大優勢**: 當某個節點加入或離開時, **僅影響其直接相鄰的節點**, 環上其餘節點完全不受波及.

![Figure 2: Partitioning and replication of keys in Dynamo ring](../assets/diagrams/dynamo-fig2-ring-partitioning.png)
> 來源: 論文原圖 Figure 2 (p. 209) — Dynamo 雜湊環上的鍵分區與複寫示意圖. Key `K` 落在區間 `(A, B]` 內, 由順時針第一個節點 `B` 擔任協調者, 並複製至接續的 $N-1=2$ 個順時針後繼節點 `C` 與 `D`.

2. **基本演算法的兩大缺陷與虛擬節點 (Virtual Nodes) 解法**:
   - **缺陷一**: 節點在環上的隨機位置分配容易造成 **資料與負載分佈不均 (Non-uniform distribution)**.
   - **缺陷二**: 基本演算法無法感知實體主機之間的 **硬體效能異質性 (Heterogeneity)**.
   - **虛擬節點 (Virtual Nodes) 機制**: Dynamo 採用改進版一致雜湊 — 不將實體節點映射到環上的單一點, 而是將每個實體節點映射到環上的 **多個位置 (稱為 "Tokens")**, 每個位置在邏輯上都像是一台獨立的虛擬節點.

**引入 Virtual Nodes 的三大好處**:
- **故障負載均攤**: 若某台實體節點因故障或例行維護離線, 它原本承擔的負載會透過其分散在環上的多個虛擬節點, **均勻分散給其餘所有健康節點**, 而非壓垮單一後繼者.
- **擴容負載均分**: 當舊節點恢復或新節點加入時, 新節點會從其餘每台健康節點各接手大致相等比例的負載.
- **支援硬體異質性**: 可依據每台實體機器的硬體容量 (CPU, 磁碟, 記憶體), 按比例配置其所擁有的虛擬節點 (Token) 數量.

*(註: 關於 Dynamo 後續如何進一步調校分區策略以克服隨機 Token 的維護瓶頸, 詳見第 6.2 節.)*

### 4.3 Replication (資料複寫與 Preference List)

為達到高可用性與持久性, Dynamo 會將每筆資料複寫到 $N$ 台主機上 ($N$ 為各 Dynamo 實例可獨立配置的參數):

- **協調者 (Coordinator) 與順時針複寫**: 每個鍵 $k$ 經一致雜湊指派給一個協調者節點 (如 Figure 2 中的節點 `B`). 除了在本地儲存落在其區間內的鍵之外, 協調者還會將這些鍵複製到環上接續的 $N - 1$ 個順時針後繼節點 (Clockwise Successor Nodes).
- **節點儲存範圍**: 因此, 環上每個節點實際負責儲存從自身到第 $N$ 個前驅節點之間的所有區間. 如 Figure 2 ($N=3$) 所示: 節點 `B` 將鍵 $k$ 存於本地並複製到 `C` 與 `D`; 而節點 `D` 總共會儲存落在 `(A, B]`, `(B, C]` 與 `(C, D]` 三個區間內的所有鍵.
- **偏好清單 (Preference List)**: 負責儲存特定鍵 $k$ 的有序節點清單稱為該鍵的 **Preference List**. 透過第 4.8 節的成員協定, 系統中每個節點都能直接計算出任意鍵的 Preference List.
  - **多於 N 個節點**: 為了應對節點故障, Preference List 實際包含超過 $N$ 個節點 (供故障時順延使用).
  - **跳過重複實體節點**: 因為使用虛擬節點, 順時針前 $N$ 個 Token 位置可能由少於 $N$ 台不同實體主機持有 (同一台實體機器可能連佔兩個位置). 因此建構 Preference List 時, **必須跳過同一實體主機的重複虛擬節點**, 確保清單中只包含 **彼此獨立的實體節點 (Distinct Physical Nodes)**, 避免多份副本落到同一台故障的機器上.

### 4.4 Data Versioning (資料版本控制與 Vector Clocks)

Dynamo 提供 **最終一致性 (Eventual Consistency)** ([Ch05: Eventual Consistency](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)), 更新會以非同步方式傳播至所有副本: `put()` 可能在所有副本都套用更新前就回傳成功, 導致緊接著的 `get()` 可能讀到尚未包含最新更新的舊版本. 在無故障時更新傳播延遲有上界; 但在伺服器當機或網路分區期間, 更新可能長時間無法送達部分副本.

以 Amazon 購物車為例: "加入購物車 (Add to Cart)" 絕不能被遺忘或拒絕. 若最新版購物車暫時無法存取, 顧客針對舊版購物車所做的修改仍有意義且必須保留, 但也不該覆蓋掉暫時不可達的最新版本 (其中亦含有效修改). 注意 "加入商品" 與 "刪除商品" 兩者都會被轉譯為 Dynamo 的 `put()` 請求. 當最新版暫時失聯時, 系統會把新修改套用到舊版上, 事後再調和 (Reconcile) 分歧版本.

**不可變版本與兩種調和層級**:
Dynamo 將每次修改的結果視為一個 **全新且不可變 (Immutable) 的資料版本**, 並允許同一物件的多個版本同時存在於系統中:
1. **語法調和 (Syntactic Reconciliation)**: 大多數情況下, 新版本在因果上完全涵蓋 (subsume) 舊版本, Dynamo 系統本身即可自動判定權威版本並丟棄過時祖先.
2. **語意調和 (Semantic Reconciliation)**: 當節點故障與並行更新同時發生時, 會出現版本分叉 (Version Branching) 而產生衝突版本. 此時系統無法自動合併, 必須於讀取時將所有分歧版本交給 **用戶端應用程式** 執行語意調和 (例如合併兩個購物車版本), 將多條分支收斂回單一版本. 透過此機制, "加入購物車" 永遠不會遺失 — 但副作用是 **已被刪除的商品可能會重新出現 (Resurface)** (因為在另一條分支上該商品仍存在, 聯集合併時會被加回來).

**向量時鐘 (Vector Clocks) 機制** ([Ch01: Vector Clock 完整定義與比較規則](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史)):
Dynamo 使用 Vector Clocks 捕捉同一物件不同版本之間的因果關係 (Causality). 每個物件的每個版本都附帶一個 Vector Clock, 其結構為一組 `(node, counter)` 配對的清單. 比較兩個版本的 Vector Clock 時:
- 若版本 $V_1$ 的所有節點計數器皆 **小於或等於** ($\le$) 版本 $V_2$ 中對應節點的計數器 (若 $V_1$ 中未出現的節點視為計數器為 $0$), 則 $V_1$ 是 $V_2$ 的 **祖先 (Ancestor)**, 可直接遺忘/回收.
- 否則 (雙方各有至少一個節點的計數器大於對方), 兩者處於 **並行衝突 (In Conflict)** 狀態, 必須保留並交由應用程式調和.

當用戶端更新物件時, 必須在 `put()` 中帶入先前 `get()` 取得的 `context` (內含 Vector Clock), 以指明本次更新是基於哪個版本. 若 `get()` 發現多個無法語法調和的分支, 會回傳所有葉節點物件 (Leaves), 並於 `context` 中彙總其版本資訊; 用戶端完成語意調和並帶入該 `context` 寫回後, 這些分歧分支便收斂為單一新版本.

#### Vector Clock 版本演進完整推演 (Figure 3)

![Figure 3: Version evolution of an object over time](../assets/diagrams/dynamo-fig3-vector-clock-evolution.png)
> 來源: 論文原圖 Figure 3 (p. 211) — 物件版本隨時間演進, 分叉與調和的完整範例.

對應上圖 Figure 3 的逐步因果推演如下:
1. **建立初始版本 `D1`**: 用戶端寫入新物件, 處理該請求的節點 $S_x$ 遞增自身序號並建立 Vector Clock, 系統產生 `D1` 附帶時鐘 `[(Sx, 1)]`.
2. **連續更新產生 `D2`**: 同一用戶端再次更新物件, 假設仍由 $S_x$ 處理, 產生 `D2` 附帶時鐘 `[(Sx, 2)]`. 由於 `[(Sx, 1)] <= [(Sx, 2)]`, `D2` 衍生自 `D1` 並覆蓋之 (但尚未收到 `D2` 的其他節點上可能暫留 `D1`).
3. **跨節點更新產生 `D3`**: 同一用戶端讀取 `D2` 後再次更新, 此次由不同節點 $S_y$ 協調寫入, 產生 `D3` 附帶時鐘 `[(Sx, 2), (Sy, 1)]`.
4. **並行寫入產生衝突分支 `D4`**: 另一位用戶端讀到的是 `D2` 並嘗試更新, 由節點 $S_z$ 協調寫入, 產生 `D4` (為 `D2` 的後代) 附帶時鐘 `[(Sx, 2), (Sz, 1)]`.
   - 任何持有 `D1` 或 `D2` 的節點收到 `D4` 時, 檢查發現 `D1, D2 <= D4`, 因此直接覆蓋並對 `D1, D2` 執行垃圾回收 (Garbage Collection).
   - 任何持有 `D3` 的節點收到 `D4` 時, 比對發現 $S_y: 1 > 0$ 而 $S_z: 0 < 1$, **兩者無因果先後關係**, 代表 `D3` 與 `D4` 各自包含對方沒有的修改, 系統必須 **同時保留 `D3` 與 `D4`**, 於讀取時一併交給用戶端做語意調和.
5. **讀取調和收斂為 `D5`**: 後續有用戶端執行 `get()` 同時讀回 `D3` 與 `D4`, 系統回傳的 `context` 會彙總兩者時鐘為 `[(Sx, 2), (Sy, 1), (Sz, 1)]`. 用戶端合併資料後發起 `put()` 並交由 $S_x$ 協調, $S_x$ 遞增自身序號, 寫入最終收斂版本 `D5`, 其時鐘為 `[(Sx, 3), (Sy, 1), (Sz, 1)]`. 此後 `D5` 在所有欄位皆 $\ge$ `D3` 與 `D4`, 兩條分支正式收斂為一.

#### Vector Clock 長度膨脹與截斷策略 (Clock Truncation)

若過多不同伺服器曾協調同一物件的寫入, Vector Clock 的大小可能持續膨脹. 實務上這不常發生, 因為寫入通常由 Preference List 的前 $N$ 個節點處理; 但在網路分區或多節點故障時, 非前 $N$ 順位的節點也可能介入協調導致時鐘增長. 為限制大小, Dynamo 實施 **時鐘截斷方案 (Clock Truncation Scheme)**:
- 每個 `(node, counter)` 配對都額外附帶一個 **時間戳 (Timestamp)**, 記錄該節點最後一次更新此物件的時間.
- 當 Vector Clock 中的 `(node, counter)` 配對數量達到上限閾值 (例如 **10** 個) 時, 移除最舊的配對.
- **已知權衡**: 截斷可能導致無法精確推導祖先/後代關係, 進而引起不必要的語意調和 (降低調和效率, 但不會靜默丟失資料 — 延伸注意: 遺失歷史紀錄會使原本有因果關係的版本被誤判為並行衝突, 迫使應用多做一次合併). 不過論文指出此問題在 Amazon 生產環境中尚未浮現, 因此未做更深入處理.

### 4.5 Execution of `get()` and `put()` Operations (`get()` 與 `put()` 執行流程)

Dynamo 中任何一台儲存節點都能接收針對任意鍵的 `get()` 與 `put()` HTTP 請求. 用戶端選擇連線節點有兩種策略:
1. **透過通用負載平衡器 (Generic Load Balancer)**: 依負載隨機挑選任一節點. 優點是應用程式無須連結任何 Dynamo 專屬函式庫; 缺點是若收件節點不在該鍵 Preference List 的前 $N$ 順位, 必須額外轉發 (Forward) 一次.
2. **使用分區感知用戶端函式庫 (Partition-aware Client Library)**: 直接將請求路由至正確的協調者節點, 省去額外網路跳躍而獲得更低延遲 (效能實測見第 6.4 節).

**協調者與 Sloppy Quorum 參數** $(N, R, W)$:
- 負責協調讀寫操作的節點稱為 **Coordinator** (通常為 Preference List 前 $N$ 順位中的第一個節點; 若透過負載平衡器打到非前 $N$ 節點, 該節點會轉發給前 $N$ 順位中的第一個節點).
- 讀寫操作鎖定 Preference List 中前 $N$ 個健康節點 (First $N$ healthy nodes), 自動跳過故障或不可達的節點.
- Dynamo 採用類法定人數協定 ([Ch02: Majority Quorum](02-fault-tolerance-paxos-raft.md#4-majority-quorum-相交為何必要而不充分)), 提供兩個關鍵可調參數 $R$ 與 $W$:
  - $R$: 一次成功的讀取操作所必須參與的最小節點數.
  - $W$: 一次成功的寫入操作所必須參與的最小節點數.
  - 當配置滿足下列不等式時, 系統即具備類法定人數特性 (Quorum-like system):

$$R + W > N$$

  - 延伸補充: 在嚴格法定人數 (Strict Quorum) 下, $R + W > N$ 透過鴿籠原理保證讀取集合與寫入集合必至少交集於 1 個最新副本; 但 Dynamo 為了高可用採用了第 4.6 節的 **Sloppy Quorum**, 因此故障期間讀寫集合可能落在不同的健康節點子集而暫時不交集, 系統屬於 "Quorum-like" 而非強一致 Strict Quorum.
  - **延遲特性**: `get()` (或 `put()`) 的延遲取決於 $R$ (或 $W$) 個最快回應副本中 **最慢的那一台**. 因此實務上通常將 $R$ 與 $W$ 設定為小於 $N$ 以換取較低延遲 (例如常見配置 $(N, R, W) = (3, 2, 2)$).

**標準執行步驟**:
- **`put(key, context, object)` 流程**:
  1. Coordinator 根據傳入的 `context` 為新版本產生更新後的 Vector Clock, 並 **先在本地寫入** 此新版本.
  2. Coordinator 將新版本 (連同新 Vector Clock) 平行發送給 Preference List 中前 $N$ 高順位的可達節點 (不含自身則為其餘 $N - 1$ 個).
  3. 只要收到至少 $W - 1$ 個遠端節點回覆成功 (加上 Coordinator 自身已寫入共達 $W$ 份), 此次寫入即視為成功並回覆用戶端.
- **`get(key)` 流程**:
  1. Coordinator 向 Preference List 中前 $N$ 高順位的可達節點請求該鍵現存的所有資料版本.
  2. 等待收到至少 $R$ 個節點回應後, 即可彙整結果回覆用戶端.
  3. 若蒐集到多個版本, 先以 Vector Clock 過濾掉具因果涵蓋關係的舊版本 (Syntactic Reconciliation), 再將所有 **彼此無因果關係的分歧版本** 一併回傳給用戶端做語意調和, 並由用戶端將調和後的新版本寫回.
  4. *(結合第 5 節)* 回覆用戶端後, Coordinator 的狀態機會短暫等待其餘尚未抵達的副本回應; 若發現其中包含過時版本, 便於背景主動將最新版本推送給落後節點, 稱為 **讀取修復 (Read Repair)**.

以下補充時序圖整合第 4.5 節與第 5 節, 完整呈現 $(N=3, R=2, W=2)$ 下的 `put()` 與 `get()` (含 Read Repair) 執行路徑:

```mermaid
sequenceDiagram
    participant C as Client
    participant Coord as Coordinator (Node B)
    participant R2 as Replica 2 (Node C)
    participant R3 as Replica 3 (Node D)

    Note over C,R3: Write Path: put(k, ctx, val) with (N=3, W=2)
    C->>Coord: put(k, ctx, val)
    Coord->>Coord: 遞增 Vector Clock 並本地落盤 (1/W)
    par 平行寫入其餘 N-1 個健康副本
        Coord->>R2: Replicate(k, v_new, VC_new)
        Coord->>R3: Replicate(k, v_new, VC_new)
    end
    R2-->>Coord: ACK (達 W-1=1 個遠端回覆, 共 W=2)
    Coord-->>C: 200 OK (寫入成功!)
    Note right of R3: R3 延遲回應或暫時遺漏 (非同步落盤)

    Note over C,R3: Read Path: get(k) with (N=3, R=2) + Read Repair
    C->>Coord: get(k)
    par 平行向 N=3 個健康節點請求所有版本
        Coord->>Coord: 讀取本地版本 (v_new)
        Coord->>R2: Read(k)
        Coord->>R3: Read(k)
    end
    R2-->>Coord: 回傳 v_new (加上本地共達 R=2)
    Coord->>Coord: 語法調和 (若有衝突分支則一併回傳)
    Coord-->>C: 回傳結果 + 彙總後的 opaque context
    R3-->>Coord: 稍晚回傳過時版本 v_old
    Coord->>R3: Read Repair: 非同步推送 v_new 修復落後副本
```
> 補充圖解: Dynamo 在 $(N=3, R=2, W=2)$ 配置下的 `put()` 寫入路徑與 `get()` 讀取路徑 (含第 5 節的 Read Repair 狀態機行為).

### 4.6 Handling Failures: Hinted Handoff (處理暫時性故障: Sloppy Quorum 與 Hinted Handoff)

若 Dynamo 強制使用傳統嚴格法定人數 (Strict Quorum), 一旦發生伺服器當機或網路分區, 系統便會不可用, 且在最簡單的單點故障下持久性也會下降. 為解決此問題, Dynamo 不強制要求固定成員構成 Quorum, 而改採 **寬鬆法定人數 (Sloppy Quorum)**: 所有讀寫都在 Preference List 中前 $N$ 個健康節點執行, 這些節點未必是雜湊環上原本的前 $N$ 個節點.

**Hinted Handoff 具體運作範例** (對照 Figure 2, $N=3$):
- 假設原本應存放於 `[A, B, C]` 的鍵在寫入時遇到節點 `A` 暫時當機或不可達.
- 為了維持既定的可用性與持久性 ($N=3$ 份副本), 原本應由 `A` 儲存的副本會改為發送給 Preference List 中下一個健康節點 **`D`**.
- 送往 `D` 的副本在其元資料中會附帶一個 **提示 (Hint)**, 標明該副本原本預期的接收者是 `A`.
- 收到 hinted replicas 的節點 `D` 會將其保存在一個 **獨立的本地資料庫 (Separate Local Database)** 中, 並由背景行程定期掃描.
- 當 `D` 偵測到 `A` 已經恢復上線時, `D` 會嘗試將該副本傳送歸還給 `A`; 一旦傳輸成功, `D` 即可安全刪除本地暫存的 hinted copy, 而全系統的副本總數絲毫未減.

![補充圖解: Sloppy Quorum 與 Hinted Handoff 運作流程](../assets/diagrams/dynamo-supp-hinted-handoff.png)
> 補充圖解: 對應論文第 4.6 節與 Figure 2 ($N=3$) 範例, 展示節點 `A` 暫時失聯時如何透過 Sloppy Quorum 寫入節點 `D` 並附加 `hint: target = A`, 以及 `A` 恢復後執行 Hinted Handoff 歸還並清理本地暫存的完整生命週期.

**極致寫入可用性與跨資料中心容災**:
- 透過 Hinted Handoff, 暫時性的節點或網路故障不會導致讀寫失敗. 需要最高寫入可用性的應用可設定 $W = 1$: 只要系統中 **還有任何一台節點** 能將鍵持久化寫入本地, 寫入請求就會被接受 (除非全叢集癱瘓才會拒絕寫入). 不過實務上大多數 Amazon 生產服務會將 $W$ 設高以換取更高的持久性 (詳見第 6 節).
- **跨資料中心複寫 (Multi-Datacenter Replication)**: 為抵抗斷電, 冷卻失效, 網路中斷或天災造成的整座資料中心失效, Dynamo 在建構每個鍵的 Preference List 時, 會刻意確保其節點 **分散於多座以高速專線互連的資料中心**, 即使整座資料中心離線也不會造成資料中斷.

### 4.7 Handling Permanent Failures: Replica Synchronization (處理永久性故障: Anti-Entropy 與 Merkle Trees)

Hinted Handoff 最適合節點變動率 (Churn) 低且故障屬暫時性的情況. 然而, 若暫存 hinted replica 的節點本身也在歸還前當機或永久損毀, 持久性就會面臨威脅. 為應對此類永久性故障與副本失步, Dynamo 實作了背景 **反熵 (Anti-Entropy) 副本同步協定** ([Ch04: Anti-Entropy](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)), 並利用 **Merkle Trees** ([Ch09: Merkle Tree 原理](09-blockchain-foundations.md#32-雜湊串鏈-全節點儲存分層與-merkle-tree-輕節點驗證)) 加速偵測差異並極小化傳輸量:

- **Merkle Tree 結構與優勢**: Merkle Tree 是一種雜湊樹, 每個葉節點 (Leaf) 是單一鍵對應值 (Key's Value) 的雜湊, 上層父節點則是其子節點雜湊值串接後的雜湊. 其核心優勢在於 **可獨立檢驗任意分支**, 無須下載整棵樹或整份資料集:
  1. 兩節點針對它們 **共同託管的鍵區間 (Key Range)** (每個節點會為其所託管的每個虛擬節點鍵區間獨立維護一棵 Merkle Tree), 先交換兩棵樹的 **根雜湊 (Root Hash)**.
  2. 若根雜湊相同, 代表整個鍵區間內所有葉節點皆完全一致, **立即結束, 無須同步**.
  3. 若根雜湊不同, 則逐層交換子節點雜湊並只沿著雜湊不符的分支向下探勘, 直到抵達葉節點, 精準鎖定真正 "失步 (out of sync)" 的少數鍵進行同步.
  - 這大幅減少了反熵過程中所需的網路傳輸量與磁碟讀取次數.

![補充圖解: Merkle Tree 反熵副本差異定位流程](../assets/diagrams/dynamo-supp-merkle-antientropy.png)
> 補充圖解: 對應論文第 4.7 節, 展示 Node `B` 與 Node `C` 針對共同鍵區間 `(A, B]` 以 Merkle Tree 逐層比對雜湊, 跳過相符子樹並僅同步失步鍵 `k4` 的精確過程.

- **此機制的缺點**: 在基本隨機 Token 分區方案下, 每當有節點加入或離開系統, 許多節點負責的鍵區間邊界都會改變, 迫使系統必須 **重新計算多棵 Merkle Trees** (成本高昂). 此瓶頸於第 6.2 節的改良分區策略 (Strategy 3 固定等分區間) 中獲得徹底解決.

### 4.8 Membership and Failure Detection (成員管理與故障偵測)

#### 4.8.1 Ring Membership (雜湊環成員管理)

在 Amazon 的生產環境中, 節點斷線 (因故障或維運) 往往是暫時性的 (即使可能持續一段時間), 極少代表永久退出, 因此 **不應自動觸發分區重平衡或副本修復**; 同理, 人為失誤也可能誤啟動新節點. 因此 Dynamo 採用 **顯式機制 (Explicit Mechanism)** 變更成員 ([Ch03: Group Membership](03-zookeeper.md#72-group-membership)):

1. 維運人員透過命令列工具或瀏覽器連線至任一 Dynamo 節點, 下達加入 (Join) 或移除 (Remove) 節點的指令.
2. 接收請求的節點將該成員變更與發起時間寫入持久化儲存. 由於同一節點可能反覆被移除又重新加入, 成員變更會構成一份 **成員變更歷史紀錄 (Membership Change History)**.
3. **Gossip 傳播** ([Ch04: Gossip 協定](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)): 每個節點 **每秒隨機挑選一位同儕 (Peer)** 聯繫, 雙方高效地調和彼此持久化的成員變更歷史, 維持最終一致的成員視圖.
4. **同步傳播 Token 映射**: 新節點首次啟動時會選定其 Token 集合 (虛擬節點), 並持久化 "節點 $\to$ Token 集合" 的映射 (初始僅含自身). 此映射資訊會 **搭便車在同一次 Gossip 成員歷史調和通訊中同步傳播**, 使全叢集每個節點都知道其他節點負責的 Token 區間, 從而支撐起 **Zero-hop 直接路由**.

#### 4.8.2 External Discovery (外部節點發現與 Seed 機制)

上述純去中心化加入機制存在 **邏輯分區 (Logically Partitioned Ring)** 的隱患: 若維運人員先連線節點 `A` 將 `A` 加入環, 再連線節點 `B` 將 `B` 加入環, `A` 與 `B` 各自以為自己是環的成員卻彼此不知情.

為防止邏輯分區, Dynamo 指定部分節點擔任 **種子節點 (Seeds)**:
- Seeds 是透過外部機制 (靜態設定檔或獨立的組態服務, 類似 [Ch03: Configuration Management](03-zookeeper.md#71-configuration-management)) 讓全體節點預先知曉的節點.
- 由於所有節點最終都會與某個 Seed 調和成員歷史, 邏輯分區幾乎不可能發生. Seeds 本身通常也是雜湊環中正常運作的全功能儲存節點.

#### 4.8.3 Failure Detection (本地化故障偵測)

Dynamo 中的故障偵測 ([Ch02: Failure Detection](02-fault-tolerance-paxos-raft.md#2-fault-models-與-failure-detection)) 用途僅在於執行 `get()` / `put()`, 轉移分區或歸還 hinted replica 時, 避免浪費時間嘗試聯繫已不可達的節點. 論文提出一項極為務實的洞察:

- **純本地化故障偵測 (Purely Local Failure Detection) 即已足夠**: 只要節點 `B` 未回應節點 `A` 的訊息, `A` 就可以單方面認定 `B` 故障 (即便 `B` 仍正常回應 `C`). 在穩定客戶端請求驅動節點間通訊的情況下, `A` 會立即察覺 `B` 無回應, 轉而使用替代節點服務 `B` 的分區, 並定期重試探測 `B` 是否恢復. 若兩節點間本就沒有請求流量, 雙方根本無須知道彼此是否存活.
- **捨棄全域故障視圖的演進**: Dynamo 早期設計曾使用 Gossip 風格的去中心化故障偵測器來維護 **全域一致的故障狀態視圖**, 但後來發現 **顯式 Join/Leave 已經消除了維護全域故障視圖的必要**: 永久性成員變動已由顯式指令通知全網, 而暫時性故障則由各節點在實際轉發請求失敗時各自本地偵測即可.

### 4.9 Adding/Removing Storage Nodes (新增與移除儲存節點)

當新節點 `X` 加入系統時, 會獲配一組隨機散佈於環上的 Tokens. 對於 `X` 獲配的每個鍵區間, 原本已有至多 $N$ 個節點負責儲存這些鍵; 隨著 `X` 接手區間, 部分既有節點不再需要保存這些鍵, 便會將其轉移給 `X`.

**具體 Bootstrapping 範例** (對照 Figure 2, $N=3$):
- 假設新節點 `X` 加入在節點 `A` 與 `B` 之間 (順時針順序變為 `F -> G -> A -> X -> B -> C -> D`).
- 依第 4.3 節規則 (每節點存自身至第 $N$ 前驅的區間), `X` 加入後須負責儲存 **`(F, G]`**, **`(G, A]`** 與 **`(A, X]`** 三個鍵區間.
- 因此, 節點 `B` 不再需存 `(F, G]`, 節點 `C` 不再需存 `(G, A]`, 節點 `D` 不再需存 `(A, X]`.
- `B`, `C`, `D` 會向 `X` 提出移交要約 (Offer), **待 `X` 確認 (Confirmation Round) 後**, 再各自將對應區間的鍵傳送給 `X`.
- 當節點被 **永久移除 (Removed)** 時, 鍵區間重新分配則以完全相反的流程進行.

![補充圖解: 新增儲存節點 X 的鍵區間移交與確認回合](../assets/diagrams/dynamo-supp-node-join-transfer.png)
> 補充圖解: 對應論文第 4.9 節, 詳解新節點 `X` 插入 `A` 與 `B` 之間 ($N=3$) 後, `B`, `C`, `D` 三個既有節點各釋出哪個鍵區間給 `X` 及確認回合如何防範重複傳輸.

營運經驗證明, 此設計能將資料移交的負載均勻分散至多台既有節點, 兼顧延遲要求與快速啟動 (Fast Bootstrapping); 而加入 **來源端與目標端之間的確認回合 (Confirmation Round)**, 則確保目標節點 `X` 不會針對同一個鍵區間收到多份重複傳輸.

---

## 5. Implementation (系統實作)

在 Dynamo 中, 每台儲存節點均以 **Java** 實作, 包含三大核心軟體元件: **請求協調 (Request Coordination)**, **成員管理與故障偵測 (Membership and Failure Detection)**, 以及 **本地持久化引擎 (Local Persistence Engine)**.

### 5.1 可插拔的本地持久化引擎 (Pluggable Local Persistence Engine)

Dynamo 的本地儲存層採可插拔設計, 允許各應用依據物件大小分佈與存取模式挑選最適合的底層引擎:
- **Berkeley Database (BDB) Transactional Data Store**: 適合數十 KB 級別的物件, **為絕大多數 Dynamo 生產實例所採用**.
- **BDB Java Edition**
- **MySQL**: 適合處理較大尺寸的物件.
- **In-memory Buffer + Persistent Backing Store**: 搭配記憶體寫入緩衝的持久化後端.

### 5.2 事件驅動請求協調狀態機與 Read Repair

請求協調元件建構在類似 **SEDA (Staged Event-Driven Architecture)** 的事件驅動訊息框架上, 將訊息處理管線拆分為多個階段, 所有網路通訊皆以 **Java NIO Channels** 實作.

**每筆用戶端請求都會在接收節點上建立一個獨立的狀態機 (State Machine)** (每個狀態機實例專責處理單一請求), 封裝定位副本節點, 發送請求, 等待回應, 重試, 處理回覆與打包結果的全部邏輯. 以 **`get()` 讀取狀態機** 為例 (略去重試與錯誤處理狀態):
1. 向負責該鍵的 $N$ 個健康節點發送讀取請求.
2. 等待收齊最少 $R$ 份回應.
3. 若在規定時間界限內收到的回覆數不足, 判定請求失敗.
4. 否則收集所有資料版本並決定應回傳的版本集合.
5. 若啟用版本控制, 執行語法調和 (Syntactic Reconciliation), 並產生包含能涵蓋所有剩餘版本的 Vector Clock 之不透明寫入 `context`.

**讀取修復 (Read Repair)**:
在將讀取結果回傳給呼叫端 **之後**, 狀態機不會立刻銷毀, 而是會 **短暫等待其餘尚未送達的副本回應**. 若發現任何延遲回應中回傳了過時版本 (Stale Version), Coordinator 便會主動將最新版本推送更新給這些落後節點. Read Repair 利用正常讀取的時機順手修復漏掉近期更新的副本, 大幅減輕背景 Anti-Entropy 協定的負擔.

### 5.3 寫入協調者最佳化: 負載均衡與提升 Read-Your-Writes 機率

雖然直覺上似乎應固定讓 Preference List 的 **第 1 個節點** 協調該鍵的所有寫入 (以便在單一位置序列化寫入), 但生產環境證明 **此做法會因物件存取熱度不均而造成嚴重負載失衡並違反 SLA**.

因此 Dynamo 允許 Preference List 前 $N$ 個節點中的任一個擔任寫入協調者, 並導入一項精巧最佳化:
- 由於多數寫入操作通常緊跟在一次讀取操作之後, Dynamo 會在前次 `get()` 回傳的 `context` 中記錄 **哪個副本節點回應最快**, 並直接選擇 **該最快回應節點** 擔任後續 `put()` 的 Coordinator.
- **雙重效益**:
  1. 該節點極高機率剛持有前次讀取到的資料, 顯著提高用戶端獲得 **"讀己之所寫 (Read-Your-Writes)"** 一致性的機率.
  2. 降低請求處理時間的變異數, 直接改善 **99.9th percentile** 尾端延遲.

---

## 6. Experiences & Lessons Learned (生產環境經驗與教訓)

Amazon 內部多個服務以不同配置運行 Dynamo, 主要分為三種使用模式:

1. **商業邏輯客製化調和 (Business Logic Specific Reconciliation)**: 最常見的用法. 發生版本分歧時由用戶端應用程式依業務邏輯自行合併, 例如 **購物車服務** 合併不同版本的購物車內容.
2. **時間戳調和 (Timestamp Based Reconciliation)**: 發生分歧時由 Dynamo 依簡單實體時間戳執行 **Last Write Wins (LWW)** — 選取實體時間戳最大的版本勝出, 例如 **顧客 Session 資訊服務**.
3. **高效能讀取引擎 (High Performance Read Engine)**: 針對讀多寫少 (大量讀取, 極少更新) 的服務 (例如 **商品目錄** 與 **促銷項目**), 將參數設為 $R = 1, W = N$, 把 Dynamo 當成可漸進式水平擴展的權威持久化快取 (Authoritative Persistence Cache) 置於較重量級的後端儲存之前.

### 參數 (N, R, W) 的權衡與持久性 vs 可用性迷思

- $N$ 決定每筆物件的副本數與基礎持久性, 典型值為 $N = 3$.
- $R$ 與 $W$ 同時影響可用性, 持久性與一致性:
  - 若設 $W = 1$, 只要全系統至少有 1 台節點可處理寫入就絕不拒絕請求 (最高寫入可用性); 但過低的 $W$ 與 $R$ 會提高不一致風險, 且在寫入僅落盤於極少數節點即回覆成功時, 會產生 **持久性脆弱視窗 (Vulnerability Window for Durability)**.
- **打破傳統迷思 ("持久性與可用性相輔相成" 在此不成立)**: 調高 $W$ 雖然可以縮短持久性脆弱視窗, 但因為需要更多節點同時存活才能確認寫入, 反而提高了拒絕請求的機率, **降低了寫入可用性**.
- **最常見的黃金配置**: 多數生產實例採用 $(N, R, W) = (3, 2, 2)$, 在效能, 持久性, 一致性與可用性 SLA 之間取得平衡.

> 註: 本章以下所有生產環境實測數據, 均量測自一套運行 $(3, 2, 2)$ 配置, 由數百台同質硬體節點跨多座高速互連資料中心組成的線上 Dynamo 實例.

### 6.1 Balancing Performance and Durability (效能與持久性的權衡)

Amazon 服務典型 SLA 為 **99.9% 的讀寫請求於 300 ms 內完成**. 在一般商用硬體上達成此目標極具挑戰, 尤其每次操作都涉及多台節點, 效能受限於 $R$ 或 $W$ 個副本中最慢的一台.

![Figure 4: Average and 99.9 percentiles of latencies during peak season](../assets/diagrams/dynamo-fig4-latencies-peak.png)
> 來源: 論文原圖 Figure 4 (p. 214) — 2006 年 12 月購物旺季期間的讀取與寫入平均延遲與 99.9th 百分位延遲 (縱軸為對數尺度 ms, 橫軸每刻度間隔 12 小時).

由 Figure 4 可觀察到三項關鍵現象:
1. **日夜週期性 (Diurnal Pattern)**: 延遲曲線隨日夜請求流量起伏呈現明顯的晝夜波動.
2. **寫入延遲高於讀取延遲**: 因為寫入必定觸發磁碟存取 (Disk Access).
3. **p99.9 延遲比平均值高出一個數量級**: p99.9 延遲落在約 200 ms 左右 (約為平均延遲 10–30 ms 的 10 倍), 主因是尾端延遲深受請求負載波動, 物件大小差異與存取局部性 (Locality) 影響.

**寫入緩衝最佳化 (Write Buffering)**:
針對需要更低延遲的顧客前端服務, Dynamo 允許 **以部分持久性換取效能**:
- 每個儲存節點在主記憶體 (Main Memory) 中維護一個 **物件緩衝區 (Object Buffer)**.
- 每筆寫入先存入記憶體緩衝區即刻回覆, 再由背景寫入執行緒 (Writer Thread) 定期刷寫至底層儲存引擎.
- 讀取操作則會先檢查鍵是否存在於緩衝區, 若命中直接從記憶體回傳.

![Figure 5: Comparison of 99.9th percentile latencies for buffered vs non-buffered writes](../assets/diagrams/dynamo-fig5-buffered-writes.png)
> 來源: 論文原圖 Figure 5 (p. 214) — 24 小時內有緩衝寫入 (buffered writes) 與直接寫入 BDB (direct BDB writes) 的 99.9th 百分位延遲比較 (橫軸每刻度間隔 1 小時).

- **驚人成效 (Figure 5)**: 即使僅配置 **1,000 個物件** 的極小緩衝區, 也能在尖峰流量期間將 **99.9th 百分位寫入延遲大幅降低 5 倍**, 並顯著撫平高百分位數的延遲尖刺 (Spikes).
- **降低資料遺失風險的折衷設計**: 緩衝寫入的代價是節點當機時可能遺失尚未刷盤的寫入. 為減輕風險, Dynamo 改進寫入協定: Coordinator 從 $N$ 個副本中挑選其中 1 台執行 **同步持久寫入 (Durable Write)** (直接落盤), 其餘 $N - 1$ 台走記憶體緩衝. 由於 Coordinator 只等待最快的 $W$ 個回覆 (例如 $N=3, W=2$, 另外兩台緩衝副本很快就會回覆), 整體寫入延遲 **幾乎不受這單一一台慢速持久寫入的拖累**, 同時大幅降低了全數遺失的機率.

### 6.2 Ensuring Uniform Load Distribution (確保均勻負載分佈與三大分區策略演進)

一致雜湊要達到均勻負載, 前提是熱門鍵的數量足夠多, 讓高流量鍵經雜湊後能分散到所有節點. 論文以 24 小時 (每 30 分鐘一個區間) 量測每台節點收到的請求數, 定義某節點若其負載偏離系統平均負載小於 **15%** 則為 "平衡 (in-balance)", 否則為 "失衡 (out-of-balance)", 並繪製失衡節點比例 (Imbalance Ratio) 與總流量的關係如下:

![Figure 6: Fraction of nodes out-of-balance vs request load](../assets/diagrams/dynamo-fig6-imbalance-ratio.png)
> 來源: 論文原圖 Figure 6 (p. 215) — 失衡節點比例 (虛線, 左軸) 與系統總請求負載 (實線, 右軸) 的 24 小時變化 (橫軸每刻度間隔 30 分鐘).

由 Figure 6 可見一個反直覺卻合乎統計定律的結果: **系統總負載越高, 負載反而越均衡!** 在離峰低負載時 (僅達尖峰的 $1/8$), 失衡比例高達 **20%** (因為活躍的熱門鍵總數很少, 少數幾個熱鍵就足以拉偏特定節點); 而在尖峰高負載時, 大量不同的熱門鍵同時被存取, 經一致雜湊均勻分散後, 失衡比例降至接近 **10%**.

#### 分區與放置策略的三代演進

![Figure 7: Partitioning and placement of keys in the three strategies](../assets/diagrams/dynamo-fig7-three-strategies.png)
> 來源: 論文原圖 Figure 7 (p. 216) — 三種分區策略下鍵的切分與副本放置示意圖 ($N=3$). `A`, `B`, `C` 為鍵 `k1` 的 Preference List 唯一節點, 陰影區為 `A, B, C` 共同負責的鍵區間, 實心黑色箭頭代表各節點的 Token 位置.

Dynamo 在生產實戰中歷經了三代分區策略演進:

1. **Strategy 1** (每節點 $T$ 個隨機 Token, 依 Token 值切分區間 — 初始線上策略)
   - 每個節點在雜湊空間中均勻隨機取得 $T$ 個 Tokens; 全叢集所有 Token 排序後, 相鄰兩 Token 之間構成一個大小不等的區間. 成員中繼資料大小隨節點數線性增長.
   - **線上遭遇的三大嚴重痛點**:
     1. **Bootstrapping 極慢**: 新節點加入並 "偷取" 鍵區間時, 既有節點必須 **全表掃描本地持久化資料庫** 撈出落在該區間的鍵. 掃描極耗資源, 為不影響線上顧客效能只能以最低優先權在背景執行, 導致購物旺季時加入一台新節點 **耗時將近一整天**.
     2. **Merkle Tree 重算開銷大**: 節點進出會改變許多節點的區間邊界, 迫使線上機器重建大量 Merkle Trees.
     3. **難以備份/歸檔 (Archival)**: 鍵區間隨機且動態變動, 無法輕易對整個鍵空間做一致性快照, 歸檔時必須逐台節點撈取個別鍵, 效率極低.
   - **根本病因**: **資料分區 (Partitioning)** 與 **資料放置 (Placement)** 兩者緊密耦合, 無法在不改動分區邊界的前提下新增節點分攤流量.

2. **Strategy 2** (每節點 $T$ 個隨機 Token + $Q$ 個固定等分區間 — 過渡策略)
   - 先將整個雜湊空間預先切分為 $Q$ 個大小完全相等的 **固定分區 (Equal-sized Partitions)**, 通常設定滿足:

$$Q \gg N \quad \text{且} \quad Q \gg S \times T$$

     其中 $S$ 為系統總節點數.
   - 每個節點仍分配 $T$ 個隨機 Tokens, 但 Token **不再決定分區邊界**, 僅用來建立 "雜湊值 $\to$ 節點清單" 的放置映射: 每個固定分區放置在從該分區尾端順時針遇到的前 $N$ 個不同實體節點上 (如 Figure 7 中間子圖).
   - **優點**: 成功 **解耦分區與放置**, 且允許在執行期更換放置策略. (實務上曾短暫作為 Strategy 1 遷移至 Strategy 3 的過渡期方案.)

3. **Strategy 3** (每節點 $Q/S$ 個 Token + $Q$ 個固定等分區間 — 最終主力策略)
   - 同樣將雜湊空間切分為 $Q$ 個等大固定分區並解耦分區與放置, 但改為每個節點精確分配 $Q/S$ 個 Tokens (每個分區邊界即一個 Token 槽位, 如 Figure 7 右側子圖).
   - 節點離開時, 其 Tokens 隨機均分給剩餘節點以維持屬性; 節點加入時, 則從現有節點 "偷取" 等量 Tokens 以保持均衡.

#### 三種策略的公平量化評估 (Figure 8)

由於 Strategy 1 靠 $T$ 調校而 Strategy 3 靠 $Q$ 調校, 論文在典型規模 ($S = 30, N = 3$) 下, 以 **各節點維護相同大小的成員中繼資料空間** 為基準進行公平比較, 定義 **負載平衡效率 (Load Balancing Efficiency)** 為:

$$\mathrm{Efficiency} = \frac{\text{各節點平均服務請求數}}{\text{最繁忙節點 (Hottest Node) 服務請求數}}$$

![Figure 8: Comparison of load distribution efficiency of the three strategies](../assets/diagrams/dynamo-fig8-strategy-efficiency.png)
> 來源: 論文原圖 Figure 8 (p. 217) — $S=30, N=3$ 下, 三種分區策略在相同節點中繼資料大小 (橫軸, 抽象單位) 對應的負載平衡效率 (縱軸, 越接近 1 越均衡).

由 Figure 8 與工程實踐可得完整對比:

| 比較維度 | Strategy 1 (隨機 $T$ Token 切分) | Strategy 2 (隨機 $T$ Token + $Q$ 等分) | Strategy 3 ($Q/S$ Token + $Q$ 等分) |
| --- | --- | --- | --- |
| **分區與放置是否解耦** | 否 (緊密耦合) | 是 | 是 |
| **負載平衡效率 (Figure 8)** | 次佳 (約 0.90–0.96) | **最差** (高 Metadata 時反降至 ~0.84) | **最佳** (極小 Metadata 即逼近 0.98–0.99) |
| **Gossip 成員中繼資料大小** | 大 (須記錄全體隨機 Token 位置) | 中等 | **縮小三個數量級 (1000x)**, 極利於每秒 Gossip |
| **Bootstrapping 與故障恢復** | 極慢 (須全表掃描本地 DB, 旺季達一天) | 較快 (可按固定分區檔移轉) | **極快**: 固定分區可各自存成獨立檔案, 直接整檔搬移免隨機掃描 |
| **Merkle Tree 維護與資料歸檔** | 節點進出須重算樹; 歸檔困難 | 區間固定, 樹與歸檔皆簡化 | **極簡**: 各固定分區檔可獨立歸檔與維護 Merkle Tree |
| **主要代價 / 缺點** | 維運擴容與備份痛點多 | 負載均衡效率最差 (僅作過渡) | **成員變更時需要協調 (Coordination)** 以維持 $Q/S$ 均勻分配性質 |

### 6.3 Divergent Versions: When and How Many? (版本分歧: 何時發生與發生頻率)

版本分歧 (Divergent Versions) 主要源自兩類情境:
1. **故障情境**: 節點當機, 資料中心故障與網路分區.
2. **高並行寫入**: 大量用戶端同時寫入同一個鍵, 且多個不同節點並行協調這些更新.

從可用性與系統效率角度看, 應盡量降低版本分歧數, 因為無法語法調和的版本會交由業務邏輯做語意調和, 增加服務運算負擔. 論文對線上 **購物車服務** 進行了 24 小時剖析, 統計每次讀取回傳的版本數量分佈:

- **99.94%** 的請求僅看到 **1 個版本** (無分歧!)
- **0.00057%** 的請求看到 **2 個版本**
- **0.00047%** 的請求看到 **3 個版本**
- **0.00009%** 的請求看到 **4 個版本**

這證實了生產環境中版本分歧極為罕見. 更令人意外的維運洞察是: **版本分歧數量的上升, 主要並非由系統故障引起, 而是由針對單一鍵的並行寫入者增加所導致** — 且這類高並行寫入幾乎都是由 **自動化機器人程式 (Busy Robots)** 觸發, 而非真實人類顧客 (論文因商業機密未詳述細節).

### 6.4 Client-driven or Server-driven Coordination (用戶端驅動 vs 伺服器端驅動協調)

在預設的 **伺服器端驅動 (Server-driven)** 模式下, 請求先經負載平衡器隨機派發至環上任一節點:
- **任何** Dynamo 節點皆可擔任 `get()` 讀取協調者.
- **`put()` 寫入協調者則限制必須是該鍵當前 Preference List 中的節點** — 原因是這些節點負有產生能因果涵蓋舊版本之新 Vector Clock 的職責 (避免過多非偏好節點介入導致時鐘膨脹). *(註: 若該 Dynamo 實例採用實體時間戳 LWW 而非 Vector Clock, 則任何節點皆可協調寫入.)*

**替代方案 — 用戶端驅動協調 (Client-driven Coordination)**:
將請求協調狀態機搬移至用戶端函式庫在本地執行:
- 用戶端透過 **拉取 (Pull) 機制**, 每 **10 秒** 隨機挑選一台 Dynamo 節點下載最新成員狀態視圖, 據此在本地計算任意鍵的 Preference List.
  - 選擇 Pull 而非 Push 的原因: 在龐大用戶端數量下擴展性更好, 且伺服器無須為每個用戶端維護狀態.
  - 最壞情況下用戶端會暴露在最多 10 秒的過時成員表; 但若用戶端偵測到成員表過時 (例如部分目標節點無法連線), 會 **立即主動重新整理**.
- 讀取請求直接由用戶端協調並直連目標副本, 省去負載平衡器與隨機轉發的額外網路跳躍; 寫入請求則直發給 Preference List 中的節點 (若採時間戳版本控制甚至可由用戶端本地協調).
- **額外紅利**: 不再需要硬體/軟體負載平衡器 — 鍵值經雜湊均勻分散至各節點的特性已隱含保證了公平的負載分佈.

```mermaid
flowchart LR
    subgraph ServerDriven["Server-driven Coordination (預設)"]
        direction LR
        C1["Client"] --> LB["Load Balancer"]
        LB --> RN["隨機 Dynamo 節點 (若非 Top-N 則須轉發)"]
        RN -- "額外網路跳躍 (+1 hop)" --> Coord1["Preference List Coordinator"]
        Coord1 --> Rep1["其他 Replicas"]
    end

    subgraph ClientDriven["Client-driven Coordination (省去 LB 與轉發)"]
        direction LR
        C2["Partition-aware Client (本地狀態機 + 每 10s Pull 成員表)"] -- "直接路由 (0 額外跳躍)" --> Coord2["Preference List 節點 / Replicas"]
    end
```
> 補充圖解: 比較 Server-driven 與 Client-driven 兩種協調架構的請求路徑差異, 解釋為何後者能大幅削減 p99.9 延遲.

#### Table 2: Server-driven vs Client-driven 協調效能實測 (24 小時觀測)

*(整理自論文 Table 2, p. 218)*

| 協調方式 (Approach) | 99.9th 讀取延遲 (ms) | 99.9th 寫入延遲 (ms) | 平均讀取延遲 (ms) | 平均寫入延遲 (ms) |
| --- | ---: | ---: | ---: | ---: |
| **Server-driven** | 68.9 | 68.5 | 3.9 | 4.02 |
| **Client-driven** | **30.4** | **30.4** | **1.55** | **1.9** |
| **延遲降幅** | **-38.5 ms (-55.9%)** | **-38.1 ms (-55.6%)** | **-2.35 ms (-60.3%)** | **-2.12 ms (-52.7%)** |

由 Table 2 可見, Client-driven 協調將 **99.9th 百分位延遲縮減超過 30 ms**, 平均延遲亦降低 2–4 ms. 原因在於消除了負載平衡器開銷與隨機派發所造成的額外網路跳躍; 且由於負載平衡器與多跳網路都會額外引入延遲變異數, Client-driven 對 **99.9th 百分位延遲的改善幅度遠大於平均值**. (同時表中的平均延遲遠低於 p99.9, 歸功於儲存引擎快取與寫入緩衝的高命中率.)

### 6.5 Balancing Background vs. Foreground Tasks (背景任務與前景任務的資源平衡)

每台 Dynamo 節點除了處理一般前景 (Foreground) 的 `get()`/`put()` 請求外, 還必須執行各類背景 (Background) 任務, 包含 **副本同步 (Anti-Entropy)** 與 **資料移交 (Hinted Handoff 或新增/移除節點)**. 早期生產環境中, 這些背景任務引發了嚴重的資源競爭 (Resource Contention), 直接衝擊前景請求效能.

為此, Dynamo 替背景任務導入了基於 **回饋迴圈 (Feedback Loop)** 的 **准入控制機制 (Admission Control Mechanism)**:
1. 所有背景任務共享資源 (例如底層資料庫) 的執行時間切片 (Runtime Slices), 執行前須向 Admission Controller 預約配額.
2. Admission Controller 持續監控 **前景 `get()`/`put()` 操作** 的資源存取表現, 包含:
   - 磁碟操作延遲 (Disk Operation Latencies).
   - 因鎖競爭 (Lock Contention) 或交易逾時導致的資料庫存取失敗次數.
   - 請求佇列等待時間 (Request Queue Wait Times).
3. 控制器檢查追蹤視窗內 (Trailing Time Window) 的延遲或失敗百分位數是否逼近預設閾值 — 例如檢查 **過去 60 秒內第 99 百分位數 (p99) 的資料庫讀取延遲** 是否接近 **50 ms** 閾值.
4. 依據比對結果評估前景資源餘裕, 動態調高或調降分配給背景任務的時間切片數量, 確保背景維護作業不干擾關鍵的前景 SLA.

```mermaid
flowchart LR
    FG["前景任務 get() / put()"] --> MON["監控前景磁碟延遲, 鎖競爭與佇列等待 (例: 過去 60s p99)"]
    MON --> CHK{"逼近預設閾值 (例: 50 ms)?"}
    CHK -- "接近或超過閾值" --> DEC["縮減背景時間切片 (限制背景侵入)"]
    CHK -- "資源充裕" --> INC["增加背景時間切片 (加速同步與移交)"]
    DEC --> AC["Admission Controller 資源切片配額池"]
    INC --> AC
    AC --> BG["背景任務: Anti-Entropy / Hinted Handoff / Bootstrapping"]
```
> 補充圖解: 對應論文第 6.5 節, 展示 Dynamo 以滑動視窗監控前景 p99 延遲來動態調節背景任務資源切片的 Admission Control 回饋迴圈.

### 6.6 Discussion (總結討論)

經過兩年的 Amazon 內部生產實戰驗證:
- **極高可用性與零資料遺失**: 應用程式獲得無逾時成功回應的比例高達 **99.9995%**, 且截至論文發表為止 **從未發生任何資料遺失事件 (No Data Loss Event)**.
- **開發者心智負擔實務評估**: 雖然 Dynamo 將一致性與衝突調和邏輯暴露給開發者, 乍看之下增加了應用層複雜度, 但因為 Amazon 平台本就以高可用為導向, 既有服務早已設計成能處理各種故障與不一致, 因此將既有服務遷移至 Dynamo 相當順暢; 對全新應用而言, 僅須在設計初期審慎選擇契合商業場景的衝突解決機制即可.
- **完整成員模型 (Full Membership Model) 的擴展邊界**: Dynamo 讓每個節點透過 Gossip 維護全叢集路由表 (Zero-hop DHT), 在 **數百台節點** 規模下運作極佳. 然而, 若要擴展至 **數萬台節點**, 維護與 Gossip 完整路由表的開銷會隨叢集規模成長而難以承受. 論文指出, 未來可透過引入 **階層式擴展 (Hierarchical Extensions)** 或借鏡 $O(1)$ DHT 系統來突破此瓶頸.

---

## 7. Conclusions (結論)

本論文完整闡述了 Dynamo — 一套服務於 Amazon.com 多項核心電商服務的高可用, 可擴展分散式鍵值儲存系統. Dynamo 成功挺過了伺服器當機, 整座資料中心失效與網路分區等考驗, 支援漸進式彈性擴縮容, 並透過 $(N, R, W)$ 參數讓各服務團隊自由微調效能, 持久性與一致性 SLA.

Dynamo 在全球最嚴苛的生產環境中持續穩定運行的實績證明: **將多項去中心化技術 (Consistent Hashing, Vector Clocks, Sloppy Quorum, Hinted Handoff, Merkle Tree Anti-Entropy, Gossip Membership) 妥善組合與調校, 最終一致性儲存系統完全足以成為支撐極致高可用應用的核心基石**.

---

## 來源與補充圖表對照

- **原始論文**: Giuseppe DeCandia, Deniz Hastorun, Madan Jampani, Gunavardhan Kakulapati, Avinash Lakshman, Alex Pilchin, Swaminathan Sivasubramanian, Peter Vosshall, and Werner Vogels, *Dynamo: Amazon's Highly Available Key-value Store*, Proceedings of 21st ACM SIGOPS Symposium on Operating Systems Principles (SOSP '07), October 14–17, 2007, pp. 205–220 ([reference/amazon-dynamo-sosp2007.pdf](../reference/amazon-dynamo-sosp2007.pdf)).
- **論文原圖截圖 (8 張)**: `dynamo-fig1-soa-architecture.png` (Fig. 1), `dynamo-fig2-ring-partitioning.png` (Fig. 2), `dynamo-fig3-vector-clock-evolution.png` (Fig. 3), `dynamo-fig4-latencies-peak.png` (Fig. 4), `dynamo-fig5-buffered-writes.png` (Fig. 5), `dynamo-fig6-imbalance-ratio.png` (Fig. 6), `dynamo-fig7-three-strategies.png` (Fig. 7), `dynamo-fig8-strategy-efficiency.png` (Fig. 8).
- **補充繪製圖解 (3 張 PNG + 3 張 Mermaid)**:
  - `dynamo-supp-hinted-handoff.png`: 補充第 4.6 節 Sloppy Quorum 與 Hinted Handoff 兩階段流程.
  - `dynamo-supp-merkle-antientropy.png`: 補充第 4.7 節 Merkle Tree 反熵逐層比對與剪枝同步流程.
  - `dynamo-supp-node-join-transfer.png`: 補充第 4.9 節新節點 `X` 加入時的鍵區間移交對照與確認回合.
  - 內嵌 Mermaid 圖: 第 4.5 節 `put()`/`get()` 與 Read Repair 時序圖, 第 6.4 節 Server-driven vs Client-driven 路徑圖, 第 6.5 節 Admission Control 回饋迴圈圖.
