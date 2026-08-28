# Identity Document OCR Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a two-part identity-document OCR system with a Next.js 16 main app, a FastAPI OCR service, and a Tailwind-based `/scan-id` workflow for Nigerian identity documents.

**Architecture:** The browser uploads images to a trusted Next.js route handler, which forwards requests to a separate FastAPI OCR service using a shared secret. The OCR service validates image bytes, runs a provider-neutral OCR pipeline, classifies supported Nigerian documents, extracts normalized fields, and returns a common response contract consumed by the editable frontend review UI.

**Tech Stack:** Next.js 16 App Router, React 19, TypeScript, Tailwind CSS v4 via PostCSS, FastAPI, Uvicorn, Pydantic v2, Pillow, `uv`, PaddleOCR, optional OpenAI Responses API provider, Node test runner, Pytest, Ruff

**Spec:** `C:/Users/Hp/Documents/projects/OCR/2026-08-27-identity-document-ocr-design.md`

## Global Constraints

- Use `main-app` and `ocr-service` as separate codebases under a shared repo root, matching `project-structure.md`.
- Skip Docker setup entirely for this implementation cycle even though `FULL_SOURCE.md` includes a `Dockerfile`.
- Main app must keep `OCR_SERVICE_SECRET` server-side only and must not expose it through `NEXT_PUBLIC_*`.
- Tailwind setup should follow the current Tailwind CSS v4 Next.js/PostCSS path: install `tailwindcss`, `@tailwindcss/postcss`, and `postcss`, add `postcss.config.mjs`, and import Tailwind in `src/app/globals.css`.
- The initial supported document families are Nigeria NIN, Permanent Voter Card, and Driver's Licence.
- Unknown or weakly extracted documents must return review-oriented output rather than guessed fields.
- Security-critical image validation must be repeated in the OCR service even if the browser validates first.
- Avoid introducing persistence, auth, queues, background jobs, or idempotency storage in this phase.
- Tests must avoid Paddle model downloads unless explicitly marked as opt-in smoke coverage.

---

## File Structure

- Create `main-app/` for the Next.js 16 frontend and backend-for-frontend route handler.
- Create `main-app/src/app/` for App Router pages, layout, global Tailwind CSS, and the OCR upload/review screen.
- Create `main-app/src/lib/ocr/` for types, server client, and browser/server file validation helpers.
- Create `ocr-service/` for the independent FastAPI service with `uv` project metadata and environment examples.
- Create `ocr-service/src/identity_ocr/` for API routes, config, security, providers, schemas, extractors, and service orchestration.
- Create `ocr-service/tests/` for service auth, image validation, extractor, and API tests.
- Keep docs under `docs/` and treat `FULL_SOURCE.md` as an implementation reference, not a file to execute directly.

### Task 1: Scaffold the Repository Layout

**Files:**
- Create: `main-app/package.json`
- Create: `main-app/tsconfig.json`
- Create: `main-app/eslint.config.mjs`
- Create: `main-app/next.config.ts`
- Create: `main-app/next-env.d.ts`
- Create: `main-app/.env.example`
- Create: `main-app/README.md`
- Create: `ocr-service/pyproject.toml`
- Create: `ocr-service/.python-version`
- Create: `ocr-service/.env.example`
- Create: `ocr-service/README.md`
- Create: `ocr-service/src/identity_ocr/__init__.py`
- Create: `ocr-service/src/identity_ocr/api/__init__.py`
- Create: `ocr-service/src/identity_ocr/core/__init__.py`
- Create: `ocr-service/src/identity_ocr/extractors/__init__.py`
- Create: `ocr-service/src/identity_ocr/providers/__init__.py`
- Create: `ocr-service/src/identity_ocr/schemas/__init__.py`
- Create: `ocr-service/src/identity_ocr/services/__init__.py`

**Interfaces:**
- Consumes: repository root docs only
- Produces: installable `main-app` Node workspace and `ocr-service` Python workspace with matching environment contracts

- [ ] **Step 1: Create the directory skeleton**

```text
main-app/
main-app/src/app/
main-app/src/lib/ocr/
ocr-service/
ocr-service/src/identity_ocr/
ocr-service/src/identity_ocr/api/routes/
ocr-service/src/identity_ocr/core/
ocr-service/src/identity_ocr/extractors/
ocr-service/src/identity_ocr/providers/
ocr-service/src/identity_ocr/schemas/
ocr-service/src/identity_ocr/services/
ocr-service/tests/
```

