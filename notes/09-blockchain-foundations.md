# Chapter 09 - 區塊鏈基礎與去中心化帳本 (Blockchain Foundations & Decentralized Ledgers)

本章對應成大講義 `reference/整包.pdf` P239-P270 (跳過封面與課程大綱 P239-P240, 依序對應 P241-P270). 前八章的所有系統 (Paxos/Raft, ZooKeeper, HBase, HDFS, Spark 與 Kafka) 皆運行於單一企業或受信任的機房邊界內: 節點只會當機或網路延遲 (Crash-Recovery 模型), **不會惡意偽造交易或竄改歷史**. 當信任邊界徹底瓦解, 互不相識的陌生節點要在開放網路中共同維護一份不可篡改的全域帳本時, 區塊鏈將密碼學, P2P Gossip, 共識協議, Merkle Tree 與確定性虛擬機融合成一套去中心化系統.

---

## 1. 上帝視角: 去中心化帳本與五域讀寫工作流 (P241-P243)

### 1.1 中心化清算機構 vs 去中心化帳本 (P241)

在傳統金融體系裡, 多家銀行之間彼此不完全信任, 必須仰賴一家單一權威仲介來記帳對帳:

> **Clearing House (中央清算機構)**: 傳統金融中負責集中核對, 結算所有跨行轉帳的單一權威機構. 雖然效率高, 但形成單點信任依賴 (Single Point of Trust) 與手續費壟斷.

> **Distributed Ledger (分散式帳本)**: 由多個獨立節點各自保存完整副本並透過共識協議共同更新的共享帳本. 消除單一清算仲介, 任何參與者都能獨立驗證歷史紀錄是否遭人動手腳.

### 1.2 上帝視角五域架構與讀寫非對稱工作流 (P242-P243)

與其零散背誦區塊鏈名詞, 講義 P242-P243 採用 "上帝視角 (God's Eye View)", 順著一筆使用者操作從筆電走到全球帳本的完整生命週期, 劃分為 **讀取** 與 **寫入** 兩條高度不對稱的路徑:

> **RPC Node (Remote Procedure Call 節點)**: 對外開放查詢與廣播介面的網路閘道 (通常是全節點), 讓錢包或前端網頁不必自己同步數百 GB 帳本就能讀寫區塊鏈.

> **Gas Fee (手續費 / 燃料費)**: 使用者發起寫入交易或執行智能合約時, 付給出塊礦工/驗證者的運算與打包費用, 既用來補償硬體電力消耗, 也用來防止惡意人士發送海量垃圾交易癱瘓全網.

> **DApp (Decentralized Application, 去中心化應用程式)**: 後端核心狀態與業務邏輯直接部署在區塊鏈智能合約上, 而非單一公司私有伺服器的應用程式.

1. **讀取路徑 (Read Path — 免費, 即時, 免密碼學)**: 應用程式直接向 RPC Node 查詢該節點本地已同步好的鏈上狀態 (例如查詢某帳戶餘額). 讀取 **不需要私鑰簽章, 不消耗 Gas Fee, 也不必經過全域共識**.
2. **寫入路徑 (Write Path — 必須完整穿越五個領域)**: 凡是要修改全球共享狀態的操作 (例如轉帳或呼叫合約), 必須依序走完五道關卡:
   - **Phase 1 — User Domain**: 在使用者本機離線以私鑰對交易簽章.
   - **Phase 2 — Network Domain**: 透過 RPC Node 廣播並經由 P2P Gossip 擴散至全網節點的 Mempool.
   - **Phase 3 — Miner Domain**: 礦工/驗證者透過 PoW 或 PoS 共識競爭下一個區塊的寫入權.
   - **Phase 4 — Storage Domain**: 勝出區塊串接上雜湊鏈並以 Merkle Tree 聚合交易持久化儲存.
   - **Phase 5 — Execution Domain**: 全球每一台全節點與礦工各自在沙盒虛擬機內確定性執行交易與合約, 更新最新的 World State.

![區塊鏈上帝視角五域架構與讀寫工作流 (成大講義 P242)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-blockchain-godseye.png)

圖 9.1 - 區塊鏈五域系統架構: 藍線 Read 直接查詢網路狀態免簽章; 紅線 Write 須完整經歷離線簽章, P2P Gossip, 共識, 儲存與 VM 執行 (成大講義 P242).

| 工作流領域 | 對應軟體堆疊層 | 核心技術與元件 (成大講義 P243) |
| --- | --- | --- |
| 1. User Domain | Application Layer / Data Layer (Crypto) | Wallets, DApps, `ethers.js`, 本地私鑰管理, ECC, ECDSA, SHA-256 |
| 2. Network Domain | Network Layer | P2P 覆疊網路, Gossip 傳播, Mempool, RPC Gateways, TLS |
| 3. Miner Domain | Consensus Layer | PoW, PoS, PBFT, Raft |
| 4. Storage Domain | Data Layer (Ledger) | Append-only 區塊鏈, Merkle / Merkle Patricia Trees, UTXO vs Account 模型 |
| 5. Execution Domain | Control Layer | Smart Contracts, 沙盒虛擬機 (EVM, NeoVM), 鏈上狀態模型 |

---

## 2. Phase 1 與 Phase 2: 密碼學身分, 節點分類與 Mempool 激勵 (P244-P250)

### 2.1 Phase 1 (User Domain): ECC, ECDSA 簽章與 Read/Write 開發實務 (P244-P247)

在沒有中央帳號密碼資料庫的公鏈上, 使用者如何建立身分並證明 "這筆 1 ETH 轉帳確實是本人授權, 而非駭客偽造"? 這一切完全在使用者本機離線透過 **橢圓曲線密碼學 (ECC)** 完成 (P244):

> **ECC (Elliptic Curve Cryptography, 橢圓曲線密碼學) vs RSA**: 兩者皆為非對稱密碼系統. 相比傳統 RSA 需要 $3072$-bit 金鑰才能提供的安全強度, ECC 僅需 $256$-bit 金鑰即可達到同等防護, 大幅縮減每筆交易在全網數萬台節點重複複製的資料體積.

> **Private Key (私鑰), Public Key (公鑰) 與 Wallet Address (錢包位址)**: 使用者本機隨機產生一個極大數字作為 **私鑰** (必須嚴格保密, 永不離開本機); 透過橢圓曲線單向數學運算可瞬間推導出公開的 **公鑰**, 再經雜湊截斷成為對外收款用的 **錢包位址**. 無法從公鑰逆推私鑰.

> **ECDSA (Elliptic Curve Digital Signature Algorithm, 橢圓曲線數位簽章演算法)**: 使用私鑰對交易雜湊摘要產生數位簽章, 讓全網任何節點都能用對應的公鑰驗證兩件事: (1) 交易確實由私鑰持有人授權; (2) 交易原文在傳輸中途一字未改.

#### 寫入交易的數位簽章與驗證步驟 (P245)

