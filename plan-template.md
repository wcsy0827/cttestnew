# Implementation Plan: [FEATURE]
 
**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
 
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`
 
**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow. 本範本為 FBL 專案的 override（`.specify/templates/overrides/plan-template.md`），依 `.specify/memory/constitution.md` 調整。
 
## Summary
 
[Extract from feature spec: primary requirement + technical approach from research]
 
## Technical Context
 
<!--
  ACTION REQUIRED: 以下已預填本系統的固定技術棧。保留適用的項目、刪除不適用的項目，
  並把 [ ] 內的內容換成這個 feature 的實際資料。不得改成與 constitution Principle 1 不一致的版本。
-->
 
**Language/Version**: C# / .NET Framework 4.7.2（LangVersion：[依 csproj，未設定為 7.3]）；前端（如涉及）TypeScript 4.7 / React 17
 
**Primary Dependencies**: [從下列挑選並補上實際使用的內部模組] ASP.NET MVC5、ASP.NET Web API 2、OWIN、Autofac（局部）、SignalR 2.4.3、React 17 / MUI 5 / axios / webpack 5；內部模組：[例：RMDAL、RMQR、FileTransform]
 
**Storage**: [SQL Server（SqlClient / EF EDMX）/ MongoDB；列出涉及的資料表或集合]
 
**Testing**: [業務邏輯自動化測試覆蓋近 0 為常態。寫明本 feature 採用的驗證方式：自動化測試 / 現況行為驗證案例 / 手動驗證，並對應下方「驗證策略」]
 
**Target Platform**: IIS 內網 Web 應用
 
**Project Type**: monorepo 內既有模組增修
 
**Performance Goals**: [domain-specific or NEEDS CLARIFICATION]
 
**Constraints**: 不升級技術棧；不直接修改 `*Base.cs`；不修改 vendored 函式庫；[本 feature 的其他限制]
 
**Scale/Scope**: [影響的專案、Controller、頁面、資料表數量]
 
## Constitution Check
 
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*
 
<!--
  每一列都必須填「依據」（檔案路徑、文件、查證結果），不得只寫 PASS。
  「附條件通過」必須把條件轉成 tasks，並在「後續任務」欄註明任務編號（tasks 產生後回填）。
-->
 
| Principle | 檢查重點 | 結果 | 依據 | 後續任務 |
|---|---|---|---|---|
| 1 技術棧鎖定 | 沒有引入新框架、套件或新版語法 | [PASS / FAIL / 附條件] | [ ] | [ ] |
| 2 模組邊界 | 是否涉及核心基礎層？是否修改 `*Base.cs` 或 vendored 函式庫？實際 csproj 名稱已確認？ | | | |
| 3 不破壞既有行為 | 每條 FR / SC 都有驗證方式；不變更的既有分支有回歸案例 | | | |
| 4 計算正確性 | 是否變更計算邏輯？有變更前後輸出比對與容許誤差？（不涉及則填「不適用」） | | | |
| 5 漸進導入 | 範圍有界、可獨立審查；需更新的 `docs/architecture/<module>-research.md` | | | |
| 6 資料存取與 DB 變更 | 沿用模組既有存取方式；DB 結構變更有既有資料預檢與回滾 | | | |
| 7 前端與即時通訊 | React 17 / SignalR 2 相容；受影響頁面已列出（不涉及則填「不適用」） | | | |
| 8 版本查證 | research 已列出對應版本的查證來源；未查證項目已標示 | | | |
 
**Gate Result (Pre-Phase 0)**: [PASS / FAIL]
 
## Legacy 相容性檢查
 
*Phase 0 research 完成後填寫；任何「是」都要在對應段落說明處理方式。*
 
### 核心層與產生檔
 
- 涉及的核心基礎層模組（依 `docs/architecture/module-classification.md`）：[無 / 列出]
- 依賴上述模組的模組清單或盤點方式：[ ]
- 受影響的公開介面：[ ]
- `*Base.cs` 修改：無（依 Principle 2 不得有例外；如產生檔內容需改變，說明重新產生的方式並列入 Complexity Tracking）
- 實際 csproj 名稱（注意 `_Galelio` 後綴）：[ ]
 
### 版本查證
 
| 本計畫用到的 API / 套件功能 | 適用版本 | 查證來源（型別定義 / XML 文件路徑，或官方文件連結） | 狀態 |
|---|---|---|---|
| [例：MUI Grid 的 item / xs 屬性] | MUI 5.x（依 package.json） | [例：node_modules/@mui/material/Grid/Grid.d.ts] | 已查證 / 未查證 |
 
### 沿用既有模式
 
- 資料存取方式：所在模組使用 [SqlClient / EF / MongoDB] → 本計畫沿用：[是 / 否，理由]
- 物件建立方式：[直接 new / Autofac 注入]，沿用既有寫法：[是 / 否，理由]
- 錯誤處理與記錄機制：[LogHandler / LoggerManager / NLog]，本次影響：[ ]
 
### 資料庫變更
 
- 結構變更：[無 / 列出索引、唯一鍵、約束、資料表]
- 既有資料預檢：[查核語句與結果；違反新約束時的處理方式]
- 回滾腳本與執行順序：[ ]
- spec 是否依賴此變更達成需求：[是 → 不得標為選用 / 否]
 
### 前端與即時通訊（不涉及則刪除本段）
 
- 受影響頁面（ASPX / MVC View）與 webpack entry：[ ]
- PostBack、全域樣式影響：[ ]
- SignalR Hub / 用戶端方法變更與相容性：[ ]
 
## 驗證策略
 
*對應 Principle 3、4。每條 FR / SC 都要有一列；tasks 必須包含這裡列出的每一項驗證。*
 
類型說明：**新行為**＝新功能或這次要改變、修正的行為，案例在實作前寫好並確認會失敗，實作後通過；**既有行為**＝不應改變的流程，變更前後結果一致。
 
| 需求 | 類型 | 驗證方式（自動化測試 / 驗證案例文件 / 手動驗證 / 壓測） | 驗證資料 | 預期結果 |
|---|---|---|---|---|
| FR-001 | 新行為 | | | |
| SC-001 | 新行為 | | | |
| 既有分支回歸：[不變更的流程名稱] | 既有行為 | 驗證案例文件（變更前後各執行一次） | | 行為不變 |
 
計算正確性比對（涉及 Principle 4 時填寫）：
- 比對資料集來源與筆數：[ ]
- 容許誤差：[ ]
 
## Project Structure
 
### Documentation (this feature)
 
```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```
 
### Source Code (repository root)
 
<!--
  ACTION REQUIRED: 以實際模組與檔案路徑列出，每項標示：
  [MODIFY] 修改、[REUSE] 只呼叫不修改、[ADD] 新增、[READ-ONLY] 產生檔或 vendored（不得修改）
  不得出現「必要時修改」「MODIFY if needed」這類未定的標示：要改就標 [MODIFY] 並完成 Principle 2 的檢查。
-->
 
```text
[ModuleName]/ [MODIFY]
├── [path/File.cs] [MODIFY]
└── [path/FileBase.cs] [READ-ONLY]
 
[ModuleName]/ [REUSE]
└── [path/File.cs] [REUSE]
 
Database/ [ADD]
└── [patches/###_xxx.sql] [ADD]（含回滾）
```
 
**Structure Decision**: [說明為何改這些模組與檔案，以及為何不需要改其他地方]
 
## Complexity Tracking
 
> **Fill ONLY if Constitution Check has violations that must be justified**
 
| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [例：需重新產生 `*Base.cs`] | [current need] | [why non-Base extension insufficient] |
 
## Post-Design Constitution Check
 
*Phase 1 設計完成後，依上方 Constitution Check 表格重新檢查，並更新「依據」欄。*
 
**Gate Result (Post-Phase 1)**: [PASS / FAIL]
 
