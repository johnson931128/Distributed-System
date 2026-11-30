# Chapter 09 — 區塊鏈基礎與去中心化帳本 (Blockchain Foundations & Decentralized Ledgers)

## 1. 上帝視角: 為什麼需要去中心化帳本與五域讀寫工作流

前八章介紹的所有分散式系統 — Paxos/Raft, ZooKeeper, HBase, HDFS, Spark 與 Kafka — 都運作在單一企業或受信任的機房邊界內: 節點可能當機或斷線 (Crash-Recovery 模型), 但不會惡意偽造紀錄或竄改歷史. 而在傳統金融體系裡, 多家銀行之間彼此不完全信任, 必須依賴一家 **中央清算機構 (Clearing House)** 充當單一權威記帳 (成大講義 P239–P241). 如果我們想在彼此互不信任的全球開放網路中消除單一仲介, 同時讓任何人都能驗證帳本沒有被動手腳, **區塊鏈 (Blockchain)** 便將密碼學, P2P 傳播, 共識機制, 不可變帳本與確定性虛擬機組合成一套去中心化基礎設施.

### 1.1 從使用者視角看讀寫非對稱工作流

與其零散背誦區塊鏈名詞, 講義 P240–P243 採用"上帝視角 (God's Eye View)", 順著一筆操作從使用者筆電走到全球帳本的完整生命週期, 將整個系統拆解為五個領域:

- **讀取路徑 (Read Path — 免費且直接)**: 應用程式直接向 RPC Node / Full Node 查詢本地已同步的鏈上狀態 (例如查詢帳戶餘額). 讀取 **不需要私鑰簽章, 不消耗 Gas, 也不需觸發全域共識**.
- **寫入路徑 (Write Path — 必須完整穿越五域)**: 凡是要修改全球共享狀態的操作 (例如轉帳或呼叫合約), 必須依序經過 **1. User Domain** (離線私鑰簽章) -> **2. Network Domain** (P2P Gossip 傳播進 Mempool) -> **3. Miner Domain** (PoW/PoS 共識競爭出塊) -> **4. Storage Domain** (串接區塊與 Merkle Tree 持久化) -> **5. Execution Domain** (所有節點在沙盒 VM 確定性執行合約更新 World State).

![區塊鏈上帝視角五域架構與讀寫工作流 (成大講義 P242)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-blockchain-godseye.png)

圖 9.1 - 區塊鏈五域系統架構: 藍線 Read 直接查詢網路狀態免簽章; 紅線 Write 須完整經歷離線簽章, P2P Gossip, 共識, 儲存與 VM 執行 (成大講義 P242).

| 工作流領域 | 對應軟體堆疊層 | 核心技術與元件 (成大講義 P243) |
| --- | --- | --- |
| 1. User Domain | Application Layer / Data Layer (Crypto) | Wallets, DApps, `ethers.js`, 本地私鑰管理, ECC, ECDSA, SHA-256 |
| 2. Network Domain | Network Layer | P2P 覆疊網路, Gossip 傳播, Mempool, RPC Gateways, TLS |
| 3. Miner Domain | Consensus Layer | PoW, PoS, PBFT, Raft |
| 4. Storage Domain | Data Layer (Ledger) | Append-only 區塊鏈, Merkle / Merkle Patricia Trees, UTXO vs Account 模型 |
| 5. Execution Domain | Control Layer | Smart Contracts, 沙盒虛擬機 (EVM, NeoVM), 鏈上狀態模型 |

## 2. Phase 1 與 Phase 2: 密碼學身分, 節點分類與 Mempool 激勵

### 2.1 User Domain: ECC 簽章與 Read/Write 開發實務

在沒有帳號密碼管理員的公鏈上, 使用者如何證明 "這筆 1 ETH 轉帳真的是帳戶本人授權, 而不是駭客偽造的"? 答案是在離線裝置上利用 **橢圓曲線密碼學 (Elliptic Curve Cryptography, ECC)** 建立身分 (P244–P245): 隨機產生一個龐大數字作為 **私鑰 (Private Key)**, 透過橢圓曲線單向數學運算導出 **公鑰 (Public Key)** 與公開的錢包位址. 相較傳統 RSA 需要 $3072$-bit 金鑰才能提供的安全等級, ECC 僅需 $256$-bit 金鑰就能達到同等防護, 大幅縮減每筆交易在全網複製的資料體積.

寫入交易的完整數位簽章與驗證流程如下 (P245):
1. **本地端簽章 (User Domain)**: 錢包對交易內容計算雜湊摘要 (Message Digest), 使用 **使用者 A 的私鑰 (永不離開本地裝置)** 以 ECDSA 簽出數位簽章, 將"交易原文 + 數位簽章"廣播進網路.
2. **驗證端驗簽 (Miner / Full Node)**: 收到廣播的節點一方面自行對收到的交易原文重算雜湊摘要, 另一方面用公開的 **A 的公鑰** 驗證簽章是否對應同一份摘要; 只要交易金額或收款地址中途被篡改一個字元, 雜湊摘要立刻不符, 交易隨即遭到拒收.

![ECDSA 交易數位簽章與礦工驗簽流程 (成大講義 P245)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-ecdsa-signature.png)

