# Chapter 05 — 資料一致性, 複寫與分散式交易 (Data Consistency, Replication & Distributed Transactions)

## 1. 為什麼複寫資料之後, 系統需要一份"一致性合約"?

前四章已經解決了幾個底層問題: [Chapter 01](01-logical-clocks-checkpointing.md) 建立事件之間的因果順序, [Chapter 02](02-fault-tolerance-paxos-raft.md) 讓多台機器對單一數值達成共識, [Chapter 03](03-zookeeper.md) 透過協調服務管理小型中繼資料, [Chapter 04](04-peer-to-peer-gossip.md) 讓節點在去中心化網路中找到資料位置. 接下來面臨一個直接影響所有資料庫與應用程式的問題: 當同一份變數被複寫 (Replicated) 到多台機器以換取效能與容錯, 而多個程序同時讀寫它時, 系統應該承諾回傳什麼樣的讀取結果? (成大講義 P118–P120).

### 1.1 分散式共享記憶體 (DSM) 的抽象與代價

為了讓開發者不必手動撰寫繁瑣的非同步 `send` 與 `receive` 封包交換邏輯, 系統可以提供 **分散式共享記憶體 (Distributed Shared Memory, DSM)** 的抽象層 (P121–P122). 在 DSM 視角下, 所有程序好像共享同一塊虛擬位址空間, 只需要呼叫 `Read` 與 `Write` 就能交換資料; 實際上底層仍將資料切出多份副本 (`Replica1`, `Replica2`, `Replica3`) 散布於各節點, 並在背景透過網路訊息同步.

![Distributed Shared Memory 抽象與多副本架構 (成大講義 P121)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-dsm-abstraction.png)

圖 5.1 - 分散式共享記憶體 (DSM) 透過 Read/Write 介面隱藏底層訊息傳遞, 實際資料以多份副本保存於各節點 (成大講義 P121).

這層抽象帶來單一位址空間的直覺與較高的程式可攜性, 但沒有消除分散式環境的根本難題: 底層通訊依然依賴訊息傳遞, 效能往往受限於隱性的網路同步開銷; 更重要的是, 開發者必須徹底理解底層所承諾的 **一致性模型 (Consistency Model)**, 否則在多副本並行存取下會寫出看似合理卻隱含資料錯誤的程式.

### 1.2 交錯爆炸與 Consistency Model 的誕生

當多個程序同時對共享記憶體發出操作時, 即使每個程序內部嚴格維持自己的執行順序, 跨程序的操作交錯 (Interleaving) 數量仍會呈組合爆炸成長 (P123). 假設系統有 $n$ 個程序 $P_1, P_2, \dots, P_n$, 各程序依序發出 $s_1, s_2, \dots, s_n$ 個記憶體操作. 全部操作共有 $s_1 + s_2 + \dots + s_n$ 個位置, 由於同一程序的 $s_i$ 個操作彼此相對順序固定不可打亂, 必須除以各程序的內部排列數 $s_i!$, 因此合法的交錯總數為:

$$
\frac{(s_1 + s_2 + \dots + s_n)!}{s_1! \, s_2! \cdots s_n!}
$$

先用一個小規模例子建立直覺: 假設 $P_1$ 依序執行 `W(x, 1)` 與 `R(y)` ($s_1 = 2$), $P_2$ 依序執行 `W(y, 1)` 與 `R(x)` ($s_2 = 2$), 總交錯數為 $\frac{4!}{2!\,2!} = 6$ 種. 換成講義 P123 的例子, 光是兩個程序分別發出 $s_1 = 5$ 與 $s_2 = 4$ 個操作, 就會出現:

$$
\frac{(5 + 4)!}{5! \, 4!} = \frac{362{,}880}{120 \times 24} = 126
$$

種不同的交錯結果. 如果把規模放大到數十台伺服器, 狀態空間早已無法窮舉. 這正是我們定義 **一致性模型** 的目的: 它是一份系統與程式設計師之間的 **合約 (Contract)**, 嚴格規定這群交錯結果之中哪些是系統合法允許發生的, 哪些則絕對不允許出現.

### 1.3 為什麼連 Read 也必須納入排序?

初學者常有一個疑問: 只有 `Write` 會改變記憶體裡的數值, 既然如此, 系統只要排好所有 `Write` 的順序不就夠了嗎? 為什麼一致性模型連 `Read` 都要排序? (P124).

原因在於, 如果沒有讀取操作, 沒有人知道寫入何時生效. 當某個程序發出 `Read` 並讀回數值 $v$ 時, 這個觀測結果就在時間軸上 **錨定 (Anchor)** 了一條先後關係: 它證明寫入 $v$ 的那個 `Write` 此時已經執行並對外可見. 換句話說, 一致性合約本質上是在規範"一連串 `Read` 在數學上被允許回傳哪些數值序列", 並藉此間接迫使系統對底層 `Write` 的可見順序達成約束.

### 1.4 支撐強一致性的通訊原語: 全序廣播 (Total Order Broadcast)

許多強一致性模型在底層都依賴同一個通訊原語: **全序廣播 (Total Order Broadcast, TOB)** (P125):

> If a message m1 is delivered before message m2 to any single process, then m1 MUST be delivered before m2 to all other processes in the group.

講義用"全域且不可破壞的公佈欄"來比喻 TOB: 任何人都可以隨時走到公佈欄釘上紙條, 無論誰由上往下閱讀這面公佈欄, 看到的紙條排列順序都一模一樣. 這裡必須先釐清一組極容易混淆的概念: **訊息交付順序 (Message Delivery Order)** 與 **實體抵達時間 (Physical Delivery Time)** 是兩回事. 假設系統透過 TOB 廣播了 $m_1$ 與 $m_2$, 節點 A 在 10:00:01 交付 $m_1$, 在 10:00:02 交付 $m_2$; 節點 B 因為網路較慢, 在 10:00:05 才交付 $m_1$, 在 10:00:06 交付 $m_2$. 兩台機器的實體抵達時間完全不同, 但兩台機器的交付順序都是 $m_1 \to m_2$, 因此完全滿足 TOB. 這也是 Paxos 與 Multi-Paxos ([Chapter 02](02-fault-tolerance-paxos-raft.md)) 在工程上經常用來實作 TOB 的原因.

## 2. 一致性模型光譜: 一步步放寬哪條規則?

實作越嚴格的一致性合約, 副本之間需要等待的跨網路同步就越多, 延遲越高. 為了在"程式直覺度"與"執行效能"之間找到適合不同應用的平衡點, 分散式系統發展出一條從嚴格到寬鬆的一致性模型光譜 (P126–P134). 以下依序觀察每一層模型究竟放寬了哪一項條件, 以及這個放寬對實際執行結果造成什麼影響. 文中記號 `W(x, v)` 表示將值 $v$ 寫入變數 $x$, `R(x, v)` 表示從變數 $x$ 讀出值 $v$.

### 2.1 Strict Consistency 與 Linearizability

光譜的最嚴格端點是 **嚴格一致性 (Strict Consistency)** (P126):

> Any read to location x must return the value of the most recent write to x, measured by absolute global time.

在絕對全域物理時間下, 只要任何一次對 $x$ 的寫入完成, 世界上所有節點在下一瞬間對 $x$ 發出的讀取都必須立刻看到新值. 假設初始值 $x = 0$, $P_1$ 執行 `W(x, 4)` 完成後, $P_2$ 才開始讀取: 若 $P_2$ 讀到 `R(x, 4)` 則合法; 若 $P_2$ 讀到舊值 `R(x, 0)`, 即使只晚了幾毫秒, 仍直接違反嚴格一致性.

![Strict Consistency 合法與非法執行及程式視角 (成大講義 P126)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-strict-consistency.png)

圖 5.2 - Strict Consistency 正反例: 在絕對時間下 `W(x, 4)` 完成後, 任何後續讀取若回傳舊值 `0` 即違法 (成大講義 P126).

這裡必須嚴格區分 **Strict Consistency** 與 **線性一致性 (Linearizability)** 的理論邊界. 講義 P126 將兩者並列作為光譜頂端, 但在嚴謹的分散式系統理論中, Strict Consistency 假設全系統存在零誤差的絕對全域時鐘與零傳播延遲, 這在受光速與非同步網路限制的真實世界無法完全達成. Herlihy 與 Wing (1990) 提出的 **Linearizability** 則為可實作的最強單物件一致性: 每個操作不再視為零耗時的點, 而是從呼叫 (Invocation) 到回覆 (Response) 的一段時間區間; 系統只要求每個操作看起來像在該區間內的某個"線性化點 (Linearization Point)"原子生效, 且若操作 $A$ 的回覆在真實時間上早於操作 $B$ 的呼叫 (兩者不重疊), 則全域順序中 $A$ 必須排在 $B$ 之前.

