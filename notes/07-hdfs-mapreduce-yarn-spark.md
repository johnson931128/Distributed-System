# Chapter 07 - 大數據儲存與運算堆疊 (HDFS, MapReduce, YARN & Spark)

本章對應成大講義 `reference/整包.pdf` P183-P210 (跳過封面與課程大綱 P183-P185, 依序對應 P186-P210). 承接 [Chapter 06](06-leveldb-hbase.md) 結尾留下的工程問題: HBase RegionServer 將不可變的 HFile 與 HLog 交給底層分散式檔案系統保存, 這套大數據基礎設施究竟如何在上萬台商用伺服器上儲存 PB 級檔案, 執行平行批次運算, 管理多租戶資源, 並進一步演化成記憶體運算引擎? 我們從單機硬碟的物理限制出發, 一路推演到 HDFS, MapReduce, YARN 與 Apache Spark.

---

## 1. 單機硬碟物理極限與檔案系統配置演進 (P186-P188)

要看懂大數據儲存與運算堆疊的每一項設計決定, 必須先回到傳統機械硬碟的物理限制, 以及單機作業系統如何把邏輯檔案對應到實體磁碟區塊.

### 1.1 硬碟物理瓶頸: 為什麼隨機讀寫會毀掉吞吐量? (P186)

傳統 **硬碟 (HDD)** 本質上是受限於機械物理運動的一維儲存裝置, 存取延遲與吞吐量由三個核心因素決定:

> **HDD (Hard Disk Drive, 傳統機械硬碟)**: 透過高速旋轉的磁性碟片與機械移動的讀寫頭存取資料的儲存裝置. 大規模資料中心因單位容量成本優勢仍大量使用 HDD, 因此大數據檔案系統必須針對它的機械特性最佳化.

- **尋道時間 (Seek Time)**: 機械讀寫頭移動到目標磁軌 (Track) 所需的時間, 約落在 $O(10^{-3})$ 秒 (毫秒) 等級.
- **旋轉延遲 (Rotation Time)**: 磁頭就位後, 等待目標磁區旋轉到讀寫頭正下方的時間, 取決於硬碟轉速 (RPM).
- **連續頻寬 (Bandwidth)**: 磁頭就定位後, 沿磁軌連續讀寫的最高傳輸率約為 $100\text{ MB/s}$ 等級.

> **Sequential I/O vs Random I/O (順序讀寫 vs 隨機讀寫)**: Sequential I/O 沿著連續區塊一次讀取大量資料, 只需很少次的磁頭定位; Random I/O 則在磁碟各處反覆跳躍, 每次存取都必須重新支付尋道與旋轉延遲.

**為何隨機讀寫會讓吞吐量崩跌?** 用一個具體的耗時估算比較兩者差距:

1. **順序讀取** $100\text{ MB}$ 資料: 磁頭只需尋道一次 (約 $10\text{ ms}$), 接著以 $100\text{ MB/s}$ 連續串流讀完, 總耗時約 $1.01\text{ 秒}$.
2. **隨機讀取** $100\text{ MB}$ 資料 (假設切成 $25{,}600$ 個零散的 $4\text{ KB}$ 區塊): 若每次隨機讀取平均耗費 $10\text{ ms}$ 的尋道與旋轉延遲, 光是機械移動就要花掉 $25{,}600 \times 0.01 = 256\text{ 秒}$, 實際有效頻寬跌破 $0.4\text{ MB/s}$, 慢了超過 $250$ 倍!

這項物理現實貫穿了整個大數據生態系: 無論是 [Chapter 06](06-leveldb-hbase.md) 的 LSM-Tree, 本章 HDFS 的大區塊設計, 還是 MapReduce 的串流掃描, 核心目標都是把隨機 I/O 轉換為極大化頻寬的 **順序 I/O**.

### 1.2 傳統檔案配置方式與 Unix Inode 多層索引 (P187-P188)

單機作業系統要把一個邏輯檔案對應到磁碟上的實體區塊, 歷經三種經典配置方式 (P187):

> **External Fragmentation (外部碎裂)**: 檔案反覆建立與刪除後, 磁碟上雖然還有足夠的剩餘總空間, 卻被切碎成許多彼此不相鄰的小空洞, 導致無法替新檔案配置一整段連續空間.

> **FAT (File Allocation Table, 檔案配置表)**: 常見於早期個人電腦與隨身碟的鏈結串列式檔案配置表, 每個磁碟區塊都記錄下一個區塊的編號指標.

| 配置方式 | 運作機制 | 優點 | 缺陷 |
| --- | --- | --- | --- |
| 連續配置 (Contiguous Allocation) | 檔案佔用磁碟上一整段連續區塊 | 順序讀取速度最快 | 檔案反覆建立與刪除後產生嚴重外部碎裂 (External Fragmentation) |
| 鏈結串列 (Linked List, 如 FAT) | 每個區塊內存指向下一個區塊的指標 | 徹底消除外部碎裂 | 隨機存取需沿指標走 $O(N)$ 步; 中途一個指標損毀就遺失後半檔案 |
| 索引配置 (Indexed Allocation) | 替每個檔案建一個中央索引區塊 (Inode) 存所有資料區塊指標 | 快速隨機存取且無外部碎裂 | 需維護多層索引區塊空間 |

在 **Unix 檔案系統 (UFS)** 中, 這個集中儲存檔案中繼資料 (時間戳, 擁有者, 權限) 與資料區塊指標的結構稱為 **Inode** 或 **FCB** (P188):

> **UFS (Unix File System) 與 Inode / FCB (File Control Block, 檔案控制區塊)**: 單機作業系統用來描述單一檔案的元資料結構. 每個檔案對應一個 Inode, 記錄屬性以及指向實際資料區塊的指標.

為了同時讓 "小檔案查詢極快" 又能 "容納 TB 級巨型檔案", UFS Inode 採用分層指標設計:

1. **直接指標 (Direct Blocks)**: 直接指向檔案前幾個資料區塊, 存取數 KB 的小檔案只需讀一次資料區塊, 不必經過任何額外索引層.
2. **單層間接指標 (Single Indirect)**: 指向一個裝滿區塊指標的索引區塊, 將檔案容量延伸到 MB 級.
3. **雙層間接指標 (Double Indirect)**: 索引區塊再指向第二層索引區塊 ("索引的索引"), 容量延伸至 GB 級.
4. **三層間接指標 (Triple Indirect)**: 三層索引樹 ("索引的索引的索引"), 容量延伸至 TB 級.

![Unix File System (UFS) Inode 直接與三層間接索引結構 (成大講義 P188)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-ufs-inode.png)

圖 7.1 - UFS Inode 多層指標結構: 以 Direct Blocks 加速小檔, 再透過一/二/三層間接指標延伸至 TB 級大檔 (成大講義 P188).

舉一個具體的容量換算幫助理解 (假設每個磁碟區塊 $4\text{ KB}$, 每個區塊指標佔 $4\text{ bytes}$, 一個索引區塊就能容納 $4{,}096 / 4 = 1{,}024$ 個指標):
- 單層間接可指向 $1{,}024$ 個區塊 $= 4\text{ MB}$.
- 雙層間接可指向 $1{,}024^2 \approx 10^6$ 個區塊 $= 4\text{ GB}$.
- 三層間接可指向 $1{,}024^3 \approx 10^9$ 個區塊 $= 4\text{ TB}$.

結果是無論檔案多大, 作業系統在 **最多三層間接磁碟查找** 內就能定位到任意偏移量的區塊. 這個 "每個檔案由一個 Inode 中繼資料物件代表" 的設計思想, 馬上就會在分散式版本 HDFS 裡引爆一個著名的記憶體瓶頸.

---

## 2. HDFS 架構, 機架感知放置與 NameNode 小檔案記憶體瓶頸 (P189-P193)

當資料量膨脹到單台機器裝不下時, **HDFS** 透過把檔案切成大區塊分散到多台商用機器, 建構出可橫向擴展至 $10{,}000$ 台節點的分散式檔案系統 (設計靈感源自 Google File System, Ghemawat et al. 2003).

