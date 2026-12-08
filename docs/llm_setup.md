# LLM comparison setup (Notebook 3)

| Key | Provider | Model ID | Price USD per 1M tokens (input / output) |
|---|---|---|---|
| gpt-budget | OpenAI | gpt-4.1-mini | 0.40 / 1.60 |
| gpt-capable | OpenAI | gpt-4.1 | 2.00 / 8.00 |
| gemini-budget | Google | gemini-3.1-flash-lite | 0.25 / 1.50 |
| gemini-capable | Google | gemini-3.5-flash | 1.50 / 9.00 |

Prices are standard paid-tier list prices checked on 24 Nov 2026 (Gemini output price includes thinking tokens).
Input clause truncated to 1,500 characters; few-shot examples truncated to 600 characters. Labels the model returns that are not CUAD categories are dropped when parsing. Latency per request includes retries. The full prompts are in `notebooks/03_LLM_Comparison.ipynb`.
