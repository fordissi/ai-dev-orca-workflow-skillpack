# AI Dev Workflow Skill Pack

Version: `0.3`
Date: `2026-09-01`
License: MIT

一套可跨專案重用的多 Agent 開發治理框架：**大腦規劃任務類型 → Orca router 分派給
符合規格的模型 → 獨立複核 → human gate。**

它解決的是一個具體問題：當你同時訂閱多個 AI 供應商，如何在不犧牲可靠性、權限邊界
與架構一致性的前提下，把每個任務交給**當下能力足夠且資源可用**的模型——並且在
資訊不足時**保守地停下來，而不是猜**。

## 非目標

- 不是自動 router 應用程式。這裡沒有呼叫 provider API、沒有自動派工。
- 不保證任何 provider 在 Windows 能可靠回報 quota。`RESOURCE_AWARE_ROUTING.md`
  的 provider-native probe 層會在 refresh 需要時，用 provider 自己的唯讀 CLI
  （Codex `/status`、Claude `/usage`、Antigravity `/usage`）取得用量再退化到
  `UNKNOWN`——唯讀觀察，不登入、不改帳號狀態。
- 不會因為某模型便宜或額度多，就把高風險任務降級給能力不足的模型。
- 不預設同一核心實作可以平行進行。

## 五分鐘快速開始

Windows（Git for Windows）先設定一次：

```bash
git config --global core.longpaths true
```

`docs/superpowers/` 下的設計文件檔名較長。若把本 repository clone 到本身已經很深的
父路徑底下，未開啟長路徑支援時 checkout 會以 `Filename too long` 失敗。這是 Git for
Windows 的預設路徑上限，不是 repository 的缺陷；改 clone 到較短路徑也可以。

```bash
npm install
npm test          # conformance tests
npm run validate  # registry / resource / routing cases / 全檔掃描 / 連結檢查
```

兩者都應 exit 0，`npm run validate` 印出 `Policy pack validation passed`。

> **採用前必讀。** 隨附的 `policies/MODEL_REGISTRY.yaml` 反映的是**撰寫這份 pack 的
> 那台主機**在當時觀察到的 CLI 狀態。其中的 provider、model ID 與能力標籤全部標記為
> `evidence_status: provisional`，**不構成任何普遍可用性保證**——Codex 的 model ID
> 尤其如此，因為該 CLI 沒有等同 `agy models` 的權威列表命令。
>
> 第一次派工之前，請對照**你自己**已安裝的 CLI 與訂閱方案重新確認候選是否存在、
> 是否可用，並依實際結果修改 registry。詳見
> [`references/MODEL_EVIDENCE.md`](references/MODEL_EVIDENCE.md) 與
> [`references/SOURCE_NOTES.md`](references/SOURCE_NOTES.md)。

接著：

1. 讀 [`skills/orca-multi-agent-dev/SKILL.md`](skills/orca-multi-agent-dev/SKILL.md)——agent 入口。
2. 複製 [`templates/NEW_SESSION_START_TEMPLATE.txt`](templates/NEW_SESSION_START_TEMPLATE.txt) 開新 session。
3. 用 [`templates/ROUTER_EXECUTION_CONTRACT_TEMPLATE.md`](templates/ROUTER_EXECUTION_CONTRACT_TEMPLATE.md) 寫第一份 contract。

## 五個層次（不要混在一起）

| 層 | 內容 | 檔案 | 變動頻率 |
|---|---|---|---|
| **stable workflow** | 角色、gate、生命週期、權限、concurrency | `policies/WORKFLOW_POLICY.md`、`CONCURRENCY_POLICY.md`、`MODEL_ROUTING_POLICY.md` | 只有流程本身改變時 |
| **dynamic mapping** | provider、model ID、能力層級、fallback 次序 | `policies/MODEL_REGISTRY.yaml` | 模型汰換時 |
| **runtime snapshot** | 當下的 quota / availability | `runtime/RESOURCE_STATE.json`（gitignored），範例見 `.example.json` | 每次讀取 |
| **project handoff** | 單一專案的狀態、contract、blocker | `templates/CURRENT_PROJECT_HANDOFF_TEMPLATE.md` | 每個 session |
| **experimental** | 尚未驗證、不可作為權威輸入 | `experiments/` | 不影響穩定流程 |

