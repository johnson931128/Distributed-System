# Chapter 03 — 分散式協調服務 (Distributed Coordination Services: ZooKeeper)

本章對應成大 Distributed Systems 講義 P63–P89, 嚴格依投影片順序從 Hadoop 大數據生態系切入, 依序剖析 ZooKeeper 的設計目標與架構, Wait-free 與 Watch 機制, Quorum 與 ZAB 協定, Znode 資料模型與 API, 實務應用 (組態管理, 成員管理, 分散式鎖與驚群效應), 最後釐清本地讀取與 `sync()` 的一致性邊界.

---

## 1. 從大數據生態系看 ZooKeeper 的定位 (P66–P70)

在 [Chapter 02](02-fault-tolerance-paxos-raft.md) 中, 我們學過多個副本如何透過 Paxos 與 Raft 對命令順序達成共識. 接著把鏡頭拉回真實的大型叢集: 2000 年代初期, 像 Nutch 這類搜尋引擎面對海量網頁索引儲存與運算瓶頸, Google 隨後發表了 **GFS** (2003) 與 **MapReduce** (2004) 兩篇開創性論文; Doug Cutting 與 Mike Cafarella 於 2006 年據此打造出 **Hadoop**, 並在 Yahoo! 投入下演進成一整套龐大的分散式大數據生態系 (P66).

> **GFS (Google File System)**: Google 提出的分散式檔案系統, 擅長將大型檔案切割成區塊並跨多台商用機器複寫保存.

> **MapReduce**: Google 提出的分散式批次運算模型, 將平行運算拆解為 `Map` (映射) 與 `Reduce` (歸約) 兩階段 ([Ch07](07-hdfs-mapreduce-yarn-spark.md)).

![Hadoop 大數據生態系與 ZooKeeper 平台核心定位圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch03-hadoop-ecosystem.png)

> 圖 3.1a — 講義 P67 的 Hadoop 生態系分層架構. 下層為 Platform Core, 上層為各式運算引擎, 資料庫與查詢介面, 而 ZooKeeper 橫跨核心成為整個叢集的協調黏著層 (成大講義 P67, P70).

整個生態系依職責可分為四組元件, 各司其職 (P68–P70):

1. **底層儲存與資源排程 (P68)**
   - **HDFS**: 整個生態系的基礎儲存層, 將大檔切分為區塊 (Blocks) 並預設跨商用伺服器複寫 3 份, 提供高可用與容錯 ([Ch07](07-hdfs-mapreduce-yarn-spark.md)).
   - **YARN**: 叢集的作業系統, 統一管理並分配 CPU 與記憶體給不同應用程式, 將"資源管理"與"資料運算"徹底解耦 ([Ch07](07-hdfs-mapreduce-yarn-spark.md)).

   > **HDFS (Hadoop Distributed File System)**: 仿照 GFS 設計的分散式檔案系統, 適合大檔順序讀寫.

   > **YARN (Yet Another Resource Negotiator)**: Hadoop 叢集的資源排程與管理層.

2. **資料處理引擎與分散式資料庫 (P69)**
   - **MapReduce (MR)**: 最初的批次處理引擎, 重度仰賴磁碟 I/O 保存中間結果, 穩定可靠但延遲偏高.
   - **Spark**: 新世代通用運算引擎, 善用記憶體運算 (In-memory Computing), 在機器學習與迭代運算上速度可比 MapReduce 快上 100 倍 ([Ch07](07-hdfs-mapreduce-yarn-spark.md)).
   - **HBase**: 建構在 HDFS 之上的 NoSQL 寬欄資料庫, 提供數十億列稀疏資料的即時隨機讀寫 ([Ch06](06-leveldb-hbase.md)).

   > **NoSQL (Not Only SQL) 寬欄資料庫 (Wide-Column Store)**: 不強制固定關聯式表格欄位, 適合橫向擴展與海量稀疏鍵值資料的資料庫類型.

3. **SQL 查詢介面 (P70)**
   - **Hive SQL**: 資料倉儲工具, 自動將分析師寫的 SQL 查詢轉譯為 MapReduce 或 Spark 批次工作執行.
   - **Phoenix SQL**: 運行在 HBase 之上的關聯式 SQL 引擎, 提供低延遲的 **OLTP** 交易型查詢.

   > **OLTP (Online Transaction Processing, 線上交易處理)**: 強調毫秒級即時單筆讀寫的互動式操作 (相對於批次離線分析 OLAP).

4. **分散式協調核心: ZooKeeper (P70)**
   - 當叢集裡同時跑著數百台工作節點 (Worker), 排程者與資料庫時, 它們面臨一個共同問題: **重啟後的 Worker 去哪找最新設定? 誰是目前合法的主排程者? 哪些機器還活著?** 若把這些中繼資料 (Metadata) 各自留在記憶體裡, 就會發生舊設定錯亂或兩台排程者同時發號施令的災難.
   - **ZooKeeper** 正是整個生態系的關鍵"黏著劑 (Glue)": 它不搬運大型資料檔, 而是專門提供高可用, 有順序保證的 **小型中繼資料管理** — 包含組態設定 (Configuration), 同步鎖 (Synchronization) 與命名註冊表 (Naming Registry).

```mermaid
flowchart LR
    W[Workers 與服務程序] -->|大型資料讀寫| D[HDFS 或應用資料庫]
    W -->|設定, 註冊與鎖協調| Z[ZooKeeper Ensemble]
    A[管理者與排程者] -->|協調操作| Z
    A -->|指派任務與資料請求| W
```

> 圖 3.1b — 雙路徑分工: Worker 向 HDFS/資料庫讀寫大型資料, 向 ZooKeeper 取得少量設定與身分註冊 (成大講義 P67, P70 與 MIT 6.5840 Lecture 9).

---

## 2. ZooKeeper 的設計目標與 Ensemble 架構 (P71–P72)

作為整個叢集的核心協調層, ZooKeeper 必須同時達成三項嚴苛的工程目標 (P71):

1. **高可用性 (High Availability)**: 即使部分伺服器當機, 協調服務也不能中斷, 絕不可成為整個叢集的單點故障 (Single Point of Failure).
2. **高效能與低延遲 (High Performance & Low Latency)**: 叢集中可能有數千台節點高頻檢查鎖狀態與讀取設定, 回應必須近乎即時.
3. **讀多寫少的水平擴展 (Read-Dominant Scalability)**: 實務上讀取狀態的頻率往往遠高於更新狀態, 讀寫比常達 **`10:1` 以上**, 因此系統必須能高效率擴展讀取吞吐量.

為了落實這三個目標, ZooKeeper 採用了 **伺服器群體 (Ensemble)** 多副本架構, 每一項設計都精準對應上述目標 (P72):

> **Ensemble (伺服器群體)**: 共同維護同一棵階層式資料樹的一組 ZooKeeper 伺服器集合, 由一台領導者 (**Leader**) 與多台追隨者 (**Followers**) 組成.

![ZooKeeper Ensemble 多副本與用戶端連線架構圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch03-zookeeper-ensemble.png)

> 圖 3.2 — 講義 P72 的 ZooKeeper Ensemble 架構. 每個 Client 透過一條 TCP 連線連往單一副本伺服器; 讀取直接由該副本記憶體回應, 寫入則交由 Leader 統一排序 (成大講義 P72).

具體運作拆解為三條設計支柱與兩條讀寫路徑:

- **對應高可用 -> 複寫架構 (Replicated Architecture)**: 部署於多台伺服器上, 只要過半數 (**Majority Quorum**) 存活, 服務即可不中斷運作.
- **對應低延遲 -> 全量記憶體資料樹 (In-Memory Data)**: 每台副本伺服器都在 **RAM** 中保存完整的資料樹, 讀取時徹底避開緩慢的磁碟 I/O, 達成微秒級延遲.
- **對應讀取擴展 -> 用戶端單機連線 (Client Connection)**: 每個用戶端 (Client) 透過一條持久 TCP 連線連到群體中的 **某一台特定副本** (斷線時由用戶端函式庫自動重連其他節點).

將實際的"讀"與"寫"操作展開成步驟, 差異一目了然:

- **讀取路徑 (Read Path — 走本地記憶體)**:
  1. Client 向目前連線的伺服器 (例如 Follower `F1`) 發出讀取請求 (如讀取 `/app/config`).
  2. `F1` 直接從自身記憶體的資料樹回傳目前已套用的版本.
  3. **優點與代價**: 省去多數節點往返與磁碟 I/O, 讀取負載隨伺服器數量線性擴展; 但若 `F1` 稍微落後 Leader, Client 可能暫時讀到略舊的版本 (這也是為什麼不同 Client 連到 `F1` 與 `F2` 可能短暫看到不同版本).
- **寫入路徑 (Write Path — 必經 Leader 統一排序)**:
  1. 若 Client 連到 Follower `F1` 並送出寫入請求, `F1` 不會自行寫入, 而是先轉送給唯一 Leader.
  2. Leader 驗證請求並配發全域單調序號, 透過 ZAB 協定要求多數投票伺服器將更新持久化寫入日誌.
  3. 獲得多數確認並提交後, `F1` 套用至本地記憶體再回覆 Client 成功.

---

## 3. 核心特性: Wait-free, Watch 通知與嚴格順序保證 (P73–P74)

### 3.1 無等待設計原則 (Wait-free Design Principle, P73)

> **Wait-free (無等待協調介面)**: 指 ZooKeeper 在核心層刻意不內建阻塞式同步原語 (例如傳統分散式鎖), 讓單一 Client 卡住時絕不拖慢其他 Client 的基本讀寫請求.

講義 P73 清楚指出 Wait-free 設計的利弊取捨:

> **Wait-free Design Principle**: ZooKeeper deliberately avoids blocking primitives (like traditional distributed locks) in its core implementation.
> - **Pros**: Eliminates deadlocks; a stalled client process cannot slow down the fast execution of other clients.
> - **Cons**: Applications must implement their own logic to efficiently wait for conditions.

這代表如果某個 Client 發生垃圾回收 (GC) 長暫停或網路卡住, 其他 Client 依然可以無阻塞地發出建立, 修改或讀取操作, 系統核心絕不會因某個 Client 持鎖失聯而死鎖. 當然, 請求仍受限於網路連通性與群體多數存活; 而如果應用層自己在 ZooKeeper 之上組裝分散式鎖 (第 7 節), 應用層邏輯本身還是會彼此等待.

### 3.2 事件通知機制 (Watches, P74)

既然核心介面採 Wait-free (沒有阻塞式等待), 應用程式若想等某個設定更新或鎖釋放, 難道要不停用迴圈輪詢 (Polling) 嗎? 為了補齊 Wait-free 的這項缺口, ZooKeeper 提供 **監看通知 (Watch)** (P74):

> **Watch (監看通知)**: 用戶端在呼叫讀取 API 時順帶登記的一次性 (One-time / One-shot) 狀態變更通知, 用於取代低效輪詢或阻塞讀取.

Watch 有三條必須牢記的核心行為規則:

1. **一次性觸發 (One-time Trigger)**: 標準 Watch 一旦觸發一次便立即消耗失效 (註: ZooKeeper 3.9.4 官方版本另提供持續/遞迴 Watch, 但本章經典設定與鎖範例皆採標準一次性 Watch).
2. **先通知, 後見新狀態 (Ordering Guarantee)**: 針對同一個 Client, ZooKeeper 保證該 Client 在透過讀取觀察到對應的新狀態 **之前**, 一定會先收到相關的 Watch 變更通知.
3. **只當失效訊號, 不當完整變更日誌**: 收到 Watch 後不應假設中間只改了一次, 正確做法永遠是"收到通知 -> 重新讀取最新狀態 -> 順便重新掛上新的 Watch".

**具體範例 — 連續兩次更新時 Watch 怎麼運作?**

1. Worker 呼叫 `getData("/app/config", watch=true)`, 取得 `v4` 並掛上一次性 Watch.
2. 管理者將設定更新為 `v5`, ZooKeeper 立即觸發該 Watch 通知 Worker, 同時該 Watch 被消耗移除.
3. 在 Worker 來得及重讀之前, 管理者又把設定更新為 `v6`. 因為剛才的 Watch 已經消耗, ZooKeeper 不會再發第二次通知.
4. Worker 收到通知後重新呼叫 `getData("/app/config", watch=true)`, 直接取得最新狀態 `v6` 並重新掛上 Watch.
5. **結論**: Worker 未必會看到中間版本 `v5`, 也不應透過 Watch 回呼次數推測設定總共改過幾次; 若業務需要不漏任何中間版本, 應改用可重播的事件日誌.

此外在實務工程上還須注意兩點:
- **斷線重連後必須重讀**: 斷線期間收不到 Watch; 即使重連後用戶端函式庫重新註冊既有的 Watch, "原本不存在的節點在斷線期間被建立又刪除"仍可能完全錯過, 因此收到連線恢復事件後應主動重讀狀態.
- **不可阻塞回呼執行緒**: Watch callback 不宜執行耗時 I/O, 應將任務丟給背景工作佇列處理, 再以重讀的最新狀態做決策.

### 3.3 嚴格事件順序保證 (Strict Event Ordering, P74)

講義 P74 明確界定了 ZooKeeper 對寫入與讀取分別提供的順序保證:

> **Strict Event Ordering**:
> - **Writes**: Guaranteed to be Linearizable (the strongest consistency model, behaving as a single global timeline).
> - **Reads**: Guaranteed to follow FIFO client ordering (a client will never read an older state than what it has previously observed).