圖 9.2 - 寫入交易的 ECDSA 簽驗流程: 使用者本地以私鑰簽署摘要後廣播, 礦工與全節點以公鑰核對重算摘要是否相符 (成大講義 P245).

講義 P246–P247 以 `ethers.js` 具體展示開發者眼中的讀寫差異: `provider.getBalance(wallet.address)` 直接向 RPC 節點發送公開查詢, 免費且即時回傳; 反之 `wallet.sendTransaction({ to, value })` 在底層自動完成建立交易, 雜湊, 私鑰 ECDSA 簽章與廣播進 Mempool, 接著透過 `await tx.wait()` 暫停等待礦工把交易打包進區塊. 實務 DApp 還會使用 **ABI (Application Binary Interface)** 呼叫智能合約自訂函式 (如 `contract.mintNFT(...)`), 用 **WebSocket** 訂閱鏈上事件推播取代輪詢, 以及利用 **鏈下訊息簽章 (Off-chain Message Signing)** 證明身分登入網站 (不廣播上鏈, 故完全不耗 Gas).

### 2.2 Network Domain: 三類節點分工, Gossip, Mempool 與 Gas 誘因

參與區塊鏈網路的機器硬體能力不同, 講義 P248 依其執行的階段將節點分為三類:

| 節點類型 | 執行的工作流階段 | 儲存內容與角色定位 |
| --- | --- | --- |
| **輕節點 (Light Node)** (如手機/瀏覽器錢包) | Phase 1 (簽章), Phase 2 (網路), Phase 4 (僅標頭) | 只下載極輕量的 Block Headers (含 Merkle Roots), 仰賴全節點提供 Merkle Proof 驗證交易 |
| **全節點 (Full Node)** (如 RPC Gateways) | Phase 2 (網路), Phase 4 (完整帳本), Phase 5 (VM 執行) | 下載完整帳本並於本地 VM 獨立重演每筆合約與交易以自行驗證所有共識規則 |
| **礦工/驗證者 (Miner / Validator Node)** | Phase 2, **Phase 3 (共識)**, Phase 4, Phase 5 | 具備全節點的全部功能, 外加投入算力 (PoW) 或質押資金 (PoS) 競爭出塊權 |

![Light Node, Full Node 與 Miner Node 三類節點分工 (成大講義 P248)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-node-taxonomy.png)

圖 9.3 - 節點分類與負責階段: 輕節點僅存標頭, 全節點保存完整帳本並重演 VM, 礦工額外參與 Phase 3 共識出塊 (成大講義 P248).

已簽章的交易透過 [Chapter 04](04-peer-to-peer-gossip.md) 的 P2P Gossip 呈指數擴散至各節點, 通過簽章驗證後進入各節點 RAM 裡的等待室 — **記憶體池 (Mempool)** (P249–P250). 因為網路延遲各異, 同一筆交易抵達不同礦工 Mempool 的先後順序可能完全不同! 那礦工為什麼願意花費電費幫陌生人把交易寫進帳本? 靠的是經濟激勵: 使用者替交易附上 **Gas Fee**, 礦工優先挑選 Gas 費較高的交易打包進候選區塊; 一旦成功解出共識謎題出塊, 該礦工即可領取區塊內所有交易的 **Gas Fees 加上系統新鑄造的區塊獎勵 (Block Reward)**.

## 3. Phase 3 與 Phase 4: PoW 共識, 儲存剖析與分叉最長鏈原則

### 3.1 多重寫入者問題, PoW Nonce 與 PoS 產業演進

在 ZooKeeper ([Chapter 03](03-zookeeper.md)) 或 Kafka ([Chapter 08](08-kafka-stream-processing.md)) 中, 同一時間只有一台固定 Leader 負責排序寫入. 但在開放無須許可的公鏈裡, 任何匿名礦工都可以嘗試打包 Mempool 裡的交易寫入全域帳本, 這就是 **多重寫入者問題 (Multiple Writers Problem)** — 系統等同於每產生一個新區塊都要進行一次去中心化選主 (P251–P252).

**工作量證明 (Proof-of-Work, PoW, Nakamoto 2008)** 用一道密碼學謎題決定下一個出塊權歸誰: 區塊標頭內的前一區塊雜湊 (`HashPrev`) 與本次交易清單的 Merkle Root 都已固定, 礦工只能不斷更換一個稱為 **Nonce (Number used ONCE)** 的整數並重算 SHA-256, 直到輸出雜湊值小於難度目標 (亦即開頭出現指定數量的前導零):

$$
\mathrm{Hash}(\text{BlockHeader} \parallel \text{Nonce}) < \text{Target}
$$

對照講義 P252 的簡化目標 (要求雜湊輸出以 `"00"` 開頭):
- 嘗試 `Nonce = 1` ->`8b1a9953c461...` (失敗, 遞增 Nonce).
- 嘗試 `Nonce = 2` ->`f42c13d9a102...` (失敗, 遞增 Nonce).
- 持續暴力嘗試直到 `Nonce = 42` ->`00a1b839c314...` (**成功出塊!**).

![Proof-of-Work Nonce 暴力猜測與目標前導零範例 (成大講義 P252)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-pow-nonce.png)

