# Provider-Native Resource Probes

Verified against the authoring host on **2026-09-02** (baseline commit
`587d29b`); Antigravity non-interactive `/usage` and the `orca account list`
distinction corrected **2026-09-04** on human-observed evidence. Re-verify
against your own installed CLIs and accounts before relying on any invocation
here — this file records what was *observed*, not a guarantee.

Normative rules (acquisition precedence, source trust, pre-dispatch flow,
UNKNOWN semantics, terminal hygiene) live in
[`../policies/RESOURCE_AWARE_ROUTING.md`](../policies/RESOURCE_AWARE_ROUTING.md),
*Resource acquisition* section. This file is the **verified invocation
reference** only. It is resource-interface qualification, not model-quality
benchmarking.

## Why this layer exists

Orca runtime / worker inventory does not expose normalized quota fields
(`orca status --json` reports app / runtime / capabilities, not rate-limit
state). Without this layer the router degrades straight to
`resource_state = UNKNOWN` even though each provider's own read-only CLI
command *does* expose current usage. `RESOURCE_AWARE_ROUTING.md` now requires a
supported provider-native probe to be attempted before falling to UNKNOWN.

## Acquisition precedence (summary)

```
1. ORCA_RUNTIME              structured trusted runtime data (not available today)
2. PROVIDER_NATIVE_PROBE     this file
3. USER_STATEMENT            fresh human-supplied facts
4. UNKNOWN                   neutral, never a block
```

`ORCA_RUNTIME` here means *normalized rate-limit numbers* exposed as read-only
JSON — which Orca does not have yet. It is **not** `orca account list`: that
command reports whether Orca can currently see / launch a provider integration
(integration visibility), never a quota figure. For quota facts, a successful
provider-native probe outranks Orca aggregate / account visibility, and an
`orca account list` "unavailable" must never be read as a spent quota — see
`RESOURCE_AWARE_ROUTING.md`, *Provider-native quota probe precedence*. Track
`provider_resource_state` and `orca_integration_state` as two separate axes.

## Driving an interactive TUI probe through Orca

The probe commands below are interactive slash commands, not flags. The
operational router drives them with Orca terminal control:

```bash
orca terminal create --worktree active --title "RESOURCE_PROBE <provider>" --command "<cli>" --json
orca terminal wait   --terminal <handle> --for tui-idle --timeout-ms 60000 --json
orca terminal send   --terminal <handle> --text "/status"  --json     # or /usage
orca terminal send   --terminal <handle> --enter --json
orca terminal read   --terminal <handle> --screen --json              # bounded read
orca terminal close  --terminal <handle> --tab --json                 # release (per lifecycle)
```

- On Git-Bash / MSYS shells prefix `orca terminal send` with
  `MSYS_NO_PATHCONV=1` (and `MSYS2_ARG_CONV_EXCL='*'`), or `/status` is
  rewritten to a Windows path before Orca receives it.
- `orca terminal close --terminal <handle> --tab` (verified on `orca 1.4.194`)
  closes one probe tab without touching other terminals. A `RESOURCE_PROBE`
  terminal is read-only and observational — never a worker, reviewer or
  continuation.
- Prefer reusing an existing healthy provider terminal only when its provider
  identity is known, it is not an ACTIVE task, and sending `/status` or
  `/usage` cannot alter that task's TUI state. Otherwise create a dedicated
  short-lived probe terminal.

## Codex

- **Executable:** `codex` (`codex-cli 0.151.0`). On PATH: yes.
- **Session:** authenticated (Plus tier) — no login prompt.
- **Command:** `/status` (interactive).
- **Probe result 2026-09-02:** `PROBE_OK`.
- **Quota fields observed:** both windows, each with a percentage bar and a
  reset time:
  - `5h limit: [....] 90% left (resets 18:38)`  → BURST, `remaining_ratio`
    parseable, `reset_at` parseable (local time).
  - `Weekly limit: [....] 37% left (resets 10:39 on 7 Sep)` → BUDGET,
    `remaining_ratio` + `reset_at` parseable.
  - Also prints model, permissions, account tier, session id.
- **Blocker:** none. `codex exec` (non-interactive) output does not include
  rate-limit info, so the interactive `/status` path is the probe.

## Claude

- **Executable:** `claude` (`Claude Code 2.1.258`). On PATH: yes.
- **Session:** authenticated (Claude Pro) — no login prompt.
- **Command:** `/usage` (interactive). `--help` shows no non-interactive
  `usage` subcommand.
- **Probe result 2026-09-02:** `PROBE_OK` with a confidence caveat.
- **Quota fields observed:**
  - `Current session  [....] 42% used  Resets 1:49pm (Asia/Taipei)` → BURST
    (5h rolling), `used`/`remaining_ratio` + `reset_at` parseable.
  - `Current week (all models)  [.] 5% used  Resets Sep 3, 3:59am (Asia/Taipei)`
    → BUDGET, parseable.
  - The panel states the numbers are *"approximate, based on local sessions on
    this machine — does not include other devices or claude.ai"*. Record this
    as `remaining_confidence: MEDIUM`, not HIGH.
