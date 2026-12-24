# AGENTS.md — opencode-provider

Instructions for AI agents working in this repository.

## What this repo is

Source of truth for Tiangang AI's models.dev provider catalog (TOML + logo) and, later, an
optional OpenCode behavior plugin. The upstream listing PR goes to `anomalyco/models.dev`
from the fork `luyulongtg/models.dev`; copy files from here into the fork per PR.

Management records (STATUS/ISSUES/VERSIONS/DECISIONS) live in the private extend-ops repo
(`projects/opencode-provider/`). Update them in the same cycle as changes here.

## Non-negotiable rules

1. **Never guess upstream schema.** Verify against `packages/core/src/schema-v2.ts` and
   `AGENTS.md` in a models.dev checkout. Every model file starts with `schema = 2`; filename
   is the model ID; no `id` field inside TOML.
2. **Override-only provider files.** All 25 models are non-first-party: they must use
   `base_model = "<lab>/<model>"` and only state real differences (cost, reasoning controls,
   cache, status, narrowed modalities/limits). Never restate inherited fields.
3. **Evidence for every value.** Sources go in leading header comments (sync strips mid-file
   comments). Prices USD per million tokens; CNY conversions note rate/date. Reasoning
   controls follow the upstream relay policy: lab first-party entry + same-surface peers,
   then live probe on Tiangang before PR.
4. **DRAFT markers stay until verified.** Do not remove `# DRAFT` headers or submit upstream
   without explicit human approval.
5. Never commit secrets, `.env`, local absolute paths, `node_modules`, or build output.
6. Model set = the 25 on-sale text models of the Token 工厂 category page (product owner approved
   2026-12-24, including closed-source flagships and qwen3-rerank). This diverges from the Dify
   plugin's 14-model open-weight catalog by design; track the factory catalog API as the source
   (`docs/evidence/` snapshots) and record any further scope change in the management repo.

## Validation (in a models.dev checkout with these files copied in)

```bash
bun install
bun validate        # schema, required fields, logo allowlist
bun run v1:check    # published v1 API must stay backward compatible
```

End-to-end with OpenCode:

```bash
cd packages/web && bun run build
OPENCODE_MODELS_PATH=dist/_api.json opencode
# /connect -> Tiangang AI -> API key; /models -> pick a model; test chat/tools/vision
```

## Upstream PR checklist

- [ ] All DRAFT markers resolved (prices, probes, structured_output/cache)
- [ ] `bun validate` + `bun run v1:check` pass; v1 additions listed in PR body
- [ ] logo.svg passes allowlist (plain drawing markup; gradients OK, scripts/links not)
- [ ] PR body cites pricing/docs/API sources and verification evidence
- [ ] Human approval recorded in management repo before opening the PR
