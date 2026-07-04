---
name: owasp-2025-checklist
description: 依 OWASP 官方公告的 Top 10:2025（Web 應用）與 API Security Top 10:2023（Web API，目前官方最新版）逐項稽核 .NET Core 程式碼的資安風險。當進行安全審查、加固（hardening）、威脅建模、上線前資安檢核，或撰寫/修改涉及認證、授權、輸入處理、資料存取、設定、外部 API 串接的程式碼時使用。所有項目均以 owasp.org 官方清單為準，不得杜撰。
---

# owasp-2025-checklist — OWASP 資安稽核閘門

以 **OWASP 官方公告**為唯一依據，對本專案（.NET Core MVC + Web API，分層見 `CLAUDE.md`）進行資安逐項檢核。

## 資料來源（官方，唯一真實來源）

| 標準 | 版本 | 官方網址 |
|------|------|----------|
| OWASP Top 10（Web 應用） | **2025** | https://owasp.org/Top10/2025/ |
| OWASP API Security Top 10（Web API） | **2023**（官方目前最新版，尚無 2025 版） | https://owasp.org/API-Security/editions/2023/en/0x11-t10/ |

> **防幻覺原則**：本 skill 的分類代碼與名稱皆逐字核對自上述官方頁面（Top 10:2025 已核對 A01–A10；API 已核對 API1–API10:2023）。若 OWASP 官方後續修訂，**以 owasp.org 現行內容為準**，本檔須同步更新，不得憑記憶臆測新增或改名。**截至建立時，OWASP 並未發布「API Security Top 10 2025」；勿引用不存在的版本。**

## 兩份清單速覽（官方名稱，勿改寫）

### OWASP Top 10:2025（Web 應用）— 詳見 [references/web-top10-2025.md](references/web-top10-2025.md)
- A01:2025 – Broken Access Control
- A02:2025 – Security Misconfiguration
- A03:2025 – Software Supply Chain Failures　*(2025 新增)*
- A04:2025 – Cryptographic Failures
- A05:2025 – Injection
- A06:2025 – Insecure Design
- A07:2025 – Authentication Failures
- A08:2025 – Software or Data Integrity Failures
- A09:2025 – Security Logging & Alerting Failures
- A10:2025 – Mishandling of Exceptional Conditions　*(2025 新增)*

### OWASP API Security Top 10:2023（Web API）— 詳見 [references/api-top10-2023.md](references/api-top10-2023.md)
- API1:2023 – Broken Object Level Authorization (BOLA)
- API2:2023 – Broken Authentication
- API3:2023 – Broken Object Property Level Authorization
- API4:2023 – Unrestricted Resource Consumption
- API5:2023 – Broken Function Level Authorization
- API6:2023 – Unrestricted Access to Sensitive Business Flows
- API7:2023 – Server Side Request Forgery (SSRF)
- API8:2023 – Security Misconfiguration
- API9:2023 – Improper Inventory Management
- API10:2023 – Unsafe Consumption of APIs

## 使用流程

1. **判斷適用清單**：改動 Web 畫面/MVC/整體設定 → 走 **Top 10:2025**；改動 Web API 端點 → **同時**走 **API Top 10:2023**（API 端點兩份都要過，因 Web 風險亦適用）。
2. **逐項比對**：開啟對應 reference，針對本次改動觸及的層級（Repository/Service/Controller/API/前端）逐條檢查「風險 → 本專案對策」。
3. **記錄結果**：對每一相關項目標記 ✅ 符合 / ⚠️ 待補 / ❌ 違規，並附證據（程式碼位置或設定）。
4. **修正回歸**：⚠️/❌ 項目須修正；修正後回到步驟 2 重驗。
5. **對接測試閘門**：資安修正屬程式碼變更，須交由 `test-detect` 補測試並回歸（🟢 全綠才放行）；安全稽核與功能驗證兩道閘門都通過才算完成。

快速對照本專案各分層的落地檢核，見 [references/dotnet-secure-checklist.md](references/dotnet-secure-checklist.md)。

## 界線

- 本 skill 只做**依官方清單的稽核與加固建議**，不執行滲透測試或漏洞掃描工具。
- reference 中「本專案對策」為對應 .NET Core 技術棧的工程落地建議；**官方風險定義**以 OWASP 原文連結為準，兩者分列，勿混為 OWASP 原文。
