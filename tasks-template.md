---
description: "Task list template for feature implementation (FBL override)"
---
 
# Tasks: [FEATURE NAME]
 
**Input**: Design documents from `/specs/[###-feature-name]/`
 
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/
 
**Verification**: 依 constitution Principle 3，驗證任務**不是選用**。plan.md「驗證策略」表中的每一列（每條 FR、SC 與既有分支回歸）都必須在本檔有至少一個驗證任務。業務邏輯自動化測試覆蓋近 0 是常態，所以驗證任務可以是自動化測試、驗證案例文件或手動驗證，但必須寫出輸入、預期結果與紀錄位置；能以合理成本做成自動化測試時優先做。
 
驗證任務分兩種類型，做法不同：
 
| 類型 | 適用 | 何時寫 | 實作前執行的預期結果 | 實作後執行的預期結果 |
|---|---|---|---|---|
| **新行為** | 新功能、這次要修正或改變的行為 | 實作任務之前 | 失敗或不符合預期（證明案例確實能驗出差異） | 通過 |
| **既有行為** | 不應改變的既有流程與分支 | Phase 1 Baseline | 通過（記錄現況） | 與實作前一致 |
 
**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.
 
## Format
 
```text
- [ ] T001 [P] [US1] 描述 in 實際檔案路徑
  - 依賴: T00x / 無
  - 驗收: 可檢查的完成條件
  - 對應: FR-00x、SC-00x（沒有對應需求的任務要說明存在理由）
  - 類型: 新行為 / 既有行為（只有驗證任務需要填）
```
 
- **[P]**: 可平行執行（不同檔案、沒有未完成的依賴）
- **[Story]**: 所屬 user story（US1、US2…）；Baseline、Foundational、收尾階段的任務不加
- 驗證任務的描述以「驗證：」開頭
- 每個任務都要寫實際檔案路徑，且與 plan.md「Source Code」段落的 [MODIFY] / [ADD] 一致
 
## Path Conventions
 
- 本系統是 monorepo，路徑以模組資料夾開頭，例如 `RiskMaster_Web/Controllers/XxxController.cs`、`RMQR/QRXxx.cs`
- 部分核心層專案的 csproj 名稱帶 `_Galelio` 後綴，與資料夾名稱不同；涉及專案參考或建置時寫實際的 csproj 名稱
- `*Base.cs`（CodeGenerator 產生檔）與 vendored 函式庫（`Alglib`、`QLNet` 等）不得出現在任何修改任務中
- 驗證文件放在 `specs/[###-feature-name]/` 底下（例如 `tests/`、`validation-*.md`）
 
<!--
  ============================================================================
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.
 
  The /speckit-tasks command MUST replace these with actual tasks based on:
  - User stories from spec.md (with their priorities P1, P2, P3...)
  - Feature requirements from plan.md, including the「驗證策略」table
  - Entities from data-model.md
  - Endpoints from contracts/
 
  Tasks MUST be organized by user story so each story can be:
  - Implemented independently
  - Tested independently
  - Delivered as an MVP increment
 
  Rules for this project:
  - 不要產生只為建立骨架的任務（例如「建立 tasks.md」「建立空白檔案」）
  - 不要產生重構、全面效能優化、程式碼整理等與本 feature 無關的任務
  - 不要用「必要時」「if needed」描述修改範圍；要改就寫成明確任務
 
  DO NOT keep these sample tasks in the generated tasks.md file.
  ============================================================================
-->
 
## Phase 1: Baseline（變更前基準）
 
**Purpose**: 在修改任何程式碼之前，記錄「既有行為」並完成風險預檢（constitution Principle 2、3、6）。全新的功能如果沒有碰到既有流程，T001、T002 可以刪除。
 
