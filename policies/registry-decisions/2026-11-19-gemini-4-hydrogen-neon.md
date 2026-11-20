# 2026-11-19 — Gemini 4 Hydrogen behind AUTO_GEMINI, Gemini 4 Neon in Stage 3 (registry 0.11)

Human decision (operator, 2026-11-19): apply the recommendations from the
same-day evaluation.

## Changes

| Item | Before (0.10) | After (0.11) |
|---|---|---|
| `AUTO_GEMINI` | newest `gemini-<n>-flash` (3.8 Flash) | `gemini-4-hydrogen` first (`runtime_adapters.antigravity.auto_gemini_models`), Flash as fallback |
| ESCALATION_MODEL | Sol, Opus, Argon | Sol, Opus, **`antigravity / gemini-4-neon / medium`**, Argon |
| Antigravity efforts | low, medium, high | low, medium, high, **xhigh** |
| `excluded_models` | — | Antigravity `gemini-pro-orchestrator-neon`, `gemini-pro-orchestrator-g1-pro`; Claude `fable` |

- Every `AUTO_GEMINI` candidate keeps its slot, stage and reasoning; only
  the model behind the placeholder changes. Pool stays `antigravity.gemini`.
- Neon is on `antigravity.gemini` (shared with Hydrogen and Flash). Argon
  keeps `antigravity.argon` and is fourth, so Stage 3 still has a Gemini
  flagship when the shared pool is RED.
- The resolver refuses an excluded model with `MODEL_UNAVAILABLE` and the
  validator reports any slot that lists one.
- The old Antigravity Claude 4.6 single-id notes are kept as history only.

## Evidence (2026-11-19, this host)

- `agy models` (agy 1.5.11): see `tests/fixtures/agy-models-2026-11-19.txt`.
  Gemini 4 Carbon is still absent.
- `agy -p --model gemini-4-hydrogen-low` and `gemini-4-neon-low`: both replied
  and self-reported "Gemini 4 Hydrogen" / "Gemini 4 Neon".
- `agy /usage`: "Gemini Models" group = Gemini 4 Neon, Gemini 4 Hydrogen,
  Orchestrator (Neon), Gemini 3.8 Flash (weekly 99.8% remaining). Argon has its
  own weekly bucket (100% remaining - unused since 0.10).
- `claude -p --model fable`: "You're out of usage credits". opus / sonnet /
  haiku still report claude-opus-5-5 / claude-sonnet-5-5 / claude-haiku-5-5.
- Codex cache (codex-cli 0.169.0): adds `gpt-6.2-sol` and `gpt-6.2-astra`.
- Not yet probed through Orca `worker-start`: Hydrogen, Neon.

Vendor and third-party figures (secondary sources, not reproduced):

- **Hydrogen** (2026-11-12): Flash successor, $1.50 / $7.50 per 1M tokens.
  Artificial Analysis Terminal-Bench 4.0 54% at high and xhigh (Luna 12.6%,
  Haiku 32.8%, both max); Intelligence Index 51 at high, about $1.87 per task.
- **Neon** (2026-11-18): $3 / $15; Intelligence Index 61, Coding Agent Index
  58.6 (reported first); four thinking levels.
- **GPT-6.2 Sol** (2026-11-17): same price as 6.1 Sol; general score +5.3,
  but Coding Agent Index (Codex harness, max) 3 points below 6.1 Sol, and
  early user reports are negative.
- **GPT-6.2 Astra**: $8 / $40.
- **Claude Fable 5.2** (2026-11-09): Anthropic's most capable model; not in
  this account's subscription.

## Not adopted

- `gpt-6.2-sol`: held. Stage 2 is coding work and its coding-agent score is
  below 6.1 Sol. Revisit when independent coding results improve or 6.1 Sol
  is deprecated.
- `gpt-6.2-astra`: cost; it would drain the shared `codex` pool.

## Rollback

Remove `auto_gemini_models` (AUTO_GEMINI returns to Flash), delete the Neon
ESCALATION_MODEL candidate, and set `version` back to `"0.10"`. Roll back
Hydrogen right away if an Orca `worker-start` receipt reports a different
model or Stage 1 Gemini quota runs out noticeably faster.