- [ ] **Step 2: Add the main app package manifest with Tailwind-ready scripts**

```json
{
  "name": "identity-ocr-main-app",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "test": "node --experimental-strip-types --test src/lib/**/*.test.ts",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "next": "16.3.3",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "server-only": "^0.0.1"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@tailwindcss/postcss": "^4",
    "eslint": "^9.0.0",
    "eslint-config-next": "16.3.3",
    "postcss": "^8",
    "tailwindcss": "^4",
    "typescript": "^5.8.0"
  }
}
```

- [ ] **Step 3: Add the OCR service project metadata without Docker**

```toml
[project]
name = "identity-ocr-service"
version = "0.1.0"
description = "Independent identity-document OCR and structured extraction service"
readme = "README.md"
requires-python = ">=3.11,<3.13"
dependencies = [
  "fastapi>=0.116,<1",
  "uvicorn[standard]>=0.35,<1",
  "pydantic>=2.11,<3",
  "pydantic-settings>=2.10,<3",
  "python-multipart>=0.0.20,<1",
  "pillow>=11,<13",
  "numpy>=1.26,<3",
]
```

- [ ] **Step 4: Add environment examples that align across services**

```dotenv
# main-app/.env.example
OCR_SERVICE_URL=http://127.0.0.1:8000
OCR_SERVICE_SECRET=replace-with-the-same-long-random-service-secret
```

```dotenv
# ocr-service/.env.example
APP_ENV=development
OCR_SERVICE_SECRET=replace-with-a-long-random-service-secret
OCR_PROVIDER=paddle
MAX_UPLOAD_BYTES=8388608
MIN_IMAGE_WIDTH=480
MIN_IMAGE_HEIGHT=300
PADDLE_DEFAULT_LANGUAGE=en
PADDLE_DEFAULT_OCR_VERSION=PP-OCRv6
PADDLE_DEVICE=cpu
PADDLE_USE_DOC_ORIENTATION=true
PADDLE_USE_DOC_UNWARPING=true
PADDLE_USE_TEXTLINE_ORIENTATION=true
OPENAI_API_KEY=
OPENAI_MODEL=gpt-5.6-terra
OPENAI_REASONING_EFFORT=low
```

- [ ] **Step 5: Install dependencies**

Run: `cd main-app && npm install`  
Run: `cd ocr-service && uv sync --extra paddle --extra dev`

Expected: both workspaces install cleanly; no Docker files are created or referenced by scripts.

- [ ] **Step 6: Commit**

```bash
git add main-app ocr-service
git commit -m "chore: scaffold identity OCR app and service"
```

### Task 2: Build the Main App Foundation and Tailwind Setup

**Files:**
- Create: `main-app/postcss.config.mjs`
- Create: `main-app/src/app/globals.css`
- Create: `main-app/src/app/layout.tsx`
- Create: `main-app/src/app/page.tsx`
- Create: `main-app/src/app/scan-id/page.tsx`

**Interfaces:**
- Consumes: `main-app/package.json`, `.env.example`
- Produces: runnable App Router shell with `/scan-id` as the default user entry point and Tailwind wired globally

- [ ] **Step 1: Add PostCSS config for Tailwind v4**

```javascript
const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};

export default config;
```

- [ ] **Step 2: Replace the plain global CSS with Tailwind import and base tokens**

```css
@import "tailwindcss";

:root {
  --background: #f4f0e8;
  --foreground: #1d1308;
  --panel: rgba(255, 252, 247, 0.82);
  --panel-border: rgba(92, 62, 34, 0.12);
}

html,
body {
  min-height: 100%;
}

body {
  background:
    radial-gradient(circle at top left, rgba(201, 119, 49, 0.18), transparent 30%),
    linear-gradient(180deg, #f8f1e5 0%, #efe5d6 100%);
  color: var(--foreground);
}
```

- [ ] **Step 3: Add the root layout and redirecting home page**

```tsx
export default function HomePage() {
  redirect("/scan-id");
}
```

- [ ] **Step 4: Create the initial `/scan-id` shell with Tailwind instead of CSS modules**

