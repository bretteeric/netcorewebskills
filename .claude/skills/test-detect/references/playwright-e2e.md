# Playwright 端對端模擬操作驗證

用於驗證 MVC View + Vue 3 + axios + SweetAlert2 的實際使用者流程。指令細節見 `playwright-cli` skill；此處為本專案的 E2E 檢核流程。

## 前置：啟動站台
```bash
dotnet run --project <Proj>.Web    # 以背景執行，記下輸出的 http://localhost:<port>
```
確認回傳的 URL 可連線後再開始操作。

## 標準操作序列（以「新增資料」為例）
```bash
playwright-cli open http://localhost:5000/Users
playwright-cli snapshot                     # 取得 refs
playwright-cli fill e5 "Ada Lovelace"       # 填表單（Vue 綁定欄位）
playwright-cli click e7                      # 送出（觸發 axios POST）
playwright-cli snapshot                      # 確認畫面更新（Vue 反應式渲染）
```

## 斷言檢核清單（全部要過才算綠燈）
1. **資料呈現**：操作後 snapshot 含預期的新資料列/文字（驗證 Vue 綁定與渲染）。
2. **互動提示**：成功時出現 SweetAlert2 成功樣式、失敗時出現對應錯誤提示；比對其文字內容。
   ```bash
   playwright-cli snapshot "getByRole('dialog')"
   ```
3. **無前端例外**：console 無 error（Vue/axios 執行期錯誤會現形於此）。
   ```bash
   playwright-cli console error
   ```
4. **API 行為正確**：對應的 axios 請求回應狀態碼與 payload 符合預期。
   ```bash
   playwright-cli network
   ```
5. **RWD（如有調整版面）**：改變視窗尺寸後版面不破。
   ```bash
   playwright-cli resize 390 844   # 手機
   playwright-cli snapshot
   playwright-cli resize 1440 900  # 桌機
   ```

## 失敗定位對照
| 現象 | 可能根因 | 查看 |
|------|----------|------|
| 畫面無資料/未更新 | Vue 綁定或 axios 未觸發 | `console error`、`network` |
| 顯示錯誤 Swal | API 回 4xx/5xx | `network` 該請求回應 |
| 資源 404（樣式/腳本跑掉） | 離線資源未放入 `wwwroot` | `network` 靜態檔請求 |
| 點擊無反應 | ref 過期/元素未渲染 | 重新 `snapshot` 取新 ref |

## 收尾
```bash
playwright-cli close
# 結束背景站台程序
```
E2E 全綠後，連同 `dotnet test` 結果一併回報，方可開綠燈。
