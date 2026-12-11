# PC TRPG／類 TRPG、VTT 與傳統跑團：流程、機制、設計與技術架構研究

> **研究日期：2026-12-11（UTC）**　｜　**用途：產品／系統設計討論，不是完整市場普查**
>
> 本文把「PC 端 TRPG」拆成三種不同產品：桌上規則改編的單機／多人 CRPG、借用 TRPG 表達法的敘事型 RPG，以及協助真人跑團的 VTT（Virtual Tabletop）。它們共享一些遊戲概念，但不是同一種產品，也不應直接共用全部規則或技術架構。

## 0. 摘要與設計假設

**核心結論：TRPG 的底層不是戰鬥，而是「玩家提出意圖 → 主持人／規則判斷不確定性與代價 → 產生結果與後果 → 更新共同世界狀態」的循環。**戰鬥只是其中較結構化的一種狀態。

在目前沒有指定「單機 CRPG、多人 CRPG，或線上跑團工具」的前提下，本文的簡化方案**先假設目標是輔助真人主持人的線上 VTT**。原因是：桌上遊戲把自由輸入交給主持人處理；VTT 可先自動化骰點、角色卡、場景、日誌與同步，不必先寫出所有可能的劇情分支。若目標是單人劇情遊戲，請改採第 8.5 節的 CRPG 分支，不要把 VTT 架構直接搬過去。

第一性原理推導出的最小遊戲循環：

```text
共同情境／世界狀態
  → 玩家宣告「想達成什麼、打算怎麼做」
  → 判斷是否需要擲骰／檢定（結果是否不確定、失敗是否有意義）
  → 指定規則版本並結算結果
  → 施加後果、更新角色／場景／任務狀態
  → 主持人敘述新情境，進入下一個選擇
```

建議的產品底線：

1. **核心流程先於完整規則百科**：先完成一場可保存、可復原的短團，再擴充職業、法術、怪物與地圖。
2. **規則系統可替換**：D&D、Pathfinder、Blades in the Dark 的檢定語義不同，不能只做一個「骰一下、成功／失敗」的硬編碼引擎。
3. **主持人保留裁量權**：線上工具先解決記錄和同步，不預設用自動化取代主持人。
4. **服務端是多人狀態的權威來源**：權限、骰點、狀態變更、保存與重連都不能只信任瀏覽器端。
5. **先決定產品邊界與授權**：採用規則 SRD 不代表可直接使用完整品牌、美術、設定或未授權書籍內容。

---

## 1. 研究方法與交叉比對

### 1.1 多代理式研究線

本次環境沒有可呼叫的獨立子代理執行器，因此不把平行工具搜尋冒稱為真正的多個自主代理。實際採用的是**四條獨立研究線並行搜尋，再以相同問題交叉核對**，屬多代理式交叉審查：

| 研究線 | 主要問題 | 核對樣本 |
|---|---|---|
| A. 傳統桌上規則 | 何時需要擲骰？結果如何轉成後果？ | D&D SRD、Pathfinder 2e Remaster、Blades in the Dark |
| B. PC 遊戲改編 | 電腦怎麼接管回合、世界狀態和劇情回應？ | Baldur’s Gate 3、Solasta、Pathfinder: Wrath of the Righteous、Disco Elysium |
| C. VTT／工具平台 | 哪些工作應由工具做、哪些仍交給主持人？ | Roll20、Foundry VTT、Owlbear Rodeo |
| D. 條件與風險 | 規則授權、平台規格、多人權限、內容安全有哪些硬限制？ | D&D SRD 授權頁、官方遊戲規格／開發文章、Session Zero 資源 |

### 1.2 各線交叉後的共識與分歧