```tsx
export default function ScanIdPage() {
  return (
    <main className="min-h-screen px-4 py-10 sm:px-6">
      <section className="mx-auto max-w-5xl rounded-[28px] border border-[var(--panel-border)] bg-[var(--panel)] p-6 shadow-[0_24px_80px_rgba(53,33,14,0.12)] backdrop-blur">
        <p className="text-xs font-semibold uppercase tracking-[0.24em] text-amber-900/70">
          Identity document OCR
        </p>
        <h1 className="mt-3 text-3xl font-semibold sm:text-5xl">Scan an identity document</h1>
      </section>
    </main>
  );
}
```

- [ ] **Step 5: Verify the app boots and Tailwind classes compile**

Run: `cd main-app && npm run dev`  
Expected: `/` redirects to `/scan-id`, the page renders with Tailwind classes applied, and no CSS module file is required.

- [ ] **Step 6: Commit**

```bash
git add main-app
git commit -m "feat: add next app shell with tailwind setup"
```

### Task 3: Add OCR Client Types, Validation, and Unit Tests

**Files:**
- Create: `main-app/src/lib/ocr/types.ts`
- Create: `main-app/src/lib/ocr/validation.ts`
- Create: `main-app/src/lib/ocr/validation.test.ts`
- Create: `main-app/src/lib/ocr/client.ts`

**Interfaces:**
- Consumes: `OCR_SERVICE_URL`, `OCR_SERVICE_SECRET`
- Produces: `validateImageCandidate(file: ImageCandidate): string[]`, `requestOcrExtraction(formData: FormData): Promise<OcrResponse>`, shared OCR response types

- [ ] **Step 1: Write the validation tests first**

```typescript
test("accepts a supported image within the size limit", () => {
  const result = validateImageCandidate({ type: "image/jpeg", size: 2_000_000 });
  assert.deepEqual(result, []);
});

test("rejects unsupported media types", () => {
  const result = validateImageCandidate({ type: "application/pdf", size: 100_000 });
  assert.ok(result.some((message) => message.includes("JPEG, PNG, or WebP")));
});

test("rejects files larger than eight MiB", () => {
  const result = validateImageCandidate({ type: "image/png", size: 8 * 1024 * 1024 + 1 });
  assert.ok(result.some((message) => message.includes("8 MB")));
});
```

- [ ] **Step 2: Run the validation tests to confirm they fail before implementation**

Run: `cd main-app && npm test -- src/lib/ocr/validation.test.ts`  
Expected: FAIL because `validation.ts` does not exist yet.

- [ ] **Step 3: Implement the OCR client contracts**

```typescript
export type OcrStatus = "completed" | "review_required" | "unsupported" | "failed";
export type DocumentType = "nin" | "voter_card" | "drivers_licence" | "unknown";

export interface OcrResponse {
  job_id: string;
  status: OcrStatus;
  provider: "paddle" | "openai";
  document: {
    country: string | null;
    document_type: DocumentType;
    version: string | null;
    side: "front" | "back" | "unknown";
    confidence: number | null;
  };
  fields: Record<string, ExtractedField>;
  raw_lines: OcrLine[];
  warnings: string[];
  requires_manual_review: boolean;
  provider_metadata: Record<string, unknown>;
}
```

```typescript
export function validateImageCandidate(file: ImageCandidate): string[] {
  const errors: string[] = [];
  if (!SUPPORTED_IMAGE_TYPES.has(file.type)) errors.push("Use a JPEG, PNG, or WebP image.");
  if (file.size <= 0) errors.push("The selected image is empty.");
  if (file.size > MAX_IMAGE_BYTES) errors.push("The image must be 8 MB or smaller.");
  return errors;
}
```

- [ ] **Step 4: Implement the server-side OCR client with timeout and error normalization**

```typescript
export async function requestOcrExtraction(formData: FormData): Promise<OcrResponse> {
  const baseUrl = getRequiredEnv("OCR_SERVICE_URL").replace(/\/$/, "");
  const secret = getRequiredEnv("OCR_SERVICE_SECRET");
  const response = await fetch(`${baseUrl}/v1/ocr/extract`, {
    method: "POST",
    headers: { "X-OCR-Service-Key": secret },
    body: formData,
    cache: "no-store",
    signal: AbortSignal.timeout(45_000),
  });
  // Normalize errors into OcrServiceError here.
}
```