1. **本地計算摘要 (User Domain)**: 錢包對交易原文 (例如收款地址, 金額, 序號) 套用雜湊函式 `Hash()`, 產出固定長度的訊息摘要 (Message Digest).
2. **離線私鑰簽章**: 錢包使用 **使用者 A 的私鑰** 以 ECDSA 簽署該摘要, 產出數位簽章 (Digital Signature), 接著將 "交易原文 + 數位簽章" 廣播至網路 (私鑰絕不傳上網!).
3. **驗證端獨立重算摘要 (Miner / Full Node)**: 收到廣播的礦工或全節點對收到的交易原文獨立執行 `Hash()`, 得到 Computed Digest.
4. **公鑰驗簽比對**: 驗證節點使用公開的 **使用者 A 的公鑰** 驗證收到的數位簽章是否與 Computed Digest 吻合. 只要金額或收款人中途被篡改一個位元, 摘要便完全不符, 交易立刻遭全網拒收.

![ECDSA 交易數位簽章與礦工驗簽流程 (成大講義 P245)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-ecdsa-signature.png)

圖 9.2 - 寫入交易的 ECDSA 簽驗流程: 使用者本地以私鑰簽署摘要後廣播, 礦工與全節點以公鑰核對重算摘要是否相符 (成大講義 P245).

#### 開發者視角的 Read/Write 程式碼對照與進階工具 (P246-P247)

講義 P246 以 `ethers.js` 具體展示程式碼層面的讀寫差異:

```javascript
// 1. 初始化 (連線網路閘道 + 本機載入私鑰)
const { ethers } = require("ethers");
const provider = new ethers.JsonRpcProvider("https://rpc.network.url");
const wallet = new ethers.Wallet("YOUR_PRIVATE_KEY", provider);

// 2. 讀取資料 (公開查詢 -> 免簽章、免費、即時回傳)
async function checkBalance() {
  const balance = await provider.getBalance(wallet.address);
  console.log("Balance:", ethers.formatEther(balance));
}

// 3. 寫入資料 (本機建立 Tx -> Hash -> ECDSA 簽章 -> 廣播進 Mempool -> 等礦工出塊)
async function sendFunds() {
  const tx = await wallet.sendTransaction({
    to: "0xRecipientAddress...",
    value: ethers.parseEther("1.0")
  });
  await tx.wait(); // 暫停等待交易正式被打包進區塊
}
```

實務上建置完整 DApp 還會使用四類進階 Web3 API (P247):

> **ABI (Application Binary Interface, 應用二進位介面)**: 描述智能合約有哪些函式名稱, 參數型態與回傳值的介面規格書. 前端載入 ABI 後即可像呼叫普通物件函式般執行合約 (例如 `await contract.mintNFT(userAddress)`).

> **WebSocket 與 Off-chain Message Signing (鏈下訊息簽章)**: WebSocket 讓前端訂閱鏈上事件推播, 取代耗資源的定期輪詢; 鏈下訊息簽章則是利用私鑰簽署一段純文字登入網站以證明錢包所有權 — 因為不廣播上鏈改動帳本, **完全不消耗 Gas Fee**.

此外, 開發者也會向 RPC Node 查詢網路中繼資料 (Network Metadata), 取得當下動態的 Gas 費估算或歷史區塊資料.

### 2.2 Phase 2 (Network Domain): 三類節點分工, Gossip, Mempool 與 Gas 誘因 (P248-P250)

參與公鏈的設備從手機到大型礦場硬體懸殊, 講義 P248 依照節點執行的工作流階段劃分為三類:

> **Light Node (輕節點), Full Node (全節點) 與 Miner / Validator Node (礦工/驗證者節點)**: 輕節點資源最少, 只存輕量區塊標頭; 全節點保存完整歷史帳本並獨立重演所有交易驗證規則; 礦工/驗證者則在全節點基礎上額外投入算力或質押資本參與 Phase 3 出塊共識.

| 節點類型 | 執行的工作流階段 | 儲存內容與角色定位 |
| --- | --- | --- |
| **輕節點 (Light Node)** (手機/瀏覽器錢包) | Phase 1 (簽章), Phase 2 (網路), Phase 4 (僅標頭) | 只下載極輕量的 Block Headers (含 Merkle Roots), 仰賴全節點提供 Merkle Proof 驗證交易 |
| **全節點 (Full Node)** (RPC Gateways) | Phase 2 (網路), Phase 4 (完整帳本), Phase 5 (VM 執行) | 下載完整帳本並在本地 VM 獨立重演每筆合約與交易, 自行檢驗所有共識規則 |
| **礦工/驗證者 (Miner / Validator Node)** | Phase 2, **Phase 3 (共識)**, Phase 4, Phase 5 | 具備全節點的全部功能, 外加投入算力 (PoW) 或質押資金 (PoS) 競爭出塊權 |

![Light Node, Full Node 與 Miner Node 三類節點分工 (成大講義 P248)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-node-taxonomy.png)

圖 9.3 - 節點分類與負責階段: 輕節點僅存標頭, 全節點保存完整帳本並重演 VM, 礦工額外參與 Phase 3 共識出塊 (成大講義 P248).

#### Gossip 傳播, Mempool 等待室與經濟誘因步驟 (P249-P250)

> **Mempool (Memory Pool, 記憶體池)**: 每個節點在 RAM 裡維護的未確認交易等待室. 所有通過簽章驗證但尚未被打包進區塊的交易都會暫存於此.

> **Block Reward (區塊獎勵)**: 區塊鏈協議發放給成功出塊礦工的新鑄造加密貨幣獎金, 加上該區塊內所有交易的 Gas Fees 構成礦工的總收入.

已簽章交易在網路層的流轉步驟如下:
1. **P2P Gossip 擴散**: 使用者廣播已簽章交易後, 節點透過 [Chapter 04](04-peer-to-peer-gossip.md) 的 P2P Gossip 呈指數轉發至全網各節點.
2. **驗簽進入 Mempool**: 各節點驗證 ECDSA 簽章合法後, 將交易放入本機 RAM 中的 Mempool 等待打包. 注意: 因為全球網路延遲各異, 同一筆交易抵達不同礦工 Mempool 的先後順序可能完全不同!
3. **Gas Fee 競價優先權**: 礦工為什麼願意花費電費幫陌生人打包交易? 因為使用者會替交易附上 **Gas Fee**, 礦工會優先從 Mempool 挑選 Gas 費較高的交易塞進自己的候選區塊.
4. **出塊領取獎勵**: 誰最終解出 Phase 3 共識謎題成功出塊, 就能拿走該區塊內所有交易的 **Gas Fees 加上系統新鑄造的 Block Reward**.

---

## 3. Phase 3 與 Phase 4: PoW 共識, 儲存剖析與分叉最長鏈原則 (P251-P260)

### 3.1 Phase 3 (Miner Domain): 多重寫入者問題, PoW Nonce 謎題與 PoS 演進 (P251-P253)

在 ZooKeeper ([Chapter 03](03-zookeeper.md)) 或 Kafka ([Chapter 08](08-kafka-stream-processing.md)) 中, 同一時間只有一台受信任的固定 Leader 負責排序寫入. 但在開放無須許可的公鏈裡, 數以萬計互不信任的匿名礦工都想打包 Mempool 裡的交易寫入全域帳本:

