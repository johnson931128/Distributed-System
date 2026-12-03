# Chapter 08 - 分散式資料串流架構 (Apache Kafka & Stream Processing)

本章對應成大講義 `reference/整包.pdf` P211-P238 (跳過封面與課程大綱 P211-P213, 依序對應 P214-P238). 承接 [Chapter 07](07-hdfs-mapreduce-yarn-spark.md) 的批次大數據系統, 當資料不再是存好再算的靜態檔案, 而是每秒湧入數百萬筆的無界即時事件流時, 系統架構該如何演進? 本章完整剖析 Apache Kafka 如何將前面章節建立的分散式理論 (Total Order Broadcast, Paxos/ZAB, Chandy-Lamport Snapshots 與 LSM-Tree) 落實為超高速的串流基礎設施.

---

## 1. 從批次處理走向即時串流與 Publish-Subscribe (P214-P216)

### 1.1 批次處理與資料串流典範的根本差異 (P214)

[Chapter 07](07-hdfs-mapreduce-yarn-spark.md) 介紹的 HDFS, MapReduce 與 Spark 都是針對 **批次處理** 打造的引擎, 但在許多即時場景下無法滿足時效要求:

> **Batch Processing (批次處理) vs Data Streaming Paradigm (資料串流典範)**: Batch Processing 將資料視為存放在磁碟上的 **有限靜態快照 (Finite Dataset)**, 常見於每晚定期執行的報表作業, 延遲高達數小時至數天. Data Streaming Paradigm 則把資料視為一條 **無限, 無界的連續事件序列 (Infinite, Unbounded Sequence of Events)**, 必須在毫秒到秒級內即時攝取, 緩衝, 路由並持續計算.

想像信用卡盜刷攔截, 工廠感測器即時異常告警或即時個人化推薦: 如果等到隔天凌晨批次作業跑完才發現盜刷, 損失早已無法挽回. 串流架構的核心工程難題在於: **如何在分散式叢集上, 可靠且低延遲地承接並處理源源不絕的海量連續事件?**

### 1.2 為什麼不用 Request/Response? Publish/Subscribe 的解耦與削峰 (P215-P216)

如果讓上游訂單服務在每筆交易成立時, 直接透過同步的 **Request/Response** 呼叫下游的風控服務, 通知服務與分析服務, 系統立刻陷入緊耦合困境 (P215):

> **REST API / RPC (Request/Response 模型)**: 同步且緊耦合的客戶端-伺服器呼叫方式. 呼叫端送出請求後必須阻塞等待對方回覆; 只要下游服務當機, 網路抖動或尖峰負載變慢, 上游請求便跟著阻塞甚至連帶雪崩失敗. 此外, 每新增一個需要接收訂單資料的部門, 上游服務就必須修改程式碼加一條新的呼叫路徑.

**發布/訂閱模型 (Publish/Subscribe)** 引入一層中介的事件服務 (Event Broker), 徹底切開上下游依賴 (P215-P216):

> **Publish/Subscribe (Pub/Sub, 發布/訂閱模型) 與 Event Broker (事件代理中介)**: 非同步且解耦的通訊模型. 生產者 (Publishers / Producers) 只管將事件發布至中介的 Event Broker, 消費者 (Subscribers / Consumers) 則向 Broker 訂閱有興趣的事件流, 雙方完全不需要直接連線.

> **Buffering (流量削峰 / 緩衝)**: 當短時間突發流量 (例如雙十一搶購) 遠超過下游消費者的處理上限時, Broker 將湧入的事件持久化暫存起來, 讓下游依自身消化速率平順讀取, 避免服務被瞬間流量沖垮.

Pub/Sub 同時帶來兩大解耦效益:
1. **空間與匿名解耦**: 發布者不需要知道下游有多少訂閱者, 也不需要知道它們的 IP 位址; 新增一個分析服務只要向 Broker 訂閱即可, 上游完全免改程式.
2. **時間解耦與容錯緩衝**: 即使下游服務停機維護十分鐘, 上游依然正常寫入事件; 待下游重啟後再從中斷處補讀, 不會遺失任何交易事件.

![Publish-Subscribe 事件代理中介架構 (成大講義 P216)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-pubsub-overview.png)

圖 8.1 - Publish-Subscribe 架構: 透過中介 Event Service 實現生產者與消費者的匿名解耦與流量削峰緩衝 (成大講義 P216).

---

## 2. Apache Kafka 架構與理論橋樑: 單分區全序與因果性 (P217-P219)

**Apache Kafka** (Kreps et al., 2011) 是現代分散式串流架構的事實標準. 它本質上不是傳統讀完就刪的記憶體佇列, 而是一個分散式, 可水平切分且持久容錯的 **追加式提交日誌**:

> **Append-Only Commit Log (追加式提交日誌)**: 只能把新事件順序附加在檔案尾端, 不能任意修改既有歷史紀錄的持久化日誌結構.

### 2.1 Brokers, Topics, Partitions 與 Leader-Follower 副本 (P217-P218)

理解 Kafka 的實體與邏輯階層, 必須先掌握四個核心元件:

> **Broker (代理節點)**: 組成 Kafka 叢集的實體伺服器, 負責將收到的事件順序持久化到磁碟, 並對外提供讀寫服務.

> **Topic (主題) 與 Partition (分區)**: 邏輯上同類型的事件流歸類為一個 Topic (例如 `user-clicks-topic`). 因為單台伺服器扛不住全公司流量, 每個 Topic 會被水平切成多個 Partitions (`P0, P1, P2, P3`), 分散託管在不同 Broker 上作為平行吞吐與水平擴展的基本單位.

> **Offset (偏移量)**: 單一 Partition 內每筆事件的唯一單調遞增整數位置編號 (`0, 1, 2, ...`). 消費者透過記住自己讀到的 Offset 追蹤進度, 也能隨時把 Offset 往回調以重播歷史事件.

> **Replication Factor (複製因子)**: 每個 Partition 橫跨多台不同 Broker 保存的副本總數. 其中 1 台擔任 **Leader** 承接所有讀寫請求, 其餘 **Followers** 持續從 Leader 同步拉取日誌作為熱備援, 防止單機硬碟損毀造成資料遺失.

