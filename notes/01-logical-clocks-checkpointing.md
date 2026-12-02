# Chapter 01 — 邏輯時鐘, 全域狀態與檢查點 (Logical Clocks, Global States, & Checkpointing)

## 1. 轉帳紀錄為什麼會顯示先入帳, 再扣款?

伺服器 A 扣款 50 元後送出轉帳指令, 伺服器 B 收到後才入帳. 如果兩台的時鐘偏差超過訊息在路上的時間, B 的日誌卻可能顯示較早. 光看時間戳會誤判, 但沿著訊息就能確定順序: 扣款後才送出, 收到後才入帳. 這種由本地事件順序與跨機訊息確立的先後, 稱為因果關係 (Causality).

如果快照恰好記在已扣款, 尚未入帳的位置, 就得把 50 元記在兩台之間的通道裡. 這條訊息也會限制故障後的回復選擇. 如果 B 回復到已入帳的版本, A 的版本就必須保留相同轉帳的傳送紀錄.

## 2. 事件模型與 Happens-before

### 2.1 找得到路徑, 才能斷定有因果先後

把扣款, 傳送, 接收與入帳分成四個事件 (Event). A 自己知道扣款早於傳送, B 自己知道接收早於入帳. 把同一則訊息的傳送和接收接起來, 就能一路從 A 的扣款推到 B 的入帳.

**先發生關係 (Happens-before Relationship, 也常寫 Happened-before)** 記作 $a\to b$, 是下列規則形成的最小傳遞關係:

1. 同一程序中, a 在 b 之前執行, 則 $a\to b$.
2. $\mathrm{send}(m)\to\mathrm{recv}(m)$.
3. 若 $a\to b$ 且 $b\to c$, 則 $a\to c$.

若既無 $a\to b$, 也無 $b\to a$, 兩者就是 **並行事件 (Concurrent Events)**, 記作 $a\parallel b$. 它們在這個模型裡沒有因果路徑, 仍可能在不同時間發生, 也可能碰巧改到同一份資料.

例如 P1 編輯文件後傳給 P2, P2 收到後產生摘要, 編輯先於摘要; P3 在未取得文件或相關訊息前獨立修改另一份副本, 則與 P1 的編輯可能並行. 人類透過電話傳遞的資訊若未建模, 也不會出現在本系統的因果圖中.

### 2.2 實體時間還能回答什麼?

**偏序 (Partial Order)** 允許某些事件不可比較; **全序 (Total Order)** 則要求任兩個不同事件均可排序. 為並行事件決定固定先後可便利排程, 但這個額外順序不是新發現的因果關係.

實體時鐘 (Physical Clock) 回答約在何時或經過多久. 跨機比較要有已知同步誤差, 測量逾時則通常用程序可讀取的單調時鐘 (Monotonic Clock). 邏輯時鐘 (Logical Clock) 則依事件推進, 值差 10 沒有秒數的單位.

## 3. Lamport Logical Clock

### 3.1 狀態與更新規則

P2 的本地計數器是 1, 收到 P1 標記為 2 的訊息. 如果直接把本地加 1, 傳送和接收都會標成 2. **蘭伯特邏輯時鐘 (Lamport Logical Clock)** 讓每個程序 $P_i$ 維護初值為 0 的計數器 $L_i$. 接收時先取本地值與訊息值的最大值, 再加 1, 所以 P2 把這次接收記成 3.

```text
local_event at P_i:
    L_i := L_i + 1
    timestamp(event) := L_i

send(m) at P_i:
    L_i := L_i + 1
    attach L_i to m

receive(m, t) at P_i:
    L_i := max(L_i, t) + 1
    timestamp(receive) := L_i
    deliver m to application
```

一次接收只算一個事件, 不能合併後再額外增加兩次. 傳送所夾帶的是傳送事件遞增後的值. 延遲訊息仍可接收: 舊 timestamp 不會使本地計數器倒退.

### 3.2 講義 P24 的完整核算

![Lamport Clock 三程序事件時間軸與訊息時間戳範例](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch01-lamport-example.png)

圖 1.1a - 講義 P24 的 Lamport Clock 時間軸範例. 虛線箭頭標示訊息所夾帶的傳送時間戳 (`2`, `4`, `7`, `9`), 接收端依據 $\max(C_i, C_{\mathrm{msg}}) + 1$ 更新本地計數器 (成大講義 P24).

下表依圖中箭頭重建. P1→P2 傳送值 2, P2→P3 傳送值 4, P3→P1 傳送值 7, P1→P2 傳送值 9. 橫列只展示各程序本地事件順序, 不將不同程序的同欄視為同時.

| 程序 | 由左至右的本地事件與 timestamp |
| --- | --- |
| P1 | local 1 → send 2 → local 3 → recv 8 → send 9 |
| P2 | local 1 → recv 3 → send 4 → local 5 → recv 10 → local 11 |
| P3 | local 1 → recv 5 → local 6 → send 7 |

逐次接收核算:

1. P2 原為 1, 收到 P1 的 2: $\max(1,2)+1=3$.
2. P3 原為 1, 收到 P2 的 4: $\max(1,4)+1=5$.
3. P1 原為 3, 收到 P3 的 7: $\max(3,7)+1=8$.
4. P2 原為 5, 收到 P1 的 9: $\max(5,9)+1=10$.

```mermaid
sequenceDiagram
    participant P1
    participant P2
    participant P3
    Note over P2: 本地值 1
    P1->>P2: 送出值 2
    Note over P2: 收到後為 3
    P2->>P3: 送出值 4
    Note over P3: 本地 1 跳至 5，之後執行本地事件 6
    Note over P1: 已執行本地事件 3
    P3->>P1: 送出值 7
    Note over P1: 收到後為 8
    P1->>P2: 送出值 9
    Note over P2: 本地 5 跳至 10
```

圖 1.1b - P24 的四條訊息時序對照. 箭頭旁是傳送時間戳, 接收欄另算 $\max+1$. 各程序沒有通訊的事件以本地順序為準 (成大講義 P23–P24).

### 3.3 Clock Consistency Condition 與 Strong Consistency 的本質差異

要嚴格評估一套邏輯時鐘究竟能回答哪些因果問題, 講義 P22 定義了兩個強度截然不同的條件 (對應歷史集合 $H$ 到時間域 $T$ 的映射 $C: H \to T$):

> **Clock consistency condition**: For two events $e_i$ and $e_j$, $e_i \to e_j \Rightarrow C(e_i) < C(e_j)$.
>
> **Strong consistency**: When $e_i \to e_j \Leftrightarrow C(e_i) < C(e_j)$, the system of clocks is said to be strongly consistent.