圖 9.4 - PoW Nonce 謎題範例: 固定標頭下不斷遞增 Nonce, 直到 Nonce $= 42$ 命中前導 `"00"` 目標 (成大講義 P252).

PoW 的精髓在於 **非對稱難度 (Asymmetric Difficulty)**: 找到一個合格 Nonce 需要投入海量算力做上兆次雜湊猜測 (讓攻擊者難以憑空大量偽造區塊), 但全球任何一個節點收到區塊後, 只需做 **一次雜湊運算**`Hash(Data + 42)` 即可瞬間確認答案是否以 `"00"` 開頭!

然而 PoW 消耗國家級電力, 促使公鏈生態出現重大演進 (P253): Bitcoin 仍堅守 PoW 換取經過實戰考驗的熱力學安全性與純粹去中心化; 而 **Ethereum 於 2022 年從 PoW 切換至權益證明 (Proof-of-Stake, PoS)**, Solana, Cardano 等現代鏈也原生採用 PoS. 轉向 PoS 帶來三項關鍵效益: (1) 能源消耗劇降約 $99.95\%$; (2) **經濟罰沒 (Slashing)** — 在 PoW 下協議無法遠端燒毀惡意礦工的礦機, 但在 PoS 下驗證者必須鎖定質押資產, 一旦雙簽作惡協議直接沒收銷毀其質押資金; (3) 更穩定的出塊間隔與更快的最終確定性 (Finality).

### 3.2 雜湊串鏈, 全節點儲存分層與 Merkle Tree 輕節點驗證

一旦礦工勝出, 便構造出由 **Block Header** (`Hash(Prev Header)`, `Timestamp`, `Nonce`, `Merkle Root Hash`) 與 **Block Body** (交易清單) 組成的區塊串接至鏈尾 (P254–P256). 這種雜湊指針鏈形成骨牌效應: 修改歷史上任何一筆舊交易都會改變該區塊的 Merkle Root, 進而改變該區塊的 Block Hash, 立刻扯斷後續所有區塊的 `Hash(Prev Header)`.

![區塊雜湊串鏈結構: Block 01 -> Block 02 -> Block 03 (成大講義 P254)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-block-chaining.png)

圖 9.5 - 區塊雜湊串鏈: 每個 Block Header 嵌入前一個區塊的雜湊值與本塊 Merkle Root, 竄改歷史會引發連鎖雜湊斷裂 (成大講義 P254).

全節點在實體機器上並非把所有東西全塞進單一 SQL 資料庫, 而是依存取模式拆成四層儲存技術 (P255):
- **Block Data (歷史帳本)**: 採 **Flat Files (`.blk` 檔案)** 存放於硬碟, 針對節點同步時的順序追加寫入與大塊順序讀取最佳化.
- **World State (當前餘額與合約狀態)** 與 **Chain Index (區塊雜湊對應磁碟位移)**: 採 **LevelDB / RocksDB** — 正是 [Chapter 06](06-leveldb-hbase.md) 剖析的 LSM-Tree 鍵值引擎, 滿足執行交易時極高速的隨機查找與 Merkle Trie 狀態更新!
- **Mempool (未確認交易)**: 存放於易失性 **RAM**, 方便高頻依 Gas 費排序與即時增刪.

**Merkle Tree** 則解決了區塊體過大, 手機錢包根本載不動的難題 (P256). 區塊內所有交易兩兩成對雜湊層層往上匯聚成單一 **Merkle Root** 放入 80-byte 的 Block Header 中:

```text
                Root = Hash(H4, H5)
               /                   \
      H4 = Hash(H0, H1)       H5 = Hash(H2, H3)
       /            \           /            \
  H0=Hash(Tx0)  H1=Hash(Tx1)  H2=Hash(Tx2)  H3=Hash(Tx3)
```

![Merkle Tree 交易雜湊聚合結構 (成大講義 P256)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-merkle-tree.png)

圖 9.6 - Merkle Tree: 將區塊內交易兩兩雜湊匯聚為單一 Root 放入標頭, 讓輕節點僅憑 $O(\log N)$ 兄弟雜湊驗證交易存在 (成大講義 P256).

假設一位手機 **Light Node** 只保存了各區塊的 Block Header (內含 `Root`), 現在想驗證"我的收款交易 `Tx0` 真的被打包進這個區塊了嗎?"它完全不需要下載整個區塊的數千筆交易! 它只需向全節點索取 $O(\log N)$ 個兄弟雜湊 — 在這個 4 筆交易的例子中就是 **`[H1, H5]` (Merkle Proof)** — 在手機上自己依序算出 `H0 = Hash(Tx0)` ->`H4 = Hash(H0, H1)` ->`Root' = Hash(H4, H5)`, 只要 `Root'` 等於標頭裡可信的 `Root`, 就從密碼學上證明 `Tx0` 確實存在於該區塊且未遭竄改!

### 3.3 PoW 分叉, CAP 取捨與最長鏈原則

在延遲動輒數百毫秒, 隨時可能出現海底電纜中斷的全球 P2P 網路中, 兩位誠實礦工幾乎同時各自解出合法新區塊是家常便飯. PoW 區塊鏈如何處理寫入衝突? 講義 P257 直接用 [Chapter 05](05-consistency-replication-transactions.md) 的 CAP 定理給出核心原則:

> During a network Partition (P), Blockchain chooses Availability (A). Both sides continue to write blocks independently, causing a temporary Fork. When the network heals, consistency (C) is restored: nodes eventually adopt the Longest Chain (most cumulative PoW). The shorter chain is orphaned, and its transactions are rolled back to the Mempool.

![PoW 暫時分叉與最長鏈原則收斂 (成大講義 P257)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-pow-fork.png)

圖 9.7 - PoW 分叉與最長鏈原則: 分區癒合後累積工作量最大的 B 分支 (`Block 56 (B)`) 勝出, 較短的 A 分支成孤鏈且其未收錄交易退回 Mempool (成大講義 P257).

用具體的跨區分區案例走完整個分叉與癒合過程:
1. **分區期間形成暫時分叉 (Temporary Fork)**: 全球網路在 Block 53 之後發生短暫分區. 不同於 Paxos/ZooKeeper 為了強一致 (CP) 讓少數側停止寫入, PoW 選擇 **可用性 (AP)**: 亞洲側礦工繼續挖出 `Block 54(A)` (打包了 `tx_alice` 與 `tx_shared`) 與 `Block 55(A)` (打包了 `tx_bob`); 歐美側算力較高, 同時獨立挖出 `Block 54(B)` (打包了 `tx_shared`), `Block 55(B)` 與 `Block 56(B)`.
2. **網路癒合與最長鏈原則 (Longest Chain Rule)**: 網路恢復互通後, 亞洲側節點收到歐美側廣播的 `54(B) -> 55(B) -> 56(B)`. 由於 B 分支累積了 **更大的總工作量 (Most Cumulative PoW, 在相同難度下即鏈長更長)**, 所有誠實節點立刻自動執行鏈重組 (Chain Reorganization), 改以 B 分支作為唯一合法主鏈, 達成 **最終一致性 (Eventual Consistency)**.
3. **孤鏈丟棄與交易安全退回 Mempool**: 較短的 A 分支 (`54(A), 55(A)`) 成為 **孤鏈 (Orphaned / Stale Chain)** 被棄置. 裡面的交易會蒸發嗎? 不會! `tx_shared` 已經存在於勝出的 `54(B)` 中; 而只在 A 分支出現的合法交易 `tx_alice` 與 `tx_bob` 會被節點 **退回 Mempool**, 等待後續 Block 57+ 重新打包上鏈. 真正蒙受損失的是挖出孤塊的 A 分支礦工 (其出塊獎勵作廢).
4. **機率性最終性 (Probabilistic Finality) 與惡意篡改的界線**: 剛才的重組證明了一件事 — 在 PoW 鏈上, 交易剛進最新區塊並不代表絕對不可逆! 實務上商家必須等待數個後續確認區塊 (Confirmations, 例如 Bitcoin 常見等 6 個區塊) 讓落後分支翻盤的機率趨近於零. 同時要清楚區分 **誠實分叉** 與 **惡意篡改 (P258)**: 如果單一惡意節點 C 偷偷修改已確認的 Block 99 內容, 它的 Merkle Root 與 Block Hash 立刻違反密碼學雜湊規則 (或缺少足夠 PoW), 誠實節點 A 與 B 直接拒絕並隔離之; 然而需牢記 PoW 的安全前提 — 如果攻擊者掌控了全網超過 $50\%$ 的算力 (**51% Attack**), 它就能秘密打造出一條 **密碼學完全合法且累積工作量更大** 的替代分支, 發布後利用最長鏈原則覆寫近期歷史達成雙花!

![誠實節點以密碼學雜湊拒絕並隔離惡意篡改區塊 (成大講義 P258)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-tampering-rejection.png)

圖 9.8 - 拒絕惡意篡改: 節點 C 擅改過去資料導致 Block 99 雜湊不符規則, 誠實節點 A, B 立刻密碼學拒收並隔離之 (成大講義 P258).

### 3.4 區塊高度 Watermark 與 Headers-First 同步最佳化

新加入或剛重啟的節點要怎麼快速追上最新進度? 講義 P259–P260 介紹兩個高度工程化的同步設計:

- **區塊高度 (Block Height) 如同比擬 Kafka High Watermark**: 如同 [Chapter 08](08-kafka-stream-processing.md) 的副本靠 Offset 水位線同步分區, 區塊鏈節點在 Gossip 中宣告自己的 **Block Height**. 當停在 Height 100 的 Node X 聽到 Node Y 與 Node Z 都宣告 "I am at Height 105!", Node X 就能推斷對方都擁有完整的 `0..105` 歷史, 進而平行向 Node Y 請求 `Block 101–103`, 向 Node Z 請求 `Block 104–105`.
![Block Height 作為網路同步水位線 (成大講義 P259)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-block-height-sync.png)

圖 9.9 - 區塊高度同步: Node X 聽到 Peers 廣播高度 105 後, 平行向 Y 與 Z 分段拉取遺漏區塊 `101–105` (成大講義 P259).