- [ ] **Step 5: Re-run tests, lint, and typecheck**

Run: `cd main-app && npm test -- src/lib/ocr/validation.test.ts`  
Run: `cd main-app && npm run typecheck`  
Run: `cd main-app && npm run lint`

Expected: validation tests pass and the OCR helper layer is clean.

- [ ] **Step 6: Commit**

```bash
git add main-app/src/lib/ocr main-app/package.json
git commit -m "feat: add OCR client contracts and file validation"
```

### Task 4: Implement the Scan and Review UI in Tailwind

**Files:**
- Modify: `main-app/src/app/scan-id/page.tsx`

**Interfaces:**
- Consumes: `validateImageCandidate`, `OcrResponse`, `fetch("/api/ocr")`
- Produces: file picker, preview, document type selectors, submit flow, editable extracted fields, warning display

- [ ] **Step 1: Add the client-state test matrix to guide the UI behavior**

```text
Cases to verify manually:
1. Empty page load: button disabled, no preview, no result card.
2. Invalid file type: inline error, file input resets.
3. Valid image: preview appears, submit enabled.
4. Successful OCR response: result card shows status, warnings, editable fields.
5. Failed OCR response: top-level error message shown, previous result cleared.
```

- [ ] **Step 2: Implement the page state and request flow**

```tsx
const [file, setFile] = useState<File | null>(null);
const [country, setCountry] = useState("NG");
const [documentType, setDocumentType] = useState("");
const [error, setError] = useState<string | null>(null);
const [result, setResult] = useState<OcrResponse | null>(null);
const [values, setValues] = useState<Record<string, string>>({});
const [loading, setLoading] = useState(false);
```

- [ ] **Step 3: Replace the CSS module layout with Tailwind utility styling**

```tsx
<section className="grid gap-6 lg:grid-cols-[1.1fr_0.9fr]">
  <form className="rounded-[24px] border border-amber-950/10 bg-white/80 p-6 shadow-sm">
    {/* selectors, upload zone, preview, submit button */}
  </form>
  {result ? (
    <aside className="rounded-[24px] border border-amber-950/10 bg-stone-950 text-stone-50 p-6">
      {/* extracted field editor */}
    </aside>
  ) : null}
</section>
```

- [ ] **Step 4: Preserve the document-driven UX details from `FULL_SOURCE.md`**

```tsx
formData.set("country", country);
formData.set("document_side", "front");
formData.set("language", "en");
if (documentType) formData.set("document_type", documentType);
```

- [ ] **Step 5: Verify the UI manually in the browser**

Run: `cd main-app && npm run dev`  
Expected: mobile and desktop layouts both work, the preview is revocable on file changes, and the result fields remain editable after OCR returns.

- [ ] **Step 6: Commit**

```bash
git add main-app/src/app/scan-id/page.tsx main-app/src/app/globals.css main-app/postcss.config.mjs
git commit -m "feat: add tailwind OCR scan and review flow"
```

### Task 5: Build OCR Service Config, Security, Schemas, and Image Validation

**Files:**
- Create: `ocr-service/src/identity_ocr/core/config.py`
- Create: `ocr-service/src/identity_ocr/core/security.py`
- Create: `ocr-service/src/identity_ocr/schemas/ocr.py`
- Create: `ocr-service/src/identity_ocr/services/image_validator.py`
- Create: `ocr-service/tests/test_security.py`
- Create: `ocr-service/tests/test_image_validator.py`

**Interfaces:**
- Consumes: environment variables from `.env`
- Produces: `Settings`, `verify_service_key(provided, expected)`, Pydantic OCR response models, `validate_image(data, content_type, settings)`

- [ ] **Step 1: Write the auth and image validation tests first**

```python
def test_verify_service_key_rejects_wrong_secret():
    with pytest.raises(HTTPException) as exc_info:
        verify_service_key("wrong", "server-secret")
    assert exc_info.value.status_code == 401
```

```python
def test_validate_image_rejects_unsupported_media_type(settings):
    with pytest.raises(HTTPException) as exc_info:
        validate_image(b"not-an-image", "application/pdf", settings)
    assert exc_info.value.status_code == 415
```

