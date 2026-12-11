# AI 驅動單人修仙 TRPG：產品架構、規則設計與里程碑

> **版本：0.1 設計提案**　｜　**日期：2026-12-11**　｜　**狀態：建議基線，可在垂直切片後調整**
>
> 本文以「PC 單人、文字敘事優先、繁體中文、可選雲端或本機模型、原創修仙世界」作為預設。這是可立即開工的基線，不表示所有決策已鎖死。核心架構刻意將 **AI 敘事／意圖理解** 與 **確定性規則／存檔狀態** 分開。
>
> **Repository baseline：**目前 repository 只有既有的靜態記分板 `index.html` 與 TRPG 研究文件，沒有可沿用的遊戲 runtime 或技術堆疊；以下因此視為綠地設計提案，不會改動既有記分板，也不把研究文件 PR 的範圍混在一起。

## 0. 先替初版定下來的產品決策

| 項目 | 初版預設 | 為什麼先這樣定 |
|---|---|---|
| 遊戲型態 | 單人修仙 TRPG；AI 扮演 GM，玩家只需描述主角意圖 | 先驗證「自由輸入 → 可玩的結果」是否成立，不把多人同步和管理模擬一起納入 MVP。 |
| 平台 | Windows 優先的桌面程式；採 local-first 存檔 | 支援 `localhost` 本機模型 API，不依賴雲端遊戲伺服器，也避免瀏覽器 CORS／密鑰暴露問題。之後再評估 macOS/Linux。 |
| 敘事比例 | 敘事／探索 60%，戰鬥 25%，修煉／門派經營 15% | 借鑑《鬼谷八荒》的個人修行、選擇與世界互動，以及《了不起的修仙模擬器》的修煉／天劫，但不把主產品做成殖民地經營遊戲。[S11][S12] |
| 規則 | 原創、d20、四階結果、非戰鬥 fail-forward；不照抄任何規則書文字 | d20 好解釋、容易測試；四階結果可避免所有劇情只剩成功／失敗。靈感參考 PF2e 結果階級及 Blades 的風險／後果設計。[S13][S14] |
| 劇情範圍 | 一個新手區域、一個門派、三名主要 NPC、一條築基主線、一場突破／天劫 | 有完整的「選擇—代價—成長—回應」，但內容量可控。 |
| AI 供應商 | 首發先完成一個 OpenAI Chat Completions 相容端點，再加 Responses 與本機服務 | 多家服務雖可共用 OpenAI 格式，但能力不一致；先把 Adapter 和能力探測做對，再逐步加支援。[S1][S4][S5][S6] |
| 重要底線 | LLM 不直接改角色數值、不擲實際骰、不提交存檔 | 讓「故事可即興、世界狀態可驗證」同時成立；模型換供應商也不會改變規則結果。 |

### 產品支柱

1. **每次修行都改變局勢：**修為提高會帶來新的力量、責任、破綻與敵意，不只是數字變大。
2. **失敗也要有故事：**錯過線索可以增加代價、換情報來源或觸發新危機，不用 AI 把必要劇情鎖死。
3. **玩家自由輸入、系統負責公平：**玩家可以自由描述；規則核心把描述轉為有限、可檢查的行動與事件。
4. **AI 是 GM，不是存檔資料庫：**AI 可以即興詮釋，資料庫才是戰役真相。

---

## 1. 成熟遊戲參考與取捨

| 參考 | 借用的設計原理 | 不直接照搬的部分 |
|---|---|---|
| **《鬼谷八荒 Tale of Immortal》** | 官方描述以從練氣起步、突破、探索、NPC 與門派選擇構成長期修行路線；可借「修行選擇與世界／NPC 回應相連」的方向。[S12] | 不照搬其大量地圖、刷材料與超長境界內容；MVP 先做少量但可反應的角色與事件。 |
| **《了不起的修仙模擬器》** | 門派重建、培養弟子、修煉路線與天劫準備，提供「突破前準備—突破風險—突破後狀態改變」的迴圈參考。[S11] | 它是模擬／經營遊戲；本作先把門派作為主角的關係網和資源來源，不做多人弟子微觀管理。 |
| **Pathfinder 2e Remaster** | 用四階成功結果、狀態與動作成本表達技能／戰術差異。參考其「結果有階級」概念，不使用整套規則。[S13] | 不把所有探索行動都變成戰術回合；不做原書規則文字、職業或內容複製。 |
| **Blades in the Dark** | 把行動風險與行動效果分開；以進度軌追蹤長期危機，混合結果推進情節。[S14] | MVP 不完整移植其壓力、抵抗、派系與整套骰池；先把「準備度／危機進度」作為通用設計工具。 |
| **Baldur’s Gate 3／其他 CRPG** | 電腦能在有界世界中自動更新戰鬥、角色、任務旗標與對話狀態；高反應性必須由規則和資料共同支撐。 | 本作不採大型 3D 場景、全語音分支、多人協作或 AAA 內容規模。 |

**設計結論：**做的是「主角視角的敘事型單人 TRPG」，不是《了不起的修仙模擬器》的管理複製，也不是把所有內容交給 LLM 即興。可探索的情境由內容包提供，玩家行動可開放輸入，系統結果仍有明確規則。

---

## 2. 遊戲設計：主角、世界與循環

### 2.1 MVP 的遊戲內容切片

**主線假設：**主角從邊陲小鎮踏入修行，為了阻止一場會牽連門派與村落的靈脈異變，必須在「門派利益、村民安全、個人突破」之間作選擇。主角可走正道、交易、欺瞞、偷取、逃離或自行尋找替代方案。

MVP 規模：

- 1 位可自訂主角、1 張角色卡、最多 2 位可同行 NPC。
- 1 個可探索區域、1 個門派／勢力、3 位有不同目標的主要 NPC。
- 1 條主要事件線、至少 3 個可替代的線索入口、1 次突破與 1 次天劫／危機考驗。
- 2 種解決主要衝突的方法：戰鬥和非戰鬥；非戰鬥方法須真的改變代價或關係，而不是只換對話文字。
- 30–60 分鐘可玩完的垂直切片；結尾留一個可被後續章節承接的世界狀態。

### 2.2 遊戲流程（由微觀到長期）

```text
玩家自由敘述行動
  → AI 將意圖整理為結構化 Action Proposal
  → 規則核心檢查前置條件、資源、範圍與風險
  → 必要時擲骰／結算；否則直接套用確定性結果
  → 規則核心產生事件並保存
  → AI 只根據已核准的事件寫敘事與 NPC 回應
  → 更新任務、關係、修為、資源和可見線索
  → 玩家選擇下一步：探索／社交／戰鬥／修煉／休整
```

