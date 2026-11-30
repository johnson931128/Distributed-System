# Chapter 07 — 大數據儲存與運算堆疊 (HDFS, MapReduce, YARN & Spark)

## 1. 從單機硬碟物理極限到檔案系統配置演進

[Chapter 06](06-leveldb-hbase.md) 結尾留下一道工程問題: HBase RegionServer 把不可變的 HFile 與 HLog 交給底層分散式檔案系統保存, 這套系統究竟如何管理橫跨上萬台普通伺服器的 PB 級檔案? 要看懂大數據儲存與運算堆疊的每一項設計決定, 必須先回到傳統機械硬碟的物理限制與單機作業系統的檔案配置方式 (成大講義 P183–P188).

### 1.1 硬碟物理瓶頸: 為什麼隨機讀寫會毀掉吞吐量?

傳統硬碟 (HDD) 本質上受限於機械物理特性, 存取時間由三個因素決定 (P186):

- **尋道時間 (Seek Time)**: 機械讀寫頭移動到指定磁軌的時間, 約在 $O(10^{-3})$ 秒 (毫秒) 等級.
- **旋轉延遲 (Rotation Time)**: 等待目標磁區旋轉到讀寫頭正下方, 取決於硬碟轉速 (RPM).
- **連續頻寬 (Bandwidth)**: 磁頭就定位後連續讀寫的最高傳輸率約為 $100\text{ MB/s}$ 等級.

若檔案散落於磁碟各處, 每次存取都要重新尋道與等待旋轉, 絕大多數時間都花在機械移動上, 吞吐量崩跌; 唯有將資料組織成大區塊進行 **順序 I/O (Sequential I/O)**, 才能吃滿磁碟頻寬. 這項物理現實貫穿了整個大數據生態系: 無論是 HDFS 的大區塊設計, 還是 MapReduce 的串流掃描, 都是為了極大化順序 I/O.

### 1.2 三種傳統配置方式與 Unix Inode 索引

作業系統要將一個邏輯檔案對應到磁碟上零散的實體區塊, 歷經三種經典配置方式 (P187–P188):

| 配置方式 | 運作機制 | 優點 | 缺陷 |
| --- | --- | --- | --- |
| 連續配置 (Contiguous Allocation) | 檔案佔用磁碟上一整段連續區塊 | 順序讀取速度最快 | 檔案反覆建立與刪除後產生嚴重外部碎裂 (External Fragmentation) |
| 鏈結串列 (Linked List, 如 FAT) | 每個區塊內存指向下一個區塊的指標 | 徹底消除外部碎裂 | 隨機存取需沿指標走 $O(N)$ 步; 中途一個指標損毀就遺失後半檔案 |
| 索引配置 (Indexed Allocation) | 替每個檔案建一個中央索引區塊 (Inode) 存所有資料區塊指標 | 快速隨機存取且無外部碎裂 | 需維護多層索引區塊空間 |

在 **Unix 檔案系統 (UFS)** 中, 這個集中儲存中繼資料 (擁有者, 時間戳, 權限) 與區塊指標的結構稱為 **Inode (File Control Block)** (P188). 為了同時讓"小檔案查詢極快"又能"容納 TB 級巨型檔案", Inode 採分層指標設計:
- **直接指標 (Direct Blocks)**: 直接指向前幾個資料區塊, 存取小檔案 (數 KB) 只需一次磁碟讀.
- **單層間接 (Single Indirect)**: 指向一個裝滿指標的索引區塊, 把容量延伸到 MB 級.
- **雙層間接 (Double Indirect)**: 索引的索引, 容量達 GB 級.
- **三層間接 (Triple Indirect)**: 三層索引樹, 容量延伸至 TB 級.

![Unix File System (UFS) Inode 直接與三層間接索引結構 (成大講義 P188)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-ufs-inode.png)

圖 7.1 - UFS Inode 多層指標結構: 以 Direct Blocks 加速小檔, 再透過一/二/三層間接指標延伸至 TB 級大檔 (成大講義 P188).

結果是無論檔案多大, 系統在 **最多三層間接磁碟查找** 內就能定位到任意偏移量的區塊. 這個 "Inode 代表一個檔案中繼資料物件" 的觀念, 馬上就會在分散式版本 HDFS 裡引爆一個著名的記憶體瓶頸.

## 2. HDFS 架構, 機架感知放置與 NameNode 小檔案記憶體瓶頸

當資料集膨脹到單台機器裝不下, **Apache Hadoop 分散式檔案系統 (HDFS)** (靈感源自 Google File System, Ghemawat et al. 2003) 建構於宿主作業系統檔案系統之上 (透過 JVM 運作的使用者空間檔案系統), 目標橫向擴展至 $10{,}000$ 台商用伺服器 (P189–P193).

### 2.1 控制面與資料面分離: NameNode, DataNode 與 Data Pipelining

HDFS 將"查詢檔案位置"與"傳輸實際位元組"徹底解耦成兩種角色 (P189–P191):

