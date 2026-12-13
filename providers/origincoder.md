# OriginCoder

OriginCoder is a third-party gateway. Its [developer program][program] offers ongoing
free DeepSeek Flash access for personal projects. This is not a direct DeepSeek account.

> **Subject to change.** Check the provider's official documentation for current limits.

## Quick facts

| Item | Value |
| --- | --- |
| Provider | OriginCoder |
| Website | <https://origincoder.com> |
| API documentation | [DeepSeek guide][guide] |
| Base URL (OpenAI-compatible) | `https://origincoder.com/v1` |
| Environment variable | `ORIGINCODER_API_KEY` |
| OpenAI-compatible | Yes, for chat completions |
| Free access | DeepSeek Flash on the free channel |
| Rate limits | Check the provider's official documentation for current limits. |
| Last verified | 2026-12-13 |

## Official website and documentation

- [Website and console](https://origincoder.com)
- [OpenAI-compatible API quickstart][start]

## Free-tier information

The [program announcement][program] limits the offer to the free DeepSeek Flash
channel. Confirm the channel in the console before sending a request. A model ID
alone does not establish that a request is free.

## Authentication

Follow the [quickstart][start] to create an API key in the console. Use an
OriginCoder key, not a key issued by DeepSeek. Keep it out of source control.

```bash
export ORIGINCODER_API_KEY="YOUR_API_KEY"
```

## Base API URL

```text
https://origincoder.com/v1
```

## Example models

The [DeepSeek guide][guide] lists `deepseek-v4.1-flash`. Confirm the current ID
in the model catalog before running these examples.

## Python example

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["ORIGINCODER_API_KEY"],
    base_url="https://origincoder.com/v1",
)
response = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Say hello."}],
)
print(response.choices[0].message.content)
```

## JavaScript example

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.ORIGINCODER_API_KEY,
  baseURL: "https://origincoder.com/v1",
});
const response = await client.chat.completions.create({
  model: "deepseek-v4.1-flash",
  messages: [{ role: "user", content: "Say hello." }],
});
console.log(response.choices[0].message.content);
```

## cURL example

```bash
curl https://origincoder.com/v1/chat/completions \
  -H "Authorization: Bearer $ORIGINCODER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"Say hello."}]}'
```

## OpenAI compatibility

**Status: Yes for chat completions.** The [quickstart][start] documents using
the OpenAI SDK with a different base URL. Other endpoints were not verified.

## Good use cases

- Testing a chat interface with short prompts
- Comparing Python and JavaScript client behavior
- Building a personal portfolio demo

## Limitations

- The [program][program] excludes paid channels and discourages high-frequency automation.
- Requests pass through a third party. Use non-sensitive test data.

## Rate limits

The [program][program] notes enterprise concurrency restrictions but does not
specify a numeric cap or retry headers. Check the provider's official documentation for current limits.

## Official documentation links

- [API quickstart][start]
- [DeepSeek model guide][guide]
- [Free channel terms][program]

[start]: https://github.com/origincoder-org/.github/blob/main/profile/README.md
[guide]: https://origincoder.com/guides/deepseek-api-gateway
[program]: https://github.com/origincoder-org/.github/issues/1

---

_Last verified: 2026-12-13._ Verification covers published documentation, not live API calls.
