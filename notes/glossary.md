# 分散式系統全課程名詞大全 (Glossary of Acronyms, Concepts & Operations)

本文件依成大 Distributed Systems (Fall 2026, Prof. Hung-Chang Hsiao) 講義 P1–P270 與全十章筆記順序, 系統性整理各章的 **縮寫 (Acronyms)**, **專有名詞 (Technical Concepts)**, 以及 **操作名詞, 協定訊息, 狀態欄位與 API (Operations, Protocol Messages, States & APIs)**. 每個詞條皆對應所屬章節, 如需完整推導, 算例或反例, 可直接點擊各節標題前往對應正文.

---

## Chapter 00 — [Course Introduction](00-course-introduction.md) (P1–P17)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| Distributed System | Distributed System | 分散式系統: 多台透過網路協作的獨立機器, 對外呈現為單一協調系統. | 必須面對無全域實體時鐘, 訊息延遲與部分故障. |
| Partial Failure | Partial Failure | 部分故障: 系統中只有部分機器當機或網路斷線, 其餘節點仍繼續運作. | 與單機系統"要嘛全活要嘛全死"的最大差異. |
| Replication | Replication | 複寫: 將同一份資料或狀態保存在多台副本伺服器上以換取可用性與容錯. | 引出副本一致性的合約問題 ([Ch05](05-consistency-replication-transactions.md)). |
| Partition | Network Partition | 網路分區: 網路故障導致節點群體被切成無法互通的孤立子集. | 分區期間必須在強一致 (CP) 與高可用 (AP) 間取捨. |
| Idempotence | Idempotence | 冪等性: 同一邏輯操作重複執行多次與執行一次產生相同的最終狀態. | 面對逾時重試與排程搶佔重啟時避免重複扣款或重複入帳. |
| Timeout & Retry | Timeout and Retry | 逾時與重試: 呼叫端在限定時間內未收到回覆時重新發送請求. | 逾時無法證明對方已當機, 重試需搭配去重識別碼 (`request_id`). |

---

## Chapter 01 — [Logical Clocks, Global States & Checkpointing](01-logical-clocks-checkpointing.md) (P18–P40)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| Causality | Causality | 因果關係: 由同一程序本地事件順序與跨機訊息傳送/接收所確立的先後關係. | 無法僅靠未同步的實體時鐘判定. |
| Happens-Before ($a \to b$) | Happens-Before Relationship | 先發生關係: 滿足本地先後, $\mathrm{send}(m) \to \mathrm{recv}(m)$ 與遞移性的最小偏序關係. | 若既無 $a \to b$ 也無 $b \to a$, 兩者為並行事件 ($a \parallel b$). |
| Concurrent Events ($a \parallel b$) | Concurrent Events | 並行事件: 彼此之間沒有任何因果路徑可達的兩個事件. | 並行不代表同一實體秒數發生, 只表示因果上無先後依賴. |
| Partial Order / Total Order | Partial Order / Total Order | 偏序 / 全序: 偏序允許部分事件不可比較; 全序強制任意兩事件皆可排出唯一先後. | 替並行事件補上固定順序 (如加 process ID) 不會創造新的因果關係. |
| Monotonic Clock | Monotonic Clock | 單調時鐘: 只往前推進不因 NTP 校時倒退的本地時鐘. | 適合測量本地逾時 (Timeout), 不能跨機比較絕對時刻. |
| Lamport Logical Clock | Lamport Logical Clock | 蘭伯特邏輯時鐘: 每個程序維護單一整數計數器 $L_i$, 滿足時鐘條件 $a \to b \implies L(a) < L(b)$. | 單向蘊含! $L(a) < L(b)$ 無法反推 $a \to b$. |
| Vector Clock | Vector Clock | 向量時鐘: 每個程序維護長度為 $N$ 的整數向量 $V_i[1 \dots N]$ 紀錄已知各來源最大事件序號. | 雙向充要: $a \to b \iff V(a) < V(b)$, 可精確偵測並行衝突 (如 Dynamo). |
| Global State ($GS$) | Global State | 全域狀態: 所有程序本地狀態 ($LS_i$) 與所有通訊通道在途訊息狀態 ($SC_{ij}$) 的集合. | $GS = \{\bigcup_i LS_i, \bigcup_{i,j} SC_{ij}\}$. |
| Cut / Consistent Cut | Cut / Consistent Cut | 截面 / 一致截面: 將各程序時間軸切為過去與未來; 若接收在過去側則發送必也在過去側即為一致截面. | 不一致截面會包含"發送在未來, 接收在過去"的孤兒訊息. |
| Orphan Message | Orphan Message | 孤兒訊息: 接收事件已被快照或檢查點紀錄, 但對應發送事件卻落在快照之外或已回滾遺忘的訊息. | 一致快照與串流恢復必須嚴格杜絕孤兒訊息. |
| FIFO | First-In, First-Out | 先進先出通道: 同一傳送者往同一接收者的訊息依送出順序抵達, 不超車. | Chandy-Lamport 演算法正確記錄通道狀態的關鍵前提. |
| Distributed Snapshot | Distributed Snapshot | 分散式快照: 不暫停整個系統即可記錄一組一致全域狀態的演算法 (Chandy-Lamport). | 適合偵測死鎖, 終止與資金守恆等穩定性質 (Stable Property). |
| Stable Property | Stable Property | 穩定性質: 一旦成立就永遠維持為真的系統性質 (如死鎖, 計算終止). | 若快照中觀測到穩定性質, 代表系統此刻確實處於該狀態. |
| Checkpoint | Checkpoint | 檢查點: 程序將自身本地狀態保存至穩定儲存, 供故障後回滾回復 (Rollback Recovery). | 各自獨立隨意拍檢查點 (Uncoordinated) 易引發骨牌效應. |
| Z-Path / Z-Cycle | Zigzag Path / Zigzag Cycle | 之字路徑 / 之字循環: 跨檢查點間格傳遞的訊息依賴鏈; 若起終點回到同一檢查點形成環路即 Z-Cycle. | Netzer-Xu 定理: 一個檢查點能納入某個一致全域快照, 充要條件是它不在任何 Z-Cycle 上. |
| R-Graph | Rollback-Dependency Graph | 回滾依賴圖: 以節點表示檢查點, 有向邊表示跨機訊息依賴, 用於分析哪些檢查點組合一致. | 透過圖形剪枝找出有效的回復線. |
| Recovery Line | Recovery Line | 回復線: 所有合法一致全域檢查點組合中最靠近現在 (損失最少工作量) 的那一組邊界. | 串流系統 (如 Flink / Kafka Streams) 故障還原的理論根基. |
| Domino Effect | Domino Effect (Cascading Rollback) | 骨牌效應: 節點崩潰回滾後因存在孤兒訊息迫使上游節點連鎖回滾, 最終全體退回初始狀態. | 注意與 P31 形容 Marker 連鎖擴散的口語用法區分! |

### 操作名詞, 訊息與演算法步驟

| 操作 / 訊息 / 欄位 | 類型 | 作用與執行規則 |
| --- | --- | --- |
| `local_event` / `send(m)` / `receive(m, t)` | Lamport 更新操作 | 本地與傳送前 $L_i \leftarrow L_i + 1$; 傳送夾帶 $L_i$; 接收時 $L_i \leftarrow \max(L_i, t) + 1$. |
| `Marker` | Chandy-Lamport 控制訊息 | 首次收到 `Marker` 時立刻紀錄本地狀態 $LS_i$, 標記該入射通道為空, 對其他入射通道開始錄音, 並向所有出射通道送出 `Marker`; 已紀錄過 $LS_i$ 再收到則停止該通道錄音. |
| `LS_i` / `SC_ij` | 快照狀態變數 | 分別代表程序 $P_i$ 的本地狀態 (Local State) 與從 $P_i$ 到 $P_j$ 的通道在途訊息集合 (Channel State). |