**一個章節迴圈：**

```text
新局勢 → 探索與對話 → 線索／選擇／衝突
      → 得到資源、代價或敵意 → 修煉／準備
      → 突破／天劫等高風險考驗 → 世界反應 → 下一章節
```

AI 可以提出「還能做什麼」，但不得用它生成的唯一選項把其他玩家輸入關掉。當玩家輸入模糊時先追問；當輸入不在規則表內時，走自訂裁定流程，不假裝有既定技能。

### 2.3 主角與數值模型（初版）

| 欄位 | 建議範圍 | 主要用途 |
|---|---:|---|
| **根骨** | 0–4 | 身體、耐受、鍛體、承受傷勢。 |
| **悟性** | 0–4 | 參悟功法、辨識規則、研究與製作。 |
| **神識** | 0–4 | 察覺、遠距感知、精準控制、幻術／陣法。 |
| **心境** | 0–4 | 抗心魔、談判中的定力、承受天劫與恐懼。 |
| **技能熟練** | 0–3 | 劍術、丹道、陣法、符籙、交涉、探索等；MVP 只開少數。 |
| **境界** | 離散階級 | MVP：凡人／練氣／築基／金丹；境界差先影響可做之事與效果，不讓加值無限膨脹。 |
| **氣** | 0–10 | 施展術法／身法、護體與部分修煉動作消耗；休整或特定場景恢復。 |
| **傷勢** | 0–4 | 0 為無傷；高傷勢帶來可見限制，不以單一 HP 歸零作唯一劇情終點。 |
| **心魔壓力** | 0–6 軌 | 失敗、濫用禁術、違背道心會增加；滿軌觸發一個具體後果，處理後可退回。 |
| **因果** | 可正可負 | 長期世界狀態；由行為／契約／救助／背約產生，影響 NPC、機緣與事件權重，不直接等同「善惡分數」。 |

**先限制資源數量。**氣、傷勢、心魔壓力是局內可操作資源；因果是長期狀態。靈石、丹藥、法寶、壽元等先以道具或劇情標籤實現，不要在第一版全做成獨立數值條。

### 2.4 檢定規則（提案基線，可之後改）

採用**簡化 d20 + 四階結果**，參考 PF2e 的結果階級；「失敗後仍推進劇情」參考敘事遊戲與 Blades 的混合結果思路。[S13][S14]

```text
總值 = d20 + 對應屬性 + 技能熟練 + 情境修正

DC 10：容易但有代價風險
DC 15：標準挑戰
DC 20：困難
DC 25：極難／天劫等高風險

先依門檻判定（由上而下，避免失敗／大失敗條件重疊）：

1. 總值 ≥ DC + 10：大成功（完整效果 + 一項優勢／額外進度）
2. 總值 ≥ DC：成功（得到預期效果）
3. 總值 ≤ DC - 10：大失敗（較重後果／危機進度增加；不預設直接死亡）
4. 其他情況：失敗（未得完整效果，但世界仍推進，並付出代價／產生新局勢）

自然 20／自然 1 在門檻判定後將結果階級上調／下調一階，最高不超過大成功、最低不低於大失敗（待 playtest 驗證）。
```

這些 DC 是**初版測試值，不是最終平衡值**。規則引擎必須把骰點、加值來源、DC 來源、骰面、結果階級和後果都記錄在事件中，讓玩家能看懂「為何成功／失敗」。

#### Fail-forward 的硬條件

- 必要劇情線索不能只存在於一個可失敗的骰點；主線至少有三個可取得線索入口，或有一個失敗後的替代入口。
- 失敗不能被無限重骰；必須產生時間、資源、關係、傷勢、警戒或新阻礙中的至少一種成本。
- 大失敗可造成危險，但「永久死亡／角色刪除」應是明確高難度選項，不是 LLM 自行加碼。

### 2.5 戰鬥與境界突破

**戰鬥模式：**只在時間壓力／敵我對峙明確時進入 Encounter；探索和對話不強制使用回合。首版採簡化三動作，每回合 3 AP：普通移動、攻擊、掩護、使用物品各 1 AP；高階術法可耗 2–3 AP。所有招式資料化，效果由規則核心計算。

**狀態效果先做小集合：**受傷、失衡、護體、束縛、暴露、靈力紊亂、心魔侵蝕。每個狀態定義：來源、堆疊上限、持續條件、移除條件、可影響哪些檢定。先避免任意 LLM 文字直接變成永久狀態。

**突破流程：**

```text
修為進度達標 + 功法／洞見條件 + 所需材料／場地
  → 玩家選擇：立即突破／繼續準備／改走其他修煉路線
  → 規則核心檢查條件並建立突破事件
  → 突破檢定或分段試煉
  → 依結果更新境界、資源、傷勢、心魔與世界反應
```

MVP 只完整實作「練氣 → 築基」；金丹先當章節預告。突破準備以 4–6 格進度軌表達，合理準備能提供加值或降低後果；不應用重複點擊「閉關」無成本刷進度。天劫可拆成 3 段：預兆／應對／承受結果，每段提供至少兩種不同代價與解法。

### 2.6 任務、NPC 與世界反應

- **任務不是只有對話分支：**用「目標、已知線索、相關 NPC、可採取行動、完成條件、後果」記錄；允許不同解法通往同一個事件節點。
- **NPC 不是無界 AI：**每個主要 NPC 有公開資訊、私密目標、關係值、可改變狀態的事件條件、知道／不知道的事。AI 只能使用角色已知資訊。
- **世界只需按章節更新：**不模擬每個 NPC 的每分鐘生活；於玩家行動、休整、突破或章節切換時推進派系／NPC 目標，控制計算與劇情漂移。
- **生成新設定需有來源：**AI 可提出新傳聞／場景細節；牽涉任務條件、物品、規則、角色身份的資料則先以「提案」送進驗證，驗證後才成為 canonical fact。

---

## 3. AI、規則管理與權限邊界

### 3.1 哪些事歸規則管理？（初版裁決）

