# Qwen4-35B-A3B — official-protocol generation responses

`responses.jsonl` holds Qwen4-35B-A3B responses for the full WritingBench query
set (`benchmark_query/benchmark_all.jsonl`, 1,000 queries), generated under the
benchmark's **official generation protocol**. It is published here so that the
standard judge (e.g. the Claude-Sonnet-based evaluator used on the leaderboard)
can score it.

## Generation setup

- Queries: `benchmark_query/benchmark_all.jsonl` — unmodified, all 1,000 queries.
- Model: **Qwen4-35B-A3B**, served as an **NVFP4-quantized GGUF**.
- Engine / serving: **basalt** (llama.cpp-based server) behind an
  OpenAI-compatible `/v1/chat/completions` API.
- Generation parameters — the official protocol (README, "Parameters for
  response generation"): `temperature 0.7`, `top_p 0.8`, `top_k 20`,
  `max_tokens 16000`.
- All four values were sent explicitly on every request; no server-side default
  substituted for any of them (verified against the serving stack).
- One pass, 2026-12-16 → 2026-12-17, concurrency 3.

## File format

One JSON object per line:

| Field | Meaning |
|---|---|
| `index` | query index, matching `benchmark_all.jsonl` |
| `response` | the generated text — what should be judged |
| `model` | model id as served |
| `finish_reason` | `"stop"` (completed) or `"length"` (hit the cap) |
| `usage` | token counts (`prompt_tokens`, `completion_tokens`) |
| `elapsed_s` | wall-clock generation time for the item |

## Truncation disclosure

Exactly **10 of 1,000** responses hit the `max_tokens=16000` cap
(`finish_reason == "length"`). Affected `index` values:

```
40, 278, 279, 294, 297, 412, 485, 492, 562, 776
```

The other 990 completed naturally (`"stop"`); one additional item (index 661)
finished at 15,918 completion tokens — near the cap but not truncated.
Judges doing sensitivity analysis can filter on `finish_reason`.