> **Multiple Writers Problem (多重寫入者問題)**: 沒有固定主節點時, 必須決定下一個區塊究竟由哪一位匿名礦工寫入全域帳本. 區塊鏈本質上相當於 **每產生一個新區塊, 就重新進行一次去中心化選主**.

> **PoW (Proof-of-Work, 工作量證明)**: Nakamoto (2008) 提出用於 Bitcoin 的去中心化共識機制. 所有礦工投入真實計算硬體與電力, 暴力競爭求解一道 "極難算出, 但極易驗證" 的密碼學雜湊謎題, 誰先解出答案就獲得當輪出塊權與獎勵.

> **Nonce (Number used ONCE, 一次性隨機數) 與 SHA-256**: SHA-256 是輸出 $256$-bit 不可預測雜湊值的密碼學雜湊函式. 由於候選區塊標頭裡的前一區塊雜湊 (`HashPrev`) 與交易清單的 Merkle Root 都已固定, 礦工只能不斷更換標頭裡名為 Nonce 的整數欄位並重算雜湊, 直到輸出值小於協議指定的難度門檻 (即開頭出現足夠數量的前導零).

PoW 謎題的數學條件如下:

$$
\mathrm{Hash}(\text{BlockHeader} \parallel \text{Nonce}) < \text{Target}
$$

#### 講義 P252 簡化 PoW Nonce 搜索步驟追蹤

假設簡化後的難度規則是 **輸出雜湊值必須以 `"00"` 開頭**, 固定標頭資料為 `"TxData...HashPrev"`:

1. 嘗試 `Nonce = 1` -> 計算雜湊得 `8b1a9953c461...` (不符 `"00"` 開頭 -> 失敗, 遞增 Nonce).
2. 嘗試 `Nonce = 2` -> 計算雜湊得 `f42c13d9a102...` (不符 `"00"` 開頭 -> 失敗, 遞增 Nonce).
3. 持續暴力遞增嘗試 `Nonce = 3, 4, ...` 直到第 42 次:
4. 嘗試 `Nonce = 42` -> 計算雜湊得 `00a1b839c314...` (**命中 `"00"` 開頭 -> 成功出塊!** 立刻向全網廣播新區塊).

![Proof-of-Work Nonce 暴力猜測與目標前導零範例 (成大講義 P252)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-pow-nonce.png)

圖 9.4 - PoW Nonce 謎題範例: 固定標頭下不斷遞增 Nonce, 直到 Nonce $= 42$ 命中前導 `"00"` 目標 (成大講義 P252).

> **Asymmetric Difficulty (非對稱難度)**: PoW 安全性的精髓. 找到合格 Nonce 需要投入海量算力嘗試上兆次雜湊 (讓攻擊者無力憑空偽造整條鏈); 但全球任何節點收到新區塊後, 只需執行 **一次雜湊運算** `Hash(Data + 42)` 即可瞬間確認答案是否以 `"00"` 開頭!

#### 產業重大演進: 從 PoW 轉向 PoS (P253)

然而 PoW 消耗國家等級的龐大電力, 推動了公鏈共識的現代演進:

> **PoS (Proof-of-Stake, 權益證明)**: 不靠燃燒電力比拼算力, 而是由節點鎖定 (質押) 加密貨幣作為保證金成為驗證者 (Validator), 協議依質押比例隨機選出出塊者並由驗證者群體投票確認區塊.

> **Slashing (經濟罰沒) 與 Finality (最終確定性)**: Slashing 指協議偵測到 PoS 驗證者作惡 (例如對同一高度簽署兩個衝突區塊) 時, 自動沒收銷毀其質押資金的懲罰機制. Finality 指一筆交易被永久鎖死在帳本上, 再也不可能被回滾翻盤的保證.

今日產業版圖對照 (P253):
- **Bitcoin (堅守 PoW)**: 依然堅持 PoW, 重視其經過十餘年實戰考驗的熱力學物理安全性與純粹去中心化.
- **Ethereum 與現代公鏈 (轉向 PoS)**: Ethereum 於 2022 年正式從 PoW 切換至 PoS, 而 Solana, Cardano 等新一代公鏈原生即採 PoS. 轉型帶來三大核心優勢:
  1. **能源效率 (ESG)**: Ethereum 切換為 PoS 後能源消耗驟降約 $99.95\%$.
  2. **主動經濟懲罰 (Slashing)**: 在 PoW 下協議無法遠端燒毀惡意礦工的礦機硬體; 在 PoS 下協議可直接罰沒銷毀惡意驗證者的質押資金.
  3. **可擴展性與快速最終性**: PoS 提供更穩定的出塊間隔與更快的交易 Finality, 為 Rollups 等進階擴容方案打下基礎.

### 3.2 雜湊串鏈, 全節點儲存分層與 Merkle Tree 輕節點驗證

礦工贏得共識後, 進入 Phase 4 儲存領域 (成大講義 P254-P256), 將區塊結構化寫入實體硬碟並透過密碼學樹保護完整性.

#### 區塊雜湊串鏈與骨牌抗篡改效應 (P254)

> **Block Header (區塊標頭) vs Block Body (區塊主體)**: 每個區塊拆為極輕量的標頭 (包含 `Hash(Prev Header)`, `Timestamp`, `Nonce`, `Merkle Root Hash`) 與裝載數千筆原始交易的主體.

每個新區塊都在標頭內嵌入 **前一個區塊標頭的雜湊值** (`Block 01 -> Block 02 -> Block 03`), 形成連鎖雜湊指標. 只要有人企圖竄改歷史上 `Block 01` 裡的任何一筆舊交易:
1. `Block 01` 的 `Merkle Root Hash` 立刻改變;
2. 連帶導致 `Hash(Header 01)` 徹底面目全非;
3. `Block 02` 標頭裡紀錄的 `Hash(Header 01)` 隨即對不上, 扯斷後續整條區塊鏈的雜湊連結!

![區塊雜湊串鏈結構: Block 01 -> Block 02 -> Block 03 (成大講義 P254)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-block-chaining.png)

圖 9.5 - 區塊雜湊串鏈: 每個 Block Header 嵌入前一個區塊的雜湊值與本塊 Merkle Root, 竄改歷史會引發連鎖雜湊斷裂 (成大講義 P254).

#### 全節點實體儲存的四層解剖 (P255)

一台 Full Node 並不會把所有資料全塞進同一套關聯式 SQL 資料庫, 而是依據存取模式精準拆成四層儲存技術:

> **Flat Files (`.blk`), World State 與 Chain Index**: 全節點硬碟上的三種持久化資料分工. Flat Files 以順序純二進位檔儲存原始歷史區塊; World State 儲存當前最新的帳戶餘額與合約變數; Chain Index 則記錄每個 Block Hash 對應到磁碟哪個 `.blk` 檔案的哪個位元組偏移量.

