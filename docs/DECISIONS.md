# 維護決策

## 2026-08-23：上游盤點的結論要附逐項證據，不能只寫分類

**決定**：`docs/UPSTREAM.md` 裡任何「不引用／不追」都必須寫出可查證的事實——diff 的檔案與行數、
本 fork 對應檔案的實際內容、或「該 PR 沒有 diff」這類直接可驗的狀態。禁止只寫「產品方向」
「等上游合併」這類分類詞。

**理由**：分類詞讀起來像理由，但它不能被檢驗，也不能被推翻。下一個人（或下一個 session）看到
「產品方向」時，既無法確認結論當時成不成立，也無法判斷現在是否還成立，於是只能整個重做一次
評估——這正是寫這份文件要避免的事。今天重驗上一輪的三筆結論，結論都沒變，但其中一筆的支撐
敘述（「沒有任何分支帶著獨佔 commit」）是錯的，正因為當時沒有逐條列出證據才沒被發現。

**限制**：
- 結論可以是「不引用」，但必須寫清楚**觸發條件**：什麼情況下要回來重看。
- 上游 issue 若指向本 fork 也有的規則或行為，要實際打開本 fork 的檔案確認，不能從 issue 標題推斷。

## 2026-08-22：建立 Windows-first 維護型 fork

**決定**：fork `KKKKhazix/human-writing`，保留 MIT 授權與完整歷史，預設分支維持 `main` 以降低與上游同步摩擦。本線聚焦繁中公開入口、Windows 開發 gate、Windows CI，以及逐筆審查的上游追蹤。

**理由**：上游 Skill、材料門檻與 `check_prose.py` 已經可用，且檢查完全在本機執行，符合維護者用 AI 協作中文寫作、又不要空話灌水的需求。缺的是 Windows 11 上可重現的開發／驗收骨架，以及繁中入口。直接用上游 repo 難以長期記錄 fork 取捨。

**限制**：

- 不把 fork 包裝成原創專案，不移除原作者與 MIT 標示。
- `human-writing/SKILL.md` 保持產品規格，不用維護索引覆寫。
- 不把產品規則翻譯成繁體；產品語言跟隨上游。
- 上游更新必須逐筆審查。

## 2026-08-22：維護線直接推 main

**決定**：fork 維護不再開功能分支。改完在本機跑 gate，通過後直接推 `origin/main`。遠端只留 `main`；`upstream/main` 只追蹤。

**理由**：這是單人維護 fork，分支與 PR 沒有第二審查者，只增加同步成本。

**限制**：
- Dependabot 與外部 fork 仍可能開 PR，讀 diff 後再合併，不自動合併。
- 不推 `upstream`，不 force-push `main`。
- 不刪 `upstream` remote。

## 2026-08-22：不啟用 Dependabot 自動合併

**決定**：Dependabot 只開 PR；CI 與人工讀 diff 通過後才合併。

**理由**：開發依賴只有 pytest / ruff，體積小，但自動合併仍會跳過「讀 diff」這一步。

## 2026-08-22：check_prose.py 重設 UTF-8 stdio

**決定**：在 `human-writing/scripts/check_prose.py` 開頭把 stdin／stdout／stderr `reconfigure(encoding="utf-8")`。不改硬禁令、警告層或正則。不同步回上游，除非之後另開回貢。

**理由**：Windows 預設 CP950 主控台印「漢字數」會 `UnicodeEncodeError`。本機 gate 的 `PYTHONUTF8=1` 遮不住一般使用者直接跑腳本。這是執行環境修正，不是寫作規則變更。

**限制**：上游若重寫 `check_prose.py`，merge 時要保留這段 stdio 重設，並重跑 `test_checker_prints_on_cp950_stdio`。

## 2026-08-22：不把警告層升成硬失敗

**決定**：變形翻案句、「不只……還……」、語境詞「不丟」維持警告（exit 0）。契約寫在 `docs/DEVELOPMENT.md` 與測試裡。

**理由**：升成硬失敗會改產品行為，等於另做一套檢查器。本輪只修 fork 能修的文件、測試與 Windows 崩潰。

## 2026-08-29：上游檢查補上 PR 與 issue 兩個面向

