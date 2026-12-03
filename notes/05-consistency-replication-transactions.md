# Chapter 05 — 資料一致性, 複寫與分散式交易 (Data Consistency, Replication & Distributed Transactions)

本章對應成大 Distributed Systems 講義 P118–P155, 依投影片順序由淺入深分為兩大主軸: 前半部從分散式共享記憶體 (DSM) 與操作交錯爆炸出發, 完整推演五大共享記憶體一致性模型, 同步型一致性與 CAP / 最終一致性 (P121–P139); 後半部從單一變數複寫跨入多資料項分散式交易, 剖析 ACID, Rollback, 三大並行控制協定 (2PL, OCC, MVCC) 與兩階段提交 (2PC) 的正交整合 (P140–P155).

---

## 1. 為什麼複寫資料之後, 系統需要一份"一致性合約"?

*(對應成大講義 P118–P125)*

前四章分別解決了事件因果排序 ([Chapter 01](01-logical-clocks-checkpointing.md)), 副本單值共識 ([Chapter 02](02-fault-tolerance-paxos-raft.md)), 中繼資料協調 ([Chapter 03](03-zookeeper.md)) 與去中心化資料定位 ([Chapter 04](04-peer-to-peer-gossip.md)). 當同一份變數被複寫到多台機器以換取效能與容錯, 而多個程序同時讀寫它時, 系統必須明確承諾"究竟允許回傳哪些讀取結果".

### 1.1 分散式共享記憶體 (DSM) 的抽象與代價 (P121–P122)

> **DSM (Distributed Shared Memory, 分散式共享記憶體)**: 一層讓分散式程序像存取單機記憶體一樣, 只需呼叫 `Read` 與 `Write` 就能溝通的虛擬位址空間抽象, 隱藏底層繁瑣的非同步 `send` / `receive` 封包交換.

![Distributed Shared Memory 抽象與多副本架構 (成大講義 P121)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-dsm-abstraction.png)

> 圖 5.1 — DSM 抽象介面與底層多副本架構: 上層只見 `Read`/`Write`, 底層資料以多份副本 (`Replica1`, `Replica2`, `Replica3`) 散布各節點並經網路同步 (成大講義 P121).

**DSM 的雙面利弊 (P122)**:
- **優點**: 提供直覺的單一位址空間, 屏蔽非同步訊息傳遞的複雜度, 且採用標準 DSM 介面的程式具備高可攜性.
- **缺點**:
  1. **效能開銷**: 底層實作仍離不開網路訊息傳遞, 效率往往遜於針對特定應用客製化的訊息協定.
  2. **一致性心智負擔**: 開發者必須精確理解底層承諾的 **一致性模型 (Consistency Model)**, 否則多副本並行讀寫極易產生隱蔽資料錯誤.

### 1.2 交錯爆炸與 Consistency Model 的誕生 (P123)

> **Interleaving (操作交錯)**: 多個程序並行發出讀寫操作時, 在維持各程序內部順序前提下, 跨程序可能產生的所有全域時間排列組合.

假設系統中有 $n$ 個程序 $P_1, P_2, \dots, P_n$, 分別依序發出 $s_1, s_2, \dots, s_n$ 個記憶體操作. 全部共有 $s_1 + s_2 + \dots + s_n$ 個位置, 由於每個程序自身的 $s_i$ 個操作相對順序不可打亂 (須除以各程序內部排列數 $s_i!$), 合法交錯總數為:

$$
\frac{(s_1 + s_2 + \dots + s_n)!}{s_1! \, s_2! \cdots s_n!}
$$

**具體計算驗證**:
1. **暖身小例**: $P_1$ 依序做 `W(x, 1)`, `R(y)` ($s_1 = 2$); $P_2$ 依序做 `W(y, 1)`, `R(x)` ($s_2 = 2$), 共有 $\frac{4!}{2! \, 2!} = 6$ 種交錯.
2. **講義 P123 原例**: 僅僅 2 個程序分別發出 $s_1 = 5$ 與 $s_2 = 4$ 個操作, 交錯總數就暴增到:

$$
\frac{(5 + 4)!}{5! \, 4!} = \frac{362{,}880}{120 \times 24} = 126
$$

並非這 126 種結果對應用程式都合理. 因此我們定義 **一致性模型 (Consistency Model)** — 它就是系統與開發者之間的一份 **合約 (Contract)**, 嚴格規定在龐大交錯空間裡, 哪些交錯合法允許出現, 哪些絕對禁止發生.

### 1.3 為什麼連 Read 也必須納入排序? (P124)

初學者常疑惑: "只有 `Write` 會改記憶體的值, 排好所有 `Write` 不就夠了嗎? 為什麼連 `Read` 也要排序?"

原因分兩層理解:
1. **`Read` 在時間軸上錨定 (Anchor) 了可見性**: 沒有讀取操作就沒人知道寫入何時生效. 當某程序發出 `Read` 並讀回數值 $v$, 就建立了一條不可逆的"發生在後 (Happens-After)"證據 — 證明寫入 $v$ 的那個 `Write` 此刻已執行且對外可見.
2. **一致性合約的數學本質**: 當我們說模型對操作排序, 其實是在規範"一連串 `Read` 被允許回傳哪些數值序列", 藉此間接約束底層所有 `Write` 的全域可見順序.

### 1.4 支撐強一致性的通訊原語: 全序廣播 (P125)

> **TOB (Total Order Broadcast, 全序廣播)**: 一種群組通訊原語 — 若群組中任一程序先交付 (Deliver) 訊息 $m_1$ 再交付 $m_2$, 則群組內 **所有其他程序** 也都必須嚴格先交付 $m_1$ 再交付 $m_2$.

講義用"全球唯一且不可破壞的公佈欄"比喻 TOB: 任何人隨時可以去釘紙條, 每個人由上往下讀到的紙條順序必然一模一樣.

**務必區分: 訊息交付順序 (Delivery Order) vs 實體抵達時間 (Physical Time)**:
1. 假設系統透過 TOB 廣播兩則更新 $m_1$ 與 $m_2$.
2. 節點 `A` 在 `10:00:01` 交付 $m_1$, 在 `10:00:02` 交付 $m_2$.
3. 節點 `B` 網路較慢, 在 `10:00:05` 才交付 $m_1$, 在 `10:00:06` 才交付 $m_2$.
4. **結論**: 兩台機器的實體時間完全不同, 但交付順序同樣都是 $m_1 \to m_2$, **完全滿足 TOB**! (工程上常用 [Ch02 的 Multi-Paxos / Raft](02-fault-tolerance-paxos-raft.md) 或 [Ch03 的 ZAB](03-zookeeper.md) 實作 TOB.)

---

## 2. 一致性模型光譜: 一步步放寬哪條規則?

*(對應成大講義 P126–P134)*

約束越嚴格, 副本間跨網路同步等待越久, 延遲越高. 以下依講義光譜由強至弱, 逐層檢視每個模型"放寬了哪一條規則". 記號約定: `W(x, v)` 表示將值 $v$ 寫入變數 $x$, `R(x, v)` 表示從變數 $x$ 讀回值 $v$.

### 2.1 Strict Consistency 與 Linearizability

*(對應成大講義 P126)*

> **Strict Consistency (嚴格一致性)**: 在絕對全域物理時間下, 任何對位址 $x$ 的讀取都必須立刻回傳"最新一次對 $x$ 完成寫入"的數值.

假設初始 $x = 0$, $P_1$ 執行 `W(x, 4)` 完成後, $P_2$ 才開始讀取:
- 若 $P_2$ 讀到 `R(x, 4)` -> 合法.
- 若 $P_2$ 讀到舊值 `R(x, 0)` (哪怕只慢了幾毫秒) -> 直接違法!