![Kafka Brokers, Partitions 與 Leader-Follower 副本分布 (成大講義 P218)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-partitions.png)

圖 8.2 - Kafka Topics, Partitions 與副本分布: Partitions 作為水平擴展與平行度單位, 並以 Leader/Replica 保障容錯 (成大講義 P218).

### 2.2 連結前序理論: Total Order Broadcast 與單分區因果取捨 (P219)

對照 [Chapter 05](05-consistency-replication-transactions.md) 的 **全序廣播 (Total Order Broadcast, TOB)** 與 [Chapter 01](01-logical-clocks-checkpointing.md) 的因果順序, 如果強迫全叢集跨所有 Topics 與 Partitions 維持單一全域順序, 就必須讓所有訊息流過同一道共識瓶頸, 吞吐量將徹底鎖死. Kafka 做出了一個極為關鍵的架構取捨:

> Kafka trades off global total ordering (across all topics/partitions) for extreme scalability, restricting total order guarantees strictly to individual partitions.

> **Total Order Broadcast (TOB, 全序廣播)**: 詳見 [Chapter 05](05-consistency-replication-transactions.md), 要求若訊息 $m_1$ 在任一節點先於 $m_2$ 交付, 則全體節點都必須以完全相同的順序看見 $m_1$ 先於 $m_2$.

Kafka 的排序邊界可歸納為兩條規則:
1. **單一 Partition 內嚴格局部全序**: 每個 Partition 就像一面帶有遞增編號的公佈欄 (Bulletin Board), 所有讀取該 Partition 的消費者看到的事件順序完全一致; 同一條執行緒連續送進同一個 Partition 的因果事件 ($e_i \to e_j$) 自然保持先後順序, 無須付出昂貴的 Vector Clocks 開銷.
2. **跨 Partition 不保證全域順序**: 分散在不同 Partition 的兩筆事件可能由不同消費者以任意先後順序讀出.

**實務如何同時兼顧 "同用戶因果保序" 與 "多 Partition 高平行度"?** 用電商訂單系統追蹤步驟:

1. **問題情境**: 假設 `orders` Topic 有 4 個 Partitions (`P0..P3`). 使用者 Alice 先送出 "建立訂單", 再送出 "取消訂單". 若兩筆事件隨機輪詢落到 `P0` 與 `P1`, 下游消費者可能先讀完 `P1` 的 "取消" 才讀到 `P0` 的 "建立", 導致業務狀態錯亂.
2. **解法 (指定 Message Key)**: Producer 在建立 `ProducerRecord(topic, key, value)` 時填入 `key = "Alice"`.
3. **雜湊分區保證同鍵同區**: Kafka 依 $\mathrm{hash}(\text{key}) \bmod \text{numPartitions}$ 計算目標分區編號, 保證 Alice 的所有訂單事件 **必定全部落入同一個 Partition** (例如全進 `P0`), 嚴格鎖住因果順序; 同時間 Bob 的事件雜湊進 `P2`, 與 Alice 平行處理互不阻塞.

---

## 3. 共識, ISR 複寫, 讀寫語義與 Consumer Groups (P220-P224)

### 3.1 控制面共識 (ZooKeeper / KRaft) 與 In-Sync Replicas (P220-P221)

如果託管 `P0` Leader 的 Broker 1 突然斷電, 叢集要如何安全選出新的 Partition Leader, 避免網路分區時同時出現兩台節點自稱 Leader 的腦裂 (Split-Brain)?

> **KRaft (Kafka Raft)**: 現代 Kafka 內建於 Broker 叢集內部的 Raft 共識協議層 (基礎原理見 [Chapter 02](02-fault-tolerance-paxos-raft.md)). 早期 Kafka 必須額外部署 [Chapter 03](03-zookeeper.md) 的 **ZooKeeper** (ZAB 共識) 來追蹤哪些 Broker 存活與各 Partition 的 Leader 歸屬; 導入 KRaft 後移除了外部 ZooKeeper 依賴, 讓中繼資料管理更精簡並支援更多分區.

> **ISR (In-Sync Replicas, 同步副本集合)**: 針對單一 Partition, 由目前的 Leader 以及所有同步進度緊跟在後 (落後時間或偏移量未超標) 的 Followers 共同組成的副本集合.

ISR 的動態維護步驟如下:
1. 正常情況下, Leader 與所有健康 Follower 都在 ISR 集合內.
2. 若某台 Follower 因網路擁塞或磁碟卡頓長期追不上 Leader 的最新日誌, 控制面會將它暫時 **移出 ISR**, 避免單一台慢節點把整個分區的寫入延遲拖垮.
3. 待故障排除且該 Follower 追平最新日誌後, 再重新納入 ISR. 當 Leader 當機時, 控制面只會從當前 ISR 中挑選資料最新的副本接任新 Leader.

![Kafka 叢集透過 ZooKeeper 或 KRaft 進行控制面協調 (成大講義 P221)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-zk-kraft.png)

圖 8.3 - Kafka 叢集協調架構: 由 ZooKeeper 或內建 KRaft 共識層管理 Broker 存活與各 Partition Leader 歸屬 (成大講義 P221).

### 3.2 Producer 寫入確認層級 (`acks`) 與資料遺失反例 (P220, P222)

Producer 發送事件時, 透過 `acks` 參數在 "極低延遲" 與 "零資料遺失" 之間選擇防護檔位:

> **acks (Acknowledgment Level, 寫入確認層級) 與 min.insync.replicas**: `acks` 決定 Producer 送出訊息後, 要等到多少副本落盤確認才算寫入成功; `min.insync.replicas` 則是 Broker 端設定的最低安全門檻, 規定當存活 ISR 數量低於此數值時直接拒絕 `acks = all` 的寫入.

> **At-most-once / At-least-once / Exactly-Once Semantics (EOS)**: 訊息傳遞的三種語義保證. At-most-once 最多送達一次 (可能遺失, 不會重複); At-least-once 至少送達一次 (不遺失, 但重試可能重複); Exactly-Once 確保每筆事件最終對系統狀態恰好生效一次.

