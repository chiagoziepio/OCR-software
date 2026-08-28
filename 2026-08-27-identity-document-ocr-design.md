# Identity Document OCR Service Design

## Goal
Build a provider-neutral identity-document extraction service that is independently hosted, called only by the trusted application backend, and initially uses PaddleOCR with optional OpenAI vision fallback.

## Architecture
- `main-app`: Next.js 16.3 App Router. Browser uploads an image to a Next.js route handler.
- `ocr-service`: FastAPI application managed with `uv`, served by Uvicorn. It authenticates the Next.js backend via `X-OCR-Service-Key`.
- OCR providers implement one internal contract. PaddleOCR is the default provider; OpenAI is optional.
- The OCR service validates image bytes, performs OCR, classifies known documents, extracts fields using versioned document definitions, and returns a common structured response.
- The main app owns user authentication, workflow, confirmation, and persistence. The OCR service does not own application users or the application database.

## Initial document scope
- Nigeria NIN
- Nigeria Permanent Voter Card
- Nigeria Driver's Licence

The registry is versioned and extensible. Unknown documents return `unsupported` rather than being forced into a known type.

## Security
- Frontend never receives the OCR service secret.
- Main backend calls OCR service over HTTPS with `X-OCR-Service-Key`.
- OCR service compares secrets in constant time.
- Uploaded content is validated by actual image decoding, not only filename or MIME type.
- Request/job IDs support traceability and future idempotency.
- Sensitive image bytes and extracted identity values are not logged.

## Provider behavior
### PaddleOCR
- Uses PaddleOCR 3.x General OCR pipeline.
- Model loading is lazy and pipelines are cached by language/version.
- Returns OCR lines with text, score, and bounding polygons where supplied by PaddleOCR.
- Rule-based extractors map known labels and layouts to structured fields.

### OpenAI
- Optional provider using the Responses API with image input and strict JSON-schema output.
- API key remains server-side.
- Default model is configurable; recommended starting default is `gpt-5.6-terra` for cost/capability balance.
- The model is instructed to return null rather than guess unreadable identity values.

## Image validation
- JPEG, PNG, WebP only.
- Configurable maximum byte size (default 8 MiB).
- Configurable minimum dimensions (default 480x300).
- Pillow verifies decodability and converts orientation metadata.

## Response contract
Every provider is normalized to:
- job ID
- status
- provider
- document classification
- extracted fields
- raw OCR lines when available
- warnings
- manual-review flag

## Testing
- Unit tests for service authentication.
- Unit tests for actual image validation.
- Unit tests for Nigerian document extraction from deterministic OCR lines.
- API route tests using dependency-injected fake OCR provider (no model download required).
- Next.js unit tests for browser/server file validation and OCR client behavior.
- Real PaddleOCR model smoke test is opt-in because it downloads model weights and requires PaddlePaddle.
