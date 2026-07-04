# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案現況

此 workspace 目前為**空專案（greenfield）**。以下規範為建立專案時必須遵循的權威架構藍圖。實作前請先參考 `net-core-app` skill（`/net-core-app` 或 Skill 工具），其 `references/` 內含各層級的程式碼範本。

技術定位：**.NET Core MVC + Web API** 混合站台，前端採**完全離線**架構（禁用 CDN），畫面風格為**古典風格（Classic）**。

## 開發必用技能（強制對齊）

任何**程式碼建立或修改**都必須對齊以下兩個 skill，非選用：

| Skill | 何時觸發 | 作用 |
|-------|----------|------|
| **`ui-ux-pro-max`** | 設計/新增/重構任何畫面或 UI 元件前 | 設計智庫：查風格、配色、字型配對、版面、UX 準則，作為 UI 決策依據 |
| **`owasp-2025-checklist`** | 每次程式碼生成/修改，尤其涉及認證、授權、輸入處理、資料存取、設定、外部 API 串接 | 資安稽核閘門：依 OWASP Top 10:2025 + API Security Top 10:2023 官方清單逐項比對，🔴 有 ⚠️/❌ 未符合**禁止往下** |
| **`test-detect`** | 資安稽核通過後、每段程式碼收尾 | 測試閘門：補單元/整合測試 + Playwright E2E，🔴 未全綠**禁止往下**，🟢 全綠才放行 |

搭配既有 `net-core-app`（分層架構規範），流程為 **先架構 → 再設計 → 實作 → 資安稽核 → 測試驗證**。**資安稽核與測試兩道閘門都亮綠燈，該段工作才算完成、才能往下。**

## 常用指令

```bash
# 建立方案與主專案（首次初始化）
dotnet new sln -n <SolutionName>
dotnet new mvc -n <ProjectName.Web>          # 主站台：含 Views + Controllers + Web API Controllers

# 建置與執行
dotnet build                                  # 建置整個方案
dotnet run --project <ProjectName.Web>        # 啟動開發伺服器
dotnet watch run --project <ProjectName.Web>  # 熱重載開發

# 測試
dotnet test                                   # 執行所有測試
dotnet test --filter "FullyQualifiedName~UserServiceTests"   # 單一測試類別
dotnet test --filter "Name=GetByIdAsync_ReturnsUser"         # 單一測試方法

# EF Core 資料庫（於 Infrastructure 層）
dotnet ef migrations add <Name> -p <ProjectName.Infrastructure> -s <ProjectName.Web>
dotnet ef database update -s <ProjectName.Web>
```

## 後端分層架構

嚴格遵循 N-Layer 分層，依賴方向為單向：**Web → Services → Infrastructure → Core**。嚴禁逆向依賴（Infrastructure/Core 不得引用 Web）。Web 與 Services 皆可依賴 Core。

| 層級 | Namespace | 職責 |
|------|-----------|------|
| **Web** | `<Proj>.Web` | MVC Controller（回傳 View）、Web API Controller（回傳 JSON）、`wwwroot` 靜態資源、`Program.cs` DI 註冊 |
| **Services** | `<Proj>.Services` | 商務邏輯、驗證、協調多個 Repository。每個 Service **必須**定義 `IService` 介面 |
| **Infrastructure** | `<Proj>.Infrastructure` | EF Core `DbContext`、Repository、Migrations、外部 API/快取 |
| **Core** | `<Proj>.Core` | Entity、DTO、Enum、通用工具。**不依賴任何其他層** |

### 兩種 Controller 的職責邊界（本專案關鍵）
- **MVC Controller**（`Controllers/`，繼承 `Controller`）：僅負責回傳 Razor View（頁面骨架），**不承載業務資料**。頁面資料一律由前端 Vue 透過 axios 呼叫 Web API 取得。
- **Web API Controller**（`Controllers/Api/` 或 `api/[controller]` 路由，繼承 `ControllerBase` + `[ApiController]`）：提供 JSON 資料端點，供前端 axios 消費。

### 各層硬性規範
- **薄控制器**：Controller 只做模型驗證與呼叫 Service，不含業務邏輯。
- **非同步**：所有 I/O 方法以 `async Task<...>` 實作，方法名以 `Async` 結尾。
- **API 回傳**：Web API 統一封裝於 `ResponseModel<T>` / `WebResult<T>`，並標註 `[ProducesResponseType]`。
- **Service 例外**：拋出自定義 `BusinessException`；**不得**用 try-catch 吞掉系統例外，交由 Middleware 統一處理。
- **Repository 查詢**：唯讀查詢優先使用 `.AsNoTracking()`。
- **Entity 不外洩**：Entity 絕不直接回傳前端；經 DTO（輸入 `XxxRequest`/`XxxCreateDto`，輸出 `XxxDto`/`XxxResponse`）裁剪欄位後回傳。DataAnnotations 做初步驗證。