- **標頭優先同步 (Headers-First Synchronization)**: 現代公鏈不會逐塊串行下載動輒數 MB 的完整區塊. Step 1 先循序下載僅 $80\text{ bytes}$ 的輕量 **Block Headers**, 瞬間驗證整條 PoW 鏈的合法性並鎖定最長鏈藍圖; Step 2 再依據手上的標頭藍圖, 同時向多個 Peer 非同步亂序平行下載 $1$ 至 $4\text{ MB}$ 的交易主體 (Tx Bodies), 並用標頭裡的 Merkle Root 逐一驗收, 徹底消除串行網路瓶頸!

![Headers-First Synchronization: 先循序驗 80B 標頭再平行載交易主體 (成大講義 P260)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-headers-first-sync.png)

圖 9.10 - Headers-First Sync: Step 1 循序下載 80-byte Headers 快速確認最長 PoW 鏈藍圖, Step 2 再向多節點非同步平行下載 1 至 4 MB 的交易主體 (成大講義 P260).

## 4. Phase 5: 智能合約的託管機制, 被動觸發與確定性執行

前面的四個領域已經能可靠記錄"Alice 轉 5 ETH 給 Bob". 但區塊鏈真正的革命在於 Phase 5: 把一段公開透明, 無人能私自篡改的程式碼直接部署到帳本上, 也就是 **智能合約 (Smart Contract)**, 實現 "Code is Law" 的無信任自動執行 (P261–P266).

### 4.1 群眾募資數位託管與合約生命週期

傳統群眾募資平台 (如 Kickstarter) 抽成 $5\%$, 贊助者必須信任平台誠實保管資金, 專案失敗時會乖乖退費 (P261–P264). 智能合約將規則直接寫死成程式碼 (講義 P263 的 `KickstarterContract`, `FundingGoal = 10000`):
- **資金鎖定於數位金庫 (Digital Escrow)**: 贊助者 Backer A 送 5 ETH, Backer B 送 5 ETH 時, 並非口頭承諾, 而是透過交易把資金 **實際鎖定在合約位址 (`0xABC...`)** 中; 合約同時在其專屬的鏈上狀態儲存 (State) 寫下 `balances[BackerA] = 5`, `balances[BackerB] = 5`, `TotalPool = 10 ETH`. 在規則條件滿足前, 無論創作者或贊助者都無法動用一毛錢.
- **四階段生命週期 (P262)**: (1) **Deploy (一次性部署)** — 開發者送出一筆包含合約程式碼的交易上鏈; (2) **Stored on Ledger** — 合約獲配永久鏈上位址 `0xABC...`; (3) **Trigger (隨時觸發)** — 往後任何使用者送交易到 `0xABC...` 呼叫其函式 (像往自動販賣機投幣); (4) **Execute (全網重複執行)** — 合約 **絕不是** 跑在某台單一雲端伺服器上, 而是由全球 **每一台 Full Node 與 Miner Node** 各自在本地的沙盒虛擬機 (Sandboxed VM, 如 EVM 或 NeoVM) 中重新執行一次!

![Smart Contract 作為數位金庫託管贊助資金與內部狀態 (成大講義 P264)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-smart-contract-escrow.png)

圖 9.11 - 數位託管 (Digital Escrow): 贊助資金實體鎖定在合約位址 `0xABC...` 並於鏈上狀態紀錄各筆出資, 達標自動撥款否則開放退費 (成大講義 P264).

### 4.2 被動觸發特性 (Reactive Nature — No Cron Jobs!)

初學智能合約最容易掉進一個直覺陷阱 (P265): "既然合約裡寫了 `IF balance >= 10000 by Friday, transfer to Creator; ELSE auto-refund to Backers`, 那到了星期五午夜, 區塊鏈會自動醒來撥款或退費嗎?"

講義 P265 給出斬釘截鐵的答案:

> Blockchains are entirely passive (reactive). They lack built-in timers or cron jobs. A contract cannot execute itself.

區塊鏈本身是一台 **完全被動 (Passive / Reactive)** 的狀態機, 協議層 **沒有任何內建計時器或背景排程 (No Cron Jobs)**. 即使星期五截止時間已經過去, 如果沒有外部交易進來呼叫它, 合約會永遠保持靜止! 為什麼公鏈不設計內建排程器? 主要有兩個系統原因: (1) **防止無限迴圈與資源濫用 (DoS)** — 每一筆鏈上運算都必須由發起者付費購買 **Gas**, 沒有外部交易發起者就沒有人替執行這段程式碼的全球數萬台全節點買單; (2) **共識排序需求** — 所有狀態轉換都必須明確綁定在某一筆進了區塊的交易上, 全球節點才能對"何時執行"達成完全一致.

因此, 鏈上任何"時間條件邏輯"實際上靠兩步驟運作 (以講義 P265 眾籌截止為例):