同一程序的事件都遞增, 故保留本地先後; 接收時先取 $\max(C_i, C_{\mathrm{msg}})$ 再加 1, 故接收必嚴格大於傳送. 任一因果路徑都是這兩種邊串接而成, 加上整數 $<$ 具備傳遞性, 因此 Lamport Clock 必然滿足單向的 **時鐘一致性條件 (Clock Consistency Condition)**:

$$
e_i \to e_j \implies C(e_i) < C(e_j)
$$

但 Lamport Clock **不滿足強一致性 (Strong Consistency)**, 因為反方向推論不成立:

> **Limitation**: Provides total ordering with a tie-breaking mechanism $(h, i)$, but lacks strong consistency since $C(e_i) < C(e_j)$ does not imply $e_i \to e_j$.

把這個反例直接放到剛才核算完的 P24 時間軸上就能一目了然:

- **同圖並行反例**: 觀察 P1 的第 3 個事件 (`local 3`, $L=3$) 與 P2 的第 3 個事件 (`send 4`, $L=4$). 兩者的整數時間戳滿足 $3 < 4$, 然而 P1 在送出 `2` 之後沒有任何訊息抵達 P2 的 `send 4` 之前, P2 也沒有訊息抵達 P1 的 `local 3` 之前. 因此兩者實為並行事件 ($e_1^3 \parallel e_2^3$), 證明 $C(e_i) < C(e_j) \not\Rightarrow e_i \to e_j$.
- **逆否命題的唯一保證**: 由 $e_i \to e_j \Rightarrow C(e_i) < C(e_j)$ 取逆否命題, 可得 $C(e_i) \ge C(e_j) \Rightarrow e_i \not\to e_j$. 換言之, 看到 $L(a) = 3 < 4 = L(b)$ 時, 我們 **不能** 斷定 $a$ 導致 $b$, 但 **可以確定** $b$ 絕不可能導致 $a$.
- **獨立程序對照**: 若 P1 與 P2 從未聯絡, 各自獨立執行本地事件, P1 的第 2 個事件與 P2 的第 3 個事件同樣滿足 $2 < 3$, 依然互為並行.

為了替所有事件建立全域全序, Lamport Clock 可將事件標為二元組 $(h, i) = (L_i, \mathrm{process\_id})$ 並採字典序打破平手: 先比較計數器 $h$, 若相等再比較唯一的程序編號 $i$. 必須特別留意, 這個 tie-breaking 機制只會替原本無關的並行事件補上一個大家一致的固定排序 (例如排程或決定資源鎖優先權), 並不會憑空創造新的因果關係, 也無法分辨兩個事件究竟是 "真的有因果" 還是 "只是被字典序排在前面".

### 3.4 故障與實作邊界

- 訊息重送會產生額外接收事件, 時鐘規則本身不去重. 應用若不可重複執行, 仍需 request ID.
- 程序重啟若重用 ID 且計數器歸零, 事件標記可能重複. 需要持久化計數器, incarnation/epoch, 或重新分配身份. 單純加一無法處理身份重用.
- 對所有 timestamp 排序不等於所有節點已知道完整事件集合. 即使本地已收到事件 20, 仍可能有事件 10 延遲中. 可安全交付的全序廣播還需要訊息協定.

## 4. Vector Clock: 用向量保存因果歷史

### 4.1 為何是一個向量?

接到訊息時, 若把寄件者曾經看過的事件 ID 全部收下來, 就能記錄因果歷史, 但清單會一直長大. 同一程序的歷史是連續前綴: 知道 P1 的第 5 個事件, 就一併知道它的前 4 個事件. 因此每台只要為每個來源記一個目前知道的最大序號.

**向量時鐘 (Vector Clock)** $V_i[1\ldots N]$ 為 $N$ 個程序各留一格. $V_i[i]$ 是 $P_i$ 自己已執行的事件數. $V_i[j]$ 是截至目前, $P_i$ 經由訊息知道的 $P_j$ 最大事件序號. 例如 $[3,0,0]$ 的第一格為 3, 其餘為零, 只表示目前知道 P1 的前三個事件.

假設程序集合固定, 身份唯一, 每一相關事件均計數, 所有因果訊息攜帶 timestamp, 且沒有未建模的共享通道. 初始皆為零向量.

```text
local/send event at P_i:
    V_i[i] := V_i[i] + 1
    if sending: attach a COPY of V_i

receive(message_vector W) at P_i:
    for k = 1..N:
        V_i[k] := max(V_i[k], W[k])
    V_i[i] := V_i[i] + 1
```

傳送時要附上值的副本, 不能讓後續本地修改改變已送訊息的 timestamp.

### 4.2 講義 P26 的向量時間軸

![Vector Clock 三程序事件向量時間軸範例](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch01-vector-clock-example.png)

圖 1.2a - 講義 P26 的 Vector Clock 時間軸範例. 沿用 P24 相同的四條訊息箭頭, 每個事件改以三維向量 $[v_1, v_2, v_3]$ 記錄該程序已知的各節點最新邏輯進度 (成大講義 P26).

沿用 P24 的四條訊息箭頭, 這次維度固定為 $[P_1,P_2,P_3]$:

| 程序 | 由左至右的事件向量 |
| --- | --- |
| P1 | $[1,0,0]$ → send $[2,0,0]$ → $[3,0,0]$ → recv $[4,3,4]$ → send $[5,3,4]$ |
| P2 | $[0,1,0]$ → recv $[2,2,0]$ → send $[2,3,0]$ → $[2,4,0]$ → recv $[5,5,4]$ → $[5,6,4]$ |
| P3 | $[0,0,1]$ → recv $[2,3,2]$ → $[2,3,3]$ → send $[2,3,4]$ |

例如 P1 收到 $[2,3,4]$ 時, 本地為 $[3,0,0]$. 逐分量最大為 $[3,3,4]$, 再將第一分量加一, 得到 $[4,3,4]$. P2 最後接收前為 $[2,4,0]$, 與 $[5,3,4]$ 合併成 $[5,4,4]$, 第二分量增加後為 $[5,5,4]$.

```mermaid
sequenceDiagram
    participant P1
    participant P2
    participant P3
    Note over P1: local [1,0,0]
    Note over P2: local [0,1,0]
    Note over P3: local [0,0,1]
    P1->>P2: send [2,0,0]
    Note over P2: receive [2,2,0]
    P2->>P3: send [2,3,0]
    Note over P3: receive [2,3,2]
    Note over P1: local [3,0,0]
    Note over P2: local [2,4,0]
    Note over P3: local [2,3,3]
    P3->>P1: send [2,3,4]
    Note over P1: receive [4,3,4]
    P1->>P2: send [5,3,4]
    Note over P2: receive [5,5,4]
```