- **Blocker:** none for the interactive path; the machine-local approximation
  caveat lowers confidence.

## Antigravity (Gemini family — the live path)

- **Executable:** `agy` (`Antigravity CLI 1.1.24`) at
  `~/AppData/Local/agy/bin/agy`. On PATH after adding that dir.
- **Session:** authenticated (Google AI Pro) — no login prompt.
- **Command:** `/usage` (interactive).
- **Probe result:** `PROBE_OK`. Ratios always parseable; reset timing is
  emitted as a **relative refresh duration** on windows that are being
  consumed.
- **Quota fields observed:** two independently-limited pools, each with a
  weekly (BUDGET) and a 5-hour (BURST) limit shown as a *remaining*
  percentage. Pool → `resource_state_key`:
  - `GEMINI MODELS` (Gemini Flash, Gemini Pro; on 2026-11-19 agy 1.5.11
    lists Gemini 4 Neon, Gemini 4 Hydrogen, Orchestrator (Neon) and Gemini
    3.8 Flash) → `antigravity.gemini`
  - `CLAUDE AND GPT MODELS` (Claude Opus, Claude Sonnet, GPT-OSS) →
    `antigravity.non_gemini`
  - `Gemini 4 Argon` (added 2026-10-19) → `antigravity.argon`. On Google AI Pro
    this is a **weekly-only** bucket (`gemini-argon-wtu-weekly`, no 5-hour
    window), separate from `GEMINI MODELS`; `agy` says Ultra folds a larger
    Argon quota into the main Gemini bucket instead. Normalize it as a single
    BUDGET window with no BURST window. Pool mapping lives in the registry's
    `runtime_adapters.antigravity.model_resource_pools`.
- **Run `/usage` from PowerShell, or with `MSYS_NO_PATHCONV=1` in Git Bash.**
  2026-10-19: Git Bash rewrote `/usage` into `C:/Program Files/Git/usage`, so
  `agy --print` treated it as an ordinary prompt and spent a real agent turn.
  The JSON form `agy --print "/usage" --output-format json` returns
  `command.data.groups[].buckets[].remaining_fraction` and `reset_time`.
- **Reset timing (corrected 2026-09-02 on human-observed evidence).** The
  earlier note that Antigravity exposes no reset timing was wrong. A window
  that has been consumed prints a relative countdown:

  ```text
  Weekly Limit Remaining
  98.81%
  99% remaining · Refreshes in 160h 46m
  ```

  Normalize:

  - `remaining_ratio` — from the numeric percentage (`98.81%` → `0.9881`).
  - `reset_in` — the parsed provider duration (`160h 46m`).
  - `reset_at` — `checked_at + reset_in`.
  - `reset_at_source` — `RELATIVE_PROVIDER_DURATION` (do **not** claim the
    provider emitted an absolute timestamp).

  A window with a visible refresh duration therefore **does** feed
  `conservation_pressure`, `budget_expiry_opportunity` and `reset_proximity`
  once `reset_at` is derived.

- **A window with no countdown.** A 5-hour window at full quota prints:

  ```text
  Five Hour Limit Remaining
  100.00%
  Quota available
  ```

  Normalize: `remaining_ratio = 1.0`, `availability = AVAILABLE`,
  `reset_at = null` (UNKNOWN). **Do not infer a reset time.** The window may
  still participate on its observed ratio, but every reset-dependent signal
  (`stranded_capacity_risk`, `reset_proximity`) stays `UNKNOWN` for it.

  This is recorded as *observed behaviour only*: a fully available Five Hour
  window may omit refresh timing. It is **not** encoded as a hard rule that
  Antigravity hides reset time whenever usage is 0%. If a later probe sees a
  countdown on the Five Hour window, parse it with the same relative-duration
  logic.

- **Relative-duration parsing — conservative.** Support `<h>h <m>m`; `<h>h`
  alone and `<m>m` alone when clearly parseable. Anything else (unparseable
  wording, negative, non-numeric) → `reset_at` UNKNOWN. Never invent a reset
  time. Executable form: `parseRelativeDuration()` / `relativeResetAt()` in
  `scripts/validate-policy-pack.mjs`.