- **NameNode (Master)**: 全叢集的唯一命名空間管理者, 記錄整個目錄樹, 每個檔案被切分成哪些 **區塊 (Blocks)** (實務常見預設 $128\text{ MB}$), 以及每個區塊目前存放在哪幾台 DataNode 上. 為了提供極低延遲的中繼資料查詢, NameNode 將 **全部中繼資料常駐主記憶體 (RAM)**.
- **DataNode (Worker)**: 實際將區塊存於本機硬碟並直接與用戶端傳輸資料的工作節點, 定期向 NameNode 送出 **心跳 (Heartbeats)** 與 **區塊報告 (Block Reports)**, 讓 NameNode 掌握叢集存活與副本健康狀態.
- **類 POSIX 介面與單次寫入優化** (P190): 用戶端透過類似標準檔案系統的介面 (`open`, `creat`, `close`, `read`, `write`, `lseek`, `stat`, `unlink`) 操作檔案, 但 HDFS 專為"一次寫入, 多次大量串流讀取"優化, 不支援對既有檔案任意位置做隨機覆寫.
- **資料管線 (Data Pipelining)** (P191): 當用戶端寫入一個需要 3 份副本的區塊時, 它 **不會** 自己把同一份資料對外傳送三次 (那會讓用戶端網路出口立刻塞爆), 而是將資料切成小封包寫給第一台 DataNode, 第一台邊收邊串流轉發給第二台, 第二台再轉發給第三台, 讓整個鏈路的網路頻寬並行運作.

![HDFS 控制面 NameNode 與資料面 DataNode 架構 (成大講義 P189)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-hdfs-architecture.png)

圖 7.2 - HDFS 架構: NameNode 將全量中繼資料常駐 RAM 處理中繼資料查詢, Client 則直接與 DataNode 傳輸大型資料區塊 (成大講義 P189).

### 2.2 機架感知副本放置策略 (Default Replication Factor = 3)

普通商用硬碟隨時會壞, 整個機架的電源或頂端交換器 (Top-of-Rack Switch) 也可能故障. HDFS 預設將每個區塊保存 $3$ 份副本, 並採用 **機架感知 (Rack-Aware) 放置策略** (P192):

1. **Replica 1**: 放在用戶端所在的本地 DataNode (若用戶端不在叢集內則隨機挑選一台節點).
2. **Replica 2**: 放在 **另一個不同的遠端機架 (Remote Rack)**, 確保即使整個本地機架斷電或交換器故障, 資料依然安全存活.
3. **Replica 3**: 放在 **與 Replica 2 同一個遠端機架的另一台節點**. 為什麼不把三份副本分散在三個不同機架? 因為核心網路交換器的跨機架頻寬最昂貴! 把第 2 與第 3 份放在同一遠端機架的不同機器上, 寫入管線只需 **跨機架傳輸一次** (Node A -> Node C), 最後一段 (Node C -> Node D) 留在機架內部傳輸, 同時兼顧"容忍任意單機架故障"與"節省跨機架寫入流量".

![HDFS 機架感知三副本放置策略 (成大講義 P192)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-hdfs-block-placement.png)

圖 7.3 - HDFS 預設三副本機架感知放置與 Data Pipelining: Replica 1 在本地機架, Replica 2 與 3 在同一遠端機架的不同節點以節省跨機架頻寬 (成大講義 P192).

### 2.3 NameNode 瓶頸: 小檔案問題 (The Small File Problem)

把整個命名空間常駐 RAM 換來了極快的查詢速度, 但也埋下了 HDFS 最著名的架構限制 — **小檔案問題 (The Small File Problem)** (P193):

> Because HDFS stores all metadata in RAM without demand paging, system capacity is strictly limited by the NameNode's physical memory.

因為 NameNode **不做磁碟需求分頁 (No Demand Paging)**, 叢集實際上能存多少檔案, 往往不是被數百台 DataNode 的硬碟總容量卡住, 而是被單台 NameNode 的實體 RAM 大小死死卡住!

#### 講義原例精算與大檔合併對照

在 NameNode 的 RAM 中, 每一個檔案, 目錄或區塊都對應一個 Inode / 中繼資料物件, 約佔用 $150\text{ bytes}$ (P193). 假設一座工廠的感測器每小時產生 $100{,}000$ 個僅 $10\text{ KB}$ 的微小日誌檔:

1. **每小時新增中繼資料 RAM 消耗** (依講義單 Inode 物件下界計算):

$$
100{,}000 \times 150\text{ bytes} = 15{,}000{,}000\text{ bytes} = 15\text{ MB/hour}
$$

2. **一年累計消耗 NameNode RAM** ($365 \times 24 = 8{,}760$ 小時):

$$
15\text{ MB/hour} \times 8{,}760\text{ hours} = 131{,}400\text{ MB} \approx 131.4\text{ GB} \approx 130\text{ GB}
$$

請對比這一年裡實際存入的日誌總量: $100{,}000 \times 10\text{ KB} \times 8{,}760 \approx 8.76\text{ TB}$. 在一個動輒數百 TB 到 PB 級的 HDFS 叢集裡, $8.76\text{ TB}$ 的資料連磁碟零頭都不到, 卻光是空殼般的中繼資料就把一台配備 $128\text{ GB}$ RAM 的 NameNode 直接撐爆!

**對照組實驗**: 若將同樣的 $8.76\text{ TB}$ 合併為大檔會怎樣? 假設這家工廠每小時把 $100{,}000$ 筆小日誌先打包合併, 讓這 $8.76\text{ TB}$ 存成 $1{,}000$ 個各 $8.76\text{ GB}$ 的大檔 (採用標準 $128\text{ MB}$ Block):
- 檔案 Inode 數: 僅 $1{,}000$ 個.
- 區塊數: 每個 $8.76\text{ GB}$ 檔案切為 $\lceil 8{,}760 / 128 \rceil = 69$ 個 Blocks, 全體共約 $69{,}000$ 個 Blocks.
- 全部物件總計僅約 $70{,}000$ 個 $\times 150\text{ bytes} \approx 10.5\text{ MB}$ 的 NameNode RAM! 同樣的 $8.76\text{ TB}$ 資料, NameNode 記憶體開銷從超過 $130\text{ GB}$ 驟降到 $10.5\text{ MB}$, 差距超過 **一萬兩千倍**!