圖 1.2b - 把圖 1.1b 的同四條訊息換成向量, P3 的狀態現在可沿訊息抵達 P1. 圖省略 P2 最後的 local $[5,6,4]$, 跨欄的垂直位置只是一個可行交錯 (成大講義 P25–P26).

### 4.3 比較規則與可核算例子

對同維度向量 $X, Y$:

- $X\le Y$: 每個分量都滿足 $X[k]\le Y[k]$.
- $X<Y$: $X\le Y$ 且 $X\ne Y$. 不要求每個分量都嚴格小於.
- $X\parallel Y$: 既非 $X\le Y$, 也非 $Y\le X$.

講義 P27: $[2,1,0]<[2,2,0]$, 因為所有分量不大於, 第二分量嚴格較小; $[2,1,0]\parallel[1,2,0]$, 因為第一分量前者大, 第二分量後者大.

回到 P26 的完整時間軸, 直接與 P24 的 Lamport 反例對照: P1 的 local $[3,0,0]$ (Lamport 值 3) 與 P2 的 send $[2,3,0]$ (Lamport 值 4) 在向量比較下第一分量 $3 > 2$ 但第二分量 $0 < 3$, 彼此不可比較, 立刻精準辨識為並行 ($[3,0,0] \parallel [2,3,0]$). 相對地, P2 的 send $[2,3,0]$ 與 P1 的 recv $[4,3,4]$ 滿足 $[2,3,0] < [4,3,4]$, 精準對應 P2→P3→P1 的因果路徑.

在這個模型中, $a\to b$ 當且僅當 $V(a)<V(b)$ (**Strong Consistency**). 若 $a$ 是 $P_i$ 的第 $k$ 個事件, 任何知道 $a$ 的後續事件, 向量第 $i$ 格至少是 $k$. 這一格只會經由本地事件或訊息傳遞變大, 因此從其他程序看到第 $i$ 格已達 $k$, 也能反推出該事件的因果歷史已包含 $a$.

| 比較面向 | Lamport Clock | Vector Clock |
| --- | --- | --- |
| 表示 | 一個非負整數 | N 個計數器 |
| 因果推論 | $a\to b$ 可推出數字遞增; 反向不成立 (僅 Clock Consistency) | 在完整事件模型下, 向量嚴格偏序與因果等價 (Strong Consistency) |
| 並行辨識 | 不同數值也可能並行, 無法僅靠兩個時間戳判定 | 分量不可比較即並行 |
| 全序 | 可用程序 ID 打破平手 | 自然保留偏序; 要全序仍需額外規則 |
| 網路與 CPU 成本 | 每訊息 $O(1)$, 更新 $O(1)$ | 每訊息 $O(N)$, 合併 $O(N)$ |
| 成員變動 | ID/重啟編號仍需管理 | 維度, 退休 ID, 歷史壓縮均需額外協定 |

### 4.4 真實用途與限制