- **共識：**場景、行動意圖、結算、後果、更新狀態是共同骨架。D&D 以 d20 對 DC、PF2e 以四階結果、Blades 以骰池加 position/effect 表達風險與效果；它們共同支持「檢定只在不確定且值得承擔代價時發生」，但結算語義不同。[R1][R2][R3][R4]
- **共識：**真人跑團和 CRPG 的最大差異不是畫面，而是**誰處理未預先寫好的輸入**。真人團有主持人即時裁決；CRPG 要把可行動作、反應內容和世界轉移事先寫成資料或程式。VTT 通常只減少記錄／同步成本，仍讓主持人處理語意與裁定。[R5][R6][R7]
- **分歧：**回合制不必然是最佳節奏。Owlcat 說明《Wrath of the Righteous》原先按即時暫停（RTwP）設計和平衡，之後再增加回合制選項；兩種模式服務不同節奏，但同時維護會增加 UI、預測和測試成本。[R8]
- **分歧：**規則忠實度與遊戲可玩性不是同一指標。《Solasta》開發者描述以桌上規則為基礎、用可編輯規則資料與部分硬編碼核心折衷；《Baldur’s Gate 3》使用 5e 規則基礎與自家 Divinity 4.0 引擎。這證明「忠實改編」要在產品中落地，仍須按媒介與範圍做明確取捨。[R9][R10]
- **限制：**各產品未公開的內部技術不臆測。例如 Roll20 公開了瀏覽器 VTT 和功能，但本文不據此推定其後端框架；Solasta 開發者文章有提 Unity 與 ScriptableObjects，故可以引用其規則資料做法。[R6][R9]

---

## 2. 樣本對照：流程、機制、設計與技術含義

### 2.1 桌上規則／傳統跑團

| 樣本 | 流程／核心機制 | 設計意義 | 對軟體設計的含義 |
|---|---|---|---|
| **D&D 5e SRD 5.2.1** | d20 Test 加相關修正值，對照 DC／AC；SRD 5.2.1 是更新至 2024 核心規則內容的版本。 | 容易教學、結果可預測，主持人仍決定何時要求檢定及如何敘述。 | `rulesetId + version` 必須是明確資料；不要把 2014 SRD 5.1 和 2024 更新後的 5.2.1 混為同一規則版本。SRD 5.2.1 並不等於整套 D&D IP。[R1][R2] |
| **Pathfinder 2e Remaster** | 依場景切換探索、遭遇、休整；遭遇回合每位角色有 3 個動作與反應。檢定使用 d20，結果可為大成功／成功／失敗／大失敗。[R3][R4] | 動作成本清楚，玩家可組合移動、攻擊、防禦與技能；決策密度高。 | 引擎要知道動作成本、觸發條件、效果持續時間、條件狀態與結果階級；這不能只靠自由文字欄位。[R4] |
| **Blades in the Dark** | 行動骰池依角色行動評級決定；主持人給 position（controlled／risky／desperate）和 effect（limited／standard／great），骰出 1–3、4–5、6 等結果；玩家可抵抗後果，進度可用 clocks 追蹤。[R5] | 把「冒多大風險」和「能做到多大效果」分開，混合成功可以推進故事而非卡死。 | `Outcome` 不應只有布林值；規則介面須可回傳階級、代價、進度、資源變化與主持人覆寫。[R5] |
| **傳統真人跑團（跨系統）** | 團前 Session Zero 對齊題材、節奏、角色、排程、規則與內容界線；遊戲中主持人描述情境、玩家宣告意圖、判定或檢定、敘述後果；團後記錄狀態並準備下一次。[R3][R5][R20] | 主持人是即時裁判、世界模擬器與共同敘事者。玩家可提出未預設的解法。 | 工具應提供「裁定後更新」和手動覆寫，不該要求每個玩家意圖都先有固定按鈕；同時要支援主持人私密資訊與安全工具。[R7][R20] |

### 2.2 PC 端 TRPG／類 TRPG 遊戲