從實務工程角度補充兩個細節: 第一, 上述 $150\text{ bytes}$ 僅是單一物件的下界估算; 實際上每一個非空小檔案在 NameNode JVM Heap 中會同時佔用 **1 個 File Inode 物件** (約 $150\text{ B}$) 加上 **1 個 Block 物件** (約 $150\text{ B}$) 與 **3 份副本的位置映射**, 真實記憶體消耗常達兩倍以上. 第二, 大量小檔案還會讓後續的 MapReduce / Spark 替每個小檔啟動獨立的 Map Task, 讓排程與 JVM 啟動開銷遠大於真正的資料計算時間. 因此實務上必須在上傳 HDFS 前將小檔案合併成 **Parquet, ORC, SequenceFile 或 HAR (Hadoop Archive)** 等大檔格式.

## 3. MapReduce 批次計算框架與 Classic Hadoop 1.0

資料穩妥存入 HDFS 之後, 下一個問題是: 如何讓數千台機器平行分析這幾百 TB 的資料? 在 MapReduce 誕生之前, 平行程式設計主要依賴兩種低階模型 (P194): **共享記憶體 (Shared Memory)** 容易發生競爭條件且需要繁瑣的鎖定; **訊息傳遞 (Message Passing, 如 MPI)** 則迫使開發者親手撰寫非同步網路收發與節點崩潰重試邏輯. **MapReduce (Dean & Ghemawat, 2004)** 的目的就是將分散式切分, 網路搬運與失敗重跑全部收歸框架管理, 開發者只需專注於撰寫兩個純函式: `map(key, value)` 與 `reduce(key, values)`.

### 3.1 完整資料流: WordCount, Combiner, Partitioner 與 Shuffle-Sort

以講義 P195–P198 的經典 WordCount 範例 (`Doc 1: "good bad"`, `Doc 2: "bad"`) 完整追蹤一筆資料從讀取到輸出的每一站:

![MapReduce WordCount 完整資料流與虛擬碼 (成大講義 P195)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-mapreduce-wordcount.png)

圖 7.4 - MapReduce WordCount 原例: 從 `Doc 1: "good bad"` 與 `Doc 2: "bad"` 經 Map, Shuffle & Sort 彙整至 Reduce 輸出 (成大講義 P195).

1. **Mapper 階段 (P195, P197)**:
   -`map` 讀取輸入分片 (Input Split), 逐字輸出 `(w, 1)`, 產生 `(good, 1)`, `(bad, 1)` 與 `(bad, 1)`.
   - **Combiner (本地預聚合)**: 如果單一文件出現一萬次 `"the"`, 直接把一萬對 `(the, 1)` 透過網路送給 Reducer 會浪費大量頻寬. Combiner 在 Mapper 本地先做預聚合, 把多個 `(the, 1)` 合併為 `(the, 2)` 甚至 `(the, 10000)` 再送上網路. 這裡有個經典陷阱: **Combiner 只能套用在滿足結合律與交換律的運算上!** 加總 (`sum`) 與取最大值 (`max`) 可以安全使用 Combiner, 但 **求算術平均 (`avg`) 絕不能直接把平均函式當成 Combiner** — 例如文件 1 有 `[2, 4]` (平均 3), 文件 2 有 `[6]` (平均 6), 若直接平均兩個局部平均得到 $(3+6)/2 = 4.5$, 但真實全域平均其實是 $(2+4+6)/3 = 4$! 正確做法是讓 Combiner 傳遞 `(sum, count)` 二元組.
   - **Partitioner (分區器)**: 決定每個鍵該送給 $R$ 位 Reducer 中的哪一位, 預設規則為 $\mathrm{hash}(\text{key}) \bmod R$, 確保所有相同的鍵必定被路由到同一台 Reducer.
   - **落盤位置**: Mapper 的中間輸出寫在 Worker 的 **本地檔案系統 (Local File System)** 而 **不是 HDFS**! 因為中間結果屬短暫過渡檔, 寫入 HDFS 複製三份太浪費; 萬一該台 Mapper 在 Shuffle 完成前當機, 框架只要重跑該 Map Task 重新產生即可.
![Mapper 端 Combiner 預聚合與 Partitioner 分區落入本地檔案系統 (成大講義 P197)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-mapper-combiner-partitioner.png)

圖 7.5 - Mapper 端細部管線: Combiner 本地預聚合減少網路流量, Partitioner 以 `hash(key) mod R` 分區並暫存於 Local File System 而非 HDFS (成大講義 P197).

2. **Reducer 階段 (P198)**:
   - **Shuffling (Pull)**: 各 Reducer 主動透過網路向所有已完成的 Mapper 拉取屬於自己分區的中間檔案. 只要早期 Mapper 一完成, Shuffling 就可以立刻啟動, 與尚未結束的 Map 任務重疊執行以壓縮總耗時.
   - **Sorting**: Reducer 在本地將拉回的紀錄依鍵排序並把相同鍵分組聚合, 得到 `good -> [1]` 與 `bad -> [1, 1]`.
   - **Reducing**: 串流送入使用者的 `reduce()` 函式計算最終結果 `(good, 1)` 與 `(bad, 2)`, 並寫回持久化三副本的 **HDFS**.

