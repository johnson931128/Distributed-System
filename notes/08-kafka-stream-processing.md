# Chapter 08 — 分散式資料串流架構 (Apache Kafka & Stream Processing)

## 1. 從批次處理走向即時串流與 Publish-Subscribe

[Chapter 07](07-hdfs-mapreduce-yarn-spark.md) 的 HDFS, MapReduce 與 Spark 都是針對 **有限的靜態資料集 (Batch Processing)** 設計: 資料先存進磁碟, 等到半夜再跑一次批次作業算出報表, 延遲通常在數小時到數天 (成大講義 P211–P214). 但信用卡即時詐欺攔截, 工廠設備即時告警與即時推薦系統不能等明天才發現異常. 於是系統演進到 **資料串流典範 (Data Streaming Paradigm)**: 資料不再是一份有起點與終點的靜態檔案, 而是一條 **無限, 無界的連續事件序列 (Infinite, Unbounded Sequence of Events)**, 必須在毫秒到秒級內可靠地攝取, 緩衝, 路由並持續計算.

### 1.1 為什麼不用傳統 Request/Response 直接串接服務?

如果讓訂單服務在每筆交易成立時, 直接透過同步的 REST API 或 RPC (**Request/Response 模型**) 依序呼叫風控服務, 通知服務與分析服務, 立刻會遇到緊耦合難題 (P215–P216): 只要下游的分析服務當機維護或遇到尖峰流量變慢, 上游的訂單服務就會被同步阻塞甚至連帶失敗; 每新增一個需要消費訂單資料的新部門, 訂單服務還得修改程式碼多加一條 RPC 呼叫.

**發布/訂閱模型 (Publish/Subscribe)** 引入一層中介的事件服務 (Event Broker) 徹底切開上下游的依賴:
- **空間與匿名解耦**: 發布者 (Publishers / Producers) 只管把事件寫進指定主題, 完全不需要知道下游有多少訂閱者 (Subscribers / Consumers) 或它們的位址.
- **時間解耦與流量削峰 (Buffering)**: 當突發流量 (例如雙十一搶購) 短時間遠超消費者的消化能力時, Broker 將事件持久化暫存起來作為緩衝; 即使下游消費者當機十分鐘, 重啟後依然可以從中斷的位置繼續補讀, 不會遺失任何事件.

![Publish-Subscribe 事件代理中介架構 (成大講義 P216)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-pubsub-overview.png)

圖 8.1 - Publish-Subscribe 架構: 透過中介 Event Service 實現生產者與消費者的匿名解耦與流量削峰緩衝 (成大講義 P216).

## 2. Apache Kafka 架構與理論橋樑: 單分區全序與因果性

**Apache Kafka** (Kreps et al., 2011) 是現代分散式串流架構的事實標準. 它本質上是一個分散式, 可水平切分且持久容錯的 **追加式提交日誌 (Distributed Append-Only Commit Log)** (P217–P219).

- **Brokers**: 組成 Kafka 叢集的伺服器節點, 負責將收到的事件順序持久化到磁碟並對外提供讀寫服務.
- **Topics 與 Partitions**: 邏輯上同類型的事件流歸為一個 **Topic** (例如 `user-clicks-topic`). 單台機器扛不住全公司流量, 因此每個 Topic 被水平切成多個 **Partitions** (`P0, P1, P2, P3`), 分散託管在不同 Broker 上作為平行吞吐與擴展的基本單位. 每個 Partition 內部都是一條不可變的順序日誌, 新事件永遠追加在尾端, 並獲得一個單調遞增的整數位置編號 **Offset** (`0, 1, 2, ...`).
- **Leader-Follower 複寫**: 每個 Partition 配置多份副本 (Replication Factor) 分布於不同 Broker, 其中 1 台擔任 **Leader** 承接讀寫, 其餘 **Followers** 持續同步複製日誌以防單機硬碟損毀.

![Kafka Brokers, Partitions 與 Leader-Follower 副本分布 (成大講義 P218)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-partitions.png)

圖 8.2 - Kafka Topics, Partitions 與副本分布: Partitions 作為水平擴展與平行度單位, 並以 Leader/Replica 保障容錯 (成大講義 P218).

### 2.1 連結前序理論: Total Order Broadcast 與單分區因果取捨

對照 [Chapter 05](05-consistency-replication-transactions.md) 的 **全序廣播 (Total Order Broadcast, TOB)** 與 [Chapter 01](01-logical-clocks-checkpointing.md) 的因果關係, Kafka 做了一個極為聰明的架構取捨 (P219):

> Kafka trades off global total ordering (across all topics/partitions) for extreme scalability, restricting total order guarantees strictly to individual partitions.

