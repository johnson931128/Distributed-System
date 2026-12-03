# Chapter 06 — 儲存引擎與分散式寬欄資料庫 (LevelDB & HBase: Distributed Storage Engines)

本章對應成大 Distributed Systems 講義 P156–P182, 嚴格依投影片順序由底層單機儲存引擎一路推進至分散式 NoSQL 資料庫: 先從外部記憶體模型與 B+ Tree 的寫入放大痛點推導出 LevelDB 的 LSM-Tree 讀寫路徑, WAL Group Commit, Skip List 無鎖並行, MANIFEST 與 Bloom Filter, Compaction 與 RUM 猜想 (P159–P174); 再進入 Apache HBase 的寬欄模型, Range Partitioning, `.META.` 快取路由, ZooKeeper/HMaster 協調與一致性邊界 (P175–P182).

---

## 1. 為什麼寫入密集負載會拖垮傳統資料庫? 外部記憶體與 B+ Tree (P159–P160)

### 1.1 External Memory Model: CPU 幾乎免費, 磁碟 I/O 才是瓶頸 (P159)

> **External Memory Model (外部記憶體模型)**: 分析儲存系統時不以 CPU 運算次數為主導, 而是視 CPU 幾乎免費, 將記憶體與磁碟之間以固定區塊 $B$ (常見 $4\text{ KB} = 4096\text{ bytes}$) 交換資料的 **磁碟 I/O 次數** 視為絕對瓶頸.

由於硬體強制每次最少讀寫一整個區塊 $B$, 造成兩種存取模式的效能天壤之別:
- **隨機 I/O (Random I/O)**: 紀錄分散在磁碟不同位置, 傳統硬碟得反覆移動磁頭尋道, 每筆紀錄約耗 $O(1)$ 次區塊 I/O.
- **順序 I/O (Sequential I/O)**: 先在記憶體累積多筆紀錄, 湊滿整個區塊 $B$ 再連續寫盤, 每筆紀錄均攤降至 $O(1/B)$ 次區塊 I/O, 吞吐量高出數十至上百倍.

### 1.2 B+ Tree 的就地更新與寫入放大困境 (P160)

> **Buffer Pool (緩衝池)**: B+ Tree 將根節點與多數內部節點常駐 RAM 中, 讓單筆查詢大多只需存取一次磁碟葉節點, 極擅長讀取密集 (Read-Heavy) 負載.

> **In-Place Update (就地更新)**: 直接覆寫磁碟上原本存放該鍵值的那一個 $4\text{ KB}$ 實體葉區塊.

> **Write Amplification (WA, 寫入放大)**: 實體磁碟實際寫入位元組數與應用邏輯修改位元組數的比值.

面對高速寫入密集 (Write-Heavy) 串流 (如感測器遙測, 點擊日誌, 稽核紀錄) 時, B+ Tree 的就地更新會造成驚人的頁面級寫入放大 (P160):

> To update 100 bytes of data, the hardware forces us to rewrite the entire 4096-byte leaf block!

$$
\mathrm{WA}_{\text{page}} = \frac{\text{實體磁碟寫入大小}}{\text{邏輯資料更新大小}} = \frac{4096\text{ bytes}}{100\text{ bytes}} = 40.96\times \approx 40\times
$$

**具體負載算例**: 假設系統每秒湧入 $1{,}000$ 筆各 $100\text{ bytes}$ 的分散鍵值更新 (有效邏輯資料僅 $100\text{ KB}$). 在 B+ Tree 上若這 $1{,}000$ 筆散落於 $1{,}000$ 個不同葉區塊, 硬碟必須執行 $1{,}000$ 次隨機覆寫, 總實體寫入暴增為 $1{,}000 \times 4096\text{ bytes} \approx 4.1\text{ MB}$ (高達約 40 倍放大加上千次隨機尋道).

---

## 2. 推導 LSM-Tree: 讀寫路徑, WAL Group Commit 與 Skip List (P161–P167)