---

## Chapter 02 — [Fault Tolerance, Paxos & Raft](02-fault-tolerance-paxos-raft.md) (P41–P62)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| Consensus | Consensus | 共識: 讓一組分散式節點針對同一個決定位置 (Instance) 選出唯一相同的合法值. | 複寫狀態機的核心基石. |
| SMR | State Machine Replication | 狀態機複寫: 多個副本從相同初態出發, 依相同共識順序套用同一串確定性指令, 維持狀態一致. | 實務常以 Multi-Paxos 或 Raft 的 Replicated Log 實現. |
| Crash / Omission / Byzantine Failure | Fault Models | 當機 / 遺漏 / 拜占庭故障: 依故障節點是直接停機, 漏收送訊息, 還是任意作惡偽造回覆來分類. | 標準 Paxos, Raft 與 ZAB 僅容忍 Crash-Recovery, 不防 Byzantine. |
| Asynchronous Model | Asynchronous Network Model | 非同步模型: 不對訊息傳遞延遲或處理器執行速度設任何已知上界. | 觀測者無法單憑 Timeout 區分"對方當機"與"對方很慢". |
| Partial Synchrony | Partial Synchrony | 部分同步: 系統在未知時間點後延遲進入穩定上界, 使逾時與選主得以收斂. | Safety 不依賴同步假設; Liveness 通常需要部分同步. |
| Safety / Liveness | Safety / Liveness | 安全性 / 活性: Safety 保證絕不做出錯誤或矛盾決定; Liveness 保證在進展條件下最終會完成決定. | 一旦違反 Safety 無法事後抹平; FLP 限制的是非同步下的確定性 Liveness. |
| FLP | Fischer-Lynch-Paterson Impossibility | FLP 不可能性定理: 完全非同步確定性系統中, 即使只有 1 台機器可能當機, 也不存在同時保證 Safety 與 Liveness 的共識演算法. | 證明透過維持雙價狀態 (Bivalent State) 延緩決定; 實務靠隨機逾時或穩定 Leader 突破. |
| Bivalent State | Bivalent State | 雙價狀態: 後續依不同排程仍有可能決定 0 或 1 的系統配置. | FLP 證明的核心結構. |
| Majority Quorum ($q$) | Majority Quorum | 多數法定人數: 固定 $N$ 位投票者中至少 $q = \lfloor N/2 \rfloor + 1$ 票. | 任意兩個多數集合必有交集 ($\lvert Q_1 \cap Q_2 \rvert > 0$), 是歷史傳承的必要 (非唯一) 條件. |
| Proposer / Acceptor / Learner | Paxos Roles | 提議者 / 接受者 / 學習者: 分別負責發起提案, 持久化投票記憶與學習選定結果. | Learner 不參與投票, 不增加 quorum 延遲, 非常適合橫向擴展唯讀副本 (P51). |
| Proposal Number / Ballot ($n$) | Proposal Number | 提案編號: 全域唯一且可全序比較的遞增編號 (常作 `(counter, proposer_id)`). | 同一編號絕不可先用於值 X 又改用於值 Y. |
| Value Adoption | Value Adoption Rule | 歷史值採用規則: Proposer 收集多數 Promise 後, 若其中有任何已接受紀錄, 必須改提 `accepted_n` 最大者對應的 `accepted_v`. | 保護已 Chosen 值不被後續更高編號提案覆寫的 Safety 核心. |
| Multi-Paxos | Multi-Paxos | 多實例 Paxos: 透過穩定領導者 (Stable Leader) 一次完成後續多個 log slots 的 Phase 1, 穩態每筆寫入只需 Phase 2 一次往返. | 換 Leader 時需重新執行 Phase 1 恢復未完成 slots. |
| Raft | Raft Consensus Algorithm | 將共識拆解為 Leader Election, Log Replication 與 Safety 的易理解共識演算法 (Ongaro & Ousterhout, 2014). | 節點角色嚴格限定於 Leader, Follower, Candidate 三態. |
| Term | Raft Term | 任期: 單調遞增的邏輯世代編號, 取代全域時鐘用來辨識過期 Leader 與舊訊息. | 節點看到更高 Term 必立即更新並退回 Follower. |
| Log Matching & Election Restriction | Raft Safety Rules | 日誌比對與選舉限制: 僅允許日誌至少與多數一樣新的 Candidate 當選, 且 Leader 只能直接提交自己 `currentTerm` 的日誌條目. | 防止舊任期未穩定條目被新 Leader 覆蓋 (Raft Figure 8 反例). |

### 操作名詞, 協定訊息與狀態欄位

| 操作 / 訊息 / 狀態 | 所屬協定 | 作用與語義界線 |
| --- | --- | --- |
| `Prepare(n)` / `Promise(n, accepted_n, accepted_v)` | Basic Paxos Phase 1 | 詢問歷史並要求 Acceptor 承諾不再接受編號小於 $n$ 的提案. |
| `Accept(n, v)` / `Accepted(n, v)` | Basic Paxos Phase 2 | 請求 Acceptor 持久接受 $(n, v)$; 單一 `Accepted` 不代表已 `Chosen`, 達多數才算 `Chosen`. |
| `Commit` / `Learn` | Paxos 通知 (講義稱 Phase 3) | 通知 Learner 該值已獲多數 `Chosen`, Learner 確認證據後才可 `Applied` 至狀態機. |
| `promised_n` / `accepted_n` / `accepted_v` | Acceptor 持久狀態 | 寫入磁碟持久化後才可回送 Promise/Accepted, 否則重啟會違背承諾. |
| `Proposed` -> `Chosen` -> `Learned` -> `Applied` | 共識生命週期狀態 | 嚴格區分: `Chosen` 是多數已接受的事實, `Learned` 是節點得知, `Applied` 是套用至狀態機. |
| `RequestVote` / `VoteGranted` | Raft 選舉 RPC | Candidate 遞增 `currentTerm`, 投自己並請求選票; 接收者須檢驗候選人日誌不落後於自己. |
| `AppendEntries` | Raft 複製與心跳 RPC | Leader 複製日誌條目 (附 `prevLogIndex`, `prevLogTerm` 做一致性檢查) 或送空條目當心跳. |
| `currentTerm` / `votedFor` / `commitIndex` / `lastApplied` | Raft 節點狀態 | `currentTerm` 與 `votedFor` 必須持久化; `commitIndex` 為已提交位置, `lastApplied` 為已套用位置. |

---