在單一 Partition 內部, 連續遞增的 Offset 就像一面全域公佈欄: 所有讀取該 Partition 的消費者看到的事件順序完全相同 (**局部全序**), 同一位 Producer 連續送進同一個 Partition 的因果事件 ($e_i \to e_j$) 自然保持先後順序, 不需要額外附帶 Vector Clocks. 然而, **跨不同 Partition 之間不保證全域順序**!

用一個電商訂單的具體例子來看這個取捨在實務上如何運作: 假設 `orders` Topic 有 4 個 Partitions. 使用者 Alice 先發出"建立訂單"再發出"取消訂單", 若兩筆事件隨機落到 `P0` 與 `P1`, 下游消費者可能先讀完 `P1` 的"取消"才讀到 `P0` 的"建立", 造成業務錯亂! 解法是在發送 `ProducerRecord(topic, key, value)` 時指定 `key = "Alice"`: Kafka 透過 $\mathrm{hash}(\text{key}) \bmod \text{numPartitions}$ 保證同一個 Key 的所有事件 **必定落入同一個 Partition** (例如全進 `P0`), 嚴格保住 Alice 的因果順序; 同時間 Bob 的事件雜湊進 `P2`, 與 Alice 完全平行吞吐互不阻塞.

## 3. 共識, ISR 複寫, `acks` 寫入語義與 Consumer Groups

### 3.1 控制面共識 (ZooKeeper / KRaft) 與 In-Sync Replicas (ISR)

如果託管 `P0` Leader 的 Broker 1 突然斷電, 叢集要如何安全選出新的 Partition Leader 而不出現兩個節點同時自稱 Leader 的腦裂? (P220–P221).

- **控制面協調**: 傳統 Kafka 依賴 [Chapter 03](03-zookeeper.md) 的 **ZooKeeper** (ZAB 共識) 追蹤哪些 Broker 存活與各 Partition 的 Leader 歸屬; 現代 Kafka 導入內建於 Broker 叢集的 **KRaft (Kafka Raft)** 共識層, 移除對外部 ZooKeeper 叢集的部署依賴.
- **同步副本集合 (In-Sync Replicas, ISR)**: 針對每個 Partition, Leader 與所有進度緊跟其後 (在時間/落後門檻內持續同步) 的 Followers 構成當前的 **ISR 集合**. 如果某台 Follower 因為網路卡頓或磁碟故障長期跟不上, 控制面會將它暫時移出 ISR, 避免單一台慢機器把整個分區的寫入延遲拖垮; 等它追上日誌後再重新納入 ISR.

![Kafka 叢集透過 ZooKeeper 或 KRaft 進行控制面協調 (成大講義 P221)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-zk-kraft.png)

圖 8.3 - Kafka 叢集協調架構: 由 ZooKeeper 或內建 KRaft 共識層管理 Broker 存活與各 Partition Leader 歸屬 (成大講義 P221).

### 3.2 Producer 寫入確認層級 (`acks`) 與資料遺失反例

Producer 發送訊息時, 可以透過 `acks` 參數在"極低延遲"與"零資料遺失"之間精確選檔 (P222):

| `acks` 參數 | 伺服器回覆成功的條件 | 延遲與故障容錯界線 |
| --- | --- | --- |
| `acks = 0` | 發後不理 (Fire-and-forget), 送進網路緩衝即當作成功 | 延遲最低, 吞吐最高; 封包遺失或 Broker 當機直接掉資料 (At-most-once) |
| `acks = 1` | 等待 Partition Leader 寫入本地日誌即回覆成功 | 延遲折衷; 存在 Leader 當機掉資料風險 (見下方反例) |
| `acks = all` (或 `-1`) | 等待當前整個 ISR 集合確認寫入才回覆成功 | 安全性最高; 講義 P220 與 P222 將其類比 Paxos Phase 2 達多數確認語義 |

用一個具體的故障反例看懂 `acks = 1` 為什麼仍會遺失已確認的訊息: 假設 `P0` 有 3 份副本 (Broker 1 為 Leader, Broker 2 與 Broker 3 為 Followers). Producer 以 `acks = 1` 送出 Offset 42, Broker 1 寫完本地磁碟立刻回覆 Producer "Success!". 就在 Broker 2 與 3 還沒把 Offset 42 拉過去的幾毫秒內, Broker 1 硬碟永久損毀. 控制面立刻從 ISR 裡選出 Broker 2 成為新 Leader — 但 Broker 2 的日誌只到 Offset 41, 於是這筆曾經向 Producer 承諾成功的 Offset 42 便永久蒸發!

