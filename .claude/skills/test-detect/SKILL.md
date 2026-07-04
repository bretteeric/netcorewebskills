---
name: test-detect
description: 針對新生成或修改的程式碼自動進行單元測試與整合測試，並以 Playwright 模擬使用者操作做端對端驗證，失敗時定位、修訂、回歸，直到全部通過才「開綠燈」放行下一步。當完成任何一段程式碼撰寫/修改、或使用者要求驗證正確性、跑測試、回歸測試時使用。
allowed-tools: Bash(dotnet:*) Bash(playwright-cli:*) Bash(npx:*) Bash(npm:*)
---

# test-detect — 程式碼正確性驗證閘門

此技能是一道**品質閘門（Quality Gate）**。任何程式碼被生成或修改後，必須通過本流程才可繼續下一項工作。專案分層與技術棧見根目錄 `CLAUDE.md`。

## 核心原則：紅燈 / 綠燈（不可跳過）

- 🔴 **紅燈** = 有測試失敗、有錯誤、或關鍵路徑未驗證 → **禁止往下開發**。必須先定位、修訂、回歸。
- 🟢 **綠燈** = 該次變更影響的**所有**單元測試、整合測試、Playwright E2E 全數通過 → 才回報「可放行」並繼續。
- **不得**以「看起來對」代替實測，不得註解掉失敗測試或降低斷言來換綠燈。綠燈必須有實際執行輸出佐證。

## 標準流程

### 1. 偵測變更範圍（Detect）
辨識這次生成/修改觸及哪些分層，決定要補哪種測試：

| 觸及層級 | 測試型態 | 工具 |
|----------|----------|------|
| Core（Entity/DTO/工具） | 單元測試 | xUnit |
| Services（`IService` 實作、商務邏輯） | 單元測試（Mock Repository） | xUnit + Moq |
| Infrastructure（Repository/EF Core） | 整合測試 | xUnit + EF Core InMemory / SQLite |
| Web API Controller（JSON 端點） | 整合測試 | xUnit + `WebApplicationFactory<Program>` |
| MVC View + Vue/axios（前端流程） | 端對端 E2E | Playwright（模擬操作） |

只為**受影響的路徑**補測試，不無限擴張範圍（scope discipline）。若變更橫跨多層，各層都要覆蓋。

### 2. 撰寫 / 更新測試（Write）
- 測試專案命名 `<Proj>.Tests`（單元/整合）與 `<Proj>.E2E`（Playwright），置於方案內。
- 覆蓋：正常路徑（happy path）＋ 至少一個邊界/失敗案例（如 `BusinessException`、驗證失敗、404）。
- 測試命名 `Method_Scenario_ExpectedResult`（例：`GetByIdAsync_NotFound_ThrowsBusinessException`）。
- 範本見 [references/test-templates.md](references/test-templates.md)。

### 3. 執行後端測試（Run）
```bash
dotnet build
dotnet test                                            # 全部
dotnet test --filter "FullyQualifiedName~<Class>"      # 聚焦本次變更
```
先跑聚焦本次變更的測試快速回饋，再跑全套確認無回歸。

### 4. Playwright 模擬操作 E2E（Simulate）
凡變更會影響畫面或 API 對前端的行為，**必須**用 Playwright 實際模擬使用者操作驗證，不能只靠後端測試。詳見 [references/playwright-e2e.md](references/playwright-e2e.md)。要點：
1. `dotnet run` 起站台（背景執行），取得本機 URL。
2. 以 playwright-cli `open → goto → snapshot → fill/click → snapshot` 走完關鍵操作。
3. 斷言：畫面出現預期資料、SweetAlert2 成功/錯誤提示正確、`playwright-cli console` 無 JS 例外、`playwright-cli network` 中 API 回應為預期狀態碼與 payload。

### 5. 失敗處理：定位 → 修訂 → 回歸（Fix & Regress）
測試/E2E 一旦失敗：
1. **定位**：讀失敗訊息、堆疊、console/network 輸出，找出根因（是產品碼錯，還是測試斷言錯）。
2. **修訂校正**：修正產品碼（優先）或修正確實寫錯的測試。**不可**為了過關而弱化斷言。
3. **回歸**：重跑「聚焦測試 → 全套 `dotnet test` → 相關 E2E」。修一個 bug 可能牽動他處，務必跑全套確認無新破壞。
4. 重複直到全綠。

### 6. 開綠燈（Gate）
全數通過後，向使用者回報：
- ✅ 已補/更新的測試清單與型態
- ✅ `dotnet test` 通過數（貼實際輸出摘要）
- ✅ Playwright E2E 走過的操作與結果
- 🟢 **結論：可放行下一步** — 否則明確標示 🔴 並列出未解項目。

## 環境備援
- `dotnet test` 前確保已 `dotnet restore` / `dotnet build`。
- playwright-cli 若無全域指令，改用 `npx --no-install playwright-cli`；缺套件時 `npm install -g @playwright/cli@latest`。
- 站台為離線前端架構，E2E 前確認 `wwwroot` 內 bootstrap/vue/axios/sweetalert2 皆存在，避免因缺檔誤判前端錯誤。
