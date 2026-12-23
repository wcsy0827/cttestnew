# 製作 new-frontend-page skill 的指南

工具：VS Code 的 GitHub Copilot，Agent 模式，選最強的模型。分兩階段進行：**先分析、你確認後才產生 skill**。

## 一、做出有問題的 skill 的常見原因

| 問題 | 原因 | 避免方式 |
|---|---|---|
| 產生的畫面仍然跟公版不同 | skill 是從文字描述寫出來的，不是從真實頁面萃取的 | 一定要提供標竿頁檔案，讓 AI 從實際程式碼萃取骨架 |
| 每次產生的結果都不一樣 | skill 只寫「參考標竿頁」，每次都由 AI 重新寫一遍 | 把骨架做成 `templates/` 範本檔，skill 只負責複製與替換參數 |
| 頁面建好了但跑不起來 | 漏了 csproj 登錄、選單或權限登錄等步驟 | 第一階段請 AI 盤點「新增一個頁面要動到的所有地方」，由你確認是否完整 |
| AI 自己猜參數 | skill 沒規定缺參數時怎麼辦 | 在 skill 裡寫明：參數不足時先問使用者，不得自行假設 |
| 修改既有頁面時也被觸發 | `description` 寫得太廣 | description 寫清楚「只用於新建頁面」，並寫出不適用的情況 |
| 公版改版後 skill 沒跟著更新 | 公版內容分散在多個檔案 | 公版規則只放在公版指南，skill 只放步驟與範本 |

## 二、要準備的資料

開始前，先把下面的資料準備好（能指出 repo 內的路徑即可，不用另外複製）：

1. **每一種畫面類型的標竿頁**（最重要），每種一個最符合公版的頁面：
   - `RiskMaster_Web/Views/<Xxx>/<frmXxx>.aspx`
   - `RiskMaster_Web/Scripts/View/<frmXxx>.tsx`（entry）
   - `RiskMaster_Web/Scripts/component/<frmXxx>/` 整個資料夾（例如 QueryPanel、Grid 等元件）
   - 對應的 `Controllers/<Xxx>Controller.cs`
2. **畫面類型清單**：公版有哪幾種畫面（例如查詢＋清單、維護頁、報表下載），每種各對應哪個標竿頁。
3. **新增頁面時要動到的地方**：你們實際新增一個頁面時，除了上面的檔案，還要做哪些事。例如：
   - `RiskMaster_Web.csproj` 是否要加 `<Content Include>`（`.aspx`）與 `<Compile Include>`（`.cs`）。RiskMaster_Web 是傳統格式的 csproj，新檔案沒有加進去，就不會被編譯或發佈。
   - 選單、功能代碼、權限是否要在資料庫登錄？用什麼腳本？
   - 是否有其他設定檔或清單要更新？
4. **命名規則**：頁面（`frm` 開頭？）、Controller、View 資料夾、元件資料夾的命名方式。
5. **公版說明文件**（有的話）。
6. **常見錯誤**（選用）：過去新人做新頁面最常做錯的地方。

## 三、第一階段：分析標竿頁（只產生分析文件，不產生 skill）

```text
我要製作一個 Copilot skill，用來依公版建立新的前端頁面。這一步請先分析，不要建立 skill。

標竿頁：
- 畫面類型「[查詢＋清單]」：[列出 .aspx、.tsx、component 資料夾、Controller 的路徑]
- 畫面類型「[維護頁]」：[同上]

新增頁面時還要動到的地方：[依第二節第 3 點填寫；不確定的寫「不確定」]
命名規則：[依第二節第 4 點填寫]

請讀取上述檔案，以及 .github/instructions/frontend.instructions.md、.github/instructions/backend.instructions.md，然後產出 docs/frontend/new-page-analysis.md，內容包括：

1. 每種畫面類型的檔案結構（哪些檔案、放在哪裡）
2. 每個檔案中「固定的部分」與「每個頁面不同的部分」，不同的部分要列成參數（例如頁面名稱、Controller 名稱、查詢欄位）
3. 新增一個頁面需要修改的所有地方，包括 csproj、選單或權限登錄、設定檔。我列出的之外，如果你從程式碼發現其他必要步驟，請標示「AI 發現，待確認」
4. 標竿頁之間不一致的地方（例如兩個頁面用了不同的共用元件），列出來讓我決定以哪個為準
5. 標竿頁中有沒有不符合指令檔規則的寫法

規則：
- 只寫你在檔案中實際看到的內容，並附上檔案路徑與行號；不確定的寫「無法確認」
- 不要建立或修改其他任何檔案
```