改成 `acks = all` 後, Broker 1 必須等到 ISR 中的其他副本也把 Offset 42 落盤確認後才回覆 Producer, 即使 Broker 1 隨即永久損毀, 新選出的 Leader 仍完整持有 Offset 42. 不過在真實生產環境還有一道不可忽略的工程邊界: `acks = all` 等待的是 **當前 ISR 集合**, 萬一 Broker 2 與 Broker 3 先後故障掉出 ISR, 此時 ISR 縮減成只剩 Broker 1 自己 1 台, `acks = all` 就會在沒有任何備援副本的情況下回覆成功! 因此實務上必須把 `acks = all` 搭配 **`min.insync.replicas`** (例如副本數 $3$ 配 `min.insync.replicas = 2`): 一旦存活 ISR 數量跌破 $2$, Broker 直接拒絕寫入並回報錯誤, 寧可暫時犧牲可用性 (CP) 也要守住類似多數 Quorum 的零遺失安全邊界.

### 3.3 Client APIs 與 Consumer Group 分區獨佔規則

Kafka 用戶端 API 分為非同步寫入與拉取式消費兩套模型 (P223–P224):
- **Producer API (`KafkaProducer`)**: 將訊息包裝為 `ProducerRecord(topic, key, value)`, 採非同步批次發送並回傳 `Future<RecordMetadata>` 搭配回呼 (Callback) 榨取高吞吐量.
- **Consumer API (`KafkaConsumer`)**: 採 **拉取模式 (Pull-based)**, 由消費者在 `poll()` 迴圈中主動向 Broker 拉取資料並控制自動或手動提交 Offset. 為什麼不用 Broker 主動推 (Push) 給消費者? 因為不同下游服務的運算速度天差地遠, Push 很容易把慢速消費者直接灌爆 (Backpressure 崩潰), 而 Pull 讓每位消費者依自身處理能力決定拉取節奏.

多個消費者如何分工讀取同一個 Topic 的多個 Partitions? Kafka 引入 **消費者群組 (Consumer Group)**, 並以一條鐵律守住分區順序 (P224):

> Core Rule: A single partition can never be read by two consumers in the same group simultaneously, ensuring strict message ordering.

對照講義 P224 的具體配置 (Topic 共有 `P0, P1, P2, P3` 4 個 Partitions):

![Kafka Consumer Groups A 與 B 對應 4 個 Partitions 的平行消費規則 (成大講義 P224)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-consumer-groups.png)

圖 8.4 - Consumer Groups 分區獨佔規則: Group A (2 位消費者) 各分擔 2 個分區, Group B (4 位消費者) 1 對 1 達最大平行度; 若同組再增加第 5 位消費者則必閒置 (成大講義 P224).

這套設計一舉滿足兩種截然不同的訊息模式:
- **群組內負載均衡 (Point-to-Point Queue)**: Group A 內 `C1` 讀 `P0, P1`, `C2` 讀 `P2, P3`, 兩台機器合力平分工作量; 若將群組擴充到 4 台 (像 Group B 的 `C3` – `C6`) 就達到 1 對 1 最大平行度; 若硬加入第 5 台 (`C7`), 因為無法讓兩台同時讀同一個 Partition, `C7` 只能閒置待命 (直到某台崩潰觸發 Rebalance 才接手!).
- **跨群組獨立廣播 (Pub/Sub)**: Group A (例如風控系統) 與 Group B (例如即時報表系統) 各自維護獨立的消費 Offset, 兩組同時完整讀取 `P0` – `P3` 的全部事件互不干擾.

## 4. 為什麼 Kafka 這麼快? 順序 I/O, Page Cache 與 `sendfile()` Zero-Copy

許多人第一次接觸 Kafka 都會驚訝: 它把每筆訊息都老老實實寫到硬碟上, 怎麼還能用普通商用硬體撐起每秒數百萬筆的驚人吞吐量? 關鍵在於徹底順應作業系統與硬體特性所打造的三大系統工程支柱 (P228–P230).

### 4.1 順序追加日誌與作業系統 Page Cache

1. **順序磁碟 I/O (與 LSM-Tree 同源, P229)**: 回想 [Chapter 06](06-leveldb-hbase.md) 的外部記憶體模型 — 隨機磁碟尋道耗時 $O(10^{-3})$ 秒, 會瞬間摧毀硬碟頻寬. Kafka 的 Partition 檔案段 (Log Segments) 在設計血統上與 LevelDB/HBase 的 WAL 與 SSTable 如出一轍: 寫入永遠順序追加在檔案尾端, 讀取多半沿著 Offset 順序往後掃描, 徹底放棄 B+ Tree 的隨機就地更新, 逼近均攤 $O(1/B)$ 的連續磁碟頻寬.
2. **依賴 Linux OS Page Cache 而非 JVM Heap (P228)**: Kafka 用 Java/Scala 寫成, 卻刻意 **不把大量訊息快取在 JVM Heap 裡**. 原因有三: (a) Java 物件標頭與指標會讓原始位元組在記憶體膨脹成倍; (b) 數十 GB 的 JVM Heap 一旦觸發 Full Garbage Collection 會造成數秒"世界暫停"; (c) 直接交給作業系統核心的 **Page Cache** 管理快取, 就算 Kafka Broker 行程崩潰重啟, 核心裡的 Page Cache 依然溫熱, 不必重新暖機! 當即時消費者緊跟在生產者後面讀取最新資料時, 剛寫進 Page Cache 的熱資料根本還沒離開記憶體就直接送給消費者, 連磁碟讀取都省了.

