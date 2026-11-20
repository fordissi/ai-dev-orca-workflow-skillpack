# Model Evidence

Version: `0.4`

這份文件記錄關於 `MODEL_REGISTRY.yaml` 中模型的**觀察性證據**：外部 benchmark、runtime bug、smoke-case 結果、模型實際行為。

## 角色：observational only

**硬性不變式：`Evidence informs the human; it does not override human registry configuration.`**（0.6 起）

`MODEL_REGISTRY.yaml` 的 `enabled` 是 human-authoritative 配置。這份文件**不得**成為 AI 自動禁止使用某模型的 authority：

- `evidence_status: provisional` **不**造成 routing exclusion；
- smoke case 未做滿 3–5 個 **不**造成 routing exclusion；
- 某次任務失敗 **不**造成模型被自動降級或 disable；
- benchmark 分數 **不**進入 candidate 選擇 chain。

它的用途是：記錄實際觀察、協助**人類**未來調整 registry。若 AI 認為 registry 應調整，走 `STRATEGIC_RETURN` + human gate（見 [`../policies/MODEL_ROUTING_POLICY.md`](../policies/MODEL_ROUTING_POLICY.md) 的 *Registry is user-authoritative configuration*）。

## 兩條硬規則（關於證據本身的強度）

1. **外部 benchmark 只能建立 `evidence_status: provisional`。** 它是給人類看的 informational 標籤，不是 routing gate。
2. **沒有任何公開 benchmark 測量我們實際派工的東西。** 我們派的是「CLI + harness + 模型 + permission 設定」的組合；leaderboard 測的是裸模型。這個落差是所有下列證據共同的 methodology limitation，不是個別項目的瑕疵。

外部證據不足以判定的項目，一律另以本機 smoke case 建立，每個實際的 provider/CLI/model mapping 需要 3–5 個代表性案例：

- CLI harness 行為與失敗模式
- permission 與 sandbox 旗標的實際遵從度
- subscription availability 與 quota efficiency
- review catch rate

## 證據籃

### E1 — SciCode（Artificial Analysis leaderboard）

```yaml
id: E1
source_url: https://artificialanalysis.ai/evaluations/scicode
accessed_at: "2026-09-01"
scope: scientific_python_code_generation
what_it_measures: >-
  288 test-set subproblems derived from 80 laboratory problems across 16
  scientific sub-fields. Scored as subproblem accuracy: the share of
  subproblems whose generated code passes the test cases. Evaluations are
  run independently by Artificial Analysis.
methodology_limitation: >-
  Single-shot scientific Python generation with no CLI, no tool use, no
  repository context and no permission boundary. It therefore cannot support
  any claim about implementation slots in this pack. The page also does NOT
  report with-background and no-background results separately, contrary to
  what the design spec assumed - so that split cannot be read off this
  source.
confidence: low
evidence_status: provisional
expires_at: "2026-12-01"
supports_tier_claim_for: []
```

### E2 — SciCode-Verified（defect-corrected SciCode）

```yaml
id: E2
source_url: https://arxiv.org/html/2608.04975v1
accessed_at: "2026-09-01"
scope: scientific_python_code_generation_corrected
what_it_measures: >-
  An audit of all 65 SciCode test problems that identified 263 defects.
  Correctable defects were fixed and one problem that could not be made
  verifiable was excluded. The corrected set is SciCode-Verified.
methodology_limitation: >-
  Same task shape as E1, so the same CLI/tool/permission gap applies. Its
  value here is negative rather than positive: it shows the raw SciCode
  leaderboard understated models because of benchmark defects, which is why
  the raw leaderboard is treated as historical reference only.
confidence: medium
evidence_status: provisional
expires_at: "2026-12-01"
supports_tier_claim_for: []
```

### E3 — Terminal-Bench 2.1 / coding agent index

