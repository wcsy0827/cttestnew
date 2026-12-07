<!--
Sync Impact Report
- Version: 0.2.1 → 0.3.0（MINOR：新增 Principle 6–8；擴充 Principle 2、3 與 Governance 的可驗證要求）
- 修改：
  - 移除範本殘留註解
  - 指令名稱統一為新版連字號格式（/speckit-plan 等）
  - Principle 2：核心層變更須附依賴盤點；`*Base.cs` 規則不得保留「必要時可改」的例外
  - Principle 3：驗證分成「既有行為」（變更前後一致）與「新行為」（實作前先寫、先確認失敗，實作後通過），並要求 FR / SC 全數有對應驗證；線上 bug 修正合併時需重跑既有行為案例
  - Principle 5：加入線上 bug 修正的處理方式與改走完整 feature 流程的條件
  - Governance：Constitution Check 每個 gate 都要附依據；附條件通過必須轉成 task
- 新增：
  - Principle 6 資料存取與資料庫變更
  - Principle 7 前端與即時通訊相容
  - Principle 8 技術查證以專案實際安裝的版本為準（依公司政策不使用 MCP；以套件型別定義、XML 文件與建置檢查作為依據）
- 待辦：
  - 本版需經 Tech Lead 或架構會議核准後才生效（依 Governance）
  - 確認 docs/architecture/module-classification.md 與 docs/architecture-overview.md 已存在且為最新
-->
 
# FBL 系統 Constitution
 
## Core Principles
 
### Principle 1: 技術棧鎖定，禁止建議框架遷移
 
本系統核心為 **.NET Framework 4.7.2**（ASP.NET MVC5 + Web API，OWIN Startup host，非 .NET Core/.NET 5+）， 局部使用 **Autofac** 做 DI（非全面採用，多數類別仍是直接 `new`），即時通訊使用 **SignalR 2.4.3**。 前端為傳統 ASPX/WebForms 與新版 **React 17 + TypeScript 4.7**（webpack 5、MUI 5、axios）並存於同一模組內， 非 React 18+ 寫法。資料存取同時使用 SqlClient 直接查詢與少量 EntityClient(EF) metadata 連線，另有 MongoDB 連線用於即時資料，三種資料存取方式並存。
 
- 禁止在一般 feature spec / plan / implement 過程中建議升級到 ASP.NET Core、.NET 6+ 或 React 18+ 的寫法與 API
- 禁止假設有 `Program.cs`、內建 DI 容器、`appsettings.json` 等 ASP.NET Core 概念存在
- 禁止假設全模組統一使用 DI 或統一的資料存取抽象層——本系統多數程式碼是 Controller 內直接 `new` DAL/Query 物件，這是現況而非要修正的錯誤，除非任務明確是重構
- 除非該次任務本身明確就是「框架遷移」，否則不主動建議套件或框架升級
- C# 語言版本以各專案 csproj 的 `<LangVersion>` 為準；未設定時視為 C# 7.3，不得使用更新版本的語法
- 程式層級的細部規則（各版本可用與不可用的 API）寫在 `.github/copilot-instructions.md` 與 `.github/instructions/`，與本文件衝突時以本文件為準
 
**理由**：系統已上線且穩定運行，非預期的框架假設會直接產生無法編譯或行為不一致的程式碼。
 
### Principle 2: 尊重模組邊界，核心共用層變更需加倍謹慎
 
系統為 monorepo，包含 90+ 個子模組（完整分類見 `docs/architecture/module-classification.md`）。 其中 `RMDAL`、`RMDBDefinition`、`RMWebDefinition`、`RMDataContainer`、`RMDataProvider`、`RMDataTransfer` 等屬於被大量其他模組依賴的核心基礎層。
 
- 修改核心基礎層模組前，必須先確認有哪些模組依賴它，評估影響範圍
- plan 中只要列出任何核心基礎層模組（包含標示「必要時修改」的情況），就必須附上：依賴該模組的模組清單（或取得清單的方式）、受影響的公開介面、影響評估結論
- `Alglib`、`QLNet` 等屬於第三方 vendored 函式庫，視為唯讀依賴，禁止直接修改，如需客製化行為，應在呼叫端包裝而非改動函式庫本身
- 新模組的歸屬與命名，應依循既有的模組命名慣例（例如 `RM*` 前綴代表風險管理相關、`MQ*` 前綴代表訊息佇列相關）
- 已發現部分核心層專案的實際 `.csproj` 名稱帶有 `_Galelio` 後綴（例如 `RMDAL_Galelio`、`RMBZ_Galelio`、`RMDataContainer_Galelio` 等），與資料夾名稱不完全一致；`Galelio` 代表的意義目前尚未釐清，「待釐清，暫不影響使用」，在釐清前，處理這批模組時應額外確認實際專案檔名，不要假設資料夾名稱等於專案名稱
- **CodeGenerator 檔案維護慣例（強制，無例外）**：`*Base.cs` 視為產生檔與唯讀檔，不得直接修改；新增或覆寫邏輯必須放在對應的非 Base 檔（例如 `QRProductHighestLowestCreditDetail.cs`、`QRCounterPartyHighestLowestCreditDetail.cs`）。如需增補方法，一律改非 Base 檔，避免再生時覆蓋。
  - spec、plan、tasks 不得用「必要時」「unless necessary」等字眼保留直接修改 `*Base.cs` 的空間
  - 若產生檔的內容確實需要改變，必須透過 CodeGenerator 重新產生，並記錄在 plan 的 Complexity Tracking
 
