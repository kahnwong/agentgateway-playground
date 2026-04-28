# agentgateway-playground

```bash
curl -sL https://agentgateway.dev/install | bash

agentgateway -f config.yaml

curl http://localhost:3000/v1/chat/completions \
  -H "content-type: application/json" \
  -d '{
    "model": "qwen3.5:0.8b",
    "messages": [
      {"role": "user", "content": "Hello! Tell me about Ollama in one sentence."}
    ]
  }' | jq
```

## LLM Observability

UI: <https://github.com/agentgateway/agentgateway/issues/705>
