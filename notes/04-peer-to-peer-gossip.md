# Chapter 04 — 對等網路, Gossip 與分散式雜湊表 (Peer-to-Peer Computing & Overlay Networks)

本章對應成大 Distributed Systems 講義 P90–P117, 依投影片由淺入深的順序推進: 從 Client-Server 到 P2P 覆疊網路的典範轉移 (P93–P94), 經過非結構化 P2P (ESM, Napster, Gnutella, P95–P97) 與流行病式 Gossip 傳播推導 (P98–P103), 再進入結構化 DHT (CAN 與 Chord, P104–P109), 檔案系統 CFS 與可變資料共識 (P110–P112), 最後剖析覆疊網路安全威脅 (Sybil / Eclipse, P113–P114) 與 Web3 四層技術堆疊 (P115–P117).

---

## 1. 從一個檔案請求看懂 P2P 與 Overlay

*(對應成大講義 P93–P94)*

想像全班同學要同時下載同一份課程映像檔. 如果所有電腦都只向同一台中央伺服器下載, 該伺服器的出口頻寬瞬間就會塞爆; 但如果先下載完的電腦也能幫忙上傳給其他同學, 流量就會被大家共同分攤. 這就是 **對等運算 (P2P)** 的核心精神: 打破傳統 Client-Server"用戶端只請求, 伺服器只提供"的單向二分法, 讓網路邊緣的大量終端電腦彼此平等協作, 釋放閒置的 CPU 與儲存資源 (P93).

> **P2P (Peer-to-Peer Computing, 對等運算)**: 參與系統的每台終端節點 (**Peer**) 同時具備用戶端與伺服器雙重身分, 直接與同儕交換資源或協作運算. 早期經典案例 `SETI@home` 動員了約 240 萬台志願者個人電腦, 每日處理 35 GB 資料並聚合出 Tflops 級算力 (同時仍保留中央伺服器派發任務).

![Client-Server 與 Peer-to-Peer 覆疊連線架構對照圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-p2p-paradigm.png)

> 圖 4.1a — 講義 P93 的典範轉移對照. 上半部為傳統 Client-Server 集中式結構, 下半部為對等節點透過 Overlay Connection 直接互連 (成大講義 P93).

當 Peer A 想下載檔案 `K`, 但手上只有 Peer B 的聯絡資訊時, 它會把查詢交給 B, 再由 B 轉交給持有 `K` 的 Peer C; 取得 C 的位址後, A 就能直接向 C 下載檔案. 這群由應用程式在既有網際網路之上自行維護的對等節點與邏輯連線, 就稱為 **覆疊網路 (Overlay Network)** (P94).

> **Overlay Network (覆疊網路)**: 建構在底層實體 IP 網路之上的"應用層虛擬拓樸". 節點之間的每一條連線稱為一個 **邏輯跳 (Logical Hop)**, 在底層往往需要經過多台實體路由器 (**Physical Router Hops**) 轉送封包.

![邏輯覆疊網路與底層實體網際網路路由器映射示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-overlay-network.png)

> 圖 4.1b — 講義 P94 的覆疊網路雙層視角. 上層終端節點看似只需 1 個 Logical Hop (Peer A 到 Peer C), 底層實體 IP 路由實際上必須穿越 `R1 -> R2 -> R3 -> R4` 多個實體路由器 (成大講義 P94).

```mermaid
flowchart LR
    A[Peer A] -->|Logical Hop 1: 查詢 K| B[Peer B]
    B -->|Logical Hop 2: 轉送 K| C[Peer C 持有 K]
    A -.-> R1[Router 1]
    R1 -.-> R2[Router 2]
    R2 -.-> B
```

> 圖 4.1c — 查詢的兩個邏輯跳與第一跳的底層 IP 路徑展開 (成大講義 P94, P97).

**覆疊網路的延遲代價如何計算?** 講義 P94 特別點出多層抽象帶來的效能取捨:

> **Latency Overhead**: An end-to-end overlay message often traverses multiple logical hops.
>
> **Estimated Time**: If a direct physical Internet route takes 50 ms, an overlay route requiring 5 logical hops will take at least 250 ms, highlighting the performance trade-off.

拆解成具體算例來看更清楚:
1. 假設 `A -> B` 單向網路延遲為 12 ms, `B` 收到查詢後花 3 ms 查找下一站, `B -> C` 單向延遲再花 18 ms.
2. 查詢總共經過 $12 + 3 + 18 = 33\text{ ms}$ 才抵達 `C` (尚未計入回覆與實際檔案傳輸時間).
3. 同理, 若每一個 Logical Hop 平均耗時 50 ms 且必須逐跳轉送, 走 5 個邏輯跳的總延遲至少就是 $5 \times 50 = 250\text{ ms}$ — 即使底層 `A` 直連 `C` 本來只需要 50 ms.

---

## 2. 從 Multicast, Napster 到 Gnutella

*(對應成大講義 P95–P97)*

### 2.1 End System Multicast 的資料路徑 (P95)

如果要把一場直播串流同時送給全球數萬名觀眾, 最理想的底層方案是原生 **IP Multicast** (讓骨幹路由器沿途自動複製封包). 但實務上跨 ISP 路由器因安全與政策限制極少開放 IP Multicast.

> **ESM (End System Multicast, 端系統多播) / ALM (Application-Layer Multicast, 應用層多播)**: 不改動底層路由器, 改由終端對等節點在應用層組成邏輯覆疊樹, 透過一般單播 (Unicast) 接力複製並轉送串流給下游節點.

![End System Multicast 應用層多播樹封包複製示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-esm-multicast.png)

> 圖 4.2a — 講義 P95 的 ESM 覆疊樹. Source 僅以單播將串流送給 Peer A, 再由 Peer A 在應用層複製並轉送給下游 Peer B 與 Peer C (成大講義 P95).

**具體串流分工步驟**:
1. 來源 `S` 各送一份串流給 `A` 與 `B` (`S` 的上傳負擔從原本的 4 份減半為 2 份).
2. `A` 收到後在應用層複製兩份, 分別轉送給下游的 `C` 與 `D`.
3. **兩大代價**:
   - **冗餘鏈路流量**: 如果底層 IP 路徑中 `A -> C` 與 `S -> B` 恰好經過同一條實體光纖, 同一份串流封包就會在那條實體鏈路上重複傳送兩次.
   - **上游脆弱性與延遲**: 若 `A` 突然離線, `C` 與 `D` 必須立刻重建樹尋找新上游; 且接收延遲高度依賴覆疊樹深度與中途 Peer 的上傳頻寬.

```mermaid
flowchart TD
    S[來源 S] -->|單播一份串流| A[Peer A]
    S -->|單播一份串流| B[Peer B]
    A -->|應用層複製轉送| C[Peer C]
    A -->|應用層複製轉送| D[Peer D]
```

> 圖 4.2b — 來源送出兩份串流, Peer A 接手複製給下一層 (成大講義 P95).

### 2.2 非結構化 P2P 的兩種極端: Napster 與 Gnutella (P96–P97)

接著講義比較了第一代非結構化 P2P 檔案分享網路的兩種經典路線:

#### 1. Napster: 集中式目錄 + 點對點傳輸 (P96)

> **Centralized Catalog (集中式目錄)**: 由中央伺服器保存"檔名 $\to$ 持有節點 IP"的索引表, 實際檔案本體仍留在各 Peer 本機上.

![Napster 集中式目錄查詢與點對點直接傳輸架構圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-napster-catalog.png)

> 圖 4.2c — 講義 P96 的 Napster 架構. Peer 1 先向中央 Catalog 查出 Peer 2 的 IP, 實際 MP3 傳輸則在 Peer 1 與 Peer 2 之間直接完成 (成大講義 P96).

**運作步驟與限制**:
1. Peer 2 上線後, 向中央目錄登記自己擁有的 MP3 檔名與 IP 位址.
2. Peer 1 向中央目錄發送搜尋請求 (`Query`).
3. 中央目錄回覆持有檔案的 `Peer 2 IP`.
4. Peer 1 直接連線 Peer 2 進行 P2P 下載 (檔案大流量不經過中央伺服器).
5. **致命缺陷**: 中央目錄成為整個系統的 **單點故障 (Single Point of Failure, SPOF)** — 目錄一旦掛掉 (或遭法律強制關閉), 已建立的下載雖可繼續, 但任何新搜尋立刻全部癱瘓.

#### 2. 早期 Gnutella: 純去中心化與泛洪查詢 (P97)

為了徹底消滅中央目錄, 早期 Gnutella 不設任何中心伺服器, 每個節點只認識少數鄰居, 收到搜尋請求時就透過 **廣度優先搜尋 (BFS)** 向所有鄰居轉送, 稱為 **泛洪 (Flooding)**.

> **Flooding (泛洪查詢)**: 節點收到未見過的查詢封包時, 直接向所有相鄰節點轉發廣播.