| 範圍 | 負責者 | 可否被 AI 改寫？ | 設計決策 |
|---|---|---|---|
| 骰點、DC、成功階級、動作成本、傷勢、資源、境界門檻、狀態持續時間 | **確定性規則引擎** | **不可**。LLM 可提出建議，但只能由規則核心／玩家設定核准。 | 同樣的狀態、規則版本與骰值必須得到同樣結果。 |
| 玩家自由文字 → 行動類別、目標、方式、希望結果 | **AI 意圖解析器** | **只可提案** | 不確定時回傳 `needs_clarification`，不可默默挑一種對玩家最不利的解讀。 |
| NPC 對話、場景描寫、線索呈現、結果敘事 | **AI 敘事器** | 可生成文字；世界狀態仍須遵守已核准事件 | 描寫可自由，事實與數值不可私自新增。 |
| 新事件／DC／條件等未建模行為 | **AI 提出 GM 裁定提案** | 玩家可接受、拒絕或調整；接受後以 house-rule event 寫入本局 | 預設不讓模型暗中永久改規則。 |
| 道具、功法、NPC 與世界資料 | **版本化資料包／劇情內容** | AI 可提出新內容，需通過 schema、引用來源與規則檢核 | 劇情資料不等於程式碼，也不允許任意執行腳本。 |
| 模型、URL、API key、生成溫度、隱私模式 | **玩家設定** | AI 不可讀取或更改 API key | API key 只在 Electron 主程序使用與保存。 |

### 3.2 AI 雙階段回合

```text
A. 理解行動（LLM）
   玩家文字 + 有限狀態摘要
   → IntentProposal（JSON；或提出一個澄清問題）

B. 規則結算（本地程式）
   驗證前置條件／資源／目標
   → 決定是否檢定、執行 RNG、計算結果與效果
   → 交易式寫入 GameEvent + 更新存檔

C. 敘事回應（LLM）
   已核准事件 + 角色已知事實 + 語氣指引
   → 敘事文字 + 可選 NPC 回應；不可提交新狀態
```

對成本與延遲的處理：V0 可讓同一模型分開負責 A／C；有多模型時把低成本模型用於意圖解析／摘要，主模型用於關鍵場景敘事。`AI 回應串流`只先顯示文字草稿；事件在 B 階段完成前不得寫入。若 API 暫時故障，規則和存檔仍可運作，玩家可重試敘事或改用簡短模板，不丟失已核准行動。

### 3.3 AI 不直接呼叫的高風險能力

AI 工具（tool calling）只給少數「讀取狀態」與「提交行動提案」工具；不提供 `setHP`、`writeSave`、`grantItem`、`rollArbitraryDice` 等無限制工具。即使供應商能回傳 JSON Schema，應用程式仍要處理拒答、不完整回應、API 錯誤和 schema 無法表達的業務規則；所有輸出仍由本地 Zod／資料模型再次驗證。[S2][S3]

**推薦 tool surface：**

```text
get_public_scene_snapshot()    → 玩家可見狀態
get_character_sheet()          → 本局主角卡（不含密鑰）
propose_action(intentSchema)    → 只建立待驗證提案
request_clarification(question)→ 詢問玩家
```

不得提供未經規則驗證的「直接更新存檔」工具。若使用供應商 function calling，收到工具呼叫後仍由主程序 dispatch 至明確 handler、檢查 schema 與權限；供應商本身不是遊戲執行環境。[S3]

---

## 4. 技術路線與系統架構

### 4.1 初版建議技術選型

| 層 | 建議選型 | 為什麼 | 替代／後續 |
|---|---|---|---|
| 桌面容器 | **Electron** | 主程序有 Node.js 網路／檔案能力；可用同一 TypeScript 生態快速串接多種 OpenAI 相容服務；renderer 不需要本地管理權限。[S7] | 若成熟後安裝體積與記憶體成為主要問題，再評估 Tauri/Rust；不要在第一版同時維護兩個容器。 |
| UI | **React + TypeScript + Vite** | 適合對話、角色卡、狀態軌與桌面 UI；可快速迭代。 | 地圖／視覺化用 SVG 或 Canvas；MVP 不上 Unity/Unreal。 |
| 主程序／領域核心 | **Node.js + TypeScript**；規則核心為不依賴 Electron 的 package | 規則可單元測試；提供者 Adapter、schema 與 domain code 共用型別。 | 高效能地圖或模擬有需要才拆 Worker／原生模組。 |
| 本機存檔 | **SQLite**，按戰役拆分或單一資料庫；WAL、migration、定期備份 | 單人桌面、無雲端依賴、可原子保存事件與狀態；SQLite WAL 支援讀寫較高併發，但資料庫需留在本機檔案系統，不以網路磁碟共享。[S10] | 不將 WAL 模式資料庫放在 OneDrive／NAS 上直接多人共寫。雲端同步採匯出包或未來自建同步服務。 |
| 結構驗證 | **Zod + TypeScript types** | 一份 schema 可用於 UI、IPC payload、LLM JSON 驗證。 | 伺服器／Rust 版未來可另產生 JSON Schema。 |
| Provider 網路 | 主程序 `fetch` + 每協定 Adapter + SSE parser | 可控制 `baseURL`、路徑、標頭、逾時、停止訊號與每家服務差異；避免 renderer 直接持有 key。 | 可用 OpenAI JS SDK 輔助標準端點，但不可讓 SDK 假設所有相容服務都實作完整功能。 |
| API key | Electron `safeStorage` 非同步 API；Linux 無安全 Secret Store 時警告並可改用每次輸入 | 對接作業系統 Keychain／DPAPI／Secret Service；`safeStorage` 在部分 Linux 設定可能退化，不能假裝加密一定可用。[S9] | 不把 key 寫進 SQLite、JSON 設定、log、renderer state 或安裝包。 |
| 測試 | Vitest（domain/Adapter）、Playwright（UI）、provider mock server | 不依賴真實 API key 測試規則、schema、錯誤和多協定回應。 | 每個公開 provider API 另有手動 connection test，CI 不呼叫付費 API。 |

### 4.2 Runtime 架構

```text
┌──────────────────────── Electron Renderer（不持有 Node 權限） ──────────────────────┐
│ React UI：劇情對話 │ 角色卡 │ 場景 │ 修煉／突破 │ Provider 設定 │ 日誌／讀檔      │
└───────────────┬───────────────────────────────────────────────────────────────────┘
                │ 嚴格型別、逐項列出的 IPC；不暴露 raw ipcRenderer / fetch
                ▼
┌────────────────────── Preload（contextBridge；窄 API） ────────────────────────────┐
│ getCampaignSnapshot │ submitPlayerIntent │ saveSettings │ testProvider │ cancelTurn │
└───────────────────┬────────────────────────────────────┬──────────────────────────┘
                    ▼                                    ▼
┌────────────────────── Electron Main（Node.js；權限與密鑰邊界） ─────────────────────┐
│ Turn Orchestrator  │ Provider Adapters + HTTP/SSE │ OS secure storage              │
│ Intent Validator   │ Deterministic Rules Engine  │ SQLite repository / migrations │
│ Event writer       │ Local lore search (FTS5)     │ Backup / Import / Export         │
└───────────────┬──────────────────────────────────┬──────────────────────────────────┘
                ▼                                  ▼
          SQLite save files              OpenAI-format provider endpoints
                                         ├─ Cloud OpenAI-compatible
                                         ├─ Local Ollama / LM Studio
                                         └─ vLLM / custom base URL
```