## Chapter 03 — [ZooKeeper](03-zookeeper.md) (P63–P89)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| Ensemble | ZooKeeper Ensemble | 伺服器群體: 共同維護同一棵階層式資料樹的 ZooKeeper 伺服器集合. | 通常部署奇數台投票節點 ($2f+1$); Observer 不計入投票多數. |
| Observer | Non-voting Observer | 非投票觀察者: 同步已提交更新並分擔讀取流量, 但不參與選舉與寫入 quorum 計票. | 類似 Paxos Learner 的唯讀擴展概念. |
| Wait-free | Wait-free Coordination Interface | 無等待協調介面: 核心操作間不互相加鎖阻塞, 單一 Client 卡住不阻礙其他 Client 執行基本讀寫. | 仍受網路與多數可用性限制; 應用自組的鎖仍會等待. |
| ZAB | ZooKeeper Atomic Broadcast | ZooKeeper 原子廣播協定: 由單一已啟用 Leader 排序所有寫入並維持跨世代有序前綴. | 正常路徑像 2PC 但等的是同一資料的多數副本; 換主先完成歷史同步與 `NEW_LEADER`. |
| Epoch / `zxid` | Epoch / ZooKeeper Transaction ID | 領導世代與 64-bit 交易識別碼 (高 32-bit 為 Epoch, 低 32-bit 為該世代遞增計數). | `zxid` 標記全群體更新順序, 與單一 znode 的資料 `version` 範圍不同. |
| Znode | ZooKeeper Data Node | 資料節點: 以路徑命名 (如 `/app/config`), 可同時保存小型資料並擁有子節點. | 設計給小型協調中繼資料, 非大型檔案儲存. |
| Persistent / Ephemeral / Sequential | Znode Flags | 持久節點 (斷線保留) / 暫存節點 (Session 到期自動刪除, 不能有子節點) / 循序旗標 (尾端附加單調序號). | `EPHEMERAL_SEQUENTIAL` 是實作無死鎖, 可排隊分散式鎖的黃金組合. |
| CAS | Compare-and-Set | 比較後更新: 寫入時附上預期版本號 (`expectedVersion`), 若期間已被他人修改則回傳 `BadVersion` 防止更新遺失. | 傳 `version=-1` 代表跳過版本檢查. |
| Session | ZooKeeper Session | 工作階段: 邏輯會話狀態, 可跨越多次短暫 TCP 重連; 唯獨群體判定 Session `Expired` 才清理 Ephemeral 節點. | 不可將短暫 TCP `Disconnected` 與服務端 `Expired` 混為一談. |
| Watch | Watch Notification | 監看通知: Client 讀取時順帶登記的一次性 (one-shot) 變動失效通知. | 不保證逐筆送達每個中間版本, 收到後應重讀最新狀態並重新設 Watch (3.9.4 另有 Persistent/Recursive Watch). |
| Thundering Herd | Thundering Herd Effect | 驚群效應: 所有等待鎖的 Client 都監看同一個隊首或父目錄, 釋放一次同時喚醒大批 Client 湧入搶鎖. | 解法: 每個等待者只 `exists(predecessor, watch=true)` 監看自己的直接前驅! |
| Fencing Token | Fencing Token | 圍籬權杖: 每次鎖授權配發嚴格遞增的世代編號, 由外部儲存層原子拒絕小於已見最大值的過期持有者寫入. | 解決舊持鎖者 GC 長暫停或網路隔離後發送延遲寫入的安全漏洞. |
| Client FIFO Order | Client FIFO Order | 用戶端先進先出順序: 單一 Client 的請求依發送順序生效, 且單調觀測全域更新前綴. | 本地 Follower 讀取可能稍舊, 故整體提供 Sequential Consistency 而非全系統 Linearizability. |

### 操作名詞, API 與錯誤碼

| 操作 / API / 錯誤碼 | 類型 | 作用與使用注意 |
| --- | --- | --- |
| `create(path, data, flags)` | ZooKeeper 寫入 API | 建立 Znode 並回傳實際路徑 (含循序尾碼); 若遇 `ConnectionLoss` 需靠請求 GUID 前綴查 children 確認是否已建立. |
| `delete(path, version)` | ZooKeeper 寫入 API | 依版本條件刪除指定節點. |
| `setData(path, data, version)` | ZooKeeper 寫入 API | 透過版本檢查執行 CAS 更新資料; 版本不符回傳 `BadVersion`. |
| `exists(path, watch)` | ZooKeeper 讀取 API | 檢查節點是否存在並可對"尚不存在的路徑"掛上 Watch; 鎖協議中若對前驅回傳不存在必須立刻重查不可睡眠. |
| `getData(path, watch)` | ZooKeeper 讀取 API | 讀取節點資料與 `Stat` 並設資料 Watch; 節點不存在時回傳 `NoNode` 且不會掛上 Watch. |
| `getChildren(path, watch)` | ZooKeeper 讀取 API | 列出子節點清單並監看子節點增刪 (子節點內容修改不觸發). |
| `sync(path)` | ZooKeeper 同步 API | 非同步將連線 Follower 追平 Leader 進度; 在 3.9.4 官方文件中 `sync` 本身非 quorum operation, 舊分區 Leader 下仍有讀取過舊角落情境. |
| `Proposal` / `ACK` / `Commit` / `NEW_LEADER` | ZAB 內部訊息 | 廣播階段三步驟與換 Leader 恢復同步後的啟用確認訊息. |

---

## Chapter 04 — [P2P & Gossip](04-peer-to-peer-gossip.md) (P90–P117)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| P2P | Peer-to-Peer Computing | 對等運算: 參與節點同時扮演用戶端與提供者, 分攤上傳頻寬與儲存/計算資源. | 降低單一中心伺服器頻寬瓶頸. |
| Overlay Network | Overlay Network | 覆疊網路: 應用層在既有 IP 網路之上自行維護的邏輯對等拓樸. | 一個 Logical Hop 可能跨越底層多個實體 Router Hops. |
| ESM / ALM | End System / Application-Layer Multicast | 端系統 / 應用層多播: 由對等端點複製轉送串流, 不依賴跨 ISP 路由器支援 IP Multicast. | 可能在共享實體鏈路上造成重複封包傳輸. |
| Centralized Catalog / Flooding | Unstructured P2P Lookup | 中央目錄 (如 Napster) 與鄰居泛洪 (如早期 Gnutella, 以 `TTL` 與 message ID 去重限縮範圍). | 目錄具單點依賴; 泛洪消耗大量邊且 TTL 過小會漏查. |
| TTL | Time to Live | 存活跳數: 泛洪查詢允許轉發的最大跳數, 歸零即停止轉送. | 控制網路風暴, 但同時限制可搜尋半徑. |
| Gossip / Epidemic Dissemination | Epidemic Dissemination | 流行病式傳播: 每輪節點隨機挑選少量同伴交換更新, 期望約 $O(\log N)$ 輪擴散全網. | 狀態分為已持有願分享 (`Infective`) 與未更新 (`Susceptible`). |
| Anti-Entropy / Rumor Mongering | Epidemic Modes | 反熵 (定期比對摘要補齊差異, 收斂可靠) / 謠言傳播 (只推近期新訊息, 碰壁即停可能殘留漏網節點). | 反熵是 AP 系統達成 Eventual Consistency 的基石 ([Ch05](05-consistency-replication-transactions.md)). |
| Push / Pull / Push-Pull | Gossip Exchange Modes | 推送 (持有者主動送出, 近似 $p_{i+1} \approx p_i e^{p_i - 1}$) / 拉取 (未更新者主動詢問, $p_{i+1} = p_i^2$) / 雙向交換. | 初期僅少數持有者時純 Pull 會引發大量盲目空查詢壅塞; 實務常先 Push 再 Pull (或 Push-Pull). |
| Tombstone | Deletion Tombstone | 刪除標記: 反熵同步中用來標示某鍵已被刪除的特殊紀錄, 防止舊副本把已刪資料"復活"回來. | 同樣出現在 LSM-Tree 不可變儲存中 ([Ch06](06-leveldb-hbase.md)). |
| DHT | Distributed Hash Table | 分散式雜湊表: 將鍵與節點映射到結構化幾何/環狀空間, 支援去中心化精確鍵查找 `put`/`get`. | 雜湊分散會破壞鍵值範圍局部性, 不適合 Range Scan ([Ch06](06-leveldb-hbase.md)). |
| CAN | Content-Addressable Network | 內容定址網路: 將鍵空間劃分為 $d$ 維環面座標區域 (Zone), 新節點切分現有區域接手資料. | 規則模型下平均路由 $O(d N^{1/d})$ hops, 每個節點維護 $O(d)$ 鄰居狀態. |
| Consistent Hashing / Chord | Consistent Hashing / Chord Ring | 一致雜湊環: 鍵 $k$ 由順時針第一個滿足 $n \ge k$ 的節點 `successor(k)` 負責, 節點進出僅局部移交資料. | 環繞計算需取模 $2^m$; key 的 owner 是現存節點而非虛擬 ID. |
| Finger Table | Chord Finger Table | 捷徑索引表: 節點 $n$ 第 $i$ 項紀錄 `successor((n + 2^{i-1}) mod 2^m)`, 讓每次跳躍距離折半達成 $O(\log N)$ 查找. | 表中 `start` 只是目標起點, 實際存入的是對應的現存 `successor` 節點. |
| Churn | Node Churn | 節點變動: P2P 網路中節點頻繁加入, 離開或無預警當機的動態現象. | 原始 Chord 單一加入維護流程在任意並行 churn 下有正確性邊界 (Zave 2017). |
| CFS / DHash | Cooperative File System / DHash | 合作式檔案系統與分散式區塊層: CFS 解析路徑/目錄/Inode, DHash 管區塊存取/複寫/快取, Chord 找責任節點. | 一般用戶端唯讀, 由發布者私鑰簽署 Root Block 更新; 多寫者可變資料需外加共識群體. |
| Sybil Attack / Eclipse Attack | P2P Security Attacks | 多重假身份攻擊 (單一實體偽造海量邏輯節點 ID) / 日蝕攻擊 (攻擊者包圍受害者鄰居路由表使其視野遭孤立). | 大量 Sybil ID 可協助達成 Eclipse, 但兩者非同義詞. |
| IPFS / CID / Pinning | InterPlanetary File System | 內容定址鏈下儲存網路; `CID` (Content Identifier) 以內容雜湊識別並驗證資料; `Pinning` 保護節點本地不被 GC 回收. | `CID` 驗證資料完整性, 但不等於保證永久有人在線保存 (可用性). |