**理由**：核心層的非預期變更影響範圍可能橫跨數十個模組，風險遠高於一般功能開發。
 
### Principle 3: 不破壞既有行為
 
本系統為已上線的成熟系統，既有功能的行為視為隱性合約。
 
- 修改既有程式碼前，先確認是否有對應的自動化測試
- 驗證依「這段行為是否應改變」分成兩種：
    - **既有行為**（不應改變的流程與分支）：若沒有自動化測試（多數模組的常態），必須寫出現況行為驗證案例：輸入、目前的輸出；變更前後各執行一次，結果必須一致
    - **新行為**（新功能、要修正的 bug、這次要改變的行為）：驗證案例必須在實作前寫好並執行一次，確認結果為失敗或不符合預期（bug 修正即為重現錯誤）；實作後重跑必須通過
- feature 開發期間，若有線上 bug 修正合併到該 feature 也會碰到的流程，必須更新並重跑既有行為驗證案例
- 能以合理成本補上自動化回歸測試時優先補上，但不以此作為唯一放行條件
- spec 中的每一條 FR 與 SC 都必須在 tasks 中有對應的驗證任務；本次「不變更」的既有分支（例如既有資料的編輯流程）也要有回歸驗證案例
- 對外的 API contract（Web API 端點、報表格式、跨模組介面）如非任務明確要求變更，不得破壞既有格式與行為
- `/speckit-analyze` 與 `/speckit-converge` 應作為變更前後的強制檢查點，不可略過；執行結果與處理方式記錄在該 feature 的發布檢查清單
- `RiskMaster_Web` 已知的具體風險（後續處理此模組時務必留意）：
    - Controller 直接承擔查詢、交易、驗證與回傳格式，模組邊界偏大，改動單一功能可能牽動同一 Controller 的其他職責
    - 直接依賴超過 40 個內部模組，缺乏中介層，被依賴模組的介面變更可能牽動 Web 層
    - 同時存在自訂 LogHandler、LoggerManager、NLog 三種紀錄機制，修改錯誤處理前需確認影響哪一種
    - **實測確認：業務邏輯測試覆蓋為 0**——492 個 Controller 中皆無對應的業務行為測試，既有的 7 個測試檔案僅驗證 NuGet 套件相容性，與業務邏輯無關。此為模組現況常態，不是例外情況。因此，對此模組的任何改動應假設涵蓋不到的功能視為高風險變更，需額外人工驗證，不應寄望於既有測試發現迴歸
 
**理由**：既有系統的使用者與下游整合方依賴目前的行為，非預期的破壞性變更成本極高。`RiskMaster_Web` 缺乏業務邏輯測試網，進一步提高了變更風險。
 
### Principle 4: 金融/風險計算模組的正確性優先
 
涉及風險計算、金融商品定價的模組（如 `RMBZ` 系列、`Finlib`、`FinMethodBase`、`CMO`、`Heston` 等， 詳見模組分類表中標記「金融計算」相關的項目）需要比一般模組更高的驗證標準。
 
- 任何變更計算邏輯的任務，必須提供變更前後的輸出比對（可用既有測試案例或抽樣資料驗證），並記錄在 spec 或 plan 的驗收標準中
- 輸出比對必須註明比對資料集的來源與筆數，以及數值的容許誤差（例如小數位數、四捨五入方式）
- 計算相關程式碼變更禁止僅憑「程式碼看起來合理」就視為完成，需有可驗證的數值結果佐證
 
**理由**：風險管理系統的計算錯誤可能直接導致業務決策失誤或法規遵循問題。
 
### Principle 5: 漸進式導入 Spec-Driven Development，不回溯全系統
 
系統模組數量龐大（90+ 個），採用漸進式導入策略，而非一次性為全系統補齊規格文件。
 
- Spec-kit 流程（`/speckit-specify` → `/speckit-plan` → ... → `/speckit-implement`）優先套用在新功能與明確範圍的變更上
- 線上 bug 修正可使用 Spec Kit 的 bug 擴充流程（`/speckit-bug-assess` → `/speckit-bug-fix` → `/speckit-bug-test`），不需先走完整 feature 流程；但仍須遵守 Principle 2、3、6（不改 `*Base.cs`、先重現錯誤、不破壞既有行為、DB 變更要預檢與回滾）
- bug 修正若符合下列任一條件，改走完整 feature 流程：修正需要改變症狀以外的既有行為、涉及核心基礎層的公開介面、涉及 Principle 4 的計算邏輯、需要資料庫結構變更
- 既有模組的完整架構盤點依 `docs/architecture/module-classification.md` 的優先序逐步進行，不要求一次做完
- 模組盤點文件（`docs/architecture/<module>-research.md`）應隨每次實際變更增量更新，而非要求一開始就完整
 