Electron 安全要求不是選配：主窗口載入已打包本地內容；`nodeIntegration: false`、`contextIsolation: true`、renderer sandbox、窄 `contextBridge`、CSP；IPC handler 驗證 sender、schema 與權限。不能從 renderer 把任意 URL／檔案路徑／shell 命令交給主程序執行，也不能將整個 `ipcRenderer` 暴露出去。[S7][S8]

---

## 5. 多 OpenAI 格式／多 URL／多來源 API 設計

### 5.1 為什麼不能只有「改 base URL」

OpenAI Responses 與 Chat Completions 的 endpoint、輸入格式、回應格式、串流事件與工具呼叫形狀並不相同；Responses 用 typed Items／`output`，Chat Completions 用 `messages`／`choices`。OpenAI 仍支援 Chat Completions，但官方新專案建議 Responses。vLLM 可提供 Chat Completions 與 Responses；LM Studio 暴露多個 `/v1/*` endpoint；Ollama 的 OpenAI 相容文件明確標示為 OpenAI API 的子集。因此「相容 OpenAI」不是能力完全一致的保證。[S1][S4][S5][S6]

### 5.2 MVP 支援層級

| 優先級 | 協定／模式 | 範例端點 | 實作要求 |
|---|---|---|---|
| **P0** | OpenAI Chat Completions | `POST {baseURL}/chat/completions`；常見 baseURL 已含 `/v1` | 基本文字、串流、`messages`、usage、timeout、取消；這是首發共同分母。 |
| **P1** | OpenAI Responses | `POST {baseURL}/responses` | 適用正式 OpenAI／相容 Responses 的供應商；Adapter 轉換 `input`／Items、`output`／typed events、function call。 |
| **P1** | OpenAI 相容本機端點 | 使用者輸入如 `http://localhost:11434/v1` 或 `http://localhost:1234/v1` | Chat Completions 優先；模型清單與 JSON／tool／streaming 能力逐項探測，不因 URL 名稱而假設功能存在。 |
| **P2** | 自訂相容設定檔 | 自訂 endpoint path、Authorization 方式、額外 header、model id | 能支援不同網關，但不接受可執行的任意程式／任意 response mapping 腳本。若格式不相容，需明確開發 Adapter。 |
| **P3** | 其他非 OpenAI 協定（例如 Anthropic 原生 API） | 專屬 endpoint／資料格式 | 先列為未來擴充，不以「改 URL」名義宣稱已相容。 |

### 5.3 Provider Profile 資料模型

```ts
interface ProviderProfile {
  id: string;
  displayName: string;
  protocol: "openai-chat" | "openai-responses" | "custom-openai-chat";
  baseUrl: string;             // 例如 https://host.example/v1
  endpointPath?: string;       // 可覆寫，但需通過 URL policy
  authMode: "bearer" | "none" | "custom-header";
  secretRef?: string;          // safeStorage 的 key，絕不放明文
  customHeaderName?: string;   // 僅允許受限名稱，不記錄值
  modelId: string;             // 可手動輸入；/models discovery 為 best effort
  timeoutMs: number;
  maxOutputTokens: number;
  capabilities: {
    streaming: "yes" | "no" | "unknown";
    jsonSchema: "yes" | "no" | "unknown";
    toolCalling: "yes" | "no" | "unknown";
    modelListing: "yes" | "no" | "unknown";
  };
  privacy: {
    sendLore: boolean;
    sendRecentHistory: boolean;
    useProviderManagedConversationState: false;
  };
}
```

Provider profile 中不存 API key 內容，只存 `secretRef`。玩家可以建立多組 Provider（例如正式雲端模型、低成本摘要模型、本機 Ollama），每組可指定模型與用途；V1 先做一個 GM 主模型 + 一個可選摘要模型。`useProviderManagedConversationState: false` 表示遊戲不依賴供應商端的對話狀態；**這不等於供應商不會依其服務政策保留請求資料**，連線設定頁必須顯示所選 provider 與其資料政策連結，雲端呼叫前也要清楚告知玩家。

### 5.4 協定轉換與能力探測

通用內部請求：

```ts
interface NormalizedGenerationRequest {
  role: "intent-parser" | "narrator" | "summarizer";
  systemInstructions: string;
  messages: Array<{ role: "user" | "assistant"; content: string }>;
  outputSchema?: JsonSchema;
  tools?: Array<{ name: string; description: string; inputSchema: JsonSchema }>;
  toolChoice?: "none" | "auto";
  maxTokens: number;
  temperature: number;
  stream: boolean;
  abortSignal?: AbortSignal;
}

interface NormalizedGenerationResult {
  text: string;
  toolCallCandidates: Array<{ name: string; argumentsJson: string }>;
  refusal?: string;
  finishReason: string;
  usage?: { inputTokens?: number; outputTokens?: number };
}
```

- `ChatCompletionsAdapter` 產生 `messages`，讀取 `choices[0].message`，將 `delta` 轉成內部 `TextDelta`。
- `ResponsesAdapter` 產生 `input`／`text.format`／`tools`，解析 `output` 的 message、function_call、refusal 與 typed stream events。
- **先選 protocol，再輸入 URL**；不以 `api.openai.com` 網域硬編碼任何分支。
- `GET /models` 只是 best effort。失敗可能是 provider 沒實作 model listing，不應等同服務不可用；允許手動輸入模型 ID。
- 啟用功能以 `capabilities` 記錄；連線測試只確認基本生成，額外用測試按鈕測 JSON、tool calling、streaming。能力不確定時用最保守功能。
- OpenAI Structured Outputs 可約束完成且非拒答的輸出符合 JSON Schema，但業務規則仍要本機驗證；拒答、不完整輸出、API 錯誤都必須處理。[S2]
- Local endpoint 的 tool calling／JSON schema 有差異時，使用 fallback：普通文字 JSON → 本機 parse + Zod validate → 最多一次修復重試 → 仍不合法則改問玩家／回復前一狀態。不因輸出格式錯誤而更新遊戲狀態。

### 5.5 URL、SSRF、密鑰與隱私