### 操作名詞與維護函式

| 操作 / 函式 | 所屬系統 | 作用與觸發時機 |
| --- | --- | --- |
| `lookup(key)` / `find_successor(id)` | Chord | 透過 Finger Table 選擇最接近但不超過目標的前驅節點迭代或遞迴縮小距離, 最後回傳責任節點. |
| `join(n')` / `stabilize()` / `notify(n)` / `fix_fingers()` | Chord 環維護 | 新節點查詢後繼加入; 定期 `stabilize` 詢問後繼的前驅修正指標; `notify` 通知後繼更新前驅; `fix_fingers` 定期刷新捷徑表. |
| `Successor List` | Chord 容錯欄位 | 保存順時針多個連續後繼候選, 避免單一後繼當機導致整條環路斷裂. |

---

## Chapter 05 — [Consistency, Replication & Transactions](05-consistency-replication-transactions.md) (P118–P155)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| DSM | Distributed Shared Memory | 分散式共享記憶體: 以共同 `Read`/`Write` 抽象隱藏底層多副本訊息傳遞. | 提升程式可攜性, 但要求開發者嚴格理解一致性模型. |
| Interleaving | Operation Interleaving | 操作交錯: 多程序並行讀寫的合法時間排列, 組合數為 $(s_1+\dots+s_n)! / (s_1!\cdots s_n!)$. | 一致性模型即規定哪些交錯合法的系統合約. |
| TOB | Total Order Broadcast | 全序廣播: 若任一節點先交付 $m_1$ 再交付 $m_2$, 則群組內所有節點都必先交付 $m_1$ 再交付 $m_2$. | 規範的是交付順序 (Delivery Order), 不要求各節點實體抵達時間相同. |
| Strict Consistency | Strict Consistency | 嚴格一致性: 依絕對全域物理時間, 任何讀取必回傳最新寫入值. | 假設全域同步時鐘與零延遲, 真實分散式網路無法直接實作. |
| Linearizability | Linearizability | 線性一致性: 每個操作看似在呼叫與回覆區間內某一點原子生效, 不重疊操作維持真實時間先後. | 可實作的最強單物件強一致模型 (CP 系統如 etcd, Spanner). |
| Sequential Consistency | Sequential Consistency | 循序一致性: 放寬絕對物理時間, 要求全體同意單一全域序列且保留各程序自身 Program Order. | 允許讀到稍舊值 (如 ZooKeeper Reads), 但絕不容忍不同觀察者看到相反全域順序. |
| Causal Consistency | Causal Consistency | 因果一致性: 僅有因果相依的寫入須以相同順序觀測; 無因果關係的並行寫入可交錯不同. | 屬於偏序 (Causal Order), 比全域全序具更高擴展性. |
| PRAM / FIFO Consistency | Pipelined RAM Consistency | 管線記憶體一致性: 只保證同一處理器發出的寫入按發出順序被觀測, 不追蹤跨處理器因果鏈. | 允許不同處理器的寫入在各觀察者間任意交錯. |
| Slow Memory Consistency | Slow Memory Consistency | 慢速記憶體一致性: 只保證同一處理器對同一記憶體位址的寫入維持發出順序. | 跨不同變數 (`x` 與 `y`) 的寫入順序可不保序. |
| Weak / Release Consistency | Synchronization-based Consistency | 同步型一致性: 只在 `acquire(L)` 與 `release(L)` 同步變數界點處批次同步, 區間內允許 CPU 自由重排指令. | 減少逐筆讀寫同步開銷. |
| CAP Theorem | Consistency, Availability, Partition Tolerance | CAP 定理: 分散式儲存無法同時保證線性一致 (C), 非故障節點皆回非錯回應 (A) 與分區容忍 (P). | 網路分區不可避免, 實務在分區發生時權衡 CP 與 AP. |
| Eventual Consistency | Eventual Consistency | 最終一致性: 停止新寫入並經過足夠時間後, 所有副本最終收斂為相同狀態. | 典型 AP 選擇 (DynamoDB, Cassandra, DNS), 依賴 Anti-Entropy 與衝突解決. |
| Conflict Detection vs Resolution | Conflict Detection vs Resolution | 衝突偵測 (如 Vector Clocks 識別並行分歧) vs 衝突解決 (如 LWW 最後寫入勝出或應用合併). | 兩者為不同步驟; LWW 簡單但可能靜默丟棄並行更新. |
| ACID | Atomicity, Consistency, Isolation, Durability | 交易四大特性: 原子性 (全做或全不做), 一致性 (維護應用不變量), 隔離性 (隱藏未提交中間狀態), 持久性 (提交後永久落盤). | 針對跨多個不同資料項的邏輯單元; ACID 的 C 與 CAP 的 C 含義不同! |
| Dirty Read / Non-Repeatable Read / Lost Update | Isolation Anomalies | 髒讀 (讀到未提交中間值) / 不可重複讀 (同交易內兩次讀值不同) / 更新遺失 (並行覆蓋彼此扣款). | Isolation 與並行控制機制要防堵的三大核心異常. |
| Serializability | Serializability | 可序列化: 最高隔離標準, 並行執行結果等價於某條循序執行所有交易的順序. | 強於 Read Committed 與 Snapshot Isolation. |
| Rollback | Transaction Rollback | 回滾: 交易中止或故障時將資料庫復原至先前的有效一致狀態以履行 Atomicity. | 三大實作: Undo Log (WAL), Tentative Workspaces (OCC), Multi-Versioning (MVCC). |
| 2PL | Two-Phase Locking | 兩階段鎖定: 分成長期 (只取鎖) 與縮減期 (只放鎖), Strict 2PL 持鎖至提交/中止以保 Isolation. | 屬於並行控制 (非 2PC!); 寫多衝突高適用, 但具死鎖 (Deadlock) 風險. |
| Wait-For Graph | Wait-For Graph | 等待圖: 紀錄交易之間對資源鎖的等待依賴, 出現環路即代表循環等待死鎖. | 須透過中止犧牲者或逾時打破死鎖. |
| OCC | Optimistic Concurrency Control | 樂觀並行控制: 假設衝突稀少, 採 Working -> Validation -> Update 三階段無鎖執行. | 適合讀多衝突低; 向後驗證檢查 $\mathrm{RS}(T_v) \cap \mathrm{WS}(T_i) = \emptyset$. |
| MVCC | Multi-Version Concurrency Control | 多版本並行控制: 以時間戳維護物件多歷史版本, 讀取選取早於自身時間戳的最大已提交版本. | 讀不鎖寫, 寫不鎖讀; 代價為舊版本儲存膨脹與定期 GC 回收. |
| 2PC | Two-Phase Commit | 兩階段提交: 透過 Phase 1 準備投票與 Phase 2 全域決定, 確保跨多台伺服器的交易 Atomicity. | 與 2PL/OCC/MVCC 正交! 屬原子提交 (須全體一致 `Yes`), Coordinator 當機易引發 Blocking. |

