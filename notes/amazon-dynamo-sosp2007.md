# Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007 論文全文翻譯與技術精讀筆記)

本筆記依照原論文章節與段落順序, 完整翻譯 *Dynamo: Amazon's Highly Available Key-value Store* (Giuseppe DeCandia et al., Amazon.com, SOSP '07, October 2007, 原檔位於 [reference/amazon-dynamo-sosp2007.pdf](../reference/amazon-dynamo-sosp2007.pdf)), 僅略過版權宣告, 致謝名單與文末完整書目. 全文以流暢好讀的繁體中文還原作者每一段論證脈絡, 保留關鍵英文專有名詞與原論文全部圖表; 凡名詞對應本課程既有筆記處皆附上直達連結, 並以引文區塊 (`> 技術補充:`) 與自繪圖解補足論文未詳述的演算法細節與故障情境, 讓讀者能兼顧"忠實精讀原文"與"徹底吃透工程機制".

---

## Abstract (摘要)

在大規模環境下維持系統可靠性 (Reliability), 是全球最大電子商務營運平台之一 Amazon.com 所面臨的最大挑戰之一; 即便是極其輕微的服務中斷 (Outage), 也會造成顯著的財務後果並衝擊顧客信任. Amazon.com 平台為全球眾多網站提供服務, 其底層建構於遍布世界各地多座資料中心 (Data Centers) 的數萬台伺服器與網路元件之上. 在如此龐大的規模下, 無論大小軟硬體元件隨時都在持續故障, 因此 **如何在面對這些故障時管理持久化狀態 (Persistent State)**, 直接主導了軟體系統的可靠性與可擴展性 (Scalability).

本論文介紹 **Dynamo** 的設計與實作 — 一套高可用性 (Highly Available) 的鍵值儲存系統 (Key-Value Storage System), 供 Amazon 多項核心服務用來提供"永遠在線 (always-on)"的使用者體驗. 為了達成此等級的可用性, Dynamo 在特定故障情境下選擇犧牲一致性 ([Ch05: CAP 定理與最終一致性](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)). 它大量運用 **物件版本控制 (Object Versioning)** 與 **應用程式輔助的衝突解決 (Application-Assisted Conflict Resolution)**, 以一種新穎的方式為開發者提供資料存取介面.

---

## 1. Introduction (簡介)

Amazon 營運著一座全球性的電子商務平台, 在尖峰時段透過分布於世界各地多座資料中心的數萬台伺服器, 為數千萬名顧客提供服務. Amazon 平台在效能 (Performance), 可靠性 (Reliability) 與效率 (Efficiency) 方面都背負嚴格的營運要求, 同時為了支撐業務的持續成長, 平台也必須具備高度可擴展性 (Highly Scalable). 在這些需求中, 可靠性是最關鍵的一環, 因為哪怕是最短暫的停機中斷, 都會帶來巨大的財務損失並傷害顧客的信任.

我們團隊從長期維運 Amazon 平台中學到的一項重要教訓是: **一套系統的可靠性與可擴展性, 高度取決於其應用程式狀態 (Application State) 如何被管理**. Amazon 採用高度去中心化, 鬆耦合的服務導向架構 (Service-Oriented Architecture, SOA), 整個平台由數百個獨立服務共同組成. 在這樣的環境裡, 系統對"永遠可用 (always available)"的儲存技術有著特別迫切的需求. 舉例來說, 即使底層硬碟正在損壞, 網路路由正在震盪抖動 (flapping), 甚至整座資料中心遭到龍捲風摧毀, 顧客仍然必須能夠檢視購物車並將商品加入購物車. 因此, 負責管理購物車的服務要求其資料儲存層必須 **永遠可寫且可讀**, 並且資料必須跨越多座資料中心保持可用.