| `acks` 參數 | 伺服器回覆成功的條件 | 延遲與容錯邊界 |
| --- | --- | --- |
| `acks = 0` | 發後不理 (Fire-and-forget), 送進本機網路緩衝即當作成功 | 延遲最低, 吞吐最高; 封包遺失或 Broker 當機直接掉資料 (At-most-once) |
| `acks = 1` | 等待 Partition Leader 寫入本地日誌即回覆成功 | 延遲折衷; 存在 Leader 當機掉資料風險 (見下方反例) |
| `acks = all` (或 `-1`) | 等待當前整個 ISR 集合確認寫入才回覆成功 | 安全性最高; 講義 P220 與 P222 將其類比 Paxos Phase 2 達多數 Quorum 確認語義 |

#### 反例追蹤: 為什麼 `acks = 1` 仍會遺失 "已經回報成功" 的訊息?

假設 `P0` 有 3 份副本 (`Broker 1` 為 Leader, `Broker 2` 與 `Broker 3` 為 Followers):

1. Producer 以 `acks = 1` 送出訊息 Offset 42.
2. `Broker 1` 將 Offset 42 寫入本機磁碟後, 立刻回覆 Producer `"Success!"`.
3. 就在 `Broker 2` 與 `Broker 3` 還沒來得及把 Offset 42 拉過去的幾毫秒內, `Broker 1` 硬碟永久損毀.
4. 控制面立刻從 ISR 選出 `Broker 2` 成為新 Leader — 但 `Broker 2` 的日誌只到 Offset 41! 於是這筆曾經向 Producer 承諾成功的 Offset 42 就永久蒸發了.

#### 進階工程邊界: 為什麼 `acks = all` 必須搭配 `min.insync.replicas`?

改成 `acks = all` 後, `Broker 1` 必須等到 ISR 中的其他副本也把 Offset 42 落盤確認才回覆 Producer, 即使 `Broker 1` 隨即損毀, 新 Leader 仍持有 Offset 42. 然而在真實生產環境存在一個陷阱:

1. `acks = all` 等待的是 **當前的 ISR 集合**.
2. 萬一 `Broker 2` 與 `Broker 3` 先後故障被移出 ISR, 此時 ISR 縮減成 **只剩 `Broker 1` 自己 1 台**.
3. 若未設定安全下限, `acks = all` 會在零備援副本的狀態下直接回覆成功, 退化成與 `acks = 1` 一樣危險!
4. **正確實務配置**: 搭配 `min.insync.replicas` (例如副本數 $3$ 搭配 `min.insync.replicas = 2`). 一旦存活 ISR 跌破 $2$, Broker 直接拒絕寫入並回傳錯誤, 寧可暫時犧牲寫入可用性 (偏向 CAP 中的 CP), 也要守住多數副本落盤的零遺失邊界.

### 3.3 Core Client APIs 與 Pull-based 消費設計 (P223)

Kafka 用戶端 API 分為非同步寫入與拉取式消費兩套核心設計:

> **ProducerRecord 與 Future<RecordMetadata> / Callback**: `KafkaProducer` 將每筆事件封裝為 `ProducerRecord(topic, key, value)` 送出. 為了壓榨吞吐量, 寫入採非同步批次發送並回傳 `Future<RecordMetadata>` 或註冊非同步回呼函式 (Callback), 不必每寫一筆就卡住等待網路往返.

> **Pull-based Consumption (拉取式消費) 與 Backpressure (背壓)**: `KafkaConsumer` 透過持續呼叫 `poll()` 迴圈主動向 Broker 拉取資料, 並控制自動或手動提交 Offset. Backpressure 指下游處理速度跟不上上游送入速度時所產生的流量壓力.

**為什麼 Kafka 讓 Consumer 主動 `poll()` (Pull), 而不是 Broker 主動推送 (Push)?** 因為不同下游微服務的處理能力天差地遠 (有的每秒處理十萬筆, 有的需查資料庫每秒只能處理五百筆). Push 模式極易把慢速消費者直接灌爆造成背壓崩潰; Pull 模式則把節奏掌控權交還給消費者, 處理完這批再拉下一批, 且能自然合併批次讀取以最大化網路與磁碟效率.

### 3.4 Consumer Groups 與分區獨佔平行規則 (P224)

當單一消費者處理速度跟不上整個 Topic 的寫入流量時, 必須啟動多個消費者實例共同分攤工作. Kafka 引入 **消費者群組 (Consumer Group)** 並設下一條不可違反的鐵律:

> Core Rule: A single partition can never be read by two consumers in the same group simultaneously, ensuring strict message ordering.

> **Consumer Group (消費者群組) 與 Rebalance (再平衡)**: 擁有相同 `group.id` 的一組消費者實例, 共同分工讀取同一個 Topic 的所有 Partitions. 當群組內有消費者當機離線或新加入時, Kafka 會自動觸發 **Rebalance**, 重新把 Partitions 分配給目前存活的組員.

對照講義 P224 的具體拓樸 (Topic 有 `P0, P1, P2, P3` 共 4 個 Partitions):

![Kafka Consumer Groups A 與 B 對應 4 個 Partitions 的平行消費規則 (成大講義 P224)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-consumer-groups.png)

圖 8.4 - Consumer Groups 分區獨佔規則: Group A (2 位消費者) 各分擔 2 個分區, Group B (4 位消費者) 1 對 1 達最大平行度; 若同組再增加第 5 位消費者則必閒置 (成大講義 P224).

這條鐵律讓 Kafka 同時支援兩種經典訊息模式:

1. **群組內負載均衡 (Point-to-Point Queue)**:
   - **Group A (2 位消費者)**: `C1` 獨佔 `P0, P1`, `C2` 獨佔 `P2, P3`, 兩人平分工作量.
   - **Group B (4 位消費者)**: `C3 -> P0`, `C4 -> P1`, `C5 -> P2`, `C6 -> P3`, 達到 $1:1$ 的最大平行度上限.
   - **超額實例必閒置**: 如果在 Group B 裡硬加入第 5 位消費者 `C7`, 因為不能讓兩個同組消費者同時讀同一個 Partition (否則會破壞該分區內部順序), `C7` 只能處於 **閒置待命 (Idle)** 狀態, 直到 `C3..C6` 中有人故障觸發 Rebalance 才接手!
