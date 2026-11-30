# Chapter 06 — 儲存引擎與分散式寬欄資料庫 (LevelDB & HBase: Distributed Storage Engines)

## 1. 為什麼寫入密集負載會拖垮傳統資料庫? 外部記憶體與 B+ Tree 的寫入放大

前五章從邏輯時鐘, 共識協定, 協調服務到一致性合約與分散式交易, 建立起分散式系統對外的正確性承諾. 但所有資料終究要落盤保存. 本章從最底層的儲存引擎切入, 先看單機引擎 LevelDB 如何突破磁碟寫入瓶頸, 再看分散式寬欄資料庫 Apache HBase 如何將這套引擎擴展到數百台伺服器, 並銜接前面學過的 ZooKeeper 與一致性觀念 (成大講義 P156–P158).

### 1.1 External Memory Model: CPU 幾乎免費, 磁碟 I/O 才是瓶頸

設計儲存引擎時, 不能只算演算法的 CPU 時間複雜度, 必須放在 **外部記憶體模型 (External Memory Model)** 下衡量 (P159):

> Core concept: CPU is effectively free; Disk I/O is the absolute bottleneck.

記憶體與磁碟之間的資料交換無法逐位元組進行, 硬體強制以固定大小的 **區塊 (Block)** (大小記為 $B$, 常見如 $4\text{ KB} = 4096\text{ bytes}$) 作為最小讀寫單位. 這個物理特性造成兩種存取模式的巨大落差:

- **隨機 I/O (Random I/O)**: 寫入或讀取散落在磁碟不同位置的紀錄時, 傳統硬碟必須反覆移動機械磁頭尋道, 固態硬碟也會破壞寫入聚集, 因此每處理一筆紀錄大約就要耗費 $O(1)$ 次磁碟區塊 I/O.
- **順序 I/O (Sequential I/O)**: 將大量紀錄連續累積在緩衝區, 一次寫滿整個大小為 $B$ 的區塊後連續落盤, 每筆紀錄所均攤的磁碟區塊 I/O 次數降至 $O(1/B)$. 當一個區塊可容納數十筆紀錄時, 順序吞吐量比隨機存取高出數十倍甚至上百倍.

### 1.2 B+ Tree 的就地更新與寫入放大困境

傳統關聯式資料庫廣泛採用 **B+ Tree** 作為索引與儲存結構. 因為 B+ Tree 的根節點與多數內部節點可以常駐記憶體的 **緩衝池 (Buffer Pool)**, 查詢單筆資料通常只需一兩次磁碟讀取, 對於 **讀取密集 (Read-Heavy)** 的工作負載表現極佳 (P160).

但面對高速湧入的 **寫入密集 (Write-Heavy)** 資料流 (例如感測器遙測, 金融稽核日誌, 點擊事件), B+ Tree 暴露出致命弱點: 它採用 **就地更新 (In-Place Update)** — 必須直接定位到該鍵值所在的葉節點, 覆寫磁碟上原本那個 $4\text{ KB}$ 區塊. 講義 P160 點出這件事的硬體代價:

> To update 100 bytes of data, the hardware forces us to rewrite the entire 4096-byte leaf block!

這種"實體磁碟寫入量遠大於應用實際修改量"的現象, 稱為 **寫入放大 (Write Amplification, WA)**. 以上述講義原例計算單次頁面級寫入放大:

$$
\mathrm{WA}_{\text{page}} = \frac{\text{實體磁碟寫入大小}}{\text{邏輯資料更新大小}} = \frac{4096\text{ bytes}}{100\text{ bytes}} = 40.96\times \approx 40\times
$$

用一個具體的批次負載來看差距會有多驚人: 假設系統在一秒內收到 $1{,}000$ 筆各 $100\text{ bytes}$ 的分散鍵值更新 (實際有效資料量僅 $100\text{ KB}$). 在 B+ Tree 上, 如果這 $1{,}000$ 個鍵恰好落在 $1{,}000$ 個不同的葉節點區塊, 硬碟必須承擔 $1{,}000$ 次隨機寫入, 總實體寫入量膨脹到 $1{,}000 \times 4096\text{ bytes} \approx 4.1\text{ MB}$! 系統既吃下約 $40$ 倍的實體寫入量, 又把寶貴的磁碟頻寬浪費在漫長的隨機尋道上.

## 2. 推導 LSM-Tree: 把隨機更新變成順序追加