**決定**：`check_upstream_updates.py` 補上以 `--state all` 收集上游 PR／issue 的邏輯，
`upstream-check.yml` 補 `GH_TOKEN: ${{ github.token }}`，新增 `tests/test_upstream_updates.py`。
Baseline 既有的水位不動。

**理由**：`docs/UPSTREAM.md` 早就寫著「四個面向都要看」，`upstream_baseline.json` 也記著
`reviewed_pr_through` 與 `reviewed_issue_through`——但**沒有任何程式讀那兩個欄位**，檢查器只比對
commit 水位。那兩個面向不是「查過沒發現」，是根本沒查，而每週的排程報告長得跟查過一樣綠。
這是艦隊層級的問題：24 個 fork 裡 21 個都這樣（`SanHsien/repo-fleet-ops` 的 `docs/INCIDENTS.md`
第十條）。參考實作是 `SanHsien/harness-guard`。

三個性質，缺一不可：

- **`--state all`**：只查 `open` 看不到「開了又關、沒有合併」的 PR，而那正是「上游拒收、但可能對
  本 fork 有價值」的一類——已合併的遲早會經由 commit 抵達，被關掉的永遠不會。
- **`gh` 失敗時回 `None` 不回 `[]`**，報告寫 `Not checked` 並 **fail closed**（exit 2）。
  「沒查到」和「沒有」在綠色報告裡長得一樣，只有一個是真的。
- **`GH_TOKEN`**：`gh` 在 Actions 裡沒有憑證就列舉不到，配上 fail closed 會讓紅燈的意思變成
  「檢查器壞了」而不是「上游有東西」。

**證據**：落地後實跑 `python tools/check_upstream_updates.py`，三個面向都印出水位與待辦數；
本 repo 的 gate 全綠。

**已知代價**：水位以上真的有東西時，每週的 upstream-check 會回 exit 1。那是它該做的事——先前的
綠燈不是「沒有待辦」，是沒有人看。

**觸發條件**：報告列出項目時逐筆讀 diff、把採用／略過理由寫進本檔，然後才推進 baseline 的水位。

## 2026-09-30：第三輪上游審查（PR 水位 #9）

- commit：`4fda173` 之後 0 個新 commit，baseline commit 不變。
- issue：水位 #8 以上沒有新項目。
- PR #9「feat: add English translation」（OPEN，+1309 行，新增 `README_en.md`、`SKILL_en.md`、`references/*_en.md`、`agents/openai_en.yaml` 等平行英文檔）：**不適用，不採用**。本 fork 的公開入口已自行維護 `README.en.md`（見 `AGENTS.md`），且硬性邊界規定產品 Skill、references 只跟隨上游簡體原文、不新增翻譯版本；上游尚未合併。觸發條件：上游合併 #9 後，隨 commit 軸抵達時再評估是否收進 `human-writing/`。
- 上游分支：無新增獨佔 commit 的分支（維持前輪結論）。

## 2026-10-25：第四輪上游審查（PR 水位 #10）

- commit：`4fda173` 之後 0 個新 commit，baseline commit 不變。
- issue：水位 #8 以上沒有新項目。
- PR #10「压缩 SKILL.md 的 description，补上排除语，节约上下文窗口」（OPEN，TZPlus，2026-10-19，head `1fad366`，只改 `human-writing/SKILL.md` frontmatter 一行）：**不採用**。它把 description 從約 325 字壓到約 287 字（PR 說明自稱 969→287），拿掉「成稿正文严禁冒号、破折号、“不是……而是……”」等硬禁令敘述，另加「不觸發：公文／合同／技術文檔／代碼／翻譯／列表式短回覆」。description 決定 Agent 何時載入 Skill，屬上游公開契約；本 fork 規定產品 `SKILL.md` 以上游為準，上游尚未合併，fork 先改等於替上游做產品取捨。現行 description 在 `validate_skill.py` 下 0 警告，本 fork 沒有可重現的缺陷。觸發條件：上游合併 #10（隨 commit 軸抵達時照常 merge），或本 fork 實測出現誤觸發／description 超出某個 Agent 的長度上限。
- 上游分支：`feat/workbuddy-expert` 仍是 PR #6 的 head `ea50a60`，無新增分支。

## 2026-10-25：ruff 下限 0.16 → 0.17

**決定**：`requirements-dev.txt` 改為 `ruff>=0.17`。