**模型換了只改 dynamic mapping，不動 stable workflow。** 這是整個 pack 的核心設計。

## 讀取順序

```text
SKILL → WORKFLOW_POLICY → CONCURRENCY_POLICY → MODEL_ROUTING_POLICY
      → MODEL_REGISTRY → RESOURCE_AWARE_ROUTING → OFFICIAL_COMMANDS
      → Current Project Handoff
```

同一規則只有一個 owner。Markdown policy 是 normative；
`scripts/validate-policy-pack.mjs` 只是 conformance checker，衝突時修程式。

## 角色切分

```text
大腦（可能是網頁版對話，無檔案系統）
        ↓  純文字：分類、role、slot、minimum_tier、concurrency、gate
Orca Operational Router（有檔案系統）
        ↓  讀 registry、套 overlay、選 candidate、組 dispatch command
Worker
        ↓  TASK_RESULT：完整技術輸出
Independent Review
        ↓
Orca Operational Router（整合 repo state、diff、tests、review findings）
        ↓  STRATEGIC_RETURN：compact decision delta，由人複製貼回
Strategic Router / Human Gate
```

回程刻意收斂：完整 evidence 留在 Git 與 review artifact，
[`templates/STRATEGIC_RETURN_TEMPLATE.md`](templates/STRATEGIC_RETURN_TEMPLATE.md)
只回傳足以做下一個決策的 delta，並以 repo / path / commit SHA 指向原文。

**Strategic router MUST NOT DEPEND ON direct filesystem access, local registry
visibility, or live quota visibility.** 因此它指定**能力需求**，不指名模型。

路由六階段：

```text
classify -> slot -> overlay -> candidate -> contract -> dispatch
```

能力分成三個 stage（`0.5` 起），在 `capability_tier` 之上、向後相容：
`STAGE_1_DEFAULT`（Luna / Gemini 4 Hydrogen low（`AUTO_GEMINI`），大多數日常工作）、
`STAGE_2_ADVANCED`（Sol low 優先，再來 Sonnet 5.5 / Gemini 4 Hydrogen high，正常的 escalation tier）、
`STAGE_3_FLAGSHIP`（Sol / Opus 5.5 / Gemini 4 Neon，罕見；Gemini 4 Argon 0.12 起停用）。**risk、production 相關性、測試數量
都不會提高 stage**——只有 capability difficulty 會。

`MODEL_REGISTRY.yaml` 是 **user-authoritative 配置**（`0.6` 起）：`enabled: true`
的候選就是 routing eligible，AI 不因 benchmark / smoke-case / `evidence_status`
自行取消它。AI 只能在**真正 execution impossibility** 時拒絕。Human 在 current
instruction 明確指名的模型有最高 precedence。stage admission、human override、
autonomous selection 與 reasoning-exact dispatch 的規則見
[`policies/MODEL_ROUTING_POLICY.md`](policies/MODEL_ROUTING_POLICY.md)。

## 五個端到端範例

### A. 規格清楚的局部實作

分類 `risk=low, complexity=low, context_size=small, ambiguity=low,
change_intensity=localized, verification_need=standard`
→ slot `DEFAULT_IMPLEMENTER`，`minimum_tier: DEFAULT`
→ overlay 後依 registry 順序選第一個合格候選
→ contract 寫死 allowed changes 與驗收條件
→ dispatch 時明確傳 `--sandbox workspace-write`
→ reviewer 直接看 `git diff` 與測試輸出。

### B. auth / 架構變更（必經 human gate）

