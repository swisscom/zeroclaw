# Swiss AI Platform

ZeroClaw supports Swiss AI Platform through the built-in `swiss-ai-platform`
provider. It uses the OpenAI-compatible provider path with a stable provider
ID for tenant-specific Swiss AI Platform endpoints.

## Configuration

Use this provider when your Swiss AI Platform endpoint is OpenAI-compatible and
you want to keep the endpoint URL separate from the provider ID.

```toml
default_provider = "swiss-ai-platform"
api_url = "https://api.swisscom.com/layer/your-scope/your-model/v1"
api_key = "your-swiss-ai-platform-key"
default_model = "your-model-name"
default_temperature = 0.7
```

The provider also accepts the alias `swiss_ai_platform`.

Swiss AI Platform Whisper transcription uses a separate STT configuration and
does not reuse the chat-completions credential automatically.

## Environment Variables

Credential resolution uses this order:

1. Explicit `api_key` from config or CLI
2. `SWISS_AI_PLATFORM_API_KEY`
3. `ZEROCLAW_API_KEY`
4. `API_KEY`

You can provide the endpoint through config or the environment:

```bash
export SWISS_AI_PLATFORM_API_URL="https://api.swisscom.com/layer/your-scope/your-model/v1"
export SWISS_AI_PLATFORM_API_KEY="your-swiss-ai-platform-key"
zeroclaw agent -m "hello"
```

## Whisper Transcription

If you also want Swiss AI Platform Whisper for channel voice transcription, use
a separate STT provider block and a separate API key:

```toml
[transcription]
enabled = true
default_provider = "swiss_ai_platform"

[transcription.swiss_ai_platform]
api_key = "your-swiss-ai-platform-whisper-key"
host = "https://api.swisscom.com/layer/swiss-ai-platform/whisper"
model = "Systran/faster-whisper-large-v3"
```

Environment variable alternative:

```bash
export SWISS_AI_PLATFORM_WHISPER_API_KEY="your-swiss-ai-platform-whisper-key"
export SWISS_AI_PLATFORM_WHISPER_HOST="https://api.swisscom.com/layer/swiss-ai-platform/whisper"
```

ZeroClaw posts Whisper requests to:

```text
${SWISS_AI_PLATFORM_WHISPER_HOST:-https://api.swisscom.com/layer/swiss-ai-platform/whisper}/v1/audio/transcriptions
```

Important:

- `SWISS_AI_PLATFORM_API_KEY` is for the regular OpenAI-compatible LLM provider.
- `SWISS_AI_PLATFORM_WHISPER_API_KEY` is for Swiss AI Platform Whisper STT.
- `SWISS_AI_PLATFORM_WHISPER_HOST` overrides only the Whisper host, not the LLM `api_url`.

## Optional Settings

If your gateway requires custom headers:

```toml
[extra_headers]
X-Project = "my-project"
X-Workspace = "prod"
```

If the gateway exposes a non-standard chat path:

```toml
api_path = "/v2/chat/completions"
```

If the backend needs more time:

```toml
provider_timeout_secs = 300
```

## Verify Setup

```bash
zeroclaw providers
zeroclaw status
zeroclaw agent -m "Reply with: setup ok"
```

If the endpoint implements model listing:

```bash
zeroclaw models refresh --provider swiss-ai-platform
zeroclaw models list --provider swiss-ai-platform
```

## Troubleshooting

If ZeroClaw reports that Swiss AI Platform requires `api_url` or
`SWISS_AI_PLATFORM_API_URL`, set one of those values before starting the agent.

For `401` or `403` responses, verify the API key, confirm the endpoint expects
Bearer authentication, and add any gateway-specific headers via
`[extra_headers]`.

For model-not-found errors, check the exact model ID exposed by your tenant
endpoint. If `/models` is unavailable, test a minimal request against
`/chat/completions` with `curl` and inspect the provider response.