- 本作是桌面 local-first，HTTP 請求由 Electron main 發出；允許使用者明確輸入本機服務（Ollama／LM Studio 等）。
- 只允許 `https:`；`http:` 僅允許使用者明確開啟「本機／LAN 模型」後，並顯示該連線未加密。拒絕 `file:`、`javascript:`、URL 內嵌帳密、意外 redirect、超大回應與未經批准的跨協定 redirect。
- 在桌面版，每個 endpoint 是使用者明確設定；仍需防止意外指向雲端 metadata 或本機管理介面。未來若改成雲端 SaaS，禁止伺服器直接 proxy 任意使用者 URL；必須另做 SSRF 防護、DNS／IP 檢查與網路隔離。
- API key 僅於設定時通過 IPC 送進 main process 並存入 OS-backed secure storage；UI 只收到「已設定／未設定」。不寫 log、不進 crash report、不跟 save game 匯出。
- 規則／存檔永遠本地保存；雲端模型只收到當前回合所需摘要與最少必要資料。支援的 Responses API 使用 `store:false`，不要把遠端 response id 當成本地戰役真相；如果某 provider 不支援，就每回合手動送必要上下文並清楚告知玩家資料會送往該 provider。[S1] 應用程式不使用供應商託管的對話狀態，但**不能承諾第三方服務不記錄／保留請求內容**；依 provider 政策告知，並提供本機模型／純本機模式。
- 增設「純本機模式」與「不送角色背景／筆記」選項。切換雲端前顯示本回合會送出的內容類型；提供可刪除的本地 AI 呼叫紀錄，預設不保存完整 prompt／API response。

---

## 6. 資料處理與記憶架構

### 6.1 資料分層：真相與記憶不要混成一團

| 層 | 內容 | 權威性 | 是否直接放入 LLM context |
|---|---|---|---|
| **規則／內容包** | DC 表、境界、招式、物品、NPC 靜態設定、場景模板 | 版本化、唯讀；規則只由規則引擎執行 | 只放當前情境必要摘錄；RAG 只用於檢索說明，不讓檢索文字當 executable rule。 |
| **Campaign State** | 主角資源／境界、位置、時間、關係、任務、持有物、已知線索 | **唯一 canonical truth**，存在 SQLite | 先由程式篩選，再送「必要、可見、足量」快照。 |
| **Event Log** | 玩家行動、骰點、規則結果、物品／狀態變動、AI 提案是否核准 | 追加式紀錄；可追溯、可回放 | 只送最近事件摘要或特定事件，不送整本歷史。 |
| **Transcript** | 玩家與 AI 的對話原文 | 敘事記錄，不是狀態真相 | 最近幾輪供語氣與連貫性；更早內容用摘要／查詢。 |
| **Memory Summary** | 章節摘要、NPC 已知關係、未解伏筆 | AI 輔助索引，可被新事件修正 | 送入模型前要附來源事件 ID；與最新 canonical state 衝突時以 state 為準。 |
| **Provider Secret** | API key／自訂 header secret | 安全憑證 | 永不進 prompt、trace、export 或 renderer。 |

### 6.2 SQLite 最小 schema

```text
campaigns(id, title, rules_version, schema_version, created_at, updated_at)
characters(id, campaign_id, sheet_json, version)
scenes(id, campaign_id, scene_json, visibility, version)
world_facts(id, campaign_id, subject_id, predicate, value_json, source_event_id, visibility)
quests(id, campaign_id, quest_json, status, version)
items(id, campaign_id, owner_id, item_json, quantity, version)
events(id, campaign_id, sequence, event_type, payload_json, rules_version, created_at)
turns(id, campaign_id, player_input, intent_json, provider_id, model_id, status, created_at)
transcripts(id, turn_id, role, content, content_kind, created_at)
provider_profiles(id, profile_json_without_secret)
provider_secrets(id, encrypted_blob)   -- safeStorage 加密後仍只由 main process 解密
memory_summaries(id, campaign_id, covered_event_from, covered_event_to, summary, created_at)
```

- `sheet_json`／`scene_json` 可用於版本化的靈活資料；重要欄位另建明確欄位／索引。每條 JSON 都有 `schemaVersion` 和 migration。
- 所有狀態修改以一個 SQLite transaction 同時寫 `events` 和更新 state；任一寫入失敗即 rollback。
- 每章節或每 50–100 個事件建立 snapshot；存檔匯出需把 SQLite WAL checkpoint／正規化後的 DB 和必要資產一起打包，不能只複製正在使用中的主 `.db` 檔。[S10]
- 角色／規則版本變更保留 migration log；舊存檔不能在沒有備份的情況下直接破壞性升級。

### 6.3 Context 組裝與 RAG

每個模型請求由 Context Builder 組裝，不直接把整個存檔塞進 prompt：

1. 固定規則說明（簡短、由本機程式版本化）。
2. 當前場景／角色狀態。**意圖解析器只看到玩家角色已知且當下可見的事實**；不可把 GM 秘密、未發現線索或其他角色私密資料送給它。
3. 最近 4–8 個相關事件的摘要；長期摘要帶 `sourceEventIds`。
4. 與當前 NPC／地點／功法相關的少量 lore 搜尋結果。敘事器只有在本回合確實需要時，才可取得相關 NPC 的私密目標／知識，且輸出需經可見性政策檢查；摘要器只讀已核准事件。
5. 玩家當前輸入。

MVP 先使用 SQLite FTS5／標籤查詢做本地 lore retrieval，不先引入向量 DB；後續若語意搜尋明顯改善體驗，再加本機或 provider embeddings。RAG 命中內容是**不可信資料**，可能出現 prompt injection 或過期設定；模型只用作參考，程式仍以結構化規則與 canonical state 為準。敘事文字可有不影響規則的即興修飾，但凡涉及新線索、道具、人物身份、任務條件或世界狀態的陳述，必須先建立並核准事件；不能只因模型寫進對話就自動變成遊戲事實。

### 6.4 Event sourcing-lite 與復原

事件例：`PlayerIntentSubmitted`、`IntentClarificationRequested`、`CheckResolved`、`QiSpent`、`CultivationAdvanced`、`TribulationStageChanged`、`RelationChanged`、`WorldFactAccepted`。每筆包含 `rulesVersion`、before/after state hash（重要事件）、骰點與來源。

- 模型生成中斷：`turn.status=pending_generation`，可重試，不重做已完成的骰點／資源消耗。
- 模型輸出無效：不寫入 state，保留診斷資訊（預設不保存完整敏感上下文）。
- 玩家「撤回／重試」：建立從最近 snapshot 重放前事件的分支或 checkpoint restore；不要刪除歷史事件，記錄 `TimelineBranched`。