### 操作名詞, API 與協定訊息

| 操作 / API / 訊息 | 所屬機制 | 作用與執行階段 |
| --- | --- | --- |
| `W(x, v)` / `R(x, v)` | DSM 記憶體操作 | 將值 $v$ 寫入位址 $x$ / 從位址 $x$ 讀回值 $v$. |
| `acquire(L)` / `release(L)` | Synchronization-based | 進入臨界區前拉取最新共享狀態 / 離開時推送本地累積修改. |
| `openTransaction()` / `read(T, obj)` / `write(T, obj, val)` | Transaction API | 開啟交易上下文並在交易範圍內讀寫多個資料物件. |
| `closeTransaction(T)` / `abortTransaction(T)` | Transaction API | 請求全域提交 (觸發驗證或 2PC) / 取消並執行回滾. |
| `RS(T)` / `WS(T)` | OCC 驗證集合 | Read Set (交易讀取過的物件集合) 與 Write Set (交易修改的物件集合). |
| `canCommit?` / `Yes` / `No` | 2PC Phase 1 (Prepare) | Coordinator 徵詢投票; 參與者執行本地準備 (2PL 驗鎖 / **OCC 執行 Validation Phase** / MVCC 驗時間戳) 並持久化後投票. |
| `doCommit` / `doAbort` / `ACK` | 2PC Phase 2 (Decision) | Coordinator 記錄並廣播全域決定; 參與者落實更新 (2PL 放鎖 / **OCC 執行 Update Phase** / MVCC 標記可見) 或回滾並回覆確認. |

---

## Chapter 06 — [LevelDB & HBase](06-leveldb-hbase.md) (P156–P182)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| External Memory Model | External Memory Model | 外部記憶體模型: 視 CPU 幾乎免費, 以固定大小區塊 $B$ 的磁碟 I/O 次數作為效能主導瓶頸. | 隨機 I/O 每筆 $O(1)$, 順序批次 I/O 均攤降至 $O(1/B)$. |
| WA | Write Amplification | 寫入放大: 實體磁碟寫入位元組數與應用邏輯更新位元組數的比值. | B+ Tree 更新 100 B 須覆寫 4096 B 葉頁, 頁面放大達 $40.96\times$. |
| In-Place Update | In-Place Update | 就地更新: 直接覆寫磁碟上原有的資料區塊 (B+ Tree 做法). | 讀取極快但造成大量隨機尋道與頁面寫入放大. |
| Buffer Pool | Buffer Pool | 緩衝池: B+ Tree 將根與內部節點常駐 RAM 以減少讀取磁碟 I/O. | 仍無法消除寫入密集負載下的隨機葉節點落盤. |
| LSM-Tree | Log-Structured Merge-Tree | 日誌結構合併樹: 放棄就地更新, 改以順序追加 WAL 與記憶體 MemTable, 滿額後批次順序刷寫不可變 SSTable. | 極大化寫入吞吐; 背景 Compaction 仍存在合併寫入放大. |
| WAL / `HLog` | Write-Ahead Log | 預寫日誌: 寫入記憶體前先順序追加 (`O_APPEND`) 至磁碟, 保障崩潰斷電後可重播復原 (Durability). | LevelDB 稱 WAL, HBase 經典稱 `HLog` (新版通稱 WAL). |
| Group Commit & Dual Triggers | Group Commit (Size/Time-Bound) | 群組提交與雙觸發: 透過極短窗口將多筆並行寫入合併為單次 `fsync`; 高流量靠 Size-Bound 均攤, 低流量靠 Time-Bound 控延遲. | 化解"先寫磁碟 WAL 會拖慢記憶體效能"的悖論. |
| MemTable / `MemStore` | Active & Immutable MemTable | 記憶體有序緩衝表 (以 Skip List 實作); 達容量上限 $M$ 凍結為唯讀 Immutable 交由背景刷寫. | LevelDB 稱 MemTable, HBase 稱 `MemStore`. |
| Skip List | Skip List | 跳躍表: 在有序鏈結串列上建立多層機率式快車道達成期望 $O(\log N)$ 搜尋. | 插入僅改局部指標無須全域樹旋轉, 易搭配硬體 `CAS` 實現無鎖並行讀取. |
| SSTable / `HFile` | Sorted String Table | 排序字串表: 磁碟上鍵值有序且不可變的資料檔; L0 區間重疊, L1+ 經 Compaction 後區間互不重疊. | LevelDB 稱 SSTable, HBase 稱 `HFile` (存於 HDFS). |
| MANIFEST | LevelDB MANIFEST Catalog | 檔案目錄表: 常駐 RAM 記錄每個 SSTable 的 File ID, Level 與 `[Min Key, Max Key]` 範圍. | 兩階段過濾第一關; 無法獨自化解 L0 鍵值重疊造成的 $O(K)$ 讀取危機. |
| Bloom Filter | Bloom Filter | 布隆過濾器: 常駐 RAM 的 $m$-bit 陣列配 $k$ 個雜湊函數, 以極小記憶體攔截對不存在鍵的無效磁碟讀. | **嚴格無偽陰性 (False Negative 不可能)**; 允許偽陽性 (只多一次無效 Disk I/O, 不影響正確性). |
| Compaction / K-Way Merge | Compaction & Min-Heap Merge | 背景壓縮合併: 用大小為 $K$ 的 Min-Heap 以 $O(\log K)$ 歸併重疊 SSTable, 輸出不重疊檔案並清除舊版與 Tombstone. | 維持讀取效能與回收磁碟空間. |
| RUM Conjecture | Read, Update, Memory Conjecture | 三難猜想: 無法同時最小化讀取 (R), 更新 (U) 與記憶體 (M) 開銷. | B+ Tree 優化 R; LSM-Tree 優化 U 並以額外 M (Bloom Filter, Block Cache) 補償 R. |
| Wide-Column Model | Multi-Dimensional Sorted Map | 寬欄資料模型: `(Row Key, CF:Qualifier, Timestamp) -> Value`, 無固定綱要, 稀疏 (`NULL` 零空間) 且內建多版本. | Apache HBase 核心資料模型. |
| Region / RegionServer / HMaster | HBase Cluster Roles | Region 為依 Row Key 字典序切分的連續區間 (Range Partitioning); 每 Region 由單一 RegionServer 獨佔; HMaster 管分配與平衡. | 保留範圍掃描局部性; 獨佔 RegionServer 讓 HBase 具備單列線性一致性 (並刻意放棄跨列 2PC). |
| `.META.` (`hbase:meta`) | HBase Routing Catalog | 階層式路由系統表, Row Key 依 `[TableName],[StartKey],[RegionID]` 排序, 對應 Region 邊界至 RegionServer IP. | **絕不追蹤個別 HFile**; 用戶端重度快取於本地 RAM 直連讀寫, 遇搬遷或故障才觸發 Stale Cache Recovery. |

### 操作名詞, 系統呼叫與指令