> **Linearizability (線性一致性)**: 可實作的最強單物件強一致性模型, 所有操作看似依真實時間順序在單一全域時間軸上原子生效 ([Ch05: Strict Consistency 與 Linearizability](05-consistency-replication-transactions.md#21-strict-consistency-與-linearizability)).

> **FIFO Client Order (用戶端先進先出順序)**: 單一用戶端發出的所有請求按其發送順序生效, 且該用戶端讀到的系統狀態只會單調往前推進, 絕不會讀到比自己先前已看過還舊的歷史狀態.

總結來看: 所有 **寫入** 都經由唯一 Leader 排出一條唯一全域時間軸 (線性一致); 而 **讀取** 因為交由本地連線 Follower 服務, 可能略微落後 Leader 幾毫秒, 但每個 Client 自己看到的永遠是同一條全域寫入序列的單調前綴 (這使 ZooKeeper 整體呈現 [Ch05: Sequential Consistency](05-consistency-replication-transactions.md#22-sequential-consistency-循序一致性) 的特性, 將於第 8 節進一步剖析).

---

## 4. 多數 Quorum 與 ZAB 協定 (P75–P79)

### 4.1 多數法定人數 (Majority Quorum, P75)

沿用 [Chapter 02 的多數規則](02-fault-tolerance-paxos-raft.md#4-majority-quorum-相交為何必要而不充分), 在複寫系統中決定一次選舉或寫入是否合法生效的最小伺服器門檻稱為 **法定人數 (Quorum)**.

> **Majority Quorum (多數法定人數)**: 在 $N$ 台具備投票權的伺服器中, 嚴格超過半數的最小整數, 計算公式為:

$$q = \left\lfloor \frac{N}{2} \right\rfloor + 1$$

> **Observer (非投票觀察者)**: 同步已提交更新以分擔讀取流量的特殊節點, 但不參與選舉與寫入投票, 因此 不計入 $N$.

**為什麼一定要求嚴格過半數 (Majority)?** 講義 P75 點出兩個核心理由:

1. **防止腦裂 (Preventing Split-Brain)**:

   > **Split-Brain (腦裂)**: 網路分區 (Network Partition) 將叢集切成兩半時, 兩側各自誤以為對方全死而同時選出兩位 Leader, 導致資料彼此衝突分歧的致命故障.

   因為一個集合中最多只可能有 **一個** 過半子集, 即使網路分裂成兩半, 最多也只有人數過半的那一側能選出 Leader 並提交寫入, 徹底杜絕雙主並存 (Safety).
2. **明確界定容錯上限 (Fault Tolerance)**:
   - 以 5 台投票伺服器為例: $q = \left\lfloor \frac{5}{2} \right\rfloor + 1 = 3$, 只要至少 3 台存活就能運作, 代表可同時容忍 $5 - 3 = 2$ 台伺服器當機.
   - 以 4 台投票伺服器為例 (講義 P78 的圖為 1 位 Leader + 3 位 Followers): $q = \left\lfloor \frac{4}{2} \right\rfloor + 1 = 3$, 僅能容忍 $4 - 3 = 1$ 台當機 — 容錯能力跟 3 台 ($q = 2$, 容忍 1 台) 完全相同, 還多了一台寫入溝通成本, 這就是為何實務上 ZooKeeper Ensemble 幾乎一律部署 **奇數台** ($3, 5, 7$) 投票節點.
   - **計票注意**: Leader 本身也是投票伺服器! 在 4 台投票者 ($q = 3$) 中, Leader 將提案可靠寫入自己的本地日誌算 1 票, 再收到 2 位 Followers 的 ACK, 合計就是 3 票達標.

### 4.2 ZAB 協定: 故障恢復與 Leader 選舉 (P76)

> **ZAB (ZooKeeper Atomic Broadcast, ZooKeeper 原子廣播協定)**: ZooKeeper 專用的容錯共識與主備複寫協定, 拆分為 **Crash Recovery (崩潰恢復 / 選主同步)** 與 **Atomic Broadcast (原子廣播 / 正常寫入)** 兩階段.

連結 [Chapter 02 的 Paxos](02-fault-tolerance-paxos-raft.md): 標準 Basic Paxos 允許任意節點同時擔任 Proposer 提案; ZAB 則類似 Multi-Paxos 的穩定領導者設計, **強制所有提案只能由唯一的 Leader 發起** (P76).

**ZAB 的兩個核心邏輯編號**:

> **Epoch (領導世代)**: 每當選出新 Leader 時單調遞增的世代編號 (類似 Raft 的 Term), 用來辨識並安全拒絕來自舊"過期 Leader"的延遲殘留訊息.

> **`zxid` (ZooKeeper Transaction ID)**: 64-bit 全域交易識別碼, 高 32 bits 存 `Epoch`, 低 32 bits 存該世代內從 1 遞增的交易計數 (本章簡記為 `(epoch, counter)`, 例如 `(7, 41)` 代表第 7 世代的第 41 筆寫入).

**Crash Recovery 完整運作步驟 (當服務啟動, Leader 當機, 或 Leader 與多數失聯時觸發)**:

假設叢集目前處於 `epoch = 7`, 已提交至 `(7, 40)` (`L` 與 `F1` 已套用到 40, `F2` 停在 39). 此時 `L` 剛把 `(7, 41)` 寫進自己本機日誌, 還沒傳給任何 Follower 就突然當機:

1. **偵測失聯進入恢復 (Recovery)**: `F1` 與 `F2` 逾時未收到 `L` 的心跳, 懷疑 `L` 故障 (註: 非同步網路下逾時只是懷疑, 不是形式證明), 停止接受寫入並進入選主流程.
2. **選出持有最新已提交歷史的準 Leader**: 選舉規則確保當選者必須擁有所有已提交的歷史紀錄 (`zxid` 最大者優先). 本例中 `F1` 擁有 `(7, 40)` 而勝出, 遞增進入新世代 `epoch = 8`.
3. **歷史同步與啟用確認 (Synchronization & Activation)**: 新 Leader `F1` 在開放任何新寫入 **之前**, 必須先將自己所保存的已提交歷史 `(7, 40)` 同步補齊給落後的 `F2`, 並收集多數 Follower 對 `NEW_LEADER` 的確認, 完成新世代啟用. 此例中只有舊 `L` 單機保存, 從未達多數的 `(7, 41)` 自然被捨棄.
4. **恢復正常服務與舊主追趕**: 同步完成後 `F1` 正式切入 Atomic Broadcast 階段開始服務新寫入. 日後舊 `L` 重啟歸隊時, 看到更高的 `epoch = 8`, 會主動截斷未被提交的 `(7, 41)`, 同步最新歷史後轉為 Follower.

*(反例邊界: 如果當機前 `(7, 41)` 其實已經寫入多數節點, 選舉與同步規則就保證新 Leader 一定會保住 `(7, 41)` 不遺失. 但從用戶端視角來看, 兩種情況都可能只看到逾時 — 因此對 `create` 等非冪等操作必須用第 7.3 節的唯一請求前綴先查證再決定是否重試.)*

### 4.3 ZAB 協定: 原子廣播正常路徑 (P77–P78)

一旦新 Leader 選出並與多數 Follower 完成歷史同步, 系統便進入正常運作的 **Atomic Broadcast (原子廣播)** 階段 (P77–P78):

- **與 Paxos 角色的對應**:
  - **Proposer (提議者)**: 嚴格限定為 **唯一的 Leader**.
  - **Acceptors (接受者)**: 叢集內所有投票伺服器 (**包含 Leader 自身與所有 Followers**).
- **類兩階段提交流程**: Leader 收到所有寫入請求後轉成提案廣播; 只要收到多數 Acceptors 的確認 (ACK), Leader 即正式提交並廣播 Commit.

![ZAB 原子廣播階段 Leader 與 Followers 提案提交示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch03-zab-atomic-broadcast.png)

> 圖 3.3a — 講義 P78 的 ZAB Atomic Broadcast 階段. Leader 廣播 `Propose(V)` 給三位 Follower; 加上 Leader 自己寫入日誌並收齊兩位 Follower 的 `ACK` (共 3/4 達多數) 後, 隨即廣播 `Commit(V)` (成大講義 P77–P78).

**三節點具體算例 — 逐步追蹤一次 `setData` 寫入**:

假設有三台投票伺服器 `L`, `F1`, `F2` ($N = 3$, 多數門檻 $q = 2$), 處於已啟用的 `epoch = 7`, 皆已套用至 `(7, 40)`. 此時 Client 連著 `F1` 請求更新 `/app/config`:

1. Client 送出 `setData("/app/config", newData, expectedVersion)` 給連線的 `F1`.
2. `F1` 辨識這是寫入操作, 將請求轉送給唯一 Leader `L`.
3. `L` 驗證版本條件通過後, 配發下一個遞增編號 `zxid = (7, 41)`, 將 `Proposal(7, 41)` 持久化寫入自己的本地日誌 (拿到第 1 票).
4. `L` 透過與每個 Follower 之間的專屬 FIFO TCP 通道廣播 `Proposal(7, 41)`.
5. `F1` 收到後將 `Proposal(7, 41)` 可靠寫入磁碟日誌, 回覆 `ACK(7, 41)` 給 `L`.
6. `L` 收到 `F1` 的 ACK, 加上自己共達 $q = 2$ 票 (過半數!), 正式將 `(7, 41)` 標記為 **Committed**, 並廣播 `Commit(7, 41)` 給所有 Followers.
7. `F1` 收到 `Commit(7, 41)` 後按順序套用到記憶體資料樹, 並向 Client 回覆 `Success` 與新資料 `version`.
8. 若 `F2` 此刻網路較慢仍停在 `(7, 40)`, 它會在稍後非同步補收並套用 `(7, 41)` — 這也再次說明為何寫入成功當下, 連到 `F2` 的其他 Client 仍可能短暫讀到舊版.

```mermaid
sequenceDiagram
    participant C as Client
    participant F1 as Follower F1
    participant L as Leader L
    participant F2 as Follower F2
    C->>F1: 1. setData(config, newData, expectedVersion)
    F1->>L: 2. 轉送寫入請求
    Note over L: 3. 驗證並配發 zxid (7,41), 持久化寫入日誌 (1/2 票)
    L->>F1: 4. Proposal (7,41)
    Note over F1: 5. 持久化寫入日誌
    F1-->>L: 5. ACK (7,41)
    Note over L: 6. L + F1 達 q=2 多數, 正式提交!
    L->>F1: 6. Commit (7,41)
    Note over F1: 7. 套用至記憶體資料樹
    F1-->>C: 7. Success + 新 version
    L->>F2: 8. Proposal 與 Commit 稍後非同步追上
```

> 圖 3.3b — 三節點 ZAB 寫入正常路徑完整時序 (成大講義 P77–P78).

### 4.4 ZAB, Multi-Paxos 與 2PC 的本質差異 (P79)

很多初學者會混淆 ZAB, Multi-Paxos 與 2PC. 講義 P79 精準歸納了 ZAB 與 Multi-Paxos 的兩項根本差別:

> **Structural Difference**:
> - Multi-Paxos historically allows multiple nodes to act as proposers simultaneously, often relying on a leader strictly as a performance optimization.
> - ZAB enforces a strict Primary-Backup model by design. All state-changing proposals MUST originate from the single elected leader.
>
> **Ordering Guarantee (The FIFO Channel)**:
> - ZAB utilizes a dedicated FIFO queue (TCP connection) between the leader and each follower.
> - This guarantees strict chronological ordering of state changes. If the Leader broadcasts Proposal A then Proposal B, Followers are guaranteed to apply A before B, ensuring a linearizable history.

> **Primary-Backup Model (主備複寫模型)**: 由單一主節點 (Primary) 負責產生所有狀態增量更新, 備援節點 (Backups) 嚴格依照主節點發出的順序重播套用.

> **2PC (Two-Phase Commit, 兩階段提交)**: 用來協調"跨不同資料分片的多個交易參與者"一起全部提交或全部中止的原子提交協定 ([Ch05: 2PC](05-consistency-replication-transactions.md#6-跨節點分散式交易-two-phase-commit-2pc-與並行控制的整合)).

把這三者的差異放進真實情境中分點來看最清楚:

1. **為什麼 ZAB 特別強調"單一 Primary + 專屬 FIFO TCP 通道"?**
   - ZooKeeper 的寫入操作彼此往往存在嚴格的 **前後狀態相依**, 例如操作 `A` 是 `create("/app/v1")`, 操作 `B` 是 `setData("/app/v1", cfg)`.
   - 在標準 Multi-Paxos 中, 每個日誌 slot 邏輯上是獨立的共識實例, `slot k+1` 有可能在 `slot k` 尚未完成前先被多數接受, 換 Leader 時必須逐 slot 恢復並補洞.
   - ZAB 則是為狀態增量複寫量身打造: 透過唯一的 Primary 與每條專屬 FIFO TCP 通道, 只要 Primary 先送出 `A` 再送出 `B`, 所有 Follower 必然嚴格先記錄並套用 `A` 再處理 `B` (**Primary Order**), 換主時也在開放新寫入前先對齊完整共同前綴, 絕不出現 `B` 超車 `A` 的亂序狀態.
2. **為什麼 ZAB 長得像 2PC 卻不是 2PC?**
   - ZAB 的 `Proposal -> ACK -> Commit` 外觀像兩階段, 但它等待的是 **同一份資料的多數投票副本 (Quorum)**, 只要過半數節點存活就絕不阻塞.
   - 2PC 等待的是 **各自掌管不同資料資源的全體參與者 (All Participants)**, 只要任一參與者無回應或 Coordinator 當機, 就可能觸發阻塞 (Blocking) 或全體中止.

| 機制 | 要共同決定什麼 | 正常路徑與恢復重點 | 不可混淆的邊界 |
| --- | --- | --- | --- |
| **ZAB** | 唯一 Primary 產生的有序狀態更新前綴 | 嚴格主備模型 + 專屬 FIFO TCP 通道; 換主先同步歷史再廣播 | FIFO 通道保證寫入歷史有序, 不代表任意 Follower 本地讀取無條件線性一致 |
| **Stable-leader Multi-Paxos** | 每個獨立 log slot 的安全值 | Leader 屬於效能最佳化, 穩態只跑 Phase 2; 換主須逐 slot 恢復補洞 | 實作也可設單一 Stable Leader, 非"Paxos 天生無 Leader" |
| **2PC** | 跨資源交易參與者是否一起 Commit / Abort | 參與者 Prepare 後由 Coordinator 決定; 具 Blocking 風險 | 全體交易參與者與多數複寫 Quorum 是截然不同的角色 |

---

## 5. Znode 資料模型, API, 版本 CAS 與 Session 生命週期 (P80–P81)

### 5.1 階層式命名空間與 Znode (P80)

> **Znode (ZooKeeper Data Node)**: ZooKeeper 中的基本資料物件, 以類似檔案系統的階層路徑命名 (如 `/app1/p_1`), 主要存放小型中繼資料.

![ZooKeeper 階層式命名空間與 Znode 樹狀結構圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch03-znode-hierarchy.png)

> 圖 3.4 — 講義 P80 的 Znode 階層命名空間. 圓形代表持久節點 (如 `/app1`, `/app2`), 六角形葉節點常用於表示工作節點建立的暫存或循序節點 (成大講義 P80).

與一般 Unix/POSIX 檔案系統有一個重要差別: **同一個 Znode 可以既像檔案一樣儲存少量資料, 又像目錄一樣擁有子節點**. 例如 `/app1` 本身可保存整體設定摘要, 其下的 `/app1/p_1` 到 `/app1/p_3` 則分別記錄三台 Worker 的註冊資訊.

### 5.2 Znode 旗標 (Flags) 與核心 API (P81)

建立 Znode 時可指定三種關鍵屬性組合 (P81):

1. **持久節點 (Persistent, 預設)**: 一旦建立便永久存在, 即使建立它的 Client 離線也不會消失, 須由顯式 `delete` 移除 (適合存放 `/app/config`).
2. **暫存節點 (`EPHEMERAL`)**: 生命週期綁定建立者的 **Session** — 一旦該 Session 到期失效或主動關閉, 系統自動刪除該節點 (適合活體註冊與分散式鎖). **規則限制: 一般 Ephemeral 節點不可擁有子節點**.
3. **循序旗標 (`SEQUENCE`)**: 建立時由 ZooKeeper 在名稱尾端自動附加一個在同一父節點下單調遞增的序號 (如 `x-0000000001`). 結合 `EPHEMERAL | SEQUENCE` 即可構成"有限生命週期 + 嚴格排隊先後"的排隊機制.

**七大核心 API 與回傳行為 (P81)**:

| API | 讀/寫 | 核心功能與實務注意邊界 |
| --- | --- | --- |
| `create(path, data, flags)` | 寫入 | 建立 Znode 並回傳實際路徑 (含 `SEQUENCE` 尾碼). 若遇 `ConnectionLoss` 須靠請求唯一前綴查 children 確認是否已建出. |
| `delete(path, version)` | 寫入 | 刪除指定節點; 可附預期 `version` 避免誤刪他人剛更新的節點 (`-1` 略過檢查). |
| `setData(path, data, version)` | 寫入 | 透過預期 `version` 執行條件更新 (CAS); 若版本不符回傳 `BadVersion`. |
| `exists(path, watch)` | 讀取 | 檢查節點是否存在並回傳 `Stat`; **可對尚不存在的路徑掛上 Watch** (節點出現時觸發). |
| `getData(path, watch)` | 讀取 | 讀取現有節點資料與 `Stat`; 若節點不存在則回傳 `NoNode` 且 **不會** 掛上 Watch. |
| `getChildren(path, watch)` | 讀取 | 取得子節點清單並監看 **子節點的增刪** (子節點本身內容修改不會觸發此 Watch). |
| `sync(path)` | 同步 | 非同步要求所連 Follower 追平 Leader 進度 (邊界與限制詳見第 8 節). |

### 5.3 用版本號做條件更新 (CAS) 避免更新遺失

> **CAS (Compare-and-Set, 比較後更新)**: 寫入時附上先前讀到的預期版本號 (`expectedVersion`), 僅當目前伺服器版本與預期完全相符才允許覆寫, 否則拒絕, 用於防止並行寫入互相覆蓋 (Lost Update).

**具體算例 — A 與 B 同時修改 `/app/config`**:

假設 `/app/config` 目前內容為 `data = {limit: 10}`, 附帶 `Stat` 中的 `version = 4`. Client A 想把上限加 1, Client B 想加 2, 兩者同時讀到 `version = 4`:

1. A 算出新值 `{limit: 11}`, 送出 `setData("/app/config", {limit: 11}, expectedVersion=4)`.
2. ZooKeeper 核對目前版本確為 4, 寫入成功並將版本號推進為 `version = 5`.
3. B 仍拿著舊內容算出 `{limit: 12}`, 送出 `setData("/app/config", {limit: 12}, expectedVersion=4)`.
4. ZooKeeper 發現目前版本已是 5 (`5 != 4`), 拒絕寫入並回覆 **`BadVersion`**!
5. B 收到 `BadVersion` 後, 重新 `getData` 取得最新值 `{limit: 11}, version = 5`, 加上 2 算出 `{limit: 13}`, 再帶著 `expectedVersion = 5` 重新寫入並成功. (註: 若傳入 `version = -1` 則強制略過版本檢查.)

**釐清三個容易混淆的編號**:
- **`version`** (如 `5`): 單一 Znode 的資料修改次數, 用於該節點上的 CAS 條件更新.
- **`zxid`** (如 `(7, 41)`): 全 Ensemble 的全域交易順序編號, 標記整個群體的狀態演進位置.
- **`sequence suffix`** (如 `x-0000000012`): 同一父節點下建立 `SEQUENCE` 子節點的遞增尾碼, 用於排隊.

### 5.4 Session, TCP 斷線與 Ephemeral 清除時間軸 (P81, P87)

> **Session (工作階段)**: Client 與 ZooKeeper 群體之間的邏輯會話, **可跨越多次短暫 TCP 重連**; 只有當群體確認心跳逾時並正式宣告 Session `Expired` 時, 該 Session 建立的 `EPHEMERAL` 節點才會被清除.

```mermaid
stateDiagram-v2
    [*] --> Connected: 建立 Session
    Connected --> Disconnected: TCP 失聯
    Disconnected --> Connected: Session 未過期前重連成功
    Disconnected --> Expired: 叢集判定心跳逾時 (Session 到期)
    Connected --> Closed: Client 主動關閉
    Expired --> NewSession: 須重建新 Session 與身分
    NewSession --> Connected
    Closed --> [*]
```

> 圖 3.5 — Session 狀態機: 短暫 TCP `Disconnected` 不等於 `Expired`; Session 到期一律由服務端多數群體判定, 隔離中的 Client 可能直到重新連上才得知 (成大講義 P81, P87).

| 時點 | ZooKeeper 叢集視角 | Client 視角與正確作為 |
| --- | --- | --- |
| `t0` 正常 | Session `S` 有效, `/app/workers/w1` 存在 | 確認已註冊 |
| `t1` 斷線 | 尚未必過期 (仍在 Session timeout 內) | 僅知 `Disconnected`, 應暫停假設自己仍握有權限, 進入保守模式 |
| `t2` 短暫重連 | 若 `S` 未過期, 完整保留其 `EPHEMERAL` 節點 | 驗證狀態後恢復工作 |
| `t3` 長期隔離 | 群體判定 `S` 到期, 自動刪除其 `EPHEMERAL` 節點 | Client 仍被隔離, 可能完全不知道自己已失效! |
| `t4` 再次連線 | 舊 `S` 永久失效不可復活 | 必須建立新 Session 重新註冊, 絕不可沿用舊鎖權限 |

*(註: 若 ZooKeeper 群體本身也失去多數存活節點, 則 `EPHEMERAL` 的刪除與交接須等到群體恢復多數提交能力後才執行.)*

---

## 6. 實務應用一: 組態管理與成員管理 (P82)

### 7.1 Configuration Management

*(註: 為保留跨章節既有連結錨點, 本節沿用編號 7.1 / 7.2.)*

**目標**: 讓叢集裡數百台 Worker 啟動時拿到一致設定, 且管理者一改設定就能及時通知全體更新 (P82).

**標準執行步驟**:
1. 管理者預先建立持久節點 `/app/config` 存放初始設定.
2. 每台 Worker 啟動時呼叫 `getData("/app/config", watch=true)`, 取得設定內容與版本號, 並掛上一次性 Watch.
3. 管理者欲發布新設定時, 呼叫 `setData("/app/config", newConfig, expectedVersion)` 以 CAS 原子替換內容.
4. ZooKeeper 立即觸發 Watch 通知所有已訂閱的 Workers.
5. 每台 Worker 收到通知後, 重新呼叫 `getData("/app/config", watch=true)` 載入新設定, 驗證格式並重新掛上 Watch.

**多節點跨檔案設定的原子切換技巧**: 如果一份設定大到拆成多個 Znode, 逐個覆寫可能害 Worker 讀到"一半舊版, 一半新版"的半成品. 工程解法是先建立不可變的新版本目錄 `/configs/v8/...`, 全部寫完後, 再用單一一次 `setData` 把指標節點 `/app/currentConfig` 從 `v7` 指向 `v8`; Workers 監看指標節點並只讀對應版本目錄, 等舊讀者全數切換完成後再清理 `/configs/v7`.

### 7.2 Group Membership

**目標**: 即時追蹤叢集中有哪些工作節點目前活著並可接任務 (P82).

**標準執行步驟**:
1. 每台 Worker 啟動建立 Session 後 (例如 `W1` 使用 `S1`, `W2` 使用 `S2`), 呼叫 `create("/app/workers/w1", endpointData, EPHEMERAL)` 登記自己的網路位址.
2. 監控者 (Monitor / 排程者) 呼叫 `getChildren("/app/workers", watch=true)`, 拿到活躍清單 `[w1, w2]` 並監看子節點增刪.
3. 若 `W1` 當機或失聯直到 Session `S1` 到期, ZooKeeper 自動刪除 `/app/workers/w1`, 並觸發 Monitor 的子節點 Watch 事件.
4. Monitor 收到通知後重新呼叫 `getChildren("/app/workers", watch=true)`, 取得最新存活清單 `[w2]` 並重新掛上 Watch.

**活體偵測邊界**: 清單反映的是"ZooKeeper Session 仍能正常送心跳", 並不保證該 Worker 的業務執行緒沒有死鎖或卡死; 若要判斷它還能不能處理業務工作, 仍須搭配應用層健康檢查.

---

## 7. 實務應用二: 分散式鎖, 驚群效應與故障極端情境 (P83–P87)

### 7.3 分散式鎖的目的與演算法 (P83–P84)

當多台獨立程序需要互斥存取同一份共享資源 (例如寫入同一份檔案, 或搶奪唯一主排程者資格) 時, 系統需要一把 **分散式鎖 (Distributed Lock)**, 確保任一時刻最多只有一位 Client 獲准操作資源, 其餘程序依序排隊 (P83). ZooKeeper 扮演中立且高可用的仲裁者, 讓所有 Client 在同一個父目錄下建立 Znode 排隊.

講義 P84 給出標準取鎖演算法, 結合 `SEQUENCE | EPHEMERAL` 與 **前驅監看**:

1. **取號排隊**: Client 呼叫 `n = create("/locks/job/<request-id>-", EPHEMERAL | SEQUENCE)`, 取得 ZooKeeper 配發的唯一遞增節點名 `n`.
2. **查詢隊列**: 呼叫 `getChildren("/locks/job", watch=false)` 取得目前所有排隊節點並依序號尾碼排序.
3. **檢查是否為隊首**: 若 `n` 是排序後的 **最小值 (隊首)**, 代表成功取得鎖! 結束取鎖並進入臨界區執行業務.
4. **鎖定直接前驅**: 若 `n` 不是最小, 找出隊列中排在 `n` 正前方的 **直接前驅節點 `p` (Immediate Predecessor)**.
5. **監看前驅**: 呼叫 `exists(p, watch=true)`.
   - 若 `p` 存在: 進入睡眠, 等待 `p` 被刪除的 Watch 通知.
   - 若 `p` 已不存在 (剛好在步驟 2 與步驟 5 之間被刪除): **絕不可睡眠**, 立即跳回步驟 2 重查隊列!
6. **收到喚醒通知**: 一旦收到 Watch (或 Session) 事件, 跳回步驟 2 重新檢查自己是否已成為隊首.
7. **釋放鎖**: 業務完成後呼叫 `delete(n)` 刪除自己的節點.

以下是對應的語義偽碼 (假設 `/locks/job` 為持久父目錄且具備正確 ACL 權限限制他人不得亂刪):

```text
myNode := create('/locks/job/<request-id>-', EPHEMERAL_SEQUENTIAL)
loop:
    if Session invalid: abandon ownership and recover
    children := getChildren('/locks/job', watch=false)
    queue := sort valid lock requests by sequential suffix
    if myNode not in queue: recover instead of assuming ownership
    if myNode is queue minimum: return acquired
    predecessor := immediate predecessor of myNode in queue
    stat := exists(predecessor, watch=true)
    if stat is absent: continue              # 前驅已消失, 不可睡眠, 立刻重查
    wait for relevant watch/session event
    # 注意: callback 可能在進入 wait 前就抵達, 本地條件變數須保留喚醒旗標
release:
    delete myNode
```

### 7.4 極端情境一: 驚群效應與前驅監看解法 (P85–P86)

> **Thundering Herd Problem (驚群效應)**: 大量等待中的 Client 同時監看同一個鎖節點; 當鎖一釋放, 全體同時收到喚醒通知並在同一瞬間蜂擁搶鎖, 造成網路與伺服器瞬間過載風暴.

![分散式鎖樸素設計引發驚群效應示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch03-thundering-herd.png)

> 圖 3.6a — 講義 P85 的樸素設計災難: 所有 Client 一律監看 `/locks/master`, 鎖一釋放便廣播 `Notify All!`, 引發全體暴衝搶鎖 (成大講義 P85).

![ZooKeeper 使用 SEQUENCE 節點與前驅監看解決驚群效應示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch03-thundering-herd-solved.png)

> 圖 3.6b — 講義 P86 的前驅監看鏈: `x-002` 只看 `x-001`, `x-003` 只看 `x-002`; `x-001` 釋放時精準只喚醒 `x-002`, 完全消除暴衝 (成大講義 P86).

**量化計算比較** (假設有 $M = 1{,}000$ 位 Client 同時排隊搶鎖):

| 策略 | 單次釋放鎖觸發的通知數 | 依序輪完 $M$ 位等待者的累積喚醒開銷 | 持有者當機處理 |
| --- | --- | --- | --- |
| 樸素單一節點監看 (`/locks/master`) | 同時通知 $M - 1 = 999$ 位, 單次 $O(M)$ | $\sum_{k=1}^{M-1} k = \frac{M(M-1)}{2} \approx 5 \times 10^5$, 屬 $O(M^2)$ 風暴 | 仍須靠 `EPHEMERAL`, 且刪除後一樣引爆全體搶鎖 |
| `SEQUENCE \| EPHEMERAL` + 直接前驅監看 | 正常釋放恰好通知 **1 位**, 單次 $O(1)$ | $M - 1 = 999$ 次點對點交接, 降至 $O(M)$ | Session 到期自動刪除並只喚醒下一位 (P87) |

**三節點正常排隊與交接步驟追蹤 (`C1`, `C2`, `C3`)**:

1. `C1`, `C2`, `C3` 依序建出 `x-001`, `x-002`, `x-003`.
2. `C1` 檢查發現 `x-001` 是隊首 -> 直接取得鎖.
3. `C2` 呼叫 `exists("x-001", watch=true)` 監看直接前驅 `x-001`; `C3` 呼叫 `exists("x-002", watch=true)` 監看直接前驅 `x-002`.
4. `C1` 完成任務後 `delete("x-001")`.
5. ZooKeeper **只通知 `C2`** (`NodeDeleted`); `C3` 完全不受打擾.
6. `C2` 醒來後重呼叫 `getChildren`, 確認 `x-002` 現為最小 -> 取得鎖!

```mermaid
sequenceDiagram
    participant C1
    participant Z as ZooKeeper
    participant C2
    participant C3
    C1->>Z: create x-001 (隊首, 取得鎖)
    C2->>Z: create x-002
    C3->>Z: create x-003
    C2->>Z: exists(x-001, watch=true)
    C3->>Z: exists(x-002, watch=true)
    C1->>Z: delete x-001
    Z-->>C2: NodeDeleted (僅喚醒 C2)
    C2->>Z: getChildren, 確認 x-002 最小
    Note over C2: C2 取得鎖
    Note over C3: C3 持續靜待 x-002, 零競爭
```

> 圖 3.6c — 前驅監看的精準點對點喚醒時序 (成大講義 P84–P86).

*(實務提醒: 若隊列中間的 `C2` 主動取消或當機, `C3` 會收到 `x-002` 被刪的通知而醒來, 但此時 `C1` (`x-001`) 仍握著鎖! 這就是為何演算法步驟 6 規定"每次被喚醒都必須跳回步驟 2 重查隊列", `C3` 重查後會改為監看新的直接前驅 `x-001`.)*

### 7.5 極端情境二: 節點當機, 競爭時間窗與 Fencing Token (P87)

**問題一: 持鎖者突然當機怎麼辦 (P87)?**
如果 `C1` 拿到鎖後直接當機或網路中斷而來不及 `delete`, 若使用持久節點, 整套系統就會陷入永久 **死鎖 (Deadlock)**. 解法正是 **`EPHEMERAL`** 旗標: 鎖節點綁定在 `C1` 的 Session 上, 當 ZooKeeper 群體偵測到心跳逾時並終止該 Session, 便會自動刪除 `x-001`, 隨即觸發 Watch 喚醒 `C2` 接手. (注意: 交接發生在"Session 到期"時, 而非當機瞬間.)

**問題二: 演算法中四個必須堵住的競爭角落**:

```mermaid
sequenceDiagram
    participant C2
    participant Z as ZooKeeper
    participant C1
    C2->>Z: 1. getChildren
    Z-->>C2: 2. 回傳 [x-001, x-002]
    C1->>Z: 3. delete x-001 (空窗期內刪除!)
    C2->>Z: 4. exists(x-001, watch=true)
    Z-->>C2: 5. 回傳不存在 (null)
    C2->>Z: 6. 不睡眠, 立刻重查 getChildren
    Z-->>C2: 7. 回傳 [x-002], C2 成為隊首取鎖!
```

> 圖 3.7 — 前驅剛好在 `getChildren` 與 `exists` 之間消失的競爭時間軸 (成大講義 P84–P86).

1. **前驅在設 Watch 之前消失**: 如圖 3.7, `exists` 回傳不存在時必須立刻重跑迴圈, 絕不可癡等一個永遠不會再發生的刪除事件.
2. **`create` 已成功但網路回覆遺失 (`ConnectionLoss`)**: Client 不知道自己建出來的 `SEQUENCE` 尾碼是多少, 若盲目重試會建出兩個排隊節點造成自己卡死自己. 解法是在節點名稱放入唯一 `<request-id>` (UUID/GUID), 重連後先呼叫 `getChildren` 掃描是否已存在帶該前綴的節點, 找到就直接沿用, 沒找到才重建.
3. **等待者主動取消**: 取消等待時務必 `delete` 自己的排隊節點, 避免還活著的 Session 佔著茅坑擋住後面的人.
4. **叢集失去多數**: Client 絕不可因為 ZooKeeper 逾時無回應就自行宣稱取得鎖.

**問題三: 外部儲存的過期持鎖者 (Stale Holder) 與 Fencing Token**

> **Fencing Token (圍籬權杖)**: 每次核發鎖時一併配發一個嚴格單調遞增的世代編號 (Generation), 由外部儲存層在寫入邊界原子檢查並拒絕任何小於已見最大編號的過期寫入.

**為什麼光靠 `EPHEMERAL` 還不夠安全?** 想像以下故障劇本:
1. `C1` 成功取得鎖 (配得權杖 `token = 41`), 接著 `C1` 發生漫長的 JVM GC 暫停或只與 ZooKeeper 斷線, 但對外部資料庫的連線依然通暢.
2. ZooKeeper 判定 `C1` 的 Session 到期並刪除其 `EPHEMERAL` 節點, 將鎖安全交給 `C2` (配得更晚的權杖 `token = 42`).
3. `C2` 拿著 `token = 42` 開始寫入外部資料庫.
4. 突然間 `C1` 醒過來, 還以為自己握著鎖, 把之前排在緩衝區的舊寫入 (夾帶 `token = 41`) 送往資料庫! `EPHEMERAL` 刪除根本無法"跨網撤回"已經在另一條 TCP 連線上的舊封包.

**外部儲存邊界的原子攔截邏輯**:

```text
atomic external_write(token, operation):
    if token < greatest_accepted_token:
        reject stale owner
    else:
        greatest_accepted_token := token
        apply operation under the resource's own atomicity rules
```

只要外部儲存先接受了 `C2` 的 `42` 並記錄 `greatest_accepted_token = 42`, 後續遲到的 `C1` (`41 < 42`) 便會被儲存層無情拒絕. 實務設計還須注意三點: (1) 在儲存層第一次見到 `42` 之前仍可能接受 `41`, 故新持鎖者應先向儲存層提交一次空操作或寫入以抬高水位; (2) Token 必須跨重啟與鎖目錄重建維持嚴格遞增 (不能只靠可能因目錄重建歸零的 `SEQUENCE` 尾碼); (3) 同一 Token 下若會重試多筆請求, 仍須搭配請求 ID 去重.

---

## 9. 讀取一致性與 sync 的限制

*(註: 本節對應講義 P88–P89, 為保留 [Chapter 05](05-consistency-replication-transactions.md) 既有的跨章錨點, 沿用編號 9.)*

### 9.1 過時讀取 vs 高吞吐量的架構取捨 (P88)

如第 2 節所述, ZooKeeper 刻意讓 Followers 直接從本地記憶體回應讀取請求, 以指數級提升讀取吞吐量. 但這項設計的代價是 **Follower 記憶體可能短暫落後 Leader**, 導致用戶端讀到過時資料 (Stale Read).

**跨 Client 過時讀取反例**:
1. Client `A` 寫入 `/app/config = v8` 並收到成功回覆 (`zxid` 已在多數提交).
2. `A` 透過電話, 訊息佇列或另一個 RPC (ZooKeeper 以外的"帶外通道") 通知 Client `B`: "我已經把設定改成 v8 了, 你快去讀!"
3. `B` 連著尚未追上 `(7, 41)` 的落後 Follower `F2`, 呼叫一般 `getData("/app/config")`, 結果竟然讀回舊的 `v7`!
4. **為什麼這不算違反 Client FIFO Order?** 因為對 `B` 自己而言, `B` 從未看過 `v8`, 讀到 `v7` 並未倒退; 但它確實不滿足跨 Client 的嚴格即時新鮮度 (**Linearizability**).

### 9.2 `sync()` API 的課堂原理與官方 3.9.4 真實邊界 (P88)

針對"絕對需要讀到最新資料"的場景, 講義 P88 介紹了 `sync()` API 的標準用法:

1. Client 在發起讀取 **之前**, 先呼叫非同步指令 `sync(path)`.
2. 等待 `sync()` 完成回呼 (Callback) 後, 透過同一個 Session 發出 `getData(path)`.
3. **正常路徑效果**: `sync()` 會迫使所連線的 Follower 先把與 Leader 之間的佇列通道沖刷 (Flush) 同步完畢, 確保所有尚未套用的更新都已落到該 Follower 記憶體後, 才服務緊接著的讀取.

**務必區分的版本邊界 (ZooKeeper 3.9.4 官方文件限制)**:
依據 [ZooKeeper 3.9.4 Internals: Consistency Guarantees](https://zookeeper.apache.org/doc/r3.9.4/zookeeperInternals.html), **`sync()` 本身並不是一個 Quorum Operation (不經過多數投票確認)**. 在極端網路分區故障下, 如果 Follower 連著的是一位"已經被新群體罷免, 但自己還渾然不知的舊分區 Leader", 該舊 Leader 仍可能從自己落後的歷史處理這次 `sync()`, 導致後續讀取依然看到舊值!

因此, 如果業務在所有故障情境下都絕對需要嚴格線性一致的讀取, 3.9.4 官方文件建議的做法是: 讓同一 Client 先執行一個真正經過多數提交的操作 (例如一次寫入), 再依自身操作順序讀取; 或者若只需確認看到某個特定版本以上, 直接檢查回傳 `Stat.version` 是否已達標即可.

### 9.3 銜接下一章 (P89)

講義 P89 預告了後續將深入探討一致性模型 (Sequential Consistency, Causal Consistency) 與分散式交易 (ACID 與 2PC, 對應 [Chapter 05](05-consistency-replication-transactions.md)); 而在本機合併講義 PDF 中, 緊接著 P90 進入的是 [Chapter 04 — P2P, Gossip 與分散式雜湊表](04-peer-to-peer-gossip.md): 我們將離開"有中心群體排出唯一順序"的 ZooKeeper 世界, 轉向每個節點只認識少數鄰居的純去中心化覆疊網路.

---

## 10. 英文選擇題與逐項解析

### Q1 — Quorum counting

An ensemble has one voting leader, three voting followers, and two non-voting observers. How many voting servers form a majority?

- A. Two.
- B. Three.
- C. Four.
- D. Six.

**答案: B.**
- A: 四名投票者的半數 (2 票) 無法防止 Split-Brain.
- B: 正確. 總投票伺服器 $N = 1 + 3 = 4$, 多數門檻為 $\left\lfloor \frac{4}{2} \right\rfloor + 1 = 3$, 且 Leader 本身計入 1 票.
- C: 不必等待全體 4 台確認.
- D: Observer 不參與投票計數.

### Q2 — Standard Watch

A znode changes twice before a notified client rereads it. What should the client assume?

- A. Two distinct callbacks are guaranteed.
- B. The first callback contains every intermediate value.
- C. No reread is necessary.
- D. Its cached data is stale; it should reread and reestablish the watch.

**答案: D.**
- A: 標準 Watch 屬一次性觸發 (one-shot), 觸發即消耗, 不保證逐筆通知.
- B: Watch 只通知"發生變更", 不是完整資料變更日誌.
- C: 必須重讀才能取得最新資料.
- D: 正確的失效通知模式: 標記快取過期, 重新讀取最新狀態並重新掛上 Watch.

### Q3 — Missing predecessor

After listing lock children, a client calls `exists(predecessor, true)` and gets no node. What should it do?

- A. Recheck the queue immediately.
- B. Wait forever for that predecessor's deletion event.
- C. Declare that its session has certainly expired.
- D. Delete every remaining request.

**答案: A.**
- A: 正確. 前驅很可能在 `getChildren` 與 `exists` 兩次 RPC 空窗間被刪除, 須立刻跳回迴圈重查隊列.
- B: 前驅已不存在, 永遠不會再觸發刪除事件, 盲等將造成死等.
- C: 前驅不存在與自身 Session 是否到期無關.
- D: 絕不可破壞其他 Client 的合法排隊請求.

### Q4 — `sync()`

Which statement matches the documented limitation of `sync()` in ZooKeeper 3.9.4?

- A. It turns every follower read into an unconditional linearizable read in all failure scenarios.
- B. It is identical to acquiring an external database lock.
- C. It is not itself a quorum operation, so its strongest freshness interpretation needs care.
- D. An asynchronous sync callback can always be ignored.

**答案: C.**
- A: 3.9.4 官方文件明確指出舊分區 Leader 情境下無法保證無條件線性一致.
- B: `sync()` 只沖刷 Follower 與 Leader 的通道, 不控制外部資料庫鎖.
- C: 正確. `sync()` 本身不經多數確認, 使用其最強新鮮度保證時須留意分區邊界.
- D: 必須等 `sync()` 回呼完成後再讀取, 不可忽略.

### Q5 — Stale lock holder

An expired client can still reach the external storage. What most directly helps storage reject its delayed writes after a new holder takes over?

- A. Increasing the GUI refresh rate.
- B. Assuming ephemeral deletion cancels all network packets.
- C. Sorting old callback timestamps locally.
- D. An enforced, monotonically ordered fencing generation at the storage boundary.

**答案: D.**
- A: 介面刷新頻率不影響外部儲存的寫入權限檢查.
- B: 刪除 Ephemeral Znode 無法撤回已經送到另一條網路連線的在途封包.
- C: 單機排序舊時間戳無法讓外部儲存區分新舊持鎖者.
- D: 正確. 外部儲存端必須原子檢查並拒絕小於已見最大值的過期 Fencing Token.

---

## 11. 來源與投影片對照

| 講義頁碼 | 投影片主題 | 本章對應算例與圖解 |
| --- | --- | --- |
| P63–P70 | Big Data 起源, Hadoop 生態系與 ZooKeeper 定位 | 圖 3.1a–3.1b, 生態系各元件名詞對照 |
| P71–P72 | ZooKeeper 三大設計目標與 Ensemble 架構 | 圖 3.2, 本地讀取 vs Leader 寫入步驟 |
| P73–P74 | Wait-free 原則, Watch 通知與嚴格順序保證 | 連續更新 `v4 -> v5 -> v6` 追蹤 |
| P75–P79 | Majority Quorum, ZAB 崩潰恢復/原子廣播與 Multi-Paxos 比較 | 圖 3.3a–3.3b, `zxid (7,41)` 寫入與 Leader 當機恢復, ZAB/Multi-Paxos/2PC 比較表 |
| P80–P81 | Znode 階層, 旗標, 7 大 API, 版本 CAS 與 Session | 圖 3.4–3.5, `version 4 -> 5` CAS 算例, Session 斷線時間軸 |
| P82 | Configuration Management 與 Group Membership | 設定原子切換與 Worker 活體註冊步驟 |
| P83–P87 | 分散式鎖演算法, 驚群效應, 前驅監看與節點當機 | 圖 3.6a–3.7, $M=1{,}000$ 喚醒開銷比較, 競爭時間窗與 Fencing Token `41 -> 42` |
| P88–P89 | 過時讀取 vs 吞吐量與 `sync()` 一致性邊界 | `v8` 更新後讀到 `v7` 反例, 3.9.4 官方 `sync()` 限制 |

- 大學教材: [MIT 6.5840 Lecture 9 — ZooKeeper](https://pdos.csail.mit.edu/6.824/notes/l-zookeeper.txt).
- 原始論文: Hunt, Konar, Junqueira, Reed (2010), [ZooKeeper: Wait-free coordination for Internet-scale systems](https://www.usenix.org/events/atc10/tech/full_papers/Hunt.pdf).
- 官方文件 (ZooKeeper 3.9.4): [Programmer's Guide](https://zookeeper.apache.org/doc/r3.9.4/zookeeperProgrammers.html), [Recipes](https://zookeeper.apache.org/doc/r3.9.4/recipes.html), [Internals](https://zookeeper.apache.org/doc/r3.9.4/zookeeperInternals.html).

執行 `python tools/verify-coordination-p2p.py` 可重跑驗證本章的多數計票, 版本競爭及鎖交接算例.