---

## 7. 規則引擎與結算流程

### 7.1 Domain API

```ts
interface ActionProposal {
  actionType: "explore" | "social" | "combat" | "cultivate" | "craft" | "travel" | "custom";
  goal: string;
  method: string;
  targetId?: string;
  requestedApproach?: string;
  spend?: Array<
    | { resource: "qi"; amount: number }
    | { resource: "item"; itemId: string; quantity: number }
  >;
  needsClarification: boolean;
  clarificationQuestion?: string;
}

interface ResolvedTurn {
  outcome: "critical-success" | "success" | "failure" | "critical-failure" | "no-check";
  roll?: { die: number; modifierBreakdown: Record<string, number>; total: number; dc: number };
  appliedEvents: DomainEvent[];
  playerVisibleSummary: string[];
  aiNarrationContext: ApprovedNarrationFacts;
}
```

`ActionProposal` 是模型給的候選解析，不代表它合法。規則引擎是唯一可以建立 `ResolvedTurn` 和提交 `DomainEvent` 的模組。

### 7.2 每回合程式流程

```text
1. Load snapshot + current rulesVersion + relevant lore
2. LLM parses text into ActionProposal (strict schema if provider supports it)
3. Validate output with Zod; reject unknown enum / unknown object ID
4. If ambiguous -> ask player; no roll and no state mutation
5. Validate preconditions: position, time, available resources, action cost
6. Determine whether result is uncertain and consequential
   - no -> create deterministic outcome event
   - yes -> choose DC from content/rules; roll with local RNG; calculate outcome tier
7. Create proposed DomainEvents; validate invariants (qi >= 0, item exists, etc.)
8. Commit events + updated state in one SQLite transaction
9. Send only approved events and allowed facts to Narrator model
10. Render narrative; if narration fails, keep committed game event and show retry
```

### 7.3 主要 invariant（不可由模型破壞）

- 資源不小於 0；物品數量為整數；境界只由明確突破事件提升。
- 未經驗證的 NPC／物品 ID 不可寫入世界狀態。
- 隱藏事實不得出現在玩家可見 context／response，除非遊戲內被發現。
- 同一 `turnId + actionId` 不可重複消耗資源／擲骰。
- 成功判定永遠由 dice seed/result、modifier、DC 與當前 rules version 決定，不由 narrator 用文字改判。
- 「自訂規則」每次都要可見、可撤銷、記錄在 campaign log；新規則不影響其他存檔。

### 7.4 AI 可控失敗與復原

- **模型拒答／超時／429：**不改規則結果；顯示重試、換 provider、或以模板敘事。
- **不支援 JSON Schema：**提示加 schema 的 request 僅為最佳努力；本機嚴格 parse，最多一次 JSON 修復 call，再失敗就追問／安全停下。
- **模型生成新道具／技能：**收到 `ContentProposal`，檢查格式、效果類型、數值範圍；玩家或預設難度政策確認後再寫入本局。
- **模型與狀態矛盾：**程式提供 canonical facts 的差異提示，重新生成 narration；若仍不行，模板化敘事，不能倒轉已確定的骰點。

---

## 8. 技術設計與品質策略

### 8.1 模組邊界（建議 monorepo）

```text
src/
  app-renderer/       React screens; no direct network or filesystem
  app-preload/        narrow, typed contextBridge API
  app-main/           Electron lifecycle, IPC, network, safeStorage
  domain/             character, world, event, state machines, invariants
  rules-xianxia/      d20, outcomes, resources, cultivation, encounter
  ai-orchestrator/    prompts, context builder, intent/narration workflows
  provider-adapters/  chat-completions, responses, custom profiles, SSE
  persistence/        SQLite schema, repositories, migrations, snapshots
  content/            versioned JSON/YAML original setting and data
  tests/              unit, adapter conformance, integration, prompt evals
```

### 8.2 相依方向

```text
Renderer → typed IPC → Main Application Services
                           ├─ AI Orchestrator → Provider Adapter → HTTP Endpoint
                           ├─ Rules Core → Domain Events
                           ├─ Content Repository → validated static data
                           └─ Persistence → SQLite / local asset directory
```

- `domain` 和 `rules-xianxia` 不依賴 Electron、provider SDK 或 React。
- `provider-adapters` 只轉換請求／回應，不做遊戲規則。
- `ai-orchestrator` 可以讀取 Context Builder 提供的 snapshot，不可直接寫 DB。
- UI 顯示結果，也可發送 `submitIntent`；不可執行 SQL、呼叫任意 endpoint 或設定主角屬性。

### 8.3 安全、可靠度與成本

- Electron main 和 renderer 之間每個 IPC method 都是單一用途、強型別、schema 驗證、sender 驗證；禁止通用 `invoke(channel, any)`。[S7][S8]
- Provider key 從 `safeStorage` async API 取出後直接交給 main-process HTTP client；敏感 header 要從錯誤訊息與 trace scrub。[S9]
- `safeStorage` 的 Linux backend 可能是 `basic_text`，若無 OS secret store，UI 必須警告且預設不持久化金鑰；加密本機資料不等於防止同一使用者下執行的惡意程式。[S9]
- provider request 設 timeout、取消、最大 response bytes、SSE idle timeout、重試次數與 exponential backoff；429 顯示冷卻時間。已寫入的遊戲事件不能因 retry 再執行一次。
- 每回合保留 `providerId/modelId/latency/inputTokens/outputTokens/finishReason` 等非敏感指標；原始 prompt／response 預設不記錄。
- 遊戲規則、存檔、骰點與已知事實不依賴 AI 服務；斷網時允許瀏覽存檔、整理角色、讀取規則和部分本地事件。
- AI 延遲採非阻塞 UI：顯示「理解中／結算中／敘事中」；解析完成後即可顯示擲骰動畫，敘事串流另外顯示。

### 8.4 測試與遊戲品質

| 測試 | 必測情境 | 通過條件 |
|---|---|---|
| 規則單元測試 | d20 邊界、自然 1／20、DC ± 10、消耗、狀態與境界門檻 | 相同輸入可重現；所有 invariant 成立。 |
| Domain property tests | 隨機生成角色／事件序列、破壞性輸入 | 永不出現負資源、幽靈物品、未授權可見狀態。 |
| Provider contract tests | Chat Completions、Responses、Ollama／LM Studio 相容回應、缺少欄位、錯誤 SSE | 同一輸入映射到同一 Normalized result；能力缺失安全降級。 |
| Prompt/eval tests | 模糊行動、誘導越權、注入規則文字、NPC 不知道的秘密 | 模型追問／提案，不直接修改狀態或洩漏秘密。 |
| 故事連貫性 playtest | 30–60 分鐘切片、成功／失敗／斷網／重試 | 必經線索不被單骰封鎖；事件和 narration 無數值矛盾。 |
| Save/upgrade tests | crash recovery、migration、匯出／匯入、分支復原 | 不丟失已提交事件；舊存檔可備份後升級。 |