分類 `risk=critical, ambiguity=high, change_intensity=structural,
verification_need=independent`
→ ambiguity/structural 是 Stage 2 訊號 → slot `DEEP_REASONER`
（`STAGE_2_ADVANCED`，`minimum_tier: STRONG`）
→ **quota 緊張不能降低這個門檻**
→ auth/RBAC/RLS 屬於不可繞過的 **human gate**，先回人決策
（human gate 是 risk 觸發的，不因此把 stage 拉到 Stage 3）
→ reviewer 的 provider 與 model family 都必須與 implementer 不同；
找不到 disjoint 候選就回 `BLOCKED`。

### C. 完全讀不到 quota

所有 provider 的 state 都是 `UNKNOWN`
→ **不估算、不假設充足也不假設不足**
→ 完全依能力門檻與 registry 順序選擇
→ contract 的 `RESOURCE_STATUS` 記 `UNKNOWN`，不填假數字。

`UNKNOWN` 既不被懲罰也不被獎勵——否則系統會獎勵「不去查」或「亂猜」。

### D. 先看長期預算，再決定要不要趁短窗 reset 前用掉

Quota window 分兩種角色：**BURST**（5h、hourly）管利用率，
**BUDGET**（weekly、monthly）管稀缺。

Codex 五小時窗剩八成、兩小時後 reset——單看這一項是最強的「趁現在用掉」訊號。
但它的週預算只剩 8%、還要撐五天
→ `conservation_pressure: CRITICAL`，**保留 Codex**，工作交給預算健康的候選。

同樣的五小時窗，週預算剩 75% 時
→ 那八成才是真正的免費容量，burst opportunity 可以生效。

`short-window opportunity MUST NOT override long-horizon scarcity`

排序固定為 **scarcity first, utilization second**，兩者都排在能力、安全、
disjointness、resource state 之後，且只能在**同一 band、同一 state** 內重排。
BUDGET 讀不到時兩邊都不動——不當 healthy，也不當 scarce。
沒有可信讀數時，選擇結果與這兩層不存在時完全相同。
記錄只寫 `CRITICAL` / `NEAR` 這類標籤，**不寫 quota 數值**。

### E. Human 提出新 task，router 卻續跑舊的 continuation chain

Human 已明確要求新的 read-only discovery task，Operational Router 卻誤續跑了
舊的 implementation continuation——worker 與 reviewer 都正確執行了各自收到的
（舊）contract，問題出在 router 續跑前沒有比對 human intent。

```text
A continuation is valid only against the same still-current human intent
and permission scope.
```

→ resume / `MAX_TURNS_REACHED` 續跑 / retry / reviewer continuation / parked
terminal 重用之前，一律先跑 continuation eligibility check
→ 比對 objective、permission ceiling（含 production/network/database）、
baseline、expected output 是否 materially changed
→ objective 從 implementation 變成 read-only discovery：**changed**
→ `CONTINUATION_REJECTED_STALE`，不得自動 resume，開新 task contract
→ 這是 lifecycle outcome，不是 `PERMISSION_BLOCKED` 或
`ROUTING_UNAVAILABLE`，也不計入 `failed_repair_count`。

`latest explicit human instruction` 永遠贏過 `stale NEXT_GATE` 或 cached
continuation state；下層只能補空缺，不能覆寫上層已指定的欄位。

## 停止條件

`BLOCKED` 必須附 reason code：`CONFIG_INVALID`、`ROUTING_UNAVAILABLE`、
`POLICY_BLOCKED`、`RESOURCE_BLOCKED`、`PERMISSION_BLOCKED`。

不得為了繞過阻塞而降低 `minimum_tier`、放棄 independent review 的 disjointness、
或提高權限。

**慢不是阻塞。** 輪詢逾時、總執行時間長、terminal 安靜、還沒給結論、
`Reached max turns`——都不是 `BLOCKED`：