### 3.2 Classic Hadoop 1.0 與 Data Locality 的極限

在 Classic Hadoop 1.0 中 (P196), 主節點運行 **JobTracker**, 各工作節點同時運行 **TaskTracker** 與 HDFS DataNode. 為了避免把數百 TB 的輸入檔案跨網路搬來搬去, JobTracker 實踐 **資料局部性 (Data Locality — 移動計算而非移動資料)**: 先問 NameNode 目標區塊在哪幾台 DataNode 上, 再優先把 Map Task 派往 **同一台實體機器** 的 TaskTracker 進行本地磁碟讀取.

![Classic Hadoop 1.0 JobTracker/TaskTracker 與 Data Locality 架構 (成大講義 P196)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-hadoop1-locality.png)

圖 7.6 - Classic Hadoop 1.0 架構: JobTracker 依據 NameNode 資訊將 Map Task 派發至 HDFS 區塊所在的同一台節點以實踐 Data Locality (成大講義 P196).

但隨著叢集突破數千節點, Classic Hadoop 1.0 撞上兩道高牆 (P196, P199):
1. **JobTracker 單體瓶頸 (Monolithic Design)**: 單一主控程序同時負責"全叢集硬體資源排程"與"所有作業內部成千上萬個任務的監控與重試", 記憶體與 CPU 迅速耗盡.
2. **綁死單一運算模型**: 整個叢集只能跑 MapReduce, 想在同份 HDFS 資料上跑迭代式機器學習, 圖計算或即時串流引擎幾乎無解.

## 4. Apache YARN 資源管理與多維排程理論

為了解開 JobTracker 的死結並支援多運算引擎共存, **Apache YARN (Yet Another Resource Negotiator, Vavilapalli et al. 2013)** 將 JobTracker 拆解為"全域資源仲裁"與"個別應用監控"兩層 (P199–P200):

- **ResourceManager (RM)**: 叢集唯一的全域資源仲裁者 (內含 Scheduler 與 ApplicationsManager), 只管把 CPU/RAM 配額分給各個應用程式, 完全不插手單一作業的 Map/Reduce 邏輯.
- **NodeManager (NM)**: 駐守各工作節點的代理程序, 負責回報本機資源並啟動受隔離的執行環境 **Containers**.
- **ApplicationMaster (AM)**: **每個提交的應用程式各自啟動一個專屬的 AM** (本身也跑在某台 NM 的 Container 裡). AM 負責向 RM 申請所需的 Containers, 聯絡各 NM 啟動任務並監控失敗重試. 因為監控壓力分散到每個應用專屬的 AM, 叢集擴展性大增, 且 MapReduce, Spark, Flink 與 Giraph 得以透過各自專屬的 AM 共享同一套實體叢集與 HDFS!

![Apache YARN 核心架構與執行步驟 (成大講義 P200)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-yarn-architecture.png)

圖 7.7 - YARN 解耦架構與四步驟執行流: 1. Submit App -> 2. Launch AM -> 3. Request Containers -> 4. Launch Tasks (成大講義 P200).

### 4.1 多租戶排程器: Capacity Scheduler vs Fair Scheduler

數百個團隊同時在同一個 YARN 叢集提交數千個作業時, 該怎麼分配有限資源? 講義 P201 比較了兩種經典排程哲學:

- **Hadoop Capacity Scheduler (HCS)**: 採 **階層式組織佇列 (Hierarchical Queues)**, 例如將叢集切成 `Prod (50%)` 與 `Dev (50%)`, `Dev` 下再切成 `D1 (25%)` 與 `D2 (25%)`. 如果 `Prod` 暫時空閒, `Dev` 可以彈性借用其閒置容量; 在講義介紹的基本設定中, 它採 **非搶佔 (No Preemption)** 策略, 收回容量時不強殺別人的執行中任務, 而是等它們自然結束 (註: 實務新版 Capacity Scheduler 亦已支援透過設定啟用搶佔).
- **Hadoop Fair Scheduler (HFS)**: 採 **動態均分 (Equal Sharing)**. 時間 1 只有 Job A 時, Job A 吃滿 `100%`; 時間 2 當 Job B 到達, 叢集動態重新均分為 Job A `50%` 與 Job B `50%`. 如果某個資源池長期拿不到保證的最低份額, Fair Scheduler 會啟用 **搶佔 (Preemption)**, 強制殺掉超額資源池裡近期啟動的任務來回收資源.
- **為什麼搶佔要求任務具備冪等性 (Idempotence)?** 被強殺的任務之後會被框架重新啟動執行. 想像一個寫入資料庫的任務若不是冪等的 (例如直接執行 `UPDATE balance = balance + 100` 且未做交易保護或去重), 它在寫完後尚未回報完成前遭搶佔重跑, 結果會變成加了兩次 `100`! 唯有確保任務冪等 (重跑多次與跑一次結果完全相同, 或透過原子提交切換輸出目錄), 排程器才能安全搶佔.

![YARN Capacity Scheduler 與 Fair Scheduler 比較 (成大講義 P201)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-yarn-schedulers.png)