> **TTL (Time to Live, 存活跳數)**: 查詢封包附帶的最大轉發跳數計數器; 每經過一個節點減 1, 歸零時立即停止轉發, 用以限縮廣播範圍.

![Gnutella 純去中心化廣度優先泛洪查詢示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-gnutella-flooding.png)

> 圖 4.2d — 講義 P97 的 Gnutella BFS 泛洪查詢. 來源 `Src` 逐跳向鄰居廣播請求直到命中 `Target` 或耗盡 TTL; 規模擴大時容易引爆廣播風暴 (成大講義 P97).

**Flooding 的去重與視野限制範例**:
假設網路連線為 `A-B`, `A-C`, `B-D`, `C-D`, `D-E`, `C-F`, 由 `A` 發起查詢 `q1`:
1. **為何需要 Message ID 去重?** `D` 會同時從 `B` 與 `C` 收到同一筆 `q1`; 若 `D` 不記錄看過的 `message ID`, 就會把同一查詢重複轉發多次.
2. **為何仍會引發廣播風暴 (Broadcast Storm)?** 即使做了去重, 每次發起新查詢仍會消耗整個搜尋半徑內的大量邊, 網路一大立即嚴重壅塞.
3. **TTL 過小的漏查問題**: 若 `A` 將 `TTL = 1`, 查詢只走到 `B` 與 `C` 就停了; 就算檔案就在 `E` 上, `A` 也會誤判查無此檔.

---

## 3. Gossip, Anti-entropy 與收斂條件

*(對應成大講義 P98–P103)*

當我們想把一份軟體更新或設定異動"可靠散布給全網所有節點"時 (例如面對突發大量下載的 Flash Crowd 場景), 傳統做法面臨兩難 (P98):
- **Direct Mail (直接逐一寄送)**: 來源節點直接向所有 $N$ 台節點各送一次, 需要 $O(N)$ 次發送全部壓在來源單機上; 且一旦封包遺失或有新節點動態加入, 來源端根本無從補齊.
- **全網泛洪**: 造成大量節點反覆處理重複通知.

解方是師法傳染病擴散機制的 **流行病式演算法 (Epidemic Algorithms / Gossiping)** (P98–P99):

> **Gossip / Epidemic Dissemination (八卦 / 流行病式傳播)**: 每輪由節點隨機挑選極少數同伴交換狀態, 讓收到更新的節點接力擴散, 在期望約 $O(\log N)$ 輪內即可覆蓋全網並天然容忍節點與鏈路故障.

> **Infective (已感染) vs Susceptible (易感/未更新)**: 流行病模型中將"已持有更新且願意分享"的節點稱為 `infective`, 將"尚未收到更新"的節點稱為 `susceptible`.

> **Anti-Entropy (反熵) vs Rumor Mongering (謠言傳播)**: Anti-Entropy 讓節點定期隨機與同伴比對完整版本摘要並補齊差異, 可靠度極高 (漏掉的更新後面一定有機會補回); Rumor Mongering 只主動推送近期新訊息, 連續撞到幾個已知者就停止轉送, 省流量但可能殘留少數漏網節點.

### 3.1 Push, Pull 與 Push-pull (P99, P102)

Anti-Entropy 依"誰主動發起聯絡"分為三種模式:

1. **Push (推送)**: 已持有更新的節點 (`infective`) 主動把更新推給隨機挑選的目標.
2. **Pull (拉取)**: 尚未更新的節點 (`susceptible`) 主動向隨機挑選的目標詢問缺少的資料.
3. **Push-Pull (推拉交換)**: 一次聯絡中雙方互換摘要, 同時補齊彼此缺少的項目.

![Gossip 流行病傳播初期 Push 與末期 Pull 機制示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-gossip-push-pull.png)

> 圖 4.3a — 講義 P102 的 Push 與 Pull 階段對照. 左側 Push Phase 在初期極具效率但末期多冗餘傳送; 右側 Pull Phase 擅長在末期迅速清零殘餘缺口 (成大講義 P102).

```mermaid
sequenceDiagram
    participant A
    participant B
    participant C
    Note over A,C: 初始僅 A 持有更新 u
    Note over A,C: 第 1 輪: A 主動 Push
    A->>B: 推送更新 u
    Note over A,C: 第 2 輪: C 主動 Pull
    C->>B: 比對摘要, 詢問缺少的版本
    B-->>C: 回傳更新 u
    Note over A,C: A, B, C 全部收斂持有 u
```

> 圖 4.3b — 兩階段接力: 先由持有者 Push 讓更新擴散出去, 後續再由未更新者 Pull 補齊 (成大講義 P99, P102–P103).

### 3.2 每輪有多少人仍缺更新? Push 與 Pull 的完整數學推導 (P99–P101)

先明確定義變數與理想輪次模型 (Ideal Round Model):
- $N$: 網路中的節點總數.
- $S_i$: 第 $i$ 輪開始時尚未更新 (`susceptible`) 的節點數量.
- $p_i = S_i / N$: 第 $i$ 輪開始時尚未更新的節點比例.
- $I_i = N - S_i = N(1 - p_i)$: 第 $i$ 輪開始時已更新 (`infective`) 的節點數量.
- **抽樣假設**: 每位發起者每輪從全部 $N$ 個節點中均勻隨機選 1 個對象 (包含自己), 彼此獨立; 本輪剛拿到更新的節點下一輪才開始幫忙傳播; 暫不計封包遺失與節點離線.

#### Push 收斂公式逐步驟推導 (P100)

考慮某一個在輪初尚未更新的特定節點 `C`, 我們算它"在本輪結束後仍然沒收到更新"的機率:

1. **單次推送閃避機率**: 任一位已更新節點抽中 `C` 的機率為 $\frac{1}{N}$, 因此沒有抽中 `C` 的機率是 $1 - \frac{1}{N}$.
2. **躲過全部推送的機率** (共 $I_i$ 次): 本輪共有 $I_i = N(1 - p_i)$ 位已更新節點各自獨立推送一次, `C` 必須連續躲過全部 $I_i$ 次才不會被感染:

$$
P(\text{C 在本輪沒收到更新} \mid S_i,\ \text{C 原本未更新}) = \left(1 - \frac{1}{N}\right)^{I_i} = \left(1 - \frac{1}{N}\right)^{N(1 - p_i)}
$$

3. **計算下一輪未更新的條件期望比例**: 輪初有 $S_i$ 個未更新節點, 每個留下來的機率相同, 因此期望留下數量為 $S_i \left(1 - \frac{1}{N}\right)^{N(1 - p_i)}$, 同除以 $N$ 得精確單輪條件期望比例:

$$
\frac{\mathbb{E}[S_{i+1} \mid S_i]}{N} = p_i \left(1 - \frac{1}{N}\right)^{N(1 - p_i)}
$$

4. **大 N 極限近似** ($N \to \infty$): 利用微積分經典極限 $\lim_{N \to \infty} \left(1 - \frac{1}{N}\right)^N = e^{-1}$ (其中 $e$ 為自然常數), 將指數拆成 $N$ 與 $1 - p_i$:

$$
\frac{\mathbb{E}[S_{i+1} \mid S_i]}{N} = p_i \left[ \left(1 - \frac{1}{N}\right)^N \right]^{1 - p_i} \approx p_i (e^{-1})^{1 - p_i} = p_i e^{p_i - 1}
$$

#### Pull 收斂公式逐步驟推導 (P101)

同樣追蹤一個節點在下一輪仍然處於未更新狀態的條件:

1. **輪初本身未更新**: 發生機率為 $p_i$.
2. **本輪主動拉取撲空**: 未更新節點主動隨機挑選 1 台目標詢問, 唯有剛好抽到"同樣也還沒更新"的節點才會拉取失敗. 在全網中未更新節點佔比正好就是 $p_i$.
3. **獨立事件相乘**: 因為節點自身狀態與隨機抽到對象的狀態彼此獨立, 兩者相乘即得二次方收斂公式:

$$
\frac{\mathbb{E}[S_{i+1} \mid S_i]}{N} = p_i \times p_i = p_i^2
$$

> 註: 若抽樣規則改為 "排除自己", 第二個因子則微調為 $\frac{S_i - 1}{N - 1}$.

#### 可重算的有限小算例 (N = 10, S_i = 8, I_i = 2)

| 同一輪比較 ($N=10, S_i=8, p_i=0.8$) | Push | Pull |
| --- | --- | --- |
| 本輪主動聯絡次數 | $I_i = 2$ 次 | $S_i = 8$ 次 |
| 單一未更新節點 `C` 持續未更新條件 | 躲過 2 次推送: $(1 - 0.1)^2 = 0.81$ | 唯一一次詢問抽到未更新者: $0.8$ |
| 輪末預期未更新數量 | $8 \times 0.81 = 6.48$ (佔 64.8%) | $8 \times 0.8 = 6.40$ (佔 64.0%) |