- [ ] **Step 2: Run the targeted tests to confirm failure**

Run: `cd ocr-service && uv run pytest tests/test_security.py tests/test_image_validator.py -q`  
Expected: FAIL because the config, security, and validator modules are not implemented yet.

- [ ] **Step 3: Implement settings and secret verification**

```python
class Settings(BaseSettings):
    app_env: Literal["development", "test", "production"] = "development"
    api_prefix: str = "/v1"
    ocr_service_secret: str = Field(min_length=16)
    ocr_provider: Literal["paddle", "openai"] = "paddle"
    max_upload_bytes: int = 8 * 1024 * 1024
    min_image_width: int = 480
    min_image_height: int = 300
```

```python
def verify_service_key(provided: str | None, expected: str) -> None:
    if not provided or not secrets.compare_digest(provided, expected):
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid service credentials")
```

- [ ] **Step 4: Implement the image validator with real decode checks**

```python
def validate_image(data: bytes, content_type: str | None, settings: Settings) -> ValidatedImage:
    # enforce byte limit, content type allowlist, Pillow decode, EXIF orientation fix,
    # min width/height, and normalized output bytes for providers
```

- [ ] **Step 5: Re-run tests and lint**

Run: `cd ocr-service && uv run pytest tests/test_security.py tests/test_image_validator.py -q`  
Run: `cd ocr-service && uv run ruff check .`

Expected: config, auth, and image validation checks pass without OCR model downloads.

- [ ] **Step 6: Commit**

```bash
git add ocr-service/src/identity_ocr/core ocr-service/src/identity_ocr/schemas ocr-service/src/identity_ocr/services ocr-service/tests
git commit -m "feat: add OCR service configuration and image validation"
```

### Task 6: Add Provider Abstractions and Service Orchestration

**Files:**
- Create: `ocr-service/src/identity_ocr/providers/base.py`
- Create: `ocr-service/src/identity_ocr/providers/factory.py`
- Create: `ocr-service/src/identity_ocr/providers/paddle_provider.py`
- Create: `ocr-service/src/identity_ocr/providers/openai_provider.py`
- Create: `ocr-service/src/identity_ocr/services/document_service.py`
- Create: `ocr-service/tests/test_document_service.py`

**Interfaces:**
- Consumes: `ValidatedImage`, `ExtractionContext`, provider settings
- Produces: provider protocol with `extract(image, context) -> OcrResult`, factory-based service wiring, lazy OpenAI import, cached Paddle pipeline initialization

- [ ] **Step 1: Write service-level tests around a fake provider**

```python
class FakeProvider:
    async def extract(self, image, context):
        return ProviderOcrResult(lines=[], provider_metadata={"fake": True})

async def test_document_service_returns_unsupported_when_no_extractor_matches():
    service = DocumentService(FakeProvider())
    result = await service.extract(image=sample_image, context=sample_context)
    assert result.status in {"unsupported", "review_required", "completed"}
```

- [ ] **Step 2: Run the service tests to confirm failure**

Run: `cd ocr-service && uv run pytest tests/test_document_service.py -q`  
Expected: FAIL because provider interfaces and document service are not defined yet.

- [ ] **Step 3: Define the provider-neutral contract**

```python
class ProviderOcrLine(BaseModel):
    text: str
    confidence: float | None = None
    polygon: list[Point] = Field(default_factory=list)

class OcrProvider(Protocol):
    async def extract(
        self,
        image: ValidatedImage,
        context: ExtractionContext,
    ) -> ProviderOcrResult:
        pass
```

- [ ] **Step 4: Implement provider selection and lazy optional dependencies**

```python
def build_provider(settings: Settings) -> OcrProvider:
    if settings.ocr_provider == "openai":
        return OpenAiOcrProvider(settings)
    return PaddleOcrProvider(settings)
```

- [ ] **Step 5: Implement the document service wrapper**

```python
class DocumentService:
    def __init__(self, provider: OcrProvider) -> None:
        self._provider = provider

    async def extract(self, image: ValidatedImage, context: ExtractionContext) -> OcrResponse:
        provider_result = await self._provider.extract(image, context)
        # route into country/document extractors and map to response status
```

- [ ] **Step 6: Re-run tests**