| 樣本 | 看得到的遊戲做法 | 技術／設計教訓 | 邊界與代價 |
|---|---|---|---|
| **Baldur’s Gate 3** | 官方說明以 D&D 5e 為規則基礎，使用 Divinity 4.0 引擎；官方宣傳強調選擇會影響世界。[R10] | 有了引擎與有限但豐富的世界狀態後，能把骰點、場景互動、戰鬥與劇情反應落在同一模擬世界中。 | 是授權、長期製作與龐大內容工程，不等於可直接複製規則書／角色／美術的技術模板。官方最低 PC 規格列 8 GB RAM、150 GB SSD；推薦 16 GB RAM，代表 3D 大型 CRPG 的資產／硬體成本不可當成 VTT 的預設。[R11] |
| **Solasta: Crown of the Magister** | 以 D&D SRD 5.1 為基礎的回合制戰術 RPG；官方開發日誌說使用 Unity、ScriptableObjects 與規則資料編輯工具，種族／職業／物品／法術等可資料化，但核心規則仍有硬編碼。[R9][R12] | 實務上的折衷：穩定核心邏輯寫成程式，內容變體做成資料；規則工具、垂直移動與光照等高風險系統要早期驗證。 | 不是「所有規則都做成通用腳本」；抽象過頭會拖慢 MVP，硬編碼過多則增加內容擴充成本。官方 Steam 頁最低配置列 8 GB RAM、30 GB 空間、DirectX 11。[R12] |
| **Pathfinder: Wrath of the Righteous** | 同時提供 RTwP 與回合制；開發者說明原先按 RTwP 設計及平衡，再增加回合制，並補上路徑預覽、借機攻擊提示等工具。[R8] | 同一規則的節奏可由 UI／時間模型改變；模式不是簡單切換動畫，還會影響命令、敵方回應、回合邊界與測試。 | 若 MVP 目標不明，不要一開始同時做即時、回合制、多人與 3D。先選一個主要時間模型。 |
| **Disco Elysium（敘事型類 TRPG）** | 以技能檢定與對話作為主要互動、較少依賴傳統戰鬥；開發者談到用「micro-reactivity」回應小選擇。輔助指南描述主動／被動檢定、一次性／可重試檢定；開發者訪談也說明失敗可以改變角色如何回應，而不是直接禁止進入後續內容。[R13][R14][R19] | 角色能力可成為敘事觀點；失敗可以改變資訊、關係或後續狀態，不必只顯示「不能通過」。用有限旗標做密集的小幅反應，比宣稱每個選擇都產生巨大分支更可控。 | 每個旗標都可能牽動對話、旁白、任務與翻譯／配音。次級指南的細節不是規則原典，故只作為設計樣本，不把它當通用規則。[R13][R14][R19] |

### 2.3 VTT／跑團協作工具

| 樣本 | 產品重心 | 可借鏡的架構觀念 | 不能誤解之處 |
|---|---|---|---|
| **Roll20** | 瀏覽器共同桌面：地圖、Token、角色卡、骰點、聊天、語音／視訊與規則內容；角色卡可代算常見擲骰。[R6] | 把主持人分散的記錄與計算放在同一同步空間，減少團中切換工具成本。 | 公開功能不代表其內部技術棧已公開；本文不推測。VTT 的規則代算也不等於完整 CRPG 模擬。 |
| **Foundry VTT** | JavaScript 自架 Web 框架；核心保持系統中立，遊戲系統以 package、Document／DataModel、規則資料和擴充模組建置。[R7][R15] | 核心通用資料模型 + 系統特定型別／規則包；schema 驗證、衍生欄位計算、資料遷移都屬一級需求。 | 擴充性會帶來版本相容、API 穩定性與模組衝突成本。自架也把安裝、網路可達性、備份交給使用者或部署方。 |
| **Owlbear Rodeo** | 瀏覽器地圖優先：Room、Scene、素材、Token、霧、擴充套件；GM 分享房間連結，玩家可申請加入。[R16][R17] | 把簡單可用的共享空間先做好，規則功能可由 extension 生態補上；權限與房間／場景生命週期應可查詢與通知。[R18] | 官方 extension 的 Room metadata 是小型資料區（文件標明總量低於 16 KB）；大型角色卡、日誌與活動紀錄應放在適當持久化儲存，不要塞進同步 metadata。[R18] |

---

## 3. 傳統跑團的簡化遊戲工作流程

### 3.1 團前（一次性與每次團前）

1. **Session Zero：**確認故事概念、遊戲目標、偏重角色扮演／探索／戰鬥的比例、規則版本、房規、角色合作方式、出席安排與安全工具。界線可以在活動中重新調整；線上產品應有低摩擦的暫停／跳過／私訊主持人方式。[R20]
2. **角色與資源：**玩家建立角色、目標、關係與必要資源；主持人建立場景、NPC 動機、衝突、秘密與可替代線索。
3. **團務準備：**確認時間、連線、地圖、角色卡、上次團摘要、團內約定。準備「可反應的情境」，不要只準備一條必須照走的劇情路線。

### 3.2 團中核心迴圈

