# Live probe evidence — 2026-12-24 (Token API + Token Plan keys)

Keys were provided by the product owner and used only in environment variables; never committed.

## Endpoints & auth

| Endpoint | Key | GET /v1/models | Result |
| --- | --- | --- | --- |
| `https://api.tiangangaitp.com/v1` | Token API | HTTP 200 | 41 ids (all categories incl. video/image/tts/embedding) |
| `https://token-plan.tiangangaitp.com/v1` | Token Plan | HTTP 200 | **5 ids: MiniMax-M4, deepseek-v4.1-flash-1214, glm-5.4, kimi-k3.1-pro, qwen4-max** |

→ Q1 resolved: the Token Plan subscription actually serves the 5 models shown on the
activity page (`getOnSaleList` codingPlanModels), NOT the factory `supportTokenPlan=1`
flags and NOT the old Dify catalog note. The factory flags mean "eligible for deeper
Token Plan discounts", a different concept.

## Availability

- `kimi-k2.7-code`: chat → HTTP 502 `upstream_unavailable` (upstream 404). Listed in
  /v1/models and on_sale on the factory page, but not callable → **removed from catalog**
  (upstream restricted-models rule). Same failure Dify saw on 2026-12-10.
- `qwen3.8-27b`: chat → upstream 404 **six times across ~35 min** (17:0x–17:3x CST 12-24), plus
  scheduler errors `no_available_provider: all candidate supplier instances for
  default/qwen3.8-27b are circuit-broken or quota-exhausted`. Product owner confirmed
  (17:35) the model is still on sale → gateway-side supplier outage, not a delisting.
  **Recovered by 2026-12-25 09:35 CST**: full probe passed — effort none/thinking.type/
  enable_thinking=false all off; low/medium/high/xhigh accepted (minimal/max aliases);
  json_object bare JSON; tool call OK; vision OK with public URL and 64×64 data-URI PNG
  (1×1/8×8 data-URIs rejected upstream = minimum image size). DRAFT removed.
  Token Plan endpoint correctly rejects it (not in subscription).
- All other 22 chat models: baseline chat HTTP 200.
- `qwen3-rerank`: POST /v1/rerank HTTP 200, ranked results + usage. Kept (v2_only).

## Reasoning controls (measured; rt = usage.completion_tokens_details.reasoning_tokens)

Prompt: bat-and-ball puzzle; single-sample per arm unless noted. "alias" = accepted and
behaves like another level; "REJECTED" = HTTP 400; "ignored" = accepted but no effect.

| Model | Off switch | Effort set (authored) | Notes |
| --- | --- | --- | --- |
| kimi-k3 | effort none; thinking.type disabled | none/low/high/max | minimal/medium/xhigh aliases; low 94 < max 214 |
| kimi-k3.1-pro | effort none; thinking.type; (enable_thinking=false alone did NOT disable) | none/low/high/max | low 51 < max 120; minimal/medium/xhigh aliases |
| kimi-k3.1-pro-highspeed | effort none; thinking.type disabled | none/low/high/max | low 50 < max 198 |
| kimi-k2.6 | baseline OFF; effort none returns to off | toggle + low/medium/high/xhigh | effort turns reasoning ON (low 213/med 140/high 216/xhigh 222); thinking.type/enable_thinking do NOT turn on; json_object → fenced markdown (no structured_output) |
| deepseek-v4-pro | effort none; thinking.type disabled | none/low/high/max | minimal/medium/xhigh aliases; json_object OK |
| deepseek-v4-pro-0813 | effort none; thinking.type disabled | none/low/high/max | low 110 < max 193 |
| deepseek-v4-flash | enable_thinking true/false; thinking.type (baseline OFF) | toggle + low/high/max | effort none does NOT disable (rt=40); minimal/xhigh aliases; json_object OK |
| deepseek-v4-flash-0731 | effort none; thinking.type disabled | none/low/high/max | low 33 < max 79 |
| deepseek-v4.1-flash | effort none; thinking.type disabled | none/low/high/max | medium/xhigh aliases |
| deepseek-v4.1-flash-1017 | effort none; thinking.type; enable_thinking=false | none/low/high/max | low 27 < max 106; json_object OK |
| deepseek-v4.1-flash-1214 | effort none; thinking.type disabled | none/low/high/max | low 64 / max 80 |
| qwen3.8-27b | (not probed — 404) | toggle + low/medium/xhigh (baseline) | DRAFT |
| glm-5.3 | none exists (none/thinking.type/enable_thinking all REJECTED 400) | low/high/max | low 9/high 10/max 373; xhigh~max, minimal/medium~low; json_object OK |
| glm-5.3-flash | none REJECTED; thinking.type REJECTED | low/high/max | low 8/high 348/max 177; xhigh~high 332 |
| glm-5.3-flashx | none/minimal/medium/xhigh REJECTED | low/high/max | low 10/high 7/max 277 — narrowest accepted set |
| glm-5.4 | none ignored; thinking.type ignored | low/high/max | low 10/high 11/max 218; xhigh~max |
| glm-5.2 | thinking.type disabled; enable_thinking=false; effort none/minimal | toggle + high/max | low/medium/xhigh aliases (~high); json_object → fenced markdown (no structured_output) |
| minimax-m2.5 | none exists (none/minimal/thinking.type/enable_thinking ignored) | low/medium/high/xhigh/max | always-on; noisy single samples; json_object OK |
| MiniMax-M4 | none REJECTED; thinking.type REJECTED | low/medium/high/xhigh/max | minimal alias; json_object OK |
| qwen4-max | effort none; enable_thinking=false; thinking.type disabled | none/low/high/xhigh | medium/max aliases; json_object OK |
| qwen3.8-max | effort none; enable_thinking=false | none/low/medium/high/xhigh | max~xhigh alias; minimal~low; json_object OK |
| qwen3.7-plus | effort none/minimal; enable_thinking=false; thinking.type | toggle + low/medium/high/xhigh | json_object OK |
| qwen3.7-max | effort none/minimal; enable_thinking=false; thinking.type | toggle + low/medium/high/xhigh | max REJECTED 400 |

## structured_output

`response_format={"type":"json_object"}` live-probed: bare valid JSON on 11 models
(see TOML `structured_output = true`). kimi-k2.6 and glm-5.2 returned fenced markdown
even with thinking on → field left out. Others not probed → left out.

## Vision & tools

- kimi-k3.1-pro: 1×1 PNG via image_url → HTTP 200, correct color answer.
- kimi-k3.1-pro: function tool definition → proper `tool_calls` with arguments.

## Caveats

- Single-sample effort separation is noisy; authored sets follow "accepted + upstream
  peer/lab convention", with aliases documented per file. A larger-n probe can refine.
- qwen3.8-27b serving status needs product-owner confirmation before PR.