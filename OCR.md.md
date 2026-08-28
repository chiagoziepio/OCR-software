# Identity OCR Service

Independent FastAPI service for identity-document OCR and structured extraction.

## Stack

- Python 3.12
- FastAPI + Uvicorn
- uv for dependency/project management
- PaddleOCR 3.7.0 + PaddlePaddle 3.3.1 as the default self-hosted provider
- Optional OpenAI provider behind the same internal interface

## Why one Uvicorn worker by default?

OCR models are memory-heavy. Multiple Uvicorn workers each load their own model copy. Start with one process per container and scale containers/instances horizontally after measuring CPU/GPU and memory usage.

## Setup with PaddleOCR

```bash
cp .env.example .env
# Set OCR_SERVICE_SECRET to a long random value.
uv sync --extra paddle --extra dev
uv run uvicorn identity_ocr.main:app --reload --host 0.0.0.0 --port 8000
```

The first PaddleOCR inference may download model files if they are not already present. For production, bake/cache required models as part of your deployment process rather than relying on a first-user request.

## Optional OpenAI provider

```bash
uv sync --extra openai --extra dev
```

Then configure:

```env
OCR_PROVIDER=openai
OPENAI_API_KEY=...
OPENAI_MODEL=gpt-5.6-terra
```

PaddleOCR remains the default. The OpenAI SDK is imported lazily, so Paddle-only deployments do not need the OpenAI extra.

## API

### Health

```http
GET /health
```

### Extract identity document

```http
POST /v1/ocr/extract
X-OCR-Service-Key: <shared backend service secret>
Content-Type: multipart/form-data
```

Multipart fields:

- `file` — JPEG, PNG, or WebP image
- `job_id` — unique tracing/request identifier supplied by the main backend
- `country` — optional ISO-like hint, e.g. `NG`
- `document_type` — optional: `nin`, `voter_card`, `drivers_licence`
- `document_side` — `front`, `back`, or `unknown`
- `language` — optional PaddleOCR language hint

Duplicate/idempotent job handling should live in your main backend or a shared persistent job store once retries/queues are introduced.

The response schema is provider-neutral and includes classification, extracted fields, raw OCR lines, confidence values, warnings, and whether manual review is required.

## Security boundary

This service should be called by the trusted Next.js server/backend, not directly by browser code. `OCR_SERVICE_SECRET` is compared server-side and should never be exposed through a `NEXT_PUBLIC_*` environment variable.

For production, also use HTTPS, network/firewall restrictions, rate limiting at the reverse proxy/API gateway, secret rotation, and private networking when available.

## Tests

```bash
uv run pytest
uv run ruff check .
```

Provider unit tests do not require downloading Paddle models. Add representative, consented/synthetic document fixtures for accuracy evaluation separately from unit tests.

## Current extraction scope

Rule-based structured extraction is registered for initial Nigerian document families:

- NIN
- Permanent Voter Card
- Driver's Licence

Unknown layouts return `unsupported` rather than being forced into the closest known document. Add country/version-specific extractors as the document registry grows.