```text
主持人框定場景／危機
  ↓
玩家描述目標 + 行動方式（先問「想達成什麼」）
  ↓
主持人確認：是否可直接做到？若失敗是否有代價／故事意義？
  ├─ 否 → 直接敘述結果，不擲骰
  └─ 是 → 選對應規則／檢定／可見或隱藏擲骰
             ↓
        判定結果階級與後果
             ↓
        更新角色、資源、NPC、線索、關係、時鐘／場景狀態
             ↓
        主持人敘述變化，提出下一個可行選擇
```

此流程可映射到不同系統：D&D 的 DC／AC；PF2e 的動作與四階結果；Blades 的 position、effect、consequence 與 clock。**不要讓同一個 UI 的「成功／失敗」掩蓋系統差異。**[R2][R4][R5]

### 3.3 團後

- 做簡短回顧、保存角色／任務／關係／資源與未解決事項。
- 主持人記錄玩家新增的事實與裁定；下次團先摘要，再從變化後的世界開始。
- 服務要能從中斷／斷線後恢復；真人團的記憶依靠筆記，數位團的記憶應是可查詢、可版本化的狀態與事件紀錄。

---

## 4. 第一性原理：哪些約束是真正不可省略？

### 4.1 世界狀態與因果

遊戲是狀態轉移：

```text
State(t+1) = Apply(State(t), Intent, Context, RuleVersion, Outcome)
```

狀態不只 HP，還包含位置、時間、資源、關係、線索、任務旗標、主持人秘密與已發生事件。若選擇沒有改變任何可感知的狀態，也沒有改變玩家對世界的理解，就很難成為有意義的選擇。

### 4.2 擲骰的資訊價值

擲骰不是每次操作的必經按鈕。只有當**結果未知**且**不同結果會造成可感知差異**時，隨機性才有價值；否則應直接成功、直接失敗，或要求玩家換一種方法。這能減少無意義檢定、維持節奏，也符合 D&D／PF2e／Blades 的共同核心。[R2][R4][R5]

### 4.3 開放輸入與可執行規則的張力

- 真人團接受自然語言：「我試著說服守衛讓我進去。」主持人可以追問目標、方式、代價，再即興裁定。
- CRPG 必須把世界、可互動物件、NPC 反應、檢定觸發與後果寫成有限資料／程式；要支援越多自由行為，就越需要世界模擬與內容測試。
- VTT 的最佳抽象通常是**記錄意圖與裁定結果**，不是逼每一種行動都變成預設技能按鈕。

### 4.4 玩家 agency 來自後果，不是分支數

真正的自由不是「對話框有 50 個選項」，而是玩家知道可以做什麼、承擔什麼風險，且世界會回應。敘事遊戲可用小旗標、NPC 關係、線索與失敗後果表達反應；要避免每個任務都成為完整平行劇情，否則寫作、測試、在地化和配音成本會失控。Disco Elysium 的 micro-reactivity 是可借鏡的「小反應密度」，不是免費的分支方案。[R13]

### 4.5 規則密度也是時間成本

每個檢定、回合、狀態和工具提示都會消耗注意力。PF2e 的三動作提供組合空間，也提高每回合決策量；即時暫停提高速度但降低逐步控制精度。故遊戲設計需要明確選擇主要節奏，不應同時把「規則詳盡、戰鬥快、操作少、多人等待短」當成無代價目標。[R4][R8]

### 4.6 主持人是「人類規則執行環境」

桌上遊戲的主持人補足規則不完備、語意模糊和內容未預測的部分。VTT 可以減少算術、找資料、追蹤回合與同步地圖的工作，但如果要取代主持人的判斷，產品就必須準備更多明確規則、內容和例外處理。這是產品定位，不是單靠 LLM 或自動骰點就能消失的問題。

### 4.7 公平、安全與可恢復性

骰點與狀態要可追溯；隱藏擲骰則依主持人權限顯示。多人系統要防止非擁有者改角色、玩家讀到主持人私密筆記或瀏覽器偽造結果。內容安全、暫停／略過機制與無障礙介面亦是遊戲條件，不是上市後的裝飾。[R18][R20]

---

## 5. 需求條件與限制清單

