# opencode-provider

Tiangang AI (天罡智算) provider catalog for [OpenCode](https://opencode.ai/) / [models.dev](https://models.dev/), plus integration tooling.

- **Upstream target**: [anomalyco/models.dev](https://github.com/anomalyco/models.dev) (`dev` branch). "Listing" = merged PRs adding `providers/tiangang/` and `providers/tiangang-token-plan/`; OpenCode's `/connect` list then shows both entries automatically.
- **This repo is the source of truth** for our TOML files, evidence and scripts. The upstream PR is made from a fork (`luyulongtg/models.dev`); files here are copied into the fork per PR.
- **Management records** (status, issues, versions, decisions) live in the private extend-ops repo, not here.

## Layout

```
providers/tiangang/          Token API (按量计费) provider
  provider.toml              openai-compatible, api.tiangangaitp.com/v1
  logo.svg                   official brand mark (gradient, ASCII ids)
  models/*.toml              24 override-only model files (23 chat + qwen3-rerank v2-only)
providers/tiangang-token-plan/   Token Plan (订阅套餐) provider
  provider.toml              openai-compatible, token-plan.tiangangaitp.com/v1
  logo.svg                   same brand mark
  models/*.toml              5 subscription models, price = 0 (MiniMax/Alibaba plan precedent)
docs/                        verification evidence and upstream PR notes
scripts/                     catalog helpers (planned)
```

Token Plan scope was verified live on 2026-12-24 with a subscription key: `/v1/models` returns
exactly kimi-k3.1-pro, deepseek-v4.1-flash-1214, glm-5.4, MiniMax-M4, qwen4-max. Subscription
quota settles in points, so per-token prices are 0, following the MiniMax / Alibaba Token Plan
precedent on models.dev.

## Status: ready for review — one model pending

Live probes completed 2026-12-24 (see `docs/evidence/live-probe-2026-12-24.md`). Remaining:

1. `qwen3.8-27b` (DRAFT): gateway supplier outage during probes; re-probe before PR, hold back if still failing.
2. End-to-end check: `OPENCODE_MODELS_PATH=dist/_api.json opencode` → connect → chat / tool call / vision.
3. Human approval, then upstream PRs (tiangang first, tiangang-token-plan second).

## Scope

All 25 on-sale text models of the Token 工厂 category page
(https://www.tiangangaitp.com/ai-market/model?categorySecondIds=2&sortType=smart), confirmed by the
product owner on 2026-12-24: 24 chat LLMs (open-weight and closed-source flagships alike) plus
`qwen3-rerank` (v2-only reranking). This intentionally diverges from the Dify plugin's
14-model open-weight-only catalog; models.dev has no open-weights restriction.
Evidence snapshot: `docs/evidence/token-factory-catalog-25-2026-12-24.json`.

## Rules

- Never commit API keys, `.env` or local credentials.
- Every data value needs a credible source; note non-obvious sources in file header comments
  (upstream sync strips mid-file comments).
- Prices are USD per million tokens; CNY conversions must note rate and date.
- Upstream PRs require explicit human approval (see management repo workflow).

## License

MIT
