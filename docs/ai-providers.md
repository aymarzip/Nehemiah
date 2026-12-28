# Provider-Neutral AI Layer

AI is an optional integration in Nehemiah. `packages/core` contains no vendor SDK types, model names, credentials, or provider-specific behavior.

## Contract

`LlmProvider` exposes:

- `capabilities(model?)`
- `generate(request)`
- `generateStructured(request)`
- `stream(request)`

Canonical DTOs describe messages, content blocks, images, tools, tool results, JSON Schema, reasoning policy, streaming events, usage, finish reason, and an opaque `providerState` used to round-trip reasoning/thought signatures without exposing them to the domain layer.

Capabilities belong to a `(provider, model)` pair. Before issuing a transport call, the adapter checks tool calling, structured output, reasoning, vision, and streaming support, returning `unsupported_capability` instead of silently emulating missing features via prompts.

All adapters normalize failures into `LlmError` (`authentication`, `permission`, `payment`, `rate_limit`, `timeout`, `context_limit`, `invalid_request`, `invalid_response`, `model_not_found`, `content_filter`, `overload`, `unavailable`, `network`, `aborted`, `unknown`) with best-effort secret redaction.

## Credential-Free Modes

| `AI_PROVIDER`             | Behavior                                                  |
| ------------------------- | --------------------------------------------------------- |
| unset in development/test | `fake`                                                    |
| `fake`                    | Deterministic scripted `FakeProvider`                     |
| `none`                    | Empty registry; AI calls return `provider_not_configured` |
| unset in production       | `none`                                                    |

`FakeProvider` supports scripted text, structured payloads, streaming, tools, and errors, and is used across unit and integration tests.

## Runtime Adapters

| Value               | Adapter                         | Required configuration                           | Default base URL                            |
| ------------------- | ------------------------------- | ------------------------------------------------ | ------------------------------------------- |
| `openai`            | Native OpenAI Responses adapter | `AI_MODEL`, `OPENAI_API_KEY`                     | `https://api.openai.com`                    |
| `gemini`            | Native Google Gemini adapter    | `AI_MODEL`, `GEMINI_API_KEY`                     | `https://generativelanguage.googleapis.com` |
| `anthropic`         | Native Claude Messages adapter  | `AI_MODEL`, `ANTHROPIC_API_KEY`                  | `https://api.anthropic.com`                 |
| `deepseek`          | DeepSeek OpenAI-format dialect  | `AI_MODEL`, `DEEPSEEK_API_KEY`                   | `https://api.deepseek.com`                  |
| `openrouter`        | OpenRouter dialect              | `AI_MODEL`, `OPENROUTER_API_KEY`                 | `https://openrouter.ai/api`                 |
| `ollama`            | Native Ollama adapter           | `AI_MODEL`; `OLLAMA_API_KEY` optional            | `http://127.0.0.1:11434`                    |
| `openai-compatible` | Generic configurable adapter    | `AI_MODEL`, `AI_BASE_URL`; `AI_API_KEY` optional | user-supplied                               |

`AI_BASE_URL` overrides the default base URL for the selected adapter. Do not append `/v1` blindly; each adapter builds its protocol route.

Local Ollama without an API key:

```bash
export AI_PROVIDER=ollama
export AI_MODEL=my-local-model
pnpm dev:api
```

Generic no-auth OpenAI-compatible endpoint:

```bash
export AI_PROVIDER=openai-compatible
export AI_BASE_URL=http://127.0.0.1:8080
export AI_MODEL=local-model
pnpm dev:api
```

If `AI_API_KEY` is provided, the generic adapter sends Bearer auth. The composition root assigns it a conservative capability profile (streaming enabled; tool calling, reasoning, vision, and structured output disabled). The library adapter accepts explicit capability overrides, though v1.0 does not expose overrides via env vars.

## Adapter Isolation

- OpenAI maps to the native Responses API and SSE.
- Gemini maps to native Gemini requests/streams and preserves thought signatures.
- Anthropic translates system, content, tool, and thinking blocks to the Messages API.
- DeepSeek preserves reasoning content via `providerState`.
- OpenRouter preserves reasoning details and provider routing metadata.
- Ollama talks to `/api/chat` with NDJSON streaming and requires no auth locally.
- The generic adapter supports configurable auth, headers/query params, paths, SSE/NDJSON dialects, and library-level capability flags.

None of these details leak into `apps/api` or `packages/core`.

## Structured Output and Tools

`generateStructured` selects native JSON Schema or JSON object mode based on capabilities and always parses and validates the payload locally. Provider guarantees are never treated as a substitute for local validation.

The local validator implements an explicit fail-closed subset:

- boolean schemas, `type`, `const`, `enum`, `allOf`, `anyOf`, `oneOf`
- objects: `properties`, `required`, `additionalProperties`, `minProperties`, `maxProperties`
- arrays: `items`, `minItems`, `maxItems`
- strings: `minLength`, `maxLength`, `pattern`
- numbers: `minimum`, `maximum`
- non-validating annotations: `$schema`, `$id`, `$comment`, `title`, `description`, `default`, `example`, `examples`, `deprecated`, `readOnly`, `writeOnly`

Any unsupported keyword (`$ref`, `$defs`, `not`, conditional schemas, `format`, `uniqueItems`, `contains`, `patternProperties`, `multipleOf`, exclusive bounds) fails closed with `unsupported_capability` before the transport call rather than being silently ignored.

Tool arguments are treated as untrusted external input: the calling application service must validate them against its own schema and enforce authorization.

## Streaming and Retries

Streams emit normalized `start`, `delta`, `tool`, `usage`, `end`, and `error` events. Because errors can arrive mid-stream, partial output is never treated as success. Automatic retries apply only to normalized retryable errors before the first event is yielded to the caller.

Request timeouts remain active through full JSON/SSE/NDJSON body reads, and external `AbortSignal` cancellations normalize to `aborted`. Response bodies are capped at 8 MiB (1 MiB for error bodies); oversized responses fail with `invalid_response`.

## Live Verification

Repository tests use injected/mocked transports and do not verify live vendor accounts, quotas, or regional availability. Before enabling a live model in production, verify:

- plain generation and request cancellation
- declared structured output and tool capabilities
- streaming and mid-stream error handling
- context/rate limits and `retry-after` behavior
- vendor data retention policy
- `providerState` round-trips across tool loops

Never commit live API keys into CI or test fixtures.