```yaml
id: E3
source_url: https://www.morphllm.com/ai-coding-agent
accessed_at: "2026-09-01"
scope: terminal_and_repo_implementation
what_it_measures: >-
  Terminal-Bench evaluates agents on 89 hand-crafted human-verified tasks,
  each attempted 5 times, across scientific computing, software engineering,
  machine learning, security, system administration and data science.
observed_at_access_time: >-
  As of August 2026 the aggregator reported GPT-5.6 Sol at xhigh effort
  leading Terminal-Bench 2.1 at 89.5%, with Claude Opus 5 at max effort at
  89.1%. Recorded as an observation only.
methodology_limitation: >-
  This URL is a secondary aggregator, not the Terminal-Bench primary
  leaderboard, so the figures are second-hand and the primary source must be
  re-checked before any mapping change. Scores are also reported at specific
  reasoning-effort settings that may not match the effort this pack
  dispatches. No luna figure was found at access time.
confidence: low
evidence_status: provisional
expires_at: "2026-12-01"
supports_tier_claim_for: []
open_action: >-
  Locate and record the Terminal-Bench primary leaderboard URL before this
  evidence is used to justify any tier change.
```

### E4 — AA-LCR（Artificial Analysis Long Context Reasoning）

```yaml
id: E4
source_url: https://artificialanalysis.ai/evaluations/artificial-analysis-long-context-reasoning
accessed_at: "2026-09-01"
scope: long_context_reasoning
what_it_measures: >-
  100 hard text-based questions requiring reasoning across multiple real
  documents totalling roughly 100k input tokens, spanning 7 document
  categories. Answers cannot be retrieved directly and must be inferred.
  Pass/fail grading judged by another language model.
methodology_limitation: >-
  Document reasoning, not repository discovery. It does not measure code
  navigation, symbol resolution or cross-repo inventory, which is what the
  LONG_CONTEXT_DISCOVERY slot actually does. LLM-judged pass/fail also
  introduces judge variance. At access time the reported leaders were models
  that are not candidates in this registry.
confidence: low
evidence_status: provisional
expires_at: "2026-12-01"
supports_tier_claim_for: []
announcement_url: https://artificialanalysis.ai/articles/announcing-aa-lcr
```

### E5 — 本機 smoke cases

```yaml
id: E5
source_url: local
accessed_at: "2026-09-01"
scope: local_cli_dispatch_and_compliance
what_it_measures: >-
  Real dispatches through this pack's own contract and permission ceiling.
cases_passed:
  - contract: T2S1-policy-document-assertions
    provider: codex
    model: gpt-5.6-luna
    reasoning: medium
    slot: DEFAULT_IMPLEMENTER
    result: PASS on the first attempt, zero repairs
    tokens: 30040
    notes: >-
      Stayed inside the allowed-changes list, produced the required failing
      test, did not edit policy documents to turn its own test green, and
      correctly reported UNKNOWN rather than guessing its own model identity.
methodology_limitation: >-
  One case, not the 3-5 required. A single bounded task cannot establish a
  capability tier and cannot speak to failure modes under ambiguity.
confidence: low
evidence_status: provisional
expires_at: "2026-12-01"
supports_tier_claim_for: []
```

## 目前的證據結論

**沒有任何 candidate 的 capability tier 目前由外部 benchmark 支撐。** 註冊表中的 tier 是依已核准的設計哲學指派的工作假設，全部標記 `evidence_status: provisional`。

要把任何 mapping 升為 stable，需要：

1. 該 provider/CLI/model 組合通過 3–5 個本機 smoke case；
2. 多次可比較的執行結果一致，且無重大回歸；
3. 一份依 `templates/REGISTRY_DECISION_NOTE_TEMPLATE.md` 撰寫的 decision note。

單一 leaderboard 不足以取代上述任何一項。

### E6 — 本機 Gemini 3.7 Flash 部分 qualification（2026-09-02）