| 面向 | 必須先回答的問題 | 若不先回答會發生什麼 |
|---|---|---|
| **產品類型** | 單機 CRPG、多人 CRPG、VTT，或混合？是否需要 3D？ | 會把不同產品的保存、內容量、多人權限與回合模型混為一談。 |
| **玩家與主持人** | 玩家人數、是否必須有 GM、是否允許無主持人／非同步團？ | 影響回合等待、聊天、主持人權限、活動記錄與重連設計。 |
| **規則系統** | 使用哪個版本？是否自創？是否允許手動房規？ | 不同版本檢定、動作、條件和資源不可直接混用。 |
| **桌上自由度** | 工具只記錄／代算，還是遊戲世界由程式模擬？ | 決定自然語言輸入由人裁決，或要用明確可執行命令。 |
| **節奏** | 回合制、RTwP、自由敘事，或同一產品要支援多模式？ | 多模式要求額外的 UI、AI 行為、同步與測試。 |
| **敘事範圍** | 選擇是改變對話、關係、任務，還是整個地圖／劇情？ | 直接決定內容作者、測試、翻譯和配音成本。 |
| **授權與素材** | 規則、名稱、設定、圖像、音樂、劇本各自的授權是什麼？ | 「使用 SRD」不是「可使用所有 D&D 內容」。SRD 5.1／5.2.1 可在 CC-BY 條件下使用，但要使用相應文本、遵守署名並逐項確認內容範圍。[R1] |
| **平台／硬體** | 瀏覽器、Windows、macOS、Steam Deck？最低網路與硬體？ | 3D 大型 CRPG 可能有高安裝與顯示要求；瀏覽器 VTT 則更重視連線、權限、同步和圖片傳輸。[R11][R12] |
| **多人狀態** | 哪些資訊共享、哪些只供 GM、斷線後如何恢復？ | 可能洩漏隱藏資訊、覆蓋他人狀態、遺失已擲骰或錯亂順序。 |
| **安全與無障礙** | 內容界線、暫停／跳過、鍵盤操作、對比、文字大小、在地化？ | 可能把玩家排除在外，也可能讓團務在內容不適時無法低摩擦中止。[R20] |

**D&D SRD 授權注意：**D&D Beyond 將 SRD 5.2.1 標示為 Creative Commons，頁面說明 SRD 5.1 與 5.2 版本在 CC-BY-4.0 條件下可使用，需署名。這不等於 Forgotten Realms 設定、品牌標誌、非 SRD 怪物／角色、插畫或正式書籍全文都可任意複製。若要發行商業產品，需再逐項確認授權與署名要求。[R1][R2]

---

## 6. 簡化版系統架構（System Architecture）

以下是**VTT MVP** 的服務邊界，不代表 Roll20／Foundry 等產品的內部架構：

```text
┌────────────────────────────── 使用者端 ──────────────────────────────┐
│ GM Web：場景、主持人私密資訊、回合控制、主持人裁定                  │
│ Player Web：角色卡、骰點、聊天、公開場景、個人筆記                  │
│ Shared Canvas：地圖、Token、狀態圖示、霧／可見性（可分階段加入）     │
└───────────────────┬──────────────────────────┬─────────────────────┘
                    │ HTTPS：登入／查詢／CRUD   │ WebSocket：即時事件
                    ▼                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│ API／Realtime Gateway                                               │
│  身分驗證與房間權限 → 命令驗證 → 遊戲領域邏輯／規則 Adapter         │
│          → 產生事件 → 交易式保存 → 廣播給有權限的連線               │
└───────────────────────┬───────────────────────────┬─────────────────┘
                        ▼                           ▼
             PostgreSQL：活動狀態、角色、          Object Storage：
             規則版本、事件紀錄、快照               地圖、頭像、音訊
                        │
                        └── Redis（可選）：在線狀態、短期房間快取
```

**服務端一次狀態更新的順序：**

```text
Command → 驗證身分／角色權限 → 驗證命令及版本
        → 呼叫指定規則版本 → 產生 Domain Events
        → 同一交易保存狀態與事件 → 回傳確認 → 廣播給授權用戶
```

第一版採**模組化單體（modular monolith）**即可，不需先拆微服務。多人狀態與骰點由服務端確認；畫面可以先樂觀顯示移動，但未確認的遊戲結果要標成待同步，不能當正式狀態。

---

## 7. 簡化版遊戲架構（Game Architecture）

### 7.1 遊戲領域模組