![Strict Consistency 合法與非法執行及程式視角 (成大講義 P126)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-strict-consistency.png)

> 圖 5.2 — Strict Consistency 正反例: 在絕對時間下 `W(x, 4)` 完成後, 後續讀取若回傳舊值 `0` 即違法 (成大講義 P126).

**理論精確區分: Strict Consistency vs Linearizability**

> **Linearizability (線性一致性, Herlihy & Wing 1990)**: 真實分散式系統中 **可實作的最強單物件強一致模型**. 每個操作視為從呼叫 (Invocation) 到回覆 (Response) 的一段時間區間, 並看起來像在區間內某個原子瞬間 (**Linearization Point**) 生效; 若操作 $A$ 的回覆在真實時間上早於操作 $B$ 的呼叫 (兩者不重疊), 全域順序中 $A$ 必須排在 $B$ 之前.

講義 P126 將兩者並列為光譜頂端, 但嚴格理論上 Strict Consistency 假設全宇宙存在零誤差絕對時鐘與零光速傳播延遲 (真實世界不可實作), 而 Linearizability 允許 **時間重疊的操作** 任選先後:
1. 假設初始 $x = 0$, $P_1$ 在 $t = 1$ 呼叫 `W(x, 4)` 並於 $t = 5$ 收到回覆.
2. $P_2$ 在 $t = 2$ 呼叫 `R(x)` 並於 $t = 4$ 收到回覆 (與寫入區間重疊).
3. 在 Linearizability 下, $P_2$ 讀到 `0` (線性化點排在寫入前) 或讀到 `4` (排在寫入後) **皆合法**.
4. 但一旦 $t = 5$ 寫入回覆完成, 任何在 $t = 6$ 才呼叫的新讀取 (不重疊) 就 **必須** 讀到 `4`, 絕不可再讀回 `0`.

### 2.2 Sequential Consistency (循序一致性)

*(對應成大講義 P127–P129)*

> **Sequential Consistency (循序一致性, Lamport 1979)**: 放寬絕對物理時間的束縛, 但要求系統所有讀寫操作必須能排成 **唯一一條全域序列**, 讓全體觀察者同意同一順序, 且保留每個程序自身的 **Program Order (程式順序)**.

拆解成兩條必須 **同時滿足** 的判定標準:
1. **存在唯一全域序列**: 所有操作排成一條共用線性序列, 且每個 `Read` 都回傳該序列中前一個對同一變數的 `Write` 值.
2. **保留各程序 Program Order**: 任一個別程序內部依序發出的操作, 在這條全域序列中的先後次序不得顛倒.

**四組由淺入深的推演判例** (假設初始 $x = 0$):

1. **正例 — 放寬絕對時間 (違反 Linearizability, 但符合 Sequential Consistency)**:
   ```text
   P1: [ W(x, 1) ]
   P2:                [ R(x, 0) ]
   ```
   雖然實體時間上 `W(x, 1)` 先結束, 但我們只需把全域序列排成 `R(x, 0) -> W(x, 1)`, 既保留各程序自身順序, 讀值又完全自洽 -> **合法!**

2. **反例一 — 違反單一程序 Program Order**:
   ```text
   P1: W(x, 1) -> W(x, 2)
   P2: R(x, 2) -> R(x, 1)
   ```
   $P_1$ 要求全域中 `W(x, 1)` 在 `W(x, 2)` 之前, 但 $P_2$ 先見 `2` 又見 `1` 迫使 `W(x, 1)` 排在 `W(x, 2)` 之後, 產生矛盾 -> **非法!**

3. **反例二 — 不同觀察者對全域順序分歧 (講義 P127 原例)**:
   ```text
   P1: W(x, 1)
   P2: W(x, 2)
   P3:          R(x, 1) -> R(x, 2)
   P4:          R(x, 2) -> R(x, 1)
   ```
   $P_3$ 要求 `W(x, 1) -> W(x, 2)`, 但 $P_4$ 要求 `W(x, 2) -> W(x, 1)`, 無法排出單一全域序列 -> **非法!** (若 $P_4$ 也讀 `1 -> 2` 則合法.)

4. **程式開發視角 (講義 P127 原例)**: 初始 `x = 0, flag = false`. $P_1$ 執行 `x = 1; flag = true;`, $P_2$ 執行 `while (!flag); print(x);`. 因為 $P_1$ 的 Program Order 強制全域序列中 `W(x, 1)` 必先於 `W(flag, true)`, 一旦 $P_2$ 跳出迴圈代表已越過 `W(flag, true)`, 因此 `print(x)` **保證印出 `1`**.

![Sequential Consistency 合法與非法執行及程式視角 (成大講義 P127)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-sequential-consistency.png)

> 圖 5.3 — Sequential Consistency 放寬真實物理時間, 但要求全體同意同一全域序列 (成大講義 P127).

#### 如何以 TOB 實作 Sequential Consistency? (P128)

![Sequential Consistency 兩種實作策略: Intensive Reads vs Intensive Writes (成大講義 P128)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-sequential-impl.png)

> 圖 5.4 — 兩種實作策略對照: 把同步等待成本壓在"寫入"或壓在"讀取" (成大講義 P128).

1. **Strategy 1 — Intensive Reads (讀多寫少最佳化)**:
   - **Read**: 直接從本地副本瞬間回傳 (零網路等待).
   - **Write**: 經由 TOB 廣播給全體並等本地套用後才回覆呼叫端.
2. **Strategy 2 — Intensive Writes (寫多讀少最佳化)**:
   - **Write**: 送入 TOB 廣播後立刻回覆 `ACK` 讓程式繼續往下跑.
   - **Read**: 為守住同一程序的 Program Order (避免剛寫完 `x = 1` 下一行卻讀回舊值 `0`), 若本地尚有未從 TOB 交付完畢的待套用寫入佇列, 讀取必須 **阻塞等待佇列排空** 才回傳.

#### 真實系統定位: 為什麼 ZooKeeper 屬於 Sequential Consistency? (P129)