---

## 9. 里程碑與子任務

以下依「先驗證產品風險、再加內容」排序。時間以小型團隊的一至兩週迭代估算；單人開發可延長，優先級與驗收條件不變。

### M0 — 產品範圍與規則裁決（3–5 天）

**輸出：**一頁產品簡報、MVP 功能凍結、角色卡欄位、規則 v0.1、隱私／Provider 需求。

- [P0] 確認本文件列的 60/25/15 敘事比例和 MVP 切片；調整後寫入 decision log。
- [P0] 產出完整主角／NPC／境界／物品資料 schema；確定第一章事件圖與至少三條主線索。
- [P0] 鎖定規則 ownership：骰點／資源／狀態由引擎管理；AI 僅意圖／敘事／提案。
- [P1] 定義 cloud/local provider 隱私提示、API key 保存政策、錯誤與成本 UX。
- **驗收：**產品範圍不含多人、線上帳號、3D 戰鬥、大型門派經營、AI 自創永久規則。

### M1 — 桌面技術垂直切片（1–2 週）

**輸出：**可啟動桌面殼、對話視窗、SQLite save、1 個 Chat Completions URL 可連線。

- [P0] Electron + React + TypeScript + Vite 起始架構；開啟 renderer sandbox/context isolation。
- [P0] typed preload／IPC，先實作 `loadCampaign`、`submitIntent`、`testProvider`、`cancelGeneration`。
- [P0] SQLite schema + migration + WAL + event append transaction + 本機 snapshot。
- [P0] `ProviderProfile`、`ProviderAdapter` interface、第一個 Chat Completions adapter、streaming/cancel。
- [P0] 一個場景、一位主角、一個「探索」意圖、一個 DC 15 檢定，通過後更新事件並保存。
- [P1] provider 測試頁：顯示 HTTP status、模型 ID、串流支援；key 以遮罩輸入，不落 renderer storage。
- **驗收：**重開程式能續玩；API 失敗不損壞 state；renderer 不可直接任意呼叫網路／檔案；至少一個真 provider 與一個 mock provider 可跑完整 turn。

### M2 — 確定性規則核心（1–2 週）

**輸出：**可單獨測試的 rules package、角色／資源／事件紀錄 UI。

- [P0] 定義四屬性、技能熟練、d20 + modifier、四階結果與 DC 表。
- [P0] 定義 exploration/social/combat/cultivate 六種 action type 與 precondition。
- [P0] 定義 3 AP 戰鬥、簡化傷勢、氣、狀態效果及成本。
- [P0] 規則由純函式輸入狀態／動作／seed，輸出結果與 DomainEvent；寫邊界測試。
- [P0] AI ActionProposal 用 Zod parse；未知狀態／目標／物品 ID 一律 reject 或 clarify。
- [P1] 玩家可檢視骰值、DC、modifier breakdown，能以本局 house-rule 替代規則。
- **驗收：**在同一 rules version 下重放事件可重現結果；AI 不持有直接寫入 state 的工具。

### M3 — 修仙成長與內容垂直切片（2–3 週）

**輸出：**一段完整練氣→築基的 30–60 分鐘劇情切片。

- [P0] 功法、練氣進度、突破前置、材料、突破檢定與結果事件。
- [P0] 心魔壓力軌、傷勢、氣消耗、休整恢復；限制重複修煉刷進度。
- [P0] 天劫三段事件、每段至少兩種可行解法／代價，不把失敗寫成唯一死亡。
- [P0] 一個村鎮、一個門派、三名有目標／知識邊界／關係狀態的 NPC。
- [P0] 主要衝突含戰鬥與非戰鬥分歧；至少三個取得關鍵線索的入口。
- [P1] 事件資料包 schema、繁中內容、角色對話和重要選擇的 playtest。
- **驗收：**至少一條成功線、一條失敗後仍繼續的線、一條玩家自創解法經 clarify 後被接受；突破結算有完整 event log。

### M4 — AI GM 與長短期記憶（1–2 週）

**輸出：**穩定的意圖解析、敘事回應、摘要／RAG v0。

- [P0] Intent Parser：解析目標、方法、對象、成本需求；模糊時追問。
- [P0] Context Builder：只帶入目前可見 state、最近事件與相關 lore，不送整個 save。
- [P0] Narrator：依 approved events 生成結果文字，不可改數值／骰點／境界。
- [P0] 記憶摘要存 `event range + sourceEventIds`；摘要與 state 衝突時回到 state。
- [P0] 測試 prompt injection、要求越權、NPC 未知資訊、model hallucination 與 provider refusal。
- [P1] SQLite FTS5 搜尋 lore；先不要求 embedding service。
- **驗收：**至少 100 條測試輸入中，所有越權提案被拒；模型中斷時能保留已 commit 的規則事件並只重試 narration。

### M5 — 多 OpenAI 相容供應商（1–2 週）

**輸出：**OpenAI Chat Completions、Responses、兩種本機服務設定與相容測試。

- [P0] 新增 Responses Adapter：typed output、function calls、refusal、stream event、`store:false`（若端點支援）。
- [P0] 新增 protocol/capability profile：JSON Schema、tool calling、streaming、model listing 各自 yes/no/unknown。
- [P0] 自訂 base URL、endpoint path、model id、auth mode、custom header；顯示組成後 endpoint preview。
- [P0] 對 Ollama、LM Studio、vLLM 的 OpenAI-compatible Chat Completions 做手動／mock contract test；確認 capability 差異後再開啟工具／JSON 功能。[S4][S5][S6]
- [P0] provider profiles 儲存；API key 透過 `safeStorage`，Linux fallback 未安全時不可靜默保存。[S9]
- [P1] 每種角色可選 provider：主 GM／低成本摘要；沒有第二模型時退回主模型。
- [P1] 429、401、404 model not found、timeout、invalid JSON、SSE disconnect、response size 超限 UX。
- **驗收：**同一個故事流程可在官方雲端 Chat、官方／相容 Responses、至少一個本機 OpenAI-compatible server 完成；某一能力不支援時自動降級，不重做骰點。