> **HDFS (Apache Hadoop Distributed File System)**: 建構於宿主作業系統檔案系統之上的 **使用者空間檔案系統 (User-Level File System)**, 透過 **JVM (Java Virtual Machine)** 運作. 它不取代 Linux 的 ext4/XFS, 而是把底層多台伺服器的本機檔案系統整合為統一的分散式命名空間.

### 2.1 控制面與資料面分離: NameNode, DataNode 與 Data Pipelining

HDFS 將 "查詢檔案位置 (控制面)" 與 "傳輸實際位元組 (資料面)" 徹底拆開, 避免主控節點成為資料傳輸瓶頸 (P189-P191):

> **NameNode (Master)**: 全叢集的唯一命名空間管理者. 它維護目錄樹, 記錄每個檔案被切分成哪些 **區塊 (Blocks)** (實務常見預設 $128\text{ MB}$), 以及每個區塊目前存放在哪幾台 DataNode 上. 為了提供極低延遲查詢, NameNode 將 **全部中繼資料常駐主記憶體 (RAM)**.

> **DataNode (Worker)**: 實際將檔案區塊儲存在本機硬碟, 並直接與用戶端讀寫資料的工作節點. DataNode 定期向 NameNode 送出 **心跳 (Heartbeats)** 證明自己存活, 並送出 **區塊報告 (Block Reports)** 回報本機持有哪些區塊與健康狀態.

![HDFS 控制面 NameNode 與資料面 DataNode 架構 (成大講義 P189)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-hdfs-architecture.png)

圖 7.2 - HDFS 架構: NameNode 將全量中繼資料常駐 RAM 處理中繼資料查詢, Client 則直接與 DataNode 傳輸大型資料區塊 (成大講義 P189).

#### 用戶端類 POSIX API (P190)

為了讓開發者容易上手, HDFS 提供類似標準 **POSIX** 檔案系統的操作介面:

> **POSIX (Portable Operating System Interface)**: Unix/Linux 作業系統定義的標準檔案與系統呼叫介面規範. HDFS 提供風格相近的 API, 但為了極大化順序吞吐量, 它專為 "一次寫入, 多次大量串流讀取 (Write-Once, Read-Many)" 優化, 不支援對既有檔案任意偏移量做隨機覆寫.

- **檔案建立與開啟**: `open(name, mode)` 開啟既有檔案, `creat(name, mode)` 建立新檔案, `close(filedes)` 關閉檔案.
- **資料傳輸**: `read(filedes, buffer, n)` 讀入 $n$ 位元組至緩衝區, `write(filedes, buffer, n)` 將緩衝區寫入檔案.
- **中繼資料與導航**: `lseek(filedes, offset, whence)` 移動讀寫指標, `stat(name, buffer)` 取得檔案屬性, `unlink(name)` 從目錄結構移除檔名.

#### 資料寫入管線 Data Pipelining (P191)

當用戶端要寫入一個需要保存 $3$ 份副本的大區塊時, 如果用戶端自己把整份 $128\text{ MB}$ 區塊對外傳送三次, 用戶端的網路出口頻寬立刻成為瓶頸. HDFS 採用 **資料管線 (Data Pipelining)** 解決這個問題:

> **Data Pipelining (資料管線)**: 將資料區塊切分成一連串小封包 (Packets), 讓多個 DataNode 串接成一條輸送管線, 邊接收邊轉發給下一台節點, 讓整條鏈路的網路頻寬並行運作.

完整寫入步驟如下:

1. **取得寫入管線清單**: 用戶端呼叫 NameNode 建立新區塊, NameNode 依據機架感知策略選出 3 台目標 DataNode (例如 `Node A -> Node C -> Node D`) 回傳給用戶端.
2. **串流寫入第一台**: 用戶端將區塊切成小封包, 只傳送 **一份** 給第一台 `Node A`.
3. **邊收邊轉發**: `Node A` 收到封包後, 一邊寫入本機磁碟, 一邊立刻透過網路轉發給第二台 `Node C`; `Node C` 同樣邊存邊轉發給第三台 `Node D`.
4. **反向確認完成**: `Node D` 寫入確認後把 ACK 依序回傳給 `Node C`, `Node A`, 最後回到用戶端. 整個過程中用戶端只需消耗 $1\times$ 上行頻寬即可完成 $3$ 份副本寫入.

### 2.2 機架感知副本放置策略 (P192)

普通商用硬碟隨時會壞, 整個機架的電源或 **頂端交換器 (ToR Switch)** 也可能同時故障.

> **Replication Factor (複製因子) 與 Rack-Aware Placement (機架感知放置)**: Replication Factor 指每個區塊保存的副本總數 (HDFS 預設為 $3$); Rack-Aware Placement 則讓 NameNode 在挑選 DataNode 時納入實體機架拓樸, 避免所有副本全擠在同一個會同時斷電的機架上.

> **ToR Switch (Top-of-Rack Switch, 機架頂端交換器)**: 連接同一機架內所有伺服器的網路交換器. 同機架內通訊只經過 ToR Switch, 頻寬充裕且便宜; 跨機架通訊則必須經過上層核心交換器 (Core Switch), 頻寬相對昂貴且容易擁塞.

HDFS 預設三副本 ($R = 3$) 的放置步驟如下:

1. **Replica 1**: 放在用戶端所在的本地 DataNode (若用戶端不在叢集內, 則隨機挑選一台節點).
2. **Replica 2**: 放在 **另一個不同的遠端機架 (Remote Rack)** 的某台節點, 確保即使整個本地機架斷電或 ToR Switch 故障, 資料依然安全存活.
3. **Replica 3**: 放在 **與 Replica 2 同一個遠端機架的另一台節點**.

**為什麼不把三份副本分散在三個不同機架?** 因為核心交換器的跨機架頻寬最昂貴! 把第 2 與第 3 份放在同一遠端機架的不同機器上, Data Pipelining 寫入時只需 **跨機架傳輸一次** (`Node A -> Node C`), 最後一段 (`Node C -> Node D`) 留在遠端機架內部完成. 這個折衷同時兼顧了 "容忍任意單一機架或任意兩台節點故障" 與 "將跨機架寫入流量減半".

![HDFS 機架感知三副本放置策略 (成大講義 P192)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-hdfs-block-placement.png)

圖 7.3 - HDFS 預設三副本機架感知放置與 Data Pipelining: Replica 1 在本地機架, Replica 2 與 3 在同一遠端機架的不同節點以節省跨機架頻寬 (成大講義 P192).

### 2.3 NameNode 瓶頸: 小檔案問題 (P193)

把整個命名空間常駐 RAM 換來了極快的查詢速度, 但也埋下了 HDFS 最著名的架構限制 - **小檔案問題 (The Small File Problem)**:

> Because HDFS stores all metadata in RAM without demand paging, system capacity is strictly limited by the NameNode's physical memory.

> **Demand Paging (需求分頁)**: 作業系統在記憶體不足時, 把不常用的記憶體頁面換出 (Swap) 到磁碟, 需要時再讀回 RAM 的機制. NameNode 為了避免中繼資料查詢因磁碟換頁而延遲飆升, 刻意不做需求分頁, 因此叢集的檔案總數上限被單台 NameNode 的實體 RAM 死死卡住.

#### 講義原例精算與大檔合併對照

在 NameNode 的 RAM 中, 每一個檔案, 目錄或區塊都對應一個 Inode / 中繼資料物件, 約佔用 $150\text{ bytes}$ (P193). 假設一座工廠的感測器每小時產生 $100{,}000$ 個僅 $10\text{ KB}$ 的微小日誌檔, 逐步計算一年下來的記憶體消耗:

1. **每小時新增中繼資料 RAM 消耗** (依講義單 Inode 物件下界估算):

$$
100{,}000 \times 150\text{ bytes} = 15{,}000{,}000\text{ bytes} = 15\text{ MB/hour}
$$

2. **一年總小時數**: $365 \times 24 = 8{,}760\text{ hours}$.
3. **一年累計消耗 NameNode RAM**:

$$
15\text{ MB/hour} \times 8{,}760\text{ hours} = 131{,}400\text{ MB} \approx 131.4\text{ GB} \approx 130\text{ GB}
$$

4. **對照實際資料總量**: $100{,}000 \times 10\text{ KB} \times 8{,}760 \approx 8.76\text{ TB}$.

在一個動輒數百 TB 到 PB 級的 HDFS 叢集裡, $8.76\text{ TB}$ 的資料連磁碟總容量的零頭都不到, 光是空殼般的中繼資料就已經把一台配備 $128\text{ GB}$ RAM 的 NameNode 直接撐爆!

**對照組實驗: 如果先合併成大檔再存入 HDFS 會怎樣?** 假設這家工廠先把這 $8.76\text{ TB}$ 的小日誌打包成 $1{,}000$ 個各 $8.76\text{ GB}$ 的大檔 (使用標準 $128\text{ MB}$ Block):

1. **檔案 Inode 數**: 僅 $1{,}000$ 個.
2. **區塊數**: 每個 $8.76\text{ GB}$ 檔案切成 $\lceil 8{,}760 / 128 \rceil = 69$ 個 Blocks, 全體共約 $69{,}000$ 個 Blocks.
3. **NameNode RAM 總開銷**: 全部物件共 $1{,}000 + 69{,}000 = 70{,}000$ 個, 總記憶體消耗僅 $70{,}000 \times 150\text{ bytes} \approx 10.5\text{ MB}$! 同樣的 $8.76\text{ TB}$ 資料, NameNode 記憶體開銷從超過 $130\text{ GB}$ 驟降到 $10.5\text{ MB}$, 差距超過 **一萬兩千倍**.

從工程實務補充兩個關鍵細節:

- **真實記憶體耗用更高**: 上述 $150\text{ bytes}$ 僅是單一物件下界. 在 NameNode 的 **JVM Heap** 中, 每個非空小檔案會同時佔用 1 個 File Inode 物件 (約 $150\text{ B}$), 1 個 Block 物件 (約 $150\text{ B}$) 以及 3 份副本的位置映射, 真實消耗常達兩倍以上.
- **運算端排程災難與解法**: 大量小檔案還會讓後續的 MapReduce 或 Spark 替每個小檔啟動獨立的 Map Task, 使排程與 JVM 啟動開銷遠大於真正的資料計算時間. 因此實務上會在上傳 HDFS 前將小檔案合併成專門的容器格式:

> **Parquet / ORC / SequenceFile / HAR**: 常見的大數據大檔合併格式. Parquet 與 ORC 是高效壓縮的欄式儲存格式 (Columnar Format), 適合分析查詢; SequenceFile 是 Hadoop 原生的鍵值二進位打包檔; HAR (Hadoop Archive) 則把大量小檔案封裝成單一大檔以減少 NameNode Inode 數量.

---

## 3. MapReduce 批次計算框架與 Classic Hadoop 1.0 (P194-P198)

資料穩妥存入 HDFS 之後, 下一個問題是: 如何讓數千台普通伺服器平行分析這幾百 TB 的資料? 以下嚴格依講義 P194-P198 順序, 從平行運算模型一路追蹤到 Mapper 與 Reducer 的內部管線.

### 3.1 平行運算典範與 MapReduce WordCount 原例 (P194-P195)

在 MapReduce 誕生之前, 分散式與平行程式設計主要仰賴兩種低階模型 (P194):

> **Shared Memory (SM, 共享記憶體)**: 程式模組透過讀寫同一塊全域記憶體空間溝通. 編寫直覺但極易發生競爭條件 (Race Conditions), 必須維護繁瑣的鎖定 (Locking), 且難以橫向擴展到上千台獨立機器.

> **Message Passing (MP, 訊息傳遞, 如 MPI)**: 各節點透過顯式的 `send` 與 `receive` 網路指令交換資料. 雖然容易跨機擴展, 但開發者必須親手撰寫複雜的非同步事件處理, 網路重傳與節點崩潰恢復邏輯.

**MapReduce (Dean & Ghemawat, 2004)** 的突破在於把資料切分, 網路搬運, 排序分組與失敗重跑全部收歸框架自動管理, 採用主從 (Master-Slave) 架構, 讓開發者只需專注撰寫兩個純函式: `map(key, value)` 與 `reduce(key, values)`.

> **Input Split (輸入分片)**: MapReduce 交給單一 Map Task 處理的邏輯資料切塊, 通常預設對應一個 HDFS Block (例如 $128\text{ MB}$), 使每個分片能由單一任務獨立掃描.

以講義 P195 的經典 **WordCount** 範例 (`Doc 1: "good bad"`, `Doc 2: "bad"`) 逐步追蹤資料如何流過兩個函式:

```python
def map(key, value):
    # key: 文件名稱 (doc name)
    # value: 文件內文 (text)
    for w in value.split():
        emit(w, 1)

def reduce(key, values):
    # key: 單字 (word)
    # values: 該單字所有出現次數清單 (counts)
    res = 0
    for v in values:
        res += v
    emit(key, res)
```

完整資料轉換步驟:

1. **Input Splits (輸入分片)**: 兩份文件 `Doc 1: "good bad"` 與 `Doc 2: "bad"` 各自成為一個分片, 分別指派給兩個 Map Task.
2. **Mapping (映射)**: 第一個 Map Task 輸出 `(good, 1)` 與 `(bad, 1)`; 第二個 Map Task 輸出 `(bad, 1)`.
3. **Shuffle & Sort (跨網路搬運與按鍵分組)**: 框架自動把相同單字的鍵值對送往同一台 Reducer 並依鍵聚合, 形成 `good -> [1]` 與 `bad -> [1, 1]`.
4. **Reducing (歸約輸出)**: 兩個 Reduce Task 分別加總計數, 最終輸出 `(good, 1)` 與 `(bad, 2)`.

![MapReduce WordCount 完整資料流與虛擬碼 (成大講義 P195)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-mapreduce-wordcount.png)

圖 7.4 - MapReduce WordCount 原例: 從 `Doc 1: "good bad"` 與 `Doc 2: "bad"` 經 Map, Shuffle & Sort 彙整至 Reduce 輸出 (成大講義 P195).

### 3.2 Classic Hadoop 1.0 架構與 Data Locality (P196)

把 WordCount 放大到幾百 TB 時, 如果把幾百 TB 的原始資料從儲存節點透過網路拉到另一批運算節點, 叢集交換器立刻塞爆. **Classic Hadoop 1.0** 將儲存節點與運算節點疊合在同一批實體機器上, 實踐 **資料局部性 (Data Locality)**:

> **JobTracker 與 TaskTracker**: Classic Hadoop 1.0 的主從運算元件. 主節點上的 JobTracker 統籌全叢集資源排程與作業監控; 各工作節點上的 TaskTracker 與 HDFS DataNode 共存於同一台實體機器, 負責實際執行 Map/Reduce 任務.

> **Data Locality (資料局部性)**: "移動計算而非移動資料" 的排程原則. 程式碼只有幾 MB, 資料卻有數百 TB, 因此盡可能把 Map Task 派往目標 HDFS 區塊所在的同一台實體機器進行本地磁碟讀取.

Classic Hadoop 1.0 的執行步驟如下 (P196):

1. **Client 提交作業**: 用戶端將 MapReduce 作業提交給 Master Node 上的 `JobTracker`.
2. **查詢區塊位置**: `JobTracker` 向 `NameNode` 查詢輸入檔案的各個 HDFS 區塊分別存放在哪些 `DataNode` 上.
3. **依據 Data Locality 派發任務**: `JobTracker` 優先把 Map Task 派發給持有該區塊的 **同一台 Worker Node** 上的 `TaskTracker` (如圖 7.5 的 Worker Node 1 直接讀取本機 HDFS Blk).
4. **執行 Reduce 任務**: Map 階段產生中間資料後, `JobTracker` 派發 Reduce Task 至其他工作節點 (如 Worker Node 2) 拉取中間結果並產出最終輸出.

![Classic Hadoop 1.0 JobTracker/TaskTracker 與 Data Locality 架構 (成大講義 P196)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-hadoop1-locality.png)