| 資料類別 | 儲存技術 | 工程選型理由 (P255) |
| --- | --- | --- |
| **Block Data (歷史帳本)** | 硬碟上的 Flat Files (如 `.blk` 檔) | 歷史區塊屬純追加不可變資料, Flat Files 針對順序寫入與節點同步時的大塊順序讀取最佳化 |
| **World State (當前現實快照)** | Key-Value DB (LevelDB / RocksDB) | 採用 [Chapter 06](06-leveldb-hbase.md) 的 LSM-Tree 引擎, 支撐執行交易時極高速的隨機查找與 Merkle Trie 狀態更新 |
| **Chain Index (區塊索引)** | Key-Value DB (LevelDB / RocksDB) | 快速將任意 `Block Hash` 映射至實體磁碟檔案偏移位置 |
| **Mempool (未確認交易)** | 節點主記憶體 (RAM) | 短暫易失資料, 需高頻依 Gas Fee 即時排序與增刪 |

#### Merkle Tree 雜湊聚合與輕節點驗證步驟 (P256)

一個完整區塊可能裝載數千筆交易 (數 MB), 手機錢包根本無法下載整條數百 GB 的完整帳本. **Merkle Tree** 同時解決了 "標頭壓縮" 與 "輕節點獨立驗證" 兩大難題:

> **Merkle Tree, Merkle Root 與 Merkle Proof**: 將區塊內所有交易各自雜湊成葉節點, 再兩兩成對雜湊層層往上合併, 最終濃縮成單一的 **Merkle Root** 放進僅 $80\text{ bytes}$ 的 Block Header. 輕節點只需向全節點索取從目標交易到樹根路徑上的 $O(\log N)$ 個兄弟節點雜湊 (即 **Merkle Proof**), 即可獨立驗證該筆交易是否確實存在於區塊中.

```text
                Root = Hash(H4, H5)
               /                   \
      H4 = Hash(H0, H1)       H5 = Hash(H2, H3)
       /            \           /            \
  H0=Hash(Tx0)  H1=Hash(Tx1)  H2=Hash(Tx2)  H3=Hash(Tx3)
```

![Merkle Tree 交易雜湊聚合結構 (成大講義 P256)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-merkle-tree.png)

圖 9.6 - Merkle Tree: 將區塊內交易兩兩雜湊匯聚為單一 Root 放入標頭, 讓輕節點僅憑 $O(\log N)$ 兄弟雜湊驗證交易存在 (成大講義 P256).

**手機輕節點驗證 `Tx0` 的完整步驟** (假設手機只存了包含可信 `Root` 的 Block Header):
1. 手機向某台全節點詢問: "請給我 `Tx0` 的 Merkle Proof."
2. 全節點不必回傳整份區塊, 僅需回傳路徑上缺漏的兄弟雜湊清單 **`[H1, H5]`** (對 $N$ 筆交易僅需 $\log_2 N$ 個雜湊, 即使 $N = 4{,}096$ 筆也只需 $12$ 個雜湊!).
3. 手機在本地依序重算:
   - `H0 = Hash(Tx0)`
   - `H4 = Hash(H0, H1)`
   - `Root' = Hash(H4, H5)`
4. 比對 `Root'` 是否等於本地標頭裡的 `Root`: 若完全相等, 便從密碼學上證明 `Tx0` 確實被打包進該區塊且內容一字未改!

### 3.3 PoW 分叉, CAP 取捨, 最長鏈原則與惡意篡改拒絕 (P257-P258)

在跨越全球的 P2P 網路中, 傳播延遲動輒數百毫秒甚至發生跨洲網路分區, 兩位誠實礦工幾乎同時各自挖出合法新區塊是必然發生的常態. PoW 區塊鏈怎麼處理寫入衝突? 講義 P257 直接用 [Chapter 05](05-consistency-replication-transactions.md) 的 CAP 定理給出答案:

> During a network Partition (P), Blockchain chooses Availability (A). Both sides continue to write blocks independently, causing a temporary Fork. When the network heals, consistency (C) is restored: nodes eventually adopt the Longest Chain (most cumulative PoW). The shorter chain is orphaned, and its transactions are rolled back to the Mempool.

> **Fork (分叉), Longest Chain Rule (最長鏈原則) 與 Orphaned Chain (孤鏈)**: 兩條合法區塊鏈分支同時出現即為分叉. 網路癒合後, 所有誠實節點依 **最長鏈原則** (精確而言是 **累積工作量最大 Most Cumulative PoW** 的分支) 執行 **鏈重組 (Chain Reorganization)** 歸隊至單一主鏈; 較短的敗北分支成為 **孤鏈 (Orphaned / Stale Chain)** 被丟棄.

![PoW 暫時分叉與最長鏈原則收斂 (成大講義 P257)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-pow-fork.png)

圖 9.7 - PoW 分叉與最長鏈原則: 分區癒合後累積工作量最大的 B 分支 (`Block 56 (B)`) 勝出, 較短的 A 分支成孤鏈且其未收錄交易退回 Mempool (成大講義 P257).

#### 分叉產生與癒合收斂的逐步追蹤

1. **分區期間雙邊並行出塊 (傾向 CAP 中的 AP)**: 全球網路在 `Block 53` 之後發生暫時分區. 不同於 Paxos/ZooKeeper 為了強一致 (CP) 讓少數派停擺, PoW 允許兩側持續出塊: 亞洲側挖出 `Block 54(A)` (含 `tx_alice`, `tx_shared`) 與 `Block 55(A)` (含 `tx_bob`); 歐美側算力較高, 同時獨立挖出 `Block 54(B)` (含 `tx_shared`), `Block 55(B)` 與 `Block 56(B)`.
2. **網路癒合與鏈重組 (收斂至最終一致性)**: 網路恢復互通後, 亞洲側節點收到歐美側廣播的 `54(B) -> 55(B) -> 56(B)`. 因為 B 分支累積了更大的總工作量 (同難度下高度更高), 誠實節點自動拋棄 A 分支改認 B 分支為唯一合法主鏈.
3. **孤鏈交易不會憑空蒸發**: 敗北的 A 分支 (`54(A), 55(A)`) 淪為孤鏈. 其中 `tx_shared` 早已收錄於勝出的 `54(B)`; 而僅在 A 分支出現的合法交易 `tx_alice` 與 `tx_bob` 會被節點 **安全退回 Mempool**, 等待後續 `Block 57+` 重新打包上鏈. 真正蒙受損失的是挖出孤塊的 A 分支礦工 (其區塊獎勵作廢).
4. **機率性最終性 (Probabilistic Finality)**: 上述重組證明在 PoW 鏈上, 交易剛進最新區塊並不代表絕對不可逆! 實務上收款方會等待數個後續確認區塊 (Confirmations, 如 Bitcoin 習慣等 6 個區塊) 讓落後分支反超的機率趨近於零.

#### 區分 "誠實網路分叉" 與 "惡意歷史篡改" (P258)

講義 P258 特別強調另一種截然不同的情況: 如果單一惡意節點 C 偷偷修改已確認的 `Block 99` 內容並向外廣播, 會發生什麼事?