2. **跨群組獨立廣播 (Pub/Sub)**: Group A (例如風控服務) 與 Group B (例如即時報表服務) 各自獨立維護自己的消費 Offset, 兩組同時完整讀完 `P0..P3` 的全部事件, 彼此完全不干擾.

---

## 4. 理論橋樑: 有狀態串流, 一致切面與恢復線 (P225-P227)

讀出事件流之後, 若應用程式只是做無狀態的單筆過濾 (例如過濾出大於 1,000 元的交易), 節點當機重啟只要接著讀下一個 Offset 就行了. 串流處理真正的硬骨頭是 **有狀態算子**:

> **Stateful Operators (有狀態算子)**: 必須在工作節點記憶體或本機磁碟維護跨事件累計狀態的串流運算, 例如滑動視窗統計過去 5 分鐘點擊數, 累計每位使用者的消費總額, 或串流 Join.

當持有本機狀態的工作節點突然當機, 記憶體狀態瞬間歸零 — 系統要如何在 **不暫停整條持續湧入的資料流** 且 **不從頭重算整個月歷史** 的前提下, 精確無誤地救回累計狀態? 講義 P225-P227 直接回扣 [Chapter 01](01-logical-clocks-checkpointing.md) 的分散式快照理論, 界定正確串流恢復的數學標準:

### 4.1 一致全域狀態與無孤兒訊息條件 (P225-P226)

> **Consistent Global State (一致全域狀態), Cut (切面) 與 Orphan Message (孤兒訊息)**: 詳見 [Chapter 01](01-logical-clocks-checkpointing.md). Cut 將分散式系統的時空圖切分為過去與未來兩半; 孤兒訊息是指 "在切面裡記錄了下游已經收到並套用該訊息, 卻沒記錄到上游曾經發送它" 的因果矛盾狀態.

系統的 **全域狀態 (Global State)** 必須同時涵蓋各串流節點的本地狀態 $LS_i$ 與通道中尚未處理完的在途訊息 $SC_{ij}$:

$$
GS = \left\{\bigcup_i LS_i,\ \bigcup_{i,j} SC_{ij}\right\}
$$

一個合法的恢復切面必須嚴格滿足兩條一致性條件 (P226):

1. **條件 C1**: 若訊息接收事件 $\mathrm{rec}(m_{ij})$ 落在切面的過去側, 其對應的上游發送事件 $\mathrm{send}(m_{ij})$ 也必須落在過去側.
2. **條件 C2 (禁止孤兒訊息)**: 已被記錄接收的訊息, 其發送事件絕不能源自切面的未來側.

**對串流系統的直接意義**: 若某個下游串流任務從檢查點復原, 它載入的累計狀態裡絕不能包含任何 "上游發送端回滾後已經忘記, 但下游卻已經算進去" 的幽靈事件!

### 4.2 Chandy-Lamport 快照, R-Graph 與恢復線 (P227)

> **R-Graph (Rollback-Dependency Graph, 回滾相依圖) 與 Recovery Line (恢復線)**: R-Graph 追蹤不同節點各次檢查點之間的訊息依賴, 用來剔除會產生孤兒路徑或之字形循環 (Zigzag Cycle) 的無效組合; 剩下的最新有效一致全域快照集合即稱為 Recovery Line, 讓系統故障時回滾損失的運算量降到最低.

從理論走到工程的對應步驟 (P227):
1. **理論機制**: Chandy-Lamport 演算法透過在資料通道插入非同步 **Marker 標記訊息**, 在不凍結全叢集的前提下拍出本地狀態與在途訊息, 再透過 R-Graph 找出最新合法的 **Recovery Line**.
2. **Kafka Streams 的工程落地**: 我們將在第 6 節看到, Kafka Streams 用 **定期提交的輸入 Offset** 搭配 **備份狀態變更的 Changelog Topic** 作為可重播的局部檢查點, 讓失敗的串流任務能精準對齊恢復線重建本地狀態並無縫續跑.

---

## 5. 為什麼 Kafka 這麼快? 順序 I/O, Page Cache 與 `sendfile()` Zero-Copy (P228-P230)

在進入 Kafka Streams 實戰之前, 講義 P228-P230 先解答一個令許多工程師驚訝的核心問題: **Kafka 把每一筆事件都老老實實持久化寫進硬碟, 為什麼還能用普通商用伺服器撐起每秒數百萬筆的吞吐量?** 答案是三大徹底順應作業系統與硬體物理特性的系統工程設計.

### 5.1 順序追加日誌 (與 LSM-Tree 同源) 與 OS Page Cache (P228-P229)

> **Log Segments (日誌段檔案)**: Kafka 在磁碟上將單一 Partition 切分為一連串固定大小上限 (例如 $1\text{ GB}$) 的順序追加檔案段, 方便舊資料到期時直接整檔刪除或壓縮.

> **OS Page Cache (作業系統分頁快取) vs JVM Heap / Full GC**: OS Page Cache 是 Linux 核心直接利用伺服器空閒實體 RAM 維護的磁碟快取層; JVM Heap 則是 Java 程式在 User Space 管理的物件記憶體區, 堆放過多資料時會觸發耗時數秒的 Full Garbage Collection (全域垃圾回收暫停).

Kafka 儲存層的兩大加速支柱:

1. **順序磁碟 I/O (與 LSM-Tree 同源, P229)**: 回顧 [Chapter 06](06-leveldb-hbase.md) 的外部記憶體模型與 [Chapter 07](07-hdfs-mapreduce-yarn-spark.md) 的硬碟物理瓶頸 — 隨機磁碟尋道耗時 $O(10^{-3})$ 秒會摧毀頻寬. Kafka Partition 的 Log Segments 在設計血統上與 LevelDB/HBase 的 WAL 與 SSTable 如出一轍: 寫入永遠順序追加在檔尾, 讀取沿著 Offset 順序往後掃描, 徹底避開 B+ Tree 就地隨機更新的嚴重寫入放大, 達到均攤 $O(1/B)$ 的連續磁碟吞吐率.
2. **完全仰賴 Linux OS Page Cache 而非 JVM Heap (P228)**: Kafka 雖以 Java/Scala 開發, 卻刻意不在 JVM Heap 中快取大量訊息, 原因有三:
   - Java 物件標頭與指標會讓原始位元組在記憶體內膨脹數倍;
   - 數十 GB 的 JVM Heap 一旦觸發 Full GC 會導致 Broker 凍結數秒, 被誤判為當機踢出 ISR;
   - 交由 OS Page Cache 管理後, 就算 Kafka Broker 行程重啟, Linux 核心裡的快取依然溫熱不必重新暖機! 當即時消費者緊跟生產者讀取最新事件時, 熱資料直接從 Page Cache 命中送出, 根本連磁碟讀取都省下來了.

### 5.2 `sendfile()` Zero-Copy 資料傳輸的完整步驟剖析 (P230)

即使資料已經躺在核心的 Page Cache 裡, 若 Broker 用傳統網路程式的 `read()` + `write()` 把日誌區塊傳給遠端 Consumer, CPU 還是會被大量毫無意義的記憶體複製拖垮.

> **DMA (Direct Memory Access, 直接記憶體存取)**: 允許硬碟控制器或網卡 (NIC) 直接在硬體裝置與主記憶體之間搬運資料, 不必佔用 CPU 逐一搬運每個位元組.

> **Context Switch (上下文切換)**: CPU 在使用者空間 (User Space) 與作業系統核心空間 (Kernel Space) 之間切換執行權限與暫存器狀態的開銷.

> **Zero-Copy (`sendfile()` 與 Scatter-Gather DMA)**: Linux 系統呼叫 (Java 透過 `FileChannel.transferTo()` 調用), 讓作業系統核心直接把資料從 Page Cache 交給網卡送出, 徹底繞過 User Space 達成 **零次 CPU 資料拷貝**.

假設 Broker 要將一段 $64\text{ MB}$ 的 Partition 日誌透過 TCP Socket 送給遠端 Consumer, 逐步數清兩種路徑的拷貝次數與上下文切換:

#### 路徑一: 傳統 `read(file, tmp_buf, len)` + `write(socket, tmp_buf, len)`

1. 應用程式呼叫 `read()` (**第 1 次上下文切換**: User -> Kernel).
2. DMA 引擎將 $64\text{ MB}$ 從 **Disk 拷貝至 Kernel Page Cache** (**Copy 1: DMA**).
3. CPU 親自將 $64\text{ MB}$ 從 **Kernel Page Cache 拷貝至 User Space JVM Buffer** (**Copy 2: CPU Copy 1**), 並返回使用者空間 (**第 2 次上下文切換**: Kernel -> User).
4. 應用程式原封不動拿著這塊位元組呼叫 `write()` (**第 3 次上下文切換**: User -> Kernel).
5. CPU 再次將這 $64\text{ MB}$ 從 **User Space JVM Buffer 拷貝回 Kernel Socket Buffer** (**Copy 3: CPU Copy 2**).
6. DMA 引擎將 $64\text{ MB}$ 從 **Kernel Socket Buffer 送往 Network NIC** (**Copy 4: DMA**), 返回使用者空間 (**第 4 次上下文切換**: Kernel -> User).

這條路徑耗費 **4 次資料拷貝 (含 2 次昂貴 CPU 拷貝)** 與 **4 次上下文切換**. 最浪費的是: Kafka Broker 根本不需要在 JVM 裡拆解或修改這段早已序列化好的訊息位元組, 搬進 User Space 又搬回 Kernel Space 純粹是在燒掉 CPU 週期並污染 L1/L2 快取!

#### 路徑二: Kafka Zero-Copy (`sendfile()`)

1. 應用程式單次呼叫 `sendfile(socket, file, offset, len)` (**第 1 次上下文切換**: User -> Kernel).
2. 若資料尚未命中快取, DMA 從 **Disk 拷貝至 Kernel Page Cache** (若熱資料剛由 Producer 寫入並留在 Page Cache, 連這次磁碟讀都省下變成 **0 次**!).
3. 核心 **徹底繞過 User Space (JVM)**! 搭配支援 **Scatter-Gather DMA** 的現代網卡, 核心甚至不必把資料複製到 Socket Buffer, 只把極輕量的 **記憶體描述子 (Descriptor: 指向 Page Cache 的起始位址與長度)** 放進 Socket Buffer.
4. 網卡的 DMA 引擎依描述子直接透過 **Direct DMA** 從 **Kernel Page Cache 讀取位元組送上網路**, 完成後返回使用者空間 (**第 2 次上下文切換**: Kernel -> User).

![傳統 Read/Write 與 Kafka sendfile() Zero-Copy 傳輸路徑對照 (成大講義 P230)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-sendfile-zerocopy.png)

圖 8.5 - 傳統 Read/Write 經過 User Space (JVM) 造成兩次多餘 CPU 拷貝; Kafka `sendfile()` Zero-Copy 繞過 JVM, 由核心透過 Direct DMA 從 Page Cache 直送網卡 (成大講義 P230).

| 效能指標 (單次日誌段傳輸) | 傳統 `read()` + `write()` | Kafka Zero-Copy (`sendfile()`) |
| --- | --- | --- |
| CPU 參與的資料拷貝次數 | 2 次 (Page Cache -> JVM -> Socket Buffer) | **0 次** (徹底繞過 User Space) |
| DMA 資料拷貝次數 | 2 次 (Disk -> Page Cache, Socket -> NIC) | 2 次 (若 Page Cache 命中僅 **1 次**: Page Cache -> NIC) |
| 核心 / 使用者上下文切換 | 4 次 | **2 次** |

> **TLS/SSL (傳輸層加密) 的 Zero-Copy 適用邊界**: `sendfile()` 成立的前提是 Broker 在核心層 **完全不改動傳輸位元組**. 如果叢集在應用層啟用軟體 TLS/SSL 加密 (必須將明文拉進 User Space 加密再送出), 或因新舊版本 Consumer 格式不相容迫使 Broker 在 JVM 內轉換訊息格式, 資料便必須退回 User Space 路徑而失去完整零拷貝加速 (使用核心層 kTLS 或硬體卸載時除外).