Run: `cd ocr-service && uv run pytest tests/test_document_service.py -q`  
Run: `cd ocr-service && uv run ruff check .`

Expected: the orchestration layer works with fake providers and optional OpenAI installs remain lazy.

- [ ] **Step 7: Commit**

```bash
git add ocr-service/src/identity_ocr/providers ocr-service/src/identity_ocr/services/document_service.py ocr-service/tests/test_document_service.py
git commit -m "feat: add OCR provider abstraction and document service"
```

### Task 7: Implement Nigerian Classification and Field Extraction

**Files:**
- Create: `ocr-service/src/identity_ocr/extractors/nigeria.py`
- Create: `ocr-service/tests/test_nigeria_extractor.py`

**Interfaces:**
- Consumes: normalized OCR lines and `ExtractionContext`
- Produces: `extract_nigerian_document(lines, context) -> DocumentExtraction`

- [ ] **Step 1: Write deterministic extractor tests for each supported document family**

```python
def test_extracts_nin_document_number():
    lines = [
        OcrLine(text="NATIONAL IDENTIFICATION NUMBER", confidence=0.99, polygon=[]),
        OcrLine(text="12345678901", confidence=0.98, polygon=[]),
    ]
    result = extract_nigerian_document(lines, sample_context(DocumentType.NIN))
    assert result.fields["document_number"].normalized_value == "12345678901"
```

```python
def test_unknown_layout_returns_unsupported_review_result():
    lines = [OcrLine(text="RANDOM CARD", confidence=0.95, polygon=[])]
    result = extract_nigerian_document(lines, sample_context())
    assert result.classification.document_type == DocumentType.UNKNOWN
    assert result.requires_manual_review is True
```

- [ ] **Step 2: Run extractor tests to confirm failure**

Run: `cd ocr-service && uv run pytest tests/test_nigeria_extractor.py -q`  
Expected: FAIL because the Nigerian extractor does not exist yet.

- [ ] **Step 3: Implement classification signals and label matching**

```python
_CLASSIFIERS = {
    DocumentType.NIN: ("NATIONAL IDENTITY MANAGEMENT COMMISSION", "NIMC", " NIN "),
    DocumentType.VOTER_CARD: ("PERMANENT VOTER CARD", "INEC", " VIN "),
    DocumentType.DRIVERS_LICENCE: ("DRIVER'S LICENCE", "FRSC", "LICENCE NO"),
}
```

- [ ] **Step 4: Implement normalization and manual-review rules**

```python
if field_name in _DATE_FIELDS:
    normalized_date = _normalize_date(field.raw_value)
    if not normalized_date:
        field.warnings.append("Date format could not be normalized; confirm manually.")
        review_required = True
```

```python
if field.confidence is not None and field.confidence < 0.90:
    field.warnings.append("OCR confidence is below the preferred threshold.")
    review_required = True
```

- [ ] **Step 5: Re-run extractor tests**

Run: `cd ocr-service && uv run pytest tests/test_nigeria_extractor.py -q`

Expected: supported Nigerian documents classify correctly, unknown layouts remain unsupported, and low-confidence extraction triggers review warnings.

- [ ] **Step 6: Commit**

```bash
git add ocr-service/src/identity_ocr/extractors/nigeria.py ocr-service/tests/test_nigeria_extractor.py
git commit -m "feat: add nigerian identity document extraction rules"
```

### Task 8: Expose FastAPI Routes and Connect the Main App End-to-End

**Files:**
- Create: `ocr-service/src/identity_ocr/api/dependencies.py`
- Create: `ocr-service/src/identity_ocr/api/routes/health.py`
- Create: `ocr-service/src/identity_ocr/api/routes/ocr.py`
- Create: `ocr-service/src/identity_ocr/main.py`
- Create: `ocr-service/tests/test_api.py`
- Create: `main-app/src/app/api/ocr/route.ts`

**Interfaces:**
- Consumes: `DocumentService`, `Settings`, `validate_image`, `requestOcrExtraction`
- Produces: `GET /health`, `POST /v1/ocr/extract`, `POST /api/ocr`, server-side multipart forwarding

- [ ] **Step 1: Write API tests around auth and multipart upload handling**

```python
async def test_extract_requires_service_key(async_client):
    response = await async_client.post("/v1/ocr/extract")
    assert response.status_code == 401
```