**理由**：Dependency freshness 回報 PyPI 最新 0.17.2。ruff 0.17.2 的 `requires_python` 是 `>=3.7`，不卡本 repo 的 3.9 下限；以 0.17.2 實跑 `ruff check --select E9,F --target-version py39`、pytest、`validate_skill.py`、`check_links.py` 全綠。pytest 仍以 `# freshness-hold` 留在 8.x（pytest 9 需要 Python ≥ 3.10）。

## 2026-10-25（更正）：ruff 下限退回 0.16，改以 freshness-hold 記錄

**決定**：`requirements-dev.txt` 改回 `ruff>=0.16  # freshness-hold: ...`，撤銷上一條「0.16 → 0.17」。

**理由**：維護者規則是新鮮度紅燈不能靠提高宣告下限消掉，只有程式真的需要新版才提高。本 repo 的 ruff 只跑 `check --select E9,F`，0.17 沒有任何本 tree 需要的功能，CI 也總是裝最新版，下限不是閘門。上一條提高下限只是為了讓 Dependency freshness 轉綠，不符規則。觸發條件：程式開始依賴 0.17 才有的規則或行為時，再提高下限並移除 hold。

## 2026-10-28：第五輪上游審查（issue 水位 #11）

- commit：`4fda173` 之後 0 個新 commit（`git log -1 upstream/main` 仍是 `4fda173`），baseline commit 不變。
- PR：水位 #10 以上沒有新項目；現有 6 筆（#1、#4、#5、#6、#9、#10）head 與前輪相同（#10 `1fad366`、#9 `c5ee9bf`、#6 `ea50a60`、#5 `c9b047c`），沒有 force-push。
- issue #11「Optional: publicly verifiable certificate for human-writing (one workflow file)」（OPEN，外部作者 shawnbure，2026-10-26，無留言，無 diff、無 PR）：**不採用**。內容是邀請在本 repo 新增 `.github/workflows/workrr.yml`，以 `uses: workrr-trust/certify/.github/workflows/certify.yml@v0.1.3` 呼叫第三方 org 的 reusable workflow，並授予 `id-token: write`、`attestations: write`。
  - 理由（誰的理由，判準七）：這是發佈憑證服務的推廣方的理由。本 fork 是維護型 fork，不發佈套件、不對下游簽署，沒有需要「公開可驗證憑證」的使用者；對本 fork 唯一的實際效果是讓外部 org 的程式碼在 `main` 與 `v*` tag 推送時以 OIDC 簽署權限執行。
  - 證據：本 fork 現有四支 workflow（`.github/workflows/ci.yml`、`codeql.yml`、`dependency-freshness.yml`、`upstream-check.yml`）沒有任何一支要求 `id-token` 或 `attestations` 權限，`grep -rn "id-token\|attestations\|workrr\|Sigstore"` 在 repo 內無命中；既有 action 全是 GitHub 官方 action，其中 `ci.yml:31`、`codeql.yml:28`、`upstream-check.yml:37` 釘 commit SHA（`dependency-freshness.yml:39` 用 `@v7`），沒有任何外部 org 的 workflow；issue 提供的是 tag `v0.1.3`（附 commit `46c524b`），採用等於新增並長期審查一個本 fork 現在沒有的外部信任邊界。issue 所稱「`human-writing` 在 `4fda173` 通過檢查」無法自行驗證，也不是缺陷回報；issue 本文沒有隱藏內容（對 body 做 `\S\s{40,}\S` 掃描無命中）。
  - 上游並未採用此提議（無維護者回覆、無 PR）；對上游做任何回應不在本 fork 範圍。
  - 觸發條件：上游維護者採用該 workflow（隨 commit 軸抵達），或本 fork 之後要對外發佈 release／套件並需要簽署來源證明時，改以 GitHub 原生 `actions/attest-build-provenance` 評估，不另引入第三方 reusable workflow。
- 上游分支：維持前輪結論（`feat/workbuddy-expert` 仍是 PR #6 的 head `ea50a60`）。

## 2026-11-05：Python 3.9 的 CI 測試矩陣釘在 ubuntu-24.04

**決定**：`.github/workflows/ci.yml` 中矩陣內 `python-version == '3.9'` 的 leg（`runs-on` 以條件式選 runner）改在 `ubuntu-24.04` 執行；其他 Python 版本與 Windows／macOS 不動。