圖 7.8 - Capacity Scheduler 階層式組織佇列 vs Fair Scheduler 動態均分與搶佔機制 (成大講義 P201).

### 4.2 多維資源排程: Dominant Resource Fairness (DRF)

如果排程器只看單一資源 (例如只平分 RAM 槽位), 當兩個作業對 CPU 與記憶體的需求比例截然不同時, 就會嚴重浪費另一種資源. **主導資源公平 (Dominant Resource Fairness, DRF, Ghodsi et al. 2011)** 針對多維異質資源定義了一個精巧的公平準則 (P202):

1. **主導資源與主導份額 (Dominant Share)**: 對每一位使用者, 計算其獲配資源在各資源維度上佔叢集總量的比例, 取其中 **最大值** 作為其 Dominant Share.
2. **公平規則**: 讓所有競爭使用者的 Dominant Share 在全叢集達到相等 (並盡可能最大化資源利用).

完整核算講義 P202 原例: 叢集總資源為 $\langle 18\text{ CPUs}, 36\text{ GB RAM}\rangle$.
- **Job 1 單任務需求** $\langle 2\text{ CPUs}, 8\text{ GB}\rangle$: CPU 佔比 $\frac{2}{18} = \frac{1}{9}$, RAM 佔比 $\frac{8}{36} = \frac{2}{9}$. 因為 $\frac{2}{9} > \frac{1}{9}$, Job 1 的主導資源是 **RAM** (每任務佔 $2/9$).
- **Job 2 單任務需求** $\langle 6\text{ CPUs}, 2\text{ GB}\rangle$: CPU 佔比 $\frac{6}{18} = \frac{1}{3}$, RAM 佔比 $\frac{2}{36} = \frac{1}{18}$. 因為 $\frac{1}{3} > \frac{1}{18}$, Job 2 的主導資源是 **CPU** (每任務佔 $1/3$).

以漸進分配 (每次把下一個任務分給目前 Dominant Share 較低者) 逐步追蹤:
1. 初始雙方主導份額皆 $0$ -> 分配 1 任務給 Job 1 (主導份額升至 $2/9$).
2. 比較 $0 < 2/9$ -> 分配 1 任務給 Job 2 (主導份額升至 $1/3 = 3/9$).
3. 比較 $2/9 < 3/9$ -> 分配第 2 任務給 Job 1 (主導份額升至 $4/9$).
4. 比較 $3/9 < 4/9$ -> 分配第 2 任務給 Job 2 (主導份額升至 $2/3 = 6/9$).
5. 比較 $4/9 < 6/9$ -> 分配第 3 任務給 Job 1 (主導份額升至 $6/9 = 2/3$).

檢查最終資源總消耗 ($x = 3$ 個 Job 1 任務, $y = 2$ 個 Job 2 任務):
- CPU 總耗用: $3 \times 2 + 2 \times 6 = 6 + 12 = 18\text{ CPUs}$ (剛好滿載 $100\%$!).
- RAM 總耗用: $3 \times 8 + 2 \times 2 = 24 + 4 = 28\text{ GB} \le 36\text{ GB}$ (合法未超額!).
- 雙方主導份額: Job 1 佔 $\frac{24}{36} = \frac{2}{3} \approx 66.7\%$, Job 2 佔 $\frac{12}{18} = \frac{2}{3} \approx 66.7\%$, 達成完美均衡!

### 4.3 排程理論: Hazard Rate, 無記憶指數分佈與重尾 Pareto (DFR)

排程理論裡, "最短任務優先 (Shortest Task First, STF)"能最小化平均完成時間, 但叢集排程器在事前並不知道一個跑了一半的任務還剩多久結束. 於是我們用 **風險率函數 (Hazard Rate Function)** 衡量"已知任務已經存活跑了時間 $t$, 它在下一瞬間完成的條件機率速率" (P203–P204):

$$
r(t) = \frac{f(t)}{\bar{F}(t)}, \quad \text{其中 } f(t) \text{ 為機率密度函數}, \ \bar{F}(t) = P(T > t) \text{ 為存活函數}
$$

對照兩種截然不同的任務耗時分佈, 能直接導出要不要"搬移老舊任務 (Task Migration)"的統計決策:

1. **指數分佈 (Exponential Distribution, 無記憶性)** (P203): $f(t) = \lambda e^{-\lambda t}$, $\bar{F}(t) = e^{-\lambda t}$, 代入得:

$$
r(t) = \frac{\lambda e^{-\lambda t}}{e^{-\lambda t}} = \lambda
$$

   風險率恆為常數 $\lambda$! 無論一個任務已經跑了 1 秒還是 10 小時, 它下一秒結束的機率完全一樣 (過去耗時毫無預測力), 因此花費網路開銷把舊任務搬到別台閒置機器在統計上毫無收益.

2. **帕累托分佈 (Pareto Distribution, 重尾分佈)** ($t \ge 1, \alpha > 0$, P204): $\bar{F}(t) = t^{-\alpha}$, $f(t) = \alpha t^{-\alpha-1}$, 代入得:

$$
r(t) = \frac{\alpha t^{-\alpha-1}}{t^{-\alpha}} = \frac{\alpha}{t}
$$

   風險率隨執行時間 $t$ 嚴格遞減 (例如取 $\alpha = 2$, 在 $t = 1, 2, 4$ 時 $r(t)$ 依序掉為 $2.0, 1.0, 0.5$), 稱為 **遞減失敗率 (Decreasing Failure Rate, DFR)**. 真實資料中心的作業耗時常呈重尾分佈: 大多數任務幾秒鐘就結束, 少數大象任務會跑上數小時. DFR 的統計直覺就是 **跑得越久的任務, 接下來預期還會跑更久** — 因此將老舊任務遷移到閒置節點通常是划算的, 因為它漫長的剩餘壽命足以均攤遷移成本!

## 5. Apache Spark 記憶體運算與 RDD Lineage 容錯重算

回到運算模型本身. MapReduce 透過"每個 Map/Reduce 步驟之間強制把結果寫入實體磁碟"換來了簡單的故障重跑機制. 但在機器學習 (如邏輯迴歸, 梯度下降, K-Means) 或圖演算法 (PageRank) 這類 **迭代式演算法 (Iterative Algorithms)** 中, 同一份資料需要反覆掃描數十甚至數百輪 (P205): 每一輪 MapReduce 都把資料從 HDFS 讀進來算一次, 再全部寫回 HDFS 複製三份, 90% 以上時間全消耗在磁碟 I/O 與網路序列化上!

**Apache Spark (Zaharia et al., 2012)** 以 **記憶體運算 (In-Memory Computing)** 與彈性的 **有向無環圖 (Directed Acyclic Graph, DAG)** 打破這道僵硬的磁碟壁壘.

### 5.1 RDD 抽象與惰性求值 (Lazy Execution)

Spark 的核心資料抽象是 **彈性分散式資料集 (Resilient Distributed Dataset, RDD)**: 一個 **不可變 (Immutable)**, 分區化 (Partitioned) 並散布於叢集各節點記憶體中的物件集合 (P206). 對 RDD 的操作嚴格劃分為兩大類, 以講義 P206 的經典錯誤日誌計數程式碼追蹤:

```scala
// 1. Transformation (Lazy — 只記錄血緣，不立刻計算)
val lines = sc.textFile("hdfs://...")
val errs  = lines.filter(_.startsWith("ERROR"))
// 2. Optimization (提示快取於記憶體供後續重用)
errs.cache()
// 3. Action (真正觸發 DAG 排程與執行)
errs.count()
```

- **轉換 (Transformations, 惰性 Lazy)**: 例如 `textFile()`, `filter()`, `map()`. 呼叫 `lines.filter(...)` 時, Spark 根本還沒讀任何一個 HDFS 位元組, 只是在 Driver 端輕量地登記"`errs` RDD 是由 `lines` RDD 經過 `filter` 衍生而來". 這種 **惰性求值** 讓引擎可以先看清整條運算鏈, 把多個相鄰轉換融合成單次記憶體掃描管線 (Pipelining), 避免產生無謂的中間物件.
- **動作 (Actions, 觸發計算)**: 例如 `count()`, `collect()`, `saveAsTextFile()`. 直到遇見 `errs.count()`, Spark 才把累積的 DAG 編譯成執行階段派發到各節點真正計算; 加上 `errs.cache()` 後, 如果接下來再對 `errs` 做第二, 第三次查詢, 就直接命中記憶體快取, 不再重讀 HDFS.

### 5.2 記憶體如何不靠三副本就容錯? RDD Lineage 容錯重算

這引出 Spark 最精妙的架構問題 (P207): HDFS 在硬碟上把資料複製 3 份來容錯; 但記憶體容量遠比硬碟昂貴, 而且跨網路同步複製 RAM 狀態的寫入開銷極高. 如果記憶體運算引擎不預先複製多份 RAM 副本, 當某台 Worker 突然當機並遺失記憶體裡的資料時, Spark 怎麼保證計算不毀掉?

答案就在 **血緣圖 (Lineage Graph)** (P207):

> Instead of replicating data, RDDs maintain their Lineage—a record of the deterministic Transformations used to build them from stable storage.

因為 RDD **不可變**, 且每個 Transformation 都是 **確定性 (Deterministic)** 的粗粒度資料轉換, 只要記下"如何從底層穩定儲存 (如 HDFS) 一步步算出這個 RDD 的配方", 就等於擁有了隨時重建任何遺失分區的能力!

用一個具體的 4 分區故障案例走完整個恢復流程: 假設一份 HDFS 日誌檔有 4 個分區 (`P0, P1, P2, P3`), 分別由 4 台 Worker 讀入並依序套用 `filter(_.startsWith("ERROR"))` 與 `map(_.toLowerCase)` 算出快取在 RAM 的 `Mapped RDD`:
1. 正常執行完畢後, 4 台 Worker 記憶體分別持有 `Mapped(P0)`, `Mapped(P1)`, `Mapped(P2)`, `Mapped(P3)`.
2. 突然間, 持有 `P1` 的 **Worker 2 當機**, `Mapped(P1)` 從記憶體中徹底蒸發.
3. Spark Driver 察覺 `P1` 遺失後, **不需要重跑整個作業, 也不必重新計算健康的 `P0, P2, P3`**! 它查閱 Lineage 圖, 發現 `Mapped(P1)` 只依賴 `Filtered(P1)`, 而 `Filtered(P1)` 只依賴穩定存放在 HDFS 的 `HDFS(P1)`.
4. Driver 立刻將一個恢復任務派發給存活節點 (例如 Worker 3), 只針對 `P1` 單獨重演 `HDFS(P1) -> filter -> map`, 瞬間重建出與故障前完全一模一樣的 `Mapped(P1)`!

