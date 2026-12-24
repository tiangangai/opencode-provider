# opencode-provider

Tiangang AI (天罡智算) provider catalog for [OpenCode](https://opencode.ai/) / [models.dev](https://models.dev/), plus integration tooling.

- **Upstream target**: [anomalyco/models.dev](https://github.com/anomalyco/models.dev) (`dev` branch). "Listing" = a merged PR adding `providers/tiangang/`; OpenCode's `/connect` list then shows Tiangang AI automatically.
- **This repo is the source of truth** for our TOML files, evidence and scripts. The upstream PR is made from a fork (`luyulongtg/models.dev`); files here are copied into the fork per PR.
- **Management records** (status, issues, versions, decisions) live in the private extend-ops repo, not here.

## Layout

```
providers/tiangang/          Token API (按量计费) provider — draft
  provider.toml              openai-compatible, api.tiangangaitp.com/v1
  logo.svg                   official brand mark (gradient, ASCII ids)
  models/*.toml              14 override-only model files (schema = 2, base_model refs)
docs/                        verification evidence and upstream PR notes
scripts/                     catalog helpers (planned)
```

`providers/tiangang-token-plan/` (subscription endpoint, separate key) is planned as a second
provider entry, following the MiniMax / Alibaba / Tencent "API + Token Plan" precedent on
models.dev. Its model scope is pending product-owner confirmation.

## Status: DRAFT — do not submit yet

Every model file is marked DRAFT. Before an upstream PR:

1. **USD prices** per model from the Token 工厂 pages (CNY → USD; note rate/date in the file header).
2. **Live probe** of reasoning controls with a Token API key (files currently carry lab/peer baselines).
3. `structured_output` / cache behavior confirmation.
4. `bun validate` and `bun run v1:check` pass in a models.dev checkout with these files copied in.
5. End-to-end check: `OPENCODE_MODELS_PATH=dist/_api.json opencode` → connect → chat / tool call / vision.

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
