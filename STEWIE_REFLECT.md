# Stewie Reflect — submission base

**Repo role:** Clean, product-shaped snapshot of [Prime Intellect Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) for an evidence-graded **owner's manual** via [Stewie Reflect](https://www.stewie.sh/products/reflect).

**Maintainer of this mirror:** Erik / `blue-az` (not Prime Intellect).  
**Upstream:** MIT; attribution retained in `LICENSE`.  
**Pinned at creation:** see `UPSTREAM_PIN.txt`.

## Why this repo exists

Reflect's quality bar favors a **coherent product with a reachable usage surface** (CLI, docs, real entry points) and fails grab-bag domains or data dumps. Prime Agent is already that product:

- Public CLI: `prime-agent` / `prime-agent.sh`
- Durable docs under `packages/coding-agent/docs/`
- RLM / subagent / session / compaction model with implemented code

This mirror is a **pinned base** for Reflect (and local re-scans), not a competing distribution channel. Prefer upstream releases for day-to-day install:

```bash
curl -fsSL https://app.primeintellect.ai/prime-agent/install.sh | sh
```

## Product surface (what Reflect should map)

| Surface | Location |
|---------|----------|
| Install / first run | Root `README.md`, `packages/coding-agent/docs/quickstart.md` |
| CLI usage | `packages/coding-agent/docs/usage.md` |
| Providers (incl. OpenRouter API keys) | `packages/coding-agent/docs/providers.md` |
| RLM + subagents (`rlm`) | `packages/coding-agent/docs/rlm.md`, `rlm-runtime.md` |
| Sessions + JSONL shape | `packages/coding-agent/docs/sessions.md`, `session-format.md` |
| Compaction | `packages/coding-agent/docs/compaction.md` |
| Architecture | `packages/coding-agent/docs/architecture.md` |
| Entry points | `packages/coding-agent/src/cli.ts`, `prime-agent.sh` |
| Kernel runtime (Python) | `prime-agent-runtime/` |

## Honest non-goals of this mirror

- Not a security sandbox (upstream warning applies: model-generated code runs as the user).
- Not Operator / Bulkhead τ product code (those live elsewhere; Operator can *meter* Prime session JSONL via a separate adapter).
- Not a guarantee of Reflect COMPLETED — only that the input shape matches past passes (CLI + docs + coherent product).

## Operator notes (Erik lab, 2026-08)

Lab facts useful for a manual that mentions real operation (optional color; not upstream claims):

- Source builds need `npm ci` **and** `npm run build` (workspace packages resolve `dist/`).
- OpenRouter works as a **provider** (`OPENROUTER_API_KEY` / `/login`); do not confuse with Prime Inference billing.
- Session transcripts live under `~/.prime/agent/sessions/`; child RLM usage is attributed on the parent (`child_usage_attributed`).
- Compaction may refuse short sessions until `keepRecentTokens` is lowered or context grows.

## Reflect workflow (suggested)

1. Confirm eligibility (size / source caps) on this repo.
2. Pin Reflect to this commit (or a later intentional refresh from upstream).
3. Submit for owner's manual generation.
4. If DID NOT MEET BAR, keep this mirror and fix *product/docs coherence* here or upstream — do not paste in personal DBs or harness notebooks.

## Refreshing from upstream

```bash
git remote add upstream https://github.com/PrimeIntellect-ai/prime-agent.git   # if missing
git fetch upstream
git checkout -B main upstream/main   # or merge/rebase deliberately
# update UPSTREAM_PIN.txt
# push to blue-az remote
```

Keep this file when refreshing unless Reflect guidance changes.
