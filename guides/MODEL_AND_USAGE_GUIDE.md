# Model and usage guide
Use [Hybrid AI Model Routing](../bible/35_HYBRID_AI_MODEL_ROUTING.md) at every checkpoint. Start with the most economical capable configuration and increase reasoning or model capability only for a particular problem. Return to the default after verification; no production stage requires premium reasoning automatically.

| Task complexity | ChatGPT | Claude |
|---|---|---|
| Recommended default | GPT-6.2 Sol Instant | Sonnet 5.6 Low |
| First escalation when needed | Sol Light/Medium where available | Sonnet Medium |
| Advanced or exceptional task | Sol higher reasoning / GPT-6.3 Astra at justified effort | Sonnet High or Opus only as justified |

Models are examples as of 25 December 2026. Availability, names, effort, allowance and pricing vary; confirm actual interface. These are recommendations, not benchmark results. If the assistant cannot really switch the model, it must recommend the setting honestly and ask the user to select it. Missing files/tools are access gaps, not reasons to use premium reasoning.

Keep project context compact, retrieve only relevant modules and source versions, preserve locked decisions and avoid restating the entire Bible. Track AI allowance separately from image/video/audio/edit charges. Never promise exact savings or treat subscription/connection approval as paid generation authorization.

Sources: [ChatGPT model controls](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt), [Claude effort controls](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings), [Claude usage limits](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work).