![Spark RDD Lineage 血緣圖容錯重算 (成大講義 P207)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-spark-lineage.png)

圖 7.9 - Spark RDD Lineage Graph: 紀錄從 HDFS 出發的確定性轉換 (`filter() -> map()`), 單一分區遺失時只需沿血緣局部重算該分區 (成大講義 P207).

### 5.3 Narrow Dependencies vs Wide Dependencies: 決定重算代價與 Stage 切分

Lineage 重算是不是永遠都只要重算一個父分區? 不一定! 這取決於父子 RDD 之間的 **相依關係型態** (P208):

![Spark Narrow Dependencies 與 Wide Dependencies 分區相依比較 (成大講義 P208)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-spark-narrow-wide.png)

圖 7.10 - Narrow vs Wide Dependencies: 窄相依一對一單機管線化且重算成本極低; 寬相依多對多交錯觸發網路 Shuffle 並成為 DAG 切分 Stages 的邊界 (成大講義 P208).

| 比較面向 | Narrow Dependencies (窄相依) | Wide Dependencies (寬相依) |
| --- | --- | --- |
| 分區對應規則 | 每個父分區最多只被 **一個** 子分區使用 | 每個父分區會被 **多個** 子分區共同使用 |
| 典型運算子 | `map`, `filter`, `union` | `groupByKey`, `reduceByKey`, `join` |
| 執行與排程 | 同一節點記憶體內連續 **管線化 (Pipeline)** 執行, 無須網路搬運 | 必須執行跨網路 **Shuffle**, Spark `DAGScheduler` 在此處把 DAG 切分為不同 **Stages** |
| 失敗時的 Lineage 重算代價 | **極低**: 子分區 `P1` 遺失只需獨立重算對應單一父分區 `P1` | **較高**: 若上游 Shuffle 中間檔遺失, 單一子分區可能連帶迫使多個甚至全部父分區重算! 因此 Spark 實務會在寬相依邊界保留 Map 端 Shuffle 檔, 並在極長血緣鏈 (如百輪迭代) 搭配顯式 `checkpoint()` 寫入 HDFS 截斷血緣 |

### 5.4 Spark on YARN 端到端執行架構

將本章四個大數據元件拼成一張完整拼圖 (P209):
1. **Driver Node** 運行使用者的 `SparkContext`, 由 `DAGScheduler` 依寬相依將 RDD Lineage 切分為 Stages, 再交由 `TaskScheduler` 拆解為 Tasks; Driver 同時向 **HDFS** 查詢區塊位置以爭取 Data Locality.
2. Driver 向 **YARN ResourceManager** 協商啟動 ApplicationMaster 並申請工作 Containers.
3. 各工作節點 (**NodeManager**) 在分配到的 Container 內啟動 **Spark Executor**, 負責實際執行 Tasks, 管理記憶體 Cache 並直接與 HDFS 讀寫資料.

![Apache Spark on YARN 執行架構與資料流 (成大講義 P209)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-spark-yarn-flow.png)

圖 7.11 - Spark on YARN 端到端執行流: Driver 向 HDFS 查區塊位置並向 YARN RM 申請 Containers, 由各節點 Executor 執行 Tasks 與快取 RDD (成大講義 P209).

## 6. 銜接下一章: 從有限批次走向無限即時串流

本章從 HDFS 到 MapReduce, YARN 再到 Spark, 處理的都是已經落盤的 **有限靜態資料集 (Batch Processing)**. 但現代系統還需要對源源不絕的交易事件, 點擊流與感測器訊號在毫秒內即時反應. [Chapter 08](08-kafka-stream-processing.md) 將進入分散式串流架構 **Apache Kafka**, 剖析它如何串連順序追加日誌, OS Page Cache, `sendfile()` 零拷貝與 Changelog 狀態還原, 承載每秒數百萬筆的無界即時資料流.

## 7. 英文選擇題與逐項解析

### Q1 — HDFS NameNode Small File Problem

Why does storing millions of 10 KB files exhaust an HDFS cluster even when DataNodes still have hundreds of terabytes of free disk space?

- A. HDFS cannot store any file smaller than 128 MB on DataNode disks.
- B. The NameNode stores the entire filesystem namespace and block metadata in physical RAM without demand paging, so millions of tiny files create millions of metadata objects (roughly 150 bytes each) and exhaust NameNode memory.
- C. DataNodes stop sending heartbeats whenever files are smaller than 1 MB.
- D. HDFS automatically sets the replication factor of small files to 100 instead of 3.

**答案: B.** A: 小於一個區塊大小仍可正常存入 HDFS, 在硬碟上僅佔實際 10 KB 空間. B: NameNode 全量中繼資料常駐實體 RAM, 大量小檔案迅速撐爆 NameNode 記憶體成為整個叢集的容量瓶頸. C: Heartbeat 與檔案大小無關. D: 預設複製因子一律為 3.

### Q2 — Spark RDD Lineage fault tolerance

How does Apache Spark recover a lost in-memory RDD partition after a worker node crashes without keeping full replicated copies of every RDD in cluster RAM?

- A. By re-running the entire application across all healthy partitions from scratch.
- B. By consulting the RDD's Lineage graph of deterministic transformations and recomputing only the lost partition from surviving ancestor partitions or stable storage (e.g., HDFS).
- C. By continuously mirroring JVM heap pages across racks via synchronous 2PC.
- D. By ignoring the lost partition and returning approximate counts.