在由數百萬個軟硬體元件構成的基礎設施中, 處理故障是我們運作的標準常態 (Standard Mode of Operation); 在任何給定的時間點, 總是存在一小部分但不可忽視數量的伺服器與網路元件正在發生故障 ([Ch00: Partial Failure](glossary.md#chapter-00--course-introduction-p1p17)). 正因如此, Amazon 的軟體系統必須被建構為"將故障處理視為正常路徑 (Normal Case)", 且不得因此影響系統的可用性或效能.

為了滿足可靠性與擴展需求, Amazon 開發了多種儲存技術, 其中最廣為人知的當屬 Amazon Simple Storage Service (對外公開服務, 即 Amazon S3). 本論文介紹的是另一套為 Amazon 平台打造的高可用, 可擴展分散式資料儲存系統 — **Dynamo** 的設計與實作. Dynamo 用於管理那些對可靠性有極高要求, 且必須對 **可用性 (Availability), 一致性 (Consistency), 成本效益 (Cost-Effectiveness) 與效能 (Performance)** 之間的取捨 (Tradeoffs) 進行精細控制的服務狀態. Amazon 平台上存在極為多樣化的應用程式, 各自擁有不同的儲存需求; 其中特定一類關鍵應用需要的是一種具備高度彈性的儲存技術, 能讓應用設計者依據上述取捨自由配置資料儲存層, 從而以最具成本效益的方式達成高可用性與有保證的效能表現.

在 Amazon 平台上, 有許多服務只需要對資料儲存執行 **主鍵存取 (Primary-Key Access)**. 對於暢銷書清單 (Best Seller Lists), 購物車 (Shopping Carts), 顧客偏好設定 (Customer Preferences), 工作階段管理 (Session Management), 銷售排行 (Sales Rank) 以及商品目錄 (Product Catalog) 等眾多服務而言, 採用關聯式資料庫 (Relational Database) 的傳統做法不僅會造成資源低效, 還會限制系統的擴展能力與可用性. Dynamo 提供了一個極簡的"僅限主鍵 (Primary-Key Only)"介面, 正好契合這些應用的需求.

Dynamo 綜合運用了多項廣為人知的經典技術來達成可擴展性與高可用性: 資料透過 **一致雜湊 (Consistent Hashing)** ([Ch04: Chord 一致雜湊環](04-peer-to-peer-gossip.md#6-chord-ring-finger-table-與完整-lookup)) 進行分區與複寫; 一致性藉由 **物件版本控制 (Object Versioning)** ([Ch01: Vector Clock](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史)) 來輔助維護; 更新期間副本之間的一致性則透過 **類法定人數 (Quorum-like)** 技術 ([Ch02: Majority Quorum](02-fault-tolerance-paxos-raft.md#4-majority-quorum-相交為何必要而不充分)) 與去中心化的副本同步協定 (**Anti-Entropy** ([Ch04: Gossip 與 Anti-Entropy](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件))) 來維繫; 此外, Dynamo 採用基於 **Gossip** ([Ch04: Gossip 協定](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)) 的分散式故障偵測與成員管理協定. Dynamo 是一套徹底去中心化的系統, 幾乎不需要人工干預管理: 儲存節點可以在無須任何手動分區或手動資料重新分配的情況下, 直接加入或移出 Dynamo.

在論文發表前的一年裡, Dynamo 已經成為 Amazon 電商平台多項核心服務的底層儲存技術. 在繁忙的節慶購物旺季期間, 它能夠高效率地擴展以承載極端尖峰負載且全程零停機 (Zero Downtime). 例如, 維護購物車的服務 (Shopping Cart Service) 處理了數千萬次請求, 單日即完成超過 300 萬筆結帳交易; 而管理工作階段狀態的服務 (Session State Service) 則同時承載了數十萬個活躍工作階段.

本論文對研究社群最主要的貢獻, 在於系統性評估如何將多項既有的分散式技術有機組合成一套單一的高可用系統. 它證明了一套 **最終一致性 (Eventually-Consistent)** ([Ch05: Eventual Consistency](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)) 的儲存系統確實能夠在要求極度嚴苛的生產環境應用中成功運作; 同時也分享了針對極端嚴格效能需求調校這些技術的實戰洞察.

論文後續結構如下: 第 2 節介紹背景與系統需求; 第 3 節回顧相關研究; 第 4 節闡述系統架構設計; 第 5 節說明實作細節; 第 6 節詳述在生產環境運行 Dynamo 所累積的實戰經驗與教訓; 第 7 節總結全文. 論文中部分段落為了保護 Amazon 的商業利益而隱去絕對數字細節, 因此第 6 節的資料中心內部與跨資料中心延遲, 第 6.2 節的絕對請求速率, 以及第 6.3 節的停機時長與工作負載, 皆以彙總指標 (Aggregate Measures) 而非絕對數值呈現.

---

## 2. Background (背景)

Amazon 的電子商務平台由數百個協同運作的服務組成, 涵蓋從商品推薦, 訂單履行到詐欺偵測等各式功能. 每個服務都透過明確定義的介面暴露功能並經由網路存取, 並部署在橫跨全球多座資料中心的數萬台伺服器基礎設施上. 這些服務可分為兩大類:
- **無狀態服務 (Stateless Services)**: 主要負責彙整 (Aggregate) 來自其他服務的回應.
- **有狀態服務 (Stateful Services)**: 針對儲存在持久化儲存 (Persistent Store) 中的狀態執行商業邏輯, 進而產生回應.

傳統上, 生產系統習慣將狀態儲存在關聯式資料庫 (RDBMS) 中. 然而對於許多最常見的狀態持久化使用模式而言, 關聯式資料庫遠非理想解. 這些服務絕大多數僅需依照主鍵存入與取出資料, 完全不需要 RDBMS 所提供的複雜關聯查詢與管理功能; 這些多餘的功能不僅需要昂貴的高階硬體與高度專業的人員來維運, 使整體方案極為低效, 而且當時可用的資料庫複寫技術選擇有限, 通常還會為了強一致性而犧牲可用性. 儘管近年資料庫技術有所進展, 要將關聯式資料庫水平擴展 (Scale-out) 或採用智慧分區機制達成負載平衡, 依然十分困難.

本論文所描述的 Dynamo 正是為了解決這類關鍵服務需求而生的高可用資料儲存技術: 它提供簡潔的鍵值 (Key/Value) 介面, 具備明確界定一致性視窗的高可用性, 高效率的資源使用率, 以及能輕鬆因應資料量或請求量成長的簡單水平擴展機制. **每一個使用 Dynamo 的服務, 都會運行各自獨立的 Dynamo 實例 (Instances)**.

### 2.1 System Assumptions and Requirements (系統假設與需求)

針對這類服務所設計的儲存系統, 必須滿足以下四組系統假設與需求:

1. **查詢模型 (Query Model)**:
   對由唯一鍵 (Unique Key) 識別的單一資料項目執行簡單的讀取 (Read) 與寫入 (Write) 操作. 狀態以二進位大型物件 (Binary Objects, 即 Blobs) 的形式存放並由唯一鍵識別. **不存在跨越多個資料項目的操作**, 也不需要關聯式綱要 (Relational Schema). 此項需求源於一項實際觀察: Amazon 平台上有相當高比例的服務只需這個簡單的查詢模型即可正常運作, 不需要關聯式結構. 此外, Dynamo 鎖定的應用所儲存的物件尺寸相對較小, 通常 **小於 1 MB**.

2. **ACID 特性 (ACID Properties)** ([Ch05: ACID 與 Isolation](05-consistency-replication-transactions.md#4-從單一變數複寫跨入分散式交易-acid-與深入剖析-isolation)):
   ACID (Atomicity 原子性, Consistency 一致性, Isolation 隔離性, Durability 持久性) 是一組用來保證資料庫交易 (Transactions) 可靠處理的性質; 在資料庫脈絡下, 對資料的單一邏輯操作稱為一筆交易. Amazon 的實務經驗顯示, 提供完整 ACID 保證的資料儲存系統往往可用性較差 — 這一點在工業界與學術界都已獲得廣泛承認. 因此, Dynamo 鎖定的是那些 **只要能換取高可用性, 就願意在較弱一致性 (ACID 中的 "C") 下運作** 的應用. **Dynamo 不提供任何隔離性 (Isolation) 保證** ([Ch05: Isolation](05-consistency-replication-transactions.md#43-isolation-隔離性-隱藏未提交的中間狀態)), 並且 **僅允許單鍵更新 (Single-Key Updates)**.

> 技術補充: 請特別留意本課程 [Ch05: ACID 一致性與 CAP 一致性的嚴格區分](05-consistency-replication-transactions.md#42-consistency-acid-一致性-與-cap-一致性的嚴格區分). 原文在此直接稱放寬 "the C in ACID", 但以現代分散式系統理論更精確地說, Dynamo 放寬的其實是"跨多副本的強一致性 (CAP 的 C / Linearizability)"以及多物件交易隔離性 (Isolation), 讓應用層自行透過合併邏輯維護業務不變量.

3. **效率 (Efficiency)**:
   系統必須能在一般商用硬體 (Commodity Hardware) 基礎設施上運作. 在 Amazon 平台上, 各項服務都面臨極為嚴格的延遲要求, 而且這些要求通常是依照延遲分佈的 **第 99.9 百分位數 (99.9th percentile)** 來衡量的. 由於存取持久化狀態在服務運作中扮演核心角色, 儲存系統本身必須有能力滿足如此嚴苛的 SLA (見第 2.2 節). 各服務也必須能夠依照自身需求配置 Dynamo, 使其持續達成延遲與吞吐量目標 — 其中的核心取捨落在 **效能, 成本效益, 可用性與持久性 (Durability) 保證** 之間.

4. **其他假設 (Other Assumptions)**:
   Dynamo 僅供 Amazon 內部服務使用. 其運作環境假設為 **非惡意 (Non-hostile) 的受信任環境**, 因此不包含身份驗證 (Authentication) 或授權 (Authorization) 等安全性需求. 再者, 由於每個服務皆使用各自獨立的 Dynamo 實例, 其初始設計目標規模鎖定在 **最多數百台儲存主機 (Hundreds of Storage Hosts)**. 關於 Dynamo 的擴展性限制與潛在擴展方案, 將於第 6.6 節進一步討論.

### 2.2 Service Level Agreements (SLA) (服務層級協議)

為了保證最上層的應用程式能夠在有界時間 (Bounded Time) 內交付功能, 平台呼叫鏈中的每一個相依元件都必須在更緊縮的時間界限內完成回應. 用戶端與服務之間會簽訂 **服務層級協議 (Service Level Agreement, SLA)** — 一份正式協商的合約, 明訂多項系統特性, 其中最核心的項目是 **用戶端針對特定 API 的預期請求速率分佈**, 以及 **在該負載條件下的預期服務延遲**. 一個簡單的 SLA 範例如下: 某服務保證在尖峰用戶端負載達 **每秒 500 次請求 (500 req/s)** 的條件下, **99.9% 的請求都能在 300 ms 內獲得回應**.

在 Amazon 去中心化的服務導向基礎設施中, SLA 扮演舉足輕重的角色. 舉例而言, 使用者對任一電商網站送出的一次網頁請求, 通常需要頁面渲染引擎 (Page Rendering Engine) 向 **超過 150 個服務** 發送請求才能組裝出最終回應. 這些服務往往各自又有其他相依服務, 因此單一應用的呼叫圖 (Call Graph) 跨越兩層以上屢見不鮮. 為了讓最上層的頁面渲染引擎能對網頁交付時間維持明確上界, 整個呼叫鏈中的每一個服務都必須嚴格遵守自己的效能合約.

下圖 Figure 1 展示了 Amazon 平台架構的抽象視圖: 動態網頁內容由頁面渲染元件 (Page Rendering Components) 產生, 它們會進一步透過請求路由層 (Request Routing) 查詢眾多後端服務. 每個服務可以使用不同的資料儲存系統 (例如各自專屬的 Dynamo 實例, Amazon S3 或其他資料庫) 來管理自身狀態, 且這些資料儲存 **只能在所屬服務的邊界內存取 (不可跨服務直連)**. 部分服務扮演 **聚合者 (Aggregator Services)** 的角色, 呼叫多個其他服務來組裝複合回應; 這些聚合服務通常是無狀態的 (Stateless), 但會大量運用快取 (Caching).

![Figure 1: Service-oriented architecture of Amazon's platform](../assets/diagrams/dynamo-fig1-soa-architecture.png)
> 來源: 論文原圖 Figure 1 (p. 207) — Amazon 平台的服務導向架構 (SOA) 抽象視圖.

業界制定效能導向 SLA 的常見做法, 是使用 **平均值 (Average), 中位數 (Median) 與預期變異數 (Expected Variance)** 來描述. 然而 Amazon 發現, 如果我們的目標是打造一套讓 **所有顧客** (而不僅僅是多數顧客) 都擁有良好體驗的系統, 這些傳統指標遠遠不夠. 舉例來說, 當平台大量採用個人化推薦技術時, **擁有較長購物歷史紀錄的顧客需要更多計算處理**, 這會直接影響延遲分佈的高端尾端 (High-end / Tail). 若 SLA 只用平均或中位數回應時間來規範, 根本無法照顧到這群極為重要的忠實顧客群體的體驗!

為了解決此問題, Amazon 一律在延遲分佈的 **第 99.9 百分位數 (99.9th percentile)** 定義並量測 SLA. 之所以選擇 99.9% 而非更高的百分位數 (例如 99.99% 或 99.999%), 是基於嚴謹的成本效益分析 (Cost-Benefit Analysis) — 分析結果顯示, 想要把尾端效能再往上推升超過 99.9%, 所需投入的成本將會急劇暴增. Amazon 生產系統的長期經驗證明, 與以平均值或中位數制定 SLA 的系統相比, 針對 99.9% 優化能帶來顯著更佳的整體顧客體驗.

正因如此, 本論文中會反覆出現第 99.9 百分位數的數據, 這反映出 Amazon 工程師從顧客體驗出發, 對效能精益求精的執著. 雖然為了方便與其他習慣報告平均值的論文做比較, 本文在適當之處仍會一併列出平均值, 但 Amazon 所有的工程設計與最佳化心力 **絕非聚焦在平均值上**; 論文中多項關鍵技術 (例如第 5 節將介紹的"寫入協調者的負載平衡選擇"), 完全是為了精準控制 99.9th 百分位數效能而設計的.

對於商業邏輯相對輕量 (Lightweight) 的服務而言 (Amazon 平台上多數服務皆屬此類), 儲存系統往往是決定服務整體 SLA 的最關鍵因素, 狀態管理成了服務 SLA 的主要組成部分. 因此, Dynamo 最核心的設計考量之一, 就是把持久性與一致性等系統屬性的控制權交給各服務團隊, 讓各服務能夠自行在 **功能性, 效能與成本效益** 之間做出最適合自己的權衡.

> 技術補充: 為什麼 150 個後端服務平行呼叫時一定要盯緊 p99.9? 這裡藏著經典的 **尾端延遲放大效應 (Tail Latency Amplification)**! 若頁面渲染必須等 150 個獨立服務全部回覆 (Fan-out = 150), 即使單一服務的慢請求機率只有 1% (即只保 p99), 整頁至少撞到 1 個慢服務的機率就會暴增至 $1 - 0.99^{150} \approx 77.9\%$; 只有把單一服務壓到 p99.9 (慢請求機率 0.1%), 整頁撞到慢服務的機率才能壓低至 $1 - 0.999^{150} \approx 13.9\%$. 這正是 Amazon 不惜一切優化 p99.9 的數學根源!

### 2.3 Design Considerations (設計考量)

商業系統中傳統的資料複寫演算法, 通常會執行 **同步副本協調 (Synchronous Replica Coordination)** 以提供強一致性 ([Ch05: Strict Consistency 與 Linearizability](05-consistency-replication-transactions.md#21-strict-consistency-與-linearizability)) 的資料存取介面. 然而為了達到這等級的一致性, 這些演算法被迫在特定故障情境下犧牲資料的可用性: 與其承擔回應可能不正確的不確定性風險, 系統寧可將資料設為"不可用 (Unavailable)", 直到完全確定答案正確為止. 從最早期的分散式複寫資料庫研究 [2, 11] 以及 CAP 定理 ([Ch05: CAP 定理](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)) 就已廣為人知: **只要存在網路故障的可能性, 強一致性與高資料可用性便無法同時達成**. 因此, 系統與應用程式必須清楚認知在不同條件下究竟能保證哪些性質.

對於容易遭遇伺服器與網路故障的系統, 可以藉由採用 **樂觀複寫技術 (Optimistic Replication Techniques)** 來提升可用性: 允許資料變更在背景非同步傳播至其他副本, 並容忍節點失聯期間的並行獨立運作 (Concurrent, Disconnected Work). 此做法帶來的挑戰在於它可能產生彼此衝突的更新, 系統必須偵測並解決這些衝突. 衝突解決過程引出兩個核心設計問題: **何時解決 (When to resolve)** 以及 **由誰解決 (Who resolves)**. Dynamo 被設計為一套 **最終一致性 (Eventually Consistent)** 的資料儲存 — 亦即所有更新最終都會抵達所有副本.

第一個關鍵設計決策是決定 **何時 (When)** 執行更新衝突解決, 也就是衝突應該在 **讀取時 (Reads)** 還是 **寫入時 (Writes)** 解決:
- 許多傳統資料儲存選擇在 **寫入期間** 解決衝突, 以維持讀取邏輯簡單 [7]. 在這類系統中, 如果資料儲存在當下無法聯繫到全部 (或多數) 副本, 寫入操作就可能遭到拒絕.
- 相對地, Dynamo 鎖定的是 **"永遠可寫 (Always Writeable)"** 的設計空間 (亦即針對寫入操作提供極高可用性的資料儲存). 對 Amazon 的許多服務來說, 拒絕顧客的更新會直接導致糟糕的使用者體驗. 例如, 購物車服務必須允許顧客即使在網路與伺服器故障期間, 也能順利將商品加入購物車或從中移除. 這項硬性需求迫使我們 **將衝突解決的複雜度全面推向讀取端 (Reads)**, 以確保寫入請求絕不會遭到拒絕.

第二個關鍵設計決策是決定 **由誰 (Who)** 執行衝突解決, 選項分為 **資料儲存層 (Data Store)** 或 **應用程式 (Application)**:
- 如果交由 **資料儲存層** 解決, 其可用手段相當有限, 通常只能套用像 **"最後寫入勝出 (Last Write Wins, LWW)"** [22] ([Ch05: Conflict Detection vs Resolution](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)) 這類簡單規則來裁決衝突更新.
- 反之, 由於 **應用程式** 了解自身的資料綱要與業務語意, 它能夠決定最適合顧客體驗的衝突解決方式. 例如, 維護顧客購物車的應用程式可以選擇將兩個衝突版本的購物車"合併 (Merge)", 並回傳單一整合後的購物車. 儘管如此彈性十足, 仍有部分應用開發者不願自行撰寫衝突解決機制, 選擇將其下推回資料儲存層, 此時 Dynamo 便套用如"最後寫入勝出"等內建簡單策略.

除了上述核心決策外, Dynamo 的設計還堅守以下四項重要原則:

- **漸進式擴展 (Incremental Scalability)**: Dynamo 必須能夠一次僅向外擴展一台儲存主機 (此後統一稱為"節點 / node"), 並將對系統維運人員以及系統本身的衝擊降到最低.
- **對稱性 (Symmetry)**: Dynamo 中的每一個節點都必須承擔與其他同儕節點完全相同的職責集合; 系統中不應存在任何擔當特殊角色或背負額外職責的特殊節點 (無單一 Master). 依我們的實務經驗, 對稱性能大幅簡化系統的佈建 (Provisioning) 與維護流程.
- **去中心化 (Decentralization)**: 作為對稱性的自然延伸, 設計應優先採用去中心化的點對點 (Peer-to-Peer) 技術, 而非集中式控制 (Centralized Control). 過去 Amazon 曾多次因集中式控制元件失效而引發重大停機事故, 因此我們的目標是盡一切可能避免集中控制, 這也造就了一套更簡單, 更具擴展性且更可靠的系統.
- **異質性 (Heterogeneity)**: 系統必須能夠善用底層基礎設施的硬體異質性 — 也就是說, 工作負載的分配必須與個別伺服器的硬體能力成正比. 這一點至關重要, 它讓我們能直接加入更高容量的新一代伺服器, 而不必被迫一口氣淘汰升級全叢集的所有舊主機.

---

## 3. Related Work (相關研究)

### 3.1 Peer to Peer Systems (對等網路系統)

過去已有多套點對點 (Peer-to-Peer, P2P) 系統探討過資料儲存與分發問題. 第一代 P2P 系統 (如 Freenet 與 Gnutella) 主要作為檔案分享系統使用, 屬於 **非結構化 P2P 網路 (Unstructured P2P Networks)** ([Ch04: Napster 與 Gnutella](04-peer-to-peer-gossip.md#2-從-multicast-napster-到-gnutella)): 節點之間的覆疊連線 ([Ch04: Overlay Network](04-peer-to-peer-gossip.md#1-從一個檔案請求看懂-p2p-與-overlay)) 是任意建立的, 搜尋查詢通常必須透過全網泛洪 (Flooding) 來尋找盡可能多持有該資料的節點.

P2P 系統隨後演進至第二代, 亦即廣為人知的 **結構化 P2P 網路 (Structured P2P Networks)** ([Ch04: DHT](04-peer-to-peer-gossip.md#4-dht-把查找問題放進可維護的座標空間)). 這類網路採用全域一致的協定, 確保任意節點都能有效率地將搜尋查詢路由至持有目標資料的節點. 像 Pastry [16] 與 **Chord** [20] ([Ch04: Chord 路由與 Finger Table](04-peer-to-peer-gossip.md#6-chord-ring-finger-table-與完整-lookup)) 等系統透過路由機制保證查詢能在有界跳數 (如 $O(\log N)$ hops) 內獲得回應. 為了減少多跳路由 (Multi-hop Routing) 帶來的額外延遲, 部分 P2P 系統 (例如 Beehive [14]) 則採用 $O(1)$ 路由, 讓每個對等節點在本地維護足夠的路由資訊, 以便在常數跳數內將資料存取請求直接導向正確的目標節點.

在這些路由覆疊網路之上, 學界進一步建構了如 **OceanStore** [9] 與 **PAST** [17] 等儲存系統:
- **OceanStore** 提供全球性的交易式持久化儲存服務, 支援針對廣泛複寫資料的序列化更新 (Serialized Updates). 為了容許並行更新同時避開廣域鎖定 (Wide-area Locking) 固有的諸多難題, 它採用基於衝突解決的更新模型 (衝突解決最早在 Bayou [21] 中引入以降低交易中止率): OceanStore 先處理一連串更新, 為其選出一個全域全序 (Total Order), 再依該順序原子性地套用. 值得注意的是, OceanStore 是為"資料複寫於不受信任基礎設施"的環境所建構的.
- **PAST** 相比之下則是在 Pastry 之上提供一層簡潔的抽象層, 專門儲存持久化且不可變 (Immutable) 的物件, 並假設應用程式會自行在其上建立所需的儲存語意 (例如可變檔案).

### 3.2 Distributed File Systems and Databases (分散式檔案系統與資料庫)

為了效能, 可用性與持久性而將資料分散儲存, 在檔案系統與資料庫社群中已被廣泛研究. 相較於僅支援平坦命名空間 (Flat Namespaces) 的 P2P 儲存系統, 分散式檔案系統通常支援階層式命名空間 (Hierarchical Namespaces):

- **Ficus [15] 與 Coda [19]**: 透過犧牲一致性來複寫檔案以換取高可用性, 更新衝突通常交由專門的衝突解決程序處理.
- **Farsite [1]**: 一套不依賴像 NFS 那樣集中式伺服器的分散式檔案系統, 透過複寫達成高可用性與可擴展性.
- **Google File System (GFS) [6]** ([Ch07: HDFS 架構](07-hdfs-mapreduce-yarn-spark.md#21-控制面與資料面分離-namenode-datanode-與-data-pipelining)): 專為承載 Google 內部應用狀態打造的分散式檔案系統, 採用極簡設計 — 由單一 Master 伺服器託管全部中繼資料, 檔案資料則切分為 Chunks 儲存於多台 Chunkservers.
- **Bayou [21]**: 一套分散式關聯式資料庫系統, 允許斷線操作 (Disconnected Operations) 並提供最終資料一致性.

在上述系統中, **Bayou, Coda 與 Ficus** 皆允許斷線操作, 並對網路分區與服務中斷具備韌性. 它們的差異在於衝突解決程序: Coda 與 Ficus 執行 **系統層級 (System-level)** 的衝突解決, 而 Bayou 允許 **應用層級 (Application-level)** 的衝突解決; 不過三者皆保證最終一致性. 與這些系統類似, Dynamo 同樣允許讀寫操作在網路分區期間持續進行, 並透過多種衝突解決機制調和更新衝突.

- **FAB [18] (分散式區塊儲存系統)**: 將大型物件切割為較小區塊, 並以高可用方式儲存每個區塊. 相較之下, 鍵值儲存更適合 Dynamo 的場景, 原因有二: (a) Dynamo 原本就針對相對較小的物件 (尺寸 $< 1\text{ MB}$) 設計, 以及 (b) 鍵值儲存更容易針對個別應用程式進行客製化配置.
- **Antiquity [23]**: 一套為容忍多台伺服器故障而設計的廣域分散式儲存系統, 使用安全日誌 (Secure Log) 維護資料完整性, 將日誌複寫至多台伺服器以保持久性, 並採用 **拜占庭容錯協定 (Byzantine Fault Tolerance, BFT)** ([Ch02: Fault Models](02-fault-tolerance-paxos-raft.md#2-fault-models-與-failure-detection)) 確保資料一致性. 與 Antiquity 相反, Dynamo 建構於可信任環境中, 不將重心放在惡意節點防護與資料加密完整性問題上.
- **Bigtable [3]** ([Ch06: HBase 寬欄模型與 Range Partitioning](06-leveldb-hbase.md#52-分區策略-為什麼-hbase-選-range-partitioning-而不是-dht)): Google 管理結構化資料的分散式儲存系統, 維護一張稀疏, 多維度的排序映射表 (Sparse, Multi-dimensional Sorted Map), 允許應用程式透過多個屬性存取資料. 與 Bigtable 相比, Dynamo 鎖定的是只需純粹鍵值存取的應用, 並將首要焦點放在極致高可用性 — 即使遭遇網路分區或伺服器故障, 更新也絕不遭到拒絕.
- **傳統複寫關聯式資料庫**: 核心焦點在於對複寫資料保證強一致性. 雖然強一致性為應用開發者提供了便利的程式模型, 但這類系統在可擴展性與可用性上皆嚴重受限 [7]; 正因為它們通常提供強一致性保證, 因此無法在網路分區下維持正常寫入服務.

> 技術補充: 快速對照 Dynamo 與上述代表系統的核心定位差異:
>
> | 系統代表 | 命名空間 / 資料模型 | 信任假設 | 一致性與分區取捨 | 與 Dynamo 的關鍵差異 |
> | --- | --- | --- | --- | --- |
> | **Chord / Pastry** | 平坦鍵空間 (DHT) | 開放/去中心化 | 多跳 $O(\log N)$ 路由 | Dynamo 改採 Zero-hop DHT 消除多跳尾端延遲 |
> | **Bayou / Coda / Ficus** | 關聯式 / 階層檔案 | 可容忍斷線 | 最終一致性 + 衝突解決 | Dynamo 簡化為純 Key-Value 並強調低 p99.9 延遲 |
> | **GFS / Bigtable** | 階層檔案 / 多維排序表 | 內部可信任 | 單一 Master / 強一致單列 | Dynamo 無單一 Master, 追求分區下"永遠可寫" |
> | **OceanStore / Antiquity** | 全域物件 / 安全日誌 | 不可信環境 (BFT) | 廣域全序 / 拜占庭容錯 | Dynamo 位於單一可信內部域, 免除 BFT 開銷 |

### 3.3 Discussion (討論: Dynamo 的四大差異與 Zero-hop DHT)

Dynamo 與上述所有去中心化儲存系統的根本差別, 在於其鎖定的四大目標需求:

1. **永遠可寫 (Always Writeable)**: Dynamo 主要針對需要"永遠可寫"資料儲存的應用程式 — 絕不會因為節點故障或並行寫入而拒絕任何更新. 這對眾多 Amazon 核心應用而言是生死攸關的需求.
2. **單一管理域與可信任節點**: 如前所述, Dynamo 建構於單一管理域 (Single Administrative Domain) 的基礎設施內, 系統假設所有參與節點皆為可信任的.
3. **無階層命名空間與複雜綱要**: 使用 Dynamo 的應用既不需要檔案系統常見的階層式命名空間, 也不需要傳統資料庫支援的複雜關聯綱要.
4. **極低尾端延遲與 Zero-hop DHT**: Dynamo 專為對延遲極度敏感的應用打造, 要求至少 99.9% 的讀寫操作都在數百毫秒內完成. 為了滿足如此嚴苛的延遲目標, **我們必須徹底避免將請求透過多個節點逐跳轉送** (這卻是 Chord 與 Pastry 等多數分散式雜湊表系統的典型設計), 因為多跳路由會放大回應時間的變異性, 進而大幅拉高高百分位數 (p99.9) 的延遲. 因此, Dynamo 可以被定性為一套 **零跳躍分散式雜湊表 (Zero-hop DHT)**: 叢集中每個節點都在本地維護足夠完整的路由資訊, 能夠直接將請求一步路由至正確的目標節點.

---

## 4. System Architecture (系統架構)

一套必須在生產環境穩定運作的儲存系統, 其架構非常複雜. 除了實際負責資料持久化的儲存元件之外, 系統還必須對負載平衡 (Load Balancing), 成員管理與故障偵測 (Membership and Failure Detection), 故障恢復 (Failure Recovery), 副本同步 (Replica Synchronization), 過載處理 (Overload Handling), 狀態轉移 (State Transfer), 並行控制與工作排程 (Concurrency and Job Scheduling), 請求編解碼 (Request Marshalling), 請求路由 (Request Routing), 系統監控與告警 (Monitoring and Alarming), 以及組態管理 (Configuration Management) 提供可擴展且強健的解決方案. 由於篇幅無法逐一詳述所有元件的細節, 本章將聚焦於 Dynamo 最核心的分散式系統技術: **分區 (Partitioning), 複寫 (Replication), 版本控制 (Versioning), 成員管理 (Membership), 故障處理 (Failure Handling) 與擴展 (Scaling)**.

下表 Table 1 彙整了 Dynamo 所採用的核心技術及其帶來的優勢:

### Table 1: Summary of techniques used in Dynamo and their advantages

*(譯自論文 Table 1, p. 209)*

| 面對的問題 (Problem) | 採用的技術 (Technique) | 核心優勢 (Advantage) |
| --- | --- | --- |
| **資料分區 (Partitioning)** | **一致雜湊 (Consistent Hashing)** ([Ch04: Chord 雜湊環](04-peer-to-peer-gossip.md#6-chord-ring-finger-table-與完整-lookup)) | 實現漸進式水平擴展 (Incremental Scalability). |
| **寫入高可用性 (High Availability for writes)** | **向量時鐘 (Vector Clocks)** ([Ch01: Vector Clock](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史)) 搭配讀取時調和 (Reconciliation during reads) | 版本中繼資料的大小與更新速率解耦 (Version size is decoupled from update rates). |
| **處理暫時性故障 (Handling temporary failures)** | **寬鬆法定人數 (Sloppy Quorum)** 與 **提示移交 (Hinted Handoff)** | 當部分副本暫時不可用時, 仍能維持高可用性與持久性保證. |
| **從永久性故障恢復 (Recovering from permanent failures)** | 採用 **Merkle Trees** ([Ch09: Merkle Tree](09-blockchain-foundations.md#32-雜湊串鏈-全節點儲存分層與-merkle-tree-輕節點驗證)) 的 **反熵同步 (Anti-Entropy)** ([Ch04: Anti-Entropy](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)) | 在背景高效率地同步彼此分歧的副本. |
| **成員管理與故障偵測 (Membership and failure detection)** | 基於 **Gossip** ([Ch04: Gossip](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)) 的成員管理協定與故障偵測 | 維持節點對稱性, 避免引入集中式註冊表 (Centralized Registry) 儲存成員與節點存活資訊. |

### 4.1 System Interface (系統介面)

Dynamo 透過極為簡潔的介面來儲存與鍵 (Key) 關聯的物件, 僅對外暴露兩個操作: **`get()`** 與 **`put()`**:

- **`get(key)`**: 在儲存系統中定位與該 `key` 關聯的物件副本, 並回傳 **單一物件**, 或在存在衝突版本時回傳 **包含多個衝突版本物件的清單**, 同時連帶回傳一個 **`context`**.
- **`put(key, context, object)`**: 根據關聯的 `key` 決定物件副本應放置的節點位置, 並將副本寫入磁碟.

其中的 **`context`** 封裝了關於該物件的系統中繼資料 (例如物件的版本資訊), 這些內容對呼叫端來說是 **不透明的 (Opaque)**. 系統會將 `context` 資訊與物件本體一同保存, 藉此驗證後續 `put()` 請求中由呼叫端傳入的 `context` 物件是否有效.

Dynamo 將呼叫端提供的 `key` 與 `object` 兩者都視為不透明的位元組陣列 (Opaque Array of Bytes). 系統對 `key` 套用 **MD5 雜湊函數** 以產生一個 **128-bit 識別碼**, 用於決定究竟該由哪些儲存節點來服務這個鍵.

### 4.2 Partitioning Algorithm (資料分區演算法)

Dynamo 最關鍵的設計需求之一是必須能夠漸進式擴展 (Scale Incrementally), 這需要一套機制來將資料動態分區到系統中的一組節點 (儲存主機) 之上. Dynamo 的分區方案仰賴 **一致雜湊 (Consistent Hashing)** [10] ([Ch04: Consistent Hashing](04-peer-to-peer-gossip.md#6-chord-ring-finger-table-與完整-lookup)) 來將負載分散至多台儲存主機.

在一致雜湊中, 雜湊函數的輸出值域被視為一個固定的環狀空間, 稱為"環 (Ring)"(亦即最大雜湊值會繞回銜接至最小雜湊值). 系統中每個節點都會在這個空間中被分配一個隨機數值, 代表該節點在環上的"位置 (Position)". 每筆由鍵識別的資料項目, 會先將其鍵做雜湊以得到它在環上的位置, 再 **沿著雜湊環順時針方向前進, 找到第一個位置大於該資料項目位置的節點**, 由該節點負責儲存該項目. 因此, 每個節點便負責管理環上 **介於它自身與其前驅節點 (Predecessor Node) 之間的區間**. 一致雜湊最主要的優勢在於: 任何單一節點的離開或加入, **只會影響它在環上的直接相鄰節點**, 其餘所有節點皆不受影響.

![Figure 2: Partitioning and replication of keys in Dynamo ring](../assets/diagrams/dynamo-fig2-ring-partitioning.png)
> 來源: 論文原圖 Figure 2 (p. 209) — Dynamo 雜湊環上的鍵分區與複寫示意圖. Key `K` 落在區間 `(A, B]` 內, 由順時針第一個節點 `B` 負責協調, 並複寫至 `B`, `C`, `D` 三個節點.

然而, 最基本的一致雜湊演算法存在兩項實務挑戰:
1. 每個節點在環上的位置是隨機指派的, 容易導致 **資料與負載的分佈不均勻 (Non-uniform Data and Load Distribution)**.
2. 基本演算法完全沒有意識到不同實體節點之間的 **硬體效能異質性 (Heterogeneity)**.

為了克服這兩個問題, Dynamo 採用了一致雜湊的一種變體 (類似 [10, 20] 的做法): 不將一台實體節點僅映射到圓環上的單一點, 而是讓每台節點在環上被指派 **多個位置**. 為此, Dynamo 引入了 **"虛擬節點 (Virtual Nodes)"** 的概念. 一個虛擬節點在系統眼中看起來就像是一台獨立節點, 但每台實體節點可以負責多個虛擬節點. 實質上, 當一台新節點加入系統時, 它會在環上獲得多個位置 (此後稱為 **"Tokens"**). 關於 Dynamo 如何進一步微調與演進這套分區方案的詳細過程, 將於第 6.2 節完整討論.

採用虛擬節點帶來了三項顯著優勢:
- **故障與維護時負載均勻分散**: 如果某台節點因故障或例行維護而變得不可用, 它原本承擔的負載會透過其分散在環上的多個虛擬節點, **均勻分散到其餘所有可用節點上**, 不會壓垮單一鄰居.
- **恢復與擴容時負載均勻接手**: 當節點重新恢復可用, 或有新節點加入系統時, 該新可用節點會從其他每一台可用節點各接手大致相當份量的負載.
- **原生支援硬體異質性**: 每台實體節點所負責的虛擬節點數量, 可以依據該主機的實際硬體容量來決定, 進而妥善適應實體基礎設施的異質性.

### 4.3 Replication (資料複寫)

為了達成高可用性與持久性, Dynamo 會將資料複寫到多台主機上. 每一筆資料項目都會被複寫在 $N$ 台主機上, 其中 $N$ 是一個針對每個 Dynamo 實例獨立配置的參數 ("per-instance"). 每一個鍵 $k$ 都會被指派給一個 **協調者節點 (Coordinator Node)** (即上一節所述的順時針第一個責任節點), 該協調者負責複寫落在其負責區間內的所有資料項目. 除了在本地儲存區間內的每個鍵之外, 協調者還會將這些鍵複寫到雜湊環上接續的 $N - 1$ 個順時針後繼節點 (Clockwise Successor Nodes).

這樣的設計結果是: 環上每一個節點實際負責儲存的範圍, 是介於它自身與其第 $N$ 個前驅節點 (Nth Predecessor) 之間的整個環狀區間. 以 Figure 2 ($N = 3$) 為例: 節點 `B` 除了在本地儲存鍵 $k$ 之外, 還會將其複寫至節點 `C` 與 `D`; 而從節點 `D` 的角度來看, `D` 總共會儲存落在 `(A, B]`, `(B, C]` 與 `(C, D]` 三個區間內的所有鍵.

負責儲存某個特定鍵的有序節點清單, 稱為該鍵的 **偏好清單 (Preference List)**. 如第 4.8 節將說明的, 系統被設計成讓叢集中 **每一台節點** 都能直接判定任意鍵的 Preference List 包含哪些節點. 為了因應節點故障, 一個鍵的 Preference List 實際上會包含超過 $N$ 個節點. 此外必須特別注意: 由於系統使用了虛擬節點, 某個鍵在環上順時針的前 $N$ 個 Token 位置, 有可能隸屬於少於 $N$ 台不同的實體節點 (亦即同一台實體機器可能同時持有前 $N$ 個位置中的多個位置). 為了解決這個問題, 建構一個鍵的 Preference List 時會 **跳過環上屬於重複實體主機的位置**, 確保清單中只包含彼此獨立的不同實體節點 (Distinct Physical Nodes).

### 4.4 Data Versioning (資料版本控制)

Dynamo 提供 **最終一致性 (Eventual Consistency)** ([Ch05: Eventual Consistency](05-consistency-replication-transactions.md#32-cap-定理與-eventual-consistency)), 這意味著更新允許以非同步方式傳播至所有副本. 一次 `put()` 呼叫可能在更新尚未套用到全部副本之前就已經回傳給呼叫端, 這可能導致緊接著的 `get()` 操作回傳一份尚未包含最新更新的物件. 在沒有故障發生的情況下, 更新傳播時間存在明確上界; 然而在特定故障情境下 (例如伺服器當機或網路分區), 更新有可能在很長一段時間內都無法抵達所有副本.

在 Amazon 平台上, 有一類應用程式能夠容忍這類暫時性的不一致, 並且能被設計成在這些條件下正常運作. 以 **購物車應用程式 (Shopping Cart Application)** 為例, 它要求 **"加入購物車 (Add to Cart)"操作絕不能被遺忘或遭到拒絕**. 如果購物車的最新狀態暫時不可用, 而使用者針對一份較舊版本的購物車做了修改, 那筆修改依然具有意義且必須被保留下來; 但與此同時, 這筆修改也不應該覆蓋掉當下暫時不可達的最新購物車狀態, 因為該狀態本身可能也包含必須保留的其他修改. 請注意, "將商品加入購物車"與"從購物車刪除商品"兩種操作都會被轉譯為送往 Dynamo 的 `put()` 請求. 當顧客想新增 (或刪除) 商品卻無法取得最新版本時, 系統便會將該新增 (或刪除) 套用在較舊的版本上, 等到事後再將分歧的版本進行調和 (Reconcile).

為了提供這種保證, Dynamo **將每一次修改的結果都視為一份全新且不可變 (Immutable) 的資料版本**, 並允許同一個物件的多個版本同時並存於系統中. 在絕大多數時候, 新版本在因果關係上會涵蓋 (Subsume) 先前的舊版本, 此時系統本身就能自動判定權威版本, 稱為 **語法調和 (Syntactic Reconciliation)**. 然而, 當故障與並行更新同時發生時, 便可能出現 **版本分叉 (Version Branching)**, 導致同一個物件產生彼此衝突的多個版本. 在這些情況下, 系統無法自行調和多個版本, 必須交由用戶端執行 **語意調和 (Semantic Reconciliation)**, 將多條資料演進分支重新摺疊收斂回單一版本. 一個典型的摺疊操作就是"合併 (Merging)"顧客購物車的不同版本. 透過這套調和機制, "加入購物車"操作永遠不會遺失 — **但副作用是, 已被刪除的商品有可能會重新出現 (Resurface)** (因為在另一條尚未看見刪除操作的分歧分支中, 該商品仍存在, 聯集合併後便會再次出現).

理解這一點非常關鍵: 某些故障模式可能導致系統對同一筆資料不只出現兩個, 而是同時存在 **多個** 版本. 在網路分區與節點故障下持續接受更新, 可能使一個物件衍生出多條截然不同的版本子歷史 (Version Sub-histories), 系統必須在未來將它們一一調和. 這要求我們在設計應用程式時, 必須明確承認並妥善處理"同一筆資料可能同時存在多個版本"的事實, 如此才能做到永不遺失任何更新.

Dynamo 採用 **向量時鐘 (Vector Clocks)** [12] ([Ch01: Vector Clock 完整原理與比較規則](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史)) 來捕捉同一個物件不同版本之間的因果關係 (Causality). 一個 Vector Clock 實質上是由一組 `(node, counter)` 配對構成的清單, 系統中每個物件的每一個版本都關聯著一個 Vector Clock. 透過檢視兩個版本的 Vector Clocks, 就能精確判定這兩個版本究竟是處於平行衝突分支, 還是存在明確的因果先後順序:
- 如果第一個物件時鐘上所有節點的計數器, 皆 **小於或等於** ($\le$) 第二個物件時鐘上對應節點的計數器 (未出現在時鐘中的節點視為計數器為 $0$), 那麼第一個版本就是第二個版本的 **祖先 (Ancestor)**, 可以直接被遺忘與回收.
- 否則, 這兩筆變更便被判定為 **處於衝突狀態 (In Conflict)**, 需要進行語意調和.

在 Dynamo 中, 當用戶端想要更新一個物件時, 它必須明確指明自己正在更新哪一個版本 — 具體做法是將先前執行 `get()` 讀取操作所獲得的 `context` (內含 Vector Clock 資訊) 原封不動傳入 `put()`. 在處理讀取請求時, 若 Dynamo 發現多個無法透過語法調和消除的分支, 它會將位於分支末梢的所有葉節點物件 (Leaves) 全數回傳給用戶端, 並於 `context` 中附上對應的版本資訊. 隨後, 用戶端利用這個 `context` 所發起的一次更新, 就會被系統視為已經完成所有分歧版本的調和, 並將多條分支摺疊收斂為單一新版本.

#### Vector Clock 版本演進完整範例 (Figure 3)

為了具體說明 Vector Clocks 的運作方式, 請看下圖 Figure 3 所示的範例:

![Figure 3: Version evolution of an object over time](../assets/diagrams/dynamo-fig3-vector-clock-evolution.png)
> 來源: 論文原圖 Figure 3 (p. 211) — 物件版本隨時間演進, 產生分歧並經用戶端調和收斂的完整範例.

1. 一位用戶端寫入一個全新物件. 負責處理該鍵寫入請求的節點 (假設為 $S_x$) 遞增自身的序號 (Sequence Number), 並用它來建立該筆資料的 Vector Clock. 此時系統擁有物件 `D1` 及其關聯時鐘 `[(Sx, 1)]`.
2. 同一位用戶端再次更新此物件, 假設同樣由節點 $S_x$ 處理該請求. 此時系統新增了物件 `D2` 及其關聯時鐘 `[(Sx, 2)]`. 由於 `D2` 衍生自 `D1` (`[(Sx, 1)] <= [(Sx, 2)]`), 因此 `D2` 覆寫了 `D1` (不過在尚未看見 `D2` 的其他副本節點上, 可能仍暫時殘留著 `D1`).
3. 接著假設同一位用戶端再次更新該物件, 但這一次由另一台伺服器 (假設為 $S_y$) 處理請求. 此時系統產生資料 `D3` 及其關聯時鐘 `[(Sx, 2), (Sy, 1)]`.
4. 接下來假設 **另一位用戶端** 讀到了 `D2` 並嘗試更新它, 而這次由第三台節點 (假設為 $S_z$) 執行寫入. 系統於是產生了 `D4` (同為 `D2` 的後代), 其版本時鐘為 `[(Sx, 2), (Sz, 1)]`.
   - 當一台僅知曉 `D1` 或 `D2` 的節點收到 `D4` 與其時鐘時, 它可以立即判定 `D1` 與 `D2` 都已被新資料 `D4` 覆寫, 因而直接將 `D1` 與 `D2` 進行垃圾回收 (Garbage Collected).
   - 然而, 當一台已經持有 `D3` 的節點收到 `D4` 時, 比對 `[(Sx, 2), (Sy, 1)]` 與 `[(Sx, 2), (Sz, 1)]` 會發現 **兩者之間沒有因果關係** ($S_y$ 在 `D3` 較大, 而 $S_z$ 在 `D4` 較大). 換言之, `D3` 與 `D4` 各自包含對方未反映的修改, 因此 **兩個版本的資料都必須被保留下來**, 並於後續讀取時一併呈現給用戶端進行語意調和.
5. 現在假設某位用戶端執行讀取並同時收到 `D3` 與 `D4` (回傳的 `context` 會反映出這次讀取同時發現了這兩個值). 該次讀取回傳的 `context` 是 `D3` 與 `D4` 時鐘的聯集彙總 (Summary), 即 `[(Sx, 2), (Sy, 1), (Sz, 1)]`. 若用戶端完成業務邏輯調和後寫回, 且由節點 $S_x$ 協調這次寫入, $S_x$ 便會遞增自己在時鐘中的序號, 寫入的新資料 `D5` 將擁有時鐘 `[(Sx, 3), (Sy, 1), (Sz, 1)]`, 正式在因果上涵蓋 `D3` 與 `D4` 並將兩條分支收斂為一.

#### Vector Clock 尺寸膨脹與截斷機制 (Clock Truncation Scheme)

Vector Clocks 的一個潛在問題是: 如果有許多不同的伺服器輪流協調同一個物件的寫入, Vector Clock 的尺寸可能會不斷膨脹. 在實務中這並不常見, 因為一個鍵的寫入通常只會由 Preference List 前 $N$ 個節點之一來處理. 但在遭遇網路分區或多台伺服器故障的情境下, 寫入請求可能會交由不在前 $N$ 順位中的其他節點協調, 導致 Vector Clock 增長. 在這些情境下, 有必要限制 Vector Clock 的大小.

為此, Dynamo 採用了 **時鐘截斷方案 (Clock Truncation Scheme)**: 除了每組 `(node, counter)` 配對外, Dynamo 還會一併儲存一個 **時間戳 (Timestamp)**, 記錄該節點最後一次更新此資料項目的時間. 當 Vector Clock 中 `(node, counter)` 配對的數量達到上限閾值 (例如 **10** 個) 時, 系統便會將最古老的一組配對從時鐘中移除. 顯而易見地, 這種截斷方案可能會導致調和效率下降 (因為部分祖先/後代關係無法再被精確推導). 然而, 這個問題在 Amazon 生產環境中從未實際浮現, 因此並未針對它做更深入的探究.

> 技術補充: 為什麼截斷只會造成"調和效率下降 (偽衝突)"而通常不會靜默覆蓋資料? 假設 `D_old` 有 `[(Sa, 1), (Sb, 1)]`, 而 `D_new` 衍生自 `D_old` 但因為截斷移除了 `(Sa, 1)` 只剩 `[(Sb, 1), (Sc, 1), ...]`, 當節點比對 `D_old` 與 `D_new` 時會因為 `Sa: 1 > 0` 而誤以為兩者並行衝突, 結果只是把它們視為兄弟分支交給應用多合併一次, 不會誤把較新的資料當成舊祖先丟棄 (唯獨若某節點後來又寫入且序號從 1 重算才可能引發更細微的異常, 但實務上頂多發生在前 $N$ 以外大量節點輪番寫入的極端故障中).

### 4.5 Execution of `get()` and `put()` Operations (`get()` 與 `put()` 的執行流程)

Dynamo 中的任何一台儲存節點, 都有資格接收針對任意鍵的用戶端 `get()` 與 `put()` 請求. 在本節中, 為了敘述簡潔, 我們先說明在 **無故障環境 (Failure-free Environment)** 下這些操作如何執行; 至於故障發生時的讀寫執行方式, 則於下一節 (4.6 節) 說明.

`get()` 與 `put()` 兩項操作皆透過 Amazon 基礎設施專屬的 HTTP 請求處理框架來呼叫. 用戶端有兩種策略可以挑選連線節點:
1. **透過通用負載平衡器 (Generic Load Balancer)** 路由請求: 由負載平衡器依據即時負載資訊挑選一台節點. 這種做法的優點是應用程式不需要在自身程式碼中連結任何 Dynamo 專屬函式庫.
2. **使用分區感知用戶端函式庫 (Partition-aware Client Library)**: 直接將請求路由至對應的正確協調者節點. 這種做法能達到更低延遲, 因為它省去了潛在的額外轉發步驟 (效能實測對比見第 6.4 節).

實際負責處理一筆讀取或寫入操作的節點稱為 **協調者 (Coordinator)**, 通常為該鍵 Preference List 前 $N$ 個節點中的第一個節點. 若請求是經由負載平衡器送入, 存取某個鍵的請求可能會被隨機路由到環上的任何一台節點. 在此情境下, 如果收到請求的節點並不在該鍵 Preference List 的前 $N$ 順位中, 它就不會親自協調該請求, 而是將請求轉發 (Forward) 給 Preference List 前 $N$ 順位中的第一個節點.

讀寫操作所涉及的對象, 是 Preference List 中前 $N$ 個健康節點 (First $N$ Healthy Nodes), 系統會自動跳過當機或無法連線的節點. 當所有節點都健康時, 存取的正是鍵的 Preference List 前 $N$ 個節點; 當發生節點故障或網路分區時, 排名較後的節點便會被納入存取範圍.

為了維持各副本之間的一致性, Dynamo 採用了一套類似法定人數系統 (Quorum Systems) ([Ch02: Majority Quorum](02-fault-tolerance-paxos-raft.md#4-majority-quorum-相交為何必要而不充分)) 的一致性協定. 此協定有兩個關鍵可配置參數 $R$ 與 $W$:
- $R$: 一次成功的讀取操作所必須參與的最小節點數量.
- $W$: 一次成功的寫入操作所必須參與的最小節點數量.

當 $R$ 與 $W$ 的設定滿足下列不等式時, 系統即構成一套類法定人數系統 (Quorum-like System):

$$R + W > N$$

在此模型下, 一次 `get()` (或 `put()`) 操作的延遲, 取決於最快回覆的 $R$ (或 $W$) 台副本中 **最慢的那一台**. 正因如此, 實務上通常會將 $R$ 與 $W$ 設定為小於 $N$, 以換取更佳的操作延遲, 例如常見配置 $(N, R, W) = (3, 2, 2)$.

> 技術補充: 為什麼論文嚴謹地稱它為 **Quorum-like (類法定人數)** 而不是嚴格的 Quorum? 在嚴格法定人數 (Strict Quorum) 裡, 參與讀寫的集合被鎖死在固定的 $N$ 台節點內, 依據鴿籠原理 $R + W > N$ 保證讀集合與寫集合至少有 1 台節點重疊, 因此必能讀到最新寫入; 但 Dynamo 為了在故障時"永遠可寫", 於第 4.6 節放寬為 **Sloppy Quorum**, 允許寫入滑落到前 $N$ 以外的健康替補節點上. 一旦發生網路分區, 讀集合與寫集合可能各自落在不同的健康節點子集而暫時不交集, 系統因此只提供最終一致性而非強一致性.

**`put()` 寫入執行流程**:
收到針對某個鍵的 `put()` 請求後, 協調者先為新版本產生更新後的 Vector Clock, 並 **將新版本寫入本地儲存**. 接著, 協調者將這個新版本 (連同新的 Vector Clock) 發送給 Preference List 中排名最前的 $N$ 個可達節點 (即除自身外的其餘 $N - 1$ 個節點). 只要收到至少 $W - 1$ 個遠端節點回應確認 (連同協調者本地已寫入共達 $W$ 份), 這次寫入即視為成功並回覆用戶端.

**`get()` 讀取執行流程**:
同樣地, 收到 `get()` 請求時, 協調者向該鍵 Preference List 中排名最前的 $N$ 個可達節點請求該鍵目前存在的所有資料版本, 並等待收齊 $R$ 份回應後才將結果回傳給用戶端. 如果協調者最終蒐集到多個版本的資料, 它會先以語法調和消除具祖先關係的舊版, 再將所有 **被判定為因果無關 (Causally Unrelated)** 的分歧版本全數回傳給用戶端; 接著由用戶端調和這些分歧版本, 並將能涵蓋現有各版本的調和後新版本寫回系統.

以下補充時序圖整合本節與第 5 節的狀態機行為, 展示 $(N=3, R=2, W=2)$ 下的 `put()`, `get()` 與背景讀取修復 (Read Repair) 完整互動:

```mermaid
sequenceDiagram
    participant C as Client
    participant Coord as Coordinator (Node B)
    participant R2 as Replica 2 (Node C)
    participant R3 as Replica 3 (Node D)

    Note over C,R3: Write Path: put(k, ctx, val) with (N=3, W=2)
    C->>Coord: put(k, ctx, val)
    Coord->>Coord: 遞增 Vector Clock 並寫入本地儲存 (1/W)
    par 平行發送給其餘 N-1 個可達副本
        Coord->>R2: Replicate(k, v_new, VC_new)
        Coord->>R3: Replicate(k, v_new, VC_new)
    end
    R2-->>Coord: ACK (已達 W-1=1 個遠端回覆, 共 W=2)
    Coord-->>C: 200 OK (寫入成功!)
    Note right of R3: R3 較慢回應或暫時遺漏 (非同步更新)

    Note over C,R3: Read Path: get(k) with (N=3, R=2) + Read Repair
    C->>Coord: get(k)
    par 平行向 N=3 個可達節點請求所有版本
        Coord->>Coord: 讀取本地版本 (v_new)
        Coord->>R2: Read(k)
        Coord->>R3: Read(k)
    end
    R2-->>Coord: 回傳 v_new (加上本地共達 R=2)
    Coord->>Coord: 語法調和 (若存因果無關分支則全部回傳)
    Coord-->>C: 回傳結果 + 彙總後的 opaque context
    R3-->>Coord: 稍晚回傳過時版本 v_old
    Coord->>R3: Read Repair: 主動推送 v_new 修復落後副本
```
> 補充圖解: Dynamo 在 $(N=3, R=2, W=2)$ 配置下的 `put()` 寫入與 `get()` 讀取完整時序 (含第 5 節狀態機等待逾期回覆並觸發 Read Repair 的機制).

### 4.6 Handling Failures: Hinted Handoff (處理暫時性故障: 提示移交)

如果 Dynamo 採用傳統的嚴格法定人數方法, 它在伺服器故障與網路分區期間便會變得不可用, 而且即使在最單純的單點故障條件下也會面臨持久性下降的問題. 為了彌補這項缺陷, Dynamo 不強制要求固定的法定人數成員, 而是改用 **"寬鬆法定人數 (Sloppy Quorum)"**: 所有讀取與寫入操作一律在 Preference List 中排名最前的 $N$ 個健康節點上執行 — 而這 $N$ 個節點並不見得永遠是沿著一致雜湊環順時針前進所遇到的最初那 $N$ 個節點.

請參考 Figure 2 中 $N = 3$ 的 Dynamo 配置範例: 假設在執行某次寫入操作時, 節點 `A` 處於暫時當機或無法連線的狀態, 那麼原本應該存放在 `A` 上的副本, 現在會改為發送給節點 `D`, 藉此維持系統預期的可用性與持久性保證. 這份送往 `D` 的副本在其元資料 (Metadata) 中會附帶一則 **"提示 (Hint)"**, 指出這份副本原本預期的合法接收者是哪台節點 (在此例中即為節點 `A`). 接收到 hinted replicas 的節點 (`D`) 會將它們儲存在一個 **獨立的本地資料庫 (Separate Local Database)** 中, 並定期掃描這個資料庫. 一旦 `D` 偵測到 `A` 已經恢復上線, `D` 就會嘗試將該副本傳送歸還給 `A`; 當傳輸成功完成後, `D` 便可以將該物件從自身本地儲存中刪除, 而整個系統持有的副本總數絲毫不會減少.

![補充圖解: Sloppy Quorum 與 Hinted Handoff 運作流程](../assets/diagrams/dynamo-supp-hinted-handoff.png)
> 補充圖解: 對應論文第 4.6 節與 Figure 2 ($N=3$) 範例, 視覺化呈現節點 `A` 暫時故障時如何經由 Sloppy Quorum 將副本暫存至節點 `D` 並附加 `hint: target = A`, 以及 `A` 恢復後執行 Hinted Handoff 歸還並安全刪除本地暫存檔的完整過程.

藉由 Hinted Handoff, Dynamo 確保讀寫操作不會因為暫時性的節點或網路故障而失敗. 對於要求最高等級可用性的應用程式, 可以將 $W$ 設為 $1$ — 這保證了只要系統中 **至少還有一台節點** 能夠將鍵持久化寫入其本地儲存, 寫入請求就會被接受; 換言之, 除非全系統所有節點全部不可用, 否則寫入請求絕不會遭到拒絕. 不過在實務上, Amazon 生產環境中的大多數服務會設定較高的 $W$ 值, 以滿足所需的持久性水準 (關於如何配置 $N$, $R$ 與 $W$ 的深入討論詳見第 6 節).

此外, 一套高可用儲存系統必須有能力承受 **整座資料中心失效 (Failure of an Entire Data Center)** — 資料中心失效可能源於停電, 冷卻系統故障, 骨幹網路中斷或自然災害. 因此 Dynamo 被配置為將每個物件 **跨越多座資料中心複寫**: 本質上, 在建構任意鍵的 Preference List 時, 系統會刻意確保清單中的儲存節點分散於多座以高速網路專線互連的資料中心. 這套跨資料中心複寫機制讓 Dynamo 能在整座資料中心離線的情況下, 依然不發生資料服務中斷.

### 4.7 Handling Permanent Failures: Replica Synchronization (處理永久性故障: 副本同步)

Hinted Handoff 在系統成員變動率 (Membership Churn) 低且節點故障屬於暫時性 (Transient) 時運作得最為理想. 然而現實中仍存在某些情境, 例如暫存著 hinted replicas 的節點本身在還來不及歸還副本之前就故障或變得不可用. 為了應對這類情況及其他威脅資料持久性的永久性故障, Dynamo 實作了一套背景 **反熵 (Anti-Entropy) 副本同步協定** ([Ch04: Anti-Entropy](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)) 來讓所有副本持續保持同步.

為了更快速地偵測副本之間的不一致, 並將必須透過網路傳輸的資料量降至最低, Dynamo 採用了 **Merkle Trees** [13] ([Ch09: Merkle Tree 結構與驗證](09-blockchain-foundations.md#32-雜湊串鏈-全節點儲存分層與-merkle-tree-輕節點驗證)). 一棵 Merkle Tree 是一棵雜湊樹 (Hash Tree), 其中每個葉節點 (Leaf) 是個別鍵所對應值的雜湊, 而樹中較高層的父節點則是其所有子節點雜湊值的雜湊. Merkle Tree 最核心的優勢在於: **樹中的每一個分支都可以獨立檢驗**, 節點無須下載整棵樹或整份資料集. 更重要的是, Merkle Trees 在檢查副本不一致的過程中大幅減少了網路傳輸量:
- 如果兩棵樹的 **根雜湊值 (Root Hash)** 相等, 那麼樹中所有葉節點的值必然全部相等, 兩台節點立即確認 **無須進行任何同步**.
- 如果根雜湊值不相等, 則代表某些副本的值出現差異. 此時兩節點進一步交換子節點的雜湊值, 只沿著雜湊不符的分支向下遞迴比對, 直到抵達葉節點, 精準識別出哪些鍵處於"失步 (out of sync)"狀態.

如此一來, Merkle Trees 不僅極小化了同步過程的網路傳輸量, 也大幅降低了反熵期間對磁碟的讀取次數.

![補充圖解: Merkle Tree 反熵副本差異定位流程](../assets/diagrams/dynamo-supp-merkle-antientropy.png)
> 補充圖解: 對應論文第 4.7 節, 展示 Node `B` 與 Node `C` 針對共同託管的鍵區間 `(A, B]` 以 Merkle Tree 逐層比對根與子節點雜湊, 直接跳過完全一致的左子樹並精準鎖定唯一失步鍵 `k4` 進行同步的完整步驟.

Dynamo 具體運用 Merkle Trees 執行反熵同步的方式如下: **每台節點為它所託管的每一個鍵區間 (亦即單一虛擬節點所涵蓋的鍵集合) 各自維護一棵獨立的 Merkle Tree**. 這讓任意兩台節點可以針對它們共同負責的鍵區間, 直接檢查其中的鍵是否維持最新: 兩節點只需先交換共同鍵區間對應的 Merkle Tree 根雜湊, 再利用上述樹狀走訪演算法定位出差異鍵並執行相應的同步動作.

不過, 這種基本做法存在一項顯著缺點: **每當有節點加入或離開系統時, 許多鍵區間的邊界都會隨之改變, 迫使系統必須重新計算相關的 Merkle Trees** (在繁忙的生產系統上極耗資源). 所幸這個問題將透過第 6.2 節所介紹的改良分區策略 (Strategy 3 的固定等分區間) 獲得徹底解決.

### 4.8 Membership and Failure Detection (成員管理與故障偵測)

#### 4.8.1 Ring Membership (雜湊環成員管理)

在 Amazon 的運作環境中, 節點中斷 (無論源自硬體故障還是例行維運任務) 往往屬於暫時性現象, 即便斷線時間有時可能拉長. 一次節點斷線極少代表該主機將永久退出系統, 因此 **不應該觸發分區指派的重平衡 (Rebalancing) 或不可達副本的修復作業**. 同理, 人工維運失誤也可能導致意外啟動新的 Dynamo 節點. 基於這些考量, 我們認為採用 **顯式機制 (Explicit Mechanism)** 來發起節點的加入與移除最為妥當 ([Ch03: Group Membership](03-zookeeper.md#72-group-membership)).

具體流程如下: 系統管理員使用命令列工具或網頁瀏覽器連線到任一台 Dynamo 節點, 下達成員變更指令以將某節點加入環 (Join) 或移出環 (Remove). 處理該請求的節點會將這筆 **成員變更及其發起時間寫入持久化儲存**. 由於同一台節點可能被移除後又多次重新加入, 這些成員變更紀錄會形成一份完整的 **成員變更歷史 (Membership Change History)**. 系統透過 **基於 Gossip 的協定** ([Ch04: Gossip 流行病式傳播](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件)) 傳播成員變更並維持最終一致的成員視圖: **每台節點每隔 1 秒隨機挑選一位同儕節點聯繫, 雙方高效率地調和彼此持久化保存的成員變更歷史**.

當一台節點首次啟動時, 它會選定自己的一組 Tokens (一致雜湊空間中的虛擬節點位置), 並建立"節點 $\to$ Token 集合"的映射關係. 這份映射會持久化存於磁碟上, 初始內容僅包含本地節點與其自身的 Token 集合. 不同 Dynamo 節點上所保存的映射表, 會在 **同一次用來調和成員變更歷史的 Gossip 通訊交換中一併調和**. 因此, 資料分區與副本放置資訊也會透過 Gossip 協定自動擴散到全網, 使每一台儲存節點都掌握全叢集所有同儕負責的 Token 區間, 從而讓每台節點都能直接將任意鍵的讀寫請求轉發給正確的目標節點集合 (實現 Zero-hop 路由).

#### 4.8.2 External Discovery (外部發現機制與 Seed 節點)

上述純去中心化的成員加入機制有一個潛在風險: 它可能暫時造成 **邏輯上分裂的 Dynamo 環 (Logically Partitioned Dynamo Ring)**. 舉例來說, 管理員可能先連線到節點 `A` 將 `A` 加入環, 接著又連線到節點 `B` 將 `B` 加入環; 在這個情境下, `A` 與 `B` 各自認為自己是環的合法成員, 但彼此卻完全不知道對方的存在.

為了防止邏輯分區, Dynamo 指定一部分節點扮演 **種子節點 (Seeds)** 的角色. Seeds 是透過外部機制發現且為系統中 **所有節點預先知曉** 的節點 (可透過靜態設定檔或外部組態服務取得, 類似 [Ch03: Configuration Management](03-zookeeper.md#71-configuration-management)). 由於全體節點最終都會與某個 Seed 節點調和彼此的成員歷史, 環發生邏輯分裂的機率便微乎其微. 在實務中, Seeds 本身通常也是雜湊環裡正常提供讀寫服務的全功能節點.

#### 4.8.3 Failure Detection (故障偵測)

Dynamo 中的故障偵測 ([Ch02: Failure Detection](02-fault-tolerance-paxos-raft.md#2-fault-models-與-failure-detection)) 的核心用途, 是在執行 `get()` / `put()` 操作, 轉移分區以及傳送 hinted replicas 時, 避免浪費時間嘗試與不可達的同儕節點通訊. 針對"避免失敗的通訊嘗試"這個目標, **純粹本地化的故障偵測觀念 (Purely Local Notion of Failure Detection) 就已經完全足夠**: 如果節點 `B` 沒有回應節點 `A` 的訊息, 節點 `A` 就可以直接認定 `B` 已經故障 (即使同時刻 `B` 仍正常回應節點 `C` 的訊息也無妨).

在有穩定速率的用戶端請求持續驅動 Dynamo 環內節點間通訊的情況下, 一旦節點 `B` 未能回應訊息, 節點 `A` 幾乎立刻就會發現 `B` 無回應; 接著 `A` 會改用替代節點來服務原本屬於 `B` 的分區請求, 並定期重試聯繫 `B` 以探測後者何時恢復. 反過來說, 如果兩台節點之間本來就沒有用戶端請求驅動任何通訊流量, 那麼這兩台節點根本就不需要知道對方目前是否可達或有回應.

去中心化的故障偵測協定通常採用簡單的 Gossip 風格協定讓全網節點互相通知其他節點的到來或離開 [8]. Dynamo 的 **早期設計** 也曾採用去中心化故障偵測器來維持一份 **全域一致的故障狀態視圖 (Globally Consistent View of Failure State)**. 但團隊後來體認到, **顯式節點 Join/Leave 機制已經徹底消除了維護全域故障狀態視圖的必要**: 永久性的節點加入與移除早已透過顯式 Join/Leave 指令通知全網, 而暫時性的節點故障只需交由各別節點在實際轉發請求與他人通訊失敗時各自於本地偵測即可.

### 4.9 Adding/Removing Storage Nodes (新增與移除儲存節點)

當一台新節點 (假設為 `X`) 加入系統時, 它會獲配若干隨機散佈於雜湊環上的 Tokens. 針對指派給節點 `X` 的每一個鍵區間, 環上原本已有若干節點 (數量 $\le N$) 正在負責處理落在該 Token 區間內的鍵. 隨著這些鍵區間重新分配給 `X`, 部分既有節點不再需要保存其中的某些鍵, 於是這些節點便會將對應的鍵轉移給 `X`.

讓我們來看一個簡單的啟動引導 (Bootstrapping) 範例: 假設新節點 `X` 加入在 Figure 2 雜湊環的節點 `A` 與節點 `B` 之間 ($N = 3$). 當 `X` 加入系統後, 依據第 4.3 節"每節點負責自身至第 $N$ 前驅區間"的規則, `X` 現在必須負責儲存 **`(F, G]`**, **`(G, A]`** 與 **`(A, X]`** 這三個區間的鍵. 相應地, 原本負責這些區間最末順位的既有節點 `B`, `C`, `D` 便不再需要儲存這三個各自對應的區間 (`B` 不再需存 `(F, G]`, `C` 不再需存 `(G, A]`, `D` 不再需存 `(A, X]`). 因此, 節點 `B`, `C` 與 `D` 會向 `X` 提出鍵區間移交要約 (Offer), 並在 **收到 `X` 的確認 (Confirmation) 後**, 將對應的鍵集合傳輸給 `X`. 當某台節點被永久移除出系統時, 鍵區間的重新分配則以完全相反的流程進行.

![補充圖解: 新增儲存節點 X 的鍵區間移交與確認回合](../assets/diagrams/dynamo-supp-node-join-transfer.png)
> 補充圖解: 對應論文第 4.9 節範例 ($N=3$), 呈現節點 `X` 加入在 `A` 與 `B` 之間後, 每個相關鍵區間的 Top-3 副本清單變化, `B`/`C`/`D` 各自移交的精確區間, 以及確認回合如何避免重複傳輸.

實際維運經驗顯示, 這種做法能將鍵資料移交的負載均勻分散到多台既有儲存節點上 — 這對滿足系統延遲要求以及確保快速啟動 (Fast Bootstrapping) 都至關重要. 最後, 透過在來源節點與目標節點之間增加一輪 **確認回合 (Confirmation Round)**, 系統確保目標節點 `X` 絕不會針對同一個鍵區間收到多份重複的資料傳輸.

---

## 5. Implementation (系統實作)

在 Dynamo 中, 每台儲存節點都包含三大主要軟體元件: **請求協調 (Request Coordination)**, **成員管理與故障偵測 (Membership and Failure Detection)**, 以及 **本地持久化引擎 (Local Persistence Engine)**. 所有這些元件皆以 **Java** 語言實作.

Dynamo 的本地持久化元件採可插拔 (Pluggable) 設計, 允許抽換不同的底層儲存引擎. 實際在線上使用的引擎包含: **Berkeley Database (BDB) Transactional Data Store**, **BDB Java Edition**, **MySQL**, 以及 **搭配持久化後端儲存的記憶體緩衝區 (In-memory Buffer with Persistent Backing Store)**. 設計可插拔持久化元件的主要原因, 是為了讓各應用程式能夠挑選最契合自身存取模式的儲存引擎. 例如, BDB 擅長處理大小通常落在數十 KB (tens of kilobytes) 級別的物件, 而 MySQL 則適合處理尺寸較大的物件. 各應用程式會依據自身的物件大小分佈來選擇 Dynamo 的本地持久化引擎; **絕大多數 Dynamo 生產環境實例採用的是 BDB Transactional Data Store**.

請求協調元件建構在一套事件驅動 (Event-driven) 的訊息底層架構之上, 其訊息處理管線被拆分為多個獨立階段, 類似 **SEDA (Staged Event-Driven Architecture)** 架構 [24], 所有節點間網路通訊均使用 **Java NIO Channels** 實作. 協調者代表用戶端執行讀寫請求 — 讀取時向一台或多台節點蒐集資料, 寫入時將資料存入一台或多台節點. **每一筆用戶端請求都會在接收請求的節點上建立一個獨立的狀態機 (State Machine)**: 狀態機內含定位該鍵負責節點, 發送請求, 等待回應, 執行重試, 處理回覆與打包結果回傳給用戶端的完整邏輯, 且每一個狀態機實例精確只服務單一筆用戶端請求.

舉例來說, 一次讀取操作實作了以下狀態機流程 (為求簡潔, 此處略去故障處理與重試狀態):
1. 向負責該鍵的節點發送讀取請求.
2. 等待收齊最少所需的 $R$ 份回應.
3. 如果在給定時間界限內收到的回覆數量不足, 判定此次請求失敗.
4. 否則, 彙整所有收到的資料版本, 並決定應該回傳哪些版本.
5. 如果啟用了版本控制, 執行語法調和 (Syntactic Reconciliation), 並產生一個不透明的寫入 `context`, 內含足以涵蓋所有剩餘版本的 Vector Clock.

**讀取修復 (Read Repair)**:
在將讀取回應傳回給呼叫端 **之後**, 該狀態機不會立刻終止, 而是會 **再短暫等待一小段時間以接收其餘尚未抵達的副本回應**. 如果在任何一份回應中發現有節點回傳了過時版本 (Stale Version), 協調者便會主動將最新版本推送更新給那些落後節點. 這個機制稱為 **讀取修復 (Read Repair)**, 因為它趁著讀取操作順手修復錯過近期更新的副本, 大幅減輕背景反熵協定 (Anti-Entropy) 的工作負擔.

如前所述, 寫入請求由 Preference List 中排名前 $N$ 的節點之一負責協調. 雖然從直覺上來看, 永遠指定前 $N$ 順位中的 **第 1 個節點** 擔任寫入協調者 (藉此將所有寫入集中在單一位置序列化) 似乎很理想, 但實際經驗顯示 **此做法會引發負載分佈不均進而導致違反 SLA** — 原因在於真實世界的請求流量在各個物件之間並非均勻分佈.

為了克服這個問題, Dynamo 允許 Preference List 前 $N$ 個節點中的任一個協調寫入請求. 更進一步地, 由於實務上每次寫入操作通常都緊跟在一次讀取操作之後, Dynamo 會將 **前一次讀取操作中最快回應的那台副本節點** 記錄在該次讀取回傳的 `context` 資訊裡, 並直接挑選該節點作為緊接著寫入請求的協調者. 這項巧妙最佳化帶來雙重好處:
1. 挑選出的節點極高機率剛持有前次讀取到的資料, 因而顯著提高了用戶端獲得 **"讀己之所寫 (Read-Your-Writes)"** 一致性的機率.
2. 有效降低了請求處理時間的變異性, 直接改善了 **99.9th 百分位數** 的尾端效能.

---

## 6. Experiences & Lessons Learned (生產環境經驗與教訓)

Amazon 內部有多項服務以各自不同的配置運行 Dynamo, 這些實例的差異主要體現在 **版本調和邏輯** 與 **讀寫法定人數** $(N, R, W)$ **特性** 上. 歸納起來, Dynamo 主要有三種核心使用模式:

- **商業邏輯客製化調和 (Business Logic Specific Reconciliation)**: 這是 Dynamo 最受歡迎的典型用法. 每個資料物件皆複寫於多台節點上; 一旦出現分歧版本, 由用戶端應用程式執行專屬的商業邏輯調和. 前文討論過的 **購物車服務** 就是此類型的最佳典範, 其商業邏輯透過合併顧客購物車的不同版本來完成物件調和.
- **時間戳調和 (Timestamp Based Reconciliation)**: 此模式與前者唯一的差異在於調和機制. 遇到分歧版本時, Dynamo 直接套用簡單的實體時間戳調和邏輯 — 亦即 **"最後寫入勝出 (Last Write Wins, LWW)"**, 選擇附帶最大實體時間戳數值的物件作為正確版本. 維護 **顧客工作階段資訊 (Customer's Session Information)** 的服務即採用此模式.
- **高效能讀取引擎 (High Performance Read Engine)**: 雖然 Dynamo 最初是為"永遠可寫"的資料儲存所打造, 但有少數服務透過調校其法定人數參數, 將 Dynamo 作為高效能讀取引擎使用. 這類服務的典型特徵是讀取請求量極高而更新極少, 因此通常將參數配置為 $R = 1, W = N$. 對這些服務而言, Dynamo 提供了將資料跨多台節點分區與複寫並支援漸進式擴展的能力; 其中部分實例扮演置於較重量級後端資料庫之前的 **權威持久化快取 (Authoritative Persistence Cache)**, 例如維護 **商品目錄 (Product Catalog)** 與 **促銷項目 (Promotional Items)** 的服務皆屬此類.

Dynamo 最主要的優勢在於讓用戶端應用程式可以自由調校 $N$, $R$ 與 $W$ 三個參數, 精準達成各自期望的效能, 可用性與持久性水準:
- $N$ 決定了每個物件的基礎持久性 (副本數), Dynamo 使用者最常採用的典型值為 $N = 3$.
- $W$ 與 $R$ 的數值則同時牽動着物件的可用性, 持久性與一致性. 例如, 若將 $W$ 設為 $1$, 只要全系統至少還有一台節點能成功處理寫入, 系統就絕不拒絕寫入請求. 然而, 過低的 $W$ 與 $R$ 會提高資料不一致的風險, 因為寫入請求甚至還沒被多數副本處理就已經判定成功並回覆用戶端; 與此同時, 當寫入僅在極少數節點落盤即回覆成功時, 也會引入一段 **持久性脆弱視窗 (Vulnerability Window for Durability)**.

傳統觀念往往認為"持久性 (Durability) 與可用性 (Availability) 相輔相成", 然而在 Dynamo 中這個假設 **並不必然成立**. 舉例來說, 提高 $W$ 確實可以縮短持久性的脆弱視窗, 但因為需要更多儲存主機同時存活才能完成一次寫入確認, 反而會提高請求遭到拒絕的機率, 進而 **降低寫入可用性**.

Amazon 內部多個 Dynamo 實例最常採用的黃金配置是 $(N, R, W) = (3, 2, 2)$ — 這組數值在效能, 持久性, 一致性與可用性 SLA 之間取得了最佳平衡.

> 註: 本章以下呈現的所有生產環境實測數據, 均量測自一套運行 $(3, 2, 2)$ 配置, 包含數百台同質硬體節點的線上系統. 如前所述, 每個 Dynamo 實例的節點皆分佈於多座以高速專線互連的資料中心. 回想一下, 一次成功的 `get()` (或 `put()`) 回應需要 $R$ (或 $W$) 台節點回覆給協調者, 因此資料中心之間的網路延遲會直接影響回應時間, 系統會謹慎規劃節點及其資料中心位置以確保達成應用的目標 SLA.

### 6.1 Balancing Performance and Durability (效能與持久性的權衡)

雖然 Dynamo 的首要設計目標是打造高可用資料儲存, 但 **效能 (Performance)** 在 Amazon 平台上同等關鍵. 如前所述, 為了提供一致的顧客體驗, Amazon 服務將效能目標定在高百分位數 (例如第 99.9 或 99.99 百分位數); 使用 Dynamo 的服務典型 SLA 是 **99.9% 的讀寫請求必須在 300 ms 內執行完畢**.

由於 Dynamo 運行於一般標準商用硬體 (Standard Commodity Hardware) 之上 — 其 I/O 吞吐量遠低於高階企業級伺服器 — 要持續穩定地提供高讀寫效能絕非易事; 再加上每次讀寫都涉及多台儲存節點, 操作效能受限於最快回覆的 $R$ 或 $W$ 台副本中 **最慢的那一台**, 挑戰更為艱鉅. 下圖 Figure 4 呈現了 2006 年 12 月購物旺季連續 30 天內, Dynamo 讀取與寫入操作的平均延遲與 99.9th 百分位延遲:

![Figure 4: Average and 99.9 percentiles of latencies during peak season](../assets/diagrams/dynamo-fig4-latencies-peak.png)
> 來源: 論文原圖 Figure 4 (p. 214) — 2006 年 12 月尖峰購物季期間讀寫請求的平均與 99.9th 百分位延遲 (縱軸為毫秒對數尺度, 橫軸相鄰刻度間隔為 12 小時). 延遲隨請求速率呈現明顯日夜週期性, 且 99.9th 百分位延遲比平均值高出一個數量級.

從 Figure 4 可以清楚觀察到三個現象:
1. 延遲曲線展現出明顯的 **日夜週期性 (Diurnal Pattern)**, 這直接對應著進站請求速率在白天與深夜之間的顯著落差.
2. **寫入延遲明顯高於讀取延遲**, 因為寫入操作必然觸發磁碟存取 (Disk Access).
3. **99.9th 百分位延遲落在約 200 ms 左右, 比平均值高出整整一個數量級 (約 10 倍)** — 這是因為高百分位尾端延遲同時受到請求負載波動, 物件大小變化以及資料存取局部性 (Locality Patterns) 等多重因素衝擊.

雖然上述效能水準對許多服務而言已可接受, 但少數直接面對顧客的核心服務需要更極致的效能. 針對這些服務, Dynamo 提供了 **以持久性保證換取效能 (Trade-off Durability for Performance)** 的最佳化選項:
- 每台儲存節點在主記憶體 (Main Memory) 中維護一個 **物件緩衝區 (Object Buffer)**.
- 每筆寫入操作先存入此記憶體緩衝區便立刻回應, 再由背景的 **寫入執行緒 (Writer Thread)** 定期批次寫回底層持久化儲存.
- 在此機制下, 讀取操作會優先檢查請求的鍵是否存在於記憶體緩衝區中; 若命中, 便直接從緩衝區回傳物件, 不必存取底層儲存引擎.

![Figure 5: Comparison of 99.9th percentile latencies for buffered vs non-buffered writes](../assets/diagrams/dynamo-fig5-buffered-writes.png)
> 來源: 論文原圖 Figure 5 (p. 214) — 24 小時內"有緩衝寫入 (buffered writes)"與"直接寫入 BDB (direct BDB writes)"的 99.9th 百分位延遲比較 (橫軸相鄰刻度間隔為 1 小時).

如 Figure 5 所示, 即使只配置一個僅能容納 **1,000 個物件** 的極小緩衝區, 這項最佳化也能在尖峰流量期間將 **99.9th 百分位寫入延遲大幅降低 5 倍 (Factor of 5)**, 並且顯著撫平高百分位延遲的劇烈尖刺.

顯然, 這套機制是以犧牲部分持久性來換取效能: 如果伺服器在緩衝區尚未刷盤前突然當機, 佇列在記憶體緩衝區中的寫入就會遺失. 為了大幅降低這個持久性風險, Dynamo 進一步微調了寫入流程: 協調者從 $N$ 個副本中挑選其中 1 台執行 **同步持久寫入 (Durable Write)** (直接落盤不進緩衝), 其餘 $N - 1$ 台則維持記憶體緩衝寫入. 由於協調者只需等待最快的 $W$ 份回應即可回覆用戶端 (例如在 $N=3, W=2$ 下, 另外兩台走記憶體緩衝的副本會極快回傳 ACK), 因此整體寫入操作的回應延遲 **完全不會受到這單一一台慢速持久寫入副本的拖累**, 同時卻讓資料免於因全數停留在揮發性記憶體而瞬間蒸發.

### 6.2 Ensuring Uniform Load Distribution (確保均勻負載分佈)

Dynamo 仰賴一致雜湊將鍵空間分區到各副本節點上以達成均勻負載分佈. 均勻的鍵分佈之所以能帶來均勻的負載分佈, 前提是鍵的存取分佈不會極端偏斜 — 更精確地說, Dynamo 假設即使存取分佈存在明顯偏斜, 落在熱門端的鍵數量依然足夠多, 因此熱門鍵所產生的負載透過雜湊分區後仍能均勻分散到所有節點上. 本節探討 Dynamo 線上實際觀察到的負載失衡現象, 以及三代不同分區策略對負載分佈的深遠影響.

為了研究負載失衡及其與總請求負載之間的關聯, 我們連續 24 小時 (切分為每 30 分鐘一個時間視窗) 量測每台節點收到的請求總數. 在任意一個時間視窗內, 如果某台節點的請求負載偏離系統平均負載小於特定閾值 (此處設為 **15%**), 該節點即被視為 **"平衡 (in-balance)"**, 否則判定為 **"失衡 (out-of-balance)"**. 下圖 Figure 6 繪出了這 24 小時內的失衡節點比例 (此後稱為 **"失衡率 / Imbalance Ratio"**), 並同步畫出整個系統收到的總請求負載曲線以供對照:

![Figure 6: Fraction of nodes out-of-balance vs request load](../assets/diagrams/dynamo-fig6-imbalance-ratio.png)
> 來源: 論文原圖 Figure 6 (p. 215) — 失衡節點比例 (虛線, 左軸) 與系統總請求負載 (實線, 右軸, 經常數縮放) 的 24 小時變化 (橫軸相鄰刻度間隔為 30 分鐘).

從 Figure 6 可以觀察到一項極有意思的現象: **失衡率會隨著系統總負載上升而下降**. 例如在低負載離峰時段, 失衡率高達 **20%**; 但在高負載尖峰時段, 失衡率卻降至接近 **10%**. 直覺上這非常容易解釋: 在高負載時期, 同時有大量不同的熱門鍵被存取, 經由均勻的鍵分佈自然將負載平均打散到各台節點; 反之, 在低負載時期 (流量僅為量測尖峰負載的 $1/8$), 活躍的熱門鍵數量寥寥無幾, 少數幾把熱鍵就足以讓持有它們的節點負載明顯偏離平均, 從而導致較高的失衡比例.

接下來, 我們詳述 Dynamo 的分區方案如何隨著時間歷經三代演進, 以及各策略對負載分佈與維運的具體影響:

![Figure 7: Partitioning and placement of keys in the three strategies](../assets/diagrams/dynamo-fig7-three-strategies.png)
> 來源: 論文原圖 Figure 7 (p. 216) — 三種分區策略下的鍵分區與放置示意圖. `A`, `B`, `C` 代表雜湊環上構成鍵 `k1` 之 Preference List 的三個唯一實體節點 ($N=3$); 陰影區域表示由 `A`, `B`, `C` 共同作為 Preference List 的鍵區間; 實心黑色箭頭標示各節點的 Token 位置.

#### Strategy 1: 每節點 T 個隨機 Token, 依 Token 值切分區間 (T random tokens per node and partition by token value)

這是 Dynamo 最早部署於生產環境的初始策略 (亦即第 4.2 節所述). 在此方案中, 每台節點被指派 $T$ 個從雜湊空間均勻隨機挑選的 Tokens. 全叢集所有節點的 Tokens 依雜湊值排序, 每兩個相鄰 Token 之間便界定出一個鍵區間 (最後一個 Token 與第一個 Token 則繞回頭尾相接形成一個區間). 由於 Token 位置隨機選定, 各個區間大小不一; 且隨著節點加入或離開, Token 集合改變, 區間邊界也跟著變動. 注意每台節點用來保存成員與 Token 資訊的記憶體空間會隨系統節點數線性增長.

在生產環境運行 Strategy 1 的過程中, 團隊遭遇了 **三大棘手問題**:
1. **節點啟動 (Bootstrapping) 極度緩慢**: 當一台新節點加入系統時, 它必須從其他節點"偷取"所獲配的鍵區間; 而交出鍵區間的既有節點必須 **掃描其本地持久化儲存 (Local Persistence Store)** 來撈出落在該區間內的資料項目. 在線上生產節點執行資料庫掃描極為棘手, 因為掃描是極度消耗資源的操作, 為了避免衝擊顧客前景效能, 必須將 bootstrapping 任務壓到最低優先權在背景執行. 這導致啟動過程大幅拖慢 — 在每天處理數百萬請求的繁忙購物旺季裡, 加入一台新節點的 bootstrapping **曾耗時將近一整天 (Almost a Day)** 才完成!
2. **Merkle Trees 重算成本高昂**: 當任何節點加入或離開系統時, 許多節點負責的鍵區間邊界都會發生變動, 迫使系統必須為新區間重新計算多棵 Merkle Trees — 這在線上生產系統上是相當沉重的作業.
3. **難以對鍵空間做快照與歸檔 (Archival)**: 由於鍵區間是隨機且動態變動的, 沒有簡單方法能替整個鍵空間建立一致性快照, 使得資料歸檔變得異常複雜. 在此方案下, 歸檔整個鍵空間必須分別從每台節點逐一撈取個別鍵, 效率極低且耗時.

**Strategy 1 的根本病因**: 資料的 **分區機制 (Data Partitioning)** 與 **放置機制 (Data Placement)** 兩者緊密糾纏在一起. 例如, 有時候我們只是想多加幾台節點來分攤暴增的請求流量, 但在 Strategy 1 下根本無法在不改動資料分區邊界的前提下新增節點. 理想設計應該讓分區與放置各自獨立, 於是團隊評估了以下兩種改良策略:

#### Strategy 2: 每節點 T 個隨機 Token + 等大固定分區 (T random tokens per node and equal sized partitions)

在此策略中, 整個雜湊空間預先被均分為 $Q$ 個大小完全相等的 **固定分區/區間 (Equal-sized Partitions/Ranges)**, 每台節點依然獲配 $T$ 個隨機 Tokens. 參數 $Q$ 通常設定成滿足以下條件 (其中 $S$ 為系統總節點數):

$$Q \gg N \quad \text{且} \quad Q \gg S \times T$$

在此方案下, Tokens **不再用來決定分區邊界**, 而僅用來建立"雜湊空間數值 $\to$ 有序節點清單"的映射函數. 每個固定分區會被放置在"從該分區尾端沿雜湊環順時針前進所遇到的前 $N$ 個不同實體節點"上. Figure 7 中間子圖展示了 $N = 3$ 的範例: 從包含鍵 `k1` 的固定分區尾端順時針前進, 依序遇到節點 `A`, `B`, `C`. Strategy 2 的兩大主要優勢為: (i) 成功將 **分區與分區放置解耦**, 以及 (ii) 開啟了在執行期動態更換放置策略的可能性.

#### Strategy 3: 每節點 Q/S 個 Token + 等大固定分區 (Q/S tokens per node, equal-sized partitions)

與 Strategy 2 相同, Strategy 3 也將雜湊空間切分為 $Q$ 個大小相等的固定分區, 並將分區放置與分區機制徹底解耦. 關鍵差異在於: 每台節點不再隨機抽取 $T$ 個 Token, 而是被指派剛好 $Q/S$ 個 Tokens (其中 $S$ 為系統總節點數, 亦即每個固定分區邊界對應一個 Token 槽位, 見 Figure 7 右側子圖). 當一台節點離開系統時, 它原本持有的 Tokens 會被隨機均分給剩餘節點以維持此均分性質; 同理, 當新節點加入系統時, 它會以維持該性質的方式向既有節點"偷取"等量 Tokens.

#### 三種策略的公平比較與實驗結果 (Figure 8)

我們在一個 $S = 30$ 台節點, $N = 3$ 份副本的系統上評估了這三種策略的效率 (此規模與副本數正是 Amazon 多數服務實際部署的典型配置). 要公平比較不同策略其實不容易, 因為各策略用來調整負載均勻度的旋鈕不同 — Strategy 1 取決於每節點 Token 數 ($T$), 而 Strategy 3 取決於固定分區總數 ($Q$). 一種公平的比較準則是: **在所有策略於每台節點上耗用相同大小的成員中繼資料儲存空間的前提下, 評估彼此負載分佈的偏斜程度** (例如 Strategy 1 需保存全環所有節點的隨機 Token 位置, 而 Strategy 3 則需保存每個分區指派給哪台節點的對應資訊).

實驗中我們透過變化相關參數 ($T$ 與 $Q$), 量測各策略在不同中繼資料大小下的 **負載平衡效率 (Load Balancing Efficiency)**, 其定義為:

$$\mathrm{Efficiency} = \frac{\text{各節點平均服務請求數 (mean load)}}{\text{最繁忙節點 (hottest node) 服務請求數 (max load)}}$$

![Figure 8: Comparison of load distribution efficiency of the three strategies](../assets/diagrams/dynamo-fig8-strategy-efficiency.png)
> 來源: 論文原圖 Figure 8 (p. 217) — 在 30 台節點與 $N=3$ 下, 三種分區策略在每台節點維護相同中繼資料大小 (橫軸, 抽象單位) 時的負載平衡效率 (縱軸) 比較.

實驗結果如 Figure 8 所示: **Strategy 3 達到最高的負載平衡效率, 而 Strategy 2 的負載平衡效率最差** (在實務上, Strategy 2 僅短暫作為將線上 Dynamo 實例從 Strategy 1 遷移至 Strategy 3 過程中的過渡期架構). 與 Strategy 1 相比, **Strategy 3 不僅負載平衡效率更高, 還將每台節點需維護的成員中繼資料大小縮減了三個數量級 (約 1000 倍)**! 雖然單機磁碟/記憶體空間本身不是大問題, 但因為節點之間會定期透過 Gossip 交換成員資訊, 讓這份中繼資料保持越精簡越理想.

除此之外, Strategy 3 還帶來兩項讓部署與維運大幅簡化的工程紅利:
1. **更快的啟動與故障恢復 (Faster Bootstrapping / Recovery)**: 由於所有分區範圍都固定不變, 每個分區都可以儲存在 **獨立的檔案 (Separate Files)** 中. 搬遷一個分區時, 只需將整個分區檔案作為單一單位直接傳輸即可, 徹底免除掃描資料庫以定位個別資料項目的隨機存取開銷, 大幅加速 bootstrapping 與災後復原.
2. **輕鬆歸檔 (Ease of Archival)**: 定期歸檔整份資料集是 Amazon 多數儲存服務的強制性需求. 在 Strategy 3 中, 各個固定分區檔案可以彼此獨立歸檔; 相比之下, Strategy 1 因為 Token 隨機分佈, 歸檔時必須逐台節點分別抽取個別鍵, 既低效又緩慢.

**Strategy 3 的唯一主要缺點**: 當系統發生節點成員變更 (加入或移除) 時, 需要額外的 **協調機制 (Coordination)** 來維持 $Q/S$ 均勻指派與分區歸屬性質.

> 技術補充: 三代分區策略工程對照總覽:
>
> | 比較維度 | Strategy 1 (隨機 $T$ Token 切分) | Strategy 2 (隨機 $T$ Token + $Q$ 等分) | Strategy 3 ($Q/S$ Token + $Q$ 等分) |
> | --- | --- | --- | --- |
> | **分區與放置是否解耦** | 否 (緊密耦合) | 是 | 是 |
> | **負載平衡效率 (Figure 8)** | 次佳 (~0.90–0.96) | **最差** (隨 Metadata 增加反降至 ~0.84) | **最佳** (極小 Metadata 即達 0.98–0.99) |
> | **Gossip 成員中繼資料大小** | 大 (記錄全環隨機 Token 位置) | 中等 | **縮減三個數量級 (1000x)**, 極利於每秒 Gossip |
> | **Bootstrapping 與恢復速度** | 極慢 (全表掃描本地 DB, 旺季近一天) | 較快 (固定分區獨立檔案) | **極快** (直接整檔搬移, 無隨機掃描) |
> | **Merkle Tree 與資料歸檔** | 節點進出須重算樹; 歸檔困難 | 區間固定, 樹與歸檔大幅簡化 | **極簡** (分區檔獨立歸檔與維護 Merkle Tree) |
> | **主要代價** | 擴容, 重算與備份維運痛點多 | 負載平衡效率最差 (僅作遷移過渡) | **成員變更時須協調** 以維持 $Q/S$ 分配屬性 |

### 6.3 Divergent Versions: When and How Many? (版本分歧: 何時發生與數量多寡?)

如前所述, Dynamo 的核心設計是用一致性換取可用性. 若想精確量化各種故障對一致性的影響, 需要詳細揭露停機時長, 故障類型, 元件可靠度與工作負載等多項數據, 這些商業敏感細節超出本論文揭露範圍. 不過本節提供了一個極具代表性的彙總指標: **線上生產環境中, 應用程式在讀取時實際觀察到的分歧版本數量 (Number of Divergent Versions)**.

一筆資料項目之所以會產生分歧版本, 源自兩種情境:
1. 系統正面臨 **故障情境**, 例如節點故障, 資料中心故障與網路分區.
2. 系統正在處理針對單一資料項目的 **大量並行寫入者 (Large Number of Concurrent Writers)**, 導致多台節點同時並行協調這些更新.

無論從系統可用性還是運作效率的角度來看, 我們都希望在任何時刻將分歧版本數量壓得越低越好 — 因為凡是無法單靠 Vector Clocks 完成語法調和的版本, 都必須上交給應用商業邏輯執行語意調和, 這會對服務施加額外的運算負載, 因此應盡量減少觸發語意調和的頻率.

在接下來的實驗中, 我們連續 24 小時剖析了回傳給 **購物車服務 (Shopping Cart Service)** 的版本數量分佈:
- **99.94%** 的請求只看到 **1 個版本** (完全沒有分歧!).
- **0.00057%** 的請求看到 **2 個版本**.
- **0.00047%** 的請求看到 **3 個版本**.
- **0.00009%** 的請求看到 **4 個版本**.

這組線上數據強而有力地證明了: **分歧版本在真實生產環境中極為罕見**. 更出乎意料的營運經驗發現是: **分歧版本數量的上升, 並非由底層故障引起, 而是由針對同一鍵的並行寫入者數量暴增所致**; 而且這類高並行寫入通常是由 **繁忙的自動化機器人程式 (Busy Robots / Automated Client Programs)** 所觸發, 極少由真實人類使用者造成 (論文因事件性質敏感而未進一步詳述).

### 6.4 Client-driven or Server-driven Coordination (用戶端驅動 vs 伺服器端驅動協調)

如第 5 節所述, Dynamo 具備一套以狀態機處理進站請求的請求協調元件. 在預設的 **伺服器端驅動 (Server-driven)** 模式下, 用戶端請求會經由負載平衡器均勻派發給雜湊環上的任意節點:
- **任何一台** Dynamo 節點皆可擔任 **讀取請求** 的協調者.
- 然而, **寫入請求** 則必須由該鍵當前 **Preference List 中的節點** 擔任協調者. 施加這項限制的原因在於: 這些偏好節點肩負著為此次寫入產生新版本標記 (Vector Clock) 並因果涵蓋被更新舊版本的責任 (避免大量非偏好節點參與寫入導致 Vector Clock 膨脹). *(註: 如果某個 Dynamo 實例採用的版本控制方案是基於實體時間戳 LWW, 則任何節點皆可協調寫入請求.)*

另一種替代方案是 **用戶端驅動協調 (Client-driven Coordination)** — 將請求協調狀態機搬移到用戶端節點上, 由用戶端應用程式直接載入函式庫在本地執行協調:
- 用戶端會定期隨機挑選一台 Dynamo 節點, 下載其最新的 Dynamo 成員狀態視圖. 運用這份資訊, 用戶端在本地就能直接計算出任意鍵對應的 Preference List.
- 讀取請求直接由用戶端節點本地協調並直連目標副本, 徹底省去請求經由負載平衡器打到隨機 Dynamo 節點後所產生的那一次額外網路跳躍.
- 寫入請求則直接發送給該鍵 Preference List 中的節點 (若採用時間戳版本控制, 甚至可直接由用戶端本地協調寫入).

用戶端驅動協調還帶來一項重大好處: **不再需要負載平衡器 (Load Balancer)** 來均勻分散用戶端流量! 由於鍵值透過一致雜湊本就幾乎均勻地分配在所有儲存節點上, 公平的負載分佈已獲得隱含保證. 顯然地, 此方案的運作效率取決於用戶端本地成員資訊的新鮮度. 目前的實作是讓用戶端 **每 10 秒向隨機一台 Dynamo 節點拉取 (Poll / Pull) 一次成員更新**. 團隊之所以選擇 **拉取式 (Pull-based)** 而非推送式 (Push-based), 是因為當用戶端數量龐大時, Pull 模式具備遠勝 Push 的擴展性, 且伺服器端幾乎不必為每個用戶端維護狀態. 在最壞情況下, 用戶端可能會暴露在最多長達 10 秒的過時成員資訊中; 但只要用戶端偵測到自身成員表已經過時 (例如嘗試連線某些成員節點卻無法抵達), 就會 **立即主動重新整理** 成員資訊.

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
> 補充圖解: 對照 Server-driven 與 Client-driven 兩種請求協調路徑, 說明省去 Load Balancer 與隨機節點轉發對 p99.9 延遲的決定性影響.

下表 Table 2 呈現了連續 24 小時觀測到的用戶端驅動協調與伺服器端驅動協調之 99.9th 百分位與平均延遲對比:

#### Table 2: Performance of client-driven and server-driven coordination approaches

*(譯自論文 Table 2, p. 218)*

| 協調方式 (Approach) | 99.9th 百分位讀取延遲 (ms) | 99.9th 百分位寫入延遲 (ms) | 平均讀取延遲 (ms) | 平均寫入延遲 (ms) |
| --- | ---: | ---: | ---: | ---: |
| **Server-driven (伺服器端驅動)** | 68.9 | 68.5 | 3.9 | 4.02 |
| **Client-driven (用戶端驅動)** | **30.4** | **30.4** | **1.55** | **1.9** |
| **實測降幅 (延伸計算)** | **-38.5 ms (-55.9%)** | **-38.1 ms (-55.6%)** | **-2.35 ms (-60.3%)** | **-2.12 ms (-52.7%)** |

由 Table 2 可見, 用戶端驅動協調將 **99.9th 百分位延遲大幅縮減了至少 30 ms** (讀寫雙雙降至 30.4 ms), 同時也將平均延遲壓低了約 2–4 ms (原文略稱 3 to 4 ms). 延遲改善的主因在於徹底消除了負載平衡器的處理開銷, 以及請求被隨機派發到非偏好節點時產生的額外網路跳躍. 同時從表中也可看出, 平均延遲遠低於 99.9th 百分位延遲, 這歸功於 Dynamo 儲存引擎快取與寫入緩衝區極高的命中率; 而由於負載平衡器與多跳網路都會額外引入回應時間的變異性, 因此 **用戶端驅動對 99.9th 百分位延遲的改善收益遠高於平均值**.

### 6.5 Balancing Background vs. Foreground Tasks (平衡背景任務與前景任務)

每台 Dynamo 節點除了服務正常的前景 (Foreground) `put()` / `get()` 操作之外, 還必須執行多種背景 (Background) 任務, 包含 **副本同步 (Anti-Entropy)** 以及 **資料移交 (無論源自 Hinted Handoff 還是新增/移除節點)**. 在早期生產部署中, 這些背景任務引發了嚴重的資源競爭 (Resource Contention), 直接拖累了正常前景 `put()` 與 `get()` 操作的效能. 因此, 我們必須確保背景任務只有在不會顯著影響關鍵前景操作的前提下才能運行.

為了解決此問題, Dynamo 將所有背景任務整合進一套 **准入控制機制 (Admission Control Mechanism)**:
- 所有背景任務必須透過這套控制器預約共用資源 (例如底層資料庫) 的 **執行時間切片 (Runtime Slices)** — 這些切片由全體背景任務共同分享.
- 系統採用一套以 **前景任務監控效能為依據的回饋機制 (Feedback Mechanism)**, 動態調整開放給背景任務使用的時間切片數量.

具體運作方式如下: Admission Controller 在節點執行前景 `put()` / `get()` 操作的同時, 持續監控各項資源存取行為, 監控指標涵蓋:
- **磁碟操作延遲 (Latencies for Disk Operations)**
- **因鎖競爭 (Lock-contention) 與交易逾時 (Transaction Timeouts) 導致的資料庫存取失敗次數**
- **請求佇列等待時間 (Request Queue Wait Times)**

控制器利用這些監控數據, 檢驗在給定追蹤時間視窗 (Trailing Time Window) 內的延遲或失敗百分位數是否逼近預設閾值. 例如, 背景控制器會檢查 **過去 60 秒內第 99 百分位數 (p99) 的資料庫讀取延遲** 與預設閾值 (例如 **50 ms**) 之間的距離. 藉由這類比對, 控制器就能評估前景操作的資源餘裕, 進而動態決定要撥出多少執行時間切片給背景任務, 透過這條回饋迴圈嚴格限制背景維護活動的侵入性 (類似的低優先權行程調控問題亦見於研究 [4]).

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
> 補充圖解: 對應論文第 6.5 節, 繪出 Admission Controller 依據前景滑動視窗 p99 效能動態調節背景任務資源時間切片的回饋迴圈架構.

### 6.6 Discussion (總結討論)

本節總結在實作與長期維護 Dynamo 過程中所累積的幾項關鍵經驗:

1. **極致高可用與零資料遺失的兩年實戰紀錄**: 論文發表前兩年來, Amazon 內部眾多服務已廣泛部署 Dynamo, 為應用程式提供了極高水準的可用性. 具體而言, 應用程式有高達 **99.9995%** 的請求獲得成功回應 (未發生逾時), 而且截至論文發表為止 **從未發生過任何資料遺失事件 (No Data Loss Event)**.
2. **三個可調旋鈕與應用層複雜度的真實考驗**: Dynamo 最核心的優勢在於提供 $(N, R, W)$ 三個參數旋鈕, 讓各服務團隊依自身需求精細微調實例特性. 與市面常見的商業資料儲存不同, Dynamo 將資料一致性與衝突調和邏輯直接暴露給開發者. 乍看之下, 人們可能會擔心這會讓應用層邏輯變得過於複雜; 然而從歷史脈絡來看, Amazon 整個平台本來就是為了高可用性而打造, 許多既有應用程式早已內建處理各類故障與不一致的能力, 因此將這些應用遷移至 Dynamo 其實相當輕鬆. 至於打算採用 Dynamo 的全新應用程式, 開發團隊只需在開發初期做足分析, 挑選出最契合商業場景的衝突解決機制即可.
3. **完整成員模型 (Full Membership Model) 的規模擴展邊界**: 最後, Dynamo 採用的是"完整成員模型", 叢集中每台節點都知曉所有同儕節點託管的資料分佈, 並透過主動 Gossip 在節點間交換完整的路由表. 這套模型在 **數百台節點 (Couple of Hundreds of Nodes)** 的規模下運作極佳; 然而, 要將這種設計擴展至 **數萬台節點 (Tens of Thousands of Nodes)** 絕非易事, 因為維護與交換全叢集路由表的開銷會隨著系統規模持續攀升. 論文指出, 未來或許能透過替 Dynamo 引入 **階層式擴展 (Hierarchical Extensions)** 來克服這項限制; 此外, $O(1)$ DHT 系統 (如 [14]) 也正積極致力於解決此類大規模路由表維護問題.

---

## 7. Conclusions (結論)

本論文闡述了 Dynamo — 一套用來儲存 Amazon.com 電商平台多項核心服務狀態的高可用, 可擴展分散式資料儲存系統. Dynamo 成功提供了預期的可用性與效能水準, 並從容應對了伺服器故障, 整座資料中心失效與網路分區等嚴酷考驗. Dynamo 支援漸進式擴展, 讓各服務擁有者能依據當下的請求負載靈活擴容或縮容; 同時透過開放調校 $N$, $R$ 與 $W$ 三項參數, 讓服務擁有者得以客製化其儲存系統以精準滿足各自的效能, 持久性與一致性 SLA.

過去一年多來 Dynamo 在真實生產環境中的廣泛應用證明: 多項去中心化技術完全可以被有機組合成一套單一的高可用系統. 它在全球最具挑戰性的電商應用環境中所取得的成功, 更具體展現了一套 **最終一致性儲存系統** 確實足以成為構築極致高可用應用程式的堅實基石.

---

## 附錄: 來源與圖表索引

- **原始論文**: Giuseppe DeCandia, Deniz Hastorun, Madan Jampani, Gunavardhan Kakulapati, Avinash Lakshman, Alex Pilchin, Swaminathan Sivasubramanian, Peter Vosshall, and Werner Vogels, *Dynamo: Amazon's Highly Available Key-value Store*, Proceedings of 21st ACM SIGOPS Symposium on Operating Systems Principles (SOSP '07), October 14–17, 2007, pp. 205–220 ([reference/amazon-dynamo-sosp2007.pdf](../reference/amazon-dynamo-sosp2007.pdf)).
- **論文原圖截圖 (8 張)**: `dynamo-fig1-soa-architecture.png` (Fig. 1), `dynamo-fig2-ring-partitioning.png` (Fig. 2), `dynamo-fig3-vector-clock-evolution.png` (Fig. 3), `dynamo-fig4-latencies-peak.png` (Fig. 4), `dynamo-fig5-buffered-writes.png` (Fig. 5), `dynamo-fig6-imbalance-ratio.png` (Fig. 6), `dynamo-fig7-three-strategies.png` (Fig. 7), `dynamo-fig8-strategy-efficiency.png` (Fig. 8).
- **補充繪製圖解 (3 張 PNG + 3 張 Mermaid)**:
  - `dynamo-supp-hinted-handoff.png`: 補充第 4.6 節 Sloppy Quorum 與 Hinted Handoff 兩階段流程.
  - `dynamo-supp-merkle-antientropy.png`: 補充第 4.7 節 Merkle Tree 反熵逐層比對與子樹跳過流程.
  - `dynamo-supp-node-join-transfer.png`: 補充第 4.9 節新節點 `X` 加入時的鍵區間移交對照與確認回合.
  - 內嵌 Mermaid 圖: 第 4.5 節 `put()`/`get()` 與 Read Repair 時序圖, 第 6.4 節 Server-driven vs Client-driven 路徑圖, 第 6.5 節 Admission Control 回饋迴圈圖.