```text
遊戲核心（不依賴特定規則）
├── Campaign / World：長期戰役、持續世界狀態
├── Session：團次、開始／暫停／結束、摘要
├── Scene：場景、位置、可見性、地圖資產
├── Actor：PC、NPC、敵人、擁有者與可見權限
├── Narrative State：任務、線索、關係、旗標、時鐘
├── Command / Event Log：誰提出什麼命令、如何改變狀態
└── Permission & Safety：GM／玩家角色、私密資訊、暫停／略過

規則套件（可替換、必須標版本）
├── Rule Manifest：systemId、rulesVersion、相容版本、授權來源
├── Data：角色屬性、職業、物品、法術、條件、怪物
├── Resolver：檢定、攻擊、效果與資源消耗
└── Presentation：角色卡、提示文字、公開／隱藏結果顯示

體驗層
├── GM Screen／Player Sheet
├── Dice & Check UI
├── Map / Token / Initiative Tracker
└── Chat / Journal / Recap
```

**規則 Adapter 的責任**是保留每個系統的語義，而不是統一它們的骰子：

```text
resolve(checkContext, actorSnapshot, rulesVersion)
  → outcomeDegree + effects + costs + visibility + logData
```

- D&D 類 d20：總和與 DC／AC 比較，並尊重該版本特例。
- PF2e：四階結果、動作成本、條件與效果持續時間。
- Blades：骰池結果，分開 position／effect／consequence，並支援抵抗與時鐘。
- VTT 手動模式：主持人輸入裁定，系統保存原因與結果，不假裝自動結算。

### 7.2 核心狀態機

```text
LOBBY
  → SESSION_ZERO／團務設定
  → PREP／場景與角色準備
  → SESSION_ACTIVE
       ├─ SCENE／敘事探索
       │    └─ 遇到結構化衝突 → ENCOUNTER → 回到 SCENE
       ├─ DOWNTIME／團間休整與長期活動
       └─ PAUSED／保存、斷線或安全暫停
  → SESSION_WRAP／摘要、保存、交接
  → ARCHIVED
```

`SCENE`、`ENCOUNTER`、`DOWNTIME` 的轉換由故事與規則決定，不是固定線性流程。不要把所有遊戲都硬塞進同一套「戰鬥狀態機」。例如 PF2e 明確區分探索、遭遇、休整；敘事型遊戲可能幾乎沒有獨立戰鬥模式。[R3][R13]

---

## 8. 簡化版技術設計（Technical Design）

以下是**建議方案**，是為低成本驗證 VTT 假設而選，不是上述產品的內部技術揭露。

### 8.1 建議技術線

| 層 | MVP 建議 | 選擇理由／替代 |
|---|---|---|
| 前端 | TypeScript + React（或 Vue）；表單／角色卡用 HTML，地圖用 Canvas／SVG。 | 瀏覽器與行動版容易接觸；先不做全 3D 場景。React／Vue 可由團隊熟悉度決定。 |
| 後端 | Node.js + TypeScript；Fastify／NestJS 模組化單體；HTTP API + WebSocket（例如 Socket.IO）。 | VTT 是多人狀態與即時同步問題，不是高頻 3D 模擬問題；同語言共享資料型別可減少規則資料不一致。 |
| 資料庫 | PostgreSQL；規則資料可用經驗證的 JSONB，但核心欄位保持可查詢、可遷移。 | 角色、團次、權限、事件具有關聯；不要把整個世界塞成一大包不透明 JSON。 |
| 媒體 | S3 相容物件儲存 + CDN；圖片縮圖／格式／大小限制。 | 地圖、Token、頭像和音訊不應直接放入關聯資料表或即時事件 payload。 |
| 在線／快取 | MVP 可先用資料庫與 WebSocket；需要時再加 Redis 做 presence／短期快取。 | 避免過早引入分散式系統。 |
| 身分與權限 | OIDC／安全 Cookie；Campaign 角色權限（GM、玩家、旁觀者）在伺服器端檢查。 | 隱藏 NPC、秘密筆記與擲骰結果有不同可見範圍。 |
| 測試 | 規則純函式單元測試、API／多人整合測試、資料 schema 驗證、團務 playtest。 | 單一骰點正確不代表完整場次能順暢完成。 |

### 8.2 簡化資料模型