1. 節點 C 修改交易資料後, `Block 99` 的 Merkle Root 與區塊雜湊值從合法的 `0000a1b2...` 變成違規的 `8f9c33d1...`.
2. 誠實節點 A 與 B 收到後各自驗算, 立刻發現密碼學雜湊規則不符 (或缺少合格 PoW), **直接拒收並隔離節點 C**, 迫使 C 丟棄無效鏈重新向誠實多數同步.

> **51% Attack (算力多數攻擊的安全邊界)**: 上述密碼學防線能瞬間擋掉算力不足的篡改者; 但必須牢記 PoW 的根本前提 — 若攻擊者掌控全網超過 $50\%$ 的總算力, 它便能秘密重算出一條 **密碼學完全合法且累積工作量更大** 的替代分支, 發布後利用最長鏈原則覆寫近期歷史達成雙花攻擊!

![誠實節點以密碼學雜湊拒絕並隔離惡意篡改區塊 (成大講義 P258)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-tampering-rejection.png)

圖 9.8 - 拒絕惡意篡改: 節點 C 擅改過去資料導致 Block 99 雜湊不符規則, 誠實節點 A, B 立刻密碼學拒收並隔離之 (成大講義 P258).

### 3.4 區塊高度 Watermark 與 Headers-First 同步最佳化 (P259-P260)

一台剛上線或剛從斷線恢復的新節點, 如何有效率地追平最新進度?

> **Block Height (區塊高度)**: 從創世區塊 (Block 0) 起算到目前鏈尾的連續區塊總數, 扮演類似 [Chapter 08](08-kafka-stream-processing.md) Kafka High Watermark (Offset 水位線) 的全域進度標記.

#### 步驟一: 透過 Block Height 宣告進行平行分段同步 (P259)

1. 停在 `Height 100` 的 Node X 在 P2P Gossip 中聽到鄰居 Node Y 與 Node Z 都宣告 `"I am at Height 105!"`.
2. 因為區塊透過雜湊環環相扣, Node X 可以安全推斷 Y 與 Z 都完整持有 `Block 0..105`.
3. Node X 立刻平行分工: 向 Node Y 請求 `Block 101-103`, 同時向 Node Z 請求 `Block 104-105`, 加速追上最新高度.

![Block Height 作為網路同步水位線 (成大講義 P259)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-block-height-sync.png)

圖 9.9 - 區塊高度同步: Node X 聽到 Peers 廣播高度 105 後, 平行向 Y 與 Z 分段拉取遺漏區塊 `101-105` (成大講義 P259).

#### 步驟二: Headers-First Synchronization (標頭優先同步, P260)

> **Headers-First Synchronization (標頭優先同步)**: 現代公鏈將輕量 Block Headers ($80\text{ bytes}$) 與龐大交易主體 ($1$ 至 $4\text{ MB}$) 解耦下載的同步最佳化技術.

如果逐塊串行下載完整區塊, 只要某一台 Peer 網速慢就會卡死整條下載鏈. 現代節點拆成兩步驟:

1. **Step 1 — 循序下載輕量 Headers**: 先循序抓回僅 $80\text{ bytes}$ 的連續 Block Headers (`Header 100 -> 101 -> 102 -> 103`), 瞬間完成整條 PoW 雜湊鏈驗證並鎖定最長鏈的密碼學藍圖.
2. **Step 2 — 多節點非同步平行下載 Tx Bodies**: 手握藍圖後, 同時向多台不同 Peer **亂序平行** 拉取沉重的交易主體 (`1-4 MB`), 收到後用對應標頭裡的 `Merkle Root` 逐一驗收, 徹底消除串行網路瓶頸!

![Headers-First Synchronization: 先循序驗 80B 標頭再平行載交易主體 (成大講義 P260)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-headers-first-sync.png)

圖 9.10 - Headers-First Sync: Step 1 循序下載 80-byte Headers 快速確認最長 PoW 鏈藍圖, Step 2 再向多節點非同步平行下載 1 至 4 MB 的交易主體 (成大講義 P260).

---

## 4. Phase 5: 智能合約的託管機制, 被動觸發與確定性執行 (P261-P266)

前四個領域已經能無信任地記錄 "Alice 轉 5 ETH 給 Bob". 而 Phase 5 帶來了區塊鏈最具變革性的能力: 把一段公開透明, 沒有任何個人能私自竄改的程式碼直接部署上鏈, 實現 **"Code is Law"** 的自動執行.

### 4.1 智能合約生命週期, 程式碼範例與數位託管 (P261-P264)

> **Smart Contract (智能合約)**: 永久儲存在區塊鏈帳本上的程式碼, 當預設條件透過交易觸發滿足時, 自動無信任地執行資產轉移或狀態更新.

> **Sandboxed VM (沙盒虛擬機, 如 EVM / NeoVM)**: 運行在每台全節點與礦工內部的隔離執行環境. 它隔離外部作業系統與網路, 負責執行智能合約位元組碼並精確計量每條指令消耗的 Gas.

> **Digital Escrow (數位託管 / 數位金庫)**: 智能合約取代傳統收費仲介 (例如抽取 $5\%$ 佣金的 Kickstarter 平台), 直接把贊助資金實體鎖定在合約位址中, 直到程式碼檢查條件成立才放行撥款或解鎖退費.

#### 智能合約的四階段生命週期 (P262)

1. **Deploy (一次性部署)**: 開發者送出一筆內含合約程式碼的交易上鏈.
2. **Stored on Ledger (永久上鏈)**: 交易進塊後, 合約獲得一個永久不可竄改的鏈上位址 (例如 `0xABC...`).
3. **Trigger (隨時反覆觸發)**: 往後任何一般使用者都能送交易到 `0xABC...` 呼叫合約函式 (就像反覆往自動販賣機投幣一樣, 部署一次, 觸發無數次).
4. **Execute (全球所有全節點重複執行)**: 合約 **絕不是** 跑在某一台單一雲端主機上, 而是由全球 **每一台 Full Node 與 Miner Node** 各自在本地的沙盒 VM 裡獨立重演執行一遍, 以確保每個人算出的新狀態完全一致!

#### 群眾募資合約程式碼與數位託管流程 (P263-P264)

以講義 P263 的 `KickstarterContract` (`FundingGoal = 10000`) 為例:

```csharp
using Neo.SmartContract.Framework;

namespace Neo.SmartContract {
    public class KickstarterContract : SmartContract {
        static readonly int FundingGoal = 10000;

        // 截止時間過後，由任何外部使用者或創作者送出交易觸發
        public static bool FinalizeCampaign(int currentBalance) {
            // 全球每一台全節點的 VM 皆確定性地執行這段判斷
            if (currentBalance >= FundingGoal) {
                // 達標：自動將鎖定資金轉給創作者
                return Transfer(ContractAddress, CreatorAddress, currentBalance);
            } else {
                // 未達標：解鎖資金供贊助者自行提領退費
                return EnableRefunds();
            }
        }
    }
}
```

