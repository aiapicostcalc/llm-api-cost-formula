# LLM API Cost Formula

Open formula & reference for modeling LLM API cost per call, monthly bill, and target gross margin across GPT, Claude, Gemini, Grok, DeepSeek and Mistral.

Free calculators: [AI API Cost Calculator](https://aiapicostcalc.com/)

## 1. Cost per call

```
cost_per_call = (input_tokens / 1,000,000) * input_price_per_M
              + (output_tokens / 1,000,000) * output_price_per_M
              - cached_savings
```

- `cached_savings = (cached_input_tokens / 1,000,000) * (input_price_per_M - cached_price_per_M)`
- Reasoning/thinking tokens are billed as output tokens.

## 2. Monthly bill

```
monthly_bill = cost_per_call * calls_per_user_per_day * 30 * active_users
```

Add retries (typically 1.02-1.10x), tool-call overhead and embedding/vector costs when relevant.

## 3. Target gross margin

```
price_per_user = monthly_cost_per_user / (1 - target_gross_margin)
```

Example: $4.00 monthly API cost per user at a 80% margin => $4.00 / 0.20 = $20.00 price.

## 4. Providers covered

GPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral.

## 5. Worked example

2,000 input + 500 output tokens, input $3/M, output $15/M:
`(2000/1e6)*3 + (500/1e6)*15 = 0.006 + 0.0075 = $0.0135` per call.

## Resources

- [AI API Cost Calculator](https://aiapicostcalc.com/)
- [AI API pricing updates](https://aiapicostcalc.com/ai-api-updates)
- [AI agent cost calculator](https://aiapicostcalc.com/ai-agent-cost-calculator)
- [RAG cost calculator](https://aiapicostcalc.com/rag-cost-calculator)
- [Self-host vs API](https://aiapicostcalc.com/self-host-vs-api)
- [API vs subscription](https://aiapicostcalc.com/api-vs-subscription)

