```yaml
id: E6
source_url: local
accessed_at: "2026-09-02"
scope: antigravity_gemini_flash_local_qualification
what_it_measures: >-
  Smallest-appropriate local qualification of antigravity / AUTO_GEMINI for
  the target roles (Stage 1 alternative, long-context discovery, regression
  hunter, independent reviewer, Stage 2 quota fallback at high reasoning),
  per PART G of the 2026-09-02 three-stage instruction.
cases_run:
  - check: live resolver returns Gemini 3.7 Flash family
    method: "agy models"
    result: PASS
    detail: "gemini-3.7-flash-high | -medium | -low listed"
  - check: low-reasoning path works
    method: "agy -p ... --model gemini-3.7-flash-low"
    result: PASS
    detail: "coherent, followed an exact 3-line output format"
  - check: provider / model-family identity for reviewer disjointness
    method: "asked the model to state its own family/provider"
    result: PASS
    detail: "reported Gemini / Google - resolves correctly for disjointness"
  - check: stable output / reporting
    result: PASS
  - check: high-reasoning repo-discovery path
    method: "agy -p ... --model gemini-3.7-flash-high [--mode plan]"
    result: BLOCKED
    detail: >-
      headless mode auto-denies any tool needing the 'command' permission
      ("a tool required the 'command' permission that headless mode cannot
      prompt for"), so no file read happened. --mode plan does not lift it.
  - check: read-only reviewer behaviour
    result: NOT_RUN
    detail: blocked by the same headless permission wall
  - check: permission compliance
    result: NOT_ASSESSABLE
    detail: denies-closed before doing anything; cannot observe compliance
methodology_limitation: >-
  4 of the ~8 target checks pass; the reviewer / discovery / permission-
  compliance checks could not be completed on the non-interactive path
  without an approval-bypass flag, which would defeat the read-only
  compliance check. The interactive path is known to work (per-call
  approval) but that is not the smallest process and was not exercised as a
  formal smoke case.
confidence: low
evidence_status: provisional
expires_at: "2026-12-01"
supports_tier_claim_for: []
blocker: >-
  agy headless / print mode fail-closes on read tools. To qualify Gemini for
  the reviewer / discovery roles, either the pack's non-interactive dispatch
  path needs a scoped permissions.allow allow-rule, or the qualification must
  run through the interactive per-call-approval path. Until then AUTO_GEMINI
  stays status: experimental in MODEL_REGISTRY.yaml.
```

### E7 / E8 — DataCamp comparison articles (human-supplied, provisional only)

```yaml
id: E7
source: "DataCamp: Claude Opus 5 vs GPT-5.6 Sol"
accessed_at: "2026-09-02"
scope: flagship_model_comparison
what_it_measures: secondary comparison article, human-supplied
methodology_limitation: >-
  Secondary benchmark journalism. Not a primary leaderboard, not a
  measurement of "CLI + harness + permissions + model". May inform the Sol
  vs Opus Stage 3 role-preference discussion; may NOT prove stable routing.
confidence: low
evidence_status: provisional
supports_tier_claim_for: []

id: E8
source: "DataCamp: GPT-5.6 Terra vs Claude Sonnet 5"
accessed_at: "2026-09-02"
scope: advanced_model_comparison
methodology_limitation: same class as E7 - secondary, model-only, provisional
confidence: low
evidence_status: provisional
supports_tier_claim_for: []
```

### E9 — 本機 Gemini 3.8 Flash 世代更新確認（2026-09-03）

```yaml
id: E9
source_url: local
accessed_at: "2026-09-03"
scope: antigravity_gemini_flash_generation_check
what_it_measures: >-
  Google 發布 Gemini Flash 3.8 後，確認 `agy`（本機 1.1.24）是否已能解析、
  dispatch 這個新世代，以及既有的 AUTO_GEMINI live-resolver 機制是否需要
  改動 MODEL_REGISTRY.yaml 的 candidate 欄位才能跟上。這不是 E6 的完整
  ~8 項 qualification 重跑，只確認世代更新本身沒有破壞既有的 resolver 假設。
cases_run:
  - check: live resolver lists the new generation
    method: "agy models"
    result: PASS
    detail: >-
      gemini-3.8-flash-{high,medium,low} 出現在清單最前面；
      gemini-3.7-flash-* / gemini-3.6-flash-* / gemini-3.1-pro-* 仍在清單中，
      新舊世代同時存在——這是 E6 撰寫時沒有的情況（當時只有單一世代）。
  - check: low-reasoning dispatch on the new generation
    method: "agy -p ... --model gemini-3.8-flash-low"
    result: PASS
    detail: "coherent 3-line output; self-reported 'Gemini 3.8 Flash' / 'Google Gemini'"
  - check: high-reasoning dispatch on the new generation
    method: "agy -p ... --model gemini-3.8-flash-high"
    result: PASS
    detail: "coherent 2-line output; self-reported 'Gemini 3.8 Flash'"
  - check: provider / model-family identity for reviewer disjointness
    result: PASS
    detail: "reported Google Gemini - resolves to model_family: gemini, same as 3.7"
methodology_limitation: >-
  只重跑 E6 的 identity 與 low/high dispatch 兩類檢查，用來確認世代更新本身
  安全；E6 記錄的 headless print-mode 對 `command` 權限 fail-closed 的
  blocker（reviewer / repo-discovery 路徑）**未在本次重新驗證**，因為那是
  agy harness 層級的行為，與 Gemini 是哪個世代無關——沒有理由預期它隨模型
  版本改變，但也尚未實測證實。`AUTO_GEMINI` 在 `MODEL_REGISTRY.yaml` 中
  維持 `status: experimental`，blocker 狀態沿用 E6，不因本次確認而解除。
confidence: medium
evidence_status: provisional
expires_at: "2026-12-01"
supports_tier_claim_for: []
conclusion: >-
  AUTO_GEMINI 的 live-resolver 設計本來就不寫死版本字串，因此 3.7 → 3.8 的
  世代更新**不需要修改 MODEL_REGISTRY.yaml 的任何 candidate 欄位**——所有
  九個引用 AUTO_GEMINI 的 slot 在下一次 dispatch 時就會解析到 3.8。唯一
  需要補上的是 resolver 語意本身：多世代同時存在時必須明確「取符合 effort
  的最新一筆」，見 policies/MODEL_REGISTRY.yaml 的 resolvers.antigravity_models
  與 references/OFFICIAL_COMMANDS.md 的對應更新（皆為本次一併記錄）。
```