### 4.2 `sendfile()` Zero-Copy 資料傳輸的完整剖析

即使資料已經乖乖躺在核心的 Page Cache 裡, 如果 Broker 用傳統網路程式的 `read()` + `write()` 把日誌區塊傳給遠端 Consumer, 效能依然會被大量的記憶體搬運拖垮 (P230).

假設現在 Broker 要將一段 $64\text{ MB}$ 的 Partition 日誌從磁碟 (或 Page Cache) 透過 TCP Socket 送給遠端 Consumer, 我們逐一數清兩種路徑各自發生的 **資料拷貝次數** 與 **CPU 上下文切換 (Context Switches)**:

**路徑一: 傳統 `read(file, tmp_buf, len)` + `write(socket, tmp_buf, len)`**
1. 應用程式呼叫 `read()` (第 1 次上下文切換: User -> Kernel).
2. DMA 引擎將 $64\text{ MB}$ 從 **Disk 拷貝至 Kernel Page Cache** (**Copy 1: DMA**).
3. CPU 親自將 $64\text{ MB}$ 從 **Kernel Page Cache 拷貝至 User Space (JVM Buffer)** (**Copy 2: CPU Copy 1**), 並返回使用者空間 (第 2 次上下文切換: Kernel -> User).
4. 應用程式原封不動拿著這塊位元組呼叫 `write()` (第 3 次上下文切換: User -> Kernel).
5. CPU 再次將這 $64\text{ MB}$ 從 **User Space (JVM Buffer) 拷貝回 Kernel Socket Buffer** (**Copy 3: CPU Copy 2**).
6. DMA 引擎將 $64\text{ MB}$ 從 **Kernel Socket Buffer 送往 Network NIC** (**Copy 4: DMA**), 返回使用者空間 (第 4 次上下文切換: Kernel -> User).

整趟傳輸共耗費 **4 次資料拷貝 (其中 2 次是極度昂貴的 CPU 拷貝)** 與 **4 次上下文切換**! 最荒謬的是: Kafka Broker 根本不需要在 JVM 裡面拆開或修改這些已經序列化好的訊息位元組, 那兩次搬進 User Space 又搬回 Kernel Space 的 CPU 拷貝完全是在浪費 CPU 週期, 污染 CPU L1/L2 快取並霸佔記憶體匯流排頻寬!

**路徑二: Kafka Zero-Copy (`sendfile()`, Java 透過 `FileChannel.transferTo()` 呼叫)**
1. 應用程式呼叫一次 `sendfile(socket, file, offset, len)` (第 1 次上下文切換: User -> Kernel).
2. 若資料尚未命中快取, DMA 從 **Disk 拷貝至 Kernel Page Cache** (若熱資料剛由 Producer 寫入並留在 Page Cache, 連這步磁碟讀都是 **0 次**!).
3. 核心 **徹底繞過 User Space (JVM)**! 搭配現代支援 **Scatter-Gather DMA** 的網卡, 核心甚至不需要把資料搬進 Socket Buffer, 只需把輕量級的 **記憶體描述子 (Descriptor: 指向 Page Cache 的起點位址與長度)** 放進 Socket Buffer.
4. 網卡的 DMA 引擎依描述子直接透過 **Direct DMA** 從 **Kernel Page Cache 讀取資料送上網路**, 最後返回使用者空間 (第 2 次上下文切換: Kernel -> User).

![傳統 Read/Write 與 Kafka sendfile() Zero-Copy 傳輸路徑對照 (成大講義 P230)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-sendfile-zerocopy.png)

圖 8.5 - 傳統 Read/Write 經過 User Space (JVM) 造成兩次多餘 CPU 拷貝; Kafka `sendfile()` Zero-Copy 繞過 JVM, 由核心透過 Direct DMA 從 Page Cache 直送網卡 (成大講義 P230).

| 效能指標 (單次日誌段傳輸) | 傳統 `read()` + `write()` | Kafka Zero-Copy (`sendfile()`) |
| --- | --- | --- |
| CPU 參與的資料拷貝次數 | 2 次 (Page Cache -> JVM -> Socket Buffer) | **0 次** (徹底繞過 User Space) |
| DMA 資料拷貝次數 | 2 次 (Disk -> Page Cache, Socket -> NIC) | 2 次 (若 Page Cache 命中僅 1 次: Page Cache -> NIC) |
| 核心 / 使用者上下文切換 | 4 次 | **2 次** |