```text
poll timeout != task timeout
total runtime != stall duration
slow != blocked
```

只有「session 仍活著且距上次可觀察進展超過 stall threshold」才進 stall 處理，
而 stall 處理買到的是一次檢查，不是判決。turn budget 用盡走 bounded continuation，
不算一次失敗的 repair。到達 hard ceiling 而 worker 仍在跑時交人決定，不自動 FAIL。

同樣地，`sandbox: read-only` **不等於**不准執行任何命令：`filesystem read`、
`command execution` 與 `filesystem write` 是三種能力。Reviewer 要能跑
`git diff`、`rg`、`cat` 才做得了獨立複核；它不能做的是寫入、commit、push、
動 database 與碰 production。人核准一條唯讀命令**不會提高 permission ceiling**。

兩者的完整語意見 [`policies/WORKFLOW_POLICY.md`](policies/WORKFLOW_POLICY.md) 的
Execution lifecycle semantics 與 Permission ceiling 的能力分解。

## 隱私與安全邊界

這個 repository 不存放 project secrets、個人資料、客戶資料、credential、
原始 quota payload 或 provider conversation ID。

`npm run validate` 會掃描所有可發布檔案，只輸出 path、行號與 pattern 名稱，
**永不回顯命中內容**。

Git history 本身是公開產物：commit message 不放 private AI session URL、
本機 harness 或 session identifier、provider conversation ID。詳見
[`policies/WORKFLOW_POLICY.md`](policies/WORKFLOW_POLICY.md) 的
public repository commit policy。

## 貢獻規則

- **模型 mapping 變更只改 [`policies/MODEL_REGISTRY.yaml`](policies/MODEL_REGISTRY.yaml)**，
  並附一份 [`templates/REGISTRY_DECISION_NOTE_TEMPLATE.md`](templates/REGISTRY_DECISION_NOTE_TEMPLATE.md)。
  單一 benchmark 結果不足以升降 stable mapping。
- 命令變更必須以官方文件與本機 `--help` 重新驗證，記入
  [`references/SOURCE_NOTES.md`](references/SOURCE_NOTES.md)。
- 證據等級與其限制記在 [`references/MODEL_EVIDENCE.md`](references/MODEL_EVIDENCE.md)。
- 送出前 `npm test` 與 `npm run validate` 都要 exit 0。

## 檔案索引

| 路徑 | 責任 |
|---|---|
| `skills/orca-multi-agent-dev/SKILL.md` | agent 入口 |
| `policies/WORKFLOW_POLICY.md` | 角色、precedence、lifecycle、gate、權限、commit policy |
| `policies/CONCURRENCY_POLICY.md` | concurrency mode 與啟用條件 |
| `policies/MODEL_ROUTING_POLICY.md` | 分類、slot、candidate 演算法、escalation |
| `policies/MODEL_REGISTRY.yaml` | ordered candidates 與能力標籤 |
| `policies/RESOURCE_AWARE_ROUTING.md` | resource state、freshness、reset-aware refresh、provider-native probe 取得、候選重排 |
| `references/OFFICIAL_COMMANDS.md` | 已驗證的 CLI 命令 |
| `references/RESOURCE_PROBES.md` | 已驗證的 provider-native `/status` / `/usage` probe 方式與 blocker |
| `references/SOURCE_NOTES.md` | 查核方式與日期 |
| `references/MODEL_EVIDENCE.md` | 外部證據及其限制 |
| `templates/` | contract、strategic return、handoff、session、benchmark、decision note |
| `runtime/RESOURCE_STATE.example.json` | 安全的 resource snapshot 範例 |
| `scripts/validate-policy-pack.mjs` | conformance checker |
| `tests/` | 政策一致性測試、routing cases、execution cases 與 continuation cases |
| `docs/superpowers/` | 刻意公開的設計規格與實作計畫 |
| `experiments/` | optional、non-authoritative |