- [ ] T001 [P] 驗證：記錄 [受影響流程] 的現況行為於 specs/[###-feature-name]/tests/baseline-[flow].md
  - 依賴: 無
  - 驗收: 每個案例有輸入、目前的實際輸出、本次變更後是否應改變；已在變更前執行並記錄結果
  - 對應: FR-00x
  - 類型: 既有行為
- [ ] T002 [P] 驗證：記錄不變更的既有分支（例如 [既有編輯流程]）的回歸案例於 specs/[###-feature-name]/tests/regression-[branch].md
  - 依賴: 無
  - 驗收: 案例在變更前執行並記錄結果，收尾階段會重跑
  - 對應: FR-00x
  - 類型: 既有行為
- [ ] T003 [P] 執行資料庫變更的既有資料預檢於 Database/patches/[###_xxx]_precheck.sql（不涉及 DB 結構變更則刪除）
  - 依賴: 無
  - 驗收: 查詢結果已記錄；違反新約束的資料有處理方式
  - 對應: FR-00x
- [ ] T004 盤點核心層依賴於 docs/architecture/[module]-research.md（不涉及核心基礎層則刪除）
  - 依賴: 無
  - 驗收: 列出依賴該模組的模組與受影響的公開介面
  - 對應: Principle 2
 
**Checkpoint**: 現況行為已記錄、預檢完成，才可以開始修改程式碼
 
---
 
## Phase 2: Foundational (Blocking Prerequisites)
 
**Purpose**: 所有 user story 共用、且必須先完成的變更。只放真正阻擋後續工作的任務；沒有就刪除本段。
 
**CRITICAL**: No user story work can begin until this phase is complete
 
- [ ] T005 [P] 新增 [共用查詢方法] 於 [Module]/[File].cs（非 Base 檔）
  - 依賴: T001
  - 驗收: [ ]
  - 對應: FR-00x
- [ ] T006 建立資料庫變更腳本與回滾腳本於 Database/patches/[###_xxx].sql、Database/patches/[###_xxx]_rollback.sql
  - 依賴: T003
  - 驗收: 變更與回滾都已在測試環境執行成功；執行順序寫在腳本開頭
  - 對應: FR-00x
 
**Checkpoint**: Foundation ready - user story implementation can now begin
 
---
 
## Phase 3: User Story 1 - [Title] (Priority: P1) MVP
 
**Goal**: [Brief description of what this story delivers]
 
**Independent Test**: [How to verify this story works on its own]
 
### Verification cases for User Story 1（先寫，實作前執行一次）
 
- [ ] T007 [P] [US1] 驗證：撰寫 [情境] 的驗證案例並在實作前執行於 specs/[###-feature-name]/tests/us1-[name].md
  - 依賴: T005
  - 驗收: 案例有輸入與預期結果；實作前執行結果為失敗或不符合預期，已記錄
  - 對應: FR-00x、SC-00x
  - 類型: 新行為
 
### Implementation for User Story 1
 
- [ ] T008 [US1] 實作 [功能] 於 [Module]/[File].cs
  - 依賴: T007
  - 驗收: [ ]
  - 對應: FR-00x
 
### Verification for User Story 1（實作後）
 
- [ ] T009 [US1] 驗證：重新執行 T007 的案例並記錄結果於 specs/[###-feature-name]/tests/us1-[name].md
  - 依賴: T008
  - 驗收: 實測輸入、輸出與資料庫檢查結果已記錄，全部通過
  - 對應: FR-00x、SC-00x
  - 類型: 新行為
 
**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently
 
---
 
## Phase 4: User Story 2 - [Title] (Priority: P2)
 
**Goal**: [Brief description of what this story delivers]
 
**Independent Test**: [How to verify this story works on its own]
 
### Verification cases for User Story 2（先寫，實作前執行一次）
 
- [ ] T010 [P] [US2] 驗證：撰寫 [情境] 的驗證案例並在實作前執行於 specs/[###-feature-name]/tests/us2-[name].md
  - 依賴: [ ]
  - 驗收: 實作前執行結果為失敗或不符合預期，已記錄
  - 對應: FR-00x、SC-00x
  - 類型: 新行為
 
### Implementation for User Story 2
 
- [ ] T011 [US2] 實作 [功能] 於 [Module]/[File].cs
  - 依賴: T010
  - 驗收: [ ]
  - 對應: FR-00x
 
### Verification for User Story 2（實作後）
 
- [ ] T012 [US2] 驗證：重新執行 T010 的案例並記錄結果
  - 依賴: T011
  - 驗收: 全部通過
  - 對應: FR-00x、SC-00x
  - 類型: 新行為
 
**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently
 
---
 
[Add more user story phases as needed, following the same pattern]
 
---
 
## Phase N: 收尾（跨 story 驗證與交付）
 
**Purpose**: 跨 user story 的驗證、回歸與交付文件
 
- [ ] TXXX 驗證：跨 story 的成功指標（例如併發、輸入驗證、效能）於 specs/[###-feature-name]/validation-[name].md
  - 依賴: [ ]
  - 驗收: 每個尚未被 user story 驗證任務涵蓋的 SC 都有實測結果
  - 對應: SC-00x
- [ ] TXXX 驗證：重跑 Phase 1 的現況行為與既有分支回歸案例，比對變更前後結果
  - 依賴: 所有實作任務
  - 驗收: 應改變的案例符合預期，不應改變的案例結果一致
  - 對應: FR-00x（既有分支）
- [ ] TXXX 驗證：計算結果變更前後比對（涉及 constitution Principle 4 時才保留）
  - 依賴: [ ]
  - 驗收: 註明比對資料集來源與筆數、容許誤差；差異都有說明
  - 對應: SC-00x
- [ ] TXXX 驗證：建置與型別檢查
  - 依賴: 所有實作任務
  - 驗收: 方案建置成功且沒有新增警告；涉及前端時 `npx tsc --noEmit` 無錯誤（使用專案安裝的 TypeScript）
  - 對應: Principle 8
  - 類型: 既有行為
- [ ] TXXX 撰寫部署與回滾步驟於 specs/[###-feature-name]/deployment.md
  - 依賴: [ ]
  - 驗收: 包含部署前檢查、DB 腳本執行順序、回滾步驟、部署後驗證
  - 對應: Principle 6
- [ ] TXXX 更新模組盤點文件於 docs/architecture/[module]-research.md
  - 依賴: [ ]
  - 驗收: 記錄本次發現的模組行為、依賴或限制
  - 對應: Principle 5
- [ ] TXXX 執行 /speckit-analyze 與 /speckit-converge，並把結果與處理方式記錄於 specs/[###-feature-name]/release-checklist.md
  - 依賴: 以上全部
  - 驗收: 無未處理的不一致；release-checklist 逐條對應所有 FR 與 SC
  - 對應: Principle 3
 
---
 
## 需求覆蓋表
 
*每條 FR、SC 與既有分支回歸都必須至少有一個實作任務（純驗證類需求除外）和一個驗證任務。任何欄位空白，代表 tasks 尚未完成。*
 
| 需求 | 類型 | 實作任務 | 驗證任務 |
|---|---|---|---|
| FR-001 | 新行為 | T00x | T00x（實作前）、T00x（實作後） |
| SC-001 | 新行為 | — | T00x |
| 既有分支回歸：[流程名稱] | 既有行為 | — | T002、TXXX |
 
---
 
## Dependencies & Execution Order
 
### Phase Dependencies
 
- **Baseline (Phase 1)**: No dependencies - must complete before any code change
- **Foundational (Phase 2)**: Depends on Baseline - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **收尾 (Final Phase)**: Depends on all desired user stories being complete
 
### Within Each User Story
 
- 先寫「新行為」驗證案例並在實作前執行，確認它能驗出差異；實作完成後立即重跑
- Core implementation before integration
- Story complete before moving to next priority
 
### Parallel Opportunities
 
- 不同檔案、沒有未完成依賴的任務可標 [P]
- 同一個檔案的任務不可平行（例如同一個 Controller 的多個修改）
- Different user stories can be worked on in parallel by different team members
 
---
 
## Implementation Strategy
 
### MVP First (User Story 1 Only)
 
1. Complete Phase 1: Baseline
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1 (implementation + verification)
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready
 
### Incremental Delivery
 
1. Complete Baseline + Foundational → Foundation ready
2. Add User Story 1 → Verify → Deploy/Demo (MVP!)
3. Add User Story 2 → Verify → Deploy/Demo
4. Each story adds value without breaking previous stories
 
---
 
## Notes
 
- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- 「對應」欄是 /speckit-analyze 檢查覆蓋缺口的依據，每個任務都要填
- 開發期間如果有線上 bug 修正合併到本 feature 也會碰到的流程，要更新 Phase 1 的既有行為案例並重新執行，否則收尾時的前後比對會失準
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence, 骨架類任務、混入重構
 