**你要做的事**：仔細看這份分析，特別是第 3、4 點。這份分析決定了 skill 的品質，有錯就直接在文件上改，或回覆 Copilot 修正。

## 四、第二階段：產生 skill

確認分析文件無誤後，開**新的對話**：

```text
依照 #file:docs/frontend/new-page-analysis.md（已經過我確認），建立 skill：.github/skills/new-frontend-page/

結構：
- SKILL.md：步驟與規則
- templates/<畫面類型>/：從標竿頁萃取的骨架範本，業務邏輯全部移除，每個頁面不同的部分用 {{參數名稱}} 標示
- checklist.md：建立完成後的檢查清單

SKILL.md 的要求：
1. frontmatter：
   - name: new-frontend-page（小寫、連字號，與資料夾同名）
   - description：說明「依公版建立新的前端頁面時使用」，並寫明「修改既有頁面時不使用」
2. 開頭列出必要參數；參數不足時，先問使用者，不得自行假設
3. 步驟：確認畫面類型 → 複製對應的 templates 並替換參數 → 修改分析文件第 3 點列出的所有地方 → 依 checklist.md 檢查 → 提醒使用者建置並執行 npx tsc --noEmit
4. 公版規則只寫「詳見 docs/frontend/公版指南.md」，不要在 SKILL.md 重複寫規則內容；如果公版指南還不存在，在 SKILL.md 中標示 TODO
5. 不要修改 .github/skills/speckit-* 與任何既有頁面
6. SKILL.md 盡量精簡，只寫步驟

範本檔的要求：
- 只保留結構與共用元件的使用方式，不保留標竿頁的業務欄位與查詢邏輯
- 不得包含連線字串、帳號、伺服器位址等設定值

完成後列出建立的所有檔案，並說明每個參數會出現在哪些範本檔中。
```

**你要做的事**：

1. 打開每個範本檔，確認沒有殘留標竿頁的業務邏輯，也沒有任何設定值。
2. 看 `SKILL.md` 的 description，確認不會在修改既有頁面時被誤觸發。

## 五、測試

1. 開一個測試分支。
2. 開新對話，輸入 `/new-frontend-page`，故意**不給參數**，確認它會先問你，而不是自己假設。
3. 每種畫面類型各建一個測試頁面，然後：
   - 建置方案，執行 `npx tsc --noEmit`
   - 實際開啟頁面，跟標竿頁並排比較畫面
   - 用 diff 比較測試頁與標竿頁的檔案結構
4. 測試**誤觸發**：開新對話，請 Copilot「修改 [某既有頁面] 的查詢欄位」，確認它沒有啟用這個 skill。
5. 測試 **Spec Kit 流程**：拿一個小需求走一次 `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`，確認 tasks 裡出現「依 `.github/skills/new-frontend-page/SKILL.md` 建立頁面骨架」的任務，而且 implement 時有照著做。
6. 測試完刪除測試頁面與分支。

發現問題時，優先修改範本檔與分析文件，而不是在 SKILL.md 裡一直加規則。

## 六、完成之後

- 請負責公版的人審核 skill 與範本，再 commit 到主分支。
- 依先前的建議，更新 constitution、plan 與 tasks 範本 override、frontend.instructions.md，引用這個 skill 的名稱與參數。
- 公版改版時，同步更新：公版指南 → 標竿頁 → `templates/` → `checklist.md`。