| 實體 | 最小欄位／用途 |
|---|---|
| `Campaign` | `id, ownerId, systemId, rulesVersion, currentSessionId` |
| `Session` | `id, campaignId, status, currentSceneId, eventCursor, startedAt` |
| `Actor` | `id, campaignId, kind, ownerIds, visibility, sourceData, version`；衍生值盡量即時計算或有明確快取策略。 |
| `Scene` | `id, campaignId, mapAssetId, grid, tokens, fogState, version` |
| `NarrativeState` | 任務、線索、關係、旗標、clock／進度與可見性。 |
| `Command` | `commandId, userId, type, payload, expectedVersion`；服務端驗證後執行。 |
| `GameEvent` | `sequence, eventType, payload, rulesVersion, createdAt, actorId`；供事件紀錄、追查與重連補播。 |
| `RulePackage` | `systemId, rulesVersion, schemaVersion, licenseRef, contentBundle`；發佈後不可悄悄改寫舊團規則。 |

### 8.3 多人同步與骰點

- 用 WebSocket 推送正式 `GameEvent`；新玩家先取 snapshot，再按 `eventCursor` 追上事件，避免只靠前端現況重建團局。
- 每個命令有 `commandId`（冪等）與 `expectedVersion`（樂觀鎖）；重送不應重複扣資源、擲骰或加回合。
- 服務端驗證 `actor.ownerIds`、GM 權限、私密資訊可見性、地圖／角色修改權限。GM 私密狀態不要傳給玩家前端再靠 CSS 隱藏。
- 擲骰由服務端產生並保存原始骰值、修正值、規則版本、結果與可見範圍。一般產品使用服務端 CSPRNG；若需要公開公平證明，再評估 commit–reveal，而不是信任玩家瀏覽器的隨機值。
- 事件可以保存「發生了什麼」；狀態可以由事件更新或定期快照。MVP 不必做完整 Event Sourcing，但要保留足以解釋重要狀態變更的 log。

### 8.4 垂直切片順序

1. **可進房：**建立戰役、GM 邀請玩家、角色擁有權／可見性、重連。
2. **可跑一段：**主持人描述場景；玩家宣告意圖；支援手動結果與基本擲骰；事件與筆記保存。
3. **可追蹤遭遇：**先加回合順序、HP／資源、Token；此階段不必做完整戰術地圖。
4. **可換規則：**加入明確版本的 rule package、schema 與測試，再做一套完整規則 Adapter。
5. **再加內容與素材：**場景資產、霧、compendium、模組化擴充與匯入／匯出。

### 8.5 如果目標其實是 PC 單機／多人 CRPG

- 改成遊戲引擎（Unity／Unreal／Godot 依團隊和 3D、平台、動畫、工具能力選），本地或權威主機保存世界模擬、AI、任務與存檔。
- 劇情用對話／任務圖、狀態旗標、條件與事件表達；規則資料化、核心結算程式化。Solasta 公開的 Unity + ScriptableObjects 做法可作參考，但不要假設每一條規則都應可視化編輯。[R9]
- 多人 CRPG 額外需要主機／伺服器權威、存檔所有權、派對分工、對話選擇衝突規則與同步；這比單機版多出一整組網路與社交設計問題。
- 3D 版本把燈光、垂直移動、尋路、動畫、效能、硬體測試與大型素材製作納入早期垂直切片；不應等到規則完成後才驗證這些風險。[R9][R11]

---

## 9. 最終建議

### 若目標是「讓朋友線上跑團」

採 **Browser-first VTT + 主持人裁定 + 可插拔規則 Adapter**。MVP 只需房間、角色卡、骰點／檢定、場景／Token、即時日誌、權限、保存／重連與安全暫停。先別做完整 3D、AI 主持人、內容市集、同時支援多種即時／回合制、或全量 SRD 百科。

### 若目標是「單機劇情 CRPG」

先選定規則與敘事核心，製作 20–30 分鐘垂直切片，確認一個場景能涵蓋探索、檢定、失敗後果、戰鬥／非戰鬥解法、保存與狀態反應。再估算內容量；以失敗後可繼續、替代線索與小幅世界反應控制分支成本。

### 若目標是「多人戰術 CRPG」

先驗證規則、回合制節奏、狀態同步與多人等待時間；在核心規則與 UI 穩定後，才評估增加 RTwP 或其他節奏模式。兩套模式應各有玩法與測試目標，不能當作單純的顯示選項。[R8]

### 最小成功條件