1. **外部戳動 (The Poke)**: 星期五截止時間一過, 合約原地不動. 星期六早上, 必須由 **任何外部參與者 (External Actor)** — 例如想領款的創作者, 想拿回錢的贊助者, 或是鏈下監控並收費代跑的自動化 Keeper Bot — 主動發起一筆附帶 Gas 費的外部交易呼叫 `FinalizeCampaign()`.
2. **區塊時間驗證 (Validation)**: 合約被這筆交易喚醒後, VM 讀取打包該筆交易的當下 **區塊時間戳 (Block Timestamp, 星期六)**, 驗證 `CurrentTime > Deadline` (星期六 > 星期五) 確實成立後, 才執行撥款給創作者或呼叫 `EnableRefunds()` 解鎖退費! (若有人在星期四就搶先發交易戳它, `CurrentTime <= Deadline`, 條件不成立便拒絕撥款.)

![智能合約被動觸發機制: 無 Cron Job, 須由外部交易喚醒並查區塊時間戳 (成大講義 P265)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-smart-contract-reactive.png)

圖 9.12 - 智能合約被動觸發 (No Cron Jobs): 週五截止後合約保持靜止, 須由外部參與者在週六送出付費交易喚醒並比對 Block Timestamp 才執行撥款或退費 (成大講義 P265).

### 4.3 確定性執行 (Deterministic Execution) 與非確定性來源反例

講義 P263 特別強調沙盒 VM 的一條絕對鐵律: **給定完全相同的輸入與前序狀態, 地球上每一個節點都必須算出分毫不差的相同輸出與狀態轉換 (Deterministic Execution)**.

用一個具體的崩潰反例就能立刻明白為何必須如此嚴苛: 假設我們允許智能合約直接呼叫外部即時匯率 API `HTTP GET https://api.exchange/eth-usd` 或直接讀取作業系統本機時鐘 `Date.now()` 來決定是否清算一筆貸款:
- 東京的 Miner 1 在 12:00:00.1 執行該交易, 外部 API 回傳 `ETH = $2999` (觸發清算), Miner 1 算出新世界狀態 `StateRoot_A` 並打包出塊.
- 兩秒後, 紐約的 Full Node 2 收到這個區塊並照規矩在本地 VM 重演驗證這筆交易, 此時外部 API 回傳 `ETH = $3002` (不觸發清算, 甚至 API 剛好回傳 HTTP 503 逾時!), Full Node 2 算出截然不同的 `StateRoot_B`.
- 更糟的是, 三年後一台新加入的全節點從創世區塊同步重演這筆歷史交易時, 該網站早就關站了!

只要全網節點重演同一筆交易算出的狀態差了 1 bit, 誠實節點就會彼此拒絕合法區塊, 導致 **全網共識徹底分裂**! 因此所有智能合約沙盒 VM (如 EVM, NeoVM) 都嚴格封鎖任何非確定性來源:
- **禁止讀取本機系統時鐘**: 改用寫死在區塊標頭裡, 所有節點一致看到的 `Block Timestamp`.
- **禁止直接發起外部網路請求**: 若合約需要即時股價或天氣資料, 必須由鏈下的 **預言機 (Oracle)** 先抓好資料, 再以一筆標準鏈上交易將數值寫入區塊中 — 如此一來該數值就成了帳本上白紙黑字的共同確定輸入, 就算十年後重演結果也一模一樣!
- **禁止使用硬體真隨機數或平台相依浮點數**: 改用確定性定點整數運算與可驗證隨機協議 (如 VRF 或 Commit-Reveal).

### 4.4 Phase 4 vs Phase 5: 帳本 (Ledger) 與世界狀態 (World State) 的邏輯分離

初學者常問: 合約裡的 `balances[BackerA] = 5` 狀態儲存, 跟 Phase 4 說的區塊鏈帳本是同一份東西嗎? 講義 P266 給出極清晰的銀行類比: 它們雖然都存在同一台全節點的硬碟上, 邏輯上卻是兩種完全不同的資料結構:

![Phase 4 不可變歷史帳本 Ledger 與 Phase 5 可變快照 World State 的分離 (成大講義 P266)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-ledger-vs-worldstate.png)

圖 9.13 - Ledger 與 World State 的邏輯分離: Phase 4 帳本永久記錄歷史交易收據, Phase 5 VM 確定性執行區塊來更新可變的 World State 餘額快照 (成大講義 P266).

- **The Ledger (歷史帳本 — 銀行收據簿)**: 不可變, 純追加的區塊鏈歷史 (`Blk 1 -> Blk 2 -> Blk 3`), 永久記錄每一筆曾發生的交易 (`"Alice sent 5 ETH"`), 永不覆寫.
- **The World State (世界狀態 — 當前資產負債表)**: 可變的當前快照資料庫 (通常存於 LevelDB/RocksDB), 記錄此刻每個帳戶餘額與合約變數 (`Alice = 0 ETH, ContractA = 10 ETH`). 因為 VM 執行嚴格確定, 就算把本地 World State 整個刪光, 只要從創世區塊把整條 Ledger 重新餵進 VM 執行一遍, 必定能還原出分毫不差的當前 World State!

## 5. 傳統資料庫 vs 區塊鏈, 區塊鏈分類與全學期總結

### 5.1 傳統資料庫與區塊鏈的本質差異 (P267)