> 重要數學提醒: 單次實作的剩餘節點數必為整數, `6.48` 是重複同一初始條件的平均期望; 把期望值直接代回非線性遞迴屬於趨勢近似, 非有限網路多輪後的精確期望. 以 $N=100, S=90$ 為例, 有限精確單輪 Push 比例為 $0.9(0.99)^{10} \approx 0.813944$, 與大 $N$ 近似 $0.814354$ 略有細微差異.

### 3.3 收斂速度 vs 通訊成本: 為何初期純 Pull 會塞爆網路? (P103)

看到上面的公式, 初學者常會問: "既然 Pull 的 $p_i^2$ 每一輪都比 Push 的 $p_i e^{p_i - 1}$ 降得快, 為什麼不全程用 Pull?"講義 P103 直接揭露了數學曲線背後的真實網路成本陷阱:

![Push 與 Pull 嚴格數學收斂曲線對照圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-gossip-convergence-plot.png)

> 圖 4.3c — 講義 P103 的嚴格數學收斂曲線 ($p_0 = 0.9$). 以通訊輪數為橫軸, Pull 曲線 (藍線 $p_i^2$) 全程位於 Push 曲線 (紅線 $p_i e^{p_i - 1}$) 下方, 展現更快的二次收斂 (成大講義 P103).

> **Mathematical Reality**: By the strict formulas, Pull always converges faster per round. The Pull curve naturally stays below Push at all times.
>
> **The Overhead Dilemma**: Round-based math hides actual network costs. If 1 node has data in a 10,000-node network, Pull causes 9,999 blind requests, severely congesting the network.
>
> **The Practical Solution**: Push is highly message-efficient early on because only the few infective nodes send data. We switch to Pull later to leverage its quadratic convergence without the massive early-stage penalty.

**步驟化量化對照**:

1. **逐輪遞迴數值驗證** ($p_0 = 0.9$, 保留 6 位小數): 因為對任何 $0 < p < 1$ 皆有 $\ln p < p - 1$, 兩邊取指數乘以 $p$ 即證 $p^2 < p e^{p-1}$ 恆成立:

   | 輪次 $i$ | Push: $p_i e^{p_i - 1}$ | Pull: $p_i^2$ |
   | --- | --- | --- |
   | 0 | 0.900000 | 0.900000 |
   | 1 | 0.814354 | 0.810000 |
   | 2 | 0.676376 | 0.656100 |
   | 3 | 0.489373 | 0.430467 |
   | 4 | 0.293682 | 0.185302 |
   | 5 | 0.144919 | 0.034337 |
   | 6 | 0.061627 | 0.001179 |

2. **還原被輪數隱藏的網路訊息成本** ($N = 10{,}000$): Push 每輪發起 $N(1 - p_i)$ 次聯絡, Pull 每輪發起 $N p_i$ 次聯絡:

   | 傳播階段 | Push 每輪發起次數 | Pull 每輪發起次數 | 網路上實際發生的現象 |
   | --- | ---: | ---: | --- |
   | **初期**: 1 台已更新, 9,999 台未更新 ($p_i = 0.9999$) | **1** | **9,999** | 兩者本輪預期都只多感染約 1 台, 但純 Pull 引發 9,999 次幾乎全撲空的盲目請求 (Blind Requests), 訊息量相差近萬倍! |
   | **末期**: 9,999 台已更新, 1 台未更新 ($p_i = 0.0001$) | **9,999** | **1** | 純 Push 發出 9,999 次幾乎全是重複的推送; 反觀 Pull 只發 1 次請求即以 $99.99\%$ 機率直接命中並以 $p^2$ 速度秒速清零! |

3. **實務黃金策略 — Hybrid Push-then-Pull (兩階段混合協定)**: 初期先跑 **Push** 用極少訊息完成指數擴散; 待更新覆蓋率拉高後 (對應講義 P99 的交叉門檻概念), 切換為 **Pull** 享受二次方收尾且徹底避開初期壅塞罰則. *(註: 實際總成本另須計入回覆, 摘要交換與重試流量.)*

### 3.4 一個完整六節點傳播交錯與實作邊界

假設只有 `A` 起初持有更新 `u`, 其餘 `B`–`F` 尚未更新, 每輪由輪初已更新者主動 Push:

| 輪次 | 隨機抽樣結果 | 輪末持有 `u` 的集合 |
| --- | --- | --- |
| 0 | 初始 | $\{A\}$ |
| 1 | `A -> B` | $\{A, B\}$ |
| 2 | `A -> C`, `B -> D` | $\{A, B, C, D\}$ |
| 3 | `A -> B` (重複), `B -> E`, `C -> F`, `D -> A` (重複) | $\{A, B, C, D, E, F\}$ |

*(提醒: 這只是單次幸運執行, 不保證所有抽樣都 3 輪結束; 若某節點永久隔離, 重試也無法跨越斷線.)*

### 3.5 刪除, 衝突與 Anti-entropy 的工程邊界

> **Tombstone (刪除標記)**: 在反熵同步中不直接把紀錄抹除成空白, 而是留下一筆"鍵 $k$ 已於版本 $v$ 刪除"的墓碑紀錄, 防止離線剛恢復的舊副本把已刪除的資料傳回來造成"資料復活 (Resurrection)".