- 一個主持人與預期玩家數能在一次完整測試中完成「入房 → 建立／載入角色 → 場景行動 → 檢定／裁定 → 更新狀態 → 保存 → 重連恢復」。
- 一次失敗檢定不會無理由卡死必經劇情；主持人可補充／覆寫結果，並留下可追查紀錄。
- 玩家永遠不能讀取不屬於自己的角色／主持人秘密；重送命令不造成重複效果。
- 規則包版本、來源與授權可查；每個規則 Adapter 都有邊界案例測試。
- 玩家知道如何暫停或跳過不適內容，並可用鍵盤與可讀文字完成核心操作。[R18][R20]

---

## 10. 來源與查證紀錄

以下優先採官方規則、產品文件與開發者文章；Disco Elysium 的具體技能檢定細節另標示為輔助指南，僅作設計對照。頁面於 2026-12-11 查閱，產品／規則可能後續更新。

- **[R1]** D&D Beyond，*System Reference Document (SRD) v5.2.1*（SRD 版本、CC 授權與版本差異）：<https://www.dndbeyond.com/srd>
- **[R2]** Wizards of the Coast，*System Reference Document 5.2.1 PDF*（D20 Tests 與基本規則）：<https://media.dndbeyond.com/compendium-images/srd/5.2/SRD_CC_v5.2.1.pdf>
- **[R3]** Archives of Nethys，*Player’s Guide*（PF2e 遊戲模式、如何遊玩）：<https://2e.aonprd.com/PlayersGuide.aspx>
- **[R4]** Archives of Nethys，*Understanding Actions*／*Rolling Checks*：<https://2e.aonprd.com/Rules.aspx?ID=2021> · <https://2e.aonprd.com/Rules.aspx?ID=2269>
- **[R5]** Blades in the Dark SRD，*Action Roll*：<https://bladesinthedark.com/action-roll>
- **[R6]** Roll20，*What Is a VTT?*：<https://pages.roll20.net/lp/vtt-dnd>
- **[R7]** Foundry VTT，*Introduction to System Development*：<https://foundryvtt.com/article/system-development/>
- **[R8]** Owlcat Games，*It’s Your TURN*（RTwP 設計與回合制模式取捨）：<https://wrath.owlcat.games/news/16>
- **[R9]** Tactical Adventures，*Director’s Log #2: Adapting the Ruleset*（Unity、ScriptableObjects、規則資產與硬編碼核心）：<https://www.solasta-game.com/news/11-directors-log-2-adapting-the-ruleset>
- **[R10]** Larian Studios，*Baldur’s Gate 3 FAQ*（5e 規則、Divinity 4.0 引擎）：<https://larian.com/support/faqs/general-information_46>
- **[R11]** Larian Studios，*Baldur’s Gate 3 System Requirements*：<https://baldursgate3.game/support/system-requirements_47>
- **[R12]** Steam，*Solasta: Crown of the Magister*（SRD 5.1 描述與系統需求）：<https://store.steampowered.com/app/1096530/Solasta_Crown_of_the_Magister/>
- **[R13]** Game Developer，*Understanding the meaningless, micro-reactive, and marvellous writing of Disco Elysium*：<https://www.gamedeveloper.com/business/understanding-the-meaningless-micro-reactive-and-marvellous-writing-of-i-disco-elysium-i->
- **[R14]** Gamepressure，*Disco Elysium: Skill checks*（輔助遊戲指南，非規則原典）：<https://www.gamepressure.com/disco-elysium/skill-tests/zfe3e2>
- **[R15]** Foundry VTT，*API Documentation*（DataModel、Documents、Canvas、Dice 與系統 API）：<https://foundryvtt.com/api/index.html>
- **[R16]** Owlbear Rodeo，*Getting Started*：<https://docs.owlbear.rodeo/docs/getting-started/>
- **[R17]** Owlbear Rodeo，*Rooms*：<https://docs.owlbear.rodeo/docs/rooms>
- **[R18]** Owlbear Rodeo，*Room API*（權限、metadata 與大小限制）：<https://docs.owlbear.rodeo/extensions/apis/room/>
- **[R19]** Steam／Robert Kurvitz 訪談，*Choose your own misadventure - Part 2*（角色失敗與敘事後果）：<https://steamcommunity.com/games/632470/announcements/detail/1615021499154801682>
- **[R20]** Daggerheart，*Session Zero*（Session Zero 與 X-Card／Lines & Veils 資源整理）：<https://www.daggerheart.com/sessionzero/>
