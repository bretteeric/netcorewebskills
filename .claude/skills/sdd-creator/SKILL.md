---
name: sdd-creator
description: 以 SDD（Spec-Driven Design，規格驅動設計）方法，整合本專案 CLAUDE.md 的權威架構藍圖，逐階段釐清需求、precisely 整理與建立完整計畫書，最終儲存為 plan.md。當使用者要求「寫計畫書」「規劃功能／專案」「做 SDD」「產出 plan.md」，或在動手寫任何跨檔案／跨層級的程式碼之前需要先有規格與計畫時使用。
---

# sdd-creator — 規格驅動計畫書產生器

## 目的

在寫任何程式碼之前，先用 **SDD（規格驅動設計）** 把「要做什麼、為什麼做、怎麼做、如何驗收」講清楚，並且**嚴格對齊本專案 `CLAUDE.md` 的架構藍圖**，最終產出一份可執行、可驗收的計畫書 `plan.md`。

計畫書是你與使用者之間的**唯一真實來源（single source of truth）**。沒有規格就寫碼＝猜。

## 權威依據（動工前必讀）

本 skill 的所有產出必須服從專案根目錄 `CLAUDE.md`，特別是：

- **分層架構**：`Web → Services → Infrastructure → Core`，單向依賴，嚴禁逆向。
- **雙 Controller 邊界**：MVC Controller 只回 View（頁面骨架、不承載業務資料）；Web API Controller 回 JSON 供前端 axios 消費。
- **前端離線鐵則**：禁用任何 CDN，Bootstrap 5.3 / Vue 3 / axios / SweetAlert2 一律實體置於 `wwwroot` 並本地引用。
- **古典風格（Classic）**：沉穩色系、serif 標題、對稱留白；覆寫集中於 `wwwroot/css/site.css`。
- **兩道強制閘門**：`owasp-2025-checklist`（資安）→ `test-detect`（測試）；兩道皆綠才算完成。
- **強制對齊 skill**：UI 前查 `ui-ux-pro-max`（篩古典向）；後端規範查 `net-core-app`。

> 動手整理計畫前，**先讀一次專案根目錄的 `CLAUDE.md`**，確認架構、命名、風格、閘門要求，計畫書內容不得與之衝突。

## 閘門式流程（SDD Gated Workflow）

四個階段，**每一階段未經使用者確認，不得進入下一階段**。

```
SPECIFY ──→ PLAN ──→ TASKS ──→ WRITE plan.md
  釐清需求    對齊架構   拆解任務    產出計畫書
   │           │          │           │
   ▼           ▼          ▼           ▼
  使用者確認   使用者確認  使用者確認   使用者確認後存檔
```

### 階段 0：先攤開假設（Surface Assumptions）

在寫任何計畫內容前，**先條列你的假設**，請使用者修正：

```
我目前的假設：
1. 目標平台為 .NET Core MVC + Web API 混合站台（依 CLAUDE.md）
2. 資料庫為 __（EF Core，未指定 → 預設 SQL Server／請確認）
3. 認證機制為 __（Session Cookie / JWT，請確認）
4. 本次範圍僅含 __，不含 __
→ 請現在更正，否則我將依上述假設繼續。
```

不確定就問，不要靜默填空。假設是最危險的誤解來源。

### 階段 1：Specify（釐清需求）

用問題把需求逼到具體。至少釐清：

- **目標與價值**：要做什麼？為誰做？成功長怎樣（可量化的成功標準）？
- **使用者故事／場景**：主要流程、邊界情境、錯誤情境。
- **範圍界線**：本次做什麼、明確不做什麼（防止範圍蔓延）。
- **資料模型雛形**：涉及哪些 Entity／欄位／關聯。
- **非功能需求**：效能、資安敏感度、離線限制、RWD、古典風格要求。

發現需求前後矛盾時：**停下來，指名矛盾，提出取捨或提問，等使用者裁決**，不要自己選一個賭。

### 階段 2：Plan（對齊架構）

把需求映射到 `CLAUDE.md` 的分層架構，逐層規劃「由內而外」：