實務上也要明白 Zero-Copy 的適用邊界: `sendfile()` 成立的前提是 Broker 在核心層 **完全不改動傳輸的位元組內容**. 如果叢集啟用了軟體層的 TLS/SSL 加密 (必須把明文拉進 User Space 加密再送出), 或者新舊版本 Consumer 不相容導致 Broker 必須在 JVM 內將訊息解壓縮並轉換格式, 資料就會被迫退回 User Space 路徑而失去完整零拷貝加速 (硬體/核心 kTLS 另當別論).

## 5. 有狀態串流處理與 Kafka Streams Changelog 狀態還原

單純把事件從 A 搬到 B (或做無狀態的單筆過濾 `filter`) 很簡單, 故障時重啟程序繼續讀下一個 Offset 即可. 串流運算真正的難關是 **有狀態算子 (Stateful Operators)** — 例如滑動視窗統計過去五分鐘的點擊數, 累計每位使用者的總消費額或雙流 Join (P225–P227, P231–P235). 這些算子必須在工作節點本地維護即時累計狀態; 一旦工作節點當機, 本地 RAM 與磁碟上的累計狀態隨即遺失, 該怎麼準確無誤地救回來?

### 5.1 理論根基: 從 Chandy-Lamport 一致切面到串流恢復線

講義 P225–P227 直接回扣 [Chapter 01](01-logical-clocks-checkpointing.md) 的分散式快照理論來界定"什麼才算正確的串流恢復":
- **全域狀態 (Global State)**: $GS = \{\bigcup_i LS_i, \bigcup_{i,j} SC_{ij}\}$, 同時包含各串流任務的本地狀態 $LS_i$ 與通道中尚未處理完的在途事件 $SC_{ij}$.
- **一致切面條件 (C1 與 C2, 杜絕孤兒訊息)**: 如果某筆事件的接收與套用 $\mathrm{rec}(m_{ij})$ 已被計入恢復點, 它的上游發送事件 $\mathrm{send}(m_{ij})$ 也必須在恢復點過去側, 絕不能出現上游發送端回滾遺忘, 下游狀態卻已經把該筆事件算進去的孤兒狀態 (Orphan Messages).
- **恢復線 (Recovery Line)**: Chandy-Lamport 透過非同步 Marker 拍出一致快照, 結合依賴圖排除無效組合後得到最新一致的恢復線. 在 Kafka Streams 中, **定期提交的輸入 Offset** 與 **狀態儲存的 Changelog Topic** 共同扮演了可重播的局部檢查點, 讓失敗任務能安全回到恢復線續跑.

### 5.2 Processor Topology (DAG), KStream 與 KTable

**Kafka Streams** 讓開發者不必手動撰寫繁瑣的 `KafkaConsumer` 與 `KafkaProducer` 迴圈, 而是透過高階聲明式 **DSL (Domain-Specific Language)** 與 `StreamsBuilder` 將商業邏輯編譯成由 **Source / Stream / Sink Processors** 組成的可執行 **處理器拓撲 (Processor Topology, DAG)** (P231–P234). 它的核心是兩種互補的串流抽象:

- **KStream (事件流)**: 代表無界的 **個別紀錄插入流** — 每筆新進來的紀錄都是獨立發生的新事件 (例如 `user-clicks-topic` 裡每一次使用者點擊, 記錄 `("Alice", click)` 發生兩次代表點了兩下).
- **KTable (變更日誌表)**: 代表 **變更日誌流 (Changelog Stream)** — 捕捉隨時間演變的當前狀態表, 針對同一個 Key 只代表最新覆蓋值 (例如記錄 `("Alice", 2)` 代表 Alice 目前的總點擊數更新為 2).

以講義 P234–P235 的 **使用者點擊追蹤管線 (User Click Tracking Pipeline)** 追蹤從 DSL 到執行拓撲的轉換:
1. `KStream` 透過 `stream()` 從 `user-clicks-topic` 攝取原始點擊事件.
2. 呼叫 `groupByKey().count()` 將原始事件流聚合為 `KTable`, 持續維護每位使用者的最新累計點擊次數.
3. `StreamsBuilder` 將這段程式碼編譯為運行時 DAG: `Source Processor (讀取 user-clicks)` ->`Stream Processor (Groupby & Count)` ->`Sink Processor (寫出結果)`.

![Kafka Streams DSL 使用者點擊追蹤管線: KStream 轉 KTable (成大講義 P234)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-streams-dsl.png)

圖 8.6 - Kafka Streams 高階 DSL 資料流: 原始點擊事件以 `KStream` 讀入, 經 `groupByKey().count()` 聚合為有狀態的 `KTable` (成大講義 P234).

### 5.3 Local State Store 與 Changelog Topic 狀態還原完整流程