**理由**：`ubuntu-latest` 已換成 Ubuntu 26.04，`actions/setup-python` 在該映像沒有 Python 3.9（官方 versions-manifest 的 3.9.25 只有 22.04、24.04），Set up Python 步驟會失敗：`The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04`。此舉保住既有 Python 3.9 支援宣告的測試，不縮減矩陣。

**重審條件**：`ubuntu-24.04` runner 退役或停止支援 Python 3.9、`setup-python` 補上 26.04 的 3.9 build、或決定放棄 Python 3.9 支援時，移除此釘版。

## 2026-11-09：第六輪上游審查（commit 水位 5c0c30d、PR 水位 #15）

上游發佈 1.2.0，累計 6 個 commit、4 筆新 PR（#12–#15），issue 無增量（維持 #11）。

### Commit 逐項審查與處置

1. `6a712f3`（2026-11-08，PR #1，`test: cover check_prose CLI behavior (#1)`，diff `+72 −0`，`README.md`、`tests/test_check_prose.py`）：**不移植**。
   - 理由：本 fork 在 2026-08-22（fork 起點）已盤點 PR #1 並於 `docs/UPSTREAM.md:44-46` 記錄結論；本 fork 現有 `tests/test_check_prose.py`（192 行、15 個測試案例）覆蓋範圍更廣（含 stdin、CP950、退出碼、遮罩、URL 冒號等路徑），且上游那份斷言簡體輸出字串「未发现这份检查器覆盖的问题」，引入會造成重複且語系斷言衝突。上游在 `README.md` 增加的 unittest 說明，本 fork 走 `tools\dev_check.ps1`（pytest）。
   - 證據：`git diff --stat 4fda173..6a712f3` 顯示僅異動 `README.md` 與 `tests/test_check_prose.py`。
2. `ae1885d`（2026-11-08，PR #13，`fix(check_prose): 时间与比例里的冒号不再误判，连续破折号按一处计数 (#13)`，diff `+55 −1`，`human-writing/scripts/check_prose.py`、`tests/test_punctuation.py`）：**移植（採用）**。
   - 理由：修正了標點檢測的真實缺陷：時間（如 `10:30`）、比例（如 `1:1`、`3：2`）兩側為數字時不再誤判為提示性冒號；連續全形破折號 `——` 改為以 `+` 貪婪匹配計為 1 處（原按字元算成 2 處）。
   - 先紅後綠證據：在舊版 `check_prose.py` 上執行 `10:30` 返回 1（報英文冒號錯誤）、`——` 報 2 處破折號；移植後 `10:30` 返回 0、`——` 報 1 處破折號。新測試收錄於 `tests/test_punctuation.py`。
3. `2c7641c`（2026-11-08，PR #12，`feat(check_prose): 补上套话开头收尾与「不仅仅是……而是……」检测，修复路标行号 (#12)`，diff `+138 −8`，`CHANGELOG.md`、`human-writing/SKILL.md`、`references/revision.md`、`scripts/check_prose.py`、`tests/test_template_frames.py`）：**移植（採用）**。
   - 理由：將規則文件早有規定但腳本未實作的硬禁令補齊：「在當今……時代」「在這個……的時代」「眾所周知」「讓我們……吧」列入硬禁令；「總而言之」「綜上所述」併入模型路標；「首先……其次……最後」提綱骨架列入警告；「不僅僅是/不只是……而是……」併入禁用翻案句；並修復路標與長前置成分行號偏到上一段的問題。同步更新 `SKILL.md` 與 `revision.md` 禁令清單。
   - 先紅後綠證據：在舊版 `check_prose.py` 上執行 `咖啡不仅仅是一种饮品，而是一种生活方式。` 與 `在当今快节奏的时代，大家都很忙。` 皆回傳 0（漏判）；移植後兩者皆正確回傳 1（分別命中禁用翻案句與時代套話開頭）。新測試收錄於 `tests/test_template_frames.py`。