舉一個重疊區間的具體例子來體會差別: 假設初始 $x = 0$, $P_1$ 在 $t=1$ 呼叫 `W(x, 4)` 並於 $t=5$ 收到回覆; $P_2$ 在 $t=2$ 呼叫 `R(x)` 並於 $t=4$ 收到回覆. 由於讀寫區間重疊, 在 Linearizability 下 $P_2$ 讀到 `0` (線性化點排在寫入前) 或讀到 `4` (線性化點排在寫入後) 皆合法; 但一旦 $t=5$ 寫入回覆完成, 任何在 $t=6$ 才呼叫的新讀取就 **必須** 讀到 `4`, 絕不可再讀回 `0`.

### 2.2 Sequential Consistency (循序一致性)

要求跨洲際伺服器隨時追蹤絕對物理時間的代價極為高昂. 為了去掉物理時鐘的束縛, Lamport (1979) 定義了 **循序一致性 (Sequential Consistency)** (P127):

> Absolute time is relaxed. Interleaving is arbitrary, provided everyone agrees on the exact same global sequence.

這段定義白話拆解成兩條必須 **同時成立** 的規則:

1. **存在單一全域順序 (Single Global Sequence)**: 整個系統的所有讀寫操作必須能排成一條共同的線性序列, 且所有程序觀測到的值都符合這條序列 (每個讀操作回傳該序列中前一個對同一變數的寫入值).
2. **保留各程序自身順序 (Program Order)**: 在這條全域序列裡, 任一個別程序內部發出的操作先後次序不得被顛倒.

如果只背定義很容易誤判題目, 最好的方式是用四個由淺入深的正例與反例實際推演 (假設初始 $x = 0$):

**正例 1: 放寬絕對時間 (違反 Linearizability, 但符合 Sequential Consistency)**

```text
時間軸由左至右:
P1: [ W(x, 1) ]
P2:                [ R(x, 0) ]
```

在真實物理時間上, $P_1$ 已經先完成 `W(x, 1)`, $P_2$ 稍後才讀到舊值 `0`. 這組執行在 Strict Consistency / Linearizability 下是非法的; 但在 Sequential Consistency 下卻 **完全合法**, 因為我們只需要把全域序列排成:

```text
R(x, 0) -> W(x, 1)
```

這個序列保留了 $P_1$ 自身的順序 (只有一個操作) 與 $P_2$ 自身的順序 (只有一個操作), 且在 `R(x, 0)` 發生時 $x$ 確實仍是初值 $0$. 只要沒有其他操作與這個排列矛盾, 系統就可以合法將 $P_2$ 的讀取"邏輯上排在 $P_1$ 的寫入之前".

**反例 1: 違反單一程序的 Program Order**

```text
P1: W(x, 1) -> W(x, 2)
P2: R(x, 2) -> R(x, 1)
```

嘗試構造一條全域序列會立刻撞牆: $P_1$ 的 Program Order 要求全域序列中 `W(x, 1)` 必須排在 `W(x, 2)` 之前; 然而 $P_2$ 先讀到 `2` 代表在 `R(x, 2)` 之前 `W(x, 2)` 已生效, 之後 $P_2$ 又讀回 `1`, 這要求 `W(x, 1)` 必須在 `W(x, 2)` 之後再次發生. 兩個條件互相矛盾, 因此不存在任何合法全域序列, 該執行 **違反 Sequential Consistency**.

**反例 2: 不同觀察者對全域順序分歧 (講義 P127 原例)**

```text
P1: W(x, 1)
P2: W(x, 2)
P3:          R(x, 1) -> R(x, 2)
P4:          R(x, 2) -> R(x, 1)
```

這組經典反例即使只有一個寫入來自 $P_1$, 一個寫入來自 $P_2$ (各自都不違反單一程序順序), 依然 **違反 Sequential Consistency**! 因為 $P_3$ 的讀取序列要求全域中 $W(x, 1)$ 排在 $W(x, 2)$ 之前, 但 $P_4$ 的讀取序列要求全域中 $W(x, 2)$ 排在 $W(x, 1)$ 之前. 兩位觀察者無法對"同一條全域序列"達成共識. 反過來說, 如果去掉 $P_4$ (或者 $P_4$ 也讀到 `1 -> 2`), 全體同意 $W(x, 1) \to W(x, 2)$ 時便是合法執行.

![Sequential Consistency 合法與非法執行及程式視角 (成大講義 P127)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-sequential-consistency.png)

圖 5.3 - Sequential Consistency 不要求對應真實物理時間, 但要求所有觀察者同意同一條全域順序; $P_3$ 看到 `1 -> 2` 而 $P_4$ 看到 `2 -> 1` 即矛盾 (成大講義 P127).

**程式開發視角 (講義 P127 原例)**: 初始 $x = 0$, `flag = false`. 若 $P_1$ 執行 `x = 1; flag = true;`, $P_2$ 執行 `while (!flag); print(x);`, 在 Sequential Consistency 下 `print(x)` **保證印出 `1`**. 原因很直接: $P_1$ 的 Program Order 強制 `W(x, 1)` 在全域序列中排在 `W(flag, true)` 之前; 當 $P_2$ 跳出迴圈代表它已經在全域序列上越過了 `W(flag, true)`, 因此隨後的 `print(x)` 必定也越過了 `W(x, 1)`, 絕不可能再讀到初始的 `0`.

#### 如何用 TOB 實作 Sequential Consistency?

講義 P128 展示了兩種對應不同工作負載的實作策略, 兩者都用 TOB 確保所有副本套用寫入的順序完全一致, 差別在於把同步等待成本放在"寫"還是"讀":

![Sequential Consistency 兩種實作策略: Intensive Reads vs Intensive Writes (成大講義 P128)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-sequential-impl.png)

圖 5.4 - 實作 Sequential Consistency 的兩種取捨: Intensive Reads 讓本地讀取零等待, 寫入承擔 TOB 延遲; Intensive Writes 讓寫入快速 ACK, 讀取需等本地待套用寫入佇列清空 (成大講義 P128).

在 **Intensive Reads** 策略中, 讀取直接由本地副本即時回傳, 寫入則必須經由 TOB 排好序並等待本地套用後才回覆呼叫者. 在 **Intensive Writes** 策略中, 寫入送入 TOB 後就立刻回覆 `ACK` 讓應用程式繼續往下跑; 但為了守住同一個程序的 Program Order (不能讓剛寫完 `x = 1` 的程序在下一行讀到舊值 `0`), 一旦該程序發出 `Read`, 記憶體管理員必須先檢查本地是否有尚未從 TOB 交付完畢的待套用寫入佇列, 若有就必須阻塞直到佇列排空才回傳讀取結果.

#### 回到真實系統: ZooKeeper 如何體現 Sequential Consistency?