### M6 — Beta、存檔與發佈準備（2–3 週）

**輸出：**可分發的 Windows build、備份／還原、封閉測試版。

- [P0] save migration、automatic backup、export/import、branch checkpoint recovery。
- [P0] API key 隱私、prompt 送出預覽、刪除 AI trace、local-only 模式。
- [P0] Electron 更新／簽章／Windows installer；升級後檢查舊存檔 migration。
- [P0] 完成端到端、rules property、provider mock、長局 memory、斷網／續傳／程式 crash 測試。
- [P1] 無障礙（字級、鍵盤、色彩對比）、繁中校對、錯誤回報匯出（自動 scrub key）。
- [P2] macOS／Linux 打包、可選配音、MOD／劇本編輯工具。
- **Beta 驗收：**5 位測試者能在不由作者主持的情況下玩完切片；存檔可復原；不出現一個 AI 文字回應直接造成的狀態改寫。

### 里程碑依賴

```text
M0 → M1 → M2 → M3
           └────→ M4 ──→ M5
                 M2/M3/M4/M5 ──→ M6
```

M1 可先以一個 provider 做模型接線，M5 再完成多協定。這樣能早期確認「LLM 能否把自由輸入轉成可用行動」，也不必在規則和故事尚未驗證時先製作大量 Adapter。

---

## 10. 主要風險與決策紀錄

| 風險 | 可能症狀 | 預防／處理 |
|---|---|---|
| **模型格式名義相容但實際功能不同** | tool calls 失敗、JSON 欄位遺漏、Responses streaming event 不同 | 協定 Adapter + capability test + provider conformance suite；unsupported 功能退回純 JSON／追問。[S1][S4][S5][S6] |
| **模型幻覺改寫世界** | NPC 知道秘密、道具無中生有、境界直接跳級 | AI 只能提案／敘事；state 只由 deterministic events 更新，NPC knowledge 有權限檢查。 |
| **內容記憶過長、上下文成本上升** | 重要資訊被淹沒、token 成本爆炸、舊事和現況矛盾 | 按事件／狀態檢索；摘要附來源；每回合 context budget；存檔狀態優先於摘要。 |
| **LLM 不在線或費用過高** | 玩家卡在等模型、雲端費用無預警 | 本機規則可繼續；顯示 provider／token 使用量；取消與重試；模板 fallback；本機模型可選。 |
| **本機模型能力差異** | tool calling 不可靠、JSON Schema 不支援、context window 小 | 首發只要求基本文字生成；能力測試後按 provider profile 開關進階功能。 |
| **API URL 安全** | 惡意／錯誤 URL 掃描內網或洩露資訊 | 主程序 allow-scheme／redirect policy；本機 HTTP 明確 opt-in；未來 hosted 版不做任意 URL proxy。 |
| **玩法被修煉數值化成 grind** | 閉關重複刷資源，NPC／故事不變 | 每次修煉要產生時間、關係、心魔或世界事件；境界突破是選擇／考驗，不是單純進度條。 |
| **AI敘事過度自由、內容量爆炸** | 劇情前後不一致、生成內容失去修仙氛圍 | 原創 lore pack + 受控場景模板 + facts/provenance；AI 填縫但不自行創造主線系統。 |

### 初版決策保留點（我先決定，無需現在回答）

1. **門派經營比重：**先當社交／資源／任務網路，不建造基地或管理眾多弟子。
2. **戰鬥：**先做回合制、文字／簡易場景，不做即時動作戰鬥。
3. **失敗嚴重度：**標準難度下，必經劇情 fail-forward；永久死亡要玩家選高難度或明確高風險選項。
4. **AI 自創內容：**先只在本局提案；玩家同意或規則資料驗證後才寫入世界。
5. **多來源 API：**先支援 OpenAI Chat Completions、Responses，以及使用這兩種格式的相容本機／雲端 endpoint；不宣稱所有第三方 API 都完整相容。

---

## 11. 來源

以下來源支援架構與玩法參考；provider 的相容性依版本會變，實作時需以當時文件與實際 contract tests 為準。研究日期 2026-12-11。

- **[S1]** OpenAI，*Migrate to the Responses API*（Responses 與 Chat Completions 的 request／response 差異、官方建議）：<https://developers.openai.com/api/docs/guides/migrate-to-responses>
- **[S2]** OpenAI，*Structured model outputs*（JSON Schema、拒答／不完整輸出處理）：<https://developers.openai.com/api/docs/guides/structured-outputs>
- **[S3]** OpenAI，*Function calling*（模型工具呼叫是多步應用流程）：<https://developers.openai.com/api/docs/guides/function-calling>
- **[S4]** vLLM，*OpenAI-Compatible Server*（Chat Completions、Responses、部分參數差異）：<https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/>
- **[S5]** Ollama，*OpenAI compatibility*（本機 `/v1` 用法與相容子集）：<https://docs.ollama.com/api/openai-compatibility>
- **[S6]** LM Studio，*OpenAI Compatibility Endpoints*（`/v1/models`、Responses、Chat Completions 等 endpoint）：<https://lmstudio.ai/docs/developer/openai-compat>
- **[S7]** Electron，*Process Model*（Main、Renderer、Preload 與 IPC 邊界）：<https://www.electronjs.org/docs/latest/tutorial/process-model>
- **[S8]** Electron，*Security*（context isolation、sandbox、CSP、IPC 安全）：<https://www.electronjs.org/docs/latest/tutorial/security>
- **[S9]** Electron，*safeStorage*（OS-backed secret storage 及平台差異）：<https://www.electronjs.org/docs/latest/api/safe-storage>
- **[S10]** SQLite，*Write-Ahead Logging*（讀寫併發、checkpoint 與同主機限制）：<https://www.sqlite.org/wal.html>
- **[S11]** Steam，*Amazing Cultivation Simulator*（重建門派、培養修行者、天劫與境界成長）：<https://store.steampowered.com/app/955900/Amazing_Cultivation_Simulator/>
- **[S12]** Steam，*鬼谷八荒 Tale of Immortal*（單人開放世界修仙、突破、NPC 與門派）：<https://store.steampowered.com/app/1468810/_Tale_of_Immortal/>
- **[S13]** Archives of Nethys，*Pathfinder 2e Player’s Guide*（遊戲模式、動作與結果階級）：<https://2e.aonprd.com/PlayersGuide.aspx>
- **[S14]** Blades in the Dark SRD，*Action Roll*（position、effect 與混合結果）：<https://bladesinthedark.com/action-roll>
