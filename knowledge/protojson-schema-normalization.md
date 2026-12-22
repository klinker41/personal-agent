---
topic: protojson-schema-normalization
category: knowledge
tags: [knowledge, protojson-schema-normalization]
updated_at: 2026-12-22T07:00:43.324283+00:00
confidence: 0.95
---

# Knowledge: Protojson-Schema-Normalization

- Protobuf protojson serializes int64 schema constraint fields (e.g., max_items,
min_items, min_length, max_length, min_properties, max_properties) as JSON
strings (such as maxItems: "12" on agy's update_steps tool).
- Anthropic strictly rejects string numeric constraints with 'JSON schema is
invalid. It must match JSON Schema draft 2020-12', and OpenAI Responses API
rejects them with '"12" is not of type "integer"', whereas local
OpenAI-compatible runtimes may not enforce strict JSON Schema validation.