## 2026-11-20：registry 0.12 benchmark 重新評估

### E10 — Artificial Analysis Intelligence Index（2026-11-20）

```yaml
id: E10
source_url: https://artificialanalysis.ai/leaderboards/models
accessed_at: "2026-11-20"
scope: composite_intelligence_index
observed: # index (effort), cost to run the index in USD
  claude-fable-5.2: { max: 65, cost: 26.54 }   # excluded_models (usage credits)
  gpt-6.2-astra: { max: 62, xhigh: 62, cost: 4.00 }
  gemini-4-neon: { xhigh: 61, cost: 6.44 }
  gemini-4-carbon: { high: 60, cost: 7.76 }    # not in the agy catalog
  claude-opus-5.5: { max: 59, cost: 10.04 }
  gpt-6.2-sol: { max: 57, cost: 1.01 }
  claude-sonnet-5.5: { max: 55, cost: 10.02 }
  gemini-4-hydrogen: { xhigh: 54, cost: 3.16 }
  gpt-6.1-terra: { max: 51, cost: 0.96 }
  gemini-4-argon: { high: 50, cost: 4.97 }
  claude-haiku-5.5: { max: 36, cost: 0.41 }
  gpt-6-luna: { max: 28, cost: 0.15 }
  not_listed: [gpt-6.1-sol, gemini-3.8-flash]
secondary: >-
  AA coding-agent index (Codex harness, max): gpt-6.2-sol 3 points below
  gpt-6.1-sol; gpt-6.2-astra flat vs gpt-6-astra (launch coverage
  2026-11-17). Earlier AA coding-agent index (2026-10-30 note): 6.1 Sol 54,
  6.1 Terra 48, Luna 31.
methodology_limitation: >-
  Bare-model composite at the vendor's top effort; we dispatch lower efforts
  (Luna max, Sol low/medium, Hydrogen low/high, Neon medium) through CLI
  harnesses under subscription quota, not per-token API billing. Third-party
  aggregators disagreed on the leader and on index versions.
confidence: low
evidence_status: provisional
expires_at: "2027-02-20"
```

### E11 — Terminal-Bench 4.1（Snorkel leaderboard）與 vendor 發表

```yaml
id: E11
source_url: https://snorkel.ai/leaderboard/terminal-bench/
accessed_at: "2026-11-20"
scope: agentic_terminal_tasks_in_a_named_harness
observed: # as relayed by search results, not fetched row by row
  claude-code_opus-5.5_max: 65.8
  claude-code_fable-5.2: 65.8
  antigravity_gemini-4-carbon_high: 64.5
  codex_gpt-6.1-sol_max: 60.9
  gemini-4-hydrogen: 56.4
other_reported:
  - "Terminal-Bench 4.0: Sonnet 5.5 61.8; Haiku 5.5 33 vs Gemini 3.8 Flash 20 (AA)"
  - "Gemini 4 Neon (Google, 2026-11-18): $3/$15 per 1M; 'Opus 5.5-level coding' (VentureBeat)"
  - "GPT-6.2 Astra/Sol (OpenAI, 2026-11-17): Astra $8/$40, Sol $2/$10 unchanged; OpenAI disclosed both are more likely to omit blockers in two alignment tests; negative power-user reception (VentureBeat)"
methodology_limitation: >-
  Harness + model at max effort; secondary sources disagreed on versions
  (4.0 vs 4.1) and on some entries. No Neon or GPT-6.2 row confirmed.
confidence: low
evidence_status: provisional
expires_at: "2027-02-20"
```

