# 🏛️ Agents 架構藍圖

> 本文件解析本 workspace 內**所有 Skill** 與 `CLAUDE.md` 權威架構的相互呼應關係，並闡述其背後的 **Agent 工程（Agent Engineering）** 與 **Loop 工程（Loop Engineering）** 設計哲學。
>
> 專案定位：**.NET Core MVC + Web API 混合站台**｜前端**完全離線**｜畫面**古典風格（Classic）**

---

## 目錄

1. [總覽：一個 CLAUDE.md，五個專職 Agent](#1-總覽一個-claudemd五個專職-agent)
2. [Skill × CLAUDE.md 對應矩陣](#2-skill--claudemd-對應矩陣)
3. [技能生態系拓撲圖](#3-技能生態系拓撲圖)
4. [Agent 工程設計架構](#4-agent-工程設計架構)
5. [Loop 工程設計架構](#5-loop-工程設計架構)
6. [端到端開發流程時序](#6-端到端開發流程時序)
7. [分層架構與技能落點](#7-分層架構與技能落點)
8. [設計原則總結](#8-設計原則總結)

---

## 1. 總覽：一個 CLAUDE.md，五個專職 Agent

`CLAUDE.md` 是**權威架構藍圖（Authoritative Blueprint）**，它不寫程式，而是**編排（orchestrate）** 一組各司其職的 Skill。每個 Skill 都是一個「專職 Agent」——擁有單一職責、自帶知識庫（`references/`）、並在流程中的特定閘門被觸發。

```mermaid
mindmap
  root((CLAUDE.md<br/>權威藍圖))
    規格與計畫
      sdd-creator
        規格驅動設計
        產出 plan.md
    架構規範
      net-core-app
        N-Layer 分層
        離線資源安裝
    設計
      ui-ux-pro-max
        配色 / 字型 / 版面
        古典風格篩選
    資安閘門
      owasp-2025-checklist
        Top 10:2025 Web
        API Top 10:2023
    測試閘門
      test-detect
        單元 / 整合測試
        Playwright E2E
```

**核心理念**：`CLAUDE.md` 定義了「**先架構 → 再設計 → 實作 → 資安稽核 → 測試驗證**」的鐵律，而每個 Skill 正是這條流水線上的一個工站（workstation）。兩道閘門（資安、測試）皆亮綠燈，一段工作才算完成。

---

## 2. Skill × CLAUDE.md 對應矩陣

下表列出每個 Skill 如何**具體呼應** `CLAUDE.md` 的條文：

| Skill | 角色定位 | 對應 CLAUDE.md 章節 | 呼應的硬性規範 |
|-------|---------|--------------------|---------------|
| 🗂️ **sdd-creator** | 規劃 Agent | 開發起手式 § 步驟 1〜3 | 先有規格再寫碼；產出 `plan.md`；由內而外分層規劃 |
| 🏗️ **net-core-app** | 架構 Agent | 後端分層架構、前端架構 | `Web→Services→Infrastructure→Core` 單向依賴；薄控制器；DTO 不外洩；離線資源安裝 |
| 🎨 **ui-ux-pro-max** | 設計 Agent | 前端架構 §「古典風格畫面規範」 | UI 前先查配色/字型/版面；**須往古典方向篩選**（捨棄 glassmorphism 等現代語彙） |
| 🛡️ **owasp-2025-checklist** | 資安閘門 Agent | 開發起手式 § 步驟 4「資安稽核閘門」 | Top 10:2025（Web）+ API Top 10:2023；🔴 有 ⚠️/❌ 禁止往下 |
| 🧪 **test-detect** | 測試閘門 Agent | 開發起手式 § 步驟 5「測試驗證閘門」 | 單元/整合 + Playwright E2E；🔴 未全綠禁止往下 |

> **輔助技能**：`playwright-cli` 被 `test-detect` 用於驅動 E2E；`python-skills` 屬 Flask 技術棧，**不適用**本 .NET 專案。

---

## 3. 技能生態系拓撲圖

Skill 之間並非孤島，它們透過 `CLAUDE.md` 的流程被串接、被相互引用：

```mermaid
graph TD
    CM[["📜 CLAUDE.md<br/>權威藍圖 / 編排者"]]

    subgraph 規劃層 [" "]
        SDD["🗂️ sdd-creator<br/><i>規格驅動設計</i>"]
    end

    subgraph 建構層 [" "]
        NCA["🏗️ net-core-app<br/><i>分層架構規範</i>"]
        UUX["🎨 ui-ux-pro-max<br/><i>古典設計智庫</i>"]
    end

    subgraph 閘門層 [" "]
        OWASP["🛡️ owasp-2025-checklist<br/><i>資安稽核閘門</i>"]
        TEST["🧪 test-detect<br/><i>測試驗證閘門</i>"]
    end

    PW["🎭 playwright-cli<br/><i>E2E 驅動</i>"]

    CM ==>|定義流程| SDD
    CM ==>|定義分層| NCA
    CM ==>|定義風格| UUX
    CM ==>|強制閘門①| OWASP
    CM ==>|強制閘門②| TEST

    SDD -.->|計畫引用架構| NCA
    SDD -.->|計畫引用設計| UUX
    SDD -.->|計畫納入閘門| OWASP
    SDD -.->|計畫納入閘門| TEST
    UUX -.->|古典風格落地| NCA
    TEST -->|呼叫| PW

    OWASP ==>|🟢 綠燈才放行| TEST

    classDef blueprint fill:#1a237e,stroke:#c5a572,stroke-width:3px,color:#fff
    classDef plan fill:#2e4a3a,stroke:#c5a572,color:#fff
    classDef build fill:#3a2e4a,stroke:#c5a572,color:#fff
    classDef gate fill:#5a1e1e,stroke:#c5a572,color:#fff
    class CM blueprint
    class SDD plan
    class NCA,UUX build
    class OWASP,TEST gate
```

**圖例解讀**：
- **粗實線（==>）**：`CLAUDE.md` 對各 Skill 的**強制編排**。
- **虛線（-.->）**：Skill 之間的**知識引用**（例如計畫書引用架構規範）。
- **閘門串接**：資安閘門通過後方進入測試閘門，形成不可逆的品質關卡序列。

---

## 4. Agent 工程設計架構

### 4.1 什麼是這裡的「Agent」

本專案的每個 Skill 都是一個**輕量專職 Agent**，具備三個工程特徵：

```mermaid
graph LR
    subgraph Agent ["單一 Skill Agent 的解剖"]
        direction TB
        A1["🎯 <b>單一職責</b><br/>Single Responsibility<br/>只做一件事並做好"]
        A2["📚 <b>自帶知識庫</b><br/>references/*.md<br/>官方清單 / 範本 / 規範"]
        A3["🚦 <b>觸發條件</b><br/>description 中的<br/>When to Use"]
    end
    A1 --- A2 --- A3
    classDef a fill:#2e4a3a,stroke:#c5a572,color:#fff
    class A1,A2,A3 a
```

| 特徵 | 說明 | 實例 |
|------|------|------|
| **單一職責** | 每個 Agent 只負責流程中的一個工站 | `owasp-2025-checklist` 只做資安、不碰測試 |
| **自帶知識庫** | `references/` 內含權威資料，避免杜撰 | `web-top10-2025.md`、`test-templates.md` |
| **明確觸發** | frontmatter `description` 精確描述觸發時機 | 「涉及認證、授權、輸入處理…時使用」 |

### 4.2 編排式多 Agent 架構（Orchestrated Multi-Agent）

`CLAUDE.md` 扮演**編排者（Orchestrator）**，而非執行者。它把一個大任務**分解**給對應的專職 Agent，再**匯聚**其結果決定是否放行——這是典型的 **Orchestrator–Worker** 模式。

```mermaid
graph TD
    U([👤 使用者需求]) --> O{{"📜 CLAUDE.md<br/>Orchestrator"}}

    O -->|"1. 規劃"| W1["🗂️ sdd-creator"]
    W1 -->|plan.md| O
    O -->|"2. 設計"| W2["🎨 ui-ux-pro-max"]
    W2 -->|古典設計決策| O
    O -->|"3. 架構實作"| W3["🏗️ net-core-app"]
    W3 -->|分層程式碼| O
    O -->|"4. 資安稽核"| G1{"🛡️ OWASP 閘門"}
    G1 -->|"🔴 ⚠️/❌"| O
    G1 -->|"🟢 全綠"| G2{"🧪 測試閘門"}
    G2 -->|"🔴 失敗"| O
    G2 -->|"🟢 全綠"| DONE([✅ 該段工作完成])

    classDef orch fill:#1a237e,stroke:#c5a572,stroke-width:3px,color:#fff
    classDef worker fill:#2e4a3a,stroke:#c5a572,color:#fff
    classDef gate fill:#5a1e1e,stroke:#c5a572,color:#fff
    classDef done fill:#1b5e20,stroke:#c5a572,color:#fff
    class O orch
    class W1,W2,W3 worker
    class G1,G2 gate
    class DONE done
```

**關鍵設計**：Worker Agent 完成後**把控制權交還 Orchestrator**，由 `CLAUDE.md` 決定下一步。閘門 Agent（🛡️🧪）具有**否決權（veto）**——紅燈時把任務**打回**上一階段重做，形成回饋迴路（見下節）。

---

## 5. Loop 工程設計架構

**Loop Engineering** 是本專案品質保證的核心：透過**閉環回饋（closed-loop feedback）**，讓「紅燈→修正→回歸→綠燈」自動迭代，直到滿足條件才放行。

### 5.1 雙閘門紅綠燈迴路

```mermaid
flowchart TD
    START([程式碼生成 / 修改]) --> AUDIT

    subgraph LOOP1 ["🛡️ 資安閘門迴路"]
        AUDIT[執行 owasp-2025-checklist<br/>逐條標記 ✅/⚠️/❌]
        AUDIT --> Q1{全部 ✅ ?}
        Q1 -->|"🔴 有 ⚠️/❌"| FIX1[定位風險 → 修正程式碼]
        FIX1 --> AUDIT
    end

    Q1 -->|"🟢 全綠"| TESTLOOP

    subgraph LOOP2 ["🧪 測試閘門迴路"]
        TESTLOOP[執行 test-detect<br/>單元 + 整合 + Playwright E2E]
        TESTLOOP --> Q2{全部通過 ?}
        Q2 -->|"🔴 有失敗"| FIX2[定位 → 修訂 → 回歸]
        FIX2 --> TESTLOOP
    end

    Q2 -->|"🟢 全綠"| PASS([✅ 兩道閘門皆綠<br/>回報結果並放行])

    classDef gate fill:#5a1e1e,stroke:#c5a572,color:#fff
    classDef fix fill:#4a3a1e,stroke:#c5a572,color:#fff
    classDef pass fill:#1b5e20,stroke:#c5a572,color:#fff
    class AUDIT,TESTLOOP gate
    class FIX1,FIX2 fix
    class PASS pass
```

**兩個迴路的工程意義**：

| 迴路 | 進入條件 | 終止條件 | 失敗行為 |
|------|---------|---------|---------|
| 🛡️ **資安迴路** | 任何程式碼變更後 | 所有項目 ✅ | 打回修正，**禁止**進入測試迴路 |
| 🧪 **測試迴路** | 資安迴路綠燈後 | `dotnet test` + E2E 全綠 | 定位→修訂→回歸，**禁止**進入下一功能 |

### 5.2 SDD 階段閘門迴路（規劃期的 Loop）

`sdd-creator` 本身也是一組迴路——每個階段**未經使用者確認不得前進**，這是「人在迴路中（Human-in-the-Loop）」的設計：

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Specify
    Specify --> Plan: 使用者確認 ✅
    Plan --> Tasks: 使用者確認 ✅
    Tasks --> Write: 使用者確認 ✅
    Write --> [*]: plan.md 存檔

    Specify --> Specify: 需求矛盾 / 假設有誤
    Plan --> Plan: 架構不對齊
    Tasks --> Tasks: 驗收標準不清

    note right of Specify
        每階段皆可回退
        直到使用者裁決
    end note
```

### 5.3 巨觀開發迴圈（Macro Loop）

把上述所有迴路組合，形成一個功能從無到有的**巨觀開發迴圈**——每完成一個功能即回到起點迭代下一個：

```mermaid
flowchart LR
    P["📝 規劃<br/>sdd-creator"] --> D["🎨 設計<br/>ui-ux-pro-max"]
    D --> I["🏗️ 實作<br/>net-core-app 分層"]
    I --> S{"🛡️ 資安閘門"}
    S -->|🔴| I
    S -->|🟢| T{"🧪 測試閘門"}
    T -->|🔴| I
    T -->|🟢| N([✅ 功能完成])
    N -.->|下一個功能| P

    classDef step fill:#2e4a3a,stroke:#c5a572,color:#fff
    classDef gate fill:#5a1e1e,stroke:#c5a572,color:#fff
    classDef done fill:#1b5e20,stroke:#c5a572,color:#fff
    class P,D,I step
    class S,T gate
    class N done
```

> **Loop Engineering 精髓**：品質不是「事後檢查」，而是**內建於流程的閉環**。每一道閘門都是一個 `while (未達標) { 修正; 重測; }` 的自動迴圈，紅燈驅動修正，綠燈驅動前進。

---

## 6. 端到端開發流程時序

以「新增一個功能頁面」為例，各 Agent 的協作時序：

```mermaid
sequenceDiagram
    autonumber
    actor U as 👤 使用者
    participant CM as 📜 CLAUDE.md
    participant SDD as 🗂️ sdd-creator
    participant UUX as 🎨 ui-ux-pro-max
    participant NCA as 🏗️ net-core-app
    participant SEC as 🛡️ owasp-checklist
    participant TST as 🧪 test-detect

    U->>CM: 我要新增「會員管理」頁
    CM->>SDD: 觸發規劃
    SDD->>U: 攤開假設 + 四階段確認
    U-->>SDD: 逐階段確認
    SDD-->>CM: 產出 plan.md

    CM->>UUX: 查古典風格設計
    UUX-->>CM: 配色/字型/版面（古典向）

    CM->>NCA: 由內而外實作分層
    Note over NCA: Core→Infra→Services→Web<br/>+ Vue/axios/SweetAlert2 離線前端
    NCA-->>CM: 分層程式碼

    CM->>SEC: 資安閘門①
    alt 🔴 有 ⚠️/❌
        SEC-->>NCA: 打回修正
        NCA->>SEC: 重新稽核
    end
    SEC-->>CM: 🟢 全綠

    CM->>TST: 測試閘門②
    TST->>TST: dotnet test + Playwright E2E
    alt 🔴 有失敗
        TST-->>NCA: 定位→修訂→回歸
        NCA->>TST: 重跑
    end
    TST-->>CM: 🟢 全綠
    CM-->>U: ✅ 回報稽核與測試結果，放行
```

---

## 7. 分層架構與技能落點

`CLAUDE.md` 的 N-Layer 分層與各 Skill 的作用範圍對照——每一層由哪個 Agent 把關：

```mermaid
graph TB
    subgraph 前端 ["🖥️ 前端（離線 + 古典）"]
        FE["wwwroot: Bootstrap5.3 / Vue3 / axios / SweetAlert2<br/>Views (Razor) + site.css 古典覆寫"]
    end
    subgraph Web ["🌐 Web 層"]
        MVC["MVC Controller → View"]
        API["Web API Controller → JSON<br/>ResponseModel&lt;T&gt;"]
    end
    subgraph Services ["⚙️ Services 層"]
        SVC["IService + 實作<br/>商務邏輯 / BusinessException"]
    end
    subgraph Infra ["🗄️ Infrastructure 層"]
        REPO["DbContext / Repository<br/>AsNoTracking / Migration"]
    end
    subgraph Core ["💎 Core 層"]
        ENT["Entity / DTO / Enum<br/>不依賴任何層"]
    end

    FE -->|axios 呼叫| API
    MVC --> SVC
    API --> SVC
    SVC --> REPO
    REPO --> ENT
    SVC --> ENT

    UUX2["🎨 ui-ux-pro-max"] -.把關.-> FE
    NCA2["🏗️ net-core-app"] -.把關.-> MVC
    NCA2 -.把關.-> SVC
    NCA2 -.把關.-> REPO
    NCA2 -.把關.-> ENT
    SEC2["🛡️ owasp"] -.稽核.-> API
    SEC2 -.稽核.-> SVC
    SEC2 -.稽核.-> REPO
    TST2["🧪 test-detect"] -.驗證.-> FE
    TST2 -.驗證.-> SVC

    classDef layer fill:#1a237e,stroke:#c5a572,color:#fff
    classDef agent fill:#2e4a3a,stroke:#c5a572,color:#fff
    class FE,MVC,API,SVC,REPO,ENT layer
    class UUX2,NCA2,SEC2,TST2 agent
```

> **依賴方向鐵則**：`Web → Services → Infrastructure → Core`，單向、嚴禁逆向。`owasp-2025-checklist` 特別緊盯 API 端點（需同時通過 Web 與 API 兩份 OWASP 清單）。

---

## 8. 設計原則總結

```mermaid
graph LR
    subgraph 原則 ["🎯 五大設計原則"]
        P1["📜 <b>藍圖驅動</b><br/>CLAUDE.md 為唯一權威<br/>所有 Agent 服從之"]
        P2["🧩 <b>單一職責</b><br/>每個 Skill = 一個專職 Agent<br/>自帶知識庫、明確觸發"]
        P3["🎼 <b>編排協作</b><br/>Orchestrator–Worker<br/>分解 → 執行 → 匯聚"]
        P4["🚦 <b>閘門否決</b><br/>資安 / 測試雙閘門<br/>紅燈打回、綠燈放行"]
        P5["🔄 <b>閉環迭代</b><br/>紅燈驅動修正<br/>直到全綠才前進"]
    end
    classDef p fill:#2e4a3a,stroke:#c5a572,color:#fff
    class P1,P2,P3,P4,P5 p
```

| # | 原則 | Agent 工程 | Loop 工程 |
|---|------|-----------|-----------|
| 1 | **藍圖驅動** | `CLAUDE.md` 是編排者而非執行者 | 定義所有迴路的進入/終止條件 |
| 2 | **單一職責** | 每個 Skill 專注一個工站 | 每個 Agent 內含自己的收斂迴圈 |
| 3 | **編排協作** | Orchestrator–Worker 模式 | Worker 交還控制權形成外層迴圈 |
| 4 | **閘門否決** | 閘門 Agent 具 veto 權 | `while(未達標){修正;重測;}` |
| 5 | **閉環迭代** | 人在迴路（SDD 階段確認） | 紅燈→修正→回歸→綠燈 |

---

### 🏁 一句話總結

> **`CLAUDE.md` 是指揮家，五個 Skill 是各聲部樂手；Agent 工程決定「誰在什麼時候上場」，Loop 工程決定「演奏未達標就重來，直到完美才落幕」。**

---

<div align="center">

*本文件依 workspace 現況（`sdd-creator` / `net-core-app` / `ui-ux-pro-max` / `owasp-2025-checklist` / `test-detect`）繪製*
*所有流程與規範以專案根目錄 `CLAUDE.md` 為權威依據*

</div>
