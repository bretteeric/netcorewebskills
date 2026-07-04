# .NET Core 分層資安落地檢核表

依本專案分層（見 `CLAUDE.md`）將 [Top 10:2025](web-top10-2025.md) 與 [API Top 10:2023](api-top10-2023.md) 對映到各層。稽核時逐條標記 ✅ / ⚠️ / ❌ 並附證據（檔案位置或設定）。括號內為對應官方分類代碼。

## Program.cs / 全站設定
- [ ] HTTPS 轉址 + HSTS 已啟用（A04）
- [ ] 安全標頭：`X-Content-Type-Options`、CSP（離線架構可嚴格禁外部來源）、`X-Frame-Options`（A02）
- [ ] 生產環境未啟用 DeveloperExceptionPage；已註冊全域例外處理 Middleware（A02 / A10）
- [ ] CORS 明列允許來源，非 `*`（API8）
- [ ] 已註冊 Rate Limiting，套用於敏感/資源密集端點（API4 / API6）
- [ ] 機敏設定走環境變數／User Secrets，未進版控（A02）

## Web API Controller 層
- [ ] 每個 Action 有明確授權（`[Authorize]`/政策），預設拒絕（A01 / API5）
- [ ] 以 id 存取資源者，於 Service 驗證物件擁有權（API1 BOLA）
- [ ] 輸出用 DTO 裁剪、輸入用 DTO 限欄位，Entity 不外露、防 Mass Assignment（API3）
- [ ] 錯誤以 `ResponseModel<T>` 一般化回傳，不洩漏堆疊/SQL/路徑（A10 / API8）
- [ ] 對外抓取 URL 採白名單，禁內網位址（API7 SSRF）
- [ ] 第三方 API 回應經驗證才使用，設逾時（API10）

## MVC Controller / Razor View 層
- [ ] 敏感頁面/操作有授權把關，不只靠隱藏 UI（A01）
- [ ] Razor 輸出維持預設編碼；Vue 避免 `v-html` 帶未淨化內容（A05 XSS）
- [ ] 反 CSRF Token 已套用於表單/狀態變更請求（A01）

## Service 層（安全規則集中處）
- [ ] 授權與商務規則在此強制執行，Controller 僅轉呼叫（A01 / API5）
- [ ] 安全判斷 fail closed（出錯即拒絕），catch 不放行（A10）
- [ ] 記錄認證/授權失敗與關鍵操作，且不記錄機敏明文（A09）

## Repository / EF Core 層
- [ ] 全參數化查詢；無字串拼接 SQL（A05 注入）
- [ ] 查詢設分頁上限與逾時，防資源耗盡（API4）

## 認證 / 密碼
- [ ] 使用 ASP.NET Core Identity；密碼雜湊非自製（A04 / A07）
- [ ] 帳號鎖定、強密碼政策、必要時 MFA（A07 / API2）
- [ ] Cookie 設 `HttpOnly`/`Secure`/`SameSite`；Token 有到期與簽章驗證（A07 / API2）

## 相依與供應鏈
- [ ] `dotnet list package --vulnerable --include-transitive` 無未處理漏洞（A03）
- [ ] 前端離線資源（bootstrap/vue/axios/sweetalert2）記錄版本與來源，更新比對官方雜湊（A03）
- [ ] 反序列化限定預期型別（A08）

## API 清單管理
- [ ] Swagger/OpenAPI 維護端點與版本；生產移除 debug/測試端點（API9）

---
稽核完成後：⚠️/❌ 項目修正 → 交 `test-detect` 補測試回歸 → 兩道閘門（資安 + 測試）皆綠才放行。