| 操作 / 呼叫 / 機制 | 類型 | 作用與觸發時機 |
| --- | --- | --- |
| `O_APPEND` / `fsync` | 作業系統 I/O 呼叫 | `O_APPEND` 確保順序追加至 WAL 尾端; `fsync` 強制將核心緩衝刷入實體磁碟, 是真正的效能瓶頸. |
| `CAS(addr, expected, new)` | CPU 硬體原子指令 | Compare-And-Swap, 用於 Skip List 無鎖指標切換; 若被他執行緒先改動則失敗重試. |
| `Flush` / `Compaction` | LSM 背景維護操作 | Flush 將 Immutable MemTable 順序寫成 L0 SSTable; Compaction 將多層重疊檔案歸併整理. |
| `Pop Min` / `Fetch Next` | Min-Heap K-Way Merge 操作 | 彈出全域最小鍵寫入輸出檔, 並從對應輸入緩衝區補入下一個元素進堆. |
| `NotServingRegionException` / Stale Cache Recovery | HBase 路由恢復流程 | Region 搬遷或當機時用戶端直連失敗, 作廢過時本地 `.META.` 快取並重查 `.META.` (必要時重查 ZooKeeper) 後重試. |

---

## Chapter 07 — [HDFS, MapReduce, YARN & Spark](07-hdfs-mapreduce-yarn-spark.md) (P183–P210)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| HDD Seek / Rotation / Bandwidth | Disk Performance Factors | 尋道時間 ($O(10^{-3})$ 秒), 旋轉延遲與順序頻寬 (~100 MB/s). | 隨機 I/O 耗盡機械時間, 迫使大數據系統全部偏向大塊順序掃描. |
| UFS Inode / FCB | Unix File System Inode / File Control Block | 檔案索引節點, 保存中繼資料與直接, 單/雙/三層間接指標, 最多三層間接可達 TB 檔案. | 避免 Contiguous 的外部碎裂與 FAT 的 $O(N)$ 隨機存取. |
| HDFS | Hadoop Distributed File System | 建於宿主 OS 之上的使用者空間分散式檔案系統, 專為 GB/TB 級大檔串流讀寫設計. | 控制面 (NameNode) 與資料面 (DataNodes) 分離. |
| NameNode / DataNode | HDFS Roles | NameNode 將全量目錄樹與區塊映射常駐實體 RAM; DataNode 存實體區塊並定期送 Heartbeat 與 Block Reports. | 預設複製因子 3: 本地節點 + 遠端機架 + 同遠端機架另一節點 (兼顧機架容錯與省跨機架流量). |
| Data Pipelining | HDFS Write Pipelining | 資料管線寫入: Client 寫給第一台 DataNode, 再鏈式串流轉發至第二, 第三台副本. | 避免 Client 出口頻寬成為瓶頸. |
| Small File Problem | NameNode Memory Bottleneck | 小檔案問題: NameNode 全量中繼資料常駐 RAM 且無 demand paging, 每物件約 150 B, 海量小檔會撐爆記憶體. | 解法: 上傳前合併為 Parquet, ORC, SequenceFile 或 HAR 大檔. |
| MapReduce | MapReduce Framework | Master-Slave 批次平行框架, 隱藏共享記憶體鎖與訊息傳遞容錯細節. | 中間結果落盤保證簡單容錯, 但拖垮迭代式機器學習演算法. |
| Data Locality | Data Locality | 資料局部性 (移動計算而非移動資料): 將 Map Task 優先派往輸入 HDFS Block 所在的同一台節點執行. | 大幅減少跨網路讀取輸入資料的流量. |
| JobTracker / TaskTracker | Classic Hadoop 1.0 Roles | Hadoop 1.0 的單體主控與節點代理; JobTracker 同時管全域資源排程與所有任務監控. | 成為單體擴展瓶頸且叢集被綁死在單一 MapReduce 模型. |
| Combiner / Partitioner | Mapper-Side Components | Combiner 於本地預聚合省頻寬 (須滿足結合律與交換律, 如平均不可直接當 Combiner); Partitioner 以 `hash(key) mod R` 分派 Reducer. | Mapper 中間輸出寫在 Local File System, 不寫 HDFS. |
| YARN | Yet Another Resource Negotiator | 叢集資源管理層: 將 JobTracker 解耦為全域 ResourceManager (RM), 節點 NodeManager (NM) 與每應用專屬 ApplicationMaster (AM). | 讓 MapReduce, Spark, Flink 等多框架在 Containers 中共享叢集與 HDFS. |
| HCS / HFS | Capacity / Fair Scheduler | 容量排程器 (階層組織佇列, 借用閒置, 基本不搶佔) / 公平排程器 (動態均分, 支援 Preemption 搶佔). | Fair Scheduler 的 Preemption 要求被強殺重啟的任務具備冪等性 (Idempotence). |
| DRF | Dominant Resource Fairness | 主導資源公平: 針對多維異質資源 (CPU, RAM), 平衡所有競爭使用者的最大單維佔比 (Dominant Share). | 避免單維公平在異質負載下浪費另一維資源. |
| Hazard Rate $r(t)$ / DFR | Hazard Rate / Decreasing Failure Rate | 風險率 $r(t) = f(t) / \bar{F}(t)$; 指數分佈 $r(t)=\lambda$ 無記憶 (搬移無收益); Pareto 重尾 $r(t)=\alpha/t$ 具 DFR (跑越久剩越久, 值得搬移). | 統計排程決策是否搬移老舊任務的理論依據. |
| Spark / RDD | Resilient Distributed Dataset | 彈性分散式資料集: 不可變, 分區化的分散式記憶體物件集合, 支援靈活 DAG 運算. | 克服 MapReduce 步驟間強制落盤瓶頸, 加速迭代式分析. |
| Lazy Execution | Lazy Evaluation | 惰性求值: Transformations 只登記血緣不立刻運算, 直到遇見 Action 才編譯 DAG 執行. | 讓引擎能管線化融合相鄰操作並避免多餘中間資料. |
| Lineage Graph | RDD Lineage | 血緣圖: 記錄不可變 RDD 從穩定儲存出發的確定性轉換序列, 故障時僅重算遺失分區而不必預先複製 RAM 副本. | 記憶體計算核心容錯機制. |
| Narrow vs Wide Dependencies | Partition Dependencies | 窄相依 (1 對 1 如 `map`/`filter`, 單機管線且單分區重算成本低) / 寬相依 (多對多如 `groupByKey`, 跨網 Shuffle 並切分 DAG Stages). | 長血緣或寬相依邊界可搭配 Shuffle 檔留存與 `checkpoint()` 截斷重算鏈. |
| Driver / Executor | Spark Runtime Roles | Driver 跑 `SparkContext`, `DAGScheduler` 與 `TaskScheduler`; Executor 跑在 YARN Container 內執行 Tasks 與快取 RDD. | Driver 向 HDFS 查區塊位置爭取 Data Locality. |

### 操作名詞與 API

| 操作 / API | 所屬系統 | 作用與觸發特性 |
| --- | --- | --- |
| `open`, `creat`, `close`, `read`, `write`, `lseek`, `stat`, `unlink` | HDFS Client API | 類 POSIX 檔案操作介面 (HDFS 偏向一次寫入多次串流讀, 不支援任意隨機覆寫). |
| `map(k, v)` / `reduce(k, values)` / `emit(k, v)` | MapReduce API | 使用者撰寫的映射與歸約函式; 中間歷經 Shuffle (Pull), Sort 與 Reduce. |
| `textFile()`, `filter()`, `map()`, `groupByKey()` | Spark Transformations | **惰性轉換**, 僅擴展 RDD Lineage DAG, 不立刻觸發執行. |
| `cache()` / `persist()` / `checkpoint()` | Spark 最佳化與截斷 API | `cache()` 提示將重用 RDD 留駐 RAM; `checkpoint()` 落盤截斷過長血緣鏈. |
| `count()`, `collect()` | Spark Actions | **觸發動作**, 驅動 `DAGScheduler` 切分 Stages 並派發任務至 Executors 執行. |

