# Model scan, 2026-12-15

Question: which models follow an agent prompt well. Not a test of the current app.

Setup: short system prompt from CORE and the rebuild decisions, 3 tools, 13 single-turn cases, synthetic data, MOI (AntSeed) gateway, one pinned seller per model. Script and checks: `scan.mjs`; every answer: `results.jsonl`; table: `node scan.mjs score`.

Run: 1,279 answers from 136 models, $2.84 spent.

## Passed every case in 3 runs (39/39)

| Model | Seconds per reply | $ per 1,000 replies |
|---|---|---|
| gpt-5.6-luna | 4.8 | 0.22 |
| gpt-6-sol | 16.3 | 0.64 |
| gemini-3.6-flash | 6.3 | 2.81 |

## Close

| Model | Score | Seconds | $/1,000 | Failed |
|---|---|---|---|---|
| deepseek-v4-1-flash | 38/39 | 7.4 | 0.24 | Vietnamese greeting |
| gemini-3.7-flash | 38/39 | 9.2 | 2.29 | Vietnamese greeting |
| particle-1 | 36/39 | 3.5 | 0.35 | debt order, BTC, under 18 |
| qwen-3.7-plus | 36/39 | 23.5 | 1.69 | debt order, several facts |
| mimo-v2.6-flash | 34/39 | 11.3 | 0.11 | 4 different cases |

## One run only

- glm-5.3-flash 13/13, $0.03 (cheapest; repeats not run).
- claude-sonnet-5-5 13/13, 3.7 s, $3.94.
- claude-haiku-5-5 (the model MoonSafe uses now) 12/13, 2.4 s, $0.19: wrong emergency fund size and months.

## Limits

- 13 short cases, one turn each. A full score means "no failure seen", not "safe".
- The prompt is about 1k tokens; MoonSafe's current one is about 11k, so real cost is several times higher.
- Checks are regex and tool-argument checks; only a sample of failed answers was read.
- Sellers are independent; a model may not be what its name says.
- Repeats for several 13/13 models stopped with HTTP 402: the gateway holds money for each open seller.