Amazon Dynamo 在 2007 年論文的設計中, 用向量時鐘追蹤物件版本. 若共同版本 $[1,0]$ 之後分別更新為 $[2,0]$ 和 $[1,1]$, 查詢可能拿到兩個並行版本. 向量能辨認哪份版本已涵蓋舊資料, 也能指出哪兩份需要保留. 例如購物車可交由應用合併兩側的商品異動. 合併規則要看資料的意義, 單看哪一格的數字最大會遺失其中一次更新. [Dynamo 論文 §4.4](https://cdn.amazon.science/ac/1d/eb50c4064c538c8ac440ce6a1d91/dynamo-amazons-highly-available-key-value-store.pdf)

## 5. Global State 與 Consistent Cut

### 5.1 Local State 加上 Channel State

回到轉帳例子. 若 A 已扣款, B 還沒入帳, 兩個餘額加起來少 50 元. 要解釋這份觀測, 得把 50 元記在 A→B 的通道. 全域狀態 (Global State) 因此包含各程序的本地狀態 $LS_i$ 和各有向通道的狀態 $SC_{ij}$, 合寫為 $GS=(\{LS_i\},\{SC_{ij}\})$. 傳送已納入, 接收尚未納入的轉帳指令, 是在途訊息 (In-transit Message).

**截面 (Cut)** 在每個程序選擇一個本地事件前綴. 截面內是 PAST, 之後是 FUTURE. **一致截面 (Consistent Cut)** 必須對因果前驅封閉: 若 `b` 在 Cut 內且 $a\to b$, 則 `a` 也必須在內. 講義 P29 以互斥或 $\oplus$ 給出兩個一致性條件與直覺定義:

> **Intuition**: A consistent cut ensures that if a message is received in the past, its corresponding send event must also be in the past (it cannot be received from the future).

$$
\begin{aligned}
C1 &: \mathrm{send}(m_{ij}) \in LS_i \implies m_{ij} \in SC_{ij} \oplus \mathrm{rec}(m_{ij}) \in LS_j \\
C2 &: \mathrm{send}(m_{ij}) \notin LS_i \implies m_{ij} \notin SC_{ij} \land \mathrm{rec}(m_{ij}) \notin LS_j
\end{aligned}
$$

對一次可靠, 非重複訊息傳遞, P29 的 $C1$ / $C2$ 可改寫為下表:

| send 在 Cut 內? | receive 在 Cut 內? | Channel State | 判定 |
| --- | --- | --- | --- |
| 是 | 是 | 不再包含該訊息 | 已納入接收事件 |
| 是 | 否 | 必須包含該訊息 | 合法在途 |
| 否 | 否 | 不包含該訊息 | 尚未傳送 |
| 否 | 是 | 無法補救 | 不一致: 收到來自 FUTURE 的訊息 |

判斷截面時, 先畫出發送與接收的箭頭. 只要截面收進接收端, 也得收進傳送端. 若只收進傳送端, 就把該訊息留在通道狀態. 表中假設訊息可靠送達且不重複.

### 5.2 一致與不一致的具體截面

![一致截面 C2 與不一致截面 C1 比較示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch01-cuts-example.png)

圖 1.3a - 講義 P30 的截面範例. 紅色截面 $C_1$ 切在 $e_1^2$ 之前卻包含 $e_2^2$, 使 $m_1$ 從 FUTURE 流入 PAST (違反 $C2$); 藍色截面 $C_2$ 包含 $e_1^3$ 而排除 $e_2^3$, 屬於一致截面, 但 $m_4$ 必須收錄在通道狀態中以滿足 $C1$ (成大講義 P30).

再用一個精簡的雙程序模型對照三種可能位置: P1 的事件依序為 `a=send(m)`, `b=local`; P2 依序為 `c=local`, `d=recv(m)`.

```text
P1: ---- a:send(m) -------- b:local -------->

              \ m
P2: ---- c:local --------- d:recv(m) ------->

Cut X = (P1 到 a，P2 到 c)：m 在途，合法。
Cut Y = (P1 到 a 之前，P2 到 d)：有 recv 無 send，不合法。
Cut Z = (P1 到 b，P2 到 d)：send、recv 都已包含，合法。
```

講義 P30 的 $C_1$ 屬 Cut Y, $m_1$ 從 FUTURE 進入 PAST; $C_2$ 為一致截面 (屬 Cut X), $m_4$ 的 send ($e_1^3$) 已包含, receive ($e_2^3$) 尚未包含, 故 channel state 必須記錄 $m_4$.

圖 1.3b - 同一則 `m` 在三種截面的位置. X 保留傳送但尚未接收, Y 讓接收失去來源, Z 保留兩者 (成大講義 P29–P30).

### 5.3 為何不能只同時向所有節點詢問?

不同節點收到詢問的時間不同. 若接收端在入帳後回覆, 送出端卻回報扣款前的狀態, 兩份結果可能雙算金額. 實體時間約略接近也不能消除此交錯. 需要建立相互一致的邏輯邊界與 channel state.

## 6. Chandy–Lamport Distributed Snapshot

### 6.1 Marker 的時間邊界直覺與典型前提

**分散式快照 (Distributed Snapshot)** 要在正常運算繼續時, 取得一個邏輯一致的全域狀態. 講義 P31 用三個面向總結 **邊界標記 (Marker)** 在每一條有向通道上的核心角色:

> **Time boundary**: A marker acts as a boundary separating the past from the future for a specific channel.
>
> **Domino effect**: Upon receiving a marker for the first time, a process must immediately freeze its past, record its local state, and broadcast markers to its neighbors.
>
> **Capturing transit messages**: Any standard message received after recording the local state but before receiving the marker on that specific channel is precisely the data in transit.

要讓 Marker 精準切出每條通道的 PAST / FUTURE 邊界, 演算法仰賴三個前提:

- 有向 channel 可靠, **先進先出 (First-In, First-Out, FIFO)**, 傳送的訊息最終到達.
- 參與節點在此次 Snapshot 期間不故障. 每個需要參與的程序均可由啟動者沿 channel 到達.
- 本地記錄與 Marker 傳送能遵守 §6.3 的順序, 且 Marker 和一般訊息使用同一 FIFO 順序. 控制訊息不能任意超車.

Snapshot 不要求全域暫停. 只有本地記錄與發 Marker 的必要順序需要原子性或適當同步. 不是把所有業務一直凍結到快照完成.

### 6.2 講義 P33: 轉帳 50 元的完整推演

![Chandy-Lamport 演算法 50 元轉帳快照推演圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch01-chandy-lamport-example.png)

圖 1.4a - 講義 P33 的 Chandy-Lamport 轉帳範例. B 啟動快照凍結 $LS_B = 200$ 並送出 Marker; 在該 Marker 抵達 A 前 A 已送出 50 元, 導致該筆轉帳在 B 凍結本地狀態之後, 收到 A 回傳 Marker 之前抵達 B, 因而被完整記錄進 $SC_{A\to B} = \{50\}$ (成大講義 P33).

初始 A 有 500 元, B 有 200 元. 一次傳送代表 A 扣款 50. 一次接收代表 B 入帳 50. 假設 A→B, B→A 各為 FIFO channel, 本例無其他轉帳.

B 啟動快照時, 先把自己的餘額記下 ($LS_B = 200$), 再送出 Marker 給 A. 從這一刻起, B 開始將 A→B 通道上新收到的轉帳抄錄進通道狀態 $SC_{A\to B}$. 由於 A 在收到 B 的 Marker 之前就已扣款 50 並送出, 等 A 收到 Marker 時本地餘額已變為 $LS_A = 450$, 隨後 A 沿 A→B 送出 Marker. 因為 A→B 滿足 FIFO, 該筆 50 元轉帳必定早於 A 的 Marker 抵達 B, 因此 B 在關閉錄製前精準捕獲這筆在途金額.

```mermaid
sequenceDiagram
    participant A as A 初始 500
    participant B as B 初始 200
    Note over B: 啟動 Snapshot，記錄 LS_B=200
    Note over B: 送出 B→A Marker，暫未到達 A
    Note over A: 扣款 50，目前餘額 450
    A->>B: Transfer 50
    Note over B: 入帳後實際為 250，SC_AB 記錄 Transfer 50
    B-->>A: 先前送出的 Marker 現在到達
    Note over A: 記錄 LS_A=450
    A->>B: Marker
    Note over B: 關閉 SC_AB，內容為 Transfer 50
```

圖 1.4b - B 先記餘額並送出標記, 轉帳在反方向先到 B, B 因此把 50 元記入通道. 圖的 B→A 箭頭標示標記抵達時點 (成大講義 P33).

| 步驟 | 事件 | 實際餘額 A/B | 快照錄製結果 |
| --- | --- | --- | --- |
| 0 | 尚未啟動 | 500/200 | 無 |
| 1 | B 記錄並送 Marker | 500/200 | $LS_B=200$; 開始錄 A→B |
| 2 | A 尚未收到 Marker, 扣款並送 50 | 450/200 | 快照 A 尚未記錄 |
| 3 | B 收到 50 | 450/250 | $SC_{AB}=\{50\}$; $LS_B$ 仍為 200 |
| 4 | A 收到 B 的 Marker | 450/250 | $LS_A=450$; $SC_{BA}=\varnothing$; 送 Marker |
| 5 | B 收到 A 的 Marker | 450/250 | $SC_{AB}$ 關閉 |

A 的快照餘額為 450 元, B 的為 200 元, 通道另有 50 元, 合計 $450+200+50=700$, 系統總財富守恆. 若把 B 的快照餘額換成入帳後的 250 元, 同一筆 50 元就會在餘額與通道各算一次; 反之若漏掉通道紀錄, 50 元就會憑空蒸發.

### 6.3 角色, 狀態與完整規則

講義 P32 給出 Chandy-Lamport 演算法的兩條標準規則:

> **Marker sending rule** ($P_i$): $P_i$ records its state and for each outgoing channel $C$ on which a marker has not been sent, $P_i$ sends a marker along $C$ before it sends further messages along $C$.
>
> **Marker receiving rule** ($P_j$ on receiving marker along $C$):
> - If $P_j$ has not recorded its state: record the state of $C$ as empty, then follow the Marker Sending Rule.
> - Else: record the state of $C$ as the set of messages received along $C$ after $P_j$'s state was recorded and before $P_j$ received the marker along $C$.

實作時每個程序要記下本地狀態 ($LS$), 各輸入通道是否正在記錄, 以及各通道已抄下的訊息 ($SC$). 收到 Marker 時, 程式用 `recorded` 判斷是否已記過本地狀態. 若允許多個快照同時執行, 每個 Marker 和紀錄都要帶同一份快照的 ID.

1. **啟動者** 先記錄自己的 LS, 對所有 incoming channel 開始錄製一般訊息, 再在所有 outgoing channel 發 Marker.
2. **首次收到 Marker 的程序** 先記錄 LS, 將該 Marker 進入的 channel 記為空且已關閉. 對其他 incoming channel 開始錄製, 再對所有 outgoing channel 發 Marker.
3. **已記錄 LS 的程序再收到 Marker**: 關閉該 incoming channel. 其 SC 為本地記錄後, 該 Marker 到達前收到的一般訊息.
4. 一般訊息照常交給應用. 若相應 channel 正錄製, 再把訊息副本加入該 SC.
5. 當本地 LS 已記錄且所有 incoming channel 均關閉, 本地部分完成. 全域完成還需要收集所有參與者的結果. 收集者與完成通知不是 Marker 核心規則自動提供的服務.

```mermaid
flowchart TD
    M[收到此次 Snapshot 的 Marker] --> Q{本地狀態已記錄？}
    Q -->|否| L[記錄 LS]
    L --> E[此 incoming channel 設為空並關閉]
    E --> O[其他 incoming channels 開始錄製]
    O --> B[所有 outgoing channels 先送 Marker]
    Q -->|是| C[關閉該 channel 的錄製]
    B --> F{所有 incoming channels 已關閉？}
    C --> F
    F -->|是| D[本地 Snapshot 完成]
    F -->|否| W[繼續處理並錄製一般訊息]
```

圖 1.5 - 收到 Marker 後的兩種分支. 首次 Marker 所在通道記為空, 因為在這個 Marker 前送出的訊息已先收到, 接收事件都在本地截面內. 啟動者的動作見同節第 1 步 (成大講義 P31–P32).

### 6.4 正確性的核心理由

對任一 channel $P_i \to P_j$, 考慮訊息 m:

- 若 send(m) 在 $P_i$ 記錄前, Marker 排在 m 後. 若 $P_j$ 在記錄前收到 m, 接收事件已納入本地截面. 若在記錄後收到, 則因 FIFO 必先於 Marker 到達, 會進入 $SC_{ij}$.
- 若 send(m) 在 $P_i$ 記錄後, Marker 必先於 m 送出, 故 $P_j$ 不會把 m 當成記錄前的訊息: 首次 Marker 會先使它記錄 LS, 或既有錄製已被該 Marker 關閉.

所以每筆記錄前的傳送, 要麼已在接收端處理, 要麼仍記在通道內. 記錄後的傳送不會倒流到快照過去. 這是 FIFO 與 Marker-before-data 順序共同造成的結果.

### 6.5 非 FIFO, 延遲與故障反例

**非 FIFO 反例**: A 先送 m, 再記錄狀態並送 Marker. 若 Marker 超車先到 B, B 首次記錄時將 A→B 記為空. 稍後 m 才到, 已不會錄到 SC. A 的快照包含傳送, B 的快照未包含接收, channel 也沒有 m, 資料遺失. 不能只把 Marker 放到另一個更快的控制連線就宣稱適用.

另一個反例是 A 記錄後先送 Marker 再送 m, 但 m 超車; B 可能先接收 m 再記錄, 形成記錄後傳送卻進入記錄前接收的不一致.

訊息延遲只會延長典型演算法完成時間. 若 Marker 永不到達, 節點 crash 或拓樸不涵蓋全部參與者, 就可能永遠無法完成. timeout 能標示快照未完成, 不能把尚未關閉的 channel 擅自視為空. 故障期間要取得 Snapshot, 需另設重試, 成員管理與可恢復狀態協定.

### 6.6 快照不一定在某個實體瞬間出現過

各程序在不同時間記錄狀態, 原始執行中未必有某一瞬間剛好長成那份快照 (Non-physical occurrence). 然而講義 P34 指出 **置換性質 (Permutation Property)**: 若快照啟動時系統處於初始全域狀態 $S_i$, 快照終止時處於狀態 $S_t$, 則只要在保留因果順序的前提下將從 $S_i$ 到 $S_t$ 的並行事件重排為兩段合法序列 $\mathrm{seq}_1$ 與 $\mathrm{seq}_2$, 所記錄的快照狀態 $S^{\ast}$ 必然滿足可達性:

$$
S_i \xrightarrow{\mathrm{seq}_1} S^{\ast} \xrightarrow{\mathrm{seq}_2} S_t
$$

也就是說, $S^{\ast}$ 代表系統執行歷史中一條完全合法的平行時間線狀態. **穩定性質 (Stable Property)** 一旦為真就不再變假, 例如在適當封閉模型內的死結 (Deadlock) 或全域終止. 若它在 $S_i$ 開始前已成立, 沿可達路徑在 $S^{\ast}$ 中必然成立; 若快照判定 $S^{\ast}$ 成立, 依可達性亦可推出終止狀態 $S_t$ 時仍然成立. 普通餘額條件可能先真後假, 不能套用同一結論. 偵測 "目前沒人在運算" 也不夠: 若尚有在途工作訊息, 系統未必終止.

## 7. Checkpoint, Rollback 與 Z-Cycle

### 7.1 快照與檢查點的差別

**檢查點 (Checkpoint)** 是保存的程序中間狀態, 供故障後重啟; $C_{i,k}$ 表示 $P_i$ 的第 k 個 checkpoint, k 只在該程序內排序. $C_{i,0}$ 為初始 checkpoint.

**回滾回復 (Rollback Recovery)** 先把程序還原到存檔, 再繼續或重播. 各程序各選一份檢查點時, 若收件端保留一筆接收, 送件端卻回到傳送以前, 那筆接收就成了 **孤兒訊息 (Orphan Message)**. 即使內部狀態成功回復, 已送到外部的付款或通知仍在, 重播時要另外處理其副作用.

| 面向 | Distributed Snapshot | Local Checkpoint | Consistent Global Checkpoint |
| --- | --- | --- | --- |
| 核心目標 | 取得可分析的全域狀態 | 保存單一程序重啟點 | 多程序可一起回復 |
| 一致性 | 必須包含 channel 與因果邊界 | 單獨存在不保證跨程序一致 | 每程序一份且無 orphan |
| 持久性 | 演算法本身不要求一定寫入可靠磁碟 | 回復用狀態需可靠保存 | 還需 channel/訊息回復方案 |
| 用途 | 除錯, 終止/死結偵測, 回復基礎 | 程序復原 | 分散式故障復原 |

### 7.2 講義 P36–P39: 逐步重建依賴

![三程序獨立檢查點時間軸與跨邊界訊息範例](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch01-checkpoint-timeline.png)

圖 1.6a - 講義 P36 的三程序獨立檢查點範例. 訊息 $m_1$ 與 $m_2$ 跨越了檢查點邊界, 構成嚴格的組合限制 (成大講義 P36).

P36–P39 的例子有三個程序. 令 $C_{i,0}$ 為各程序的初始檢查點, 並沿發送和接收的位置找出哪些檢查點不能配在一起.

```text
P1: C1,0 -- recv(m2) -- C1,1 -- send(m1) ----------- C1,2
P2: C2,0 -- C2,1 -- send(m2) -- recv(m1) -- recv(m3) -- C2,2
P3: C3,0 -------------------- C3,1 -- send(m3) ----- C3,2
```

每一列只表示該程序的本地順序. 例如 m3 由 P3 寄給 P2, 傳送早於對應接收, 即使兩列的字元沒有對齊.

| 訊息 | 傳送相對 checkpoint | 接收相對 checkpoint | 不能同選的組合 |
| --- | --- | --- | --- |
| m2 | P2 的 C2,1 之後 | P1 的 C1,1 之前 | C2,1 與 C1,1 |
| m1 | P1 的 C1,1 之後 | P2 的 C2,2 之前 | C1,1 與 C2,2 |
| m3 | P3 的 C3,1 之後 | P2 的 C2,2 之前 | C3,1 與 C2,2 |

先從初始集合 $\{C_{1,0},C_{2,0},C_{3,0}\}$ 出發, 沒有訊息已接收, 因而合法. 若嘗試固定 C1,1:

1. 選 C2,1 或更早, P1 已有 recv(m2), P2 卻尚未有 send(m2), 不合法.
2. 選 C2,2, P2 已有 recv(m1), P1 卻尚未有 send(m1), 也不合法.
3. P2 在 send(m2) 與 recv(m1) 之間沒有 checkpoint, 故已保存候選中沒有可搭配 C1,1 的版本. P3 如何選都不能修補這個矛盾.

C1,1 因而是此次已保存歷史中的無用 checkpoint. 未來若只新增更晚的 P2 checkpoint, 也不能移除其已包含的 recv(m1).

### 7.3 Z-Path 的精確條件

![Z-Cycle 陷阱示意圖顯示 C1,1 為何永遠無法納入一致快照](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch01-z-cycle-trap.png)

圖 1.6b - 講義 P37 的 Z-Cycle 陷阱圖解. $C_{1,1}$ 夾在 $\mathrm{recv}(m_2)$ 與 $\mathrm{send}(m_1)$ 之間, 而 P2 在 $\mathrm{send}(m_2)$ 與 $\mathrm{recv}(m_1)$ 之間沒有任何檢查點, 使 $C_{1,1}$ 無論配對 $C_{2,1}$ 或 $C_{2,2}$ 都會製造孤兒訊息 (成大講義 P37).

> Because there is no checkpoint on $P_2$ between $\mathrm{send}(m_2)$ and $\mathrm{recv}(m_1)$, $C_{1,1}$ is trapped in a Zigzag Cycle. It can NEVER be part of a valid snapshot.

**之字路徑 (Zigzag Path, Z-Path)** 把多筆訊息接成一條檢查點依賴. 第一筆要在起點檢查點之後送出, 最後一筆要在終點檢查點之前收到. 每一站先看前一筆訊息落在哪個檢查點區間, 再看下一筆從哪個區間送出. 送出可以在同一區間或更晚的區間. 在同一區間內, 即使下一筆較早送出, 兩筆仍可接起來, 因為存檔無法把同一區間的事件分開回復.

因此 Z-Path 不一定是 Happens-before 路徑. **之字循環 (Zigzag Cycle, Z-Cycle)** 從一個 checkpoint 出發又回到自己, 表示它無法延伸為一組一致的全域 checkpoint.

P37 中, 自 C1,1 後送出的 m1 到達 P2; P2 在同一 checkpoint interval 已先送出 m2, 而 m2 在 C1,1 前到達 P1. 沿 m1, m2 形成回到 C1,1 的 Z-Cycle. 這不是訊息穿越時間, 也不是因果圖中有循環. 允許同 interval 內反向銜接才是差別.

### 7.4 課程 R-Graph 與一致集合的選擇

**回滾依賴圖 (Rollback-Dependency Graph, R-Graph)** 在 P38 以 checkpoint 作頂點. 邊 $A\to B$ 表示選 B 時不能同選 A, 必須在 A 所屬程序選更晚 checkpoint. 它不是 "A 故障就把 B 還原到 A" 的指令.

> **Rule**: A valid snapshot consists of checkpoints that have NO paths between them in this graph.

![Rollback-Dependency Graph R-Graph 講義範例圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch01-r-graph.png)

圖 1.6c - 講義 P38 的 R-Graph. 實線代表同一程序的順序推進 (如 $C_{1,1} \to C_{1,2}$), 虛線代表跨程序的孤兒訊息限制 ($m_1, m_2, m_3$); 標紅的 $C_{1,1}$ 同時與 $C_{2,1}$ 和 $C_{2,2}$ 存在方向路徑, 無法與 P2 任何存檔相容 (成大講義 P38).

```mermaid
flowchart LR
    C11[C1,1] --> C12[C1,2]
    C21[C2,1] --> C22[C2,2]
    C31[C3,1] --> C32[C3,2]
    C21 -->|m2| C11
    C11 -->|m1| C22
    C31 -->|m3| C22
```

圖 1.6d - 本地順序與三條跨程序依賴對照. 沿箭頭可檢查這組候選的直接與傳遞衝突. 一般判定仍須核對可用候選與 Z-Path (成大講義 P38–P39).

固定 $S=\{C_{1,2}\}$, 依 P39:

1. C2,1 有 $C_{2,1}\to C_{1,1}\to C_{1,2}$ 路徑, 排除. 選 C2,2.
2. C3,1 有通往 C2,2 的 m3 邊, 排除. 選 C3,2.
3. 得到 $\{C_{1,2},C_{2,2},C_{3,2}\}$. 逐訊息核對 m1, m2, m3 的 send 與 recv 均已包含, 沒有 orphan.

這是該例的成功選擇, 不代表任意圖都能用一次不回頭的 greedy selection 找到所需集合.

### 7.5 Recovery Line 與 Domino Effect

**回復線 (Recovery Line)** 是故障條件下可恢復的一組最近一致 checkpoints. 比較 "最近" 須依各程序的本地順序及可用存檔, 不把所有 $k$ 相加就當成真實時間.

> **Failure recovery**: We don't just want any snapshot. To minimize lost work, we seek the latest valid consistent global snapshot, known as the Recovery Line.

![P1 故障後觸發級聯回滾與 Recovery Line 示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch01-recovery-line.png)

圖 1.7 - 講義 P40 的級聯回滾與回復線範例. P1 故障後退回 $C_{1,2}$, 使 $m_x$ 成為 P2 在 $C_{2,2}$ 上的孤兒訊息, 迫使 P2 回滾至 $C_{2,1}$, 最終藍色虛線通過 $\{C_{1,2}, C_{2,1}, C_{3,2}\}$ 形成最新合法 Recovery Line (成大講義 P40).

P40 是另一個時間軸: P1 在 C1,2 之後送出 mx, P2 在 C2,2 之前收到; P1 crash 後只能還原到 C1,2, send(mx) 遺失. P2 若保留 C2,2 就成為 orphan, 因此回到 C2,1. 圖中 P3 選 C3,2. 沒有畫出其他訊息依賴, 不能憑空要求 P3 也回到 C3,1.

以下補一個會一路回到初始狀態的 **骨牌效應 (Domino Effect)** 完整例子:

```text
P: C_P,0 -- send(a) -- recv(b) -- C_P,1 -- send(c) -- CRASH
Q: C_Q,0 -- recv(a) -- send(b) -- recv(c) -- C_Q,1
```

1. 故障後初選 $\{C_{P,1},C_{Q,1}\}$. Q 的 recv(c) 尚在, P 的 send(c) 已遺失.
2. Q 只有 C_Q,0 能回到 recv(c) 之前, 故改成 $\{C_{P,1},C_{Q,0}\}$.
3. 現在 P 的 recv(b) 還在, Q 的 send(b) 已遺失, 故 P 也必須回到 C_P,0.
4. $\{C_{P,0},C_{Q,0}\}$ 沒有接收事件, 是合法 Recovery Line. 此前所有運算都要重做.

不是每次回滾都會 Domino. 關鍵在互相依賴與可用 checkpoint 的位置. 若 Q 在 recv(a) 後, send(b) 後且 recv(c) 前另有 checkpoint, 可能保留更多工作.

### 7.6 回復選擇的通用檢查方法

在只有回滾, 保存有限 checkpoints, 未使用 Message Logging 的簡化模型中:

```text
S := 每個程序目前允許選擇的最新可用 checkpoint
repeat:
    找到一個訊息 m：recv(m) 被 S 包含，但 send(m) 未被 S 包含
    若不存在，停止
    將接收者改選為 recv(m) 之前最新可用 checkpoint
    若無此 checkpoint，無法在此候選集合中恢復
```

每次至少讓一個程序嚴格回到更早 checkpoint, 候選有限, 故會停止或回報缺少候選. 終止後只證明沒有 orphan. 還需把"send 已有, recv 未有"的訊息從可靠儲存恢復或重播. 若 channel 狀態完全遺失, 單純通過 orphan 檢查不代表可啟動正確系統.

從各程序最新可用的存檔開始. 一旦傳送端的存檔缺某次傳送, 它回到更早的位置也補不回來. 所有仍可行的組合都得把接收端移到該次接收之前. 每一輪只排除確定不可行的存檔, 所以在候選固定且只允許回滾時, 能保留每個程序共同可達的最晚進度.

P40 的 checkpoint 垃圾回收說法也要加條件: 只有確認保留的全域 Recovery Line, 必要訊息/日誌與故障涵蓋範圍都足夠, 才可刪除更舊狀態. 不能只選到一份 local checkpoint 就刪掉別台可能需要的歷史.

## 8. Checkpoint 技術的取捨與真實系統設計

剛才 P, Q 各自選時間存檔, 正常執行時少了協調訊息, 故障後卻得追蹤依賴並多次回滾. 這是非協調式檢查點 (Uncoordinated Checkpointing). 若回復時間更重要, 可以改用協調式檢查點 (Coordinated Checkpointing), 執行期間先取得可共同回復的邊界. 這會增加控制訊息或等待, 還得處理協調者故障和未完成批次.

通訊誘發式檢查點 (Communication-Induced Checkpointing) 讓各程序保有自行存檔的彈性, 也在訊息夾帶依賴資訊, 遇到協定指定的情況才強制存檔. 這能依採用的規則避免無用檢查點或 Z-Cycle, 代價是不能完全自行控制何時落盤.

另一條路是訊息記錄 (Message Logging). 只要把足以重現執行的資訊可靠保留, 故障後就能從較舊的檢查點重播, 避免全部重做. 它把成本從恢復時的重算移到平時保存訊息與事件資訊, 有些方案還須在正常路徑同步寫日誌.

Message Logging 不只是把訊息 payload 寫檔. 若程序會讀取隨機數, 系統時間或競爭式執行緒結果, 還要記錄會改變重播的非決定事件, 或限制應用為可重播模型. 少取 checkpoint 可以減少大型狀態落盤, 但增加訊息日誌與回復設計成本.

實際設計可問三個可檢查問題: checkpoint 是否已可靠完成? 回復所需的 channel/log 是否仍存在? 重播的外部副作用能否去重? 這些問題比"有備份所以容錯"更接近可實作的保證.

### 8.1 實際系統: Flink 的 Barrier 與重播

Flink 把一致快照用在串流資料. 資料來源將檢查點屏障 (Checkpoint Barrier) 插入串流, 處理節點用它劃出要保存的狀態邊界. 有多條輸入時, 對齊檢查點 (Aligned Checkpoint) 會等各輸入的屏障到齊. 若遇到背壓, 未對齊檢查點 (Unaligned Checkpoint) 可把在途資料一併保存, 減少等候. 取回狀態後, 還要讓來源從相應位置重播. [Apache Flink 2.1 Stateful Stream Processing](https://nightlies.apache.org/flink/flink-docs-release-2.1/docs/concepts/stateful-stream-processing/)

例如快照記下已處理到 offset 100, 累計金額 500 元, 故障前實際跑到 105. 回復時先載入 500 元, 再從 101 重播. 若直接從 106 開始, 就會漏掉 101–105 的累計效果. 若那些事件先前已寫到外部, 輸出端須用交易或冪等機制避免重播造成重複寫入.

## 9. 從重建歷史到決定命令順序

時鐘, 快照與檢查點都從已發生的事件推理. 如果兩台伺服器同時收到只能成功一筆的提款, 還需要先決定哪筆執行. [Chapter 02](02-fault-tolerance-paxos-raft.md) 會把這個決定寫成副本共同維護的日誌. 日後要將已執行的日誌壓成快照時, 也得一併保存最後套用的位置.

## 10. 英文選擇題與逐項解析

### Q1 — Scalar timestamps

For events a and b on different processes, L(a)=4 and L(b)=9. Which statement is guaranteed?

- A. a happened before b.
- B. b happened before a.
- C. a and b are concurrent.
- D. b did not happen before a.

**答案: D.** A: 數值順序不充分, 可能並行. B: 若 $b\to a$, 應有 $9<4$, 矛盾. C: 也可能 $a\to b$, 不能保證並行. D: 由 Clock Condition 的逆否命題可排除 $b\to a$.

### Q2 — Vector comparison

Let X=[3,1,2] and Y=[3,2,1] be valid event vector timestamps in the same execution. What is their relation?

- A. X happened before Y.
- B. Y happened before X.
- C. X and Y are concurrent.
- D. X and Y denote the same event.

**答案: C.** A: 第三分量 $2>1$, $X\nleq Y$. B: 第二分量 $2>1$, $Y\nleq X$. C: 兩向均不成立. D: 向量不同. 在本章完整事件模型內也不會代表同一事件.

### Q3 — Channel state

A cut includes send(m) but excludes receive(m). Under reliable message delivery, how should a consistent snapshot represent m?

- A. Exclude m from every state.
- B. Include m in the corresponding channel state.
- C. Add receive(m) to the receiver's recorded local state without changing the cut.
- D. Declare every such cut inconsistent.

**答案: B.** A: 漏掉已傳送的訊息. B: 這正是在途訊息. C: 會改變已選本地前綴, 不能假裝 Cut 不變. D: 只要 channel state 正確, 這種截面合法.

### Q4 — Marker overtaking

A sends m before recording its local state, then sends a marker. The channel is not FIFO, and B receives the marker before m. What may go wrong in the standard algorithm?

- A. m may be absent from both B's recorded local state and the recorded channel state.
- B. All physical clocks must move backward.
- C. A marker necessarily becomes a Byzantine vote.
- D. The algorithm automatically retransmits every old message.

**答案: A.** A: B 首次 Marker 把 channel 設為空, m 遲到而漏記. B: Marker 不更新實體時間. C: 故障模型與投票均無關. D: 原始 Marker 規則沒有這個自動補救機制.

### Q5 — Rollback

P rolls back to a checkpoint before sending m, while Q's selected checkpoint includes receiving m. Without message logging, what must recovery do?

- A. Keep Q unchanged because receiving is always final.
- B. Roll Q back to a checkpoint before receiving m and recheck dependencies.
- C. Increase Q's Lamport clock until the inconsistency disappears.
- D. Treat Q's receipt as proof that P's lost state is still available.

**答案: B.** A: 留下 orphan. B: 先移除孤兒接收, 再查是否引發其他依賴. C: 改 timestamp 無法補回應用狀態. D: 發生過傳送不代表其可恢復狀態仍在.

## 11. 可重跑的算例檢查

在 Repository 根目錄執行 `python tools/verify-examples.py`, 不需第三方套件. 程式核算 P24/P26 的全部事件, 以事件祖先集合交叉檢查 225 組向量關係, 驗證 P33 金額守恆, 枚舉三程序各三份 checkpoint 的 27 種組合, 並檢查本章的 Domino 回滾順序.

兩組 PASS 分別檢查時鐘與因果關係, 以及快照金額, 檢查點組合與連鎖回滾.

## 12. 參考資料與閱讀定位

| 講義 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P18–P24 | 因果邊, Clock Consistency 與整數計數 | 圖 1.1a–1.1b, 四次接收的 max+1 與並行反例 |
| P25–P27 | 向量保存各來源前綴與 Strong Consistency | 圖 1.2a–1.2b, 逐分量合併 |
| P28–P30 | 截面對因果前驅封閉 ($C1$, $C2$) | 圖 1.3a–1.3b, $C_1$ vs $C_2$ 與 X, Y, Z 比較 |
| P31–P34 | FIFO 讓 Marker 界定通道與置換性質 | 圖 1.4a–1.5, 50 元守恆 |
| P35–P40 | Z-Cycle, R-Graph, 回復線與重播 | 圖 1.6a–1.7, 三程序與連鎖回滾 |

| 來源層級 | 來源與本章用途 |
| --- | --- |
| 課程講義 | `整包.pdf` P18–P40; 來源與 PDF 頁碼見 [教材核對紀錄](../reference/README.md) |
| 延伸補充: 原文書 | van Steen 與 Tanenbaum, Distributed Systems, 4.03x; §5.2, PDF P276–P287; §8.6, PDF P552–P558. [作者頁](https://www.distributed-systems.net/index.php/books/ds4/) |
| 原始論文 | Lamport, 1978, [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf): 事件偏序與時鐘條件 |
| 原始論文 | Chandy 與 Lamport, 1985, [Distributed Snapshots: Determining Global States of Distributed Systems](https://lamport.azurewebsites.net/pubs/chandy.pdf): FIFO Snapshot, Marker 與可達性 |
| 原始論文 | Netzer 與 Xu, 1993, [Necessary and Sufficient Conditions for Consistent Global Snapshots](https://cs.brown.edu/research/pubs/techreports/reports/93/cs93-32.pdf): Z-Path, Z-Cycle 與可擴充快照條件 |
| 原始論文 | DeCandia 等, 2007, [Dynamo: Amazon's Highly Available Key-value Store](https://cdn.amazon.science/ac/1d/eb50c4064c538c8ac440ce6a1d91/dynamo-amazons-highly-available-key-value-store.pdf), §4.4: 物件版本因果與語義合併 |
| 官方文件 | [Apache Flink 2.1 Stateful Stream Processing](https://nightlies.apache.org/flink/flink-docs-release-2.1/docs/concepts/stateful-stream-processing/): barrier, aligned/unaligned checkpoint 與重播 |