---

## Chapter 08 — [Kafka & Stream Processing](08-kafka-stream-processing.md) (P211–P238)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| Batch vs Stream Processing | Batch vs Stream Paradigm | 批次處理 (有限靜態檔案, 小時至天級) vs 串流處理 (無限無界連續事件流, 毫秒至秒級). | 即時詐欺偵測與遙測需要串流典範. |
| Pub/Sub | Publish / Subscribe Model | 發布/訂閱模型: 透過中介 Event Broker 實現生產者與消費者的匿名解耦與流量削峰緩衝. | 取代同步緊耦合的 Request/Response. |
| Broker / Topic / Partition / Offset | Kafka Core Concepts | Broker 為叢集伺服器; Topic 為邏輯事件流; Partition 為不可變順序追加日誌與平行度單位; Offset 為單分區內遞增序號. | **只保證單一 Partition 內全序 (局部 TOB)**, 刻意放棄跨 Partition 全序以換取極致水平擴展. |
| ISR | In-Sync Replicas | 同步副本集合: 與 Partition Leader 保持緊密同步的副本群體 (含 Leader 本身). | 落後過久的 Follower 會暫移出 ISR 以免拖垮延遲. |
| KRaft | Kafka Raft | Kafka 內建基於 Raft 的控制面中繼資料共識協定, 取代外部 ZooKeeper 依賴. | 負責 Broker 存活與 Partition Leader 選舉追蹤. |
| Consumer Group | Consumer Group | 消費者群組: 同組內消費者平分一個 Topic 的 Partitions 達成負載均衡; 不同群組各自獨立完整消費. | **鐵律**: 同群組內單一 Partition 同一時間最多僅能被 1 位 Consumer 讀取, 超出分區數的消費者必閒置. |
| OS Page Cache | Operating System Page Cache | 作業系統頁快取: Kafka 直接仰賴 Linux 核心快取熱日誌而非 JVM Heap. | 避開 Java 物件膨脹與 GC 長停頓, 且 Broker 重啟時快取仍溫熱. |
| Zero-Copy / DMA | Zero-Copy (`sendfile`) & Direct Memory Access | 零拷貝傳輸: 核心直接透過 Scatter-Gather DMA 從 Page Cache 送資料至網卡 (NIC), 徹底繞過 JVM User Space. | 消除 2 次 CPU 拷貝並將上下文切換從 4 次降至 2 次; 軟體 TLS 加密或格式轉換會破壞完整零拷貝. |
| Processor Topology (DAG) | Kafka Streams Topology | 處理器拓撲: 串連 Source, Stream 與 Sink Processors 的有向無環計算圖. | 底層由標準 Consumer 與 Producer 驅動. |
| DSL / `KStream` / `KTable` | Kafka Streams DSL Abstractions | 高階聲明式語言: `KStream` 代表無界個別事件插入流; `KTable` 代表每個 Key 保留最新狀態的變更日誌表. | 講義原例: `user-clicks` (`KStream`) 經 `groupByKey().count()` 轉為累計點擊 (`KTable`). |
| Local State Store (RocksDB) | Embedded State Store | 嵌入式本地狀態儲存 (預設 RocksDB, LSM-Tree 架構), 讓有狀態算子享有本機微秒級讀寫延遲. | 單機崩潰時本機 State Store 會遺失, 須由 Changelog Topic 還原. |
| Changelog Topic | Log-Compacted Changelog Topic | 狀態變更備份主題: 同步紀錄 Local State Store 的每次異動並啟用 Log Compaction 保留各 Key 最新值. | 故障或 Rebalance 時, 新實例只需重播 Changelog 重建狀態並從提交的輸入 Offset 續跑, 免重算歷史全量輸入. |
| Standby Replicas / EOS | Standby Replicas / Exactly-Once Semantics | 備援實例平時持續尾隨消費 Changelog 維持熱狀態加快切換; EOS 透過 Kafka 交易綁定輸出, Changelog 與 Offset 原子提交. | 有狀態串流的進階高可用與一致性強化. |
| Kafka Connect | Source / Sink Connectors | 標準化外部系統整合框架: Source Connectors 匯入資料至 Kafka; Sink Connectors 匯出串流至外部儲存. | 避免各團隊重複撰寫客製化搬運腳本. |

### 操作名詞, 設定與 API

| 操作 / 設定 / API | 類型 | 作用與語義 |
| --- | --- | --- |
| `acks = 0` / `acks = 1` / `acks = all` (`-1`) | Producer 確認層級 | `0` 發後不理; `1` 等 Leader 本地寫入 (Leader 尚未複製即當機仍會掉資料); `all` 等當前 ISR 確認. |
| `min.insync.replicas` | Broker 安全參數 | 搭配 `acks = all` 防止 ISR 縮減成僅剩單一 Leader 時退化為無備援寫入. |
| `ProducerRecord(topic, key, value)` / `Future<RecordMetadata>` | Producer API | 封裝事件並以 Key 雜湊確保同鍵進同分區保序; 非同步傳送換取高吞吐. |
| `poll()` | Consumer API | 拉取式消費迴圈, 讓消費者依自身處理速率拉取批次並管理 Offset 提交與 Rebalance. |
| `sendfile()` / `FileChannel.transferTo()` | Zero-Copy 系統呼叫 | Linux 核心零拷貝原語與其 Java NIO 對應介面, 跳過使用者空間將 Page Cache 透過 Descriptor/DMA 直送 NIC. |
| `StreamsBuilder` / `stream()` / `groupByKey().count()` | Kafka Streams DSL | 編譯宣告式串流轉換為可執行 Processor Topology DAG. |

---

## Chapter 09 — [Blockchain Foundations](09-blockchain-foundations.md) (P239–P270)

### 縮寫與專有名詞