講義 P129 將 [Chapter 03](03-zookeeper.md) 的 ZooKeeper 放回一致性光譜中定位. ZooKeeper 並不是"寫入用一套模型, 讀取用另一套互不相干的模型", 而是透過讀寫分工共同滿足 Sequential Consistency: 所有寫入都轉送 Leader 並經 ZAB (原子廣播) 排出唯一的全域 `zxid` 序列, 而讀取則交給用戶端連線的本地 Follower 直接服務以擴展吞吐量. 由於該 Follower 的進度可能稍微落後 Leader 幾毫秒, 用戶端讀到的資料可能不是絕對物理時間下的最新版本 (因此低於 Linearizability); 然而單一用戶端的讀取沿著同一條全域 `zxid` 序列單調推進, 永遠不會觀測到與全域序列矛盾的倒退或交錯順序. 若特定場景需要拉齊最新狀態, 仍須留意 [Chapter 03 §9](03-zookeeper.md#9-讀取一致性與-sync-的限制) 說明的 `sync()` 限制.

### 2.3 Causal Consistency (因果一致性)

Sequential Consistency 要求連"完全沒有關聯的兩個寫入"也要全體排出同一順序, 這迫使所有節點持續跑昂貴的全域排序協議. 如果兩筆寫入根本沒有因果關係, 不同節點看到不同順序真的有關係嗎? **因果一致性 (Causal Consistency)** 正是為了放寬這個限制而設計 (P130):

> Only writes that are causally related must be observed in the same order. Concurrent writes can interleave differently.

這裡的"因果關係"就是 [Chapter 01](01-logical-clocks-checkpointing.md) 定義的 Happens-Before 關係 ($a \to b$): 只要程序 $P_2$ 先讀到 $P_1$ 的寫入 `W(x, 2)`, 再基於這個結果寫出 `W(x, 7)`, 就構成一條因果鏈 $W(x, 2) \to R(x, 2) \to W(x, 7)$. 講義 P130 的正反例清楚對照了這個邊界:

- **合法執行**: $P_1$ 寫 `W(x, 2)`, $P_2$ 讀 `R(x, 2)` 後寫 `W(x, 7)`, 觀察者 $P_3$ 依序讀到 `R(x, 2)` 再讀到 `R(x, 7)`.
- **非法執行**: 在同一條因果鏈下, $P_3$ 卻先讀到 `R(x, 7)` 再讀到 `R(x, 2)`. 這相當於在社群媒體上先看到別人的回覆留言, 才看到原始貼文, 破壞了因果順序.
- **與 Sequential Consistency 的關鍵差別**: 回到剛才反例 2 的情境 — $P_1$ 獨立寫 `W(x, 1)`, $P_2$ 在沒有讀過 `1` 的情況下獨立寫 `W(x, 2)`. 兩筆寫入是 **並行寫入 (Concurrent Writes)**, 彼此沒有因果鏈! 因此 $P_3$ 讀到 `1 -> 2` 而 $P_4$ 讀到 `2 -> 1`, 在 Sequential Consistency 下非法, 在 **Causal Consistency 下卻完全合法**.

![Causal Consistency 因果鏈正反例與程式視角 (成大講義 P130)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-causal-consistency.png)

圖 5.5 - Causal Consistency 正反例: 因 `W(x, 7)` 因果相依於 `W(x, 2)`, $P_3$ 絕不能先讀到 `7` 再讀到 `2` (成大講義 P130).

這也正好釐清一組關鍵術語差異: **因果順序 (Causal Order)** 是一種 **偏序 (Partial Order)**, 只鎖定有因果路徑的事件先後, 允許並行事件以不同順序在不同節點呈現; **全序 (Total Order)** 則強制全系統對每對事件 (包含彼此無關的並行事件) 都決定唯一先後.

### 2.4 PRAM (FIFO) Consistency 與 Slow Memory Consistency

如果連跨程序的因果鏈 (通常需要附帶 [Chapter 01](01-logical-clocks-checkpointing.md) 的 Vector Clock 來追蹤相依性) 都嫌開銷太大, 系統還可以繼續往下放寬兩層 (P131–P132):

**PRAM (Pipelined RAM / FIFO) Consistency** (P131):

> Only writes issued by the same processor are guaranteed to be seen in issue order. Writes from different processors can interleave differently.

PRAM 的核心目的是允許每個處理器像管線 (Pipeline) 一樣連續送出自己的寫入, 只要同一位寫入者的順序在接收端不顛倒即可, 完全不需追蹤跨處理器的讀寫因果鏈. 因此:
- 若 $P_1$ 寫 `W(x, 1)` 而 $P_2$ 寫 `W(x, 2)`, 觀察者 $P_3$ 看到 `1 -> 2` 且 $P_4$ 看到 `2 -> 1` 完全合法.
- 但若同一個處理器 $P_1$ 依序寫 `W(x, 1)` 與 `W(x, 2)` (或是寫兩個不同變數 `x = 1; y = 2`), 另一台 $P_2$ 就絕對不能先讀到 `2` 再讀到 `1` (也不能讀到 `y = 2` 之後卻還沒看到 `x = 1`).

![PRAM (FIFO) Consistency 正反例與程式視角 (成大講義 P131)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-pram-consistency.png)

圖 5.6 - PRAM (FIFO) Consistency: 不同處理器的寫入可被觀察者看到不同順序, 但同一處理器 $P_1$ 的連續寫入順序絕不可顛倒 (成大講義 P131).

**Slow Memory Consistency** (P132):

> Order is preserved only for writes issued by the same processor directed to the same memory location.

Slow Memory 把最後一條跨變數限制也放開: 即使 $P_1$ 依序寫了 `W(x, 1)` 與 `W(y, 2)`, 因為 `x` 與 `y` 位於不同記憶體位址 (可能落在不同儲存分片), $P_2$ 合法先看到 `R(y, 2)` 卻仍讀到舊值 `R(x, 0)`. 只有當 $P_1$ 對 **同一個位置** 連續寫入 `W(x, 1)` 與 `W(x, 2)` 時, $P_2$ 才不可先讀 `2` 再讀 `1`.

![Slow Memory Consistency 正反例與程式視角 (成大講義 P132)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-slow-memory.png)

圖 5.7 - Slow Memory Consistency: 僅對同處理器, 同位址 (`x`) 維持寫入順序, 跨變數 (`x` 與 `y`) 允許不同步抵達 (成大講義 P132).

### 2.5 五模型光譜總表與跨模型推演例題

將五層模型並列對照, 可以清楚看見每往下一階恰好鬆綁哪一個約束 (P133):

| Consistency Model | Core Guarantee | Condition Relaxed | 對實際執行的影響 |
| --- | --- | --- | --- |
| Strict / Linearizability | 依絕對時間 (或不重疊真實時間) 讀到最新寫入 | 無 (基準) | 寫入完成後全網立即可見, 跨區延遲最高 |
| Sequential Consistency | 全體同意單一全域序列 + 保留各程序 Program Order | Real-Time Order (絕對物理時間) | 允許讀到稍舊版本, 但絕不出現矛盾的全域順序 |
| Causal Consistency | 因果相依寫入以相同順序被所有人觀測 | Concurrent Write Order (並行寫入順序) | 並行寫入可被不同節點看到不同交錯順序 |
| PRAM (FIFO) Consistency | 同一處理器發出的寫入維持發出順序 | Cross-Processor Causal Order (跨程序因果鏈) | 不需追蹤跨節點向量因果, 寫入可管線推送 |
| Slow Memory Consistency | 同一處理器對同一位址的寫入維持順序 | Cross-Location Write Order (跨變數順序) | 不同變數可獨立傳播, 幾乎不需跨分片協調 |

接著用講義 P134 的綜合題驗證這五層界線. 初始狀態 $x = 0, y = 0$:

```text
P1: W(x, 1)
P2:          R(x, 1) -> W(y, 1)
P3:                              R(y, 1) -> R(x, ?)
```

![五種一致性模型綜合比較例題 (成大講義 P134)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-cross-model-example.png)

圖 5.8 - 跨模型綜合判斷例題: `W(x, 1) -> R(x, 1) -> W(y, 1) -> R(y, 1)` 迫使 Causal 以上模型必回 `1`, 而 PRAM/Slow 允許回 `0` (成大講義 P134).

試問 $P_3$ 最後一步 `R(x, ?)` 可以回傳哪些數值?

- **Strict / Sequential / Causal Consistency**: **只能回傳 `1`**. 因為 $P_2$ 讀到 `x = 1` 後才寫出 `y = 1`, 接著 $P_3$ 讀到 `y = 1` 後才讀 `x`, 這串起一條完整的因果鏈 $W(x, 1) \to R(x, 1) \to W(y, 1) \to R(y, 1) \to R(x,?)$. 只要模型至少保證因果順序, `W(x, 1)` 就必然在 $P_3$ 讀 `x` 之前生效, 不可能讀回 `0`.
- **PRAM / Slow Memory Consistency**: **可以回傳 `0` (也可以回傳 `1`)**. 因為 `W(x, 1)` 來自 $P_1$, `W(y, 1)` 來自 $P_2$, 分屬兩個不同處理器! PRAM 與 Slow Memory 都不維護跨處理器因果鏈, 允許 $P_2$ 的寫入比 $P_1$ 的寫入更早抵達 $P_3$, 因此 $P_3$ 看到 `y = 1` 後仍合法讀到尚未抵達的舊值 `x = 0`.

## 3. 跳脫逐筆同步: 同步型一致性, CAP 定理與最終一致性

在前面五種模型中, 系統對每一筆 `Read`/`Write` 都要套用一致規則. 但在真實硬體與大規模雲端服務裡, 還存在另外兩條極具工程價值的設計路線: 一條是只在明確同步點才溝通, 另一條是在網路分區下優先保住可用性 (P135–P139).

### 3.1 Synchronization-based Consistency (Weak / Release Consistency)

如果在一段臨界區 (Critical Section) 裡連續更新十個變數, 每寫一個變數就廣播一次既浪費頻寬, 又會扼殺 CPU 的指令重排最佳化. **同步型一致性 (Synchronization-based Consistency)** 將變數分成一般資料變數與同步變數, 只在進出臨界區時才同步 (P135):

-`acquire(L)`: 取得鎖定時, 將本地快取更新為最新的共享變數狀態.
-`release(L)`: 釋放鎖定時, 將臨界區內累積的本地修改整批推送給其他節點.

在講義 P135 的範例中, $P_1$ 在 `acquire(L)` 與 `release(L)` 之間執行 `x = 1; y = 2;`. 由於其他遵守鎖協定的程序在 $P_1$ 釋放鎖之前根本不會去讀 `x` 與 `y`, CPU 可以自由將本地指令重排成先寫 `y = 2` 再寫 `x = 1` 以榨取硬體效能, 直到 `release(L)` 才一次同步對外公開, $P_2$ 隨後的 `acquire(L)` 即可完整取得兩者的新值.

### 3.2 CAP 定理與 Eventual Consistency

當系統跨機房部署時, 網路斷線與封包遺失無法徹底避免. **CAP 定理** (Eric Brewer 提出, Gilbert 與 Lynch 2002 證明, 講義 P136) 界定了分散式資料儲存在網路分區下的根本取捨 — 任何分散式儲存系統最多只能同時保證以下三項性質中的兩項:

- **Consistency (C)**: 每次讀取都收到最新一次已完成寫入的值, 或收到錯誤 (即 Linearizability 語義).
- **Availability (A)**: 每個送到非故障節點的請求都必須收到非錯誤回應, 但不保證內容是最新的.
- **Partition Tolerance (P)**: 即使網路任意丟棄訊息導致節點分成孤立區塊, 系統仍繼續運作.

用一個雙節點具體情境就能看懂為何三者不可兼得: 假設副本 $N_1$ 與 $N_2$ 初始都有 $x = 0$, 此時兩機之間網路斷裂形成分區 (P). 用戶端向 $N_1$ 寫入 `W(x, 5)`, 另一位用戶端接著向 $N_2$ 讀取 `R(x)`. 由於 $N_1$ 與 $N_2$ 無法互通, 系統只剩兩種選擇: 要麼為了守住 **C (CP 系統)**, 讓 $N_1$ 拒絕寫入或 $N_2$ 拒絕讀取回傳錯誤 (犧牲 A); 要麼為了守住 **A (AP 系統)**, 讓兩側照常服務, 結果 $N_2$ 回傳舊值 `0` (犧牲 C). 因為實體網路不可能零分區, 工程師真正面臨的是 **分區發生時選擇 CP 還是 AP**.

選擇 AP 的代表就是 **最終一致性 (Eventual Consistency)** (P137):

> If we wait long enough without any new writes, all replicas will naturally synchronize and hold the same data.

它不保證寫完當下全網立刻一致, 而是透過背景反熵同步 (如 [Chapter 04](04-peer-to-peer-gossip.md) 的 Gossip Anti-Entropy) 讓副本逐步收斂. 因為分區期間允許不同副本同時接受各自的新寫入, 系統必然面臨版本分歧. 這裡必須嚴格區分兩個常被混為一談的步驟: **衝突偵測 (Conflict Detection)** 與 **衝突解決 (Conflict Resolution)**. 使用 [Chapter 01](01-logical-clocks-checkpointing.md) 的 **Vector Clocks** 可以精確比較兩個版本是否為並行寫入 (例如 $[2, 0]$ 與 $[1, 1]$ 互不包含), 這屬於 **偵測**; 偵測出衝突之後, 系統決定要保留時間戳較大者 (**Last-Write-Wins, LWW**, 代價是可能靜默丟棄另一筆更新), 還是把兩個購物車清單取聯集交給應用合併, 這才屬於 **解決**.

![共享記憶體一致性模型層級圖 (成大講義 P138)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-consistency-hierarchy.png)

圖 5.9 - 共享記憶體一致性模型層級: 由最內層 Strict / Linearizability 向外逐層放寬約束, 並旁列鎖點同步型 (Weak/Release) 與 AP 最終一致性 (成大講義 P138).

## 4. 從單一變數複寫跨入分散式交易: ACID 與深入剖析 Isolation

講完複寫一致性後, 講義 P140 劃出一道關鍵分界線: **Replication (複寫)** 與 **Transaction (交易)** 解決的是兩個不同維度的問題, 絕不能混為一談:

| 比較面向 | Replication (複寫) | Transaction (交易) |
| --- | --- | --- |
| 保護對象 | **單一資料項 (或變數)** 散布在多台機器上的多份副本 | 跨越 **多個不同資料項**, 綁定為同一邏輯單元的一連串操作 |
| 核心目標 | 提高可用性, 讀取擴展與單機容錯 | 維持跨紀錄的結構與商業邏輯完整性 |
| 評估標準 | 一致性模型 (Linearizability, Sequential, Causal, Eventual) | ACID 四項性質 (Atomicity, Consistency, Isolation, Durability) |

在程式模型上 (P141), 交易透過五個標準介面界定生命週期: `openTransaction()` 開啟交易上下文, `read(T, obj)` 與 `write(T, obj, val)` 在交易內存取多個物件, 最後視邏輯是否成功呼叫 `closeTransaction(T)` 提交或 `abortTransaction(T)` 取消回滾. 講義 P141 的銀行轉帳程式碼完整呈現這個流程:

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

為了讓 ACID 四個抽象名詞變成可推演的機制, 講義 P142–P146 固定使用同一組 **銀行轉帳情境**:
- **初始狀態**: 帳戶 $A = 500$, 帳戶 $B = 200$, 銀行總額 $A + B = 700$.
- **交易** $T_1$: 從 $A$ 扣 $100$, 再加 $100$ 到 $B$.
- **交易** $T_2$: 銀行稽核, 讀取 $A$ 與 $B$ 並計算總額 $A + B$.

### 4.1 Atomicity (原子性: 全做或全不做)

**Atomicity** 要求一筆交易內的所有修改要麼全部生效, 要麼在發生錯誤或當機時全部撤銷 (P143). 若沒有原子性, $T_1$ 剛執行完 `write(A, 400)` 伺服器就斷電當機, 重啟後資料庫剩下 $A = 400, B = 200$, 憑空蒸發了 $100$ 元! 具備原子性時, 系統重啟恢復會檢查交易紀錄, 發現 $T_1$ 從未抵達 `closeTransaction()`, 便自動執行 **Rollback (回滾)** 將 $A$ 復原為 $500$.

### 4.2 Consistency (ACID 一致性) 與 CAP 一致性的嚴格區分

**ACID 的 Consistency** 指的是交易執行前後必須維持應用層定義的 **不變量 (Invariants)**, 例如轉帳前後總額 $A + B = 700$ 且餘額 $\ge 0$ (P144). 假設程式碼有 Bug, 扣了 $A$ $100$ 元卻只加了 $B$ $50$ 元, 資料庫的約束檢查偵測到總額變成 $650$ 違反規則, 強制中止 $T_1$ 以守護資料完整性.

這裡務必將 **ACID Consistency** 與前面 §3.2 的 **CAP Consistency** 徹底分開:
- **CAP Consistency** 討論的是"多台副本之間的讀取新鮮度"(Linearizability), 針對單一物件在網路分區下會不會讀到舊值.
- **ACID Consistency** 討論的是"資料本身是否遵守應用程式的業務約束條件"(例如外鍵完整性, 餘額不為負, 總帳守恆). 即使是一台沒有任何副本的單機資料庫, 依然必須遵守 ACID Consistency, 儘管 CAP 定理對單機系統根本不適用.

### 4.3 Isolation (隔離性: 隱藏未提交的中間狀態)

即使 $T_1$ 程式碼完全無誤, 具備 Atomicity 且最後成功提交, 只要系統允許 $T_1$ 與稽核交易 $T_2$ **同時執行 (Concurrent Execution)**, 缺乏 **Isolation (隔離性)** 就會釀成嚴重資料異常 (P145).

完整追蹤 **缺乏 Isolation** 時的逐步執行狀態:

1. 初始資料庫狀態: $A = 500, B = 200$ (總額 $= 700$).
2. $T_1$ 執行第一步, 扣款 `write(A, 400)`. 此時 $T_1$ 尚未幫 $B$ 入帳, 也還沒有提交.
3. 同時執行的 $T_2$ 此刻讀出 $A = 400$ (讀到 $T_1$ 的未提交修改!), 接著讀出尚未更新的 $B = 200$.
4. $T_2$ 計算並回報銀行總額 $400 + 200 = 600$! 稽核警報立刻誤響, 認為銀行少了 $100$ 元.
5. 數毫秒後 $T_1$ 執行 `write(B, 300)` 並成功 `commit`, 資料庫恢復成 $A = 400, B = 300$ (總額 $= 700$).

```mermaid
sequenceDiagram
    participant T1 as T1 (轉帳 100: A→B)
    participant DB as Database (初始 A=500, B=200)
    participant T2 as T2 (稽核 A+B)
    T1->>DB: write(A, 400) [尚未提交]
    Note over DB: 暫時中間狀態：A=400, B=200 (總額暫為 600)
    T2->>DB: read(A) → 400, read(B) → 200
    Note over T2: 缺乏 Isolation：讀到半成品，誤報總額 = 600
    T1->>DB: write(B, 300), commit
    Note over DB: 提交後最終狀態：A=400, B=300 (總額 = 700)
```

圖 5.10 - 沒有 Isolation 保護時, 並行交易 $T_2$ 會觀測到 $T_1$ 尚未提交的中間狀態, 算出從未合法存在過的總額 $600$ (成大講義 P145).

這正是 **Isolation 的目的**: 隱藏尚未提交交易的中間狀態, 讓每一筆交易看起來像獨占資料庫一樣執行. 講義 P145 指出系統有兩種典型手段能讓 $T_2$ 避開 $600$:
- **等待 (Locking / 2PL)**: $T_1$ 取得 $A$ 與 $B$ 的排他鎖直到提交才釋放; $T_2$ 嘗試讀 $A$ 時被阻塞等待, 待 $T_1$ 提交後 $T_2$ 才讀到完整的 $(A=400, B=300)$, 總額為 $700$.
- **快照版本 (Multi-Versioning / MVCC)**: 系統提供給 $T_2$ 在 $T_1$ 提交前的一致歷史快照 $(A=500, B=200)$, 總額同樣為 $700$, 且 $T_2$ 完全不需等待 $T_1$.

除了上述 **髒讀 (Dirty Read)** (讀到未提交的中間值 — 若 $T_1$ 最後甚至中止回滾, $T_2$ 讀到的資料根本從未生效過!), 隔離不足在實務資料庫還會引發幾類經典異常:
- **不可重複讀 (Non-Repeatable Read)**: $T_2$ 先讀 $A = 500$, 中間 $T_1$ 將 $A$ 改為 $400$ 並提交, $T_2$ 在同一筆交易內再讀一次 $A$ 卻變成 $400$, 同筆交易前後結果不一致.
- **更新遺失 (Lost Update)**: 兩個並行轉帳交易都同時讀到 $A = 500$, 各自扣除 $100$ 後都把 $400$ 寫回 $A$, 實際上應剩 $300$, 結果有一筆扣款被靜默覆蓋!

最高標準的隔離稱為 **可序列化 (Serializability)**, 保證任何並行執行的最終結果必定等價於某一條循序執行順序 (例如"先完整跑完 $T_1$ 再跑 $T_2$"或"先完整跑完 $T_2$ 再跑 $T_1$"). 實務資料庫有時為了吞吐量會採用較弱的隔離層級 (如 Read Committed 或 Snapshot Isolation), 開發者必須清楚所選層級究竟擋下了哪些異常.

### 4.4 Durability 與 Rollback 的三種工程實作

**Durability (持久性)** 保證只要 `closeTransaction()` 向呼叫者回傳成功, 該筆交易的結果就已經安全落盤至非揮發媒體 (SSD 或複寫 Write-Ahead Log), 即使下一毫秒斷電重啟, 轉帳紀錄絕不會消失 (P146).

而每當交易遭遇伺服器當機, 網路斷線, 死鎖或驗證衝突而必須中止時, 系統必須靠 **Rollback (回滾)** 將資料庫復原到一致狀態以履行 Atomicity (P147). 對應不同的並行控制架構, Rollback 有三種經典實作手段:

1. **預寫日誌復原 (Write-Ahead Logging / Undo Log)**: 在原地覆寫任何資料前, 先把"舊值"寫進 Undo Log; 一旦中止, 反向掃描 Undo Log 把舊值填回原處.
2. **暫存工作區丟棄 (Tentative Workspaces)**: 用於 OCC, 交易期間只在私密本地複本上修改, 根本還沒動到真實資料庫; 中止回滾只需直接丟棄整個工作區, 成本幾乎為零.
3. **多版本無效標記 (Multi-Versioning / MVCC)**: 寫入時建立新版本而不覆寫舊版; 中止時只需將尚未提交的新版本標記為無效/刪除, 舊版本原封不動.

## 5. 如何落實 Isolation: 三大並行控制協定 (2PL, OCC, MVCC)

理解了 Isolation 要防堵哪些異常之後, 接著看資料庫引擎實際用來落實 Isolation 的三套主流 **並行控制 (Concurrency Control)** 協定 (P148–P152).

### 5.1 悲觀鎖定: Two-Phase Locking (2PL) 與死鎖

**悲觀並行控制 (Pessimistic Concurrency Control)** 假設衝突很常發生, 採取"先鎖再做"的策略. **兩階段鎖定 (Two-Phase Locking, 2PL)** 規定每筆交易的鎖操作分成兩個階段: 成長期 (Growing Phase, 只能申請新鎖不能釋放任何鎖) 與縮減期 (Shrinking Phase, 一旦開始釋放任何鎖就不得再申請新鎖). 實務上多採 **Strict 2PL**, 將所有排他鎖一直持有到交易提交或中止那一刻才統一釋放, 避免其他交易讀到尚未提交的修改 (杜絕 Dirty Read 與連鎖中止).

但鎖定機制有一個與生俱來的風險: **死鎖 (Deadlock)** (P149). 以講義 P149 的雙向轉帳原例追蹤:
- 初始狀態: $A$ 與 $B$ 皆未上鎖.
- $T_1$ 要從 $A$ 轉帳到 $B$ (需要依次鎖住 $A$, 再鎖住 $B$).
- $T_2$ 要從 $B$ 轉帳到 $A$ (需要依次鎖住 $B$, 再鎖住 $A$).
- 交錯步驟: Step 1, $T_1$ 成功鎖住 $A$, 同時 $T_2$ 成功鎖住 $B$. Step 2, $T_1$ 請求鎖 $B$ 發現由 $T_2$ 持有, 開始等待 $T_2$. Step 3, $T_2$ 請求鎖 $A$ 發現由 $T_1$ 持有, 開始等待 $T_1$.
- 結果: 在 **等待圖 (Wait-For Graph)** 上形成循環等待 $T_1 \to T_2 \to T_1$, 兩者永遠僵持, 系統必須靠死鎖偵測器 (掃描等待圖找環路並挑一位犧牲者中止回滾) 或鎖逾時打破僵局.

![2PL 並行轉帳死鎖範例與 Wait-For Graph (成大講義 P149)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-2pl-deadlock.png)

圖 5.11 - 2PL 並行轉帳死鎖與 Wait-For Graph: $T_1$ 持有 `Obj A` 等待 `Obj B`, $T_2$ 持有 `Obj B` 等待 `Obj A`, 形成循環等待 (成大講義 P149).

### 5.2 樂觀並行控制: Optimistic Concurrency Control (OCC) 完整運作流程

如果系統大多是讀取查詢, 彼此改到同一筆紀錄的機率很低, 讓每筆交易都頻繁加鎖, 解鎖與維護死鎖偵測反而拖垮效能. **樂觀並行控制 (Optimistic Concurrency Control, OCC, Kung & Robinson 1981)** 反其道而行: 它假設衝突很少發生, 允許所有交易 **不上鎖, 不阻塞** 地在私有空間自由運算, 直到真正準備提交前才集中驗證有沒有撞車 (P150).

每筆 OCC 交易完整走過三個階段:

1. **工作階段 (Working / Read Phase)**: 交易啟動時讀取已提交的資料庫快照, 記錄自己讀過的所有物件集合 — **讀集合 (Read Set)** $\mathrm{RS}$, 並將運算與寫入全部暫存在私有的 **暫存工作區 (Private Tentative Workspace)**, 記錄 **寫集合 (Write Set)** $\mathrm{WS}$. 因為完全沒動到全域資料也沒上鎖, 絕不會發生死鎖, 其他交易也看不到半成品.
2. **驗證階段 (Validation Phase)**: 當交易 $T_v$ 呼叫 `closeTransaction()` 時觸發. 系統檢查在 $T_v$ 的 Working Phase 期間 (從 $T_v$ 開始讀取到進入驗證為止), 是否有任何已經搶先提交的交易 $T_i$ 破壞了 $T_v$ 讀過的資料. 在講義 P150 採用的 **向後驗證 (Backward Validation)** 中, $T_v$ 主動比對自己的讀集合與那些早期已提交交易的寫集合:

$$
\mathrm{RS}(T_v) \cap \mathrm{WS}(T_i) = \emptyset \quad \text{for all } T_i \text{ committed during } T_v\text{'s working phase}
$$

3. **更新階段 (Update / Write Phase)**: 若對所有相關的 $T_i$ 交集皆為空 (驗證通過), 系統才將 $T_v$ 暫存工作區內的修改正式寫入全域資料庫; 若交集非空 (驗證失敗), 系統直接中止 $T_v$, 丟棄其暫存工作區 (回滾成本極低) 並讓應用重試.

對應講義 P150 的時間軸情境, 假設資料庫初始為 $A = 500, B = 200, C = 300$. 交易 $T_1$ 在 $T_v$ 開始之前已經完成 Update 提交, 因此 $T_v$ 可以安全讀取 $T_1$ 的結果; 但在 $T_v$ 執行 Working Phase 的過程中, $T_2$ 與 $T_3$ 先後完成驗證與更新提交:

![OCC 向後驗證時間軸範例 (成大講義 P150)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-occ-validation.png)

圖 5.12 - OCC 向後驗證時間軸: $T_v$ 安全讀取啟動前已提交的 $T_1$, 進入 Validation Phase 時沿紅虛線主動檢查在其 Working Phase 期間提交的 $T_2$ 與 $T_3$ 是否修改過 $\mathrm{RS}(T_v)$ (成大講義 P150).

用兩組具體數值來驗證這個判斷為何必要:

- **衝突案例 (驗證失敗 -> 中止)**: $T_v$ 要從 $A$ 轉 $100$ 到 $B$, 在 Working Phase 讀到 $A = 500, B = 200$ ($\mathrm{RS}(T_v) = \{A, B\}$), 於私有工作區算好 `{A: 400, B: 300}`. 在 $T_v$ 運算期間, $T_2$ 從 $A$ 轉 $50$ 到 $C$ 並搶先提交, 資料庫變為 $A = 450, C = 350$ ($\mathrm{WS}(T_2) = \{A, C\}$). 當 $T_v$ 進入 Validation Phase, 檢查 $\mathrm{RS}(T_v) \cap \mathrm{WS}(T_2) = \{A\} \ne \emptyset$! 設想若放行 $T_v$ 把工作區的 `A = 400` 寫回全域, $T_2$ 的 $50$ 元扣款就會被覆蓋蒸發 (Lost Update). 因此驗證失敗攔下 $T_v$, 丟棄其工作區; $T_v$ 重試時重新讀取 $A = 450$, 算出正確的 $A = 350, B = 300$.
- **安全案例 (驗證通過 -> 更新)**: 假如在 $T_v$ 運算期間提交的只有 $T_3$, 而 $T_3$ 只更新了 $C$ ($\mathrm{WS}(T_3) = \{C\}$). 此時 $\mathrm{RS}(T_v) \cap \mathrm{WS}(T_3) = \{A, B\} \cap \{C\} = \emptyset$, 兩者毫無交集, $T_v$ 驗證通過並進入 Update Phase 正式寫入 `{A: 400, B: 300}`.

在真實多執行緒資料庫中還要注意一個細節: 若兩筆並行交易同時進入 Validation Phase 與 Update Phase, 系統必須將"驗證 + 更新"放進一個短暫的序列化臨界區 (或額外檢查 Write-Write 衝突 $\mathrm{WS}(T_v) \cap \mathrm{WS}(T_i) = \emptyset$), 否則兩筆同時通過檢查的交易在 Update 期間交錯寫入同一物件仍可能互相覆蓋.

### 5.3 時間戳排序: Multi-Version Concurrency Control (MVCC)

在 2PL 下讀取會被寫入鎖卡住, 在 OCC 下高寫入衝突會導致大量白作工重試. **多版本並行控制 (Multi-Version Concurrency Control, MVCC)** 換了一個思路: 與其讓讀寫互相搶同一個儲存格, 不如讓每次寫入都建立一個帶時間戳的新版本, 舊版本先保留不覆寫 (P151).

每筆交易在啟動時獲配一個單調遞增的時間戳 (Timestamp). 講義 P151 給出明確的版本選擇規則: 假設時間順序為 $T_1 < T_2 < T_3 < T_4$, 物件已有三個歷史版本 `Obj V1` (由 $T_1$ 建立), `Obj V2` (由 $T_2$ 建立) 與 `Obj V4` (由 $T_4$ 建立). 當 $T_3$ 發出讀取請求時, 系統完全不需加鎖, 直接忽略所有時間戳大於 $T_3$ 的未來版本 (`Obj V4`), 並從早於 $T_3$ 的已提交版本中挑選 **時間戳最大者** — 即 `Obj V2`. 這樣一來, 寫入者建立新版本不會擋住讀取者, 讀取者看歷史快照也不會擋住寫入者; 代價則是過時的歷史版本會持續累積佔用空間, 系統必須在背景定期執行 **垃圾回收 (Garbage Collection)** 清理不再被任何活躍交易需要的舊版本.

![MVCC 時間戳排序與歷史版本選取範例 (成大講義 P151)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-mvcc-timeline.png)

圖 5.13 - MVCC 讀取規則: $T_3$ 忽略較晚的 `Obj V4`, 直接選取早於自身時間戳的最大已提交版本 `Obj V2` (成大講義 P151).

### 5.4 三大並行控制協定比較

選擇哪套協定取決於應用的讀寫比例與衝突密度 (P152):

| Protocol | Core Mechanism | 優勢與代價 | 最適合的應用場景 |
| --- | --- | --- | --- |
| Locks (2PL) | 互斥鎖定, 衝突時排隊等待 | 嚴格保序, 避免衝突後浪費重算; 但有鎖管理開銷與死鎖風險 | 寫入密集, 熱點資料衝突率高的負載 (如高頻帳務扣款) |
| Optimistic (OCC) | 本地工作區運算 -> 驗證 -> 更新 | 執行期無鎖開銷, 無死鎖; 但高衝突時中止重試率飆升 | 讀取密集, 衝突機率低的負載 (如內容管理, 低競爭設定更新) |
| Time Ordering (MVCC) | 時間戳 + 多版本歷史快照 | 讀不阻塞寫, 寫不阻塞讀, 高併發表現佳; 但有舊版本儲存膨脹與 GC 清理成本 | 高併發混合讀寫 (如現代關聯式與分散式資料庫) |

## 6. 跨節點分散式交易: Two-Phase Commit (2PC) 與並行控制的整合

前面幾節都在解決"單一資料庫實例"的並行與崩潰問題. 當系統規模擴大到將帳戶 $A$ 放在 **Server X**, 將帳戶 $B$ 放在 **Server Y** 時, 一筆轉帳交易被拆成兩個子交易跨機執行 (P153–P154). 如果 Server X 順利提交扣款, Server Y 卻因磁碟滿或衝突而中止, 整筆交易的 **Atomicity** 就被破壞了! 為了解決跨獨立伺服器的全域一致提交, 系統引入 **兩階段提交 (Two-Phase Commit, 2PC)**.

### 6.1 兩個必須嚴格區分的觀念: 2PL vs 2PC, 共識 vs 原子提交

開始走流程前, 先把兩組名稱相近, 最容易搞混的觀念徹底劃清:

1. **Two-Phase Locking (2PL) vs Two-Phase Commit (2PC)**: 兩者名字裡都有 "Two-Phase", 職責卻完全 **正交 (Orthogonal)**! **2PL** 是並行控制機制, 透過"成長期取鎖, 縮減期放鎖"保護 **Isolation**; **2PC** 是跨節點提交協調協定, 透過"Phase 1 投票準備, Phase 2 全域決定"保護 **Atomicity**. 因此 2PC 不綁定 2PL, 它可以自由搭配 2PL, OCC 或 MVCC 任何一種並行控制協定運作.
2. **Consensus (共識, 如 Paxos/Raft) vs Atomic Commitment (原子提交, 如 2PC)**: [Chapter 02](02-fault-tolerance-paxos-raft.md) 的 Paxos/Raft 是讓一群持有 **同一份複寫資料** 的副本透過 **多數法定人數 (Majority Quorum)** 選出同一個值, 只要多數存活就能在少數故障下繼續提交; 反之, 2PC 的每位參與者掌管 **不同的資料分片** (Server X 管帳戶 $A$, Server Y 管帳戶 $B$), 必須獲得 **全體一致 (Unanimous) 的 `Yes`** 才能提交 — 只要任何一位參與者投 `No` 或失聯, 整筆交易就必須全體中止!

### 6.2 2PC 完整運作流程與故障阻塞分析

2PC 包含單一 **協調者 (Coordinator)** 與多個 **參與者 (Participants)**, 初始狀態下各參與者已執行完本地子交易邏輯但尚未永久生效 (P153):

1. **Phase 1 (Prepare / Voting Phase)**: 當應用呼叫 `closeTransaction()` 時, Coordinator 將交易標為準備中並向所有參與者發送 `canCommit?`. 每位參與者執行本地安全檢查 (依所搭配的並行控制協定確認能否提交), 若可以提交, 必須 **先將預寫日誌與待提交資料安全落盤 (Force-write to Disk)** 以確保自己即使等一下當機重啟也履行得了承諾, 然後才回覆 `Yes`; 若檢查失敗或本地故障, 則回覆 `No` (並可直接本地中止).
2. **Phase 2 (Commit / Decision Phase)**:
   - **全體皆投 `Yes`**: Coordinator 先將全域 `Commit` 決定持久化寫入自己的日誌, 再向所有參與者發送 `doCommit`. 各參與者套用最終更新, 清理交易資源並回傳 `ACK`.
   - **任一人投 `No` 或逾時未回**: Coordinator 記錄 `Abort` 決定並向所有投過 `Yes` 的參與者廣播 `doAbort`, 各參與者執行本地 Rollback 並回傳 `ACK`.

![Two-Phase Commit (2PC) 兩階段訊息交換圖 (成大講義 P153)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch05-2pc-protocol.png)

圖 5.14 - 2PC 正常提交訊息流: Coordinator 於 Phase 1 送出 `canCommit?` 收集全體 `Yes`, 再於 Phase 2 廣播 `doCommit` 並收回 `ACK` (成大講義 P153).

**故障與阻塞限制 (Blocking Problem)**: 檢視兩種截然不同的當機時機:
- **參與者在投 `Yes` 之前當機**: Coordinator 收不到回覆逾時, 可以安全決定 `Abort`, 通知其他存活參與者回滾, 系統不阻塞.
- **參與者已投出 `Yes`, 隨後 Coordinator 在發出 `doCommit`/`doAbort` 之前當機**: 這位投完 `Yes` 的參與者陷入 **不確定狀態 (Uncertain State)**. 它不敢自己偷偷中止 (因為 Coordinator 可能已經把 `doCommit` 送給另一台參與者!), 也不敢自己偷偷提交 (因為另一台參與者可能投了 `No`!). 因此它只能死守著已佔用的鎖或預留資源 **無限阻塞等待** Coordinator 恢復並揭曉日誌裡的全域決定. 實務高可用分散式資料庫 (如 Google Spanner) 常把 Coordinator 本身用 Paxos/Raft 複寫成多副本群體, 來大幅降低協調者單點當機引發長期阻塞的機率.

### 6.3 實戰整合: 2PC 如何與 OCC, 2PL, MVCC 配合?

講義 P154 用同一個跨伺服器轉帳案例 — 交易 $T_1$ 從 **Server X** 的帳戶 $A$ 轉 $100$ 元到 **Server Y** 的帳戶 $B$ (初始 $A=500, B=200$) — 展示三種組合在 Phase 1 與 Phase 2 的確切職責. 其中 **2PC 結合 OCC 驗證階段** 是最容易畫錯執行順序的關鍵組合, 我們透過正常與衝突兩條完整路徑逐步推演.

#### 組合一: 2PC + Optimistic Concurrency Control (OCC)

- **2PC 啟動前 (Working Phase)**: $T_1$ 在 Server X 讀取 $A = 500$ 並在本地私有工作區寫下 `A = 400` ($\mathrm{RS}_X = \{A\}, \mathrm{WS}_X = \{A\}$); 同時在 Server Y 讀取 $B = 200$ 並在本地私有工作區寫下 `B = 300` ($\mathrm{RS}_Y = \{B\}, \mathrm{WS}_Y = \{B\}$). 兩邊此刻都沒有上全域鎖, 也不影響其他查詢.
- **2PC Phase 1 (`canCommit?`) 對應 OCC Validation Phase**:
  Coordinator 問 Server X 與 Server Y `canCommit?(T1)`. 兩台伺服器各自在本地啟動 **OCC 驗證階段**, 檢查在 $T_1$ 的 Working Phase 期間, 是否有其他已提交交易修改過 $T_1$ 的本地讀集合:
  - **情境 A (雙邊驗證通過 -> 進入 Phase 2 Update)**: Server X 確認沒有其他交易動過 $A$, Server Y 確認沒有其他交易動過 $B$. 兩邊將工作區持久化並保護受驗證的物件 (在 Phase 1 投出 `Yes` 到 Phase 2 完成之間的短空窗內, 伺服器必須透過短鎖或序列化驗證防止另一筆並行交易搶先改動 $A$ 或 $B$, 否則 Phase 1 的承諾會失效), 接著雙雙回覆 `Yes`. Coordinator 收集到全體 `Yes` 後發出 `doCommit`, Server X 與 Server Y 才執行 **OCC Update Phase**, 將私有工作區的 `A = 400` 與 `B = 300` 正式寫入全域狀態.
  - **情境 B (單邊驗證衝突 -> 全體 Abort)**: 假設在 $T_1$ 工作期間, 另一筆交易 $T_2$ 已經在 Server X 提交了從 $A$ 提款 $50$ 元 ($\mathrm{WS}_X(T_2) = \{A\}$), 而 Server Y 的 $B$ 完全沒有衝突. 進入 Phase 1 後, Server Y 驗證通過回覆 `Yes`, 但 **Server X 的 OCC 驗證偵測到衝突** ($\mathrm{RS}_X(T_1) \cap \mathrm{WS}_X(T_2) = \{A\} \ne \emptyset$), 立即回覆 `No`! Coordinator 只要收到一個 `No` 就立刻決定 `Abort` 並向兩邊廣播 `doAbort`: Server X 與 Server Y 只需把各自的私有工作區直接丟棄! 最終 $A = 450$ (保留 $T_2$ 的結果), $B = 200$, 既沒有 Lost Update (守住 Isolation), 也沒有只改一邊的半套轉帳 (守住 Atomicity).

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant X as Server X (Acc A, T2 已改 A)
    participant Y as Server Y (Acc B, 無衝突)
    Note over X,Y: Working Phase: T1 在本地工作區算 A=400, B=300
    C->>X: Phase 1: canCommit? (觸發本地 OCC Validation)
    C->>Y: Phase 1: canCommit? (觸發本地 OCC Validation)
    Note over X: 檢查 RS(T1) ∩ WS(T2) = {A} ≠ ∅ → 衝突！
    Note over Y: 檢查 RS(T1) ∩ WS(earlier) = ∅ → 安全
    X-->>C: No (驗證失敗)
    Y-->>C: Yes (驗證通過)
    Note over C: 收到 No → 決定全域 Abort
    C->>X: Phase 2: doAbort
    C->>Y: Phase 2: doAbort
    Note over X,Y: 雙邊直接丟棄本地暫存工作區，真實資料毫髮無傷
```

圖 5.15 - 2PC + OCC 衝突中止路徑: 即使 Server Y 驗證通過, 只要 Server X 在 Phase 1 的 OCC Validation 偵測到讀寫衝突並投 `No`, Coordinator 立即廣播 `doAbort` 讓雙方丟棄私有工作區 (成大講義 P150, P153–P154).

#### 組合二: 2PC + Locks (2PL)

在 2PC 開始前, $T_1$ 已經在 Server X 取得 $A$ 的排他鎖, 在 Server Y 取得 $B$ 的排他鎖並寫入暫存修改與 Undo/Redo Log. **Phase 1 (`canCommit?`)** 時, Server X 與 Server Y 確認 $T_1$ 成功取得且仍然持有這兩把排他鎖, 預寫日誌安全落盤後回覆 `Yes` (此時 **絕不可提早放鎖**, 否則別的交易會在不確定期間讀到中間狀態!). 直到 **Phase 2 (`doCommit`/`doAbort`)** 抵達並套用或回滾完成後, 兩台伺服器才正式釋放排他鎖.

#### 組合三: 2PC + Time Ordering (MVCC)

**Phase 1 (`canCommit?`)** 時, Server X 與 Server Y 驗證沒有時間戳比 $T_1$ 更新的交易修改或破壞 $A$ 與 $B$ 的時間序規則 (講義提及檢查存取與寫入時間戳狀態, 並產生尚未提交的新版本), 確認安全且落盤後回覆 `Yes`. **Phase 2 (`doCommit`)** 抵達後, Server X 與 Server Y 將這些未提交的新版本原子標記為 **Committed**, 讓之後的新交易開始可見; 若收到 `doAbort`, 則將新版本標為無效等待後續垃圾回收.

| 2PC 整合組合 | Phase 1 (`canCommit?`) 本地動作 | Phase 2 (`doCommit`) 本地動作 | 全域中止 (`doAbort`) 動作 |
| --- | --- | --- | --- |
| 2PC + 2PL | 確認排他鎖仍持有且日誌落盤 -> 投 `Yes` (不可先放鎖) | 套用更新並釋放排他鎖 | 依 Undo Log 還原並釋放排他鎖 |
| 2PC + OCC | 執行本地 **OCC Validation Phase** 檢查衝突並保護空窗 -> 投 `Yes`/`No` | 執行 **OCC Update Phase** 將工作區寫入全域 | 直接丟棄本地私有暫存工作區 |
| 2PC + MVCC | 驗證無更新時間戳衝突並建立未提交新版本 -> 投 `Yes` | 將未提交版本標記為 Committed 對外可見 | 將未提交版本標記為無效 |

## 7. 銜接下一章: 從一致性合約走入底層儲存引擎

本章確立了分散式資料複寫的一致性光譜, 以及跨節點多紀錄交易的 ACID/2PC 設計原則. 然而, 這些上層協議最終都得落在實體磁碟與記憶體上執行: 單機儲存引擎如何承受每秒數十萬筆寫入而不被磁碟尋道拖垮? 又為什麼像 HBase 這樣的分散式寬欄資料庫選擇對單列提供強一致性, 卻主動放棄跨列的 2PC 交易? [Chapter 06](06-leveldb-hbase.md) 將深入硬碟物理極限, 從 B+ Tree 的寫入放大推導出 LevelDB 的 LSM-Tree 與 HBase 分散式架構.

## 8. 英文選擇題與逐項解析

### Q1 — Sequential Consistency violation

Consider initial value `x = 0`. Process `P1` executes `W(x, 1)` and `P2` executes `W(x, 2)`. Process `P3` observes `R(x, 1)` followed by `R(x, 2)`, while `P4` observes `R(x, 2)` followed by `R(x, 1)`. Under which consistency model is this execution INVALID?

- A. Sequential Consistency.
- B. Causal Consistency.
- C. PRAM (FIFO) Consistency.
- D. Slow Memory Consistency.

**答案: A.** A: Sequential Consistency 要求所有程序對單一全域順序達成共識; `P3` 要求 `W(x, 1)` 先於 `W(x, 2)`, `P4` 要求相反順序, 無法構造合法全域序列, 故非法. B: `W(x, 1)` 與 `W(x, 2)` 彼此無因果鏈 (並行寫入), Causal Consistency 允許不同觀察者看到不同順序. C: 兩筆寫入來自不同處理器, PRAM 允許交錯分歧. D: Slow Memory 更寬鬆, 同樣合法.

### Q2 — Cross-model causal chain

Initially `x = 0` and `y = 0`. `P1` executes `W(x, 1)`. `P2` executes `R(x, 1)` then `W(y, 1)`. `P3` executes `R(y, 1)` then `R(x, v)`. Which statement is correct?

- A. Under Sequential Consistency, `v` may legitimately be `0`.
- B. Under Causal Consistency, `v` MUST be `1`, whereas under PRAM Consistency `v` may be `0`.
- C. Under PRAM Consistency, `v` MUST be `1` because `P2` read `x = 1`.
- D. Under Slow Memory Consistency, `v` MUST be `1` because both variables are updated to `1`.

**答案: B.** A: Sequential Consistency 強於 Causal Consistency, 必回傳 `1`. B: 因果鏈 $W(x, 1) \to R(x, 1) \to W(y, 1) \to R(y, 1)$ 迫使 Strict/Sequential/Causal 必回 `1`; PRAM 不維護跨處理器因果鏈, 允許 `P3` 先見到 `P2` 的寫入而回 `0`. C: PRAM 只保證同一處理器的寫入維持發出順序. D: Slow Memory 只保同一處理器對同一位置的寫入順序, 允許回 `0`.

### Q3 — ACID Isolation anomaly

Accounts start with `A = $500` and `B = $200`. Transaction `T1` deducts `$100` from `A` and then adds `$100` to `B`. Concurrently, audit transaction `T2` reads `A = $400` and `B = $200`, reporting a total of `$600` before `T1` finishes crediting `B`. Which ACID property was directly violated?

- A. Atomicity, because the server crashed mid-transaction.
- B. Durability, because the writes were not flushed to disk.
- C. Isolation, because `T2` observed `T1`'s uncommitted intermediate state.
- D. CAP Partition tolerance, because `A` and `B` were on separate networks.

**答案: C.** A: `T1` 並未當機或部分遺棄, 只是尚未完成就被讀到半成品. B: 問題非提交後斷電遺失資料. C: Isolation 的職責正是隱藏未提交中間狀態, 使 `T2` 只看到 `($500, $200)` 或 `($400, $300)` 任一合法快照. D: Partition tolerance 屬 CAP 定理而非 ACID.

### Q4 — Integrating 2PC with OCC

When combining Two-Phase Commit (2PC) with Optimistic Concurrency Control (OCC) across distributed servers, what happens during 2PC Phase 1 (`canCommit?`) and Phase 2 (`doCommit`)?

- A. Phase 1 acquires global exclusive locks before any reads occur; Phase 2 discards the workspace.
- B. Phase 1 executes each participant's OCC Validation Phase against earlier commits before voting `Yes`/`No`; Phase 2 executes the OCC Update Phase to make tentative writes permanent.
- C. Phase 1 commits tentative writes globally immediately; Phase 2 runs OCC Validation afterward.
- D. OCC eliminates the need for 2PC Phase 1 because optimistic transactions never abort.

**答案: B.** A: 預先取鎖是悲觀鎖定 (2PL) 而非 OCC, 且 Phase 2 提交不應丟棄工作區. B: 正確對應講義 P153–P154 的分工: Phase 1 做本地 OCC 驗證決定投票, 全體 `Yes` 才在 Phase 2 執行 Update Phase. C: 未驗證就全域提交會破壞 Isolation 與 Atomicity. D: OCC 遇到讀寫衝突必須中止回滾, 跨節點仍需 2PC 協調全體一致.

### Q5 — 2PC vs Paxos and blocking

Why is standard Two-Phase Commit (2PC) considered a blocking atomic commitment protocol, unlike majority-quorum consensus protocols such as Paxos?

- A. Because 2PC forbids concurrent local reads on any server.
- B. Because 2PC requires unanimous `Yes` from all participants owning distinct data items, and if the coordinator crashes after a participant votes `Yes` in Phase 1, that participant enters an uncertain state and must wait for the coordinator's decision.
- C. Because 2PC only works with Two-Phase Locking and cannot combine with OCC or MVCC.
- D. Because 2PC guarantees AP availability even during arbitrary network partitions.

**答案: B.** A: 本地讀取併發由並行控制決定. B: 投完 `Yes` 進入不確定狀態後, 參與者無法自行判斷另一端是否已提交或中止, 故 Coordinator 故障會造成阻塞. C: 2PC 與並行控制正交, 可搭 2PL/OCC/MVCC. D: Coordinator 失聯即阻塞, 不提供 AP 任意分區下無阻塞提交.

## 9. 來源與投影片對照

| 講義 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P118–P125 | DSM 抽象, 交錯爆炸, Read 錨定與 TOB | $s_1=5, s_2=4$ 共 $126$ 種交錯, 交付順序 vs 抵達時間 |
| P126–P129 | Strict/Linearizability, Sequential Consistency 與 ZooKeeper | 圖 5.1–5.2, 正反例推演, `x=1; flag=true`, Intensive Reads/Writes |
| P130–P134 | Causal, PRAM, Slow Memory 與跨模型綜合題 | `W(x,2)->W(x,7)` 因果鏈, P134 `R(x,?)` 五模型比較 |
| P135–P139 | Synchronization-based, CAP 與 Eventual Consistency | 圖 5.3, `acquire`/`release`, 雙節點分區推演, 衝突偵測 vs 解決 |
| P140–P147 | Replication vs Transaction, ACID 四性質與 Rollback | 圖 5.4, 銀行轉帳 $A=500, B=200$, Isolation 異常與 ACID vs CAP |
| P148–P152 | 並行控制: 2PL 死鎖, OCC 向後驗證與 MVCC | 圖 5.5–5.6, Wait-For Graph, $T_v$ 衝突/通過雙案例, $T_3$ 讀 `Obj V2` |
| P153–P155 | 2PC 與 2PL/OCC/MVCC 正交整合與阻塞分析 | 圖 5.7–5.8, Server X/Y 跨機轉帳與 OCC Phase 1 衝突中止路徑 |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P118–P155. 備註: 抽取 P145 時出現 PDF 裝飾 XObject 缺失警告, 經逐頁渲染核對確認文字與內容完整無缺.
- 經典論文與理論背景: Lamport (1979) 定義 Sequential Consistency; Herlihy & Wing (1990) 形式化 Linearizability; Kung & Robinson (1981) 提出 Optimistic Concurrency Control; Gilbert & Lynch (2002) 形式化 CAP 定理; Gray (1978) 闡述 Two-Phase Commit.

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的交錯組合數, 跨模型合法性, Isolation 轉帳不變量與 OCC 衝突驗證算例.