圖 7.5 - Classic Hadoop 1.0 架構: JobTracker 依據 NameNode 資訊將 Map Task 派發至 HDFS 區塊所在的同一台節點以實踐 Data Locality (成大講義 P196).

這張架構圖也直接暴露了 **MR 1.0 的致命瓶頸**: 單一 `JobTracker` 同時包辦 "全叢集資源排程" 與 "所有作業內部成千上萬個任務的執行監控與重試", 當叢集規模突破數千節點時, 單體主控節點迅速耗盡 CPU 與 RAM. 這個瓶頸將直接催生第 4 節的 Apache YARN.

### 3.3 Mapper 端細部管線: Combiner 與 Partitioner (P197)

深入觀察單一 Mapper 內部, `map()` 產生 `(key, value)` 後並不會直接丟上網路, 而是先經過 **Combiner** 與 **Partitioner** 兩道關鍵處理, 並寫入本地磁碟:

> **Combiner (本地預聚合器)**: 在 Mapper 本地端先執行一次類似 Reduce 的迷你聚合, 減少必須跨網路傳輸的重複鍵值對數量.

> **Partitioner (分區器)**: 決定每個鍵應該路由到 $R$ 位 Reducer 中的哪一位, 確保所有相同鍵的資料必定匯聚到同一台 Reducer.

> **Local File System (本地檔案系統)**: 工作節點本機硬碟上的普通作業系統檔案系統 (例如 Linux ext4/XFS), 與跨機三副本的 HDFS 相對.

Mapper 端的執行步驟如下:

1. **Map 輸出鍵值對**: `map()` 讀取輸入分片, 逐筆輸出 `(key, value)`.
2. **Combiner 本地預聚合**: 如果單一文件出現一萬次 `"the"`, 直接透過網路傳送一萬對 `(the, 1)` 會浪費大量頻寬. Combiner 先在 Mapper 本地把多筆 `(the, 1)` 合併為 `(the, 2)` 甚至 `(the, 10000)`.
   - **重要數學限制 (Combiner 陷阱)**: Combiner **只能套用在同時滿足結合律與交換律的運算上**! 加總 (`sum`) 與取最大值 (`max`) 可以安全使用, 但 **算術平均 (`avg`) 絕不能直接把平均函式當成 Combiner**. 舉一個反例: 假設 Mapper 1 看到 `[2, 4]` (局部平均 $3$), Mapper 2 看到 `[6]` (局部平均 $6$). 若直接把兩個局部平均送給 Reducer 再取平均, 會算出 $(3 + 6) / 2 = 4.5$, 但真實全域平均應為 $(2 + 4 + 6) / 3 = 4$! 正確做法是讓 Combiner 改傳 `(sum, count)` 二元組 (即 `(6, 2)` 與 `(6, 1)`), 最後由 Reducer 算 $(6+6)/(2+1) = 4$.
3. **Partitioner 分區路由**: 預設使用雜湊取餘函式 $\text{partition} = \mathrm{hash}(\text{key}) \bmod R$ (其中 $R$ 為 Reduce Task 總數) 決定目標 Reducer 編號. 只要雜湊函式確定, 來自全叢集不同 Mapper 的相同 `key` 都保證落入同一個分區編號.
4. **寫入 Local File System (而非 HDFS)**: Mapper 把分好區的中間檔案暫存在本機硬碟, **絕不寫入 HDFS**. 因為中間結果屬短暫過渡檔, 寫進 HDFS 複製三份太浪費網路與磁碟; 萬一該台 Mapper 在 Shuffle 完成前當機, 框架只需重跑該 Map Task 重新計算即可.

![Mapper 端 Combiner 預聚合與 Partitioner 分區落入本地檔案系統 (成大講義 P197)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-mapper-combiner-partitioner.png)

圖 7.6 - Mapper 端細部管線: Combiner 本地預聚合減少網路流量, Partitioner 以 `hash(key) mod R` 分區並暫存於 Local File System 而非 HDFS (成大講義 P197).

### 3.4 Reducer 端細部管線: Shuffle, Sort 與 Reduce (P198)

在使用者寫的 `reduce()` 函式真正啟動之前, 框架會在 Reducer 端完成最耗費網路與磁碟的重度工作:

> **Shuffling (洗牌 / 拉取階段)**: 各 Reducer 透過網路主動向所有已完成的 Mapper 拉取 (Pull) 屬於自己分區編號的中間檔案.

Reducer 端依序執行三個步驟:

1. **Shuffling (Pull 拉取)**: 只要叢集裡有早期 Map Task 一完成, Reducer 就可以立刻啟動拉取屬於自己分區的資料, 不必傻等全部 Map Task 結束. 這種 **Map 與 Shuffle 重疊執行** 的管線化設計能大幅壓縮整體作業耗時.
2. **Sorting (排序與分組)**: Reducer 在本機將來自不同 Mapper 的拉取結果執行歸併排序 (Merge Sort), 讓所有相同的鍵相鄰排列並組合成清單 (例如 `good -> [1]`, `bad -> [1, 1]`).
3. **Reducing (歸約並落盤 HDFS)**: 將排序後的分組資料串流送入使用者的 `reduce()` 函式, 並將最終結果寫回持久化三副本的 **HDFS**.

---

## 4. Apache YARN 資源管理與多維排程理論 (P199-P204)

隨著企業大數據叢集擴張到數千節點並同時承載多種運算需求, Classic Hadoop 1.0 撞上兩道難以跨越的高牆 (P199):

1. **JobTracker 單體瓶頸 (Monolithic Design)**: 單一主控程序同時負責 "全域硬體資源排程" 與 "個別作業的任務監控重試", 擴展性觸頂.
2. **綁死單一運算模型 (Single Computation Model)**: 整個叢集只能執行 MapReduce, 想在同份 HDFS 資料上執行迭代式圖計算 (如 Giraph), 記憶體運算 (Spark) 或串流引擎 (Flink) 幾乎無解.

### 4.1 YARN 解耦架構與四步驟執行流程 (P199-P200)

**Apache YARN** (Vavilapalli et al., 2013) 的核心設計哲學是 **解耦 (Decoupling)**: 把原本 JobTracker 的兩大職責拆分給 "全域資源仲裁者" 與 "每支應用專屬的監控主管", 實現多引擎共存的 **多租戶叢集 (Multi-Tenancy)**:

> **YARN (Yet Another Resource Negotiator)**: Hadoop 2.0 導入的叢集資源作業系統, 讓 MapReduce, Spark, Flink, Giraph 等多種運算引擎共享同一套實體伺服器與底層 HDFS 儲存.

> **ResourceManager (RM)**: 全叢集唯一的資源仲裁者 (內部包含負責配額的 Scheduler 與負責啟動應用的 ApplicationsManager). RM 只管將 CPU/RAM 配額分給各應用, 完全不插手任何作業內部的 Map/Reduce 邏輯.

> **NodeManager (NM)**: 駐守在每一台工作節點上的代理程序, 負責監控並回報本機可用 CPU/RAM, 並依指示啟動受資源隔離的 **Container (容器)**.

> **ApplicationMaster (AM) 與 Container**: Container 是 YARN 封裝好的邏輯資源配額單位 (例如 `2 vCPUs + 4 GB RAM`). **每提交一個應用程式, YARN 就會替它啟動一個專屬的 ApplicationMaster** (本身也跑在某台 NM 的 Container 裡), 由 AM 專門向 RM 申請更多 Containers 並監控自己作業的任務進度與失敗重試.

![Apache YARN 核心架構與執行步驟 (成大講義 P200)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-yarn-architecture.png)

圖 7.7 - YARN 解耦架構與四步驟執行流: 1. Submit App -> 2. Launch AM -> 3. Request Containers -> 4. Launch Tasks (成大講義 P200).

對照圖 7.7, 一支應用程式在 YARN 上的完整生命週期分為四個步驟:

1. **Submit App**: 用戶端將應用程式 (例如一份 Spark 或 MapReduce 作業) 提交給 `ResourceManager`.
2. **Launch AM**: `ResourceManager` 在某台有空閒資源的 `NodeManager` (例如 NodeManager 1) 上分配第一個 Container, 並在其中啟動該應用的專屬 `ApplicationMaster`.
3. **Request Containers**: `ApplicationMaster` 啟動後, 根據作業的資料量與分片數, 向 `ResourceManager` 申請執行任務所需的運算 Containers (可附帶 Data Locality 偏好位置).
4. **Launch Tasks**: `ApplicationMaster` 拿到資源租約後, 直接聯絡對應的 `NodeManager` (例如 NodeManager 1 與 NodeManager 2) 在核准的 Containers 內啟動實際的運算任務, 並全程監控任務心跳與失敗重跑.

因為繁重的任務監控壓力分散到每支應用各自的 AM 上, RM 得以輕裝管理上萬台節點, 且只要撰寫符合 YARN 協定的 AM, 任何新世代分散式運算引擎都能直接跑在同一個叢集上.

### 4.2 多租戶排程器: Capacity Scheduler vs Fair Scheduler (P201)

當數百個團隊同時在同一個 YARN 叢集提交數千個作業時, Scheduler 該怎麼分配有限的資源? 講義 P201 對比了兩種經典排程器:

> **Capacity Scheduler (HCS) 與 Fair Scheduler (HFS)**: YARN 兩大內建多租戶排程器. HCS 強調依照組織部門切分保證容量 (階層式佇列); HFS 則強調動態將叢集資源平均分配給當下所有活躍的作業或資源池.

> **Preemption (搶佔) 與 Idempotence (冪等性)**: Preemption 指排程器為了把資源還給配額不足的作業, 主動強制終止超額佔用者的執行中任務. Idempotence 指同一個操作執行一次或重複執行多次, 產生的最終系統狀態完全相同.

![YARN Capacity Scheduler 與 Fair Scheduler 比較 (成大講義 P201)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-yarn-schedulers.png)

圖 7.8 - Capacity Scheduler 階層式組織佇列 vs Fair Scheduler 動態均分與搶佔機制 (成大講義 P201).

| 比較面向 | Hadoop Capacity Scheduler (HCS) | Hadoop Fair Scheduler (HFS) |
| --- | --- | --- |
| 資源切分模型 | **階層式組織佇列 (Hierarchical Queues)**: 如 `Root (100%)` 切為 `Prod (50%)` 與 `Dev (50%)`, `Dev` 再切為 `D1 (25%)` 與 `D2 (25%)` | **動態均分 (Equal Sharing)**: 時間 1 只有 Job A 時吃滿 `100%`; 時間 2 Job B 到達時動態重分為 Job A `50%` 與 Job B `50%` |
| 彈性借用 | 若 `Prod` 空閒, `Dev` 可彈性借用閒置容量 | 活躍作業較少時自動吃滿閒置叢集 |
| 資源回收與搶佔 | 講義基準設定採 **非搶佔 (No Preemption)**: 收回容量時不強殺別人的執行中任務, 等待其自然結束 (註: 實務新版 HCS 亦可透過設定啟用搶佔) | **支援搶佔 (Preemption)**: 若某資源池長期拿不到最低保證份額, 強殺超額資源池裡近期啟動的任務來立刻回收資源 |
| 對任務設計的要求 | 無強制搶佔重跑風險 (但仍須處理節點故障重試) | **嚴格要求任務具備冪等性 (Idempotence)** |

**為什麼搶佔強制要求任務具備冪等性?** 追蹤一個非冪等任務遭搶佔的災難步驟:

1. 假設某任務直接對外部資料庫執行非冪等指令 `UPDATE balance = balance + 100`, 且沒有交易去重保護.
2. 該任務把 `+100` 寫進資料庫後, 還沒來得及向 AM 回報 "任務完成", 就被 Fair Scheduler 強制搶佔殺掉.
3. 框架判定該任務未完成, 隨後在另一台 Container 重新啟動這份任務.
4. 任務重跑一次 `UPDATE balance = balance + 100`, 結果帳戶被錯誤地加了兩次 `100` (共 `+200`)!

因此, 在支援搶佔與失敗重試的分散式排程框架中, 使用者任務必須確保 **冪等性** (例如先寫入暫存路徑, 任務全部成功後再由框架以原子重新命名切換到正式輸出目錄, 或為寫入附上唯一去重鍵).

### 4.3 多維資源排程: Dominant Resource Fairness (DRF) (P202)

前述排程器若只看單一資源維度 (例如只按 RAM 槽位平分), 當不同作業對 CPU 與記憶體的需求比例懸殊時, 就會嚴重浪費另一種資源. **主導資源公平 (DRF, Ghodsi et al. 2011)** 將公平排程推廣到多維異質資源:

> **DRF (Dominant Resource Fairness, 主導資源公平) 與 Dominant Share (主導份額)**: 對每一位使用者, 計算其已獲配資源在各資源維度 (如 CPU, RAM) 上佔全叢集總量的比例, 取其中的 **最大值** 作為該使用者的 Dominant Share (該維度即其主導資源). DRF 的公平準則是讓全叢集所有競爭使用者的 Dominant Share 趨於相等.

#### 講義 P202 原例逐步核算

假設叢集總資源為 $\langle 18\text{ CPUs}, 36\text{ GB RAM}\rangle$, 同時有兩個作業提交任務:

- **Job 1 單任務需求** $\langle 2\text{ CPUs}, 8\text{ GB}\rangle$:
  - CPU 佔比 $\frac{2}{18} = \frac{1}{9}$, RAM 佔比 $\frac{8}{36} = \frac{2}{9}$.
  - 因為 $\frac{2}{9} > \frac{1}{9}$, Job 1 的主導資源是 **RAM**, 每獲配 1 個任務, 其 Dominant Share 增加 $\frac{2}{9}$.
- **Job 2 單任務需求** $\langle 6\text{ CPUs}, 2\text{ GB}\rangle$:
  - CPU 佔比 $\frac{6}{18} = \frac{1}{3}$, RAM 佔比 $\frac{2}{36} = \frac{1}{18}$.
  - 因為 $\frac{1}{3} > \frac{1}{18}$, Job 2 的主導資源是 **CPU**, 每獲配 1 個任務, 其 Dominant Share 增加 $\frac{1}{3} = \frac{3}{9}$.

DRF 採漸進式分配 (Progressive Filling): 每一輪都挑出 **目前 Dominant Share 最低** 且剩餘資源足夠啟動任務的使用者, 配給它 1 個任務. 逐步追蹤完整 5 輪分配:

1. **第 1 輪**: 雙方主導份額皆為 $0$ -> 分配第 1 個任務給 Job 1 (Job 1 主導份額升至 $\frac{2}{9}$, 累計消耗 $\langle 2, 8\rangle$).
2. **第 2 輪**: 比較 $0 < \frac{2}{9}$ -> 分配第 1 個任務給 Job 2 (Job 2 主導份額升至 $\frac{3}{9}$, 累計消耗 $\langle 8, 10\rangle$).
3. **第 3 輪**: 比較 $\frac{2}{9} < \frac{3}{9}$ -> 分配第 2 個任務給 Job 1 (Job 1 主導份額升至 $\frac{4}{9}$, 累計消耗 $\langle 10, 18\rangle$).
4. **第 4 輪**: 比較 $\frac{3}{9} < \frac{4}{9}$ -> 分配第 2 個任務給 Job 2 (Job 2 主導份額升至 $\frac{6}{9}$, 累計消耗 $\langle 16, 20\rangle$).
5. **第 5 輪**: 比較 $\frac{4}{9} < \frac{6}{9}$ -> 分配第 3 個任務給 Job 1 (Job 1 主導份額升至 $\frac{6}{9}$, 累計消耗 $\langle 18, 28\rangle$).