> **LSM-Tree (Log-Structured Merge-Tree, 日誌結構合併樹, O'Neil et al., 1996)**: 徹底放棄就地更新, 將所有新增, 更新與刪除全部轉成 **順序追加 (Append-Only Sequential I/O)**, 在維持資料可搜尋的前提下逼近均攤 $O(1/B)$ 的寫入效率.

### 2.1 LSM-Tree 寫入路徑與不可變設計 (P161–P162)

> **WAL (Write-Ahead Log, 預寫日誌)**: 寫入記憶體前先順序追加 (`O_APPEND`) 至磁碟的日誌檔, 保障斷電崩潰時能從頭重播還原 (Durability).

> **MemTable / Immutable MemTable**: 常駐 RAM 的有序緩衝表 (以 Skip List 實作); 達容量上限 $M$ 後凍結為唯讀的 Immutable MemTable 交由背景刷盤.

> **SSTable (Sorted String Table, 排序字串表)**: 磁碟上內部依鍵排好序且建立後永不修改的 **不可變 (Immutable)** 資料檔.

![LSM-Tree 寫入路徑視覺化: RAM 與 Disk 分工 (成大講義 P162)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-lsm-write-path.png)

> 圖 6.1 — LSM-Tree 寫入路徑: 前景先順序追加 WAL 再寫入 Active MemTable, 達上限 $M$ 凍結為 Immutable 後背景順序刷寫成 L0 SSTable (成大講義 P162).

**單筆寫入 `(key, value)` 的四個標準步驟**:
1. **順序寫入 WAL**: 以 `O_APPEND` 追加至磁碟 WAL 檔以確保斷電持久性.
2. **插入 Active MemTable**: 寫入 RAM 中的有序 Active MemTable 後, 即可立刻回覆用戶端成功 (全程零隨機磁碟尋道!).
3. **達上限凍結切換** (容量 $M$): Active MemTable 滿額時瞬間凍結為唯讀 Immutable MemTable, 並立即開出全新空白 Active MemTable 繼續承接前景寫入.
4. **背景順序刷寫 (Flush)**: 背景執行緒將整份已排序的 Immutable MemTable 連續寫成一個不可變的 **L0 SSTable**; 刷完後對應那段舊 WAL 即可安全刪除.

**不可變磁碟檔如何處理"更新"與"刪除"?**
- **更新 (Update)**: 不去修改舊 SSTable, 直接往 MemTable 追加一筆帶較新序號 (Sequence Number) 的新紀錄; 讀取時只要由新到舊找, 第一筆命中的就是最新版.
- **刪除 (Delete)**: 同樣不抹除舊檔, 而是追加一筆特殊的 **墓碑標記 (Tombstone)**; 讀取遇到墓碑即回傳不存在, 真正空間回收留待第 4 節的背景 Compaction 統一清除.

> 技術邊界: LSM-Tree 消除了前景隨機寫入與單頁 $40\times$ 放大, 但並非 "零寫入放大" — 背景 Compaction 在多層歸併時仍會重複讀寫資料, 相當於將成本轉移到背景大塊順序 I/O 以換取極致前景寫入吞吐.

### 2.2 LSM-Tree 六步驟讀取路徑總覽 (P163)

寫入變快了, 代價是同一鍵的新舊版本分散在記憶體與磁碟多層檔案中. 查詢目標鍵 $k$ 必須嚴格 **由新到舊** 依序查找, 一旦命中 (或遇到 Tombstone) 立即停止 (P163):

> **LRU Block Cache (最近最少使用區塊快取)**: 常駐 RAM 的熱點資料快取, 暫存近期常被讀取的磁碟 SSTable 資料區塊.

![LSM-Tree 六步驟讀取路徑視覺化 (成大講義 P163)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-lsm-read-path.png)

> 圖 6.2 — LSM-Tree 六步驟讀取路徑: 依序檢查 Active/Immutable MemTable, Block Cache 與 RAM 中的過濾器, 最後才對磁碟 SSTables 發起 I/O (成大講義 P163).

1. 查詢記憶體中的 **Active MemTable**.
2. 未命中 -> 查詢記憶體中的 **Immutable MemTable**.
3. 未命中 -> 查詢記憶體中的 **Block Cache (LRU)**.
4. 未命中 -> 在 RAM 中執行 **檔案過濾檢查** (MANIFEST 區間與 Bloom Filter, 詳見第 3 節) 避開無效磁碟讀.
5. 過濾器判定可能存在 -> 發起 **Disk I/O** 讀取目標 SSTable 的 Data Block.
6. 該檔仍無此鍵 -> 依 **L0 所有重疊檔案 -> L1 -> L2 ...** 級聯搜尋 (Cascade Search).

### 2.3 WAL 效能悖論: Group Commit 與雙觸發機制 (P164–P165)

看到 2.1 步驟 1"每筆寫入先寫磁碟 WAL 再寫 MemTable", 馬上會浮現一個疑問: **既然每筆寫入都要碰磁碟, 記憶體 MemTable 的速度優勢豈不是被 WAL 拖垮了?** 這就是講義 P164 的 **WAL 效能悖論 (The WAL Performance Paradox)**.

> **`fsync`**: 強制作業系統將核心頁快取中的資料真正刷寫進實體非揮發磁碟的系統呼叫, 才是寫入路徑上真正的效能殺手.

> **Group Commit (群組提交)**: 面對高併發寫入時, 刻意將第一筆寫入延遲一個極短時間窗口, 將同時湧入的多筆並行請求打包成單一連續區塊, **只呼叫一次 `fsync`** 集體提交, 均攤昂貴的落盤開銷.

但如果半夜低流量時只有一筆孤立寫入, 傻等批次湊滿反而會造成嚴重延遲! 因此實務上搭配 **雙觸發機制 (Dual Triggers, P165)**:
1. **容量門檻觸發 (Size-Bound)**: 累積批次一達大小上限 (如 $64\text{ KB}$) 立刻呼叫 `fsync`. 高流量下快速滿額, 最大化批次均攤吞吐量.
2. **時間上限觸發 (Time-Bound)**: 嚴格計時器一到期 (如數毫秒), 就算只有 1 筆孤立請求也立刻 `fsync`. 低流量下雖無法均攤, 但閒置磁碟可輕鬆吸收並守住低延遲.

### 2.4 MemTable 內部結構: Skip List 與無鎖 CAS (P166–P167)

MemTable 必須在 RAM 中隨時維持有序, 才能凍結後直接順序刷出 SSTable. 為何 LevelDB 選擇 **跳躍表 (Skip List)** 而非紅黑樹 / AVL 樹? (P166–P167)

> **Skip List (跳躍表, Pugh 1990)**: 在底層有序鏈結串列 (`L1`) 之上, 以機率方式建立多層"快車道"索引 (`L2`, `L3`...), 將鏈結串列搜尋從 $O(N)$ 降至期望 $O(\log N)$.

![Skip List 三層快車道範例 (成大講義 P166)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-skiplist.png)

> 圖 6.3 — Skip List 三層快車道 (`10..90`) (成大講義 P166).

```text
L3: Head ----------------------------> 50 ------------------------> NIL
L2: Head ---------> 20 --------------> 50 ---------> 70 ----------> NIL
L1: Head -> 10 ---> 20 ---> 30 ------> 50 ---------> 70 ---> 90 --> NIL
```

**搜尋目標鍵 `30` 的逐步追蹤**:
1. 從最高層 `L3` 的 `Head` 往右看, 下一格 `50 > 30` (走過頭), 往下掉一層到 `L2`.
2. 在 `L2` 往右跳到 `20 < 30`; 再看下一格 `50 > 30`, 往下掉一層到 `L1`.
3. 在 `L1` 往右走一步直接命中 `30`! 全程跳過了 `10` 等中間節點.

**勝過平衡樹的關鍵 — 無鎖並行 (Lock-Free Concurrency, P167)**:
平衡二元樹插入時可能觸發牽連多個祖先節點的 **全域樹旋轉 (Tree Rotation)**, 必須鎖住整塊子樹; 反觀 Skip List 插入只需改動緊鄰前驅的局部指標, 可直接以 CPU 硬體原子指令 **`CAS`** 完成:

> **CAS (Compare-And-Swap, 比較並交換)**: CPU 原生原子指令 `CAS(Memory_Address, Expected_Value, New_Value)` — 僅當記憶體位址現值等於預期值時, 才原子性寫入新值, 否則失敗.

**用 `CAS` 無鎖插入新節點 `35` (目標插在 `20` 與 `50` 之間) 的四步驟**:
1. **讀取現狀**: 執行緒讀取前驅 `node20.next`, 得到目前指向 `50`.
2. **私有準備**: 在私有記憶體建立新節點 `35`, 並令 `node35.next = 50`.
3. **原子切換**: 執行 `CAS(&node20.next, 50, &node35)` 嘗試原子性將指標切向 `35`.
4. **結果判定**: 若中途無其他執行緒改動 `node20.next`, `CAS` 成功 (全程無鎖!); 若另一執行緒剛搶先插入了 `30`, `node20.next` 已非 `50`, `CAS` 安全失敗, 執行緒只需重讀新前驅並重試即可. *(註: 實務 LevelDB 的 SkipList 採單寫多讀無鎖讀取, 多寫入者透過寫入佇列序列化協調.)*

---

## 3. 磁碟搜尋最佳化: MANIFEST 目錄與 Bloom Filter (P168–P171)

### 3.1 MANIFEST 兩階段過濾與 L0 讀取危機 (P168–P169)

> **MANIFEST (LevelDB) / Trailer (HBase)**: 常駐 RAM 的輕量檔案目錄, 記錄磁碟上每個 SSTable 的 File ID, 所屬 Level 以及關鍵的 **`[Min Key, Max Key]` 範圍邊界**.

有了 MANIFEST, 查詢磁碟 SSTable 時可先在 RAM 跑 **兩階段過濾 (Two-Step Filter, P168)**:
1. **Range Check (RAM)**: 檢查目標鍵是否落在該檔的 `[Min Key, Max Key]` 內; 若不在, 立刻跳過該檔!
2. **Bloom Filter (RAM)**: 若落在範圍內, 再查該檔專屬的 Bloom Filter; 若回 `0`, 立刻跳過該檔!
3. **Disk I/O**: 唯有兩關皆通過, 才真正去磁碟讀取 Data Block.

**為何光靠 MANIFEST 還會爆發讀取危機** ($O(K)$ Cascade, P169)?
在 L1 及以下層級, 同層 SSTable 鍵區間彼此不重疊, MANIFEST 每層最多鎖定 1 個檔案; **但 L0 的檔案直接來自不同時間點的 MemTable Flush, 鍵範圍高度重疊!** 若 L0 有 $K = 8$ 個區間皆橫跨 `[A..Z]` 的檔案, 查詢一個根本不存在的鍵 `"Bob"` 會同時通過全部 8 個檔案的 MANIFEST 檢查, 迫使系統白白做 $O(K)$ 次昂貴磁碟讀取!

### 3.2 Bloom Filter 原理, 實例推演與無偽陰性證明 (P169–P171)

> **Bloom Filter (布隆過濾器, Bloom 1970)**: 常駐 RAM 的機率式位元陣列 — 由長度為 $m$ 的位元陣列 `B[0..m-1]` (初值全 `0`) 與 $k$ 個獨立均勻雜湊函數 $h_1, \dots, h_k$ 組成, 用極少記憶體攔截對不存在鍵的無效 Disk I/O.

**套用講義 P170–P171 原例** ($m = 8$, 索引 `0..7`; $k = 3$):

1. **建表插入 `"Alice"`**: 算出 $h_1(\text{"Alice"}) = 1$, $h_2(\text{"Alice"}) = 4$, $h_3(\text{"Alice"}) = 7$, 將這三格設為 `1`. (假設同檔其他鍵已把索引 `3` 設為 `1`.)

   ```text
   Index:  0   1   2   3   4   5   6   7
   Bits : [0] [1] [0] [1] [1] [0] [0] [1]
               ^       ^   ^           ^
            Alice    other Alice     Alice
   ```

![Bloom Filter 插入 Alice 設定位元 1, 4, 7 (成大講義 P170)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-bloom-insert.png)

> 圖 6.4 — Bloom Filter 插入 `"Alice"`, 將對應索引 `1, 4, 7` 設為 `1` (成大講義 P170).

2. **三種查詢結果對照**:
   - **查已存在的 `"Alice"` (True Positive)**: 雜湊得 `1, 4, 7`, `B[1]=B[4]=B[7]=1` 全為 `1` -> 回傳 `1` (可能存在) -> 讀磁碟順利取回 `"Alice"`.
   - **查不存在的 `"Charlie"` (True Negative)**: 假設雜湊得 `1, 2, 7`, 檢查發現 `B[2] == 0` -> **只要有任一格為 `0`, 回傳 `0` -> 絕對不存在, 立刻跳過 Disk I/O!**
   - **查未插入的 `"Bob"` (False Positive — 講義 P171 原例)**: `"Bob"` 從未插入, 但三個雜湊碰巧也落在已被 `"Alice"` 等鍵設成 `1` 的 `1, 4, 7` -> 過濾器誤判回傳 `1` -> 系統多做 **1 次無效 Disk I/O**, 打開磁碟區塊核對真實鍵名發現無 `"Bob"`, 最後仍回傳正確的"找不到"!

![Bloom Filter 查詢未插入鍵 Bob 發生偽陽性 (成大講義 P171)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-bloom-false-positive.png)

> 圖 6.5 — 偽陽性成因: 未插入的 `"Bob"` 碰巧撞上全為 `1` 的位元 `1, 4, 7`, 只多一次無效 Disk I/O (成大講義 P171).

> **Rule (P171)**: False Positives are possible. **False Negatives are strictly impossible.**

> **False Positive (偽陽性) vs False Negative (偽陰性)**: 偽陽性是指"其實不在卻誤報可能在"(只多做一次無效磁碟讀, 不影響正確性); 偽陰性是指"其實在卻誤報不在"(會導致漏讀資料, 標準 Bloom Filter 嚴格不可能發生!).

**為什麼標準 Bloom Filter 嚴格不可能發生偽陰性?**
因為建表過程每個位元 **只能從 `0` 變 `1`, 永不從 `1` 歸 `0`** (且 LSM-Tree 的 SSTable 剛好不可變, 無須刪除位元!). 只要鍵 $x$ 確實在檔內, 其 $k$ 個對應位元必永久鎖在 `1`, 查詢時絕不可能出現 `0`.

**偽陽性機率逐步推導與 LevelDB 實務驗算**:
1. 插入 $n$ 個鍵共做 $kn$ 次雜湊設位, 單次沒打中某特定位元的機率是 $1 - \frac{1}{m}$, 故該位元仍為 `0` 的機率為:

$$
P(\text{某一位元仍為 } 0) = \left(1 - \frac{1}{m}\right)^{kn} \approx e^{-kn/m}
$$

2. 該位元為 `1` 的機率約為 $1 - e^{-kn/m}$; 未插入鍵的 $k$ 個雜湊全撞上 `1` 的偽陽性率約為:

$$
p_{\mathrm{fp}} \approx \left(1 - e^{-kn/m}\right)^k
$$

3. 固定每鍵位元數 $m/n$ 對 $k$ 求極小值得最佳雜湊數 $k_{\mathrm{opt}} = \frac{m}{n} \ln 2 \approx 0.693 \cdot \frac{m}{n}$. 套用 LevelDB 實務配置 $m/n = 10\text{ bits/key}$, 得 $k_{\mathrm{opt}} \approx 6.93$, 取 $k = 7$:

$$
p_{\mathrm{fp}} \approx \left(1 - e^{-7/10}\right)^7 \approx (1 - 0.4966)^7 \approx 0.0082 \approx 0.82\%
$$

每鍵僅花 **10 bits RAM**, 就能擋掉超過 **99.1%** 針對不存在鍵的無效磁碟讀取!

---

## 4. 控制熵增: Compaction, Min-Heap K-Way Merge 與 RUM Conjecture (P172–P174)

如果只不斷 Flush 產生新的 L0 檔案, L0 重疊檔會無限增長, 舊版本與 Tombstone 也永不回收. 背景執行緒必須定期執行 **壓縮合併 (Compaction)** (P172–P173).

> **Compaction (壓縮合併)**: 背景將多個重疊的舊 SSTable 以多路歸併排序合而為一, 剔除過時舊版本與可回收 Tombstone, 輸出為下一層區間互不重疊的新 SSTable.

### 4.1 層級切分與 Min-Heap 加速 K-Way Merge (P172–P173)

![Compaction 將 L0 重疊區間歸併為 L1 不重疊區間 (成大講義 P172)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-compaction.png)

> 圖 6.6 — Compaction 把 L0 重疊的 `[10..50]`, `[40..90]`, `[80..120]` 歸併整理為 L1 互不重疊的 `[10..39]`, `[40..79]`, `[80..120]` (成大講義 P172).

> **Min-Heap (最小堆積)**: 一種能在 $O(\log K)$ 時間內彈出全域最小值並補入新元素的完全二元樹資料結構.

**實作挑戰 (P173)**: $K$ 個輸入 SSTable 檔案總體積遠大於 RAM, 無法全數載入記憶體, 如何高效率找出當前全域最小鍵?
- **解法**: 每個輸入檔只配一小塊串流讀取緩衝區 (Stream Buffer), 並在 RAM 中維護一個大小固定為 $K$ 的 **Min-Heap**, 僅放入每個緩衝區的頭端元素!

![Compaction K-Way Merge 使用 Min-Heap 合併三個有序緩衝區 (成大講義 P173)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-kway-minheap.png)

> 圖 6.7 — Min-Heap 驅動的 K-Way Merge: 僅在 RAM 維護各緩衝區頭端, 每步以 $O(\log K)$ 彈出全域最小鍵 (成大講義 P173).

**講義 P173 逐步追蹤 (Buffer 1: `[15, 40]`, Buffer 2: `[10, 45]`, Buffer 3: `[25, 30]`)**:
1. 初始 Min-Heap 存入三個頭端: `{10 (B2), 15 (B1), 25 (B3)}`.
2. **Step 1**: `Pop Min` 彈出 `10` 寫入新 SSTable, 立即從 Buffer 2 `Fetch Next` 補進 `45` -> 堆變為 `{15, 25, 45}`.
3. **Step 2**: `Pop Min` 彈出 `15` 寫入輸出, 從 Buffer 1 補進 `40` -> 堆變為 `{25, 40, 45}`.
4. **Step 3–6**: 依序彈出 `25` (補 `30`), `30`, `40`, `45`, 最終輸出有序序列 `[10, 15, 25, 30, 40, 45]`.
- **複雜度優勢**: 每輸出一筆從線性掃描 $O(K)$ 降至 $O(\log K)$, 且 RAM 佔用只與檔數 $K$ 成正比, 與檔案大小無關.

### 4.2 RUM Conjecture: 沒有全能的儲存結構 (P174)

> **RUM Conjecture (讀寫記憶體三難猜想, Athanassoulis et al., 2016)**: 任何資料存取結構都無法同時最小化 **Read (讀取開銷 R)**, **Update (更新開銷 U)** 與 **Memory (記憶體/空間開銷 M)** 三項指標, 必有取捨.

| 比較面向 | B+ Tree | LSM-Tree (LevelDB / RocksDB) |
| --- | --- | --- |
| **核心優化維度** | 最小化 **Read (R)** — 點查與範圍查穩定極少磁碟讀 | 最小化 **Update (U)** — 寫入全轉為順序追加 |
| **代價與補償手段** | 犧牲 **U** — 隨機就地更新造成約 $40\times$ 頁面放大與尋道 | 犧牲原生 **R** (多檔級聯查) 與背景 Compaction; 投入額外 **M** (Bloom Filters, Block Cache) 補償讀取 |
| **典型適用場景** | 讀取密集的傳統關聯式 OLTP 資料庫 | 寫入密集的時序, 日誌, 遙測與分散式寬欄儲存 |

---

## 5. 從單機引擎走向分散式架構: Apache HBase (P175–P181)

當資料量達數百 TB 超出單機容量時, **Apache HBase** (靈感源自 Google Bigtable, Chang et al., 2006) 在每台節點內部沿用與 LevelDB 同源的 LSM-Tree 引擎, 再往上疊加寬欄資料模型, 範圍分區, 階層路由與 ZooKeeper 協調 (P157, P175–P181).

### 5.1 寬欄資料模型與術語對應 (P175, P179)

> **Wide-Column Data Model (寬欄資料模型)**: 一張稀疏, 分散式, 持久的多維排序映射表 (Sparse, Distributed, Persistent Multi-dimensional Sorted Map):

$$
(\text{Row Key}, \text{Column Family}:\text{Qualifier}, \text{Timestamp}) \mapsto \text{Value}
$$

兩大核心特質:
1. **無固定綱要且高度稀疏 (Schema-less & Sparse)**: 單列可動態掛載數百萬欄位, 沒有值的 `NULL` 欄 **完全不佔任何磁碟空間**.
2. **內建時間維度版本控制 (MVCC)**: 如講義 P175 原例, `user_999` 同時存有 `t=105` (`name:"Alice", city:"TPE", clicks:42`) 與 `t=101` (`name:"Alice", city:"TNN", clicks:10`) 兩份歷史版本, 適合網頁索引, IoT 時序與金融稽核日誌.

**LevelDB 與 HBase 術語一對一對照 (P179)**:
- `WAL` $\leftrightarrow$ **`HLog`** (新版 HBase 官方文件通稱 `WAL`)
- `MemTable` $\leftrightarrow$ **`MemStore`**
- `SSTable` $\leftrightarrow$ **`HFile`** (實體存放在下一章的底層 HDFS 上)

### 5.2 分區策略: 為什麼 HBase 選 Range Partitioning 而不是 DHT?

*(對應成大講義 P176)*

> **Region / RegionServer**: HBase 依 Row Key 字典序將巨型資料表切分為一段段連續區間, 每段稱為一個 **Region**, 由唯一一台工作節點 **RegionServer** 獨佔管理.

為什麼 HBase 不用 [Chapter 04 的 DHT (Chord / CAN)](04-peer-to-peer-gossip.md) 做分片?
1. **DHT (雜湊分區) 的致命缺點**: 雜湊會把相鄰 Row Key (`user_100`, `user_101`, ..., `user_200`) 打散到全叢集不同機器, 徹底破壞 **資料局部性 (Data Locality)**; 若要做範圍掃描 (Range Scan), 只能廣播問全叢集, 效能崩潰.
2. **Range Partitioning (範圍分區) 的優勢**: 字典序相鄰的列自然集中在同一台 RegionServer 的相鄰 HFile 區段裡, 掃描 `user_100` 到 `user_200` 只需順序讀取極少數 Region, 效率極高. *(工程注意: 若 Row Key 採單調遞增純時間戳, 最新寫入會全擠向最後一個 Region 造成寫入熱點, 實務常以加鹽 **Salting** 或反轉前綴分散流量.)*

### 5.3 路由核心: `.META.` 表邊界與用戶端快取生命週期 (P177–P179)

> **`.META.` (`hbase:meta`)**: HBase 內建的特殊路由系統表 (註: HBase 0.96+ 更名為 `hbase:meta`, 講義沿用經典名稱 `.META.`), 像 B-Tree 根節點般記錄全叢集每個 Region 邊界對應哪台 RegionServer IP.

![HBase 透過 ZooKeeper 與 .META. 定位目標 RegionServer (成大講義 P177)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-hbase-meta-routing.png)

> 圖 6.8 — HBase 階層式路由: Client 先問 ZooKeeper 找到 `.META.` 所在節點, 再查 `.META.` 鎖定目標 RegionServer 直接讀寫 (成大講義 P177).

**`.META.` 結構與架構紅線 (P178)**:
- Row Key 嚴格依三欄字典序排列: `[Table Name], [Region Start Key], [Region ID]` (如 `User,Alice,123`), 對應 `info:regioninfo = [Alice, Bob)`, `info:server = 192.168.1.50`, `info:startcode = 1693527890`. 查 `"Amy"` 時做快速二元前綴搜尋即可鎖定 `[Alice, Bob) -> 192.168.1.50`.
- **關鍵架構邊界 (Architecture Boundary)**: **`.META.` 只追蹤 Region 層級邊界, 絕不追蹤單機內部個別 HFile 的鍵範圍!** 因為各 RegionServer 每秒都在 Flush 與 Compaction 頻繁增刪 HFile, 若每次異動都更新集中式 `.META.`, 全叢集將立刻癱瘓.

**用戶端 `.META.` 快取三階段生命週期 (P179, 以讀寫 `"Amy"` 為例)**:
1. **冷啟動 (Cold Start / Cache Miss)**: Client 本地快取為空, 先問 ZooKeeper 取得 `.META.` 位址 -> 再問 `.META.` 查出 `"Amy"` 落在 `[Alice, Bob) -> 192.168.1.50` -> 立刻 **重度快取在 Client 本地 RAM**.
2. **穩態直連 (Direct I/O)**: 往後對 `"Amy"`, `"Anna"`, `"Ben"` 發出數萬次讀寫, **完全不經 ZooKeeper 與 `.META.`**, 直接拿本地快取連線 `192.168.1.50` 執行 LSM 讀寫!
3. **過時快取恢復 (Stale Cache Recovery)**: 若 `192.168.1.50` 當機或 Region 分裂搬遷至 `192.168.1.52`, Client 拿舊快取直連 `.50` 會收到連線失敗 / `NotServingRegionException` -> 被動發現快取過時, 立刻作廢舊條目並重查 `.META.` (若連 `.META.` 都搬了才重問 ZooKeeper) -> 更新本地快取為 `.52` 並自動重試讀寫.

```mermaid
sequenceDiagram
    participant C as HBase Client (本地 .META. RAM 快取)
    participant ZK as ZooKeeper
    participant M as .META. Table
    participant RS1 as RegionServer 1 (.50)
    participant RS2 as RegionServer 2 (.52)
    Note over C: 階段 1: 冷啟動 (Cache Miss)
    C->>ZK: 1. 查詢 .META. 位址
    ZK-->>C: 2. 回傳 .META. IP
    C->>M: 3. 查詢 Row Key "Amy"
    M-->>C: 4. [Alice, Bob) 位於 .50
    Note over C: 快取 [Alice, Bob) -> .50 於 RAM
    Note over C: 階段 2: 穩態 Direct I/O (略過 ZK 與 .META.)
    C->>RS1: 5. 直接讀寫 "Amy" (數千次請求皆直連)
    RS1-->>C: 成功回應
    Note over RS1,RS2: 階段 3: Region 搬遷或 .50 當機, 移交給 .52
    C->>RS1: 6. 依過時快取直連 .50
    RS1-->>C: 連線失敗 / NotServingRegion
    Note over C: 偵測 Stale Cache, 重新查詢刷新
    C->>M: 7. 重新查詢 [Alice, Bob) 最新位置
    M-->>C: 8. 已移至 .52 (更新本地快取)
    C->>RS2: 9. 直接重試讀寫 "Amy"
    RS2-->>C: 成功回應
```

> 圖 6.9 — HBase `.META.` 快取與 Stale Cache Recovery 完整時序 (成大講義 P177, P179).

### 5.4 HMaster 協調與 HBase 的一致性邊界 (P180–P181)

> **HMaster**: HBase 叢集的管理主節點, 專責 Region 分配, 負載平衡與故障接管, **完全不經手日常資料讀寫流量**.

![HMaster Active/Backup 選主與 RegionServer Ephemeral 心跳 (成大講義 P180)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch06-hbase-hmaster-zk.png)

> 圖 6.10 — HBase 運用 ZooKeeper 選出唯一 Active HMaster 防腦裂, 並以 Ephemeral Node 心跳偵測 RegionServer 故障 (成大講義 P180).

**三項銜接前章的核心設計決策**:
1. **ZooKeeper 協調選主與故障接管 (P180)**:
   - 多台備援 HMaster 透過 [Ch03 的 ZooKeeper](03-zookeeper.md) 選出唯一 Active HMaster 防腦裂.
   - 每台 RegionServer 在 ZooKeeper 建立 **Ephemeral Node**; 一旦當機且 Session 到期, 節點自動消失, Active HMaster 立即透過 Watch 得知並重新指派 Regions 給健康伺服器.
2. **單列線性一致性 (Row-Level Strict Consistency / Linearizability, P181)**:
   - 不同於 Dynamo/Cassandra 的最終一致性, HBase 保證單列讀取必得最新成功寫入.
   - **原因**: 每個 Region 同一時刻只由 **唯一一台 RegionServer 獨佔負責**, 同一列的所有讀寫都在該單機序列化排隊, 絕無多主並行寫入分歧.
3. **刻意放棄跨列 2PC 分散式交易 (P181)**:
   - HBase 原生不支援跨多列或多 Region 的 [Ch05 Two-Phase Commit (2PC)](05-consistency-replication-transactions.md#6-跨節點分散式交易-two-phase-commit-2pc-與並行控制的整合).
   - **原因**: 2PC 搭配跨網鎖定 (2PL) 會徹底拖垮 LSM-Tree 費盡心思換來的高吞吐寫入優勢.

---

## 6. 銜接下一章: HFile 實際存在哪裡? (P182)

當某台 RegionServer 當機, HMaster 把它的 Region 移交給另一台活著的 RegionServer 接手時, 新伺服器去哪裡拿原本的 `HFile` 與 `HLog`? 答案是底層分散式檔案系統 **HDFS**. [Chapter 07 — HDFS, MapReduce, YARN 與 Spark](07-hdfs-mapreduce-yarn-spark.md) 將揭曉 HDFS 的大檔複寫與 NameNode 小檔案瓶頸, 以及建構其上的大數據運算堆疊.

---

## 7. 英文選擇題與逐項解析

### Q1 — LSM-Tree and Write Amplification

Why does an LSM-Tree dramatically outperform a traditional B+ Tree on write-heavy workloads under the External Memory Model?

- A. An LSM-Tree updates each 4 KB disk leaf block in place without using RAM buffers.
- B. An LSM-Tree converts random in-place updates into append-only sequential writes (WAL and batched MemTable flushes into immutable SSTables), amortizing disk I/O toward $O(1/B)$ per record.
- C. An LSM-Tree removes disk storage completely and keeps all data permanently inside CPU registers.
- D. An LSM-Tree disables background compaction so old versions and tombstones are never cleaned up.

**答案: B.**
- A: 就地覆寫 4 KB 葉頁正是 B+ Tree 產生約 $40\times$ 寫入放大的元兇.
- B: 正確. 將隨機就地更新轉為順序追加 WAL 與批次有序刷盤, 均攤 I/O 逼近 $O(1/B)$.
- C: 資料仍持久存於磁碟 SSTable 與 WAL.
- D: LSM-Tree 需要背景 Compaction 整理重疊檔並清理舊版與墓碑.

### Q2 — LevelDB Bloom Filter no false negatives

In LevelDB's read path, why is it always safe to skip reading an SSTable from disk when its Bloom Filter returns `0` (negative)?

- A. Because a Bloom Filter has zero false positives and zero false negatives.
- B. Because bits in a standard Bloom Filter are only set from `0` to `1` and never cleared for an immutable SSTable, so if a key is present all its $k$ bit positions must be `1` — making False Negatives strictly impossible.
- C. Because the Bloom Filter stores a complete uncompressed copy of every key-value pair in RAM.
- D. Because Level 0 SSTables never have overlapping key ranges.

**答案: B.**
- A: 標準 Bloom Filter 允許偽陽性.
- B: 正確. 位元單調從 `0` 變 `1` 且 SSTable 不可變, 故嚴格不可能發生偽陰性.
- C: 它只是精簡位元陣列, 非完整資料副本.
- D: L0 正因鍵區間高度重疊才最仰賴 Bloom Filter.

### Q3 — Bloom Filter False Positive consequence

Suppose `"Bob"` was never inserted into a LevelDB SSTable, yet all three hash positions of `"Bob"` land on `1` s previously set by `"Alice"` and other keys. What happens?

- A. LevelDB silently returns `"Alice"`'s value as if it belonged to `"Bob"`.
- B. LevelDB crashes and marks the SSTable corrupted.
- C. LevelDB performs one wasted disk read on that SSTable, verifies `"Bob"` is absent, and still returns the correct answer.
- D. LevelDB resets those three bits back to `0` so future queries will skip the file.

**答案: C.**
- A: 讀入磁碟區塊後會核對完整鍵名, 絕不張冠李戴.
- B: 雜湊碰撞為正常機率事件, 非資料損毀.
- C: 正確. 偽陽性只多耗一次無效 Disk I/O, 不破壞正確性.
- D: 重設位元會破壞 `"Alice"` 並製造致命偽陰性.

### Q4 — HBase `.META.` caching and architecture boundary

Which statement accurately describes the design of HBase's `.META.` table and client-side caching?

- A. `.META.` tracks every individual HFile's `[Min Key, Max Key]` range, and clients query ZooKeeper and `.META.` before every single read and write.
- B. `.META.` tracks Region-to-RegionServer mappings (not individual HFiles); clients heavily cache these mappings in local RAM for direct RegionServer I/O and refresh the cache only when a region moves or fails.
- C. `.META.` hashes Row Keys onto a Chord ring so adjacent keys live on different servers.
- D. HMaster proxies every read and write payload after checking `.META.`.

**答案: B.**
- A: 追蹤個別 HFile 且每筆讀寫都查 `.META.` 會立刻癱瘓叢集.
- B: 正確吻合講義 P178–P179 的架構邊界與 Stale Cache Recovery 機制.
- C: HBase 採 Range Partitioning, 非 DHT 雜湊分散.
- D: Client 穩態直連 RegionServer, 不經過 HMaster.

### Q5 — WAL Group Commit dual triggers

Why does WAL Group Commit combine a Size-Bound trigger with a Time-Bound trigger?

- A. Size-Bound maximizes batch `fsync` amortization under high traffic, while Time-Bound bounds latency under low traffic so an isolated write does not wait indefinitely.
- B. Time-Bound permanently disables `fsync` whenever traffic is high.
- C. Size-Bound ensures every write triggers an immediate individual `fsync`.
- D. Dual triggers are used only inside the LRU Block Cache during reads.

**答案: A.**
- A: 正確. 高流量靠容量上限均攤 `fsync`, 低流量靠時間上限保底低延遲.
- B: 高流量仍需批次 `fsync`.
- C: 逐筆 `fsync` 正是 Group Commit 要消除的瓶頸.
- D: 雙觸發用於寫入路徑的 WAL 落盤.

---

## 8. 來源與投影片對照

| 講義頁碼 | 投影片主題 | 本章對應算例與圖解 |
| --- | --- | --- |
| P156–P160 | 外部記憶體模型與 B+ Tree 寫入放大 | $100\text{ B}$ 更新覆寫 $4096\text{ B}$ 頁 ($40.96\times$ WA) 與千筆寫入對比 |
| P161–P165 | LSM-Tree 寫入/讀取路徑, WAL Group Commit 與雙觸發 | 圖 6.1–6.2, MemTable -> Immutable -> L0 SSTable, Size/Time 雙觸發 |
| P166–P167 | Skip List 快車道與 `CAS` 無鎖並行 | 圖 6.3, 3 層跳躍表搜尋 `30`, `CAS` 指標切換 4 步驟 |
| P168–P171 | MANIFEST 兩段過濾與 Bloom Filter | 圖 6.4–6.5, `"Alice"`, `"Charlie"`, `"Bob"` 偽陽性與 $0.82\%$ 驗算 |
| P172–P174 | Compaction, Min-Heap K-Way Merge 與 RUM Conjecture | 圖 6.6–6.7, 3 緩衝區 Min-Heap 逐步彈出, B+ vs LSM 比較表 |
| P175–P179 | HBase 寬欄模型, Regions vs DHT 與 `.META.` 快取 | 圖 6.8–6.9, `user_999` 多版本, `User,Alice,123`, Stale Cache Recovery |
| P180–P182 | HMaster/ZooKeeper 協調與單列強一致邊界 | 圖 6.10, Active/Backup HMaster 選主與放棄跨列 2PC |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P156–P182.
- 經典論文: O'Neil et al. (1996) LSM-Tree; Pugh (1990) Skip List; Bloom (1970) Bloom Filter; Chang et al. (2006) Google Bigtable; Athanassoulis et al. (2016) RUM Conjecture.

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的 B+ Tree 寫入放大, Bloom Filter 模擬與偽陽性率, 以及 K-Way Min-Heap 歸併算例.