回顧 [Chapter 03 的 ZooKeeper](03-zookeeper.md): 它的讀寫不是兩套互不相干的模型, 而是分工合作滿足 **Sequential Consistency**:
1. 所有寫入皆交由 Leader 經 ZAB 原子廣播排出唯一全域 `zxid` 序列.
2. 讀取交由連線的本地 Follower 記憶體服務以擴展吞吐量.
3. 因 Follower 可能略落後 Leader 幾毫秒, Client 讀到的可能不是絕對物理時間下的最新版 (低於 Linearizability); 但該 Client 的讀取永遠沿著同一條全域 `zxid` 序列單調前進, 絕不出現矛盾的順序交錯. (如需拉齊最新進度, 須留意 [Ch03 §9](03-zookeeper.md#9-讀取一致性與-sync-的限制) 的 `sync()` 限制.)

### 2.3 Causal Consistency (因果一致性)

*(對應成大講義 P130)*

> **Causal Consistency (因果一致性)**: 放寬"無關並行寫入"的排序要求 — 只有彼此存在 **因果關係 (Happens-Before)** ($a \to b$) 的寫入才必須以相同順序被所有人觀測; 彼此無關的並行寫入允許不同節點看到不同順序.

> **Partial Order (偏序) vs Total Order (全序)**: 因果順序屬於偏序, 只鎖定有因果路徑的事件先後; 全序則強迫系統連毫無關聯的並行事件也要決定唯一先後.

**對照講義 P130 正反例**, 因果鏈 $W(x, 2) \to R(x, 2) \to W(x, 7)$:
- **合法執行**: $P_1$ 寫 `W(x, 2)`, $P_2$ 讀到 `R(x, 2)` 後基於它寫出 `W(x, 7)`, 觀察者 $P_3$ 依序讀到 `2` 再讀到 `7`.
- **非法執行**: 在同一因果鏈下, $P_3$ 卻先讀到 `7` 再讀到 `2` (就像社群媒體先看到別人的回覆留言, 才看到原貼文!).
- **與 Sequential Consistency 的差別**: 回到 §2.2 反例二 — $P_1$ 寫 `W(x, 1)`, $P_2$ 在沒讀過 `1` 的情況下獨立寫 `W(x, 2)`. 兩筆寫入是 **並行寫入**, 毫無因果鏈, 故 $P_3$ 讀 `1 -> 2` 而 $P_4$ 讀 `2 -> 1` 在 Causal Consistency 下 **完全合法**!

![Causal Consistency 因果鏈正反例與程式視角 (成大講義 P130)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-causal-consistency.png)

> 圖 5.5 — Causal Consistency 正反例: 因 `W(x, 7)` 因果相依於 `W(x, 2)`, 任何觀察者皆不可先見 `7` 後見 `2` (成大講義 P130).

### 2.4 PRAM (FIFO) Consistency 與 Slow Memory Consistency

*(對應成大講義 P131–P132)*

如果連追蹤跨程序因果鏈 (常須夾帶 [Ch01 的 Vector Clock](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史)) 的開銷都想省掉, 可以再往下放寬兩層:

#### 1. PRAM (Pipelined RAM / FIFO) Consistency (P131)

> **PRAM Consistency (管線記憶體 / FIFO 一致性)**: 放寬跨處理器因果鏈 — 只保證 **同一個處理器** 發出的寫入依發出順序被觀測; 來自不同處理器的寫入可被不同觀察者看到任意交錯順序.

- **合法**: $P_1$ 寫 `W(x, 1)`, $P_2$ 寫 `W(x, 2)`, $P_3$ 見 `1 -> 2` 且 $P_4$ 見 `2 -> 1`.
- **非法**: 同一個 $P_1$ 依序寫 `W(x, 1)` 與 `W(x, 2)` (或寫 `x = 1; y = 2`), $P_2$ 絕不可先見 `2` 後見 `1` (也不可見 `y = 2` 後卻仍見 `x = 0`).

![PRAM (FIFO) Consistency 正反例與程式視角 (成大講義 P131)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-pram-consistency.png)

> 圖 5.6 — PRAM Consistency: 同一處理器的連續寫入不可顛倒, 不同處理器之間不保序 (成大講義 P131).

#### 2. Slow Memory Consistency (P132)

> **Slow Memory Consistency (慢速記憶體一致性)**: 連同處理器"跨不同變數"的寫入順序也放開 — 只保證 **同一處理器對同一記憶體位址** 的寫入維持發出順序.

- **合法**: $P_1$ 依序寫 `W(x, 1)` 與 `W(y, 2)`, 因為 `x` 與 `y` 是不同位址, $P_2$ 可合法先見 `R(y, 2)` 卻仍見舊值 `R(x, 0)`.
- **非法**: $P_1$ 對同一個 `x` 連寫 `W(x, 1)` 與 `W(x, 2)`, $P_2$ 絕不可先讀 `2` 再讀 `1`.

![Slow Memory Consistency 正反例與程式視角 (成大講義 P132)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-slow-memory.png)

> 圖 5.7 — Slow Memory Consistency: 僅約束同處理器對同位址的寫入順序 (成大講義 P132).

### 2.5 五模型光譜總表與跨模型綜合例題 (P133–P134)

| Consistency Model | Core Guarantee (核心保證) | Condition Relaxed (放寬的條件) | 對系統執行的影響 |
| --- | --- | --- | --- |
| **Strict / Linearizability** | 依絕對時間 (或不重疊真實時間) 讀到最新寫入 | 無 (最強基準) | 寫完立即可見, 跨區同步延遲最高 |
| **Sequential Consistency** | 全體同意唯一全域序列 + 保留各程序 Program Order | 絕對物理時間 (Real-Time Order) | 允許讀到稍舊版, 但絕無矛盾全域序 |
| **Causal Consistency** | 有因果關係的寫入全體同序觀測 | 無因果的並行寫入順序 | 並行寫入可依各節點不同交錯呈現 |
| **PRAM (FIFO) Consistency** | 同處理器的寫入維持發出順序 | 跨處理器因果鏈 | 免維護跨機向量因果, 可管線推送 |
| **Slow Memory Consistency** | 同處理器對同位址的寫入保序 | 同處理器跨不同位址順序 | 不同變數可獨立傳播, 幾乎無跨分片協調 |

**講義 P134 跨模型綜合判斷題** (初始 $x = 0, y = 0$):

```text
P1: W(x, 1)
P2:          R(x, 1) -> W(y, 1)
P3:                              R(y, 1) -> R(x, ?)
```

![五種一致性模型綜合比較例題 (成大講義 P134)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-cross-model-example.png)

> 圖 5.8 — 跨模型綜合判斷題: 鎖定 $P_3$ 最後一步 `R(x, ?)` 的合法回傳值 (成大講義 P134).

**逐步判定結論**:
1. **Strict / Sequential / Causal Consistency -> 只能回傳 `1`**:
   因為存在明確因果鏈 $W(x, 1) \to R(x, 1) \to W(y, 1) \to R(y, 1) \to R(x, ?)$. 只要模型至少保證因果順序, `W(x, 1)` 必然在 `R(x, ?)` 之前生效, 絕不可能讀回 `0`.
2. **PRAM / Slow Memory Consistency -> 可以回傳 `0` (也可回傳 `1`)**:
   因為 `W(x, 1)` 來自 $P_1$, `W(y, 1)` 來自 $P_2$, 分屬不同處理器! PRAM 與 Slow Memory 皆不追蹤跨處理器因果鏈, 允許 $P_2$ 的更新比 $P_1$ 的更新先到 $P_3$, 所以 $P_3$ 看到 `y = 1` 後依然合法讀到舊值 `x = 0`.

---

## 3. 跳脫逐筆同步: 同步型一致性, CAP 定理與最終一致性

*(對應成大講義 P135–P139)*

### 3.1 Synchronization-based Consistency (Weak / Release Consistency, P135)

> **Synchronization-based Consistency (同步型一致性 / Weak / Release Consistency)**: 不在每筆一般資料讀寫上強制同步, 而只在明確的同步變數界點 (`acquire` 與 `release`) 批次同步狀態.

**運作步驟 (以講義 P135 範例說明)**:
1. $P_1$ 呼叫 `acquire(L)`: 拉取最新共享狀態至本地快取, 進入臨界區.
2. $P_1$ 在臨界區內執行 `x = 1; y = 2;`: 因為遵守鎖協定的其他程序此刻不會讀取 `x` 與 `y`, CPU 可自由在本地重排指令 (例如先執行 `y = 2` 再執行 `x = 1`) 以榨取最佳效能.
3. $P_1$ 呼叫 `release(L)`: 將臨界區內累積的本地修改整批推送給其他節點.
4. $P_2$ 隨後呼叫 `acquire(L)`: 拉取同步結果並安全印出最新的 `(x, y)`.

### 3.2 CAP 定理與 Eventual Consistency

*(對應成大講義 P136–P139)*

> **CAP Theorem (CAP 定理, Brewer 提出 / Gilbert & Lynch 2002 證明)**: 任何分散式資料儲存系統最多只能同時保證 **Consistency (線性一致性)**, **Availability (非故障節點必回非錯回應)** 與 **Partition Tolerance (網路分區容忍)** 三者中的兩項.

**用雙節點分區步驟徹底看懂為何只能 CP 與 AP 二選一**:
1. 初始狀態: 兩台副本 $N_1$ 與 $N_2$ 皆存 $x = 0$.
2. 網路斷裂發生分區 (P): $N_1$ 與 $N_2$ 各自活著但無法互通訊息.
3. 用戶端向 $N_1$ 寫入 `W(x, 5)`, 隨後另一位用戶端向 $N_2$ 讀取 `R(x)`.
4. 系統只剩兩條路:
   - **選 CP (保一致性, 犧牲可用性)**: 讓 $N_1$ 拒絕寫入或 $N_2$ 拒絕讀取並回傳錯誤, 寧可停機也不給舊值.
   - **選 AP (保可用性, 犧牲強一致性)**: 讓兩邊照常回應, 結果 $N_2$ 回傳舊值 `0`.

實體網路不可能零分區 (P 必然存在), 因此工程師真正面臨的是"分區期間選 **CP** 還是 **AP**".

> **Eventual Consistency (最終一致性, AP 代表)**: 放棄即時強一致保證以換取極致可用性與分區容忍 — 只要停止新寫入並等待足夠時間, 所有副本最終都會收斂至相同狀態.

**落實 Eventual Consistency 的兩大基石與關鍵區分 (P137)**:
1. **背景同步**: 透過 [Ch04 的 Gossip Anti-Entropy](04-peer-to-peer-gossip.md#3-gossip-anti-entropy-與收斂條件) 定期隨機交換差異逐步收斂.
2. **嚴格區分"衝突偵測"vs"衝突解決"**:
   - **衝突偵測 (Conflict Detection)**: 使用 [Ch01 的 Vector Clock](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史) 辨認兩個版本是否為並行寫入分歧 (例如 `[2, 0]` 與 `[1, 1]` 互不包含).
   - **衝突解決 (Conflict Resolution)**: 偵測出分歧後決定如何合成最終值 — 例如 **LWW (Last-Write-Wins, 最後寫入勝出, 代價是靜默丟棄並行更新)**, 或交由應用程式做語意合併 (如 [Amazon Dynamo 購物車聯集合併](amazon-dynamo-sosp2007.md)).

![共享記憶體一致性模型層級圖 (成大講義 P138)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-consistency-hierarchy.png)

> 圖 5.9 — 共享記憶體一致性模型層級總覽: 由內而外逐層放寬約束, 並旁列鎖點同步型與 AP 最終一致性 (成大講義 P138).

**真實世界系統對照 (P139)**:

| 一致性模型 | 代表系統 | 適用原因與場景 |
| --- | --- | --- |
| **Strict / Linearizability (CP)** | ZooKeeper (Writes), etcd, Google Spanner | 關鍵協調, 分散式鎖與金融帳務, 讀到舊值會引發災難 |
| **Sequential Consistency (CP)** | ZooKeeper (Reads) | 確保全體看到一致全域順序, 同時容許本地讀略舊換吞吐 |
| **Causal Consistency** | 社群媒體平台 | 確保留言回覆必晚於原貼文出現, 免去全域同步代價 |
| **Eventual Consistency (AP)** | Amazon DynamoDB, Cassandra, DNS | 超大規模高可用服務, 可容忍短暫過時換取永不中斷 |

---

## 4. 從單一變數複寫跨入分散式交易: ACID 與深入剖析 Isolation

*(對應成大講義 P140–P147)*

講完複寫一致性後, 講義 P140 劃出一道關鍵分界線: **Replication (複寫)** 與 **Transaction (交易)** 解決的是兩個不同維度的問題:

| 比較面向 | Replication (複寫) | Transaction (交易) |
| --- | --- | --- |
| **保護對象** | **單一資料項 (或變數)** 在多台機器上的多份副本 | 跨越 **多個不同資料項**, 綁成單一邏輯單元的一連串操作 |
| **核心目標** | 提升可用性, 讀取擴展與單機容錯 | 維持跨多筆紀錄的結構與商業邏輯完整性 |
| **評估標準** | 一致性模型 (Linearizability, Sequential, Causal, Eventual) | **ACID** 四大性質 (Atomicity, Consistency, Isolation, Durability) |

**交易程式介面 (Transaction APIs, P141)**:
- `openTransaction()`: 開啟新的交易上下文 $T$.
- `read(T, obj)` / `write(T, obj, val)`: 在交易 $T$ 內存取多個資料物件.
- `closeTransaction(T)`: 請求全域提交 (Commit).
- `abortTransaction(T)`: 取消交易並回滾 (Rollback) 所有修改.

```text
T = openTransaction();
try {
    balA = read(T, "AccA");
    balB = read(T, "AccB");
    if (balA < 100) throw Exception;
    write(T, "AccA", balA - 100);
    write(T, "AccB", balB + 100);
    closeTransaction(T);   // Commit
} catch (Exception e) {
    abortTransaction(T);   // Rollback
}
```

為了把 ACID 四項性質變成具體可推演的機制, 講義 P142–P146 固定沿用同一組 **銀行轉帳情境**:
- **初始狀態**: 帳戶 $A = 500$, 帳戶 $B = 200$, 銀行總額 $A + B = 700$.
- **交易** $T_1$: 從 $A$ 扣 $100$, 再加 $100$ 到 $B$.
- **交易** $T_2$: 銀行稽核, 讀取 $A$ 與 $B$ 計算總額 $A + B$.

### 4.1 Atomicity (原子性: 全做或全不做, P143)

> **Atomicity (原子性)**: 一筆交易內的所有修改要麼全部成功生效, 要麼在發生故障或中止時全部撤銷, 絕不留下做一半的殘缺結果.

- **缺乏 Atomicity**:
  1. $T_1$ 扣款 `write(A, 400)`.
  2. 伺服器突然當機!
  3. 重啟後 $A = 400, B = 200$, 銀行憑空蒸發了 $100$ 元!
- **具備 Atomicity**:
  1. $T_1$ 扣款 `write(A, 400)` 後伺服器當機.
  2. 系統重啟恢復時檢查交易日誌, 發現 $T_1$ 從未完成 `closeTransaction`.
  3. 系統自動執行 **Rollback (回滾)** 將 $A$ 還原回 $500$, 帳目毫無損失.

### 4.2 Consistency (ACID 一致性) 與 CAP 一致性的嚴格區分

*(對應成大講義 P144)*

> **ACID Consistency (不變量守恆)**: 交易執行前後, 資料狀態必須始終滿足應用程式定義的商業約束與不變量 (Invariants, 如轉帳總額 $A + B = 700$ 且餘額 $\ge 0$).

- **缺乏 Consistency**: 程式碼出現 Bug, 扣了 $A$ $100$ 元卻只加了 $B$ $50$ 元並成功提交 -> 總額變成 $650$, 破壞資金守恆.
- **具備 Consistency**: 資料庫強制檢查不變量規則, 發現違規立即強制中止 (Abort) $T_1$.

**務必嚴格區分兩個同名卻不同義的 "Consistency"**:
1. **CAP Consistency**: 針對多副本系統在網路分區下"能不能讀到最新寫入"的新鮮度合約 (Linearizability).
2. **ACID Consistency**: 針對資料內容"是否符合應用層業務規則"(如外鍵, 餘額非負, 總帳守恆) — 即使是一台沒有任何副本的單機資料庫也必須遵守 ACID Consistency.

### 4.3 Isolation (隔離性: 隱藏未提交的中間狀態)

*(對應成大講義 P145)*

> **Isolation (隔離性)**: 在多筆交易並行執行時, 隱藏尚未提交交易的中間狀態, 使每筆交易看起來彷彿獨佔資料庫依序執行.

**逐步追蹤"缺乏 Isolation"引發的異常 (講義 P145 原例)**:
1. 初始狀態: $A = 500, B = 200$ (總額 $= 700$).
2. $T_1$ 先執行扣款 `write(A, 400)`, 但尚未替 $B$ 入帳, 也還沒提交.
3. 同時執行的稽核交易 $T_2$ 讀出 $A = 400$ (讀到未提交修改!) 與尚未更新的 $B = 200$.
4. $T_2$ 算出總額 $400 + 200 = 600$, 誤觸帳務失衡警報!
5. 數毫秒後 $T_1$ 完成 `write(B, 300)` 並 `commit`, 總額恢復 $700$, 但 $T_2$ 早已觀測到一個從未合法存在過的中間狀態.

```mermaid
sequenceDiagram
    participant T1 as T1 (轉帳 100: A -> B)
    participant DB as Database (初始 A=500, B=200)
    participant T2 as T2 (稽核 A+B)
    T1->>DB: write(A, 400) [尚未提交]
    Note over DB: 暫時中間狀態: A=400, B=200 (總額暫為 600)
    T2->>DB: read(A) -> 400, read(B) -> 200
    Note over T2: 缺乏 Isolation: 讀到半成品, 誤報總額 = 600
    T1->>DB: write(B, 300), commit
    Note over DB: 提交後最終狀態: A=400, B=300 (總額 = 700)
```

> 圖 5.10 — 缺乏 Isolation 時, 並行交易 $T_2$ 讀到 $T_1$ 未提交的半成品狀態 (成大講義 P145).

**具備 Isolation 時的兩大保護路線 (P145)**:
- **等待 (Locking / 2PL)**: $T_1$ 持鎖直到提交, $T_2$ 被阻塞等待, 提交後讀到完整 $(400, 300)$, 總額 $700$.
- **歷史快照 (Multi-Versioning / MVCC)**: 系統直接給 $T_2$ 一份 $T_1$ 提交前的快照 $(500, 200)$, 總額同樣 $700$ 且免等待.

**常見三大隔離異常與最高標準**:

> **Dirty Read (髒讀)**: 讀到其他尚未提交交易的中間值 (若對方最終回滾, 讀到的資料根本從未生效).

> **Non-Repeatable Read (不可重複讀)**: 同一交易內前後兩次讀取同一資料, 中間因他交易提交更新而讀出不同數值.

> **Lost Update (更新遺失)**: 兩筆並行交易讀到同一舊值 (如 $A = 500$), 各自扣 $100$ 後都寫回 $400$, 導致其中一筆扣款被靜默覆蓋 (正確應為 $300$).

> **Serializability (可序列化)**: 最高隔離標準, 保證任何並行執行的最終結果必等價於某一條"一筆接一筆循序執行"的順序. (實務資料庫有時為效能改用較弱層級如 Read Committed 或 Snapshot Isolation.)

### 4.4 Durability 與 Rollback 的三種工程實作 (P146–P147)

> **Durability (持久性)**: 一旦 `closeTransaction()` 回傳成功, 修改就已安全寫入非揮發性儲存 (如 SSD 或複寫 Write-Ahead Log), 即使下一毫秒斷電也不遺失.

> **Rollback (回滾)**: 當交易因當機, 網路中斷, 死鎖 (2PL) 或驗證衝突 (OCC) 而中止時, 將資料庫還原至先前有效一致狀態的操作, 是落實 Atomicity 的核心手段.

對應三大並行控制機制, Rollback 有三種經典實作方式 (P147):
1. **Undo Log (Write-Ahead Logging)**: 原地覆寫資料前先把"舊值"寫進日誌; 中止時反向重讀 Undo Log 把舊值蓋回原位.
2. **Tentative Workspaces (暫存工作區, 用於 OCC)**: 交易期間只在私密複本上修改, 不碰真實資料; 回滾只需直接丟棄整個私有工作區, 幾乎零成本.
3. **Multi-Versioning (多版本標記, 用於 MVCC)**: 寫入時建立全新版本而不覆寫舊版; 回滾只需將未提交新版本標為無效/刪除即可.

---

## 5. 如何落實 Isolation: 三大並行控制協定 (2PL, OCC, MVCC)

*(對應成大講義 P148–P152)*

資料庫引擎透過 **並行控制 (Concurrency Control)** 協定實際落實 Isolation, 主流分為悲觀鎖定, 樂觀驗證與時間戳多版本三條路線 (P148).

### 5.1 悲觀鎖定: Two-Phase Locking (2PL) 與死鎖 (P149)

> **2PL (Two-Phase Locking, 兩階段鎖定)**: 悲觀並行控制協定, 將每筆交易拆為 **成長期 (Growing Phase, 只能取鎖不能放鎖)** 與 **縮減期 (Shrinking Phase, 一開始放鎖就不能再取新鎖)**; 實務常採 **Strict 2PL**, 把所有排他鎖緊握到提交或中止才統一釋放以杜絕髒讀.

> **Deadlock (死鎖) 與 Wait-For Graph (等待圖)**: 多筆交易彼此持有對方需要的鎖而互相無限等待的僵局; 將"等待關係"畫成有向圖即為等待圖, 出現環路代表死鎖.

**講義 P149 雙向轉帳死鎖逐步追蹤**:
假設 $T_1$ 要從 $A$ 轉到 $B$ (先鎖 $A$ 再鎖 $B$), $T_2$ 要從 $B$ 轉到 $A$ (先鎖 $B$ 再鎖 $A$):
1. $T_1$ 成功取得 `Obj A` 的排他鎖; 同時 $T_2$ 成功取得 `Obj B` 的排他鎖.
2. $T_1$ 請求 `Obj B`, 發現正由 $T_2$ 持有 -> 進入等待 (`T1 -> T2`).
3. $T_2$ 請求 `Obj A`, 發現正由 $T_1$ 持有 -> 進入等待 (`T2 -> T1`).
4. 等待圖形成環路 $T_1 \to T_2 \to T_1$ (**循環等待死鎖**)! 系統須仰賴死鎖偵測器 (挑一位犧牲者中止回滾) 或鎖逾時打破僵局.

![2PL 並行轉帳死鎖範例與 Wait-For Graph (成大講義 P149)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-2pl-deadlock.png)

> 圖 5.11 — 2PL 雙向轉帳死鎖與 Wait-For Graph 循環等待 (成大講義 P149).

### 5.2 樂觀並行控制: Optimistic Concurrency Control (OCC) 完整運作流程 (P150)

> **OCC (Optimistic Concurrency Control, 樂觀並行控制, Kung & Robinson 1981)**: 假設衝突很少發生, 允許交易全程 **不上鎖, 不阻塞** 地在私有工作區自由運算, 直到提交前才集中檢驗是否與其他已提交交易撞車.

> **Read Set** ($\mathrm{RS}$) 與 **Write Set** ($\mathrm{WS}$): 交易讀取過的物件集合稱為 $\mathrm{RS}$, 修改過的物件集合稱為 $\mathrm{WS}$.

**OCC 三階段完整流程**:
1. **Working Phase (工作階段)**: 交易 $T_v$ 讀取已提交快照 並紀錄讀集合 $\mathrm{RS}(T_v)$, 所有修改寫在私有暫存工作區並紀錄寫集合 $\mathrm{WS}(T_v)$, 完全不上鎖也絕不死鎖.
2. **Validation Phase (驗證階段)**: $T_v$ 呼叫 `closeTransaction()` 時觸發. 在講義 P150 的 **向後驗證 (Backward Validation)** 中, $T_v$ 檢查所有在它工作期間搶先提交的交易 $T_i$, 確認它們沒改過 $T_v$ 讀過的任何物件:

$$
\mathrm{RS}(T_v) \cap \mathrm{WS}(T_i) = \emptyset \quad \text{for all } T_i \text{ committed during } T_v\text{'s working phase}
$$

3. **Update Phase (更新階段)**: 若全部交集皆為空 (驗證通過), 才把私有工作區寫回全域資料庫; 若交集非空 (驗證失敗), 直接中止 $T_v$ 並丟棄工作區重試.

![OCC 向後驗證時間軸範例 (成大講義 P150)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-occ-validation.png)

> 圖 5.12 — OCC 向後驗證時間軸: $T_v$ 安全讀入早先已提交的 $T_1$, 驗證時沿紅虛線檢查工作期間提交的 $T_2$ 與 $T_3$ (成大講義 P150).

**兩組具體數值算例** (初始 $A = 500, B = 200, C = 300$):

1. **衝突案例 (驗證失敗 -> 中止重試)**:
   - $T_v$ 要從 $A$ 轉 $100$ 到 $B$, 讀到 $A = 500, B = 200$ ($\mathrm{RS}(T_v) = \{A, B\}$), 私有工作區算出 `{A: 400, B: 300}`.
   - $T_v$ 運算期間, $T_2$ 從 $A$ 轉 $50$ 到 $C$ 並搶先提交 ($\mathrm{WS}(T_2) = \{A, C\}$, 全域變為 $A = 450, C = 350$).
   - $T_v$ 驗證時發現 $\mathrm{RS}(T_v) \cap \mathrm{WS}(T_2) = \{A\} \ne \emptyset$! 若放行就會把 $T_2$ 的 $50$ 元扣款蓋掉 (Lost Update).
   - 系統中止 $T_v$ 並丟棄工作區; $T_v$ 重試重讀 $A = 450$, 正確算出 `{A: 350, B: 300}`.
2. **安全案例 (驗證通過 -> 更新)**:
   - 若工作期間提交的只有 $T_3$, 且 $T_3$ 只改了 $C$ ($\mathrm{WS}(T_3) = \{C\}$).
   - 驗證 $\mathrm{RS}(T_v) \cap \mathrm{WS}(T_3) = \{A, B\} \cap \{C\} = \emptyset$, 通過並進入 Update Phase 落實 `{A: 400, B: 300}`.

> 實作提醒: 多執行緒同時驗證時, 必須將 "Validation + Update" 放入短暫序列化臨界區或額外驗證寫寫交集 $\mathrm{WS}(T_v) \cap \mathrm{WS}(T_i) = \emptyset$, 防止兩筆剛通過驗證的交易在寫回時互相覆寫.

### 5.3 時間戳排序: Multi-Version Concurrency Control (MVCC, P151)

> **MVCC (Multi-Version Concurrency Control, 多版本並行控制)**: 替每筆交易配發單調遞增的時間戳, 寫入時建立帶時間戳的新版本而不覆寫舊版, 讓讀取直接存取對應歷史快照, 徹底實現"讀不鎖寫, 寫不鎖讀".

![MVCC 時間戳排序與歷史版本選取範例 (成大講義 P151)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-mvcc-timeline.png)

> 圖 5.13 — MVCC 讀取規則: $T_3$ 忽略較晚的 `Obj V4`, 選取早於自身時間戳的最大已提交版本 `Obj V2` (成大講義 P151).

**講義 P151 讀取選取步驟** (時間戳序 $T_1 < T_2 < T_3 < T_4$):
1. 物件目前存有三個版本: `Obj V1` ($T_1$ 建立), `Obj V2` ($T_2$ 建立) 與 `Obj V4` ($T_4$ 建立).
2. 交易 $T_3$ 發出讀取請求, 全程不需申請鎖.
3. 系統忽略所有時間戳大於 $T_3$ 的未來版本 (`Obj V4`), 從早於 $T_3$ 的已提交版本中選出 **時間戳最大者** -> 直接回傳 `Obj V2`!
4. **代價**: 過時的舊版本會持續堆積佔用儲存空間, 系統須在背景定期執行 **垃圾回收 (Garbage Collection, GC)** 清理不再被任何活躍交易需要的歷史版本.

### 5.4 三大並行控制協定總比較 (P152)

| Protocol | Core Mechanism | 優勢 (+) / 代價 (-) | 最適合的應用場景 |
| --- | --- | --- | --- |
| **Locks (2PL)** | 互斥鎖定, 衝突時排隊等待 | `+` 嚴格保序, 衝突時不浪費重算; `-` 鎖管理開銷與死鎖風險 | 寫入密集, 熱點衝突率高的負載 (如高頻帳務扣款) |
| **Optimistic (OCC)** | 私有工作區運算 -> 驗證 -> 更新 | `+` 執行期無鎖, 無死鎖; `-` 高衝突時大量中止重試 | 讀取密集, 衝突機率低的負載 (如內容管理, 低競爭設定) |
| **Time Ordering (MVCC)** | 時間戳 + 多版本歷史快照 | `+` 讀不阻塞寫, 寫不阻塞讀; `-` 舊版本儲存膨脹與背景 GC 成本 | 高併發混合讀寫 (現代關聯式與分散式資料庫主流) |

---

## 6. 跨節點分散式交易: Two-Phase Commit (2PC) 與並行控制的整合

*(對應成大講義 P153–P155)*

前面都在討論單一資料庫實例. 當資料橫跨多台伺服器 — 例如帳戶 $A$ 放在 **Server X**, 帳戶 $B$ 放在 **Server Y** — 一筆轉帳會拆成兩個跨機子交易. 如果 Server X 成功提交扣款而 Server Y 卻中止, 整筆交易的 **Atomicity** 立刻毀滅! 跨獨立伺服器的全域原子提交必須仰賴 **兩階段提交 (2PC)** (P153–P154).

> **2PC (Two-Phase Commit, 兩階段提交)**: 由單一 **協調者 (Coordinator)** 透過 Phase 1 準備投票與 Phase 2 全域決定, 確保跨多台參與者伺服器 (Participants) 的分散式交易要麼全體提交, 要麼全體中止.

### 6.1 兩個必須嚴格區分的觀念: 2PL vs 2PC, 共識 vs 原子提交

1. **2PL vs 2PC (完全正交 Orthogonal!)**:
   - **2PL** 是並行控制機制 (成長期取鎖, 縮減期放鎖), 保護 **Isolation**.
   - **2PC** 是原子提交協定 (Phase 1 準備投票, Phase 2 全域決定), 保護 **Atomicity**.
   - 兩者互不綁定, **2PC 可以自由搭配 2PL, OCC 或 MVCC 任何一種並行控制協定**!
2. **Consensus (Paxos/Raft) vs Atomic Commitment (2PC)**:
   - **Paxos/Raft** 針對持有 **同一份複寫資料** 的副本群體, 靠 **過半多數 (Majority Quorum)** 決議, 少數當機照常提交.
   - **2PC** 針對掌管 **不同資料分片** 的參與者 (Server X 管 $A$, Server Y 管 $B$), 必須拿到 **全體一致 (Unanimous) 的 `Yes`** 才能提交; 只要任何一位投 `No` 或失聯, 全體必須中止!

### 6.2 2PC 完整運作流程與故障阻塞分析 (P153)

![Two-Phase Commit (2PC) 兩階段訊息交換圖 (成大講義 P153)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-2pc-protocol.png)

> 圖 5.14 — 2PC 正常提交訊息流: Phase 1 送出 `canCommit?` 收齊全體 `Yes`, Phase 2 廣播 `doCommit` 並收回 `ACK` (成大講義 P153).

**標準兩階段執行步驟**:
1. **Phase 1 — Prepare / Voting Phase (準備投票階段)**:
   - 應用呼叫 `closeTransaction()` 後, Coordinator 記錄準備中並向所有參與者送出 `canCommit?`.
   - 每位參與者執行本地安全檢查 (依所搭配的 2PL/OCC/MVCC 規則確認能否提交).
   - 若可提交, 參與者 **必須先把預寫日誌與待提交資料安全落盤 (Force-write to Disk)** (保證即使等下當機重啟也履行得了承諾), 再回覆 `Yes`; 若失敗則回覆 `No` 並直接本地中止.
2. **Phase 2 — Commit / Decision Phase (全域決定階段)**:
   - **若全體皆投 `Yes`**: Coordinator 先將 `Commit` 決定持久化寫入自身日誌, 再廣播 `doCommit`; 各參與者落實最終更新, 釋放資源並回傳 `ACK`.
   - **若任一人投 `No` 或逾時未回**: Coordinator 記錄 `Abort` 決定並向所有投過 `Yes` 的參與者廣播 `doAbort`; 各參與者執行本地 Rollback 並回傳 `ACK`.

**故障阻塞問題 (The Blocking Problem)**:
- **參與者在投 `Yes` 前當機**: Coordinator 逾時即可安全決定 `Abort`, 不阻塞.
- **參與者已投 `Yes`, 但 Coordinator 在送出 `doCommit`/`doAbort` 前當機**: 該參與者陷入 **不確定狀態 (Uncertain State)** — 不敢偷中止 (另一台可能已收到 `doCommit`), 也不敢偷提交 (另一台可能投了 `No`), 只能死守鎖與資源 **無限阻塞等待** Coordinator 恢復! *(實務高可用系統如 Google Spanner 常把 Coordinator 本身用 Paxos/Raft 複寫成多副本群體以大幅降低單點阻塞風險.)*

### 6.3 實戰整合: 2PC 如何與 OCC, 2PL, MVCC 配合? (P154)

講義 P154 以跨機轉帳 $T_1$ (從 **Server X** 的 $A$ 轉 $100$ 到 **Server Y** 的 $B$, 初始 $A = 500, B = 200$) 呈現三種組合在兩階段的精確動作:

#### 組合一: 2PC + Optimistic Concurrency Control (OCC)

1. **Working Phase (2PC 啟動前)**: $T_1$ 在 Server X 讀 $A = 500$, 私有工作區寫 `A = 400`; 在 Server Y 讀 $B = 200$, 私有工作區寫 `B = 300` (無全域鎖).
2. **Phase 1 (`canCommit?`) = 本地 OCC Validation Phase**: Coordinator 詢問兩台伺服器, 雙方各自啟動 OCC 驗證是否與工作期間已提交交易衝突:
   - **情境 A (雙邊無衝突 -> 進入 Phase 2 Update)**: Server X 與 Y 驗證通過, 持久化工作區並在 Phase 1 到 Phase 2 的短空窗內保護受驗證物件 (以短鎖或序列化驗證防止並行交易趁隙竄改 $A$ 或 $B$), 回覆 `Yes`. Coordinator 收齊全體 `Yes` 後發 `doCommit`, 兩台才執行 **OCC Update Phase** 把 `A = 400, B = 300` 正式寫入全域.
   - **情境 B (單邊衝突 -> 全體 Abort)**: 假設工作期間 $T_2$ 已在 Server X 提交從 $A$ 提款 $50$ ($\mathrm{WS}_X(T_2) = \{A\}$), 而 Server Y 無衝突. Phase 1 時 Server Y 投 `Yes`, 但 Server X 驗出 $\mathrm{RS}_X(T_1) \cap \mathrm{WS}_X(T_2) = \{A\} \ne \emptyset$ 立即投 **`No`**! Coordinator 收到 `No` 立刻廣播 `doAbort`, 雙邊直接丟棄私有工作區, 保留 $A = 450, B = 200$ (同時守住 Isolation 與 Atomicity!).

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant X as Server X (Acc A, T2 已改 A)
    participant Y as Server Y (Acc B, 無衝突)
    Note over X,Y: Working Phase: T1 在本地工作區算 A=400, B=300
    C->>X: Phase 1: canCommit? (觸發本地 OCC Validation)
    C->>Y: Phase 1: canCommit? (觸發本地 OCC Validation)
    Note over X: RS(T1) ∩ WS(T2) = {A} ≠ ∅ -> 衝突!
    Note over Y: RS(T1) ∩ WS(earlier) = ∅ -> 安全
    X-->>C: No (驗證失敗)
    Y-->>C: Yes (驗證通過)
    Note over C: 收到任一 No -> 決定全域 Abort
    C->>X: Phase 2: doAbort
    C->>Y: Phase 2: doAbort
    Note over X,Y: 雙邊直接丟棄本地暫存工作區, 真實資料毫髮無傷
```

> 圖 5.15 — 2PC + OCC 單邊衝突觸發全體 Abort 的完整訊息路徑 (成大講義 P150, P153–P154).

#### 組合二: 2PC + Locks (2PL)

1. **Phase 1 (`canCommit?`)**: Server X 與 Y 確認 $T_1$ 已取得且仍持有 $A$ 與 $B$ 的排他鎖, 將修改與日誌安全落盤後投 `Yes` (**絕不可提早放鎖**, 否則不確定期間會洩漏中間狀態).
2. **Phase 2 (`doCommit` / `doAbort`)**: 套用更新 (或依 Undo Log 回滾) 完成後, 才正式釋放兩把排他鎖.

#### 組合三: 2PC + Time Ordering (MVCC)

1. **Phase 1 (`canCommit?`)**: Server X 與 Y 驗證沒有時間戳比 $T_1$ 更新的交易違反時間序規則, 建立尚未提交的新版本並落盤後投 `Yes`.
2. **Phase 2 (`doCommit` / `doAbort`)**: 收到 `doCommit` 時將新版本原子標記為 **Committed** 對外可見; 收到 `doAbort` 則標為無效等待 GC 清理.

| 2PC 整合組合 | Phase 1 (`canCommit?`) 本地動作 | Phase 2 (`doCommit`) 本地動作 | 全域中止 (`doAbort`) 動作 |
| --- | --- | --- | --- |
| **2PC + 2PL** | 確認排他鎖仍持有且日誌落盤 -> 投 `Yes` (不可先放鎖) | 套用更新並釋放排他鎖 | 依 Undo Log 還原並釋放排他鎖 |
| **2PC + OCC** | 執行本地 **OCC Validation Phase** 並保護空窗 -> 投 `Yes`/`No` | 執行 **OCC Update Phase** 寫入全域 | 直接丟棄本地私有暫存工作區 |
| **2PC + MVCC** | 驗證時間序並建立未提交新版本 -> 投 `Yes` | 將未提交版本標為 Committed 可見 | 將未提交版本標為無效 |

---

## 7. 銜接下一章: 從一致性合約走入底層儲存引擎 (P155)

本章確立了複寫一致性光譜與跨節點交易的 ACID / 2PC 機制. 然而所有讀寫最終都要落到實體磁碟與記憶體上: 單機儲存引擎如何抵擋隨機磁碟尋道並撐住海量寫入? 為什麼分散式寬欄資料庫 HBase 選擇單列強一致, 卻刻意放棄跨列 2PC? [Chapter 06 — LevelDB 與 HBase](06-leveldb-hbase.md) 將從硬碟物理極限與 B+ Tree 寫入放大出發, 推導 LSM-Tree 與 HBase 分散式架構.

---

## 8. 英文選擇題與逐項解析

### Q1 — Sequential Consistency violation

Consider initial value `x = 0`. Process `P1` executes `W(x, 1)` and `P2` executes `W(x, 2)`. Process `P3` observes `R(x, 1)` followed by `R(x, 2)`, while `P4` observes `R(x, 2)` followed by `R(x, 1)`. Under which consistency model is this execution INVALID?

- A. Sequential Consistency.
- B. Causal Consistency.
- C. PRAM (FIFO) Consistency.
- D. Slow Memory Consistency.

**答案: A.**
- A: 正確. Sequential Consistency 要求全體同意單一全域順序; `P3` 要求 `W(x, 1)` 先於 `W(x, 2)`, `P4` 要求相反順序, 產生矛盾.
- B: 兩筆寫入無因果鏈 (並行寫入), Causal Consistency 允許不同觀察者看到不同交錯.
- C: 兩筆寫入來自不同處理器, PRAM 合法.
- D: Slow Memory 更寬鬆, 合法.

### Q2 — Cross-model causal chain

Initially `x = 0` and `y = 0`. `P1` executes `W(x, 1)`. `P2` executes `R(x, 1)` then `W(y, 1)`. `P3` executes `R(y, 1)` then `R(x, v)`. Which statement is correct?

- A. Under Sequential Consistency, `v` may legitimately be `0`.
- B. Under Causal Consistency, `v` MUST be `1`, whereas under PRAM Consistency `v` may be `0`.
- C. Under PRAM Consistency, `v` MUST be `1` because `P2` read `x = 1`.
- D. Under Slow Memory Consistency, `v` MUST be `1` because both variables are updated to `1`.

**答案: B.**
- A: Sequential Consistency 強於 Causal Consistency, 必回 `1`.
- B: 正確. 因果鏈 $W(x, 1) \to R(x, 1) \to W(y, 1) \to R(y, 1)$ 強制 Causal 以上模型必回 `1`; PRAM 不追蹤跨處理器因果鏈, 允許回 `0`.
- C: PRAM 只保同一處理器自身寫入順序.
- D: Slow Memory 僅保同處理器同位址順序, 允許回 `0`.

### Q3 — ACID Isolation anomaly

Accounts start with `A = $500` and `B = $200`. Transaction `T1` deducts `$100` from `A` and then adds `$100` to `B`. Concurrently, audit transaction `T2` reads `A = $400` and `B = $200`, reporting a total of `$600` before `T1` finishes crediting `B`. Which ACID property was directly violated?

- A. Atomicity, because the server crashed mid-transaction.
- B. Durability, because the writes were not flushed to disk.
- C. Isolation, because `T2` observed `T1`'s uncommitted intermediate state.
- D. CAP Partition tolerance, because `A` and `B` were on separate networks.

**答案: C.**
- A: `T1` 並未當機, 只是尚未完成就被並行交易讀到半成品.
- B: 與提交後斷電無關.
- C: 正確. Isolation 專責隱藏未提交中間狀態, 確保 `T2` 只看到 `($500, $200)` 或 `($400, $300)`.
- D: Partition tolerance 屬 CAP 定理而非 ACID.

### Q4 — Integrating 2PC with OCC

When combining Two-Phase Commit (2PC) with Optimistic Concurrency Control (OCC) across distributed servers, what happens during 2PC Phase 1 (`canCommit?`) and Phase 2 (`doCommit`)?

- A. Phase 1 acquires global exclusive locks before any reads occur; Phase 2 discards the workspace.
- B. Phase 1 executes each participant's OCC Validation Phase against earlier commits before voting `Yes`/`No`; Phase 2 executes the OCC Update Phase to make tentative writes permanent.
- C. Phase 1 commits tentative writes globally immediately; Phase 2 runs OCC Validation afterward.
- D. OCC eliminates the need for 2PC Phase 1 because optimistic transactions never abort.

**答案: B.**
- A: 預先取鎖是 2PL 而非 OCC, 且提交不應丟棄工作區.
- B: 正確對應講義 P153–P154 的分工.
- C: 未驗證就全域提交會破壞 Isolation 與 Atomicity.
- D: OCC 衝突時須中止, 跨節點仍需 2PC 協調全體一致.

### Q5 — 2PC vs Paxos and blocking

Why is standard Two-Phase Commit (2PC) considered a blocking atomic commitment protocol, unlike majority-quorum consensus protocols such as Paxos?

- A. Because 2PC forbids concurrent local reads on any server.
- B. Because 2PC requires unanimous `Yes` from all participants owning distinct data items, and if the coordinator crashes after a participant votes `Yes` in Phase 1, that participant enters an uncertain state and must wait for the coordinator's decision.
- C. Because 2PC only works with Two-Phase Locking and cannot combine with OCC or MVCC.
- D. Because 2PC guarantees AP availability even during arbitrary network partitions.

**答案: B.**
- A: 本地併發由並行控制協定決定.
- B: 正確. 投出 `Yes` 進入不確定狀態後, 參與者無法單方面判斷全域結果, Coordinator 故障會引發阻塞.
- C: 2PC 與並行控制正交, 可搭 2PL / OCC / MVCC.
- D: Coordinator 失聯即阻塞, 非 AP 無阻塞協定.

---

## 9. 來源與投影片對照

| 講義頁碼 | 投影片主題 | 本章對應算例與圖解 |
| --- | --- | --- |
| P118–P125 | DSM 抽象, 交錯爆炸, Read 錨定與 TOB | 圖 5.1, $s_1 = 5, s_2 = 4$ 共 126 種交錯, 交付順序 vs 實體時間 |
| P126–P129 | Strict/Linearizability, Sequential Consistency 與 ZooKeeper | 圖 5.2–5.4, 四組正反例, `x=1; flag=true`, Intensive Reads/Writes |
| P130–P134 | Causal, PRAM, Slow Memory 與跨模型綜合題 | 圖 5.5–5.8, `W(x,2) -> W(x,7)` 因果鏈, P134 `R(x,?)` 五模型比較 |
| P135–P139 | Synchronization-based, CAP, Eventual Consistency 與實務應用 | 圖 5.9, `acquire`/`release`, 雙節點分區, 衝突偵測 vs 解決, P139 系統表 |
| P140–P147 | Replication vs Transaction, ACID 四性質與 Rollback | 圖 5.10, 銀行轉帳 $A = 500, B = 200$, Isolation 異常與 ACID vs CAP |
| P148–P152 | 並行控制: 2PL 死鎖, OCC 向後驗證與 MVCC | 圖 5.11–5.13, Wait-For Graph, $T_v$ 衝突/安全雙例, $T_3$ 讀 `Obj V2` |
| P153–P155 | 2PC 與 2PL/OCC/MVCC 正交整合與阻塞分析 | 圖 5.14–5.15, Server X/Y 跨機轉帳與 OCC Phase 1 衝突中止路徑 |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P118–P155. (註: 抽取 P145 時的 PDF 裝飾 XObject 缺失警告經逐頁渲染核對確認不影響文字與內容.)
- 經典論文: Lamport (1979) Sequential Consistency; Herlihy & Wing (1990) Linearizability; Kung & Robinson (1981) OCC; Gilbert & Lynch (2002) CAP 定理; Gray (1978) Two-Phase Commit.

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的交錯組合數, 跨模型合法性, Isolation 轉帳不變量與 OCC 衝突驗證算例.