**答案: B.** A: 不必重算未受影響的健康分區. B: 憑藉 RDD 不可變性與確定性轉換血緣, 單純重建遺失分區即可無損復原. C: 跨機同步複製記憶體正是 Spark 刻意避開的巨額開銷. D: 不能犧牲計算正確性.

### Q3 — Narrow vs Wide dependencies in Spark

Which statement correctly contrasts Narrow Dependencies and Wide Dependencies in Apache Spark?

- A. `groupByKey` is a Narrow Dependency that runs in a single-node pipeline with zero network traffic.
- B. `map` and `filter` are Narrow Dependencies (each parent partition feeds at most one child partition, enabling pipelining and cheap single-partition recomputation), whereas `groupByKey` is a Wide Dependency requiring a network shuffle that splits the DAG into stages.
- C. Wide Dependencies never trigger network shuffles, while Narrow Dependencies always flush to HDFS.
- D. Both dependency types disable lazy execution and force immediate evaluation.

**答案: B.** A: `groupByKey` 屬寬相依, 須跨節點網路 Shuffle. B: 精確區分窄/寬相依在管線執行, Stage 切分與 Lineage 故障重算上的差異. C: 敘述完全顛倒. D: 兩者皆為惰性 Transformations, 須遇見 Action 才觸發執行.

### Q4 — Dominant Resource Fairness (DRF)

A YARN cluster has `18 CPUs` and `36 GB RAM`. Job 1 requires `(2 CPUs, 8 GB)` per task, and Job 2 requires `(6 CPUs, 2 GB)` per task. Under DRF, what is each job's dominant resource and balanced allocation?

- A. Both jobs are CPU-dominant; each receives 2 tasks.
- B. Job 1 is RAM-dominant (`2/9` per task) and Job 2 is CPU-dominant (`1/3` per task); giving 3 tasks to Job 1 and 2 tasks to Job 2 equalizes both dominant shares at `2/3` (`66.7%`).
- C. Job 1 is CPU-dominant and receives 9 tasks while Job 2 receives 0 tasks.
- D. DRF ignores RAM and splits the 18 CPUs equally (9 CPUs per job).

**答案: B.** A: Job 1 單任務 CPU 佔 `2/18 = 1/9`, RAM 佔 `8/36 = 2/9`, 主導資源為 RAM. B: 3 個 Job 1 任務耗 `24/36 = 2/3` RAM, 2 個 Job 2 任務耗 `12/18 = 2/3` CPU, 總耗用 `(18 CPUs, 28 GB)` 合法且主導份額精確相等. C: 違反公平性且 `9 x 8 = 72 GB` 超出總記憶體. D: DRF 正是為解決多維資源公平而設計.

### Q5 — HDFS rack-aware placement and MapReduce Combiner

Why does HDFS default 3-replica placement put Replica 2 and Replica 3 on different nodes in the SAME remote rack rather than on two distinct remote racks?

- A. To tolerate a single-rack failure while incurring only one cross-rack transfer during pipelined writes.
- B. Because HDFS clusters cannot contain more than two racks.
- C. Because Replica 3 is stored exclusively inside NameNode RAM.
- D. Because Data Pipelining cannot traverse network switches.

**答案: A.** A: Replica 1 在本地機架, Replica 2 與 3 在遠端同機架的不同節點, 兼顧單機架容錯與節省第二次跨機架寫入頻寬. B: HDFS 支援數十至數百機架. C: NameNode 不存實際資料區塊. D: Pipeline 正是跨機架與節點串流轉發.

## 8. 來源與投影片對照

| 講義 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P183–P188 | HDD 物理瓶頸, 傳統配置與 UFS Inode | 直接與一/二/三層間接指標比較表 |
| P189–P193 | HDFS 架構, 機架感知放置與 NameNode 小檔案瓶頸 | 圖 7.1, $100{,}000$ 小檔/時一年耗 $\approx 130\text{ GB}$ vs 合併大檔 $10.5\text{ MB}$ |
| P194–P198 | MapReduce, WordCount, Combiner 與 Shuffle-Sort | 圖 7.2, `good bad`/`bad`, 平均不可直接作 Combiner 反例, $\mathrm{hash}(k)\bmod R$ |
| P199–P204 | YARN 解耦, Capacity/Fair, DRF 與排程風險率 | 圖 7.3, 冪等性反例, $\langle 18, 36\rangle$ 漸進 DRF 推導, Exponential vs Pareto DFR |
| P205–P210 | Spark RDD, Lazy Execution, Lineage 與 Narrow/Wide | 圖 7.4–7.5, 4 分區崩潰局部重算 `P1`, Stage 切分與 Spark on YARN |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P183–P210. 備註: 抽取 P205, P207, P208 時出現 PDF 裝飾 XObject 缺失警告, 經逐頁渲染核對確認所有正文, Lineage 圖與 Narrow/Wide 相依圖皆完整無缺.
- 經典論文背景: Ghemawat et al. (2003) GFS 與 Shvachko et al. (2010) HDFS; Dean & Ghemawat (2004) MapReduce; Vavilapalli et al. (2013) Apache YARN; Ghodsi et al. (2011) DRF; Zaharia et al. (2012) Spark RDDs.

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的 NameNode 小檔案記憶體計算, DRF 平衡解, Exponential/Pareto 風險率與 Spark RDD Lineage 局部重算模擬.
