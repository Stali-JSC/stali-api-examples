# STALI API examples

[STALI API](https://api.stali.vn) is an AI API gateway in Vietnam. One API key calls Claude, GPT, Gemini and DeepSeek through the Anthropic and OpenAI protocols. You prepay in VND by VietQR.

Keys are issued by STALI and only work with the STALI base URLs. STALI is independent and is not affiliated with Anthropic, OpenAI or Google.

## Base URLs

| Client | Base URL |
|---|---|
| Claude Code, Anthropic SDK | `https://api.stali.vn` |
| OpenAI SDK, Codex CLI, Cursor | `https://api.stali.vn/v1` |

## Claude Code

```bash
export ANTHROPIC_BASE_URL="https://api.stali.vn"
export ANTHROPIC_AUTH_TOKEN="sk-stali-your_key"
export ANTHROPIC_MODEL="claude-sonnet-5-6"
claude
```

## OpenAI SDK (Python)

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.stali.vn/v1",
    api_key=os.environ["STALI_API_KEY"],
)

reply = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[{"role": "user", "content": "Hello"}],
)
print(reply.choices[0].message.content)
```

## cURL (Anthropic Messages)

```bash
curl https://api.stali.vn/v1/messages \
  -H "x-api-key: $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-sonnet-5-6","max_tokens":64,"messages":[{"role":"user","content":"Hello"}]}'
```

## Common errors

| Status | Usual cause | Fix |
|---|---|---|
| 401 | Wrong key, or Claude Code still uses an old login | Run `/logout`, set the variables again, open a new terminal |
| 402 | Balance is empty | Top up or use a cheaper model |
| 404 | `/v1` added to the Anthropic base URL | Use `https://api.stali.vn` |

## Links

- [Prices](https://api.stali.vn/en/pricing)
- [Documentation](https://api.stali.vn/en/docs)
- [How to buy Claude API access in Vietnam (Vietnamese)](https://api.stali.vn/vi/tin-tuc/mua-api-claude-tai-viet-nam-chinh-hang-hay-cong-trung-gian)
- [Privacy policy](https://api.stali.vn/en/privacy)