如果每來一筆點擊事件都要透過網路查詢遠端資料庫來"讀舊值 + 1 再寫回", 毫秒級串流吞吐量立刻毀於網路往返延遲. 為了同時兼顧 **本機微秒級低延遲** 與 **當機無損復原**, Kafka Streams 採用 **Local State Store + Changelog Topic** 雙層設計 (P227, P235):

- **本地狀態儲存 (Local State Store)**: 每個 Stream Processor 在同機嵌入一個 **RocksDB** (採 [Chapter 06](06-leveldb-hbase.md) 的 LSM-Tree 引擎!) 或記憶體結構, 讀寫計數全在本機瞬間完成.
- **變更日誌主題 (Changelog Topic)**: 每次更新 Local State Store 時, Kafka Streams 同步把這筆狀態變更寫入 Kafka 叢集中對應的專屬 **Changelog Topic** (設定為 **Log-Compacted**, Kafka 背景會針對同一個 Key 壓縮清除過時舊值, 永久保留每個 Key 的最新狀態, 避免歷史無限膨脹!).

![Kafka Streams 執行拓撲 DAG, Local State Store 與 Changelog Topic (成大講義 P235)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-streams-topology.png)

圖 8.7 - 可執行 Processor Topology 與狀態容錯架構: Stream Processor 讀寫本地 RocksDB State Store, 並同步備份至 Changelog Topic 供故障還原 (成大講義 P235).

用一組具體數值完整走過"正常累積 -> 節點當機 -> Rebalance -> Changelog 重播還原 -> 續跑"的每一步驟:

1. **正常執行階段 (Worker 1 負責 `user-clicks-topic` 的 Partition 0)**:
   - 輸入事件依序抵達: Offset 0 `("u1", click)` -> Offset 1 `("u2", click)` -> Offset 2 `("u1", click)` -> Offset 3 `("u1", click)`.
   - Worker 1 的 Local RocksDB State Store 狀態依序推進至 `{u1: 3, u2: 1}`.
   - 同步寫入 Changelog Topic 的變更紀錄為 `("u1", 1), ("u2", 1), ("u1", 2), ("u1", 3)` (經 Log Compaction 壓縮後精簡為最新狀態 `("u2", 1), ("u1", 3)`).
   - Worker 1 定期提交輸入消費進度 Offset $= 4$ (表示 Offset `0..3` 皆已處理並備份).
2. **節點崩潰 (Worker 1 斷電)**:
   - Worker 1 瞬間失聯, 其本機硬碟與記憶體裡的 RocksDB State Store `{u1: 3, u2: 1}` 完全無法存取.
3. **群組再平衡與 Changelog 狀態還原 (Worker 2 接手)**:
   - Consumer Group 偵測 Worker 1 離線, 觸發 **Rebalance**, 將 Partition 0 的有狀態 Task 指派給存活的 **Worker 2**.
   - Worker 2 此刻的本地 RocksDB 是空的! **它不需要回頭把 `user-clicks-topic` 從開站第一天的數十億筆原始點擊事件全部重算一遍!**
   - Worker 2 只需從頭拉取並 **重播 (Replay)** 該分區對應的壓縮型 **Changelog Topic** (`("u2", 1), ("u1", 3)`), 迅速在本地重建出與故障前完全一模一樣的 RocksDB State Store `{u1: 3, u2: 1}`!
4. **無縫接續消費**:
   - 狀態還原完成後, Worker 2 讀取最後提交的輸入 Offset $= 4$, 接著處理下一筆新點擊 Offset 4 `("u1", click)`, 正確更新為 `{u1: 4, u2: 1}` 並送往 Sink Processor!

```mermaid
sequenceDiagram
    participant IN as user-clicks-topic (P0)
    participant W1 as Worker 1 (Local RocksDB)
    participant CL as Changelog Topic (Log-Compacted)
    participant W2 as Worker 2 (接手實例)
    IN->>W1: Offset 0..3: u1, u2, u1, u1
    Note over W1: 更新本地 RocksDB → {u1: 3, u2: 1}
    W1->>CL: 寫入狀態變更備份 (壓縮後保留 u2:1, u1:3)
    Note over W1: 提交輸入 Offset = 4
    Note over W1: Worker 1 崩潰，本地 RocksDB 遺失！
    Note over W2: Rebalance 將 P0 任務轉交 Worker 2
    CL->>W2: 重播 Changelog (u2:1, u1:3)
    Note over W2: 快速重建本地 RocksDB → {u1: 3, u2: 1}
    IN->>W2: 從已提交 Offset = 4 續讀新事件 (u1) → {u1: 4, u2: 1}
```

圖 8.8 - Kafka Streams 故障復原完整時序: 當 Worker 1 崩潰遺失本地 RocksDB 時, 接手的 Worker 2 透過重播壓縮型 Changelog Topic 重建本地狀態, 再從最後提交的輸入 Offset 接續處理 (成大講義 P227, P235).

