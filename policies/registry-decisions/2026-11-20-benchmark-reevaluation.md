# 2026-11-20 — Benchmark re-evaluation (registry 0.12)

Human request (operator, 2026-11-20): re-evaluate every provider's models
against the larger comparison sites and adjust the registry. Evidence is
recorded as E10/E11 in `references/MODEL_EVIDENCE.md` (provisional,
informational; not reproduced locally).

## Snapshot (Artificial Analysis Intelligence Index, 2026-11-20)

| Model | Index (effort) | Cost to run index | In registry |
|---|---|---|---|
| Claude Fable 5.2 | 65 (max) | $26.54 | excluded (usage credits) |
| GPT-6.2 Astra | 62 (max) | $4.00 | no |
| Gemini 4 Neon | 61 (xhigh) | $6.44 | Stage 3 #3 |
| Gemini 4 Carbon | 60 (high) | $7.76 | not in agy catalog |
| Claude Opus 5.5 | 59 (max) | $10.04 | Stage 3 #2 |
| GPT-6.2 Sol | 57 (max) | $1.01 | no (6.1 Sol is used) |
| Claude Sonnet 5.5 | 55 (max) | $10.02 | Stage 2 |
| Gemini 4 Hydrogen | 54 (xhigh) | $3.16 | AUTO_GEMINI, Stage 1/2 |
| GPT-6.1 Terra | 51 (max) | $0.96 | no |
| Gemini 4 Argon | 50 (high) | $4.97 | disabled in 0.12 |
| Claude Haiku 5.5 | 36 (max) | $0.41 | Stage 1 |
| GPT-6 Luna | 28 (max) | $0.15 | Stage 1 |

Terminal-Bench 4.1: Opus 5.5 max 65.8, Carbon high 64.5, 6.1 Sol max 60.9,
Hydrogen 56.4.

## Changes

1. **STRONG_IMPLEMENTER drops `gpt-6-luna` (max).** Luna was the Stage 2 head
   since 0.7 ("strong and cheap"). On every board it is the weakest model we
   route, below Haiku 5.5. Stage 2 now starts at Sol low, then Sonnet high,
   then Gemini (Hydrogen) high. Luna remains in every Stage 1 slot.
   Cost: Stage 2 implementation now draws more Codex quota per task.
2. **AUTO_GEMINI high is a real Stage 2 peer.** Order unchanged; wording no
   longer calls it emergency-only. Hydrogen (54) is close to Sonnet (55).
3. **`gemini-4-argon` disabled** (`enabled: false`). At 50 it is below the
   Stage 2 peers it would be escalating from. The entry, its
   `antigravity.argon` pool mapping and the adapter stay, so re-enabling is
   one line. Consequence: when the shared Gemini pool is RED and Sol / Opus
   are excluded, Stage 3 blocks instead of falling to Argon.

## Unchanged, re-checked

- **Stage 3 order Sol → Opus → Neon.** Neon leads Opus by 2 index points;
  Opus leads on Terminal-Bench and SWE-bench Pro. Within noise; Neon also
  drains the Gemini pool that Stage 1/2 now lean on more. Kept.
- **Stage 1 order** (Luna first in Router / generalist / implementer). Luna is
  weak but very cheap and Codex quota is the largest pool; Hydrogen and Haiku
  follow, and the resource overlay moves work to them. Hydrogen has not yet
  been launched through `worker-start`, so it does not become the Stage 1
  head until it has been.
- **gpt-6.2-sol: hold.** AA coding-agent index 3 points below 6.1 Sol at the
  same price. Revisit if 6.1 Sol is retired from the Codex cache.
- **gpt-6.1-terra: not adopted.** Index 51 vs 6.2 Sol 57 at almost the same
  cost per task ($0.96 vs $1.01): Sol uses fewer tokens, so Terra's lower
  per-token price buys nothing.
- **gpt-6.2-astra: watch.** Highest routable index (62) and cheaper per task
  than Opus or Neon, but the launch drew a "essentially unusable" reception
  and OpenAI disclosed it omits blockers more often, which matters for
  unsupervised workers. Before adoption: live `codex exec -m gpt-6.2-astra`
  probe, a `worker-start` receipt, and a measured Codex quota cost.

## Rollback

Revert the 0.12 block in `MODEL_REGISTRY.yaml`: restore the Luna max head
candidate in STRONG_IMPLEMENTER and set Argon `enabled: true`; restore the
retargeted routing cases (`expected model gpt-6-luna`) and the Argon fallback
case.