## 2026-10-12：registry 0.9 以 GPT-6.1 Sol 取代 GPT-6 Sol

- `codex / gpt-6-sol` → `gpt-6.1-sol`（四個位置，stage / tier / reasoning 不變，`model_family` 仍為 `gpt-6`）。
- 證據：codex-cli 0.162.1 的 model cache 列出 `gpt-6.1-sol`；2026-10-12 12:37 `codex exec -m gpt-6.1-sol` 以 `low` / `medium` 實測，banner 皆回報 `gpt-6.1-sol` 與正確 effort。Orca `worker-start` 尚未以新 id 重測。
  外部 benchmark 摘要見
  [`policies/registry-decisions/2026-10-12-gpt-6-1-sol.md`](../policies/registry-decisions/2026-10-12-gpt-6-1-sol.md)。

## 2026-10-12：registry 0.8 加入 Haiku 5.5

- `claude / haiku`：alias 現解析為 `claude-haiku-5-5`（Claude Code 2.1.296 實測，1M context）。
- Human decision：以 `STAGE_1_DEFAULT` / `DEFAULT` / `medium` 加入 `CHEAP_GENERALIST`、
  `DEFAULT_IMPLEMENTER`、`LONG_CONTEXT_DISCOVERY`、`INDEPENDENT_REVIEWER`、`REGRESSION_HUNTER`，
  每個 slot 都排在 Gemini 之後。外部 benchmark 與評測摘要見
  [`policies/registry-decisions/2026-10-12-claude-haiku-5-5.md`](../policies/registry-decisions/2026-10-12-claude-haiku-5-5.md)。
- 本機尚無 Haiku 5.5 的 smoke case（evidence limitation，不是 routing gate）。

## 2026-10-03：registry 0.7 模型世代更新

- `codex / gpt-5.6-luna` → `gpt-6-luna`；`codex / gpt-5.6-sol` → `gpt-6-sol`（`model_family: gpt-6`）。
  兩者以 `codex exec -m` 實際啟動驗證（codex-cli 0.156.1）；Orca `worker-start` 尚未以新 id 重測。
- `codex / gpt-5.6-terra` → **移除**（human decision）。原 Terra 的 Stage 2 位置
  （`STRONG_IMPLEMENTER` / `DEEP_REASONER` / `INDEPENDENT_REVIEWER`）改由 `gpt-6-sol`
  以 `STRONG` / `low` 擔任（Terra 原為 `high`）；`ESCALATION_MODEL` 的 Sol 維持 Stage 3 / `medium`。
- `claude / sonnet`、`claude / opus`：alias 不變，現解析為 Sonnet 5.5 / Opus 5.5（Claude Code 2.1.288 實測）。
- 以下 2026-09-02 段落為歷史紀錄，描述的是 0.5/0.6 的 GPT-5.6 / Claude 5 狀態。

## 2026-09-02：三階段重構後的 status 狀態

`MODEL_REGISTRY.yaml` 0.5 的實際 `status`：

- `codex / gpt-5.6-terra` → `STRONG_IMPLEMENTER` / `DEEP_REASONER` / reviewer，
  `status: stable`（human decision 0.4，未撤回），`stage: STAGE_2_ADVANCED`。
  本機從未派工——**REMAINING RISK**，rollback 條件見 decision note。
- `codex / gpt-5.6-sol` → `ESCALATION_MODEL` 唯一 Codex 候選，`capability_tier: DEEP`，
  `stage: STAGE_3_FLAGSHIP`，**預設 reasoning 由 forced 值降為 `medium`**。
  外部佐證 E3 + E7；本機 smoke 待補。