實務部署還可以再加兩層強化: 若狀態表非常龐大 (數十 GB), 從頭重播 Changelog 可能需要數分鐘, 此時可設定 **Standby Replicas**, 讓備援節點平時就默默尾隨消費 Changelog Topic 維持熱備份的 RocksDB, 一旦主節點當機幾乎秒級接管; 若業務要求嚴格不重算不漏算 (Exactly-Once Semantics, EOS), Kafka Streams 則啟動 Kafka 交易, 將"寫出 Sink 結果, 寫入 Changelog 與提交輸入 Offset"綁成單一原子操作, 徹底杜絕崩潰發生在寫完 Changelog 與提交 Offset 之間的重複計數問題.

### 5.4 Kafka Connect 與全章理論對照總表

除了流內計算, 企業還常需要將現有的關聯式資料庫 (如 MySQL 變更資料擷取) 與外部資料倉儲串接進 Kafka. **Kafka Connect** 提供標準化且可水平擴展的連接器框架 (P236): **Source Connectors** 負責把外部系統的資料變化匯入 Kafka Topics, **Sink Connectors** 負責將 Kafka Topics 的串流持續匯出到外部儲存 (如 HDFS, Elasticsearch 或 HBase), 免除團隊反覆撰寫客製化搬運腳本.

講義 P237 總結了一條貫穿全學期的深刻洞察 — 現代看似炫目的工程架構, 背後全都是前面章節建立的持久分散式系統原理:

| 系統元件 | Kafka 工程實作機制 | 背後對應的分散式系統理論 |
| --- | --- | --- |
| Kafka Partition | Append-only Commit Log + 連續 Offset | Total Order Broadcast ([Ch05](05-consistency-replication-transactions.md)) |
| ISR Replication | ISR 確認與 ZooKeeper/KRaft 選主 | Paxos / ZAB 共識 ([Ch02](02-fault-tolerance-paxos-raft.md), [Ch03](03-zookeeper.md)) |
| Stream Recovery | Local State Store + Changelog Checkpoints | Chandy-Lamport Snapshots 與 Recovery Line ([Ch01](01-logical-clocks-checkpointing.md)) |
| Broker Storage | Sequential Log Segments + OS Page Cache | External Memory Model 與 LSM-Tree/WAL ([Ch06](06-leveldb-hbase.md)) |

## 6. 銜接下一章: 當節點彼此互不信任時

回顧前八章的所有系統 — Paxos/Raft, ZooKeeper, HBase, HDFS, Spark 與 Kafka — 它們有一個共同的隱含前提: 所有伺服器都屬於同一組織或受信任機房, 節點只會當機或網路延遲 (Crash-Recovery 模型), **不會蓄意偽造交易或竄改歷史日誌**. 當我們跨出單一組織邊界, 讓互不信任的陌生節點在開放網路中共同維護一份抗篡改帳本時, 整套假設徹底改變.[Chapter 09](09-blockchain-foundations.md) 將進入 **區塊鏈基礎**, 解析開放網路如何靠密碼學, PoW 共識與確定性虛擬機解決無信任協作難題.

## 7. 英文選擇題與逐項解析

### Q1 — Kafka `sendfile()` Zero-Copy

How does Linux `sendfile()` Zero-Copy accelerate Kafka's delivery of log segments from a broker to consumers?

- A. It deserializes and re-compresses every message inside the JVM heap before transmission.
- B. It enables the OS kernel to stream bytes directly from the Kernel Page Cache to the Network NIC (passing lightweight descriptors to the socket buffer for Direct DMA), eliminating the two CPU copies into and out of User Space (JVM).
- C. It bypasses the Network NIC and writes bytes directly onto the consumer's local disk.
- D. It disables disk persistence so all Kafka topics reside exclusively in CPU L1 cache.

**答案: B.** A: Zero-Copy 正是為了避免把資料搬進 JVM Heap 與觸發 GC. B: 徹底消除 `Page Cache -> User Space -> Socket Buffer` 兩次 CPU 拷貝並將上下文切換從 4 次減半為 2 次. C: 封包仍須經由網卡傳輸. D: Kafka 仍將所有分區日誌持久化於磁碟.

### Q2 — Kafka Streams Changelog state recovery

In a stateful Kafka Streams application maintaining running click counts in a local RocksDB State Store, what is the role of the associated Changelog Topic?

- A. To store JVM thread dumps for offline profiling only.
- B. To durably back up State Store mutations in Kafka (typically log-compacted) so that after a worker crash or rebalance, the new instance can replay the changelog to rebuild its local State Store before resuming from the committed input offset.
- C. To enforce a single global total order across all unrelated topics in the cluster.
- D. To allow two consumers in the same Consumer Group to read the same partition simultaneously.