---

## 6. 有狀態串流處理實戰: Kafka Streams 與 Kafka Connect (P231-P237)

回到第 4 節留下的有狀態處理實作問題: 開發者如何利用 Kafka 建置即時計算管線, 並在當機時無損還原狀態?

### 6.1 Processor Topology (DAG) 與處理器底層機制 (P231-P232)

> **Processor Topology (處理器拓撲, DAG)**: 將多個處理節點串連成的有向無環資料流圖, 包含從 Topic 讀取事件的 **Source Processor**, 執行過濾/聚合/轉換的 **Stream Processor**, 以及把結果寫回目標 Topic 的 **Sink Processor**.

在底層運作上 (P232), 每個 Processor 節點本質上依然是由標準的 `KafkaConsumer` (拉取上游資料) 與 `KafkaProducer` (寫出下游結果) 驅動的事件管線, 只是把繁瑣的 Socket 連線, Offset 提交與 Rebalance 細節全數封裝隱藏起來.

### 6.2 Kafka Streams DSL: `KStream` vs `KTable` (P233-P234)

**Kafka Streams** 提供高階聲明式 **DSL**, 讓開發者用幾行宣告就能定義複雜的串流轉換, 再由 `StreamsBuilder` 編譯成可執行的 Processor Topology:

> **DSL (Domain-Specific Language, 領域特定語言) 與 StreamsBuilder**: Kafka Streams 提供的高階串流運算語法 (如 `filter`, `map`, `groupByKey`, `count`), `StreamsBuilder` 負責把這些宣告自動編譯成執行期 DAG 拓撲.

> **KStream (事件流) vs KTable (變更日誌表)**: `KStream` 代表無界的 **個別事件插入流**, 每筆紀錄都是獨立新事件 (例如 `("Alice", click)` 出現兩次代表點了兩下). `KTable` 代表 **變更日誌流 (Changelog Stream)**, 捕捉隨時間變動的最新狀態表, 針對同一個 Key 只代表最新覆蓋值 (例如 `("Alice", 2)` 代表 Alice 目前累計點擊數更新為 2).

以講義 P234 的 **使用者點擊追蹤管線 (User Click Tracking Pipeline)** 追蹤從高階 DSL 到執行期 DAG 的對應步驟:

1. `KStream` 透過 `stream()` 從 `user-clicks-topic` 攝取原始無界點擊事件流.
2. 呼叫 `groupByKey().count()` 將原始點擊流聚合為有狀態的 `KTable`, 即時維護每位使用者的最新累計點擊次數.
3. `StreamsBuilder` 將這段聲明編譯為可執行的三階段 DAG: `Source Processor (讀取 user-clicks)` -> `Stream Processor (Groupby & Count)` -> `Sink Processor (寫出結果)`.

![Kafka Streams DSL 使用者點擊追蹤管線: KStream 轉 KTable (成大講義 P234)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-streams-dsl.png)

圖 8.6 - Kafka Streams 高階 DSL 資料流: 原始點擊事件以 `KStream` 讀入, 經 `groupByKey().count()` 聚合為有狀態的 `KTable` (成大講義 P234).

### 6.3 Local State Store 與 Changelog Topic 狀態還原流程 (P235)

如果每收到一筆點擊事件都要透過網路查詢遠端資料庫來 "讀舊值 + 1 再寫回", 毫秒級吞吐量立刻毀於網路往返延遲. 為了兼顧 **本機微秒級存取** 與 **當機無損還原**, Kafka Streams 採用雙層狀態容錯架構:

> **Local State Store (本地狀態儲存, 預設 RocksDB)**: 嵌入在每個 Stream Processor 同機運作的高速鍵值儲存引擎 (RocksDB 正是採用 [Chapter 06](06-leveldb-hbase.md) 的 LSM-Tree 引擎!) 或記憶體雜湊表, 讓狀態讀寫全在本機瞬間完成.

> **Changelog Topic 與 Log Compaction (變更日誌主題與日誌壓縮)**: 每次更新 Local State Store 時, Kafka Streams 同步把變更寫入 Kafka 叢集中對應的專屬 Changelog Topic 作為遠端持久備份. Changelog Topic 啟用 **Log Compaction**, Kafka 背景程序會針對同一個 Key 自動清除過時舊版本, 永久只保留每個 Key 的最新值, 防止變更日誌無限膨脹.

![Kafka Streams 執行拓撲 DAG, Local State Store 與 Changelog Topic (成大講義 P235)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch08-kafka-streams-topology.png)

圖 8.7 - 可執行 Processor Topology 與狀態容錯架構: Stream Processor 讀寫本地 RocksDB State Store, 並同步備份至 Changelog Topic 供故障還原 (成大講義 P235).

#### 數值演練: 正常累積 -> 節點崩潰 -> Rebalance -> Changelog 重播還原 -> 續跑

追蹤負責 `user-clicks-topic` 分區 `P0` 的有狀態任務如何從崩潰中無損復原:

1. **正常處理階段 (Worker 1 持有 `P0`)**:
   - 輸入事件依序抵達: Offset 0 `("u1", click)` -> Offset 1 `("u2", click)` -> Offset 2 `("u1", click)` -> Offset 3 `("u1", click)`.
   - Worker 1 的本地 RocksDB State Store 狀態更新至 `{u1: 3, u2: 1}`.
   - 同步寫入 Changelog Topic 的變更序列為 `("u1", 1), ("u2", 1), ("u1", 2), ("u1", 3)` (經 Log Compaction 壓縮後精簡為最新狀態 `("u2", 1), ("u1", 3)`).
   - Worker 1 提交輸入消費進度 Offset $= 4$ (表示 Offset `0..3` 均已完成處理並安全備份).
2. **節點崩潰 (Worker 1 斷電)**:
   - Worker 1 瞬間失聯, 其本機硬碟與記憶體中的 RocksDB `{u1: 3, u2: 1}` 完全遺失.
