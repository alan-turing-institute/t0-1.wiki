# What does what in our Azure subscriptions

## GPT4 services

The resource group “`ai_foundry_t0`” contains the resources that
allow us to submit requests to GPT4.

Microsoft terminology: “Azure AI Foundry” used to be “AI Studio”. 

Specifically, our resource is `ai-aifoundrygpt4o065309524447`. There
appear to be several endpoints associated with this one. For OpenAI,
we use:
```
https://ai-aifoundrygpt4o065309524447.openai.azure.com/openai/deployments/gpt-4o
```

The API key is available from `https://ai.azure.com/` if one is logged
in.