贊助資金的實際託管流向 (P264):
1. `Backer A` 送出 `5 ETH`, `Backer B` 送出 `5 ETH` 呼叫合約存入資金 — 這不是口頭承諾, 資金會 **實際鎖定在合約位址 `0xABC...`** 中.
2. 合約同時在其專屬鏈上狀態 (State) 寫入 `balances[BackerA] = 5`, `balances[BackerB] = 5`, `TotalPool = 10 ETH`.
3. 在截止期限與條件滿足之前, 無論創作者還是贊助者本人都動不了金庫裡的任何一毛錢; 達標則自動撥給創作者, 失敗則開放贊助者提領退費.

![Smart Contract 作為數位金庫託管贊助資金與內部狀態 (成大講義 P264)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-smart-contract-escrow.png)

圖 9.11 - 數位託管 (Digital Escrow): 贊助資金實體鎖定在合約位址 `0xABC...` 並於鏈上狀態紀錄各筆出資, 達標自動撥款否則開放退費 (成大講義 P264).

### 4.2 被動觸發特性: 為什麼沒有 Cron Jobs? (P265)

初學智能合約最容易掉進一個直覺陷阱: "既然合約裡寫了週五截止未達標就退費, 那到了星期五午夜, 區塊鏈會自動醒來把錢退給大家嗎?" 講義 P265 給出斬釘截鐵的否定答案:

> Blockchains are entirely passive (reactive). They lack built-in timers or cron jobs. A contract cannot execute itself.

> **Reactive / Passive Nature (被動觸發特性) 與 Cron Job**: Cron Job 是傳統作業系統用來定時自動喚醒程式的排程器. 區塊鏈協議層刻意 **完全不內建任何計時器或定時排程**, 合約永遠處於休眠狀態, 唯有收到外部交易呼叫才會醒來執行.

> **Keeper Bot (鏈下自動化喚醒機器人) 與 Block Timestamp (區塊時間戳)**: Keeper Bot 是獨立運行在鏈下伺服器, 專門監控時間或價格條件並在時機成熟時付 Gas 代發喚醒交易的自動化程式. Block Timestamp 則是寫死在區塊標頭中, 全網共識認可的區塊出塊時間.

**為什麼區塊鏈不設計內建定時器?** 有兩個核心分散式系統原因:
1. **防止資源濫用 (DoS) 與 Gas 付費歸屬**: 執行合約會消耗全球數萬台全節點的 CPU, 每一筆運算都必須有明確的外部發起者支付 Gas 買單; 沒有交易發起者就沒人付 Gas.
2. **共識排序確定性**: 所有狀態改變都必須精確綁定在某一筆進了區塊的交易上, 全球節點才能對 "在哪個時間點執行了這段邏輯" 達成一致.

因此, 鏈上所有 "時間條件邏輯" 實際上靠兩步驟運作 (P265):
1. **外部戳動 (The Poke)**: 星期五截止時間一過, 合約依然原地不動. 直到星期六早上, 必須由 **任何外部參與者 (External Actor)** — 例如想領款的創作者, 想退費的贊助者或鏈下 Keeper Bot — 主動送出一筆附帶 Gas Fee 的外部交易呼叫 `FinalizeCampaign()`.
2. **區塊時間戳驗證 (Validation)**: 合約被喚醒後, VM 讀取打包該筆交易的當前 **Block Timestamp (星期六)**, 檢查 `CurrentTime > Deadline` (星期六 > 星期五) 確實成立後, 才執行撥款或呼叫 `EnableRefunds()`! (若有人在星期四就偷跑發交易戳它, 因為 `CurrentTime <= Deadline`, 條件不符便拒絕撥款.)

![智能合約被動觸發機制: 無 Cron Job, 須由外部交易喚醒並查區塊時間戳 (成大講義 P265)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-smart-contract-reactive.png)

圖 9.12 - 智能合約被動觸發 (No Cron Jobs): 週五截止後合約保持靜止, 須由外部參與者在週六送出付費交易喚醒並比對 Block Timestamp 才執行撥款或退費 (成大講義 P265).

### 4.3 確定性執行與非確定性來源反例 (P263 延伸)

講義 P263 強調沙盒 VM 的一條絕對鐵律:

> **Deterministic Execution (確定性執行)**: 給定完全相同的輸入交易與前序世界狀態, 地球上每一台節點的沙盒 VM 都必須算出 **分毫不差的相同輸出與新狀態**.

**如果不強制確定性會發生什麼災難?** 假設允許智能合約直接對外部交易所發起 `HTTP GET https://api.exchange/eth-usd` 或讀取本機系統時鐘 `Date.now()` 來決定是否清算貸款:

1. 東京的 `Miner 1` 在 12:00:00.1 執行該交易, 外部 API 回傳 `ETH = 2,999 USD` (觸發清算), `Miner 1` 算出新狀態雜湊 `StateRoot_A` 並打包出塊.
2. 兩秒後, 紐約的 `Full Node 2` 收到區塊並照規矩在本地 VM 重演驗證這筆交易, 此時匯率跳動為 `ETH = 3,002 USD` (不觸發清算, 甚至剛好遇到 HTTP 503 逾時!), 算出截然不同的 `StateRoot_B`.
3. 更糟的是, 三年後一台新加入的全節點從創世區塊同步重演歷史時, 那家交易所 API 早就關站了!

只要全網節點重演同一筆交易的結果差了 1 bit, 誠實節點便會彼此拒收合法區塊, 導致 **全網共識永久分裂**! 因此所有合約沙盒 VM 均嚴格封鎖非確定性來源並改用確定性替代方案:

> **Oracle (預言機) 與 VRF (Verifiable Random Function, 可驗證隨機函式)**: Oracle 是架起鏈外世界與鏈上帳本的橋樑服務, 它先在鏈下抓取股價或天氣數據, 再發起一筆標準鏈上交易將數值寫進區塊, 使該數值變成帳本上全網一致的確定性輸入. VRF 則提供可被密碼學驗證的確定性隨機數協議.

- **禁止讀取本機系統時鐘** -> 改用寫入區塊標頭的共識 `Block Timestamp`.
- **禁止直接發起外部網路請求** -> 改由鏈下 **Oracle** 先將外部資料透過交易寫入區塊, 讓十年後重演也讀到相同數值.
- **禁止使用硬體真隨機數或平台相依浮點數** -> 改用確定性定點整數運算與 VRF / Commit-Reveal 協議.

### 4.4 Phase 4 vs Phase 5: 帳本與世界狀態的邏輯分離 (P266)

合約裡的 `balances[BackerA] = 5` 狀態儲存, 與 Phase 4 的區塊鏈帳本是同一份資料嗎? 講義 P266 用銀行類比給出最精準的區分:

> **The Ledger (歷史帳本) vs The World State (世界狀態)**: 兩者雖然存在同一台全節點的硬碟裡, 邏輯上完全分離. Ledger 是不可變, 純追加的 **銀行交易收據簿** (永久記錄 `"Alice sent 5 ETH"` 等每一筆歷史); World State 則是可變的 **當前資產負債表快照** (記錄此刻 `Alice = 0 ETH`, `ContractA = 10 ETH`, 通常存於 LevelDB/RocksDB).

因為沙盒 VM 具備嚴格確定性, 即使把全節點本地的 World State 資料庫整個刪光, 只要從創世區塊開始把整條 Ledger 依序重新餵進 VM 執行一遍, 必定能重建出與原本分毫不差的當前 World State!