3. **Rebalance 與 Changelog 狀態還原 (Worker 2 接手)**:
   - Consumer Group 偵測 Worker 1 離線, 觸發 Rebalance 將 `P0` 的任務指派給存活的 **Worker 2**.
   - 此時 Worker 2 的本地 RocksDB 是空的, 但 **它完全不需要回頭把 `user-clicks-topic` 開站以來數十億筆原始點擊全重算一遍!**
   - Worker 2 只需從頭拉取並 **重播 (Replay)** 該分區對應的壓縮型 Changelog Topic (`("u2", 1), ("u1", 3)`), 迅速在本地重建出與故障前分毫不差的 RocksDB State Store `{u1: 3, u2: 1}`.
4. **從恢復線無縫續跑**:
   - 狀態還原完成後, Worker 2 讀取最後提交的輸入 Offset $= 4$, 處理下一筆新點擊 Offset 4 `("u1", click)`, 正確累加為 `{u1: 4, u2: 1}` 並送往 Sink Processor.

```mermaid
sequenceDiagram
    participant IN as user-clicks-topic (P0)
    participant W1 as Worker 1 (Local RocksDB)
    participant CL as Changelog Topic (Log-Compacted)
    participant W2 as Worker 2 (Backup Instance)
    IN->>W1: Offset 0..3: u1, u2, u1, u1
    Note over W1: Update local RocksDB to u1=3, u2=1
    W1->>CL: Write state changelog (compacted: u2=1, u1=3)
    Note over W1: Commit input Offset = 4
    Note over W1: Worker 1 crashes! Local RocksDB lost!
    Note over W2: Rebalance assigns P0 task to Worker 2
    CL->>W2: Replay Changelog (u2=1, u1=3)
    Note over W2: Rebuild local RocksDB to u1=3, u2=1
    IN->>W2: Resume from Offset = 4 (u1) -> u1=4, u2=1
```

圖 8.8 - Kafka Streams 故障復原完整時序: 當 Worker 1 崩潰遺失本地 RocksDB 時, 接手的 Worker 2 透過重播壓縮型 Changelog Topic 重建本地狀態, 再從最後提交的輸入 Offset 接續處理 (成大講義 P227, P235).

實務強化機制:
- **Standby Replicas (熱備援副本)**: 若狀態表高達數十 GB, 從頭重播 Changelog 可能需要數分鐘. 設定 Standby Replicas 可讓備援節點平時就持續尾隨消費 Changelog Topic 維持一份熱同步的本地 RocksDB, 主節點一旦崩潰即可近乎秒級接管.
- **Exactly-Once Semantics (EOS)**: 若業務嚴格要求不重算也不漏算, Kafka Streams 可啟用 Kafka 分散式交易, 將 "寫出 Sink 結果, 寫入 Changelog 與提交輸入 Offset" 綁定成單一原子交易, 徹底杜絕崩潰剛好落在寫完 Changelog 與提交 Offset 之間造成的重複計數.

### 6.4 Kafka Connect 與貫穿全課程的理論對照總表 (P236-P237)

除了流內計算, 企業經常需要把現有的關聯式資料庫 (如 MySQL 變更資料擷取) 與外部資料湖串接進 Kafka:

> **Kafka Connect (Source Connectors / Sink Connectors)**: 標準化且可水平擴展的資料整合框架. **Source Connectors** 負責將外部系統的資料變動持續匯入 Kafka Topics; **Sink Connectors** 負責將 Kafka Topics 的資料流持續匯出到外部儲存 (如 HDFS, HBase 或 Elasticsearch), 避免團隊反覆撰寫客製化搬運腳本.

講義 P237 總結了一條貫穿整門課程的深刻洞察 — 看似嶄新的現代工程系統, 核心全都是前面章節建立的持久分散式理論:

| 系統元件 | Kafka 工程實作機制 | 背後對應的分散式系統理論 |
| --- | --- | --- |
| Kafka Partition | Append-only Commit Log + 連續 Offset | Total Order Broadcast ([Ch05](05-consistency-replication-transactions.md)) |
| ISR Replication | ISR Quorum 確認與 ZooKeeper/KRaft 選主 | Paxos / ZAB 共識 ([Ch02](02-fault-tolerance-paxos-raft.md), [Ch03](03-zookeeper.md)) |
| Stream Recovery | Local State Store + Changelog Checkpoints | Chandy-Lamport Snapshots 與 Recovery Line ([Ch01](01-logical-clocks-checkpointing.md)) |
| Broker Storage | Sequential Log Segments + OS Page Cache | External Memory Model 與 LSM-Tree/WAL ([Ch06](06-leveldb-hbase.md)) |

---

## 7. 銜接下一章: 當節點彼此互不信任時 (P238)

回顧前八章的所有系統 — Paxos/Raft, ZooKeeper, HBase, HDFS, Spark 與 Kafka — 它們有一個共同的隱含前提: 所有伺服器都隸屬於同一組織或受信任機房, 節點只會當機或延遲 (Crash-Recovery 模型), **不會蓄意偽造交易或惡意竄改歷史日誌**.

當我們跨出單一組織邊界, 讓互不信任的陌生節點在開放網路中共同維護一份抗篡改全域帳本時, 整套安全假設將徹底改寫. [Chapter 09](09-blockchain-foundations.md) 將進入 **區塊鏈基礎**, 解析開放網路如何結合非對稱密碼學, Proof-of-Work 共識, Merkle Tree 與確定性智慧合約解決無信任協作難題.

---

## 8. 英文選擇題與逐項解析

### Q1 - Kafka `sendfile()` Zero-Copy

How does Linux `sendfile()` Zero-Copy accelerate Kafka's delivery of log segments from a broker to consumers?

- A. It deserializes and re-compresses every message inside the JVM heap before transmission.
- B. It enables the OS kernel to stream bytes directly from the Kernel Page Cache to the Network NIC (passing lightweight descriptors to the socket buffer for Direct DMA), eliminating the two CPU copies into and out of User Space (JVM).
- C. It bypasses the Network NIC and writes bytes directly onto the consumer's local disk.
- D. It disables disk persistence so all Kafka topics reside exclusively in CPU L1 cache.