| 名詞 / 縮寫 | 英文全名 | 中文名稱與核心解釋 | 關鍵邊界與關聯 |
| --- | --- | --- | --- |
| Distributed Ledger | Distributed Ledger | 去中心化分散式帳本: 在無中央清算機構 (Clearing House) 的互不信任網路中, 由多方共同驗證維護的不可變交易紀錄. | Read 免費直查; Write 須經五域全路徑. |
| ECC / ECDSA | Elliptic Curve Cryptography / Digital Signature Algorithm | 橢圓曲線密碼學與數位簽章演算法; 256-bit ECC 安全性相當於 3072-bit RSA, 大幅縮減鏈上空間. | 私鑰永不離開使用者本地裝置; 公鑰供全球節點獨立驗簽. |
| ABI | Application Binary Interface | 應用二進位介面: 前端 DApp 呼叫鏈上智能合約自訂函式所需的編解碼規格. | 搭配 `ethers.js` 等 Web3 SDK 使用. |
| Light / Full / Miner Node | Blockchain Node Taxonomy | 輕節點 (僅存 Block Headers 與 Merkle Roots) / 全節點 (存完整帳本並在 VM 重演驗證) / 礦工驗證者 (全節點外加參與共識出塊). | 輕節點仰賴 Merkle Proof 驗證交易存在. |
| Mempool | Memory Pool | 記憶體池: 各節點 RAM 中存放已通過簽章驗證, 等待打包進區塊的未確認交易等待室. | 因網路延遲, 不同礦工的 Mempool 交易順序可能不同. |
| Gas Fee & Block Reward | Economic Incentives | 交易發起者支付的運算手續費 (礦工優先打包高費交易) 與出塊勝出者獲得的新鑄區塊獎勵. | 同時防止智能合約無限迴圈 DoS 攻擊. |
| PoW / Nonce | Proof-of-Work / Number used ONCE | 工作量證明: 礦工不斷嘗試調整 Nonce 使區塊標頭雜湊小於難度目標 (前導零). | 非對稱難度: 挖掘極難 (海量猜測), 驗證極快 (1 次雜湊). |
| PoS / Slashing | Proof-of-Stake / Slashing | 權益證明: 依質押資本選出驗證者 (Ethereum 2022 切換後省電約 99.95%); 作惡雙簽將遭 Slashing 沒收銷毀質押資產. | 提供比 PoW 更可預測出塊時間與更快 Finality. |
| Merkle Tree / Merkle Proof | Merkle Tree / SPV Inclusion Proof | 將區塊內交易兩兩雜湊壓縮為標頭中的單一 Merkle Root; 輕節點僅憑 $O(\log N)$ 個兄弟雜湊即可驗證特定交易包含性. | 任何交易改動 1 bit 都會連鎖改變 Root 與後續所有 Block Hash. |
| Fork / Orphaned Chain | Temporary Fork / Stale Chain | 暫時分叉: 網路延遲或分區期間多方同時合法出塊形成平行分支; 落敗分支成為孤鏈 (Orphaned Chain) 被棄置. | 落敗孤鏈中未出現在勝出鏈的合法交易會退回 Mempool 等待重新打包, 不會蒸發. |
| Longest Chain Rule | Longest Chain Rule (Most Cumulative PoW) | 最長鏈原則: 網路癒合後誠實節點切換至累積工作量最大的有效鏈, 恢復最終一致性 (AP 傾向). | PoW 提供機率性最終性 (Probabilistic Finality), 需等數個確認並仰賴無 51% 算力攻擊假設. |
| Block Height / Headers-First Sync | Block Height Watermark / Headers-First Sync | 區塊高度充當同步水位線 (類比 Kafka High Watermark); 標頭優先同步先循序載 80 B Headers 鎖定最長鏈, 再向多 Peer 平行載 1 至 4 MB 交易主體. | 徹底消除串行下載大區塊的網路瓶頸. |
| Smart Contract / Digital Escrow | Smart Contract / Digital Vault | 部署於帳本上的自動執行規則程式碼 ("Code is Law"), 資金實體鎖定於合約位址消除中心仲介. | 一次性 Deploy 獲永久位址, 往後由外部交易反覆 Trigger 並由全球所有全節點在沙盒 VM 各自執行. |
| Reactive Nature (No Cron Jobs) | Passive / Reactive Execution | 被動觸發特性: 區塊鏈沒有內建定時器或背景排程, 合約到期不會自動醒來, 必須由外部參與者付費發交易 ("The Poke") 喚醒. | 喚醒後 VM 讀取當下共識 `Block Timestamp` 驗證期限條件. |
| Deterministic Execution / Oracle | Deterministic VM & Oracle | 確定性執行: 相同輸入在地球上每台全節點必算出完全一致的狀態轉換, 嚴禁直接讀本機時鐘或呼叫外部 HTTP API. | 外部世界資料須由 Oracle 以鏈上交易寫入區塊成為共同確定輸入. |
| Ledger vs World State | Phase 4 History vs Phase 5 Snapshot | Ledger 為不可變追加的歷史區塊收據簿 (Flat `.blk` 檔); World State 為可變當前餘額與合約狀態快照 (LevelDB/RocksDB). | 兩者邏輯分離; 從創世區塊重演 Ledger 可完整重建 World State. |
| Public / Private / Consortium Chain | Blockchain Classifications | 公鏈 (Permissionless: Bitcoin, Ethereum) / 私鏈 (Permissioned: 內部 Fabric) / 聯盟鏈 (Federated: R3 Corda, Quorum). | 在去中心化程度與吞吐效能間取捨. |

### 操作名詞與開發 API

| 操作 / API / 欄位 | 類型 | 作用與使用注意 |
| --- | --- | --- |
| `provider.getBalance(addr)` | `ethers.js` Read API | 直接向 RPC 節點查詢公開帳戶餘額, 免費且免簽章. |
| `wallet.sendTransaction(...)` / `tx.wait()` | `ethers.js` Write API | 本地雜湊與 ECDSA 簽章後廣播進 Mempool, `tx.wait()` 阻塞等待交易被打包進區塊. |
| `Block Timestamp` | 區塊標頭共識欄位 | 智能合約用來判斷截止日期 (如 `CurrentTime > Deadline`) 的唯一確定性時間來源. |
| `Deploy` / `Trigger` ("The Poke") / `Execute` | Smart Contract 生命週期操作 | 一次性部署上鏈 -> 外部付費交易喚醒 -> 全球全節點沙盒 VM 獨立確定性重演. |

---

## 附錄: 全課程高頻易混淆名詞快速對照

| 易混淆組別 | 前者核心定位 | 後者核心定位 |
| --- | --- | --- |
| **Replication** vs **Transaction** | 單一資料項的多份副本一致性 (評估標準: 一致性模型). | 跨多個不同資料項的邏輯單元完整性 (評估標準: ACID). |
| **CAP Consistency** vs **ACID Consistency** | 多副本讀取新鮮度 (Linearizability, 網路分區下是否讀到舊值). | 應用層業務不變量約束 (如轉帳總額守恆, 單機 DB 也須遵守). |
| **Strict** vs **Linearizability** vs **Sequential** | Strict 假設絕對全域物理時鐘; Linearizability 保留不重疊真實時間偏序. | Sequential 放寬絕對時間, 但要求全體同意單一全域序列 + 保留各程序 Program Order. |
| **Causal Order** vs **Total Order** | 偏序: 僅鎖定因果相依事件先後, 並行事件可不同步交錯. | 全序: 強制全系統對所有事件 (含並行事件) 決定唯一順序. |
| **Conflict Detection** vs **Conflict Resolution** | 識別兩版本是否為並行寫入分歧 (如 Vector Clocks). | 決定分歧發生後如何合成最終值 (如 LWW 或應用層聯集合併). |
| **2PL** vs **2PC** | 兩階段**鎖定**: 並行控制協定, 保護 **Isolation** (成長期取鎖, 縮減期放鎖). | 兩階段**提交**: 跨節點原子提交協定, 保護 **Atomicity** (Prepare 投票, Commit 決定). |
| **Consensus (Paxos/Raft/ZAB)** vs **Atomic Commitment (2PC)** | 同一份資料的多數副本 (Quorum) 選值, 可容忍少數節點當機. | 不同資料分片的參與者須全體一致 `Yes`, Coordinator 故障會造成 Blocking. |
| **Domino Effect (P31)** vs **Domino Effect (P40)** | 講義 P31 口語比喻 Chandy-Lamport Marker 沿通道連鎖傳開. | 講義 P40 正式故障現象: 非協調檢查點因孤兒訊息引發連鎖回滾退回起點. |
| **Sybil Attack** vs **Eclipse Attack** | 單一攻擊者偽造大量假邏輯節點身分破壞獨立容錯假設. | 攻擊者佔據受害者所有鄰居/路由視野使其與誠實網路隔絕. |
| **Bloom Filter False Positive** vs **False Negative** | 偽陽性: 未插入鍵碰巧撞滿 `1`, 只多做一次無效 Disk I/O, 不影響正確性. | 偽陰性: 標準 Bloom Filter **嚴格不可能發生** (位元只從 `0` 變 `1` 且 SSTable 不可變). |
| **Spark Narrow** vs **Wide Dependency** | 1 對 1 分區對應 (`map`/`filter`), 單機管線且單分區重算極快. | 多對多跨網 Shuffle (`groupByKey`), 切分 DAG Stages 且上游重算成本高. |
| **KStream** vs **KTable** / **Ledger** vs **World State** | `KStream` 與 Ledger 皆為不可變追加事件/交易歷史流. | `KTable` 與 World State 皆為依 Key 維護當前最新值的可變狀態快照. |