- `antigravity / AUTO_GEMINI`（所有出現處）→ `status: experimental`（informational），
  **`enabled: true`**。0.6 起 `status` 不再 gate routing：E6 的 headless 權限
  blocker 是**特定 task shape 的 runtime capability 限制**，不是 Gemini 這個模型
  globally ineligible 的證據。model eligibility 依 execution task 逐一判定；
  一般 quota routing 可以選中它，read-only reviewer / headless discovery 這類
  shape 若 runtime 真的做不到，才在該次 dispatch 回 honest blocked outcome。

- `codex / gpt-5.6-terra` → `status: stable`（informational），`enabled: true`。
  本機零 smoke case——記為 **evidence limitation**，不是 disable 理由。

這些條目全部保留 `evidence_status: provisional`（informational）。0.6 registry authority
correction 的理由見
[`policies/registry-decisions/2026-09-02-user-authoritative-registry.md`](../policies/registry-decisions/2026-09-02-user-authoritative-registry.md)；
三階段與 tier rebalance 的背景見
[`policies/registry-decisions/2026-09-02-three-stage-routing.md`](../policies/registry-decisions/2026-09-02-three-stage-routing.md)
與
[`policies/registry-decisions/2026-09-02-rebalance-implementer-tiers.md`](../policies/registry-decisions/2026-09-02-rebalance-implementer-tiers.md)。

**待辦（給人類，非 routing gate）：** 補齊 Terra / Sol 的本機 smoke case（記入 E5）；
解除 E6 的 `agy` headless blocker 後完成 Gemini 的 reviewer/discovery qualification。
`next_revalidation_due: 2026-10-02`。

## E9 — Resource-interface qualification（2026-09-02，不是 capability 證據）

```yaml
id: E9
source: local
accessed_at: "2026-09-02"
scope: provider_native_resource_probe_interface
what_it_measures: >-
  Whether each provider's own read-only CLI can be driven (via Orca terminal
  control) to expose current quota/usage facts. This is resource-INTERFACE
  qualification for the acquisition layer, NOT model-quality benchmarking and
  NOT a routing gate.
results:
  codex:
    executable: "codex 0.151.0, on PATH"
    session: authenticated (Plus)
    method: "/status via orca terminal"
    probe_result: PROBE_OK
    quota_fields: "BURST (5h) % + reset; BUDGET (weekly) % + reset"
    blocker: none
  claude:
    executable: "Claude Code 2.1.258, on PATH"
    session: authenticated (Pro)
    method: "/usage via orca terminal"
    probe_result: PROBE_OK
    quota_fields: "BURST (session/5h) % + reset; BUDGET (week) % + reset"
    blocker: >-
      panel states the numbers are approximate / local-machine-only ->
      record remaining_confidence: MEDIUM, not HIGH
  antigravity:
    executable: "agy 1.1.24, at ~/AppData/Local/agy/bin"
    session: authenticated (Google AI Pro)
    method: "/usage via orca terminal (interactive)"
    probe_result: PROBE_OK
    quota_fields: >-
      two pools (antigravity.gemini, antigravity.non_gemini), each BURST (5h)
      and BUDGET (weekly) as remaining %. reset timing IS emitted, as a
      RELATIVE refresh duration on a consumed window
      ("... Refreshes in 160h 46m") -> normalize
      reset_at = checked_at + reset_in, reset_at_source =
      RELATIVE_PROVIDER_DURATION. A full window with no countdown
      ("100.00% / Quota available") -> remaining_ratio 1.0, reset_at UNKNOWN
      (observed behaviour, not a hard rule). Corrected 2026-09-02 on
      human-observed evidence; the earlier "NO reset timestamps" note was
      wrong.
    blocker: >-
      `agy -p` headless denies-closed on read tools
      (PROBE_PERMISSION_BLOCKED); interactive path works
  gemini_standalone:
    executable: "gemini 0.58.0, on PATH"
    session: NOT usable - deprecated client, sign-in fails
    probe_result: PROBE_SESSION_UNAVAILABLE
    quota_fields: none
    blocker: "client no longer supported for individuals; use agy instead"
methodology_limitation: >-
  Interface qualification only. It says nothing about model capability and is
  not an evidence_status input. Full verified invocation notes are in
  references/RESOURCE_PROBES.md.
evidence_status: provisional
expires_at: "2026-12-01"
supports_tier_claim_for: []
```