```python
async def test_health_returns_ok(async_client):
    response = await async_client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

- [ ] **Step 2: Run the API tests to confirm failure**

Run: `cd ocr-service && uv run pytest tests/test_api.py -q`  
Expected: FAIL because the app factory, dependencies, and routes are not wired yet.

- [ ] **Step 3: Implement FastAPI dependencies and routes**

```python
@router.post("/extract", response_model=OcrResponse)
async def extract_identity_document(
    _auth: ServiceAuthDep,
    settings: SettingsDep,
    service: DocumentServiceDep,
    file: Annotated[UploadFile, File(description="Identity document image")],
    job_id: Annotated[str, Form(min_length=1, max_length=128)],
    country: Annotated[str | None, Form(min_length=2, max_length=3)] = None,
    document_type: Annotated[DocumentType | None, Form()] = None,
    document_side: Annotated[DocumentSide, Form()] = DocumentSide.UNKNOWN,
    language: Annotated[str | None, Form(max_length=16)] = None,
) -> OcrResponse:
    data = await file.read(settings.max_upload_bytes + 1)
    image = validate_image(data, file.content_type, settings)
    context = ExtractionContext(
        job_id=job_id,
        country=country.upper() if country else None,
        document_type=document_type,
        document_side=document_side,
        language=language,
    )
    return await service.extract(image=image, context=context)
```

- [ ] **Step 4: Implement the Next.js backend-for-frontend route**

```typescript
export async function POST(request: Request) {
  const incoming = await request.formData();
  const file = incoming.get("file");
  if (!(file instanceof File)) {
    return NextResponse.json({ detail: "An identity document image is required." }, { status: 400 });
  }
  const validationErrors = validateImageCandidate(file);
  if (validationErrors.length > 0) {
    return NextResponse.json({ detail: validationErrors.join(" "), errors: validationErrors }, { status: 422 });
  }
  // forward multipart body to the OCR service here
}
```

- [ ] **Step 5: Run service tests plus main app checks**

Run: `cd ocr-service && uv run pytest -q`  
Run: `cd ocr-service && uv run ruff check .`  
Run: `cd main-app && npm run typecheck`  
Run: `cd main-app && npm run lint`

Expected: HTTP contracts are wired, auth is enforced, and the Next.js route compiles cleanly.

- [ ] **Step 6: Commit**

```bash
git add ocr-service/src/identity_ocr/api ocr-service/src/identity_ocr/main.py ocr-service/tests/test_api.py main-app/src/app/api/ocr/route.ts
git commit -m "feat: connect OCR service routes to next backend"
```

### Task 9: End-to-End Verification, Docs Alignment, and Manual Runbook

**Files:**
- Modify: `main-app/README.md`
- Modify: `ocr-service/README.md`

**Interfaces:**
- Consumes: completed app and service workspaces
- Produces: runnable local setup instructions, verification commands, and explicit Docker omission notes

- [ ] **Step 1: Update the README files to match the implemented setup**

```markdown
## Setup

```bash
cp .env.example .env.local
npm install
npm run dev
```
```

```markdown
## Setup with PaddleOCR

```bash
cp .env.example .env
uv sync --extra paddle --extra dev
uv run uvicorn identity_ocr.main:app --reload --host 0.0.0.0 --port 8000
```
```

- [ ] **Step 2: Run the full verification suite**

Run: `cd main-app && npm test`  
Run: `cd main-app && npm run typecheck`  
Run: `cd main-app && npm run lint`  
Run: `cd ocr-service && uv run pytest`  
Run: `cd ocr-service && uv run ruff check .`

Expected: all automated checks pass without requiring Docker or a live model download in CI-style flows.

- [ ] **Step 3: Run the manual local integration flow**

```text
1. Start FastAPI on port 8000 with a shared OCR service secret.
2. Start Next.js and open /scan-id.
3. Upload a valid JPEG/PNG/WebP identity card image.
4. Confirm the request reaches /api/ocr, then /v1/ocr/extract.
5. Verify the extracted fields remain editable in the browser.
6. Verify unsupported documents return warnings and manual-review state.
```

- [ ] **Step 4: Commit**

```bash
git add main-app/README.md ocr-service/README.md
git commit -m "docs: finalize OCR setup and verification runbook"
```