4. `ad6ac4e`（2026-11-08，PR #14，`docs(fiction): 写明心理与神态照样要写，只删动作后面重复的情绪翻译 (#14)`，diff `+7 −1`，`human-writing/references/fiction.md`、`references/revision.md`）：**移植（採用）**。
   - 理由：在虛構寫作參考文檔中明確界定心理與神態的正面要求（只刪動作後面重複的情緒標籤，動作托不住的心理活動照樣要寫），補齊先前 issue #8 涉及的長篇人物心理被過度刪減問題，強化產品質素。
5. `11a8f49`（2026-11-08，PR #10，`refactor: 压缩 SKILL.md description 并补充排除语 (#10)`，diff `+1 −1`，`human-writing/SKILL.md`）：**移植（採用）**。
   - 理由：本 fork 在 2026-10-25 審查 PR #10 時記錄觸發條件為「上游合併 #10（隨 commit 軸抵達時照常 merge）」。上游已在 `11a8f49` 正式合併，觸發條件達成。
6. `5c0c30d`（2026-11-08，PR #15，`1.2.0 处理社区反馈，重写 README，补 Claude Code 安装入口和 CI (#15)`，diff `+348 −64`，14 個檔案）：**部分移植／對齊（依檔案職責分別處理）**。
   - 產品目錄 `human-writing/`：
     - `VERSION`：更新至 `1.2.0`。
     - `SKILL.md`：標題更新至 `1.2.0`。
     - `dist/human-writing-lite.md`：同步更新至 1.2.0。
     - `references/revision.md`：同步修訂。
     - `scripts/check_prose.py`：移植 Markdown 表格對齊列 `:---` 冒號放行、套話位置判斷等優化，**嚴格保留本 fork 的 UTF-8 stdio CP950 重設程式碼（第 13–18 行）**。
   - 封裝與設定：
     - `.claude-plugin/marketplace.json`：移植（Claude Code 外掛市場資訊）。
     - `.gitattributes`：合併。保留本 fork 自初始版本起的 6 條規則（`*.sh`、`*.py`、`*.md`、`*.yml`、`*.yaml` 為 `eol=lf`，`*.ps1` 為 `eol=crlf`），只把預設行 `* text=auto` 改為上游的 `* text=auto eol=lf`。副檔名規則比 `*` 具體，優先於預設行，所以 `*.ps1` 仍是 CRLF。
     - `CHANGELOG.md`：同步上游 1.2.0 變更記錄。
     - `assets/readme-cover.svg`：跟進上游，封面文字由 `HUMAN WRITING · 1.0.0` 改為 `HUMAN WRITING`（拿掉版本字樣，不是改成 1.2.0）。
   - 測試：
     - `tests/test_package.py`、`tests/test_punctuation.py`、`tests/test_template_frames.py`：移植，驗證套件與規則一致性。
     - 本 fork 原有 `tests/test_docs.py` 同步調整版本檢查（`assert version == "1.2.0"`）。
   - 文件：
     - `README.md` / `README.en.md`：依 `AGENTS.md:39` 將上游 1.2.0 內容翻譯整合進繁中 `README.md` 與英文 `README.en.md`，並確保繁中 `README.md` 符合 `check_prose.py` 規則（exit 0）。
   - CI：
     - `.github/workflows/validate.yml`：**不移植**。本 fork 已有覆蓋更完整的 `.github/workflows/ci.yml`（包含 Python 3.9–3.14 矩陣、Windows 原生 Python 3.14 runner、ruff、pytest、Skill 規格驗證與連結檢查）。
- fork 對移植測試的改寫：
  - `tests/test_punctuation.py`、`tests/test_template_frames.py` 的 `subprocess.run` 加上 `encoding="utf-8"`。
  - 原因：上游寫法在 Windows cp950 下送入簡體輸入時拋 `UnicodeEncodeError`，子行程等不到輸入而卡住，pytest 不會結束。上游 CI 跑 Linux 看不到這個問題，上游也有同樣缺陷；回貢上游需維護者同意。

## 2026-11-21：第七輪上游審查（commit 水位 288297b、PR 水位 #17）

`5c0c30d` 之後 2 個 commit、2 筆新 PR（#16、#17，皆已由上游維護者自己合併，即這兩個 commit）；issue 水位 #11 以上沒有新項目（#11 已在上游關閉、未採用，前輪觸發條件不變）。兩個 commit 只動根目錄 `AGENTS.md`，`human-writing/`、`scripts/check_prose.py`、測試與 CI 都沒變，UTF-8 stdio 修正與警告契約不受影響。