**答案: B.** A: Changelog 用於即時容錯狀態還原而非效能傾印. B: 正確描述 Local State Store 搭配壓縮型 Changelog Topic 的重播還原流程. C: Kafka 始終僅在單一 Partition 內保證全序. D: 同一 Consumer Group 內仍嚴格禁止雙消費者共讀同一 Partition.

### Q3 — Consumer Group partition exclusivity

A Kafka topic has 4 partitions (`P0` – `P3`). Consumer Group A has 2 consumers (`C1, C2`), and Consumer Group B has 5 consumers (`C3` – `C7`). Which assignment outcome is valid?

- A. In Group A, both consumers read all 4 partitions concurrently; in Group B, `C3` and `C7` share `P0`.
- B. In Group A, each consumer reads 2 partitions; in Group B, 4 consumers read 1 partition each while the 5th consumer (`C7`) remains idle, because a single partition can never be read by two consumers in the same group simultaneously.
- C. Group A and Group B must take turns and cannot consume the same topic simultaneously.
- D. Adding `C7` to Group B automatically splits `P3` into two partitions.

**答案: B.** A: 違反同一群組內單分區獨佔鐵律. B: 群組平行度上限等於 Partition 數量, 超出的消費者保持閒置待命. C: 不同 Consumer Group 各自獨立消費完整資料. D: 新增消費者不會自動改變 Topic 的分區數.

### Q4 — Producer `acks` durability trade-off

A producer sends offset 42 with `acks = 1` to a partition with replication factor 3. The Partition Leader writes offset 42 locally and returns success, then permanently crashes before followers fetch offset 42. What happens?

- A. Offset 42 is guaranteed to survive because `acks = 1` waits for all ISR replicas.
- B. Offset 42 can be lost after a follower (whose log ends at offset 41) is elected as the new leader; preventing this requires `acks = all` (combined with `min.insync.replicas` in production).
- C. Kafka automatically switches the producer to `acks = 0` to recover offset 42.
- D. ZooKeeper reconstructs the missing payload from its own memory.

**答案: B.** A: `acks = 1` 只等待 Leader 本地寫入, 不等待 Follower 複製. B: 精確點出 `acks = 1` 的資料遺失反例以及 `acks = all` 搭配 `min.insync.replicas` 的防護邊界. C: `acks = 0` 保障更弱. D: ZooKeeper 只保存控制面中繼資料, 不存訊息本文.

### Q5 — KStream vs KTable

In the Kafka Streams user-click pipeline (`user-clicks-topic` ->`stream()` ->`groupByKey().count()`), how do `KStream` and `KTable` differ?

- A. `KStream` models an unbounded stream of individual insert events (raw clicks), whereas `KTable` models a changelog stream representing the latest aggregated value per key (current click count per user).
- B. `KTable` cannot use a local state store.
- C. `KStream` only reads static batch files from HDFS.
- D. `KTable` discards keys and only retains offsets.

**答案: A.** A: 正確對照講義 P233–P234 的事件流與變更日誌表雙抽象. B: `KTable` 正是靠 Local State Store (RocksDB) 與 Changelog 維護聚合狀態. C: `KStream` 消費的是 Kafka 無界串流. D: `KTable` 依 Key 維護每個鍵的最新狀態.

## 8. 來源與投影片對照

| 講義 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P211–P216 | Batch vs Stream 與 Request/Response vs Pub/Sub | 緊耦合阻塞 vs Broker 匿名解耦與削峰緩衝 |
| P217–P219 | Kafka Brokers, Partitions 與 TOB 單分區全序 | Alice/Bob Key 雜湊保序與多區平行取捨 |
| P220–P224 | ZooKeeper/KRaft, ISR, `acks` 語義與 Consumer Groups | 圖 8.1, `acks=1` Offset 42 遺失反例, 4 分區對 Group A/B (含閒置 `C7`) |
| P225–P227 | 有狀態串流與 Chandy-Lamport 快照/恢復線 | $GS = \{\bigcup_i LS_i, \bigcup_{i,j} SC_{ij}\}$, C1/C2 孤兒訊息防護 |
| P228–P230 | 順序 I/O, OS Page Cache 與 `sendfile()` Zero-Copy | 圖 8.2, 64 MB 傳輸 4 拷貝 vs 0 CPU 拷貝與 TLS 適用邊界 |
| P231–P238 | Processor Topology, KStream/KTable, Changelog 與 Connect | 圖 8.3, `u1/u2` 崩潰重播還原時序, P237 理論對照表 |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P211–P238.
- 經典論文與官方文件背景: Kreps et al. (2011) *Kafka: a Distributed Messaging System for Log Processing*; Apache Kafka 官方架構文件 (Zero-Copy `transferTo`, ISR/`min.insync.replicas`, KRaft 與 Kafka Streams State Stores/Changelog Topics).

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的 Consumer Group 分區獨佔指派, `sendfile()` 拷貝次數對照與 Changelog 狀態重播還原模擬.