| 比較面向 | Traditional Databases | Blockchains |
| --- | --- | --- |
| 管理與控制權 | 中央管理者與單一機構控制 | 無單一管理者或中央權威 |
| 存取權限 | 基於 ACL 與權限控管 | 公鏈允許任何人匿名參與讀取與驗證 |
| 密碼學所有權 | 資料紀錄缺乏內建密碼學所有權鏈 | 完整數位簽章與歷史所有權追溯 ("Your Keys = Your Data") |
| 效能與吞吐量 | 極高吞吐量, 毫秒級低延遲 | 天生較慢 (受限於全球共識與全節點重複執行) |

### 5.2 公有鏈, 私有鏈與聯盟鏈分類 (P268–P269)

不是所有企業場景都需要完全匿名的公鏈, 實務依准入權限分為三類:

| 特徵 | Public Chain (公有鏈) | Private Chain (私有鏈) | Consortium Chain (聯盟鏈) |
| --- | --- | --- | --- |
| 准入與節點權限 | **Permissionless**: 任何人皆可匿名運行輕/全/礦工節點 | **Permissioned**: 中央管理者指定誰能運行驗證節點 | **Federated**: 僅預先核准的跨機構組織能運行驗證節點 |
| 去中心化與效能 | 去中心化高, 效能慢 (需 PoW/PoS) | 去中心化低, 效能快 (受信任環境) | 去中心化中, 效能中至快 |
| 典型應用與代表 | 加密貨幣, DeFi, 公開 DApps (Bitcoin, Ethereum, Solana) | 企業內部安全稽核與資料庫管理 (內部 Hyperledger Fabric) | 跨境結算與 B2B 供應鏈追蹤 (R3 Corda, Quorum, 跨企業 Fabric) |

### 5.3 全學期知識鏈總覽

回望整學期從 P1 到 P270 的知識脈絡, 每一章都在回答上一章留下的工程問題:
- [Chapter 01](01-logical-clocks-checkpointing.md): 沒有全域實體時鐘時, 用 Lamport/Vector Clocks 捕捉因果關係, 用 Chandy-Lamport Marker 拍出一致全域快照與恢復線.
- [Chapter 02](02-fault-tolerance-paxos-raft.md) & [Chapter 03](03-zookeeper.md): 面對非同步故障與 FLP 限制, 用 Majority Quorum 與 Paxos/Raft/ZAB 確立單一操作順序, 並在 ZooKeeper 之上組裝設定管理與無驚群分散式鎖.
- [Chapter 04](04-peer-to-peer-gossip.md): 撤除中心伺服器後, 用 Gossip 流行病式擴散與 Chord $O(\log N)$ DHT 在開放對等網路定位資料.
- [Chapter 05](05-consistency-replication-transactions.md): 在多副本讀寫與跨節點多紀錄更新之間, 權衡 Strict/Sequential/Causal/Eventual 一致性光譜, 並以 ACID Isolation, 2PL/OCC/MVCC 與 2PC 守護交易正確性.
- [Chapter 06](06-leveldb-hbase.md), [Chapter 07](07-hdfs-mapreduce-yarn-spark.md) & [Chapter 08](08-kafka-stream-processing.md): 面對硬碟物理瓶頸與海量資料, 用 LSM-Tree 與 Bloom Filter 擊破寫入放大, 用 HDFS/MapReduce/YARN/Spark Lineage 承載大數據批次與迭代計算, 再以 Kafka `sendfile()` 零拷貝與 Changelog 還原實現即時有狀態串流.
- 本章 (Chapter 09): 當信任邊界徹底瓦解, 將 P2P Gossip, LSM-Tree (World State), Watermark 同步與密碼學共識融為去中心化不可變帳本與確定性智能合約平台.

## 6. 英文選擇題與逐項解析

### Q1 — PoW Forks and the Longest Chain Rule

During a temporary network partition in a Proof-of-Work blockchain, Branch A mines up to Block 55 (containing valid transaction `tx_alice`) while Branch B mines up to Block 56 (same per-block difficulty, without `tx_alice`). Once the partition heals, what happens?

- A. Honest nodes permanently keep both tips active so both branches stay valid forever.
- B. Honest nodes adopt Branch B as the winning chain (most cumulative PoW); Branch A becomes orphaned, and valid unincluded transactions like `tx_alice` are returned to the Mempool.
- C. A centralized Clearing House chooses Branch A and permanently deletes `tx_alice`.
- D. Mining halts on both sides during the partition because PoW prioritizes CP over AP.

**答案: B.** A: 網路癒合後全網收斂至單一主鏈, 不會永久雙鏈並存. B: 依最長鏈原則 (最大累積工作量), B 分支勝出, A 分支成孤鏈且其未收錄合法交易退回 Mempool 等待重新打包. C: 公鏈無中央清算機構. D: 分區期間 PoW 允許兩側持續出塊, 傾向可用性與最終一致性 (AP).

### Q2 — Reactive nature of Smart Contracts

A crowdfunding smart contract specifies a deadline of Friday 23:59. Friday passes with funding below the goal, yet no refunds occur at Saturday 00:00. Why?

- A. Because blockchains are passive/reactive and have no built-in timers or cron jobs; an external actor (creator, backer, or bot) must send a gas-paying transaction to trigger the contract, which then validates the current Block Timestamp.
- B. Because smart contracts execute only once during deployment and cannot be called afterward.
- C. Because funds are never actually locked at the contract address.
- D. Because Block Timestamps cannot be read by a smart contract VM.

