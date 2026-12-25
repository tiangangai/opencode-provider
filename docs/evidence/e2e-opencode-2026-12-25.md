# End-to-end verification — 2026-12-25 (OpenCode v2.6.7)

Method: official models.dev README procedure — build the catalog from this checkout and point
OpenCode at it with `OPENCODE_MODELS_PATH`, then run real sessions.

```bash
cd packages/web && bun run build          # dist/_api.json: 332 providers incl. both tiangang entries
OPENCODE_MODELS_PATH=dist/_api.json opencode models   # lists tiangang/* (23 chat) + tiangang-token-plan/* (5)
```

Credentials via env only (`TIANGANG_API_KEY`, `TIANGANG_TOKEN_PLAN_API_KEY`); never committed.
OpenCode installed locally (@opencode/cli-darwin-arm64 v2.6.7); XDG dirs sandboxed to the workspace.

## Results (all passed, 2026-12-25 09:40–09:50 CST)

| # | Test | Model | Result |
| --- | --- | --- | --- |
| 1 | `opencode run` chat, Token API | tiangang/kimi-k3.1-pro | exact echo `TIANGANG-E2E-OK` |
| 2 | `opencode run` chat, Token Plan | tiangang-token-plan/qwen4-max | exact echo `TOKENPLAN-E2E-OK` |
| 3 | reasoning variant `#none` | tiangang/kimi-k3.1-pro#none | correct answer 391, no reasoning |
| 4 | agent coding loop (write file + execute) | tiangang/deepseek-v4.1-flash-1017 | created hello.py, ran python3, reported `hello tiangang`; file verified on disk |
| 5 | vision attachment (`--file test-image.png`, 64×64 red PNG) | tiangang/kimi-k3.1-pro | answered `Red` |
| 6 | recovered model | tiangang/qwen3.8-27b | exact echo `QWEN38-OK` |
| 6 | sample | tiangang/glm-5.3 | exact echo `GLM53-OK` |
| 6 | sample | tiangang/minimax-m2.5 | exact echo `MINIMAX-OK` |

Both providers appear in `opencode models` without any custom config — the catalog entry alone
makes them connectable (env credential picked up automatically), which is exactly the upstream
listing behavior end users will get after the PRs merge.

## Notes

- qwen3.8-27b serving recovered overnight (gateway supplier outage on 12-24); full control probe
  re-run and DRAFT removed before this E2E.
- kimi-k2.7-code still 404 on re-probe (2026-12-25); remains excluded.