既然隨機就地更新是寫入放大的元兇, **日誌結構合併樹 (Log-Structured Merge-Tree, LSM-Tree, O'Neil et al., 1996)** 提出徹底翻轉的設計思路: **永遠不原地修改磁碟上的舊資料, 而是將所有新增, 更新與刪除全部轉化為順序追加 (Append-Only Sequential I/O)**, 目標是在保持資料可搜尋的前提下逼近均攤 $O(1/B)$ 的順序寫入效率 (P161–P162).

### 2.1 LSM-Tree 寫入路徑與不可變設計

一筆寫入請求 `(key, value)` 進入 LevelDB 時, 會走過以下四個有序階段 (P161–P162):

1. **順序追加預寫日誌 (Write-Ahead Log, WAL)**: 寫入進入記憶體前, 先以 `O_APPEND` 模式順序追加至磁碟上的 WAL 檔案. 這一步的唯一目的是 **持久性 (Durability)** — 若機器下一毫秒斷電導致記憶體清空, 重啟時只要從頭重播 WAL 即可無損還原尚未落盤的資料.
2. **寫入記憶體有序結構 (Active MemTable)**: WAL 記好後, 系統將鍵值插入 RAM 中以 Skip List 實作的 **Active MemTable** (維持鍵值排序), 隨即即可向用戶端回覆寫入成功. 因為操作全在記憶體與順序日誌中完成, 完全沒有任何隨機磁碟尋道.
3. **達上限凍結 (Immutable MemTable)**: 當 Active MemTable 的容量達到設定上限 $M$ 時, 系統將它瞬間切換為唯讀的 **Immutable MemTable**, 同時立即配置一塊全新的空白 Active MemTable 繼續承接前景新寫入, 不中斷服務.
4. **背景順序刷寫 (Sequential Flush)**: 背景執行緒將整份已排好序的 Immutable MemTable 連續寫入磁碟, 產生一個 **不可變 (Immutable)** 且內部有序的 **排序字串表 (Sorted String Table, SSTable)**, 歸類至 **Level 0 (L0)**. 刷寫完成後, 對應那段舊 WAL 便可安全刪除.

![LSM-Tree 寫入路徑視覺化: RAM 與 Disk 分工 (成大講義 P162)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-lsm-write-path.png)

圖 6.1 - LSM-Tree 寫入路徑: 前景請求依序寫入 `O_APPEND` WAL 與記憶體 Active MemTable, 達上限 $M$ 凍結為 Immutable 後背景順序刷寫至 L0 SSTables (成大講義 P162).

回到剛才 $1{,}000$ 筆 $100\text{ bytes}$ 更新的例子: 在 LSM-Tree 中, 這 $1{,}000$ 筆更新先順序寫入 WAL, 再於記憶體排好序後整批順序寫成一小塊連續的 SSTable 區塊, 徹底消除了 B+ Tree 的 $1{,}000$ 次隨機葉節點覆寫與單次更新 $40\times$ 頁面放大.

那如果磁碟上的 SSTable 是不可變的, **更新舊值與刪除資料該怎麼辦?**
- **更新 (Update)**: 不去修改舊 SSTable 裡的紀錄, 而是直接往 MemTable 寫入一筆帶較新序號 (Sequence Number) 的新紀錄; 未來查詢時只要"從新到舊"找, 最先碰到的就是最新值.
- **刪除 (Delete)**: 同樣不去磁碟抹除舊紀錄, 而是寫入一筆特殊的 **墓碑標記 (Tombstone)**; 查詢遇到墓碑就知道該鍵已刪除, 真正佔用的舊磁碟空間則留待 §4 的背景 **Compaction** 歸併時統一清除.

從技術邊界上也要清楚說明: LSM-Tree 顯著消除了前景隨機 I/O 與 B+ Tree 的單頁就地寫入放大, 但它並非"零寫入放大"— 背景 Compaction 在將資料從 L0 逐層往下歸併至 L1, L2 時仍會重複讀寫同一筆紀錄, 產生背景合併寫入放大; 這筆成本被轉移到順序大區塊的背景執行緒上, 以換取極高的前景寫入吞吐量.

### 2.2 WAL 效能悖論: Group Commit 與雙觸發機制

看到第 1 步"每筆寫入先寫磁碟 WAL 再寫 MemTable", 直覺上一定會產生懷疑: 既然每筆寫入還是得碰慢速磁碟, 記憶體 MemTable 帶來的速度優勢豈不是立刻被 WAL 毀掉了? 這就是講義 P164 提出的 **WAL 效能悖論 (The WAL Performance Paradox)**.

問題的核心在於區分"寫進作業系統緩衝區"與"強制落盤": 順序追加到核心頁快取極快, 真正的效能殺手是強迫硬體把資料確實刷進實體磁碟的 `fsync` 系統呼叫. 如果每秒一萬筆寫入各自呼叫一次 `fsync`, 磁碟立刻不堪負荷. 儲存引擎用 **群組提交 (Group Commit)** 化解這個矛盾: 當第一筆寫入到達準備刷盤時, 系統刻意將它延遲一個極短的時間窗口, 收集窗口內同時到達的多筆並行寫入, 合併成一個連續區塊後 **只呼叫一次 `fsync`** 同時提交整批請求, 把一次實體落盤成本均攤給整批交易.

但是 Group Commit 隱含一個前提: 系統處於高併發流量. 萬一半夜流量很低, 只有一位使用者送來一筆寫入, 系統如果傻等批次湊滿, 這筆寫入就會卡死產生極差的尾延遲. 為了解決高低流量的雙重場景, 實務採用 **雙觸發機制 (Dual Triggers)** (P165):

- **容量門檻觸發 (Size-Bound)**: 當累積批次達到預設大小門檻 (例如 $64\text{ KB}$) 立即呼叫 `fsync` 刷盤. 高流量時請求瞬間填滿門檻, 最大化批次均攤吞吐量.
- **時間上限觸發 (Time-Bound)**: 當嚴格計時器到期 (例如數毫秒), 即使批次內只有一筆孤立寫入也立即刷盤. 低流量時雖然沒有均攤到多筆請求, 但磁碟本來就閒置無負載, 輕鬆吸收單次 `fsync` 同時保住低延遲.

### 2.3 MemTable 內部結構: 為什麼選 Skip List 而不是平衡二元樹?

MemTable 必須在記憶體中隨時維持鍵值排序, 才能在凍結後直接順序掃描刷出有序的 SSTable. 既然要有序, 為什麼 LevelDB 選擇 **跳躍表 (Skip List, Pugh 1990)**, 而不是紅黑樹 (Red-Black Tree) 或 AVL 樹? (P166–P167).

標準有序鏈結串列查詢需 $O(N)$ 線性掃描. Skip List 在底層完整鏈結串列 (L1) 之上, 以擲硬幣般的機率為部分節點建立多層"快車道"指標 (L2, L3...), 將期望搜尋時間降至 $O(\log N)$. 以講義 P166 的具體結構為例:

```text
L3: Head ----------------------------> 50 ------------------------> NIL
L2: Head ---------> 20 --------------> 50 ---------> 70 ----------> NIL
L1: Head -> 10 ---> 20 ---> 30 ------> 50 ---------> 70 ---> 90 --> NIL
```

![Skip List 三層快車道範例 (成大講義 P166)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-skiplist.png)

圖 6.2 - Skip List 三層機率式快車道 (`10..90`), 讓有序鏈結串列的搜尋從 $O(N)$ 降至期望 $O(\log N)$ (成大講義 P166).

追蹤搜尋目標鍵 `30` 的過程: 從最高層 `L3` 的 `Head` 出發, 看見下一格是 `50 > 30`, 於是往下掉一層到 `L2`; 在 `L2` 往前跳到 `20 < 30`, 再看下一格 `50 > 30`, 於是掉到 `L1`; 在 `L1` 往右一步即命中 `30`! 不必從頭掃過 `10`, `20` 等所有中間節點.

選擇 Skip List 的更深層理由是 **無鎖並行 (Lock-Free Concurrency)** (P167). 平衡二元樹每次插入都可能引發跨越多個祖先節點的全域樹旋轉 (Tree Rotation), 在多執行緒環境下必須鎖住一大塊子樹甚至整棵樹; 相對地, Skip List 插入新節點只需修改緊鄰前驅的局部指標, 不牽動全域結構, 因此能直接利用 CPU 提供的硬體原子指令 **Compare-And-Swap (`CAS`)**:

```text
CAS(Memory_Address, Expected_Value, New_Value)
```

具體操作流程分為四步: (1) 執行緒讀取前驅節點當前的 `next` 指標 (例如指向 `50`); (2) 在私有記憶體建立新節點 `35` 並讓它的 `next` 指向 `50`; (3) 呼叫 `CAS(&node20.next, 50, &node35)` 嘗試原子地把指標切過去; (4) 如果中途沒有別的執行緒改動 `node20.next`, `CAS` 成功完成插入, 全程無需全域鎖; 若另一執行緒搶先插了 `30`, `node20.next` 已不再等於 `50`, `CAS` 安全失敗, 執行緒只需重新讀取新前驅並重試即可. (實務上 LevelDB 的 SkipList 採單寫多讀無鎖讀取, 多寫入者則由寫入佇列協調, 兼顧記憶體安全與高效能.)

## 3. 讀取路徑, MANIFEST 目錄與 Bloom Filter 的無偽陰性保證

LSM-Tree 把寫入變成了極致的順序追加, 但代價是同一份資料的新舊版本分散在記憶體與磁碟上的多個 SSTable 檔案裡. 我們接著追蹤讀取路徑如何一步步把目標鍵找回來, 以及如何避免無效的磁碟讀取 (P163, P168–P171).

### 3.1 六步驟讀取路徑與 L0 讀取危機

因為新資料永遠寫在最上層, 查詢目標鍵 $k$ 必須嚴格按照 **由新到舊** 的順序搜尋, 一旦在較新層級找到該鍵 (或找到其 Tombstone 墓碑) 就立刻停止並回傳 (P163):

1. 查詢記憶體中的 **Active MemTable**.
2. 若未命中, 查詢記憶體中的 **Immutable MemTable**.
3. 若未命中, 查詢記憶體中的 **Block Cache (LRU)**, 檢查熱門磁碟資料塊是否已在快取內.
4. 若未命中, 必須往下查磁碟上的 SSTable. 為了避免盲目開檔, 先在 RAM 中執行 **兩階段過濾 (Two-Step Filter)**: 先查 **MANIFEST 區間**, 再查 **Bloom Filter**.
5. 只有當兩階段過濾都通過時, 才發起昂貴的 **Disk I/O** 讀取目標 SSTable 的 Data Block.
6. 若該檔內仍無此鍵, 繼續沿 **L0 所有剩餘重疊檔案 -> L1 -> L2...** 級聯搜尋 (Cascade Search).

![LSM-Tree 六步驟讀取路徑視覺化 (成大講義 P163)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-lsm-read-path.png)

圖 6.3 - LSM-Tree 讀取路徑: 依序檢查 Active/Immutable MemTable, LRU Block Cache 與 RAM 中的 Bloom Filter, 通過檢查才對 L0/L1 SSTables 發起 Disk I/O (成大講義 P163).

為什麼單靠 **MANIFEST** 還不夠? MANIFEST (在 LevelDB 中維護整個資料庫檔案目錄, 並快取於 RAM) 記錄了每個 SSTable 的 File ID, 所屬 Level 以及關鍵的 **`[Min Key, Max Key]` 邊界** (P168). 在 L1 及更深層, 經過壓縮切分的同層檔案彼此區間不重疊, 透過 `[Min Key, Max Key]` 每層最多只會定位到 1 個候選檔案; **然而 L0 的檔案直接來自不同時間點的 MemTable Flush, 鍵值範圍高度重疊!** 假設 L0 有 $K = 8$ 個 SSTable, 範圍全都橫跨 `[A..Z]`, 當應用程式查詢一個根本不存在的鍵 `"Bob"` 時, `"Bob"` 會同時通過全部 8 個 L0 檔案的 MANIFEST 區間檢查, 迫使系統發起 $O(K)$ 次昂貴的磁碟讀取, 這就是講義 P169 所稱的 **讀取危機 (The Read Crisis)** ($O(K)$ Cascade).

### 3.2 Bloom Filter 原理, 實例推演與無偽陰性證明

為了解決查詢不存在鍵造成的 $O(K)$ 磁碟讀取災難, LevelDB 以極小容量的記憶體換取大幅減少的磁碟 I/O, 為每個 SSTable 建立專屬的 **布隆過濾器 (Bloom Filter, Bloom 1970)** 並快取於 RAM 中 (P169–P171).

一個標準 Bloom Filter 由兩個部分組成:
1. 一條長度為 $m$ 個位元的陣列 `B[0 .. m-1]`, 初始狀態全為 `0`.
2. $k$ 個相互獨立的雜湊函數 $h_1(x), h_2(x), \dots, h_k(x)$, 各自將任意鍵均勻映射到 $[0, m-1]$ 的整數索引.

套用講義 P170–P171 的具體範例 ($m = 8$ 個位元, 索引 `0` 到 `7`; $k = 3$ 個雜湊函數), 逐步追蹤插入與查詢:

- **插入 `"Alice"` (建表時執行)**: 計算三個雜湊值, 得到 $h_1(\text{"Alice"}) = 1$, $h_2(\text{"Alice"}) = 4$, $h_3(\text{"Alice"}) = 7$, 將這三個位置設為 `1`. 假設同一個 SSTable 裡的其他鍵已將索引 `3` 也設為 `1`, 此時位元陣列狀態如下:

```text
Index:  0   1   2   3   4   5   6   7
Bits : [0] [1] [0] [1] [1] [0] [0] [1]
            ^       ^   ^           ^
         Alice    other Alice     Alice
```

![Bloom Filter 插入 Alice 設定位元 1, 4, 7 (成大講義 P170)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-bloom-insert.png)

圖 6.4 - Bloom Filter 插入過程: 將 `"Alice"` 經 $h_1, h_2, h_3$ 映射至索引 `1, 4, 7` 並設為 `1` (成大講義 P170).

現在分別查詢三個不同的鍵, 觀察三種結果:

1. **查詢已存在的 `"Alice"` (True Positive)**: 計算得索引 `1, 4, 7`, 檢查 `B[1]=1, B[4]=1, B[7]=1` 全為 `1` -> 過濾器回傳 `1` (可能存在) -> 發起 Disk I/O 進磁碟順利讀回 `"Alice"`.
2. **查詢不存在的 `"Charlie"` (True Negative)**: 假設其雜湊為索引 `1, 2, 7`, 檢查發現 `B[2] == 0`! 只要有 **任何一個位元是 `0`**, 過濾器回傳 `0` -> **直接斷定 `"Charlie"` 絕對不在這個 SSTable, 立刻跳過 Disk I/O!**
3. **查詢未曾插入的 `"Bob"` (False Positive — 講義 P171 原例)**: `"Bob"` 從未寫入此 SSTable, 但它的三個雜湊位置碰巧也算出 `1, 4, 7`, 而這三個格子早已被 `"Alice"` 或其他鍵設成了 `1`! 過濾器檢查全為 `1` 便回傳 `1` (誤判存在). 系統因此對這個 SSTable 多做了一次 Disk I/O, 打開檔案比對真實鍵名後確認沒有 `"Bob"`, 最終仍回傳正確結果"找不到".

![Bloom Filter 查詢未插入鍵 Bob 發生偽陽性 (成大講義 P171)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-bloom-false-positive.png)

圖 6.5 - Bloom Filter 偽陽性成因: 未插入的 `"Bob"` 雜湊後恰好撞上已被其他鍵設為 `1` 的位元 `1, 4, 7`, 導致多一次無效 Disk I/O, 但絕不發生偽陰性 (成大講義 P171).

講義 P171 將 Bloom Filter 的根本保證濃縮成一句鐵律:

> Rule: False Positives are possible. False Negatives are strictly impossible.

#### 為什麼標準 Bloom Filter 嚴格不可能發生偽陰性 (False Negative)?

從狀態單調性可以直接證明: 在建立一個 SSTable 的 Bloom Filter 過程中, 陣列裡的每一個位元 **只允許從 `0` 轉變為 `1`, 永遠不會從 `1` 被重設回 `0`** (標準 Bloom Filter 不支援刪除操作, 而 LSM-Tree 的 SSTable 本身剛好也是建立後永不修改的不可變檔案, 兩者完美契合!). 因此, 只要某個鍵 $x$ 確實存在於該 SSTable 中, 它在建表階段就把 `B[h_1(x)]`,..., `B[h_k(x)]` 這 $k$ 個位元全部永久鎖定成 `1`; 往後查詢 $x$ 時, 這 $k$ 個位置絕不可能出現任何一個 `0`. 換句話說, **只要過濾器回傳 `0`, 該鍵必定不存在**, LevelDB 絕對不會因為相信 Bloom Filter 而漏掉真實存在的資料!

相對地, **偽陽性 (False Positive) 只影響效能 (多一次無效 Disk I/O), 絕不影響資料正確性**.

#### 偽陽性機率的數學推導與 LevelDB 實務數值

將 $n$ 個不同鍵插入長度為 $m$ 位元, 使用 $k$ 個獨立均勻雜湊函數的 Bloom Filter 中, 每一次雜湊寫入未命中特定某一格的機率是 $1 - \frac{1}{m}$. 經過 $n$ 個鍵共 $kn$ 次雜湊設位後, 任意單一位元仍保持為 `0` 的機率為:

$$
P(\text{某一位元仍為 } 0) = \left(1 - \frac{1}{m}\right)^{kn} \approx e^{-kn/m}
$$

因此該位元變成 `1` 的機率約為 $1 - e^{-kn/m}$. 查詢一個未插入鍵時, 其 $k$ 個位置全部碰巧撞上 `1` 的偽陽性機率約為:

$$
p_{\mathrm{fp}} \approx \left(1 - e^{-kn/m}\right)^k
$$

在固定每鍵配置位元數 $m/n$ 時, 對 $k$ 微分求最小值可得最佳雜湊個數 $k^* = \frac{m}{n}\ln 2 \approx 0.693 \cdot \frac{m}{n}$. 以 LevelDB 實務常用的每鍵 $m/n = 10\text{ bits}$ 配置驗算: 最佳雜湊函數個數 $k^* \approx 6.93$, 取整數 $k = 7$ 代入得:

$$
p_{\mathrm{fp}} \approx \left(1 - e^{-7/10}\right)^7 \approx (1 - 0.4966)^7 \approx 0.0082 \approx 0.82\%
$$

這代表每個鍵只要花區區 $10\text{ bits}$ 的 RAM, 就能替系統攔下超過 $99.1\%$ 針對不存在鍵的無效磁碟 I/O!

## 4. 控制熵增: Compaction, Min-Heap K-Way Merge 與 RUM Conjecture

如果只管不斷把 MemTable 刷成新的 L0 SSTable, 隨著時間推移會爆發三個問題: (1) L0 重疊檔案越來越多, 讀取延遲一路惡化; (2) 同一個鍵的舊版本不斷堆積佔滿磁碟空間; (3) 已刪除鍵的 Tombstone 永遠清不掉. 為了替混亂的檔案恢復秩序, 背景執行緒必須定期執行 **壓縮合併 (Compaction)** (P172–P174).

### 4.1 層級切分與 Min-Heap 加速 K-Way Merge

講義 P172 展示了從 L0 合併至 L1 的效果: L0 原先有三個鍵區間彼此重疊的檔案 `[10..50]`, `[40..90]` 與 `[80..120]`. Compaction 將這 $K = 3$ 個已排序檔案做 **多路歸併排序 (K-Way Merge-Sort)**, 一路去除被覆蓋的舊版本與可回收的 Tombstone, 並切分輸出為 L1 三個 **區間完全互不重疊** 的新 SSTable: `[10..39]`, `[40..79]` 與 `[80..120]`. 從 L1 開始, 任何單鍵查詢在該層透過 MANIFEST 範圍檢查最多只需檢查一個檔案.

![Compaction 將 L0 重疊區間歸併為 L1 不重疊區間 (成大講義 P172)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-compaction.png)

圖 6.6 - Compaction 壓縮合併: 將 L0 重疊的 `[10..50]`, `[40..90]`, `[80..120]` 透過 K-Way Merge 整理成 L1 互不重疊的區間 (成大講義 P172).

實作 K-Way Merge 面臨一個經典記憶體難題: 每個 SSTable 檔案都可能高達數十 MB, 記憶體根本裝不下全部 $K$ 個檔案, 要如何快速挑出當前全域最小鍵? (P173).

系統為每個輸入檔只配置一塊小型讀取緩衝區 (Stream Buffer), 並維護一個大小等於輸入檔數量 $K$ 的 **最小堆積 (Min-Heap)**, 堆中只存放每個緩衝區當下的頭端元素. 以講義 P173 的具體輸入追蹤前幾步:

- 初始緩衝區: Buffer 1 `[15, 40]`, Buffer 2 `[10, 45]`, Buffer 3 `[25, 30]`.
- 初始 Min-Heap 含三個頭端元素: `{10 (from B2), 15 (from B1), 25 (from B3)}`.
- Step 1: `Pop Min` 彈出全域最小值 `10` 寫入輸出檔案, 隨即從 Buffer 2 補進下一個元素 `45`, 堆調整為 `{15, 25, 45}`.
- Step 2: `Pop Min` 彈出 `15` 寫入輸出, 從 Buffer 1 補進 `40`, 堆調整為 `{25, 40, 45}`.
- Step 3–6: 依序彈出 `25` (補 `30`), `30`, `40`, `45`, 最終順序輸出完整有序序列 `[10, 15, 25, 30, 40, 45]`.

![Compaction K-Way Merge 使用 Min-Heap 合併三個有序緩衝區 (成大講義 P173)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-kway-minheap.png)

圖 6.7 - Min-Heap 驅動的 K-Way Merge: 僅在 RAM 維護各輸入檔頭端並以 $O(\log K)$ 彈出全域最小鍵 `10` 再補進 `45` (成大講義 P173).

原本每輸出一個元素都要線性比較全部 $K$ 個緩衝區頭端, 耗時 $O(K)$, 引入 Min-Heap 後降至 $O(\log K)$, 且記憶體佔用僅與 $K$ 成正比, 與檔案總容量無關.

### 4.2 RUM Conjecture: 沒有全能的儲存結構

將 B+ Tree 與 LSM-Tree 放在一起看, 會發現這不是誰淘汰誰, 而是物理定律下的權衡. Athanassoulis 等人 (2016) 提出 **RUM Conjecture (讀寫記憶體三難猜想)** (P174): 任何存取結構都無法同時最小化 **讀取開銷 (Read Overhead, R)**, **更新開銷 (Update Overhead, U)** 與 **記憶體/空間開銷 (Memory Overhead, M)** 三項指標:

| 比較面向 | B+ Tree | LSM-Tree (如 LevelDB / RocksDB) |
| --- | --- | --- |
| 主要優化維度 | 最小化 **Read (R)** — 點查與範圍查穩定只需極少磁碟讀 | 最小化 **Update (U)** — 寫入轉為純順序追加 |
| 犧牲與補償方式 | 犧牲 **U** — 隨機就地覆寫造成頁面級寫入放大 ($\approx 40\times$) 與磁頭尋道 | 犧牲原生 **R** (多檔級聯搜尋) 與背景 Compaction I/O; 額外投入 **M** (Bloom Filters, Block Cache) 補救讀取效能 |
| 典型適用負載 | 讀取密集, 需要穩定低延遲點查的傳統 OLTP 資料庫 | 寫入密集, 大量時序/日誌/事件攝取與分散式寬欄儲存引擎 |

## 5. 從單機引擎走向分散式架構: Apache HBase 與 `.META.` 快取

LevelDB 解決了單機高效寫入的問題, 但資料量擴展到數百 TB 時, 單台硬碟再快也裝不下. **Apache HBase** (靈感源自 Google Bigtable, Chang et al. 2006) 在每台工作節點上沿用與 LevelDB 同源的 LSM-Tree 儲存引擎, 往上加上寬欄資料模型, 範圍分區與分散式協調, 構建成可橫向擴展的分散式 NoSQL 資料庫 (P157, P175–P181).

### 5.1 寬欄資料模型與術語對應

講義 P175 將 HBase 的資料模型定義為一張 **稀疏, 分散式, 持久的多維排序映射 (A sparse, distributed, persistent multi-dimensional sorted map)**:

$$
(\text{Row Key}, \text{Column Family}:\text{Qualifier}, \text{Timestamp}) \mapsto \text{Value}
$$

這張表和傳統關聯式表格有兩個顯著差異:
1. **無固定綱要且高度稀疏 (Schema-less & Sparse)**: 同一列可以動態新增數百萬個欄位, 沒有寫值的 `NULL` 欄位 **完全不佔任何磁碟空間**.
2. **內建時間維度版本控制 (Versioning / MVCC)**: 講義 P175 原例中, `user_999` 同時保留 `t=105` (`name: "Alice", city: "TPE", clicks: 42`) 與 `t=101` (`name: "Alice", city: "TNN", clicks: 10`) 兩個歷史版本, 呼應 [Chapter 05](05-consistency-replication-transactions.md) 的多版本觀念, 非常適合網頁索引, IoT 時序資料與金融稽核日誌.

對照單機 LSM-Tree 與 HBase 的術語, 其實就是同一套機制換了名稱 (P179): LevelDB 的 `WAL` 對應 HBase 的 **`HLog`** (新版官方文件已通稱 WAL); `MemTable` 對應 **`MemStore`**; 不可變的 `SSTable` 對應 **`HFile`** (存放在下一章介紹的底層 HDFS 上).

### 5.2 分區策略: 為什麼 HBase 選 Range Partitioning 而不是 DHT?

要把一張巨型資料表切分到數百台伺服器, 我們在 [Chapter 04](04-peer-to-peer-gossip.md) 學過 Chord 與 CAN 等分散式雜湊表 (DHT). 為什麼 HBase 不直接把 Row Key 丟進 DHT 環上分片? (P176).

- **DHT (雜湊分區) 的缺點**: 雜湊函數會把相鄰的 Row Key (例如 `user_100`, `user_101`,..., `user_200`) 均勻打散到全球完全不同的節點上, 徹底 **破壞資料局部性 (Data Locality)**. 一旦應用需要執行範圍掃描 (Range Scan, 例如"查出 `user_100` 到 `user_200` 的所有紀錄"), 系統只能對全叢集發起廣播查詢, 效能崩潰.
- **HBase Regions (範圍分區) 的優勢**: HBase 按照 Row Key 的字典序, 將整張表切成一段段連續區間, 每個區間稱為一個 **Region**, 交由一台 **RegionServer** 掌管. 相鄰的列自然留在同一台伺服器的相鄰 HFile 區段中, 掃描 `user_100` 到 `user_200` 只需順序讀取極少數 Region, 效率極高. (工程上要注意的副作用是: 如果使用單調遞增的 Row Key 如純時間戳, 所有最新寫入都會湧向最後一個 Region 造成寫入熱點, 實務常透過加鹽 Salting 或反轉位元前綴來分散流量.)

### 5.3 路由核心: `.META.` 表邊界與用戶端快取生命週期

既然 HBase 放棄了 DHT 覆疊路由, 用戶端手裡拿著一個 Row Key (例如 `"Amy"`), 要怎麼知道該連去哪一台 RegionServer? 答案是採用類似 B-Tree 根目錄的階層式索引: **ZooKeeper + `.META.` 表** (註: HBase 0.96+ 將 `.META.` 更名為 `hbase:meta`, 講義 P177–P179 沿用經典命名 `.META.`).

#### `.META.` 表的結構與關鍵架構邊界

`.META.` 本身就是一張標準的 HBase 資料表, 專門記錄全叢集每一個 Region 落在哪台 RegionServer 上 (P178). 它的 Row Key 嚴格按照以下三欄字典序排列:

```text
[Table Name] , [Region Start Key] , [Region ID]
```

以講義 P178 原例為例, 這張目錄表記錄了一筆資料:
- Row Key: `User,Alice,123`
- Column Family `info`: `regioninfo = [Alice, Bob)`, `server = 192.168.1.50`, `startcode = 1693527890`

因為依 `(Table, StartKey)` 嚴格排序, 用戶端查詢 `"Amy"` 時只需做快速的二元前綴搜尋, 立刻比對出 `"Alice" <= "Amy" < "Bob"`, 鎖定負責人為 `192.168.1.50`.

這裡藏著一個極為關鍵的 **架構邊界 (Architecture Boundary, P178)**: **`.META.` 只追蹤 Region 層級的邊界與 RegionServer IP, 絕對不追蹤單機內部個別 HFile (SSTable) 的鍵範圍!** 原因很實際: 每台 RegionServer 隨時都在執行 MemStore Flush 與背景 Compaction, 每秒都在建立與刪除大量 HFile. 如果每產生或合併一個 HFile 都要回頭更新集中式的 `.META.` 表, 全叢集就會被中繼資料更新流量直接癱瘓. 個別 HFile 的鍵範圍與過濾只屬於該 RegionServer 本地 LSM 引擎的職責, 完全不暴露給 `.META.`.

![HBase 透過 ZooKeeper 與 .META. 定位目標 RegionServer (成大講義 P177)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-hbase-meta-routing.png)

圖 6.8 - HBase 階層式路由: Client 先向 ZooKeeper 取得 `.META.` 位址, 再查 `.META.` 鎖定目標 RegionServer 後直接讀寫 (成大講義 P177).

#### 用戶端 `.META.` 快取 (`.META.` Cache) 的完整運作與失效恢復

下一個自然的問題是: 如果全公司一萬個用戶端每次讀寫之前都要先問 ZooKeeper, 再問 `.META.`, 那 ZooKeeper 與 `.META.` 豈不立刻變成整個叢集的單點瓶頸?

HBase 靠 **用戶端本地 `.META.` 快取 (Client-Side Caching)** 徹底將控制面移出熱路徑 (P177, P179). 完整生命週期分為三個階段, 以具體查詢 `"Amy"` 追蹤:

1. **冷啟動查詢 (Cold Start / Cache Miss)**: 用戶端剛啟動時本地快取為空. 它先問 **ZooKeeper**"`.META.` 表目前由哪台伺服器託管?"取得 `.META.` 位址後, 向 `.META.` 查詢 `"Amy"` 所屬 Region, 得知 `[Alice, Bob) -> 192.168.1.50`, 並立刻把這筆映射 **快取在用戶端自己的 RAM** 中.
2. **穩態直接 I/O (Direct I/O)**: 接下來用戶端連續送出 10,000 筆針對 `"Amy"`, `"Anna"`, `"Ben"` 等落於 `[Alice, Bob)` 區間的讀寫請求時, **完全不再經過 ZooKeeper, 也不再經過 `.META.`!** 每次都從本地 RAM 快取查出 `192.168.1.50`, 直接連線到目標 RegionServer 執行本地 LSM 讀寫, 吞吐量隨 RegionServer 數量線性擴展.
3. **過時快取恢復 (Stale Cache Recovery)**: 假設後來 `192.168.1.50` 當機, 或者 `[Alice, Bob)` 因為資料過大觸發分裂 (Split) 並由 HMaster 負載平衡搬遷到了新伺服器 `192.168.1.52`. 此時用戶端本地快取仍記著舊的 `192.168.1.50`. 當用戶端照舊直連 `192.168.1.50` 時, 會收到連線失敗或 Region 已移走的錯誤 (`NotServingRegionException`); 用戶端函式庫被動偵測到快取過時, 立即作廢這筆舊紀錄, 重新詢問 `.META.` (若連 `.META.` 所在節點都換了才再重問 ZooKeeper), 把新的 `[Alice, Bob) -> 192.168.1.52` 寫入本地快取, 並自動重試原本的讀寫請求!

```mermaid
sequenceDiagram
    participant C as HBase Client (本地 .META. RAM 快取)
    participant ZK as ZooKeeper
    participant M as .META. Table
    participant RS1 as RegionServer 1 (.50)
    participant RS2 as RegionServer 2 (.52)
    Note over C: 階段 1：冷啟動 (Cache Miss)
    C->>ZK: 1. 查詢 .META. 位址
    ZK-->>C: 2. 回傳 .META. IP
    C->>M: 3. 查詢 Row Key "Amy"
    M-->>C: 4. [Alice, Bob) 位於 .50
    Note over C: 快取 [Alice, Bob) → .50 於 RAM
    Note over C: 階段 2：穩態 Direct I/O (略過 ZK 與 .META.)
    C->>RS1: 5. 直接讀寫 "Amy" (數千次請求皆直連)
    RS1-->>C: 成功回應
    Note over RS1,RS2: 階段 3：Region 搬遷或 .50 當機，移交給 .52
    C->>RS1: 6. 依過時快取直連 .50
    RS1-->>C: 連線失敗 / NotServingRegion
    Note over C: 偵測 Stale Cache，主動重新整理
    C->>M: 7. 重新查詢 [Alice, Bob) 最新位置
    M-->>C: 8. 已移至 .52 (更新本地快取)
    C->>RS2: 9. 直接重試讀寫 "Amy"
    RS2-->>C: 成功回應
```

圖 6.9 - HBase `.META.` 快取失效恢復 (Stale Cache Recovery) 時序: 冷啟動查一次, 穩態全面直連, 遇搬遷或故障才被動觸發 Stale Cache Recovery 重新查詢 (成大講義 P177, P179).

### 5.4 HMaster 協調與 HBase 的一致性邊界

最後把 HBase 放回前幾章建立的知識座標系裡定位 (P180–P181):

- **透過 ZooKeeper 防止腦裂與偵測故障**: **HMaster** 負責 Region 分配, 負載平衡與故障接管, 但完全不轉發資料讀寫流量. 叢集部署多台備援 HMaster, 透過 [Chapter 03](03-zookeeper.md) 的 ZooKeeper (ZAB 共識) 選出唯一 Active HMaster 防止腦裂; 每台 RegionServer 則在 ZooKeeper 上建立 **Ephemeral Node** 維持心跳. 一旦某台 RegionServer 當機且 Session 到期, 其暫存節點自動消失, Active HMaster 透過 Watch 立刻得知並將該機掌管的 Regions 重新指派到其他健康伺服器 (接著舊快取的用戶端便透過上述 Stale Cache Recovery 自動切換過去).
- **單列強一致 (Row-Level Strict Consistency / Linearizability)**: 不同於 Cassandra 或 DynamoDB 採用的最終一致性, HBase 對單一列提供線性一致性 — 任何成功寫入後, 後續讀取必然看到最新值. 之所以能做到這點, 關鍵在於 **每個 Region 同一時刻只由唯一一台 RegionServer 獨佔負責**: 針對同一列的所有讀寫都在同一台機器的記憶體與日誌上排隊序列化, 根本不會出現多台主節點並發寫入同一列的分歧.
- **放棄跨列分散式交易 (No Multi-Row 2PC)**: 相對地, HBase 原生 **不支援跨多列或多 Region 的 Two-Phase Commit (2PC)**. 原因直接呼應 [Chapter 05](05-consistency-replication-transactions.md): 跨節點 2PC 若搭配 2PL 網路鎖定, 會讓高吞吐的寫入流全面卡在跨網路等待與死鎖處理上, 直接抵銷掉底層費盡心思打造 LSM-Tree 所換來的寫入效能.

![HMaster Active/Backup 選主與 RegionServer Ephemeral 心跳 (成大講義 P180)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-hbase-hmaster-zk.png)

圖 6.10 - HBase 透過 ZooKeeper Quorum 維護唯一 Active HMaster 防腦裂, 並以 Ephemeral Node 心跳即時偵測 RegionServer 故障 (成大講義 P180).

## 6. 銜接下一章: HFile 實際存在哪裡?

本章提到 RegionServer 當機後, HMaster 會把原本屬於它的 Regions 指派給另一台活著的 RegionServer 接手. 問題來了: 如果剛才那台當機的 RegionServer 把 HFile 與 HLog 只存在自己的本地硬碟上, 機器死了之後接手的新伺服器要去哪裡拿資料? 答案是底層的分散式檔案系統 **HDFS**. [Chapter 07](07-hdfs-mapreduce-yarn-spark.md) 將展開 HDFS 如何保存與複寫這些大型底層檔案, 為何 NameNode 懼怕海量小檔案, 以及運行在 HDFS 之上的 MapReduce, YARN 與 Spark 運算堆疊.

## 7. 英文選擇題與逐項解析

### Q1 — LSM-Tree and Write Amplification

Why does an LSM-Tree dramatically outperform a traditional B+ Tree on write-heavy workloads under the External Memory Model?

- A. An LSM-Tree updates each 4 KB disk leaf block in place without using RAM buffers.
- B. An LSM-Tree converts random in-place updates into append-only sequential writes (WAL and batched MemTable flushes into immutable SSTables), amortizing disk I/O toward $O(1/B)$ per record.
- C. An LSM-Tree removes disk storage completely and keeps all data permanently inside CPU registers.
- D. An LSM-Tree disables background compaction so old versions and tombstones are never cleaned up.

**答案: B.** A: 就地覆寫 4 KB 葉區塊正是 B+ Tree 造成 $40\times$ 頁面寫入放大的根源. B: 將分散更新轉為順序追加 WAL 與批次刷寫有序不可變 SSTable, 大幅降低前景隨機尋道與頁面級寫入放大. C: 資料仍持久化於磁碟 SSTable 與 WAL. D: LSM-Tree 需要背景 Compaction 歸併重疊檔案並清除舊版本與墓碑.

### Q2 — LevelDB Bloom Filter no false negatives

In LevelDB's read path, why is it always safe to skip reading an SSTable from disk when its Bloom Filter returns `0` (negative)?

- A. Because a Bloom Filter has zero false positives and zero false negatives.
- B. Because bits in a standard Bloom Filter are only set from `0` to `1` and never cleared for an immutable SSTable, so if a key is present all its $k$ bit positions must be `1` — making False Negatives strictly impossible.
- C. Because the Bloom Filter stores a complete uncompressed copy of every key-value pair in RAM.
- D. Because Level 0 SSTables never have overlapping key ranges.

**答案: B.** A: 標準 Bloom Filter 允許偽陽性, 不是雙零誤差. B: 位元單調遞增且 SSTable 不可變, 已存在之鍵絕不可能查出 `0`, 故嚴格無偽陰性. C: 它僅為精簡的位元陣列而非完整資料副本. D: L0 正因直接來自 MemTable Flush 而有高度重疊區間, 才最需要 Bloom Filter 阻擋無效 I/O.

### Q3 — Bloom Filter False Positive consequence

Suppose `"Bob"` was never inserted into a LevelDB SSTable, yet all three hash positions of `"Bob"` land on `1` s previously set by `"Alice"` and other keys. What happens?

- A. LevelDB silently returns `"Alice"`'s value as if it belonged to `"Bob"`.
- B. LevelDB crashes and marks the SSTable corrupted.
- C. LevelDB performs one wasted disk read on that SSTable, verifies `"Bob"` is absent, and still returns the correct answer.
- D. LevelDB resets those three bits back to `0` so future queries will skip the file.

**答案: C.** A: 進入磁碟 Data Block 後會比對完整鍵名, 不會張冠李戴. B: 雜湊碰撞屬正常機率事件, 非檔案損毀. C: 偽陽性只帶來多一次無效 Disk I/O, 不破壞正確性. D: 若隨意把位元重設為 `0`, 會破壞 `"Alice"` 的位元並立刻製造出致命的偽陰性!

### Q4 — HBase `.META.` caching and architecture boundary

Which statement accurately describes the design of HBase's `.META.` table and client-side caching?

- A. `.META.` tracks every individual HFile's `[Min Key, Max Key]` range, and clients query ZooKeeper and `.META.` before every single read and write.
- B. `.META.` tracks Region-to-RegionServer mappings (not individual HFiles); clients heavily cache these mappings in local RAM for direct RegionServer I/O and refresh the cache only when a region moves or fails.
- C. `.META.` hashes Row Keys onto a Chord ring so adjacent keys live on different servers.
- D. HMaster proxies every read and write payload after checking `.META.`.

**答案: B.** A: HFile 隨 Flush 與 Compaction 頻繁異動, 寫進 `.META.` 且每次讀寫都查詢會直接癱瘓叢集. B: 完整吻合講義 P178–P179 的架構邊界與 Stale Cache Recovery 機制. C: HBase 採 Range Partitioning 保留範圍掃描局部性, 非 DHT 雜湊分散. D: Client 穩態直接連線 RegionServer, 不經過 HMaster 轉發資料流量.

### Q5 — WAL Group Commit dual triggers

Why does WAL Group Commit combine a Size-Bound trigger with a Time-Bound trigger?

- A. Size-Bound maximizes batch `fsync` amortization under high traffic, while Time-Bound bounds latency under low traffic so an isolated write does not wait indefinitely.
- B. Time-Bound permanently disables `fsync` whenever traffic is high.
- C. Size-Bound ensures every write triggers an immediate individual `fsync`.
- D. Dual triggers are used only inside the LRU Block Cache during reads.

**答案: A.** A: 高流量快速觸發容量門檻以均攤落盤成本, 低流量由計時器保底低延遲. B: 高流量仍依賴批次 `fsync` 保持久性. C: 逐筆 `fsync` 正是 Group Commit 要避免的瓶頸. D: 雙觸發用於寫入路徑的 WAL 落盤.

## 8. 來源與投影片對照

| 講義 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P156–P160 | 外部記憶體模型與 B+ Tree 寫入放大 | $100\text{ B}$ 更新覆寫 $4096\text{ B}$ 頁 ($40.96\times$ WA) 與千筆寫入對比 |
| P161–P165 | LSM-Tree 寫入路徑, Tombstone, WAL Group Commit 與雙觸發 | 圖 6.1, MemTable -> Immutable -> L0 SSTable, Size/Time 雙觸發 |
| P166–P167 | Skip List 快車道與 `CAS` 無鎖並行 | 3 層跳躍表 `10..90` 搜尋 `30`, `CAS` 指標切換與競爭重試 |
| P168–P171 | 讀取路徑, MANIFEST 兩段過濾與 Bloom Filter | 圖 6.2, `"Alice"` (`1,4,7`), `"Charlie"` 跳過, `"Bob"` 偽陽性與 $0.82\%$ 驗算 |
| P172–P174 | Compaction, Min-Heap K-Way Merge 與 RUM Conjecture | L0 重疊歸併成 L1 切分, 3 緩衝區 Min-Heap 逐步彈出, B+ vs LSM 比較表 |
| P175–P179 | HBase 寬欄模型, Regions vs DHT 與 `.META.` 快取 | 圖 6.3, `user_999` 多版本, `User,Alice,123`, Stale Cache Recovery |
| P180–P182 | HMaster/ZooKeeper 協調與單列強一致邊界 | Active/Backup HMaster 選主, 獨佔 RegionServer 與放棄跨列 2PC |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P156–P182.
- 經典論文背景: O'Neil et al. (1996) 提出 LSM-Tree; Pugh (1990) 提出 Skip List; Bloom (1970) 提出 Bloom Filter; Chang et al. (2006) Google Bigtable 奠定 HBase 寬欄與 `.META.` 路由架構; Athanassoulis et al. (2016) 提出 RUM Conjecture.

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的 B+ Tree 寫入放大, Bloom Filter 模擬與偽陽性率, 以及 K-Way Min-Heap 歸併算例.