- **Core**：需要哪些 Entity / DTO（輸入 `XxxRequest`、輸出 `XxxDto`）/ Enum。
- **Infrastructure**：DbContext 變更、Repository（唯讀查詢用 `.AsNoTracking()`）、Migration。
- **Services**：`IService` 介面 + 實作、驗證、`BusinessException`。
- **Web**：Web API Controller（JSON、`ResponseModel<T>`、`[ProducesResponseType]`）、MVC Controller（View）、`Program.cs` DI 註冊。
- **前端**：涉及畫面 → 先用 `ui-ux-pro-max` 查配色/字型/版面（**篩為古典向**）；View 用 Vue + axios 串 Web API，SweetAlert2 做提示；離線資源確認在 `wwwroot`。

同時規劃**兩道閘門**如何通過：
- **資安**：本次觸及的層級對照 OWASP Top 10:2025（Web）與 API Security Top 10:2023（API 端點兩份都要過）。
- **測試**：受影響各層的單元/整合測試 + Playwright E2E。

### 階段 3：Tasks（拆解任務）

把計畫拆成**小而可驗收**的任務，標註依賴順序與驗收標準（Given/When/Then 或明確判準）。每個任務要能獨立驗證完成與否。

### 階段 4：Write plan.md（產出計畫書）

依「計畫書範本」組裝內容，**經使用者確認後**，用 Write 工具存檔為專案根目錄的 `plan.md`（除非使用者指定其他路徑）。存檔後回報：檔案路徑、章節摘要、以及仍待使用者決策的未定項。

## plan.md 計畫書範本

```markdown
# 計畫書：<功能／專案名稱>

> 版本：v0.1 ｜ 日期：<YYYY-MM-DD> ｜ 狀態：草案／已確認

## 1. 目標與成功標準
- 要解決的問題 / 價值：
- 目標使用者：
- 可量化的成功標準：

## 2. 範圍
- ✅ 本次包含：
- ❌ 本次不包含：
- 前置假設 / 相依：

## 3. 需求與使用者場景
- 主要流程：
- 邊界／錯誤情境：

## 4. 架構設計（對齊 CLAUDE.md 分層）
### 4.1 Core（Entity / DTO / Enum）
### 4.2 Infrastructure（DbContext / Repository / Migration）
### 4.3 Services（IService + 實作 / 驗證 / 例外）
### 4.4 Web（Web API Controller / MVC Controller / DI 註冊）
### 4.5 前端（古典風格：色系/字型/版面；Vue+axios+SweetAlert2；離線資源）

## 5. API 契約
| 方法 | 路由 | 用途 | 請求 DTO | 回應（ResponseModel<T>） |
|------|------|------|----------|--------------------------|

## 6. 資料模型
- Entity 欄位 / 關聯 / 索引：

## 7. 資安計畫（OWASP 閘門）
- Web：對照 Top 10:2025 逐條標記 ✅/⚠️/❌ 的計畫。
- API：對照 API Security Top 10:2023。

## 8. 測試計畫（test-detect 閘門）
- 單元 / 整合測試範圍：
- Playwright E2E 場景：

## 9. 任務拆解與里程碑
| # | 任務 | 依賴 | 驗收標準 | 觸及層級 |
|---|------|------|----------|----------|

## 10. 風險與未定決策
- 待使用者裁決：
- 風險 / 緩解：
```

## 邊界規範（Boundaries）

- **一律要做**：動工前讀 `CLAUDE.md`；攤開假設；階段間等使用者確認；計畫不得違反離線鐵則與分層依賴方向。
- **先問再做**：改動資料庫 schema、新增相依套件、變更既有架構或風格取向、選定認證機制。
- **絕不要做**：略過任一階段直接輸出 plan.md；在計畫中引入 CDN；讓 Entity 直接外洩前端；跳過兩道閘門的規劃。

## 完成定義（Definition of Done）

計畫書算完成，須同時滿足：
1. 四階段皆經使用者確認。
2. 內容全面對齊 `CLAUDE.md`（分層、雙 Controller、離線、古典、兩道閘門）。
3. 每個任務都有可驗收標準與依賴順序。
4. `plan.md` 已存檔並回報摘要與未定項。