## 前端架構（離線 + 古典風格）

### 離線資源鐵則
**禁止任何 CDN 引用。** 所有前端函式庫必須實體存放於 `wwwroot` 並以本地路徑引用。初始化專案時須主動將以下檔案寫入對應目錄：

```
wwwroot/css/bootstrap.min.css        Bootstrap 5.3 穩定版（RWD）
wwwroot/js/vue.global.prod.js        Vue 3.0 生產版（MVVM）
wwwroot/js/axios.min.js              Axios（Ajax）
wwwroot/js/sweetalert2.all.min.js    SweetAlert2（互動反饋）
```

Layout（`Views/Shared/_Layout.cshtml`）統一引用：
```html
<link rel="stylesheet" href="~/css/bootstrap.min.css" />
<script src="~/js/vue.global.prod.js"></script>
<script src="~/js/axios.min.js"></script>
<script src="~/js/sweetalert2.all.min.js"></script>
```
`Program.cs` 須含 `app.UseStaticFiles();`。

### 前端技術與慣例
- **MVVM**：每個頁面於底部以 `Vue.createApp({...}).mount('#app')` 初始化，資料綁定走 Vue 反應式，**不使用 jQuery 操作 DOM**。
- **Ajax**：一律用 **axios**（非 fetch/jQuery.ajax）。統一配置 `baseURL` 與 interceptors 處理錯誤。
- **提示互動**：以 **SweetAlert2**（`Swal.fire`）取代原生 `alert/confirm`。
- **RWD**：以 Bootstrap 5.3 grid/utility 類別實作響應式。

### 古典風格（Classic Style）畫面規範
畫面採古典風格，**非** Hero/現代扁平風。動手排版前，先用 `ui-ux-pro-max` skill 查配色/字型配對/版面/UX 準則作為依據，**但須往古典方向篩選**——該 skill 預設偏現代語彙（glassmorphism、brutalism、bento 等），採用其建議時只取符合下列古典取向者，捨棄現代風格項：

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<產品類型> classic elegant traditional" --design-system -p "專案名"
```
設計取向：
- **色系**：沉穩內斂——深藍靛、墨綠、酒紅、金褐、米白/象牙底色；避免高飽和螢光色與大面積漸層。
- **排版**：serif（襯線）標題字體，講究對稱與留白，可用細金線分隔、邊框裝飾（border/frame）營造典雅感。
- **元件**：Bootstrap 元件覆寫為古典外觀（圓角收斂、陰影柔和、按鈕實色描邊），統一集中於 `wwwroot/css/site.css`（勿內聯散落）。
- 需要自訂字體時，字體檔一併放入 `wwwroot`（維持離線）。

## 開發起手式（含技能對齊）
建立新頁面/功能的標準流程，每一步的技能對齊點如下：

1. **設計（UI 前先查）** — 若涉及畫面，先用 `ui-ux-pro-max` 取得配色/字型/版面建議（篩為古典風格）。
2. **後端由內而外** — Core 定義 Entity/DTO → Infrastructure 寫 Repository → Services 寫 `IService` + 實作 → Web 加 Web API Controller（JSON）與 MVC Controller（View）。新 Service/Repository 記得在 `Program.cs` 註冊 DI。
3. **前端串接** — View 以 Vue + axios 串接 Web API，SweetAlert2 做提示，套用步驟 1 的古典設計。
4. **資安稽核閘門（第一道，必做）** — 觸發 `owasp-2025-checklist`：對本次觸及的層級逐項比對 OWASP Top 10:2025（Web）與 API Security Top 10:2023（Web API 端點兩份都要過），逐條標記 ✅/⚠️/❌。
   - 🔴 有 ⚠️/❌ → **程式碼不符規範，必須修正**，不得進入下一步。
5. **測試驗證閘門（第二道，收尾必做）** — 觸發 `test-detect`：補齊受影響各層的單元/整合測試 + Playwright E2E，跑 `dotnet test` 與 E2E。
   - 🔴 有任何失敗 → 定位、修訂、回歸，**不得進入下一項功能**。
   - 🟢 兩道閘門皆綠 → 回報稽核與測試結果後才放行。

> **修改既有程式碼同理**：先（必要時）查 `ui-ux-pro-max` → 改碼 → **`owasp-2025-checklist` 資安稽核** → **`test-detect` 測試回歸**。任一道亮紅燈就修正校正、重跑回歸（歸位），直到**兩道都綠**才算完成、才能往下。