1. **刪除傳播**: 若 `A` 直接徹底刪除鍵 `k`, 而離線的 `B` 仍保留 `k`, 等 `B` 重連做 Anti-Entropy 時就會把舊 `k` 重新同步回 `A`! 必須靠 Tombstone 傳播刪除, 並搭配足夠的保留期 (Retention) 與成員條件才能事後垃圾回收 Tombstone.
2. **衝突與寫入語義分離**: Gossip 只負責把資料散布到齊, 不自動裁決並行寫入衝突 — 衝突偵測須配合 [Ch01 的 Vector Clock](01-logical-clocks-checkpointing.md#4-vector-clock-用向量保存因果歷史) 與應用層合併 (如 Amazon Dynamo), 或對強順序需求改採共識協定.

---

## 4. DHT: 把查找問題放進可維護的座標空間

*(對應成大講義 P104–P105)*

非結構化 P2P 查詢得靠廣播泛洪, 無法擴展到大型網路. 結構化 P2P 的突破點是引入 **分散式雜湊表 (DHT)**, 用確定性的邏輯幾何結構取代盲目廣播 (P104–P105).

> **DHT (Distributed Hash Table, 分散式雜湊表)**: 將"資料項目的鍵 (`Data y`)"與"對等節點 (`Peer x`)"透過同一個雜湊函數映射到 **同一個共享的雜湊鍵空間 (Hash Key Space)**, 再依拓樸規則決定每個鍵的唯一責任節點 (Owner).

![DHT 將資料鍵與對等節點映至同一雜湊空間示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-dht-hash-space.png)

> 圖 4.4a — 講義 P104 的 DHT 共同雜湊空間映射. 資料項與節點投入同一鍵空間, 使任何中途節點都能依確定性規則將查詢步步導向目標 (成大講義 P104).

對上層應用程式而言, DHT 徹底隱藏底層複雜的路由與拓樸維護, 只暴露極簡的字典介面:
1. **`put(key, value)`**: 應用程式給定鍵與資料, DHT 對 `key` 雜湊並自動路由至唯一責任節點儲存.
2. **`get(key)`**: 應用程式依 `key` 請求資料, DHT 透過相同雜湊與路由找到責任節點取回數值.

![標準 DHT 應用程式介面 put 與 get 抽象層示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-dht-api.png)

> 圖 4.4b — 講義 P105 的標準 DHT API 抽象 (成大講義 P105).

**兩個必須先建立的邊界觀念**:
- "唯一責任節點 (Owner)"是指穩定拓樸下的邏輯定位點, 不代表系統只能存一份副本; 複寫幾份與寫入何時算成功由上層儲存層 (如 DHash) 決定.
- 雜湊能把鍵均勻分散, 但 **無法自動消除單一熱門鍵 (Hot Key) 的集中讀取負載**, 也無法自動防範惡意節點挑選特定 ID.

---

## 5. CAN: 座標區域, 加入與資料遷移

*(對應成大講義 P106)*

> **CAN (Content-Addressable Network, 內容定址網路)**: 將整個鍵空間塑造成一個首尾相連的 $d$ 維環面座標空間 ($d$-dimensional Torus), 並切割成互不重疊的區域 (**Zone**), 每台 Peer 負責一塊或多塊區域.

在 $d$ 維空間中, 兩塊區域必須在"某一個維度接邊, 且其餘所有維度都有重疊區間"才算鄰居 (僅頂點碰在一起不算鄰居).

### 5.1 用區域切分交接檔案鍵 (P106)

![CAN Node Join: J 將原有區域的右半部交給 New](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-can-node-join.png)

> 圖 4.5a — 講義 P106 原圖裁切: 新節點 `New` 加入並切分 `Owner J` 原有區域的右半部 (成大講義 P106).

以二維空間 $[0, 1) \times [0, 1)$ 建立可重算算例: 加入前整個平面分為三塊: `J` 為 $[0, 0.5) \times [0.5, 1)$, `B` 為 $[0.5, 1) \times [0.5, 1)$, `A` 為 $[0, 1) \times [0, 0.5)$, 假設檔案鍵 `K` 雜湊座標為 $(0.3, 0.6)$, 原本落在 `J` 的區域.

**新節點加入 (Node Join) 與資料發布完整步驟**:

> **Bootstrap Peer (引導節點)**: 網路中預先已知的入口節點, 讓剛上線的新節點得以接入覆疊網路發起第一次路由.

1. **聯絡引導節點**: `New` 聯繫 `Bootstrap Peer`, 隨機挑選一個加入座標點, 假設為 $(0.3, 0.7)$.
2. **座標路由找現任地主**: `Bootstrap Peer` 透過 CAN 路由往座標 $(0.3, 0.7)$ 前進, 找到負責該區域的 `Owner J`.
3. **對半切分區域**: `J` 沿著 x 軸將原本區域 $[0, 0.5) \times [0.5, 1)$ 切半 — `J` 保留左半 $[0, 0.25) \times [0.5, 1)$, `New` 接手右半 $[0.25, 0.5) \times [0.5, 1)$.
4. **移交資料與通知鄰居**: `J` 將所有座標落在 `New` 新區域的既有鍵值對 (包含位於 $(0.3, 0.6)$ 的 `K`) 移交給 `New`, 並由雙方通知相鄰 Peers 更新鄰居路由表. 注意 `K` 的座標始終不變, 改變的只是該座標的負責人!
5. **發布與查詢 `(K, V)`**: 後續任何節點呼叫 `put(K, V)` 或 `get(K)` 時, 算出相同座標 $(0.3, 0.6)$ 並沿鄰居貪婪路由, 便會精準抵達新地主 `New`.

```mermaid
sequenceDiagram
    participant X as New
    participant B as Bootstrap Peer
    participant J as Owner J
    participant N as 相鄰 Peers
    X->>B: 1. 請求加入隨機座標 (0.3, 0.7)
    B->>J: 2. 依座標路由找到 Owner J
    J-->>X: 3. 沿 x 軸切半, 分配右半區域 [0.25, 0.5) x [0.5, 1)
    J->>X: 4. 移交落於右半區的既有 keys (含 K)
    J->>N: 4. 更新鄰接區域邊界
    X->>N: 4. 宣告接管新區域與位址
```

> 圖 4.5b — CAN 節點加入, 區域切分與鄰居通知時序 (成大講義 P106).

### 5.2 CAN 的路由方式, 複雜度與故障邊界

> **Greedy Routing (貪婪路由)**: 每一跳都從自己已知的鄰居中, 挑選座標距離目標點最接近的那一個節點轉送封包.

1. **規則模型下的複雜度**: 當 $N$ 個節點均勻切分 $d$ 維空間時, 每個維度約有 $N^{1/d}$ 格:
   - 每台節點在每個維度各有前後兩側鄰居, 約需維護 $2d$ 個鄰居狀態 (若切分不規則, 一條邊可能相鄰多個小區, 鄰居數會超過 $2d$).
   - 平均路由跳數為 $O(d N^{1/d})$ hops (每維平均走約 $\frac{1}{4} N^{1/d}$ 步, 乘上 $d$ 維).
2. **維度 d 的取捨**: 提高 $d$ 可以顯著縮短路徑跳數, 但每台節點的路由狀態與鄰居維護流量也會隨 $2d$ 線性上升.
3. **故障與資料持久化**: 鄰居當機時可改走其他仍能縮短距離的鄰居; 若局部破洞導致貪婪路由卡死, 原論文需退回受控擴散找路並由鄰居接管空洞區域. 然而接管區域只能修補"路由", 若原節點磁碟永久損毀且無副本備份, 資料本身仍會遺失.

---

## 6. Chord: Ring, Finger Table 與完整 Lookup

*(對應成大講義 P107)*

### 6.1 ID 空間, Owner 規則與環繞區間 (P107)

> **Consistent Hashing (一致雜湊)**: 將所有節點 ID 與資料鍵 Key 透過雜湊映至同一個首尾相接的 $m$-bit 環狀識別空間 ($0, 1, \ldots, 2^m - 1$).

> **`successor(k)` (順時針後繼 / 責任節點)**: 沿著雜湊環順時針方向前進, 第一個滿足節點 ID $\ge k$ 的現存節點 (若越過最大值 $2^m - 1$ 則繞回 0 繼續找).

套用講義 P107 的具體範例: 設定 $m = 6$ (ID 空間為 $0 \ldots 63$), 環上現存 6 台節點 $\{N0, N10, N20, N32, N45, N55\}$. 每台節點的責任區間為"前一個節點 (不含) 到自己 (含)":

| 現存節點 | 負責儲存的鍵區間 | 具體範例 |
| --- | --- | --- |
| `N0` | $(55, 0]$, 即 $56 \ldots 63$ 與 $0$ | `key = 60` 由 `N0` 負責 (環繞!) |
| `N10` | $(0, 10]$, 即 $1 \ldots 10$ | `key = 8` 由 `N10` 負責 |
| `N20` | $(10, 20]$ | `key = 15` 由 `N20` 負責 |
| `N32` | $(20, 32]$ | `key = 32` 由 `N32` 負責 |
| `N45` | $(32, 45]$ | **`key = 42` 由 `N45` 負責** (不可因 42 離 32 較近而選 N32!) |
| `N55` | $(45, 55]$ | `key = 50` 由 `N55` 負責 |

```text
順時針: N0 -> N10 -> N20 -> N32 -> (key 42) -> N45 -> N55
        ^                                               |
        +-------------------- 63 -> 0 ------------------+
```

> 圖 4.6a — 攤開後的 Chord 環: `key 42` 順時針遇到的第一個現存節點為 `N45` (成大講義 P107).

### 6.2 Finger Table 與指數級跳躍捷徑 (P107)

如果每台節點只記錄下一個鄰居 `successor`, 在 $N$ 台節點的環上逐一詢問需要 $O(N)$ 跳, 太慢; 反之若每台節點記住全網全部 $N$ 台位址, 查找雖只要 1 跳, 節點進出時的維護成本卻暴漲為 $O(N)$. Chord 用 **Finger Table** 在兩者之間取得對數級黃金平衡 (P107):

> **Finger Table (捷徑索引表)**: 每台節點只需維護最多 $m$ 筆 (對 $N$ 台均勻節點約 $O(\log N)$ 個相異目標) 呈 2 的冪次遞增的遠距捷徑指標, 讓每次路由跳躍都能將剩餘距離砍半.

![MIT Chord 邏輯環與 N0 Finger Table 查找 K42 示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-chord-ring-fingers.png)

> 圖 4.6b — 講義 P107 的 Chord 邏輯環 ($m = 6$) 與 `N0` 的 Finger Table. `N0` 先以 `Jump 32` 跳到 `N32`, 再由 `N32` 跨至責任節點 `N45` 定位 `K42` (成大講義 P107).

**Finger Table 精確計算公式與逐步算例**:

對 $m$-bit 環上的節點 `nodeID`, 第 $i$ 項 ($i = 0, 1, \ldots, m-1$) 分兩步計算:
1. 先算出理論目標起點 (Finger Start): $\mathrm{start} = (\mathrm{nodeID} + 2^i) \bmod 2^m$.
2. 再找出該起點的順時針第一個 **現存節點**:

$$
\mathrm{finger}[i] = \mathrm{successor}\!\left((\mathrm{nodeID} + 2^i) \bmod 2^m\right)
$$

> 關鍵易錯點: 表中實際存入的是 **現存節點** `successor(start)`, 不是虛擬的起點編號 `start`! 例如 `N32` 的 offset 8 算出起點 $32 + 8 = 40$, 但環上沒有 `N40`, 順時針第一個大於等於 40 的現存節點是 `N45`, 因此該欄存 `N45`!

以下逐項算出 `N0` 與 `N32` 的完整 Finger Table:

| 索引 $i$ | 偏移量 ($2^i$) | `N0`: start $\to$ 實際儲存的 finger | `N32`: start $\to$ 實際儲存的 finger |
| --- | --- | --- | --- |
| 0 | $+1$ | $1 \to \text{N10}$ | $33 \to \text{N45}$ |
| 1 | $+2$ | $2 \to \text{N10}$ | $34 \to \text{N45}$ |
| 2 | $+4$ | $4 \to \text{N10}$ | $36 \to \text{N45}$ |
| 3 | $+8$ | $8 \to \text{N10}$ | $40 \to \text{N45}$ |
| 4 | $+16$ | $16 \to \text{N20}$ | $48 \to \text{N55}$ |
| 5 | $+32$ | $32 \to \text{N32}$ | $(32+32) \bmod 64 = 0 \to \text{N0}$ |

> 註: $m$ 是識別空間位元數, $N$ 是目前活躍節點數, 兩者不可混為一談; $O(\log N)$ 路由與狀態規模是指活躍節點均勻分布且拓樸維護正常時的漸近尺度.

### 6.3 Lookup(42) 完整執行步驟: 為何不是跳到"節點 42"?

在正確連接的單環上, 查找演算法如下:

```text
find_successor(k) at node n:
    if k == n.id or n.successor == n:
        return n
    if k in clockwise interval (n.id, n.successor.id]:
        return n.successor
    q := closest preceding live finger in clockwise interval (n.id, k)
    if q absent:
        q := n.successor
    forward lookup(k) to q
```

**從 `N0` 查找 `key = 42` 的逐步推演**:
1. **`N0` 檢查直接後繼**: `N0.successor = N10`, 判斷 $42 \notin (0, 10]$, 因此尚未抵達目標區間.
2. **`N0` 挑最接近但未超過 42 的捷徑**: 掃描 `N0` 的 Finger Table (`N10`, `N20`, `N32`), 落在順時針區間 $(0, 42)$ 內最靠近 42 的是 `N32` (`offset = 32`, 即圖上的 `Jump 32`), 於是把 `lookup(42)` 轉發給 `N32`.
3. **`N32` 檢查直接後繼**: `N32.successor = N45`, 判斷 $42 \in (32, 45]$ 命中! `N32` 直接回報 `owner = N45`!
4. **上層儲存層存取資料**: 若上層需要讀取檔案內容, 再直接連線 `N45` 抓取資料. 端到端路徑可寫作 `N0 -> N32 -> N45`, 最後一步是存取責任節點 `N45`, 環上根本不需要存在一台編號 42 的節點.

```mermaid
flowchart TD
    N0[N0] -->|1. 42 不在 0 到 10, 選 preceding finger N32| N32[N32]
    N32 -->|2. 42 落在 32 到 45, 回報 owner 為 N45| N45[N45: owner]
    N45 -->|3. 上層儲存層回傳資料| R[Client]
```

> 圖 4.6c — `N0` 透過 Finger Table 跳至 `N32`, 再由 `N32` 判定 `N45` 為 `key 42` 的責任節點 (成大講義 P107).

> 補充環繞案例與圖說釐清: 圖 4.6b 中 `N32` 旁標示的 "Jump 8" 是對應建立捷徑表時 $32 + 8 = 40 \to \text{N45}$; 實際查 42 時 `N32` 憑後繼區間即可直接回報 `N45`. 若從 `N45` 查找 `key = 60`, 會先跳到 `N55`, 再因 $60 \in (55, 0]$ (跨過 63 繞回 0 的 **Modulo Interval**) 判定 `owner = N0` — 撰寫程式時絕不可用普通整數大小 `<` 比較, 否則跨 63 到 0 的區間必出錯!

### 6.4 證明: 為何 Finger Table 能達成 O(log N) 路由?

Chord 的路由本質上是 **雜湊環上的分散式二分搜尋**, 證明只需 3 步:
1. 假設目前節點 $n$ 到目標鍵 $k$ 的順時針距離 $d = (k - n) \bmod 2^m$ 落在區間 $[2^i, 2^{i+1})$ 內.
2. $n$ 的第 $i$ 條 finger 指向 `successor((n + 2^i) mod 2^m)`. 因為 $n + 2^i$ 仍在 $k$ 之前, 只要這段區間內存在活躍節點, 選出的最接近前驅 finger $q$ 必然落在 $[n + 2^i, k)$ 之中.
3. 這一跳至少往前跨越了 $2^i > d / 2$ 的距離, 因此剩餘距離 **每跳嚴格折半** ($d_{\text{next}} < d / 2$). 經過 $t$ 跳後剩餘距離縮為 $2^m / 2^t$; 在均勻分布的 $N$ 節點環中, 當區間縮至約 $2^m / N$ (平均僅剩 $O(1)$ 台節點) 時只需 $O(\log N)$ 跳即可定位責任節點.

**正確性 vs 效能邊界**: 即使 Finger Table 全部過時或壞掉, 只要每台節點的 `successor` 指標仍正確連成單環, 查找仍可沿環逐跳保證找到正確 owner , 但效能退化為 $O(N)$; 反之若 `successor` 斷裂, 單靠均勻雜湊也修不好環, 必須仰賴下一節的維護機制.

---

## 7. Chord Join, Stabilize 與故障修補

*(對應成大講義 P108–P109)*

### 7.1 為什麼不用 Paxos 維護環? 三階段最終一致性收斂 (P108–P109)

> **Churn (節點變動)**: P2P 網路中大量節點隨時頻繁加入, 離開或無預警當機的動態現象.

為什麼 Chord 維護路由環時不跑 [Chapter 02](02-fault-tolerance-paxos-raft.md) 的 Paxos 嚴格共識? 講義 P108 點出關鍵架構取捨:

> **Why Not Consensus?** Building the routing ring uses eventual consistency, not Paxos. Running strict consensus for every node join or leave would paralyze the network under high churn.

取而代之的是兩項背景定期修補程序:
- **`stabilize()` (環穩定化)**: 每台節點定期詢問自己的 `successor`"你目前的前驅 (`predecessor`) 是誰?", 若發現中間插進了新節點, 就在本地更新自己的 `successor` 指標.
- **`fix_fingers()` (捷徑刷新)**: 節點定期在背景隨機挑選一項 Finger Table 欄位重新查詢更新, 維持捷徑準確度.

![Chord 環維護與 Stabilize 指標更新示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-chord-stabilization.png)

> 圖 4.7a — 講義 P108 的 Ring Stabilization 運作: `N10` 詢問後繼 `N20` 的 `predecessor` 得到新加入的 `N15`, 於是把自己的 `successor` 更新為 `N15` (成大講義 P108).

![Chord 節點加入三階段 Join Notify Stabilize 示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-chord-join-phases.png)

> 圖 4.7b — 講義 P109 的三階段局部收斂 (以 `a = N10`, `b = N15`, `c = N20` 對應). 全程無須全域鎖, 僅靠 Join, Notify 與定期 Stabilize 便收斂成一致順序 (成大講義 P109).

**單一節點加入完整步驟追蹤 (`N15` 插入原本健康的 `N10 <-> N20` 之間)**:

1. **Phase 1 — Join (加入查詢)**: `N15` 透過引導節點查到 $\mathrm{successor}(15) = N_{20}$, 將自身 `successor` 設為 `N20`; 此刻 `N10.successor` 仍指著 `N20`.
2. **Phase 2 — Notify (通知後繼)**: `N15` 主動呼叫 `N20.notify(N15)`. `N20` 檢查發現 15 落在 $(10, 20)$ 之間, 於是將 `N20.predecessor` 更新為 `N15`; 此刻 `N10` 還渾然不知.
3. **Phase 3 — Stabilize (前驅巡檢修補)**: `N10` 週期性執行 `stabilize()`, 向現任後繼 `N20` 詢問其 `predecessor`, 得到回覆 `N15`.
4. **更新後繼並反向通知**: `N10` 驗證 15 確實在 $(10, 20)$ 內, 將 `N10.successor` 改指向 `N15`, 接著呼叫 `N15.notify(N10)`.
5. **雙向指標收斂**: `N15` 接受 `N10` 成為自己的 `predecessor`. 至此局部雙向環路完整收斂為 `N10 <-> N15 <-> N20`.
6. **背景收尾**: 背景 `fix_fingers()` 陸續刷新各節點捷徑表; 上層儲存層須另外將區間 $(10, 15]$ 的既有資料移交給 `N15`, 不能只改完指標就宣稱 `put`/`get` 已完成交接.

```mermaid
sequenceDiagram
    participant A as N10
    participant B as 新節點 N15
    participant C as N20
    Note over B: Phase 1: successor = N20
    B->>C: Phase 2: notify(N15)
    Note over C: predecessor = N15
    A->>C: Phase 3: stabilize 詢問 predecessor
    C-->>A: 回覆 N15
    Note over A: 驗證區間後更新 successor = N15
    A->>B: notify(N10)
    Note over B: predecessor = N10 (收斂完成)
```

> 圖 4.7c — 單一節點加入的時序展開 (成大講義 P109).

### 7.2 Successor 故障, Successor List 與任意 Churn 的正確性邊界

> **Successor List (後繼清單)**: 每台節點不只記 1 位後繼, 而是保存順時針連續多位後繼候選 (例如連續 $r$ 台), 當最近後繼失聯時立刻切換下一位頂替並修補環路.

兩個必須清楚的工程與理論限制:
1. **實體容錯與誤判**: 超時未必代表對方真的當機; 且如果後繼清單中連續幾個 ID 其實落在同一台實體機器或同一網路分區, 並不等於獨立容錯.
2. **原始 Chord 維護協定的理論邊界 (Zave 2017)**: 上述 `N15` 算例假設既有環完整, 一次只加一台且三方都可互通. Pamela Zave 後續的形式化驗證研究證明, 在 **多個加入同時重疊或後繼於指標更新途中失聯** 等任意並行 Churn 下, 原始 Chord 維護規則有可能分裂出多環而無法自動修復, 需要更嚴格的初始配置與不變量修補 ([Zave 的說明與勘誤](https://www.pamelazave.com/chord.html)).

---

## 8. CFS: 檔案, DHash 與 Chord 的分層架構

*(對應成大講義 P110–P111)*

前面討論的 Chord 只會做 `lookup(key) -> IP`, 它看不懂"目錄路徑"或"大檔案". 為了在 Chord 之上打造真正的分散式檔案系統, MIT 設計了 **合作式檔案系統 (CFS)**, 採用極為乾淨的三層分層架構 (P110–P111):

> **CFS (Cooperative File System, 合作式檔案系統)**: 建構在 Chord 之上的高可用 **唯讀 (Read-only)** 分散式檔案系統, 將檔案語意, 區塊複寫與幾何路由拆成三層解耦.

> **DHash (Distributed Hash Block Storage)**: 夾在 CFS 與 Chord 中間的分散式區塊層, 負責固定大小區塊的 `put`/`get`, 自動複寫到順時針後繼節點, 以及沿途快取 (Caching).

> **Inode (索引節點)**: 記錄檔案中繼資料與其底層所有資料區塊指標 (Block Keys) 的結構.

![CFS DHash Chord 三層架構與 API 邊界示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-cfs-layers.png)

> 圖 4.8a — 講義 P111 的 CFS 三層職責與 API 邊界 (成大講義 P111).

```mermaid
flowchart TD
    A[應用程式 open / read] --> F[CFS Layer: 檔案路徑與唯讀語意]
    F --> D[DHash Layer: block put / get, 複寫與快取]
    D --> C[Chord Layer: lookup block key 轉為目標 IP]
    C --> N[遠端 DHash 儲存節點]
```

> 圖 4.8b — 從檔案讀取呼叫一路穿透至底層 Chord 路由與遠端節點的資料路徑 (成大講義 P110–P111).

### 8.1 發布與讀取的完整步驟 (P110)

![CFS Publisher 將大型檔案切塊雜湊並簽署根區塊發布至 Chord 環示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-cfs-publishing.png)

> 圖 4.8c — 講義 P110 的 CFS 檔案發布流程: 切塊雜湊寫入 DHash/Chord, 並以發布者私鑰簽署根節點保護完整性 (成大講義 P110).

> **Content Hashing (內容雜湊定址)**: 直接對資料區塊的內容計算密碼學雜湊 $k = H(\text{Block})$ 作為其鍵, 讓任何下載者拿到區塊後重算一次雜湊即可自我驗證內容未被竄改.

假設發布者 (Publisher) 要發布大檔案 `F`:

**發布步驟 (Publish)**:
1. **切塊與計算內容雜湊**: 在本機把 `F` 切成均勻區塊 `B1`, `B2`, `B3`, 分別算出 $k_1 = H(B_1)$, $k_2 = H(B_2)$, $k_3 = H(B_3)$.
2. **建立中繼資料區塊**: 建立包含下層 Block IDs 的 Inode 與目錄區塊, 同樣以內容雜湊定址.
3. **簽署根區塊 (Root Block)**: 產生根 i-node 區塊並以 **發布者私鑰 (Private Key)** 簽章, 確保沒有人能偽造檔案系統根目錄; 其 Chord 鍵由 **發布者公鑰雜湊** 決定.
4. **寫入 DHash 與自動複寫**: 透過 `DHash.put(key, block)` 經由 Chord 找到各區塊的責任節點, DHash 自動將每個區塊額外複寫到接續的順時針後繼節點 (Successors) 上以抵禦單機故障.

**讀取與驗證步驟 (Read)**:
1. 讀者以已知的 **發布者公鑰** 算出根區塊鍵, 透過 DHash/Chord 取回根區塊並用公鑰驗簽.
2. 順著根區塊裡的雜湊指標, 逐層取回目錄, Inode 與資料區塊 `B1`, `B2`, `B3`.
3. 每收到一個區塊立刻重算雜湊核對是否等於原本的 $k_i$: 若某提供者回傳被竄改的位元組, 雜湊驗證立刻失敗, DHash 改向其他副本重抓.
4. *(重要邊界)* 驗證能力不等於可用性 — 如果某區塊的所有副本全數離線, 就算有雜湊也讀不回來; 快取只能加速熱門區塊, 長期存活仍須仰賴持久副本維護與續存.

### 8.2 "Read-only" 與 Publisher 如何更新檔案?

一般讀者對 CFS 只能唯讀. 若 **發布者本人** 想更新檔案:
1. 先發布全新的資料區塊與新版目錄/Inode 區塊 (不覆寫舊區塊).
2. 用 **同一把私鑰** 簽署指向新內容的新版根區塊, 並寫回同一個公鑰雜湊定位鍵.
3. 讀者仍可用同一把公鑰找到最新版本.

---

## 9. 可變資料的副本如何決定寫入順序? (P112)

在 CFS 中只有單一發布者能改根區塊; 但如果我們進一步開放 **多位對等節點同時修改同一份可變檔案 (Mutable Files)**, 還能像路由環那樣只靠最終一致性嗎? 講義 P112 劃出清晰的分層界線:

> **Routing vs. Application Data**:
> - **Routing State (Chord Ring)**: Tolerates temporary inconsistencies via eventual consistency to survive rapid node churn.
> - **Application Data (Mutable Files)**: If multiple peers concurrently edit the same data block, eventual consistency will cause data corruption or split-brain.
>
> **Replica Group Consensus**: To bridge this gap, the successors storing a mutable block form a Paxos Quorum. Any write request to that Key must be proposed and committed by the majority of these replicas.

![Chord 環上某個 Key 的後繼副本群組成 Paxos Quorum 示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-p2p-paxos-quorum.png)

> 圖 4.9 — 講義 P112 的 P2P + Paxos 整合模型: 負責保存某可變鍵的連續後繼節點共同組成 Paxos 副本群體擔任 Acceptors, 以多數決排出寫入順序 (成大講義 P112).

**整合執行步驟** (以鍵 `42` 對應固定三副本 `N45, N55, N0`, 多數 $q = 2$ 為例):
1. Client 透過 Chord `lookup(42)` 找到能聯絡此副本群體的入口節點.
2. 寫入請求附帶明確的 `key`, `instance / log index` 與目前群體配置編號 (`configuration`).
3. 三台副本依 [Chapter 02 的 Paxos 規則](02-fault-tolerance-paxos-raft.md) 執行 `Prepare/Promise`, `Accept/Accepted` 與歷史值採用 (Value Adoption), 達 $q = 2$ 多數後提交.
4. 若網路發生 `2 / 1` 分區, 多數側仍可繼續提交, 少數側絕不可自行降低 Quorum.

**兩個關鍵工程陷阱**:
- **成員重配置交接**: 新節點加入時, Chord 可以先更新路由表上的後繼清單, 但 **Paxos 共識群體必須先沿用舊配置直到歷史交接與正式成員變更完成**; 若各節點各拿自己看到的後繼清單投票, 新舊群體可能各自湊出多數造成雙重決議!
- **信任模型前提**: 標準 Paxos 假設投票者只會當機 (Crash-Recovery) 而不會惡意撒謊; 若在互不信任的開放網路, 必須改用防拜占庭故障的協定 (或退回保留並行衝突版本並於讀取時合併, 如 Amazon Dynamo).

---

## 10. 覆疊網路設計總結與安全威脅: Sybil 與 Eclipse (P113–P114)

講義 P113 先回顧覆疊網路設計的四大結構張力:
1. **擴展性 vs 集中化**: 非結構化網路受困於單點故障 (Napster) 與廣播風暴 (Gnutella) 之間.
2. **延遲開銷**: 應用層每個 Logical Hop 底層常跨越多次實體網際網路鏈路.
3. **節點變動 (Churn)**: 節點持續加入與當機, 迫使系統必須持續在背景執行穩定化維持拓樸不變量.
4. **資料一致性**: 在不可靠對等節點間複寫可變狀態, 須付出 Quorum 共識代價以防腦裂.

緊接著講義 P114 剖析開放式 P2P 網路中最具殺傷力的兩種安全攻擊:

> **Sybil Attack (女巫攻擊 / 多重假身份攻擊)**: 單一惡意實體以極低或零成本大量偽造假邏輯節點 ID, 在去中心化網路中取得不成比例的投票與儲存控制權, 徹底破壞"不同節點代表獨立實體"的容錯假設.

> **Eclipse Attack (日蝕攻擊)**: 攻擊者刻意計算特定雜湊值, 將惡意節點精準部署在目標受害者的鄰居表與捷徑位置周圍, 使受害者的所有對外查詢與更新都被攻擊者攔截隔絕.

*(觀念辨析: 大量 Sybil 假身份常被用來協助發動 Eclipse 攻擊, 但兩者不是同義詞 — Sybil 針對"全網身分獨立性", Eclipse 針對"包圍特定受害者的路由視野".)*

![Eclipse Attack 惡意節點在環上包圍受害節點攔截查詢示意圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-eclipse-attack.png)

> 圖 4.10 — 講義 P114 的日蝕攻擊: 惡意節點占據受害者周圍關鍵位置, 攔截所有對外查詢 (成大講義 P114).

**具體破壞案例**: 假設系統宣稱"把區塊複寫在 3 個不同 Node ID 上即可容忍 1 台作惡"; 若這 3 個 ID 全由同一位 Sybil 攻擊者控制, 實際上連 1 個獨立副本都沒有! 又如受害者所有 Bootstrap 與 Successor 回覆都遭 Eclipse 攻擊者控制時, 就算每份區塊都有內容雜湊驗證, 攻擊者依然可以選擇"全部不回覆"或"只給舊版"來讓受害者與真實網路徹底失聯.

**常見緩解手段與代價對照 (P114)**:

| 緩解手段 | 核心作用 | 代價與限制 |
| --- | --- | --- |
| **憑證機構 (CA, Certificate Authority)** | 透過受信任發證中心限制任意建立免費身分 | 引入集中式信任與發證管理中心, 與純去中心化初衷有張力 |
| **PoW (工作量證明) / PoS (權益證明)** | 將創造身份或影響力綁定至可計量的真實算力或質押資本 ([Ch09](09-blockchain-foundations.md)) | 屬特定協定的抗濫用門檻, 不自動杜絕局部鄰居表操控 |
| **多來源 Bootstrap 與鄰居多樣性** | 降低受害者路由視野全落入同一控制域的機率 | 須能辨識同源實體/子網, 無法提供絕對免疫 |
| **內容雜湊與數位簽章** | 驗證資料完整性與來源真偽, 攔截偽造內容 | 無法防止攻擊者直接不回覆或隱藏最新版本 (審查/阻斷) |

---

## 11. 從 P2P 到 Web3 四層技術堆疊 (P115–P117)

講義最後將前面所學的 P2P 覆疊網路銜接到現代 Web 演進 (P115–P116):
- **Web 1.0 (Read-Only)**: 資訊由網站提供者單向發布, 使用者被動閱讀.
- **Web 2.0 (Read-Write)**: 社群互動時代, 使用者可創作與分享內容, 但資料與平台權力高度集中於科技巨頭.
- **Web 3.0 (Smart & Trustless)**: 結合區塊鏈提供密碼學信任層, 在無中央權威的前提下運作去中心化應用.

> **dApps (Decentralized Applications, 去中心化應用)**: 前端整合鏈上智能合約邏輯與鏈下檔案儲存的 Web3 應用程式 (常見領域包含 **DeFi** 去中心化金融與 **NFTs** 非同質化代幣).

> **IPFS (InterPlanetary File System, 星際檔案系統)**: 基於內容定址與 P2P DHT (如 Kademlia) 的去中心化鏈下檔案儲存覆疊網路.

> **CID (Content Identifier, 內容識別碼)**: IPFS 中由檔案內容雜湊與編碼資訊組成的唯一識別碼, 只要內容相同就會產出相同 CID, 不綁定特定伺服器位置.

![Web3 四層技術堆疊架構圖](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch04-web3-stack.png)

> 圖 4.11a — 講義 P116 的 Web3 四層堆疊: 每一層各自承擔不同職責, 刻意把昂貴的"信任共識"與龐大的"大檔儲存"拆開 (成大講義 P116).

| 堆疊層級 (P116) | 代表技術 | 解決的問題 | 須檢驗的信任與成本邊界 |
| --- | --- | --- | --- |
| **1. Network Layer** | Ethereum 等區塊鏈 | 提供信任根, 交易排序與共識 | 極安全但鏈上儲存極貴且吞吐受限 |
| **2. Interaction Layer** | Node APIs (如 Alchemy) | 充當查詢閘道, 讓應用免自建沉重全節點 | Gateway 本身可能成為可用性與視野依賴 |
| **3. Presentation & Storage** | IPFS / Arweave (P2P Overlays) | 承載大型鏈下資產以大幅省下鏈上費用 | CID 可驗證內容正確, **不保證永遠有人在線保存** |
| **4. dApps** | DeFi, NFTs 等前端 | 無縫串接鏈上所有權邏輯與鏈下大型資產 | 前端 UI, 私鑰管理與合約程式各有獨立風險 |

### 11.1 Blockchain 與 IPFS 如何協作? (以遊戲武器為例)

假設遊戲交易平台要管理一把稀世武器 (編號 `001`), 包含兩份資料: "誰是合法持有者"與"100 MB 的 3D 模型檔 `weapon.obj`".
- **放鏈上 (On-chain)**: 持有者紀錄體積小且需要全球共同驗證不可竄改, 適合存在區塊鏈.
- **放鏈下 (Off-chain)**: 100 MB 模型放鏈上會貴到天價, 改存進 **IPFS** 取得 **CID** (此處教學簡寫為 `XYZ123`), 只把極短的 `ipfs://XYZ123` 寫進鏈上紀錄.

```text
Blockchain (On-chain)             IPFS (Off-chain P2P Overlay)
武器 ID: 001                      CID: XYZ123
持有者: 玩家 A                    weapon.obj (100 MB)
模型引用: ipfs://XYZ123 --------> 依內容定址抓取與驗證
```

> 圖 4.11b — 鏈上保存輕量所有權與 CID 引用, 鏈下由 IPFS 承載大型資產 (箭頭為資料引用, 非區塊鏈節點直連 IPFS, 成大講義 P116).

### 11.2 位置定址 vs 內容定址, 以及 IPFS 如何找到檔案?

1. **位置定址 (Location Addressing)** 如 `https://server.example/weapon.obj`: 指定"去哪一台伺服器抓", 伺服器換 IP 或倒閉連結即失效, 且無法光靠網址確認檔案沒被偷換.
2. **內容定址 (Content Addressing)** 如 `ipfs://XYZ123`: 指定"我要哪一份內容", 檔案仍實體存在某些機器的硬碟上, 但不論提供者換到哪台機器, 只要內容不變 CID 就不變; 內容哪怕改了 1 bit 就會變成全新 CID. (大檔的 CID 代表多區塊構成的雜湊樹結構, 不一定等於整個檔案單一 SHA-256.)
3. **Kademlia DHT 與提供者紀錄**:

   > **Provider Record (提供者紀錄)**: IPFS 在其 Kademlia DHT 中保存的"某 CID 目前由哪些 Peer 提供"的宣告名單. 存放提供者紀錄的 DHT 節點與真正存檔案區塊的 Peer 可以是不同機器.

### 11.3 完整端到端讀取步驟: 從武器編號到 3D 模型

假設 dApp 本地尚未快取模型:
1. dApp 透過 Node API (如 Alchemy) 向區塊鏈查詢武器 ID `001` 的紀錄.
2. Node API 回傳"持有者: 玩家 A"以及模型連結 `ipfs://XYZ123`.
3. dApp 將 CID `XYZ123` 交給 IPFS Client, 由 IPFS Client 向 **IPFS DHT** 查詢該 CID 的提供者紀錄.
4. DHT 回覆目前宣告持有該內容的候選 Provider Peers 連線資訊.
5. IPFS Client 連線可達的 Provider Peer 下載各個資料區塊.
6. IPFS Client 依 CID 與區塊雜湊連結逐塊驗證完整性, 確認無竄改後組回 `weapon.obj` 顯示在畫面上.

```mermaid
sequenceDiagram
    participant A as dApp
    participant B as Node API / Blockchain
    participant I as IPFS Client
    participant D as IPFS DHT
    participant P as Provider Peer
    A->>B: 1. 查詢武器 001
    B-->>A: 2. 回傳 Owner A 與 CID XYZ123
    A->>I: 3. 請求載入 CID XYZ123
    I->>D: 4. 向 DHT 查詢 Provider Records
    D-->>I: 4. 回傳候選 Provider 位址
    I->>P: 5. 請求下載模型區塊
    P-->>I: 5. 傳回區塊資料
    Note over I: 6. 依 CID 驗證雜湊完整性並組回檔案
    I-->>A: 6. 交付 weapon.obj
```

> 圖 4.11c — 從鏈上查詢 CID 到透過 IPFS DHT 下載驗證鏈下資產的完整流程 (成大講義 P116).

### 11.4 CID 還在鏈上, 檔案就一定永遠存在嗎?

**不一定!** CID 只保證"抓回來的檔案沒有被竄改 (完整性)", 絕不等於保證永遠有人開機幫你保存 (可用性). 如果所有持有該檔案的 Provider Peers 都離線或刪除本地資料, 鏈上留著 CID 也抓不回任何位元組.

> **Pinning (固定保留)**: 指示特定 IPFS 節點將指定 CID 的區塊標記為固定保存, 避免在本地儲存空間回收 (Garbage Collection) 時被清掉. 若需長期可靠可用, 仍須維運多台在線保存節點或租用遠端 Pinning 服務; Pinning 不等於全網自動永久複寫.

---

## 12. CAN, Chord 與 Gossip 總比較與銜接下一章 (P117)

| 比較面向 | CAN | Chord | Gossip |
| --- | --- | --- | --- |
| **核心解決問題** | 以 $d$ 維座標找 Zone Owner | 以一維環狀 Key 找 `successor` | 讓更新與狀態可靠散布全網 |
| **底層拓樸結構** | $d$ 維環面 Zone 鄰接 | 一致雜湊環, Successor List, Finger Table | 隨機同伴抽樣 |
| **典型效能尺度** | 規則模型 $O(d N^{1/d})$ hops | 均勻維護正常下 $O(\log N)$ hops | 理想輪次模型 $O(\log N)$ 期望輪數 (訊息數另計) |
| **核心維護機制** | 區域切分, 鄰居通知, 空洞接管 | Join, `stabilize`, `fix_fingers`, Successor List | 隨機抽樣, 版本摘要, 重試與 Tombstone |
| **不自動提供** | 資料持久性與多副本強一致 | 區塊複寫, 群體共識, 拜占庭安全 | 精確鍵查找, 全域全序, 有限時間必達 |

當我們學會如何透過 P2P 覆疊網路定位並複寫資料後, 下一個核心問題隨之浮現 (P117): **當多台節點同時對複寫資料進行讀寫, 系統究竟允許不同觀察者看到哪些交錯結果?** 這正是 [Chapter 05 — 資料一致性, 複寫與分散式交易](05-consistency-replication-transactions.md) (P118–P155) 的主題.

---

## 13. 英文選擇題與逐項解析

### Q1 — Overlay hops

What is true about an overlay hop?

- A. It always corresponds to exactly one physical router hop.
- B. It may traverse several IP-layer hops between two peers.
- C. It guarantees lower latency than a direct Internet path.
- D. It removes all dependence on physical network connectivity.

**答案: B.**
- A: 單一邏輯邊底層通常會穿越多台實體路由器.
- B: 正確描述覆疊層與實體 IP 層的映射關係.
- C: 繞路與應用層轉送通常會增加而非減少延遲.
- D: 覆疊網路仍完全承載於底層實體網路連通性之上.

### Q2 — Pull cost

In the lecture's round model, only one of 10,000 nodes has an update. Why can initial Push be more message-efficient than Pull?

- A. Pull never discovers an update.
- B. Push is guaranteed to finish in one round.
- C. Pull's recurrence is mathematically always slower.
- D. Only the one infective node initiates Push, while 9,999 susceptible nodes may initiate Pull.

**答案: D.**
- A: Pull 仍有機會隨機問到持有者.
- B: Push 一輪最多只多傳給 1 位新節點.
- C: P103 嚴格數學公式恰好顯示 Pull 按輪數看每輪較快 ($p^2 < p e^{p-1}$).
- D: 正確. 關鍵差異在於初期主動發起請求的網路訊息總量 (1 次 vs 9,999 次盲目詢問).

### Q3 — Expected Push coverage

For fixed N and S susceptible nodes at a round's start, which expression gives the expected susceptible fraction after one Push round in the stated self-inclusive model?

- A. $\frac{S}{N}\left(1-\frac{1}{N}\right)^{N-S}$.
- B. $\frac{S}{N}-1$ in every execution.
- C. Exactly zero after any successful transmission.
- D. $e^N$.

**答案: A.**
- A: 正確. 輪初未更新比例 $\frac{S}{N}$ 乘上單一未更新節點躲過全部 $N - S$ 次獨立推送的機率 $\left(1 - \frac{1}{N}\right)^{N-S}$.
- B: 比例會變成負數, 不合理.
- C: 單次成功傳送只多感染 1 位節點.
- D: $N > 0$ 時 $e^N > 1$, 不可能是機率比例.

### Q4 — Finger entry

For node N32 in that ring, what is the finger at offset 8?

- A. N8.
- B. N40, even though no such peer exists.
- C. N55.
- D. N45, because successor(40)=45.

**答案: D.**
- A: 忘記加上本地節點 ID 32.
- B: 40 只是理論 Finger Start 起點, 實際存入的必須是環上現存的後繼節點.
- C: 順時針方向上 N45 比 N55 更早接續 40.
- D: 正確. 計算 $\mathrm{successor}((32 + 8) \bmod 64) = \mathrm{successor}(40) = N45$.

### Q5 — CFS layers

Which assignment of responsibilities matches the original CFS architecture?

- A. Chord provides arbitrary application-level file writes by itself.
- B. CFS interprets file structure, DHash manages blocks, and Chord locates responsible nodes.
- C. Every file read must commit a new Paxos value.
- D. A content hash guarantees that data remains available forever.

**答案: B.**
- A: Chord 只提供底層 `lookup(key) -> IP` 路由.
- B: 正確對應講義 P111 的三層分工.
- C: 原始唯讀 CFS 讀取完全不涉及 Paxos 提交.
- D: 內容雜湊只驗證資料完整性, 不保證永遠有在線副本保存資料.

---

## 14. 來源與投影片對照

| 講義頁碼 | 投影片主題 | 本章對應算例與圖解 |
| --- | --- | --- |
| P90–P94 | P2P 典範轉移, Overlay 與延遲代價 | 圖 4.1a–4.1c, `A -> B -> C` 的 33 ms 與 5 跳 250 ms |
| P95–P97 | ESM 端點多播, Napster 目錄與 Gnutella 泛洪 | 圖 4.2a–4.2d, `S` 上行減半與 `TTL = 1` 漏查 |
| P98–P103 | Gossip 推導, 收斂曲線與初期純 Pull 壅塞 | 圖 4.3a–4.3c, 六節點追蹤與 $N = 10{,}000$ 成本對比 |
| P104–P106 | DHT 雜湊空間, 標準 API 與 CAN 區域切分 | 圖 4.4a–4.5b, `New` 切分 `J` 接手鍵 `K` |
| P107–P109 | Chord Finger Table $O(\log N)$ 與 Stabilize | 圖 4.6a–4.7c, `Lookup(42)` 跳躍與 `N15` 三階段加入 |
| P110–P112 | CFS 三層發布與可變資料 Paxos Quorum | 圖 4.8a–4.9, 三區塊簽署與 $q = 2$ 副本共識 |
| P113–P117 | Overlay 張力, Sybil/Eclipse 與 Web3 堆疊 | 圖 4.10–4.11c, 日蝕包圍與武器 `CID` 讀取流程 |

- 原文書 van Steen, Tanenbaum, 第 4 版: PDF P106–P109 (結構化與非結構化覆疊), P248–P250 (應用層多播), P256–P257 (Gossip), P349–P352 (DHT).
- 原始論文: Demers et al. (1987) [Epidemic Algorithms](https://www.cs.cornell.edu/courses/cs614/2004sp/papers/p1-demers.pdf); Ratnasamy et al. (2001) [CAN](https://www.gsd.inesc-id.pt/~ler/docencia/srsdI/p13-ratnasamy.pdf); Stoica et al. (2001) [Chord](https://pdos.csail.mit.edu/papers/chord%3Asigcomm01/chord_sigcomm.pdf); Dabek et al. (2001) [CFS](https://pdos.csail.mit.edu/papers/cfs%3Asosp01/cfs_sosp.pdf); Zave (2017) [Chord Formal Verification](https://www.pamelazave.com/TSE_Chord_final.pdf) ([勘誤頁](https://www.pamelazave.com/chord.html)); Douceur (2002) [The Sybil Attack](https://www.microsoft.com/en-us/research/wp-content/uploads/2002/01/IPTPS2002.pdf).
- 官方文件: IPFS [Content Identifiers](https://docs.ipfs.tech/concepts/content-addressing/), [DHT](https://docs.ipfs.tech/concepts/dht/), [Pin files](https://docs.ipfs.tech/how-to/pin-files/).

執行 `python tools/verify-coordination-p2p.py` 可核算 Push/Pull, CAN 區域切分與 Chord 路由例子.