- **Non-interactive `/usage` (corrected 2026-09-04 on human-observed
  evidence).** A live Router check ran
  `agy --print "/usage" --output-format json --print-timeout 30s` and got valid
  provider-native quota back (Gemini weekly + 5h and Claude/GPT pool weekly + 5h
  all 100% remaining). So `agy --print "/usage" --output-format json
  --print-timeout <duration>` (or the installed-version equivalent) **is** a
  usable headless quota probe — the earlier "headless mode cannot read
  `/usage`" note was too broad. The `command`-permission fail-close
  (*"a tool required the 'command' permission that headless mode cannot prompt
  for"*) still applies to headless dispatch that needs file/command tools
  (reviewer, repo discovery) — it does **not** block the `/usage` slash command
  itself. Prefer the `--print "/usage" --output-format json` probe; keep the
  `orca terminal` interactive path as a fallback. A headless run that *does*
  hit the permission wall is still `PROBE_PERMISSION_BLOCKED` → fall through.
- **`orca account list` is not a quota source.** It reports Orca's integration
  visibility for the Antigravity account, not `agy`'s quota. A live check saw
  `orca account list --json` report Antigravity **unavailable** while
  `agy --print "/usage"` reported every window at 100%. Correct reading:
  `provider_resource_state = AVAILABLE`, `orca_integration_state = UNAVAILABLE`
  — a valid combination, not a contradiction. `agy models` is a third,
  separate thing: model catalog / `AUTO_GEMINI` resolver evidence, never quota.

## Gemini (standalone `gemini` CLI)

- **Executable:** `gemini` (`0.58.0`) at `~/AppData/Roaming/npm/gemini`. On
  PATH: yes.
- **Session:** **not usable.** Launching it and sending `/usage` returns
  *"This client is no longer supported for Gemini Code Assist for individuals.
  To continue using Gemini, please migrate to the Antigravity suite of
  products"*, then an auth picker whose sign-in fails.
- **Probe result 2026-09-02:** `PROBE_SESSION_UNAVAILABLE` (the client is
  deprecated; treat as `PROBE_AUTH_REQUIRED` if a future version prompts for a
  working login).
- **Use `agy` instead** for the Gemini-family pools.

## Probe outcome vocabulary

`PROBE_OK`, `PROBE_AUTH_REQUIRED`, `PROBE_CLI_MISSING`,
`PROBE_SESSION_UNAVAILABLE`, `PROBE_PERMISSION_BLOCKED`, `PROBE_PARSE_FAILED`,
`PROBE_DATA_UNAVAILABLE`, `PROBE_TIMEOUT`, `PROBE_IDENTITY_UNCERTAIN`.

Only `PROBE_OK` (with a fresh, trust-valid, identity-verified entry) yields a
usable `PROVIDER_NATIVE_PROBE` reading. Every other outcome falls through to
the next acquisition tier. None of them disables a model, marks it
unqualified, mutates `MODEL_REGISTRY.yaml`, or increments
`failed_repair_count`.

## Quota-generation metadata (for PACE / trajectory)

`RESOURCE_AWARE_ROUTING.md`'s *Long-horizon pace / trajectory* signal needs to
know whether two readings belong to the same quota generation. **No probe
verified here exposes that directly:**

| Provider | reset evidence | generation id / start |
|---|---|---|
| Codex `/status` | absolute (`resets 10:39 on 7 Sep`) | none |
| Claude `/usage` | absolute (`Resets Sep 3, 3:59am`) | none |
| Antigravity `agy --print "/usage"` | **relative** (`Refreshes in 160h 46m`), normalized to `reset_at` with `reset_at_source: RELATIVE_PROVIDER_DURATION` | none |

So `pace_confidence: HIGH` (explicit provider generation metadata) is currently
**`OUTSIDE_REPOSITORY`** — unreachable until a provider or a runtime adapter
supplies it. The reachable path is `pace_confidence: MEDIUM` from a series of
consistent same-generation observations, which requires the optional local
telemetry layer (a single live `RESOURCE_STATE` snapshot never yields a pace
reading). A window with `reset_at_source: RELATIVE_PROVIDER_DURATION` is
compared by *implied remaining duration shrinking in step with elapsed time*,
not by a constant `reset_at`.

**Adapter contract.** A runtime that can persist observations should hand the
router, per `resource_state_key`, an optional `pace_observations` array of:

```yaml
- checked_at:            # ISO timestamp, required
  remaining_ratio:       # 0..1, required
  reset_at:              # ISO timestamp, or null
  reset_at_source:       # RELATIVE_PROVIDER_DURATION | absolute | null
  remaining_confidence:  # HIGH | MEDIUM | LOW | UNKNOWN, optional
  generation_id:         # opaque, optional - only a provider/runtime may set it
```

The router never fabricates this series and never derives
`window_start = reset_at - 7d`.

## Security

Probe output may contain an account email / name (Codex `/status` and `agy`
`/usage` both do). **Do not write PII or credentials into `RESOURCE_STATE`.**
Persist only the normalized windows and an opaque `resource_state_key` /
account selector. Do not persist the raw `/status` or `/usage` transcript;
bounded transient inspection during parsing is fine.