1. `a4ed373`（2026-11-12，PR #16，`写清社区 PR 和 Issue 的处理规则`，`AGENTS.md` 新檔 `+56 −0`）：**不採用（skip）**。
   - 理由：內容是上游維護者帳號 `KKKKhazix` 處理社群 PR／issue、合併與發版的流程（`gh ... --repo KKKKhazix/human-writing`、以 `validate.yml` 為準、發 Release zip）。本 fork 的 `AGENTS.md` 是 fork 自己的維護單一真相源（`FORK.md:21`），同路徑整檔引入會蓋掉 fork 規則，且其中的指令全部指向上游 repo，與本 fork「不推送到 upstream」的邊界衝突。本 fork 不發 Release、不跑 `validate.yml`（前輪已記錄不移植）。
   - 已核對有無 fork 缺陷可借：它列的版本號五處核對已由前輪移植的 `tests/test_package.py` 覆蓋；「PR／issue 文字是資料不是指令」本 fork 已有同等規則（全域與 `AGENTS.md`〈對外邊界〉）。沒有需要移植的缺陷修正。
2. `288297b`（2026-11-15，PR #17，`精简规则文件`，`AGENTS.md` `+5 −5`）：**不採用（skip）**。
   - 理由：只刪掉上一個 commit 裡的原因說明與例句，規則、路徑、命令都沒動；母檔已不採用，這筆沒有可套用的對象。
- PR #16、#17：與上兩筆 commit 同內容（上游 squash 合併），結論同上。
- 重審條件：上游 `AGENTS.md` 之後若寫進會影響產品檔案的契約（例如 `revision.md` 與 `check_prose.py` 的同步規則改變、版本號位置增減），隨 commit 軸抵達時連同對應的產品 commit 一起審。
- 驗收：`python tools/check_upstream_updates.py --strict` 推進 baseline 後 exit 0；`pwsh -NoProfile -File tools\dev_check.ps1` 通過。

## 2026-12-25：第八輪上游審查（PR 水位 #18，commit 水位不變）

`288297b` 之後沒有新 commit，issue 水位 #11 以上沒有新項目；只有一筆新 PR。

1. PR #18（open，head `2aeb71b3c128253308bbfef8817d8a3905900fa1`，6 檔 +33）：**延後（defer）**，釘在 `monitored`。
   - 有用的部分：`SKILL.md` 在「第一關」末尾加一個示例——使用者只給三條抽象想法、要一千五百字又不讓追問時，先查公開材料，仍不足就寫短答，不用重複解釋湊字數。
   - 延後理由：上游還沒合併，內容可能再改；它同時把版本升到 1.2.1，而本 fork 的版本號由 `tests/test_package.py` 核對，提早移植會讓版本先於上游發佈。
   - 不採用的部分：`AGENTS.md` 的環境說明是上游維護流程，理由同 2026-11-21 對 #16 的判定。
- 重審條件：#18 合併、關閉或 head 改變（`monitored` 會報告），合併後隨 commit 軸移植示例與版本號。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。Linux 測試矩陣已移除，Windows 用最低版 Python 3.9 與最新版 3.14 各跑一次 `tools/dev_check.ps1`；中間版本不再逐一測。上面或下面仍提到 Ubuntu 的舊決定只供追溯。CodeQL、上游檢查與相依檢查留在 Linux runner，因為它們與平台無關。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-26：上游 commit `1252d4d`（PR #19）

採用測試：README 更新標題的版本號一起核對。`AGENTS.md` 是上游自己的維護流程，不採用。

## 2026-12-29：上游 PR #20

新增約 2,800 行的 Claude-Mem 記憶橋接，預設關閉。與寫作檢查無關，本版也不使用 Claude-Mem，不採用。

**重審條件**：上游合併。

## 2026-12-30：減少不必要的 Actions 執行

維護者有其他 repo 因為推送時執行太多流程而被 GitHub 停用 Actions。本 repo 改為：只改維護紀錄的推送不跑 CI，只改文件的推送不跑 CodeQL。PR、排程與手動執行不變，所以必過檢查不受影響。維護紀錄的連結由推送前的本機檢查把關。

**重審條件**：文件類修改弄壞檢查卻沒被發現時。