檢驗最終平衡解 ($x = 3$ 個 Job 1 任務, $y = 2$ 個 Job 2 任務):
- **CPU 總耗用**: $3 \times 2 + 2 \times 6 = 6 + 12 = 18\text{ CPUs}$ (剛好滿載 $100\%$, 無法再多塞任何任務).
- **RAM 總耗用**: $3 \times 8 + 2 \times 2 = 24 + 4 = 28\text{ GB} \le 36\text{ GB}$ (合法未超額).
- **主導份額對照**: Job 1 佔 $\frac{24}{36} = \frac{2}{3} \approx 66.7\%$ RAM, Job 2 佔 $\frac{12}{18} = \frac{2}{3} \approx 66.7\%$ CPU. 兩者主導份額精確相等, 且 CPU 利用率衝到 $100\%$!

### 4.4 排程理論: Hazard Rate, 無記憶指數分佈與重尾 Pareto (P203-P204)

在排程理論中, **最短任務優先 (STF)** 能最小化所有作業的平均完成時間.

> **STF (Shortest Task First, 最短任務優先)**: 優先執行剩餘耗時最短的任務, 可避免短任務被長任務堵在佇列後方, 進而最小化平均等待與完成時間.

但真實叢集排程器在事前並不知道一個 "已經跑了時間 $t$" 的任務還剩多久會結束. 我們需要用統計模型裡的 **風險率函數 (Hazard Rate Function)** 來推估它的剩餘壽命 (P203):

> **PDF, Survival Function 與 Hazard Rate (機率密度, 存活函數與風險率)**: 令隨機變數 $T$ 表示任務的總執行時間. PDF $f(t)$ 表示任務剛好在時間 $t$ 結束的無條件機率密度; 存活函數 $\bar{F}(t) = P(T > t)$ 表示任務執行時間超過 $t$ 的機率; 風險率 $r(t)$ 則是 "已知任務已經跑了時間 $t$ 還沒結束, 它在下一瞬間完成的條件機率速率".

風險率函數的定義式如下:

$$
r(t) = \frac{f(t)}{\bar{F}(t)}
$$

套用兩種截然不同的任務耗時分佈, 可以直接導出 "遇到空閒節點時, 該不該把跑很久的老舊任務遷移過去 (Task Migration)" 的統計決策:

#### 情境一: 指數分佈 Exponential Distribution (無記憶性, P203)

> **Memoryless Property (無記憶性)**: 一個事件未來發生的機率分布完全不受過去已經等待了多久影響. 指數分佈是連續機率分佈中唯一具備無記憶性的分佈.

已知指數分佈的機率密度函數 $f(t) = \lambda e^{-\lambda t}$ 與存活函數 $\bar{F}(t) = e^{-\lambda t}$ ($\lambda > 0$), 代入風險率公式:

$$
r(t) = \frac{f(t)}{\bar{F}(t)} = \frac{\lambda e^{-\lambda t}}{e^{-\lambda t}} = \lambda
$$

**排程推論**: 風險率恆為常數 $\lambda$, 與已經執行的時間 $t$ 完全無關! 無論一個任務剛跑了 $1$ 秒還是已經跑了 $10$ 小時, 它下一秒結束的條件機率完全一樣. 既然過去耗時對剩餘壽命毫無預測力, 花費網路與狀態序列化開銷去遷移老舊任務在統計上毫無收益.

#### 情境二: 帕累托分佈 Pareto Distribution (重尾分佈與 DFR, P204)

> **Heavy-Tailed Distribution (重尾分佈) 與 DFR (Decreasing Failure Rate, 遞減失敗率)**: 重尾分佈代表資料集中存在少量極端巨大的樣本 (例如大多數叢集任務幾秒鐘就結束, 少數大象任務卻會跑上數小時). DFR 表示風險率 $r(t)$ 隨存活時間 $t$ 增加而嚴格遞減.

對於形狀參數 $\alpha > 0$ 且 $t \ge 1$ 的帕累托分佈, 其存活函數為 $\bar{F}(t) = t^{-\alpha}$, 機率密度函數為 $f(t) = -\frac{d}{dt}\bar{F}(t) = \alpha t^{-\alpha - 1}$. 代入風險率公式:

$$
r(t) = \frac{f(t)}{\bar{F}(t)} = \frac{\alpha t^{-\alpha - 1}}{t^{-\alpha}} = \frac{\alpha}{t}
$$

**數值驗證與排程推論**:
1. 取具體參數 $\alpha = 2$, 觀察不同執行時間的風險率:
   - 在 $t = 1$ 時, $r(1) = \frac{2}{1} = 2.0$.
   - 在 $t = 2$ 時, $r(2) = \frac{2}{2} = 1.0$.
   - 在 $t = 4$ 時, $r(4) = \frac{2}{4} = 0.5$.
2. 隨著 $t$ 越大, $r(t)$ 嚴格遞減 (DFR 特性), 代表 "這個任務在下一瞬間結束的機率越來越低".
3. 統計直覺正是 **跑得越久的任務, 接下來預期還會跑更久** (它很可能是少數大象任務之一). 因此在重尾工作負載的真實資料中心裡, 把老舊任務遷移到閒置節點通常是划算的, 因為它漫長的剩餘壽命足以均攤遷移本身的成本!

---

## 5. Apache Spark 記憶體運算與 RDD Lineage 容錯重算 (P205-P209)

解決了資源排程後, 我們回頭檢視運算引擎本身. 為什麼在 YARN 普及之後, 業界迅速從 MapReduce 轉向 Apache Spark?

### 5.1 突破 MapReduce 磁碟瓶頸: 記憶體運算與 DAG (P205)

MapReduce 透過 "每個 Map/Reduce 步驟之間強制把結果寫入實體磁碟" 換來了單純的容錯機制. 然而, 這種剛性磁碟管線在面對 **迭代式演算法** 時效能慘烈:

> **Iterative Algorithms (迭代式演算法)**: 需要對同一份輸入資料反覆掃描數十到數百輪的運算, 例如機器學習的邏輯迴歸, 梯度下降, K-Means 分群, 以及圖計算的 PageRank.

在 MapReduce 裡, 每一輪迭代都必須把資料從 HDFS 讀進來算一次, 再全部寫回 HDFS 複製三份, 結果超過 $90\%$ 的執行時間全都浪費在重複的磁碟 I/O 與網路序列化上.

**Apache Spark (Zaharia et al., 2012, Databricks)** 提出兩大革新來打破磁碟壁壘:

> **In-Memory Computing (記憶體運算) 與 DAG (Directed Acyclic Graph, 有向無環圖)**: Spark 將可重用的中間資料集保留在叢集各節點的 RAM 中, 並允許程式把任意多個運算步驟組合成一張靈活的 DAG, 直接在記憶體裡連續推進, 不必被迫在每兩步之間落盤寫回 HDFS.

### 5.2 Spark 程式模型: RDD 與惰性求值 (P206)

Spark 的核心資料抽象是 **RDD**:

> **RDD (Resilient Distributed Dataset, 彈性分散式資料集)**: 一個 **不可變 (Immutable)**, 分區化 (Partitioned) 並散布在叢集多台節點記憶體中的物件集合.

對 RDD 的所有操作嚴格劃分為兩大類:

> **Transformation (轉換) 與 Lazy Execution (惰性求值)**: `textFile()`, `filter()`, `map()` 等會從舊 RDD 衍生出新 RDD 的操作皆屬於 Transformation. Spark 採取惰性求值, 呼叫 Transformation 時 **不會立刻讀取資料或執行運算**, 僅在邏輯層登記血緣關係.

> **Action (動作)**: `count()`, `collect()`, `saveAsTextFile()` 等要求回傳結果給 Driver 或寫出外部儲存的操作. 唯有遇到 Action 時, Spark 才會真正把累積的整張 DAG 編譯並派發到叢集執行.

以講義 P206 的錯誤日誌計數 Scala 程式逐步追蹤執行時機:

```scala
// 1. Transformation (Lazy — 只登記邏輯血緣，完全不讀磁碟)
val lines = sc.textFile("hdfs://...")
val errs  = lines.filter(_.startsWith("ERROR"))

// 2. Optimization (標記此 RDD 計算後快取於記憶體，供後續重用)
errs.cache()

// 3. Action (真正觸發 DAG 排程、讀取 HDFS 並計算)
errs.count()
```