![Phase 4 不可變歷史帳本 Ledger 與 Phase 5 可變快照 World State 的分離 (成大講義 P266)](https://raw.githubusercontent.com/johnson931128/Distributed-System/main/assets/diagrams/ch09-ledger-vs-worldstate.png)

圖 9.13 - Ledger 與 World State 的邏輯分離: Phase 4 帳本永久記錄歷史交易收據, Phase 5 VM 確定性執行區塊來更新可變的 World State 餘額快照 (成大講義 P266).

---

## 5. 傳統資料庫 vs 區塊鏈, 分類版圖與全學期總結 (P267-P270)

### 5.1 傳統資料庫與區塊鏈的本質差異 (P267)

> **ACL (Access Control List, 存取控制清單)**: 傳統資料庫由中央管理員維護的權限表, 決定哪個帳號可以讀寫哪張資料表.

| 比較面向 | Traditional Databases (傳統資料庫) | Blockchains (區塊鏈) |
| --- | --- | --- |
| 管理與控制權 | 中央管理者與單一機構控制 | 無單一管理者或中央權威 |
| 存取權限 | 基於 ACL 與權限控管 | 公鏈允許任何人匿名參與讀取與驗證 |
| 密碼學所有權 | 資料紀錄缺乏內建密碼學所有權鏈 | 完整數位簽章與歷史所有權追溯 ("Your Keys = Your Data") |
| 效能與吞吐量 | 極高吞吐量, 毫秒級低延遲 | 天生較慢 (受限於全球共識與全節點重複執行) |

### 5.2 公有鏈, 私有鏈與聯盟鏈分類與應用版圖 (P268-P269)

並非所有場景都需要完全匿名的公鏈. 實務上依節點准入權限分為三大類 (P268):

> **Permissionless (無須許可), Permissioned (許可制) 與 Federated (聯盟制)**: Permissionless 允許地球上任何人匿名加入擔任節點; Permissioned 由單一中央管理員審批誰能運行節點; Federated 則由一組預先核准的跨機構聯盟共同運行驗證節點.

> **DeFi (Decentralized Finance, 去中心化金融) 與 DAO (Decentralized Autonomous Organization, 去中心化自治組織)**: 建構在公鏈智能合約之上的開放金融協議 (如去中心化借貸與交易) 與鏈上投票治理組織.

| 特徵 | Public Chain (公有鏈) | Private Chain (私有鏈) | Consortium Chain (聯盟鏈) |
| --- | --- | --- | --- |
| 准入與節點權限 | **Permissionless**: 任何人皆可匿名運行輕/全/礦工節點 | **Permissioned**: 中央管理者指定誰能運行驗證節點 | **Federated**: 僅預先核准的跨機構組織能運行驗證節點 |
| 去中心化與效能 | 去中心化高, 效能慢 (需 PoW/PoS) | 去中心化低, 效能快 (受信任環境) | 去中心化中, 效能中至快 |
| 典型應用 | 加密貨幣, 全球 DeFi, 公開 DApps | 企業內部安全稽核與資料庫管理 | 跨境支付結算, B2B 供應鏈追蹤 |
| 代表專案 | Bitcoin, Ethereum, Solana | 企業內部 Hyperledger Fabric | R3 Corda, Quorum, 跨企業 Fabric |

對照講義 P269 的三大真實世界生態系版圖:
1. **價值儲存與數位黃金**: **Bitcoin (BTC)** — 公鏈先驅, 主打去中心化, 抗審查的價值儲存資產.
2. **全球智能合約平台 (Web3 & DeFi)**: **Ethereum (ETH)** 為智能合約, DeFi, 代幣化與 DAO 的核心樞紐; **Solana (SOL)** 與 **Binance Smart Chain (BSC)** 則針對低延遲, 低手續費的消費級 DApps 與高頻交易最佳化.
3. **企業與 B2B 許可制網路**: **Hyperledger Fabric** (由 Linux Foundation 託管, 獲 Walmart, Maersk 用於供應鏈與庫存追蹤) 與 **R3 Corda** (專為金融業跨行協議與跨境結算打造, 強調嚴格資料隱私).

### 5.3 區塊鏈五要點總結與全學期知識鏈總覽 (P270)

講義 P270 以五個核心特質為區塊鏈定調:
- **Architecture (五域架構)**: 跨越 User, Network, Miner, Storage 與 Execution 領域的分散式平台.
- **Workflow (讀寫非對稱)**: 讀取免費且直接; 寫入必須經歷 ECC 簽章, P2P Gossip 與全域共識.
- **Immutability (不可竄改性)**: 確認上鏈的資料構成抗篡改的追加式日誌.
- **Ownership (資產主權)**: 私鑰即所有權 ("Your Keys = Your Data").
- **Distributed Theory (理論取捨)**: 分區期間優先保證可用性 (A) 並靠最長鏈收斂至最終一致性 (Eventual Consistency).

回望整學期從 P1 到 P270 的知識脈絡, 每一章都在回答上一章留下的工程問題:
- [Chapter 01](01-logical-clocks-checkpointing.md): 沒有全域實體時鐘時, 用 Lamport/Vector Clocks 捕捉因果關係, 用 Chandy-Lamport Marker 拍出一致全域快照與恢復線.
- [Chapter 02](02-fault-tolerance-paxos-raft.md) & [Chapter 03](03-zookeeper.md): 面對非同步故障與 FLP 限制, 用 Majority Quorum 與 Paxos/Raft/ZAB 確立單一操作順序, 並在 ZooKeeper 之上組裝設定管理與無驚群分散式鎖.
- [Chapter 04](04-peer-to-peer-gossip.md): 撤除中心伺服器後, 用 Gossip 流行病式擴散與 Chord $O(\log N)$ DHT 在開放對等網路定位資料.
- [Chapter 05](05-consistency-replication-transactions.md): 在多副本讀寫與跨節點多紀錄更新之間, 權衡 Strict/Sequential/Causal/Eventual 一致性光譜, 並以 ACID Isolation, 2PL/OCC/MVCC 與 2PC 守護交易正確性.
- [Chapter 06](06-leveldb-hbase.md), [Chapter 07](07-hdfs-mapreduce-yarn-spark.md) & [Chapter 08](08-kafka-stream-processing.md): 面對硬碟物理瓶頸與海量資料, 用 LSM-Tree 與 Bloom Filter 擊破寫入放大, 用 HDFS/MapReduce/YARN/Spark Lineage 承載大數據批次與迭代計算, 再以 Kafka `sendfile()` 零拷貝與 Changelog 還原實現即時有狀態串流.
- **本章 (Chapter 09)**: 當信任邊界徹底瓦解, 將 P2P Gossip, LSM-Tree (World State), Watermark 同步與密碼學共識融為去中心化不可變帳本與確定性智能合約平台.

---

## 6. 英文選擇題與逐項解析

### Q1 - PoW Forks and the Longest Chain Rule

During a temporary network partition in a Proof-of-Work blockchain, Branch A mines up to Block 55 (containing valid transaction `tx_alice`) while Branch B mines up to Block 56 (same per-block difficulty, without `tx_alice`). Once the partition heals, what happens?

- A. Honest nodes permanently keep both tips active so both branches stay valid forever.
- B. Honest nodes adopt Branch B as the winning chain (most cumulative PoW); Branch A becomes orphaned, and valid unincluded transactions like `tx_alice` are returned to the Mempool.
- C. A centralized Clearing House chooses Branch A and permanently deletes `tx_alice`.
- D. Mining halts on both sides during the partition because PoW prioritizes CP over AP.

**答案: B.** A: 網路癒合後全網收斂至單一主鏈, 不會永久雙鏈並存. B: 依最長鏈原則 (最大累積工作量), B 分支勝出, A 分支成孤鏈且其未收錄合法交易退回 Mempool 等待重新打包. C: 公鏈無中央清算機構. D: 分區期間 PoW 允許兩側持續出塊, 傾向可用性與最終一致性 (AP).

### Q2 - Reactive nature of Smart Contracts

A crowdfunding smart contract specifies a deadline of Friday 23:59. Friday passes with funding below the goal, yet no refunds occur at Saturday 00:00. Why?

- A. Because blockchains are passive/reactive and have no built-in timers or cron jobs; an external actor (creator, backer, or bot) must send a gas-paying transaction to trigger the contract, which then validates the current Block Timestamp.
- B. Because smart contracts execute only once during deployment and cannot be called afterward.
- C. Because funds are never actually locked at the contract address.
- D. Because Block Timestamps cannot be read by a smart contract VM.

**答案: A.** A: 精確對應講義 P265 的被動觸發 (The Poke) 與區塊時間戳檢查. B: 部署為一次性, 往後可透過交易反覆觸發執行. C: 資金確實鎖定在合約數位託管位址中. D: VM 正是讀取共識區塊時間戳進行期限驗證.

### Q3 - Deterministic execution of Smart Contracts

Why must a Smart Contract Virtual Machine prohibit contracts from directly invoking external HTTP APIs or reading a node's local wall-clock time?

- A. Because external HTTP APIs return data too quickly for a blockchain to process.
- B. Because every Full Node and Miner worldwide must independently re-execute the transaction and arrive at the exact same World State; non-deterministic inputs would yield divergent states across nodes and break consensus.
- C. Because smart contracts execute exclusively on mobile Light Nodes.
- D. Because determinism removes the need for ECDSA signatures on write transactions.

**答案: B.** A: 真正問題是不同節點在不同時刻取得不同結果 (甚至歷史重演時 API 已變動或下線). B: 全球全節點獨立重演驗證同一狀態轉換, 必須確保給定相同輸入必得完全相同輸出. C: 輕節點不執行完整合約, 全節點與礦工才執行. D: 寫入授權仍必須依靠 ECDSA 數位簽章.

### Q4 - Merkle Tree and Light Node verification

How does a Merkle Tree allow a mobile Light Node to verify that transaction `Tx0` was included in a block without downloading the entire block body?

- A. The Light Node runs PoW mining on every transaction in history.
- B. The Light Node stores only Block Headers (with Merkle Roots) and verifies `Tx0` using $O(\log N)$ sibling hashes (a Merkle Proof) to recompute and match the trusted Merkle Root.
- C. The Merkle Tree encrypts every user's private key inside the header.
- D. The Merkle Tree prevents temporary forks from ever happening during network partitions.

**答案: B.** A: 這是礦工與全節點工作, 非輕節點. B: 只需兄弟節點雜湊重算比對標頭中的 Merkle Root 即可完成包含性驗證. C: Merkle Tree 用於雜湊摘要聚合, 非私鑰加密. D: 分叉源於網路延遲與多礦工競爭, 由最長鏈原則收斂.

### Q5 - Ledger vs World State

In a Full Node's architecture, what is the logical distinction between the Ledger (Phase 4) and the World State (Phase 5)?

- A. The Ledger is a mutable balance sheet stored in RAM, while the World State is an immutable history of flat `.blk` files.
- B. The Ledger is the immutable, append-only history of all blocks and transactions, whereas the World State is the mutable current snapshot (account balances and contract storage, commonly backed by LevelDB/RocksDB) updated deterministically by the VM.
- C. Both refer to the unconfirmed transactions waiting in the Mempool.
- D. Only Light Nodes store the World State.

**答案: B.** A: 定義完全相反. B: 正確區分不可變收據簿 (Ledger) 與可變資產負債快照 (World State). C: Mempool 存的是尚未打包上鏈的待確認交易. D: 輕節點僅存 Block Headers, 全節點才維護完整 World State.

---

## 7. 來源與投影片對照

| 講義頁碼 | 主題 | 算例與圖解 |
| --- | --- | --- |
| P241-P243 | 去中心化帳本與五域讀寫工作流 | 圖 9.1, Read (免費直查) vs Write (五域全路徑), 軟體堆疊表 |
| P244-P250 | ECC/ECDSA 簽驗, `ethers.js`, 節點分類與 Mempool | 圖 9.2-9.3, $256$-bit ECC vs $3072$-bit RSA, Light/Full/Miner, Gas 誘因 |
| P251-P253 | 多重寫入者, PoW Nonce 謎題與 PoS 演進 | 圖 9.4, 前導 `"00"` 原例 (Nonce $= 42$), PoS 節能 $99.95\%$ 與 Slashing |
| P254-P256 | 區塊雜湊鏈, 全節點儲存分層與 Merkle Tree | 圖 9.5-9.6, Flat `.blk` + LevelDB/RocksDB, `Tx0` 僅憑 `[H1, H5]` 驗證 |
| P257-P260 | PoW 分叉, 最長鏈原則, 篡改拒絕與 Headers-First Sync | 圖 9.7-9.10, Block 53 分叉重組與 `tx_alice`/`tx_bob` 退回 Mempool, 51% 邊界 |
| P261-P266 | Smart Contract 託管, 被動觸發, 確定性執行與帳本/狀態分離 | 圖 9.11-9.13, `KickstarterContract` 週五截止 + 週六喚醒, 外部 API 分叉反例 |
| P267-P270 | 傳統 DB vs Blockchain, 公/私/聯盟鏈, 生態系與全學期總覽 | Public / Private / Consortium 比較表, Bitcoin/Ethereum/Fabric/Corda |

- 成大講義: Prof. Hung-Chang Hsiao, *Distributed Systems* (Fall 2026), `reference/整包.pdf` P239-P270.
- 經典論文與文件背景: Nakamoto (2008) *Bitcoin: A Peer-to-Peer Electronic Cash System*; Buterin (2014) / Wood (2014) Ethereum Whitepaper & Yellow Paper (EVM 確定性執行與狀態轉換模型); Merkle (1987) 數位簽章與 Merkle Tree 認證結構.

執行 `python3 tools/verify-remaining-chapters.py` 可核算本章的 Merkle Proof 包含驗證, 簡化 PoW Nonce 搜索, 分叉最長鏈重組退回 Mempool 與被動智能合約條件檢查模擬.