**答案: A.** A: 精確對應講義 P265 的被動觸發 (The Poke) 與區塊時間戳檢查. B: 部署為一次性, 往後可透過交易反覆觸發執行. C: 資金確實鎖定在合約數位託管位址中. D: VM 正是讀取共識區塊時間戳進行期限驗證.

### Q3 — Deterministic execution of Smart Contracts

Why must a Smart Contract Virtual Machine prohibit contracts from directly invoking external HTTP APIs or reading a node's local wall-clock time?

- A. Because external HTTP APIs return data too quickly for a blockchain to process.
- B. Because every Full Node and Miner worldwide must independently re-execute the transaction and arrive at the exact same World State; non-deterministic inputs would yield divergent states across nodes and break consensus.
- C. Because smart contracts execute exclusively on mobile Light Nodes.
- D. Because determinism removes the need for ECDSA signatures on write transactions.

**答案: B.** A: 真正問題是不同節點在不同時刻取得不同結果 (甚至歷史重演時 API 已變動或下線). B: 全球全節點獨立重演驗證同一狀態轉換, 必須確保給定相同輸入必得完全相同輸出. C: 輕節點不執行完整合約, 全節點與礦工才執行. D: 寫入授權仍必須依靠 ECDSA 數位簽章.

### Q4 — Merkle Tree and Light Node verification

How does a Merkle Tree allow a mobile Light Node to verify that transaction `Tx0` was included in a block without downloading the entire block body?

- A. The Light Node runs PoW mining on every transaction in history.
- B. The Light Node stores only Block Headers (with Merkle Roots) and verifies `Tx0` using $O(\log N)$ sibling hashes (a Merkle Proof) to recompute and match the trusted Merkle Root.
- C. The Merkle Tree encrypts every user's private key inside the header.
- D. The Merkle Tree prevents temporary forks from ever happening during network partitions.

**答案: B.** A: 這是礦工與全節點工作, 非輕節點. B: 只需兄弟節點雜湊重算比對標頭中的 Merkle Root 即可完成包含性驗證. C: Merkle Tree 用於雜湊摘要聚合, 非私鑰加密. D: 分叉源於網路延遲與多礦工競爭, 由最長鏈原則收斂.

### Q5 — Ledger vs World State

In a Full Node's architecture, what is the logical distinction between the Ledger (Phase 4) and the World State (Phase 5)?

- A. The Ledger is a mutable balance sheet stored in RAM, while the World State is an immutable history of flat `.blk` files.
- B. The Ledger is the immutable, append-only history of all blocks and transactions, whereas the World State is the mutable current snapshot (account balances and contract storage, commonly backed by LevelDB/RocksDB) updated deterministically by the VM.
- C. Both refer to the unconfirmed transactions waiting in the Mempool.
- D. Only Light Nodes store the World State.

**答案: B.** A: 定義完全相反. B: 正確區分不可變收據簿 (Ledger) 與可變資產負債快照 (World State). C: Mempool 存的是尚未打包上鏈的待確認交易. D: 輕節點僅存 Block Headers, 全節點才維護完整 World State.

## 7. 來源與投影片對照

| 講義 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P239–P243 | 去中心化帳本與五域讀寫工作流 | 圖 9.1, Read (免費直查) vs Write (五域全路徑), 軟體堆疊表 |
| P244–P250 | ECC/ECDSA 簽驗, `ethers.js`, 節點分類與 Mempool | 圖 9.2, 256-bit ECC vs 3072-bit RSA, Light/Full/Miner, Gas 誘因 |
| P251–P253 | 多重寫入者, PoW Nonce 謎題與 PoS 演進 | 前導 `"00"` 原例 (Nonce $= 42$), PoS 節能 $99.95\%$ 與 Slashing |
| P254–P256 | 區塊雜湊鏈, 全節點儲存分層與 Merkle Tree | Flat `.blk` + LevelDB/RocksDB, `Tx0` 僅憑 `[H1, H5]` 驗證 |
| P257–P260 | PoW 分叉, 最長鏈原則, 篡改拒絕與 Headers-First Sync | 圖 9.3, Block 53 分叉重組與 `tx_alice`/`tx_bob` 退回 Mempool, 51% 邊界 |
| P261–P266 | Smart Contract 託管, 被動觸發, 確定性執行與帳本/狀態分離 | 圖 9.4–9.5, `KickstarterContract` 週五截止 + 週六喚醒, 外部 API 分叉反例 |
| P267–P270 | 傳統 DB vs Blockchain, 公/私/聯盟鏈與全學期知識鏈 | Public / Private / Consortium 比較表 |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P239–P270.
- 經典論文與文件背景: Nakamoto (2008) *Bitcoin: A Peer-to-Peer Electronic Cash System*; Buterin (2014) / Wood (2014) Ethereum Whitepaper & Yellow Paper (EVM 確定性執行與狀態轉換模型); Merkle (1987) 數位簽章與 Merkle Tree 認證結構.

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的 Merkle Proof 包含驗證, 簡化 PoW Nonce 搜索, 分叉最長鏈重組退回 Mempool 與被動智能合約條件檢查模擬.