**理由**：對 90+ 模組的大型系統要求一次性完整規格化不切實際，會拖慢導入速度並讓團隊產生抗拒。
 
### Principle 6: 資料存取與資料庫變更
 
- SqlClient、EF（EntityClient / EDMX）、MongoDB 三種存取方式並存；每次變更沿用所在模組既有的方式，同一功能如需引入第二種方式，必須在 plan 說明理由
- SQL 一律使用參數化查詢，禁止字串串接
- 不得修改 EDMX 產生的程式碼與 EntityClient metadata 連線字串格式
- 不得假設 SQL Server 與 MongoDB 之間有交易一致性；跨資料來源的一致性必須在 plan 中明確設計
- 資料庫結構變更（索引、唯一鍵、約束、資料表）必須同時具備：
    - **既有資料預檢**：先查核現有資料是否違反新約束（例如重複鍵），並寫出違反時的處理方式
    - **回滾腳本**與執行順序
    - spec 若依賴此變更達成需求（例如以唯一鍵防止併發重複），plan 不得將其標為「選用」
- spec、plan、tasks 與任何查詢工具的輸入中，不得出現連線字串、帳密、金鑰或客戶資料
 
**理由**：三種存取方式並存，混用或錯誤假設交易邊界會造成難以追查的資料不一致；結構變更若未預檢既有資料，部署時可能直接失敗。
 
### Principle 7: 前端與即時通訊相容
 
- React 17 元件掛載於既有頁面（ASPX / MVC View）中，不得使用 React 18 以後的 API，不得造成非預期的 PostBack，也不得加入影響舊頁面的全域樣式
- 變更 webpack 輸出檔名或路徑時，必須同步列出受影響的頁面
- 即時通訊使用 ASP.NET SignalR 2.x 協定；用戶端使用 jQuery 版 SignalR，不得引入 ASP.NET Core SignalR 用戶端（`@microsoft/signalr`）
- 修改 Hub 方法簽章或用戶端方法名稱時，必須說明對既有用戶端的相容性
 
**理由**：新舊前端共存於同一頁面，且即時通訊協定與新版不相容，錯誤的版本假設會在執行期才出錯。
 
### Principle 8: 技術查證以專案實際安裝的版本為準
 
- plan 階段的技術查證（research）依下列順序取得依據，並在 research 中列出來源：
    1. 專案實際安裝的套件：前端看 `node_modules` 內的型別定義（`.d.ts`）與 `package.json` 版本；.NET 看 `packages.config` 版本與套件附帶的 XML 文件
    2. 對應版本的官方文件連結（由開發人員確認版本相符）
- 無法以上述方式確認的項目必須標示為「未查證」，不得以最新版文件或 AI 的記憶代替
- 建置是最後一道檢查：每個 feature 與 bug 修正完成前，方案必須建置成功（C# 依 csproj 的語言版本編譯），前端必須以專案安裝的 TypeScript 執行型別檢查且無錯誤
- 依公司政策，本專案不使用 MCP 等外部工具連線服務查詢文件
 
**理由**：AI 工具預設參考最新版的寫法，與本系統版本不符時會產生看似合理但無法使用的設計；專案實際安裝的套件與編譯器是最準確的版本依據。
 
## 額外規範（依系統特性補充）
 
- **模組分類文件**：`docs/architecture/module-classification.md` 記錄各模組的分類（核心/待確認/第三方/測試/排除）與優先序，plan 階段應參照此文件判斷改動範圍是否涉及核心共用層
- **架構總覽文件**：`docs/architecture-overview.md` 記錄模組間依賴關係與跨模組共用介面，涉及跨模組改動時應先查閱此文件
- **程式層級規則**：`.github/copilot-instructions.md` 與 `.github/instructions/*.instructions.md` 記錄各版本可用的 API 與常見誤用，作為本文件 Principle 1、6、7 的細部補充
 
## Governance
 
- **修訂程序**：任何 Principle 的修改需經過 Tech Lead 或架構會議核准，並記錄修訂原因
- **版本規則**：採用語意化版本（MAJOR.MINOR.PATCH）；移除或大幅改變某條 Principle 為 MAJOR，新增 Principle 或大幅擴充內容為 MINOR，文字澄清/修正為 PATCH
- **合規檢查**：`/speckit-analyze` 執行時應驗證 spec/plan/tasks 是否違反本文件的 Principle，違反者應在明確記錄例外原因
- **Gate 依據**：plan 的 Constitution Check 每一條都必須寫出判定依據（檔案、文件或查證結果），不得只寫 PASS；「附條件通過」的條件必須轉成 tasks 中的具體任務並註明任務編號
 
**Version**: 0.3.0 | **Ratified**: 2026-07-22 | **Last Amended**: 2026-12-07（待核准）
 
