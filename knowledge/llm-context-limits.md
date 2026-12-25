---
topic: llm-context-limits
category: knowledge
tags: [knowledge, llm-context-limits]
updated_at: 2026-12-25T07:02:52.248101+00:00
confidence: 0.95
---

# Knowledge: Llm-Context-Limits

- When parsing /v1/models across providers: Basalt uses context_length and
meta.n_ctx; vLLM/SGLang use max_model_len; llama.cpp uses
meta.n_ctx/meta.n_ctx_train; LM Studio uses
loaded_context_length/max_context_length; Anthropic uses max_input_tokens and
max_tokens (only apply max_tokens as output limit for Anthropic-style schemas so
bare max_tokens elsewhere is not misclassified).
- Ollama's OpenAI-compatible /v1/models omits context limits; query GET /api/ps
for active runtime context_length (matching :latest aliases and forwarding auth
headers), and only if /api/ps returns an Ollama { models: [...] } payload, fall
back to POST /api/show (bounded concurrency/cap) for Modelfile num_ctx,
details.context_length, or non-vision model_info.*.context_length.