執行順序拆解如下:

1. 執行 `sc.textFile(...)` 與 `lines.filter(...)` 時, 叢集完全靜止, Driver 只建立 `HDFS Block -> lines RDD -> errs RDD` 的邏輯轉換圖. 這讓 Spark 引擎能看清整條運算鏈, 將相鄰轉換融合成單次記憶體掃描管線 (Pipelining), 省去建立大量暫存集合的開銷.
2. 執行 `errs.cache()` 只是替 `errs` 貼上 "算完請留在 RAM 裡" 的提示標籤, 依然尚未觸發計算.
3. 直到執行 `errs.count()` (Action), Spark 才從 HDFS 讀取區塊, 邊讀邊過濾出 `ERROR` 行, 將 `errs` 快取在各 Worker 的記憶體中並回傳總數. 接下來若對 `errs` 執行第二, 第三次不同條件的分析查詢, 就能直接命中 RAM 快取, 速度比反覆讀 HDFS 快上數十倍.

### 5.3 記憶體如何不靠三副本就容錯? RDD Lineage 血緣圖重算 (P207)

這引出了 Spark 最精妙的架構問題 (P207): HDFS 在硬碟上把每個區塊複製 3 份來容錯; 但 RAM 的價格遠高於硬碟, 而且跨網路同步複製記憶體狀態的寫入延遲極高. 如果記憶體引擎不保存多份 RAM 副本, 當某台 Worker 突然當機導致記憶體資料蒸發時, Spark 怎麼復原?

答案就在 **血緣圖 (Lineage Graph)**:

> Instead of replicating data, RDDs maintain their Lineage—a record of the deterministic Transformations used to build them from stable storage.

> **Lineage Graph (血緣圖) 與 Deterministic Transformation (確定性轉換)**: Lineage Graph 記錄一個 RDD 是從底層穩定儲存 (如 HDFS) 出發, 依序經過哪些粗粒度轉換步驟衍生而來. 因為 RDD **不可變** 且轉換函式具備 **確定性** (相同輸入永遠算出相同輸出), 只要保留這份配方, 任何遺失的分區都能隨時原樣重算回來.

用一個具體的 4 分區故障案例, 逐步追蹤 Lineage 局部重算流程:

1. **正常運算與快取**: 假設一份 HDFS 日誌檔切成 4 個分區 (`P0, P1, P2, P3`), 分別由 4 台 Worker 讀入並依序套用 `filter(_.startsWith("ERROR"))` 與 `map(_.toLowerCase)`, 算出快取在各機 RAM 裡的 `Mapped(P0)` 至 `Mapped(P3)`.
2. **節點故障**: 持有 `P1` 的 **Worker 2 突然當機**, `Mapped(P1)` 從記憶體中徹底消失.
3. **查閱血緣圖**: Spark Driver 察覺 `P1` 遺失後, **完全不必重跑整個作業, 也不必重算健康的 `P0, P2, P3`**! 它查閱 Lineage 圖, 發現 `Mapped(P1)` 只依賴 `Filtered(P1)`, 而 `Filtered(P1)` 只依賴穩定存放在 HDFS 的 `HDFS(P1)`.
4. **單分區局部重建**: Driver 立刻將一個恢復任務派發給存活節點 (例如 Worker 3), 只針對 `P1` 重演 `HDFS(P1) -> filter() -> map()`, 瞬間重建出與故障前完全一致的 `Mapped(P1)`.

![Spark RDD Lineage 血緣圖容錯重算 (成大講義 P207)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-spark-lineage.png)

圖 7.9 - Spark RDD Lineage Graph: 紀錄從 HDFS 出發的確定性轉換 (`filter() -> map()`), 單一分區遺失時只需沿血緣局部重算該分區 (成大講義 P207).

### 5.4 Narrow Dependencies vs Wide Dependencies: 重算代價與 Stage 切分 (P208)

Lineage 恢復是不是永遠只需要重算一個父分區? 不一定! 這取決於父子 RDD 之間的 **相依關係型態**:

> **Narrow Dependencies (窄相依) 與 Wide Dependencies (寬相依)**: 窄相依指每個父分區最多只被 **一個** 子分區使用 (一對一或單純合併); 寬相依指每個父分區會被 **多個** 子分區共同使用 (多對多交錯), 必須跨網路重新分組資料.

> **Stage (執行階段) 與 Checkpoint (檢查點)**: Stage 是 Spark 將一張 DAG 依照寬相依邊界切分出來的子任務群組, 同一 Stage 內全是窄相依, 可在單機記憶體內連續管線化執行. Checkpoint 則是將長血緣鏈中的某個 RDD 顯式持久化寫入 HDFS, 截斷過長的血緣以控制重算成本.

![Spark Narrow Dependencies 與 Wide Dependencies 分區相依比較 (成大講義 P208)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-spark-narrow-wide.png)

圖 7.10 - Narrow vs Wide Dependencies: 窄相依一對一單機管線化且重算成本極低; 寬相依多對多交錯觸發網路 Shuffle 並成為 DAG 切分 Stages 的邊界 (成大講義 P208).

| 比較面向 | Narrow Dependencies (窄相依) | Wide Dependencies (寬相依) |
| --- | --- | --- |
| 分區對應規則 | 每個父分區最多只被 **一個** 子分區使用 | 每個父分區會被 **多個** 子分區共同使用 |
| 典型運算子 | `map`, `filter`, `union` | `groupByKey`, `reduceByKey`, `join` |
| 執行與排程行為 | 在同一節點記憶體內連續 **管線化 (Pipeline)** 執行, 零網路搬運 | 必須執行跨網路 **Shuffle**, Spark `DAGScheduler` 在此邊界將整張 DAG 切分為不同 **Stages** |
| 故障時的 Lineage 重算代價 | **極低**: 子分區 `P1` 遺失只需獨立重算對應的單一父分區 `P1` | **較高**: 若上游 Shuffle 中間檔遺失, 單一子分區遺失可能連帶迫使多個甚至全部父分區重算! 因此 Spark 實務會在寬相依邊界於磁碟保留 Map 端 Shuffle 檔, 並在百輪長迭代鏈中搭配顯式 `checkpoint()` 寫入 HDFS 截斷血緣 |

### 5.5 Spark on YARN 端到端執行架構 (P209)

把本章四個核心元件 (HDFS, YARN, Spark Driver, Spark Executor) 拼成一張完整的端到端執行藍圖:

> **Driver Node / SparkContext**: 執行使用者主程式的控制端點, 內部包含負責把 RDD 血緣切分成 Stages 的 **DAGScheduler**, 以及把 Stages 拆成具體 Tasks 派發到工作節點的 **TaskScheduler**.

> **Executor**: 運行在 YARN Worker Container 內的長駐工作行程, 負責真正執行 Tasks, 管理本機記憶體 RDD Cache, 並直接與 HDFS 讀寫資料區塊.

完整執行流程依序分為四個步驟:

1. **DAG 編譯與區塊定位**: `Driver Node` 執行使用者的 `SparkContext`, 由 `DAGScheduler` 依寬相依邊界將 RDD 血緣切成 Stages, 再由 `TaskScheduler` 拆成 Tasks; 同時 Driver 向 **HDFS** 查詢輸入區塊所在的節點位置, 以爭取 Data Locality.
2. **向 YARN 申請資源**: Driver 向 **YARN ResourceManager** 協商啟動 ApplicationMaster, 並為整個 Spark 應用動態申請一批工作 Containers.
3. **啟動 Executors**: 各工作節點 (**NodeManager**) 在分配到的 Container 內啟動 **Spark Executor**, Executor 向 Driver 註冊報到準備領取任務.
4. **派發 Tasks 與記憶體運算**: Driver 將 Tasks 派發給各 Executor 執行; Executor 直接與 HDFS 進行資料區塊讀寫, 並將標記 `cache()` 的 RDD 保留在 Container RAM 中加速後續階段.

![Apache Spark on YARN 執行架構與資料流 (成大講義 P209)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch07-spark-yarn-flow.png)