**答案: B.** A: Zero-Copy 正是為了避免把資料搬進 JVM Heap 與觸發 GC. B: 徹底消除 `Page Cache -> User Space -> Socket Buffer` 兩次 CPU 拷貝並將上下文切換從 4 次減半為 2 次. C: 封包仍須經由網卡傳輸. D: Kafka 仍將所有分區日誌持久化於磁碟.

### Q2 - Kafka Streams Changelog state recovery

In a stateful Kafka Streams application maintaining running click counts in a local RocksDB State Store, what is the role of the associated Changelog Topic?

- A. To store JVM thread dumps for offline profiling only.
- B. To durably back up State Store mutations in Kafka (typically log-compacted) so that after a worker crash or rebalance, the new instance can replay the changelog to rebuild its local State Store before resuming from the committed input offset.
- C. To enforce a single global total order across all unrelated topics in the cluster.
- D. To allow two consumers in the same Consumer Group to read the same partition simultaneously.

**答案: B.** A: Changelog 用於即時容錯狀態還原而非效能傾印. B: 正確描述 Local State Store 搭配壓縮型 Changelog Topic 的重播還原流程. C: Kafka 始終僅在單一 Partition 內保證全序. D: 同一 Consumer Group 內仍嚴格禁止雙消費者共讀同一 Partition.

### Q3 - Consumer Group partition exclusivity

A Kafka topic has 4 partitions (`P0` - `P3`). Consumer Group A has 2 consumers (`C1, C2`), and Consumer Group B has 5 consumers (`C3` - `C7`). Which assignment outcome is valid?

- A. In Group A, both consumers read all 4 partitions concurrently; in Group B, `C3` and `C7` share `P0`.
- B. In Group A, each consumer reads 2 partitions; in Group B, 4 consumers read 1 partition each while the 5th consumer (`C7`) remains idle, because a single partition can never be read by two consumers in the same group simultaneously.
- C. Group A and Group B must take turns and cannot consume the same topic simultaneously.
- D. Adding `C7` to Group B automatically splits `P3` into two partitions.

**答案: B.** A: 違反同一群組內單分區獨佔鐵律. B: 群組平行度上限等於 Partition 數量, 超出的消費者保持閒置待命. C: 不同 Consumer Group 各自獨立消費完整資料. D: 新增消費者不會自動改變 Topic 的分區數.

### Q4 - Producer `acks` durability trade-off

A producer sends offset 42 with `acks = 1` to a partition with replication factor 3. The Partition Leader writes offset 42 locally and returns success, then permanently crashes before followers fetch offset 42. What happens?

- A. Offset 42 is guaranteed to survive because `acks = 1` waits for all ISR replicas.
- B. Offset 42 can be lost after a follower (whose log ends at offset 41) is elected as the new leader; preventing this requires `acks = all` (combined with `min.insync.replicas` in production).
- C. Kafka automatically switches the producer to `acks = 0` to recover offset 42.
- D. ZooKeeper reconstructs the missing payload from its own memory.

**答案: B.** A: `acks = 1` 只等待 Leader 本地寫入, 不等待 Follower 複製. B: 精確點出 `acks = 1` 的資料遺失反例以及 `acks = all` 搭配 `min.insync.replicas` 的防護邊界. C: `acks = 0` 保障更弱. D: ZooKeeper 只保存控制面中繼資料, 不存訊息本文.

### Q5 - KStream vs KTable

In the Kafka Streams user-click pipeline (`user-clicks-topic` -> `stream()` -> `groupByKey().count()`), how do `KStream` and `KTable` differ?

- A. `KStream` models an unbounded stream of individual insert events (raw clicks), whereas `KTable` models a changelog stream representing the latest aggregated value per key (current click count per user).
- B. `KTable` cannot use a local state store.
- C. `KStream` only reads static batch files from HDFS.
- D. `KTable` discards keys and only retains offsets.

**答案: A.** A: 正確對照講義 P233-P234 的事件流與變更日誌表雙抽象. B: `KTable` 正是靠 Local State Store (RocksDB) 與 Changelog 維護聚合狀態. C: `KStream` 消費的是 Kafka 無界串流. D: `KTable` 依 Key 維護每個鍵的最新狀態.

---

## 9. 來源與投影片對照

| 講義頁碼 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P214-P216 | Batch vs Stream 與 Request/Response vs Pub/Sub | 圖 8.1, 緊耦合阻塞 vs Broker 匿名解耦與削峰緩衝 |
| P217-P219 | Kafka Brokers, Partitions 與 TOB 單分區全序 | 圖 8.2, Alice/Bob Key 雜湊保序與多區平行取捨 |
| P220-P224 | ZooKeeper/KRaft, ISR, `acks` 語義與 Consumer Groups | 圖 8.3-8.4, `acks=1` Offset 42 遺失反例, 4 分區對 Group A/B (含閒置 `C7`) |
| P225-P227 | 有狀態串流與 Chandy-Lamport 快照/恢復線 | $GS = \{\bigcup_i LS_i, \bigcup_{i,j} SC_{ij}\}$, C1/C2 孤兒訊息防護與 R-Graph |
| P228-P230 | 順序 I/O, OS Page Cache 與 `sendfile()` Zero-Copy | 圖 8.5, $64\text{ MB}$ 傳輸 4 拷貝 vs 0 CPU 拷貝與 TLS 適用邊界 |
| P231-P238 | Processor Topology, KStream/KTable, Changelog, Connect 與總結 | 圖 8.6-8.8, `u1/u2` 崩潰重播還原時序, P237 理論對照表 |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P211-P238.
- 經典論文與官方文件背景: Kreps et al. (2011) *Kafka: a Distributed Messaging System for Log Processing*; Apache Kafka 官方架構文件 (Zero-Copy `transferTo`, ISR/`min.insync.replicas`, KRaft 與 Kafka Streams State Stores/Changelog Topics).

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的 Consumer Group 分區獨佔指派, `sendfile()` 拷貝次數對照與 Changelog 狀態重播還原模擬.