圖 7.11 - Spark on YARN 端到端執行流: Driver 向 HDFS 查區塊位置並向 YARN RM 申請 Containers, 由各節點 Executor 執行 Tasks 與快取 RDD (成大講義 P209).

---

## 6. 銜接下一章: 從有限批次走向無限即時串流 (P210)

本章從 HDFS 到 MapReduce, YARN 再到 Spark, 解決的都是對已落盤的 **有限靜態資料集 (Batch Processing)** 進行高吞吐平行運算. 但現代系統還面臨另一種截然不同的需求: 交易風控, 點擊流追蹤與物聯網感測器源源不絕地湧入, 必須在毫秒級內即時處理 **無界連續資料流 (Infinite, Continuous Data Streams)**.

[Chapter 08](08-kafka-stream-processing.md) 將進入分散式串流處理架構 **Apache Kafka**, 剖析它如何用分散式容錯追加日誌解耦資料管線, 並透過順序磁碟 I/O, OS Page Cache, `sendfile()` 零拷貝與 Changelog 狀態還原承載每秒數百萬筆的即時事件流.

---

## 7. 英文選擇題與逐項解析

### Q1 - HDFS NameNode Small File Problem

Why does storing millions of 10 KB files exhaust an HDFS cluster even when DataNodes still have hundreds of terabytes of free disk space?

- A. HDFS cannot store any file smaller than 128 MB on DataNode disks.
- B. The NameNode stores the entire filesystem namespace and block metadata in physical RAM without demand paging, so millions of tiny files create millions of metadata objects (roughly 150 bytes each) and exhaust NameNode memory.
- C. DataNodes stop sending heartbeats whenever files are smaller than 1 MB.
- D. HDFS automatically sets the replication factor of small files to 100 instead of 3.

**答案: B.** A: 小於一個區塊大小仍可正常存入 HDFS, 在硬碟上僅佔實際 10 KB 空間. B: NameNode 全量中繼資料常駐實體 RAM 且不做需求分頁, 大量小檔案迅速撐爆 NameNode 記憶體成為整個叢集的容量瓶頸. C: Heartbeat 與檔案大小無關. D: 預設複製因子一律為 3.

### Q2 - Spark RDD Lineage fault tolerance

How does Apache Spark recover a lost in-memory RDD partition after a worker node crashes without keeping full replicated copies of every RDD in cluster RAM?

- A. By re-running the entire application across all healthy partitions from scratch.
- B. By consulting the RDD's Lineage graph of deterministic transformations and recomputing only the lost partition from surviving ancestor partitions or stable storage (e.g., HDFS).
- C. By continuously mirroring JVM heap pages across racks via synchronous 2PC.
- D. By ignoring the lost partition and returning approximate counts.

**答案: B.** A: 不必重算未受影響的健康分區. B: 憑藉 RDD 不可變性與確定性轉換血緣, 單純重建遺失分區即可無損復原. C: 跨機同步複製記憶體正是 Spark 刻意避開的巨額開銷. D: 不能犧牲計算正確性.

### Q3 - Narrow vs Wide dependencies in Spark

Which statement correctly contrasts Narrow Dependencies and Wide Dependencies in Apache Spark?

- A. `groupByKey` is a Narrow Dependency that runs in a single-node pipeline with zero network traffic.
- B. `map` and `filter` are Narrow Dependencies (each parent partition feeds at most one child partition, enabling pipelining and cheap single-partition recomputation), whereas `groupByKey` is a Wide Dependency requiring a network shuffle that splits the DAG into stages.
- C. Wide Dependencies never trigger network shuffles, while Narrow Dependencies always flush to HDFS.
- D. Both dependency types disable lazy execution and force immediate evaluation.

**答案: B.** A: `groupByKey` 屬寬相依, 須跨節點網路 Shuffle. B: 精確區分窄/寬相依在管線執行, Stage 切分與 Lineage 故障重算上的差異. C: 敘述完全顛倒. D: 兩者皆為惰性 Transformations, 須遇見 Action 才觸發執行.

### Q4 - Dominant Resource Fairness (DRF)

A YARN cluster has `18 CPUs` and `36 GB RAM`. Job 1 requires `(2 CPUs, 8 GB)` per task, and Job 2 requires `(6 CPUs, 2 GB)` per task. Under DRF, what is each job's dominant resource and balanced allocation?

- A. Both jobs are CPU-dominant; each receives 2 tasks.
- B. Job 1 is RAM-dominant (`2/9` per task) and Job 2 is CPU-dominant (`1/3` per task); giving 3 tasks to Job 1 and 2 tasks to Job 2 equalizes both dominant shares at `2/3` (`66.7%`).
- C. Job 1 is CPU-dominant and receives 9 tasks while Job 2 receives 0 tasks.
- D. DRF ignores RAM and splits the 18 CPUs equally (9 CPUs per job).

**答案: B.** A: Job 1 單任務 CPU 佔 `2/18 = 1/9`, RAM 佔 `8/36 = 2/9`, 主導資源為 RAM. B: 3 個 Job 1 任務耗 `24/36 = 2/3` RAM, 2 個 Job 2 任務耗 `12/18 = 2/3` CPU, 總耗用 `(18 CPUs, 28 GB)` 合法且主導份額精確相等. C: 違反公平性且 `9 x 8 = 72 GB` 超出總記憶體. D: DRF 正是為解決多維資源公平而設計.

### Q5 - HDFS rack-aware placement

Why does HDFS default 3-replica placement put Replica 2 and Replica 3 on different nodes in the SAME remote rack rather than on two distinct remote racks?

- A. To tolerate a single-rack failure while incurring only one cross-rack transfer during pipelined writes.
- B. Because HDFS clusters cannot contain more than two racks.
- C. Because Replica 3 is stored exclusively inside NameNode RAM.
- D. Because Data Pipelining cannot traverse network switches.

**答案: A.** A: Replica 1 在本地機架, Replica 2 與 3 在遠端同機架的不同節點, 兼顧單機架容錯與節省第二次跨機架寫入頻寬. B: HDFS 支援數十至數百機架. C: NameNode 不存實際資料區塊. D: Pipeline 正是跨機架與節點串流轉發.

---

## 8. 來源與投影片對照

| 講義頁碼 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P186-P188 | HDD 物理瓶頸, 傳統配置與 UFS Inode | 圖 7.1, 順序 vs 隨機 I/O 耗時對比, 直接與一/二/三層間接指標 |
| P189-P193 | HDFS 架構, 類 POSIX API, 機架感知與小檔案瓶頸 | 圖 7.2-7.3, $100{,}000$ 小檔/時一年耗 $\approx 130\text{ GB}$ vs 合併大檔 $10.5\text{ MB}$ |
| P194-P198 | 平行典範, WordCount, Hadoop 1.0, Combiner 與 Shuffle-Sort | 圖 7.4-7.6, `good bad`/`bad`, 平均不可直接作 Combiner 反例, $\mathrm{hash}(k)\bmod R$ |
| P199-P204 | YARN 解耦, Capacity/Fair, DRF 與排程風險率 | 圖 7.7-7.8, 冪等性反例, $\langle 18, 36\rangle$ 漸進 DRF 推導, Exponential vs Pareto DFR |
| P205-P210 | Spark RDD, Lazy Execution, Lineage, Narrow/Wide 與 Spark on YARN | 圖 7.9-7.11, 4 分區崩潰局部重算 `P1`, Stage 切分與銜接 Kafka |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P183-P210. 備註: 抽取 P205, P207, P208 時出現 PDF 裝飾 XObject 缺失警告, 經逐頁渲染核對確認所有正文, Lineage 圖與 Narrow/Wide 相依圖皆完整無缺.
- 經典論文背景: Ghemawat et al. (2003) GFS 與 Shvachko et al. (2010) HDFS; Dean & Ghemawat (2004) MapReduce; Vavilapalli et al. (2013) Apache YARN; Ghodsi et al. (2011) DRF; Zaharia et al. (2012) Spark RDDs.

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的 NameNode 小檔案記憶體計算, DRF 平衡解, Exponential/Pareto 風險率與 Spark RDD Lineage 局部重算模擬.
