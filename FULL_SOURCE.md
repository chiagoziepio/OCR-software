# Identity Document OCR — Full Source

## `ocr-service/.env.example`

```dotenv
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

# Only required when OCR_PROVIDER=openai
OPENAI_API_KEY=
OPENAI_MODEL=gpt-5.6-terra
OPENAI_REASONING_EFFORT=low
```

## `ocr-service/.python-version`

```text
3.12
```

## `ocr-service/Dockerfile`

```dockerfile
FROM python:3.12-slim AS runtime

COPY --from=ghcr.io/astral-sh/uv:0.12.5 /uv /uvx /bin/

WORKDIR /app
ENV PYTHONUNBUFFERED=1 \
    UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy

COPY pyproject.toml README.md .python-version ./
COPY src ./src

RUN uv sync --no-dev --extra paddle

ENV PATH="/app/.venv/bin:$PATH"
EXPOSE 8000

CMD ["uvicorn", "identity_ocr.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
```

## `ocr-service/README.md`

```markdown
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
```

## `ocr-service/pyproject.toml`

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

[project.optional-dependencies]
paddle = [
  "paddleocr==3.7.0",
  "paddlepaddle==3.3.1",
]
openai = [
  "openai>=1.100,<3",
]
dev = [
  "httpx>=0.28,<1",
  "pytest>=8.4,<9",
  "pytest-asyncio>=1,<2",
  "ruff>=0.12,<1",
]

[build-system]
requires = ["uv_build>=0.12.5,<0.13"]
build-backend = "uv_build"

[tool.uv.build-backend]
module-name = "identity_ocr"
module-root = "src"

[tool.pytest.ini_options]
addopts = "-q"
testpaths = ["tests"]

[tool.ruff]
target-version = "py311"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]
```

## `ocr-service/src/identity_ocr/__init__.py`

```python

```

## `ocr-service/src/identity_ocr/api/__init__.py`

```python

```

## `ocr-service/src/identity_ocr/api/dependencies.py`

```python
from functools import lru_cache
from typing import Annotated

from fastapi import Depends, Header

from identity_ocr.core.config import Settings, get_settings
from identity_ocr.core.security import verify_service_key
from identity_ocr.providers.factory import build_provider
from identity_ocr.services.document_service import DocumentService


SettingsDep = Annotated[Settings, Depends(get_settings)]


def require_service_key(
    settings: SettingsDep,
    x_ocr_service_key: Annotated[str | None, Header(alias="X-OCR-Service-Key")] = None,
) -> None:
    verify_service_key(x_ocr_service_key, settings.ocr_service_secret)


@lru_cache(maxsize=1)
def get_document_service() -> DocumentService:
    settings = get_settings()
    return DocumentService(build_provider(settings))


DocumentServiceDep = Annotated[DocumentService, Depends(get_document_service)]
ServiceAuthDep = Annotated[None, Depends(require_service_key)]
```

## `ocr-service/src/identity_ocr/api/routes/__init__.py`

```python

```

## `ocr-service/src/identity_ocr/api/routes/health.py`

```python
from fastapi import APIRouter

router = APIRouter(tags=["health"])


@router.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

## `ocr-service/src/identity_ocr/api/routes/ocr.py`

```python
from typing import Annotated

from fastapi import APIRouter, File, Form, UploadFile

from identity_ocr.api.dependencies import DocumentServiceDep, ServiceAuthDep, SettingsDep
from identity_ocr.schemas.ocr import (
    DocumentSide,
    DocumentType,
    ExtractionContext,
    OcrResponse,
)
from identity_ocr.services.image_validator import validate_image

router = APIRouter(prefix="/ocr", tags=["ocr"])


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
    # Read one byte beyond the configured limit so an oversized upload can be rejected
    # without loading an unbounded request body into memory.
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

## `ocr-service/src/identity_ocr/core/__init__.py`

```python

```

## `ocr-service/src/identity_ocr/core/config.py`

```python
from functools import lru_cache
from typing import Literal

from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
        case_sensitive=False,
    )

    app_name: str = "Identity OCR Service"
    app_env: Literal["development", "test", "production"] = "development"
    api_prefix: str = "/v1"

    ocr_service_secret: str = Field(min_length=16)
    ocr_provider: Literal["paddle", "openai"] = "paddle"

    max_upload_bytes: int = 8 * 1024 * 1024
    min_image_width: int = 480
    min_image_height: int = 300
    allowed_image_types: tuple[str, ...] = ("image/jpeg", "image/png", "image/webp")

    paddle_default_language: str = "en"
    paddle_default_ocr_version: str = "PP-OCRv6"
    paddle_device: str = "cpu"
    paddle_use_doc_orientation: bool = True
    paddle_use_doc_unwarping: bool = True
    paddle_use_textline_orientation: bool = True

    openai_api_key: str | None = None
    openai_model: str = "gpt-5.6-terra"
    openai_reasoning_effort: Literal["none", "low", "medium", "high"] = "low"


@lru_cache(maxsize=1)
def get_settings() -> Settings:
    return Settings()  # type: ignore[call-arg]
```

## `ocr-service/src/identity_ocr/core/security.py`

```python
import secrets

from fastapi import HTTPException, status


def verify_service_key(provided: str | None, expected: str) -> None:
    if not provided or not secrets.compare_digest(provided, expected):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid service credentials",
        )
```

## `ocr-service/src/identity_ocr/extractors/__init__.py`

```python

```

## `ocr-service/src/identity_ocr/extractors/nigeria.py`

```python
import re
from datetime import datetime

from identity_ocr.schemas.ocr import (
    DocumentClassification,
    DocumentExtraction,
    DocumentType,
    ExtractedField,
    ExtractionContext,
    OcrLine,
)


_CLASSIFIERS: dict[DocumentType, tuple[str, ...]] = {
    DocumentType.NIN: (
        "NATIONAL IDENTITY MANAGEMENT COMMISSION",
        "NIMC",
        "NATIONAL IDENTIFICATION NUMBER",
        " NIN ",
    ),
    DocumentType.VOTER_CARD: (
        "PERMANENT VOTER CARD",
        "INDEPENDENT NATIONAL ELECTORAL COMMISSION",
        " INEC ",
        " VIN ",
    ),
    DocumentType.DRIVERS_LICENCE: (
        "DRIVER'S LICENCE",
        "DRIVERS LICENCE",
        "FEDERAL ROAD SAFETY",
        " FRSC ",
        "LICENCE NO",
    ),
}

_LABELS: dict[DocumentType, dict[str, tuple[str, ...]]] = {
    DocumentType.NIN: {
        "document_number": ("NIN", "NATIONAL IDENTIFICATION NUMBER"),
        "surname": ("SURNAME", "LAST NAME"),
        "given_names": ("GIVEN NAMES", "FIRST NAME", "GIVEN NAME"),
        "full_name": ("FULL NAME", "NAME"),
        "date_of_birth": ("DATE OF BIRTH", "DOB"),
        "sex": ("SEX", "GENDER"),
    },
    DocumentType.VOTER_CARD: {
        "document_number": ("VIN", "VOTER IDENTIFICATION NUMBER"),
        "full_name": ("FULL NAME", "NAME"),
        "surname": ("SURNAME",),
        "given_names": ("GIVEN NAMES", "OTHER NAMES"),
        "date_of_birth": ("DATE OF BIRTH", "DOB"),
        "sex": ("SEX", "GENDER"),
    },
    DocumentType.DRIVERS_LICENCE: {
        "document_number": ("LICENCE NO", "LICENSE NO", "DL NO", "LICENCE NUMBER"),
        "full_name": ("FULL NAME", "NAME"),
        "surname": ("SURNAME", "LAST NAME"),
        "given_names": ("GIVEN NAMES", "FIRST NAME"),
        "date_of_birth": ("DATE OF BIRTH", "DOB"),
        "issue_date": ("ISSUE DATE", "DATE ISSUED"),
        "expiry_date": ("EXPIRY DATE", "EXPIRATION DATE", "VALID UNTIL"),
        "sex": ("SEX", "GENDER"),
    },
}

_DATE_FIELDS = {"date_of_birth", "issue_date", "expiry_date"}


def _normalize_for_match(value: str) -> str:
    return " ".join(value.upper().replace("’", "'").split())


def _classify(lines: list[OcrLine], context: ExtractionContext) -> DocumentClassification:
    joined = f" {' '.join(_normalize_for_match(line.text) for line in lines)} "
    scored: list[tuple[int, DocumentType]] = []
    for document_type, signals in _CLASSIFIERS.items():
        score = sum(1 for signal in signals if signal in joined)
        scored.append((score, document_type))

    score, document_type = max(scored, key=lambda item: item[0])
    if score == 0:
        return DocumentClassification(
            country="NG",
            document_type=DocumentType.UNKNOWN,
            side=context.document_side,
            confidence=0.0,
        )

    hint_matches = context.document_type == document_type
    confidence = min(0.55 + (score * 0.15) + (0.05 if hint_matches else 0), 0.98)
    return DocumentClassification(
        country="NG",
        document_type=document_type,
        side=context.document_side,
        confidence=confidence,
        version="generic-v1",
    )


def _split_inline_value(text: str, label: str) -> str | None:
    normalized_text = _normalize_for_match(text)
    normalized_label = _normalize_for_match(label)
    if normalized_text == normalized_label:
        return None

    original = text.strip()
    match = re.match(
        rf"^\s*{re.escape(label)}\s*[:#\-]\s*(.+?)\s*$",
        original,
        flags=re.IGNORECASE,
    )
    if not match:
        return None

    value = match.group(1).strip(" :-#")
    return value or None


def _find_field(lines: list[OcrLine], labels: tuple[str, ...]) -> ExtractedField | None:
    normalized_labels = {_normalize_for_match(label) for label in labels}
    for index, line in enumerate(lines):
        line_normalized = _normalize_for_match(line.text)

        for label in labels:
            inline = _split_inline_value(line.text, label)
            if inline:
                return ExtractedField(
                    raw_value=inline,
                    normalized_value=inline.strip(),
                    confidence=line.confidence,
                    source_line_indexes=[index],
                )

        if line_normalized in normalized_labels and index + 1 < len(lines):
            next_line = lines[index + 1]
            candidate = next_line.text.strip()
            if candidate and _normalize_for_match(candidate) not in normalized_labels:
                confidences = [c for c in (line.confidence, next_line.confidence) if c is not None]
                confidence = min(confidences) if confidences else None
                return ExtractedField(
                    raw_value=candidate,
                    normalized_value=candidate,
                    confidence=confidence,
                    source_line_indexes=[index, index + 1],
                )
    return None


def _normalize_date(value: str) -> str | None:
    cleaned = value.strip().replace(".", "/")
    formats = (
        "%d/%m/%Y",
        "%d-%m-%Y",
        "%Y-%m-%d",
        "%d/%m/%y",
        "%d-%m-%y",
        "%d %b %Y",
        "%d %B %Y",
    )
    for fmt in formats:
        try:
            return datetime.strptime(cleaned, fmt).date().isoformat()
        except ValueError:
            continue
    return None


def _normalize_document_number(document_type: DocumentType, value: str) -> tuple[str, list[str]]:
    normalized = re.sub(r"\s+", "", value).upper()
    warnings: list[str] = []

    if document_type == DocumentType.NIN and not re.fullmatch(r"\d{11}", normalized):
        warnings.append("NIN should contain exactly 11 digits; confirm this value manually.")
    elif document_type != DocumentType.NIN and not re.fullmatch(r"[A-Z0-9\-/]{6,32}", normalized):
        warnings.append("Document number format is unusual; confirm this value manually.")

    return normalized, warnings


def extract_nigerian_document(
    lines: list[OcrLine],
    context: ExtractionContext,
) -> DocumentExtraction:
    classification = _classify(lines, context)
    if classification.document_type == DocumentType.UNKNOWN:
        return DocumentExtraction(
            classification=classification,
            warnings=["Unsupported or unrecognized Nigerian identity document."],
            requires_manual_review=True,
        )

    labels = _LABELS[classification.document_type]
    fields: dict[str, ExtractedField] = {}
    review_required = False
    warnings: list[str] = []

    for field_name, aliases in labels.items():
        field = _find_field(lines, aliases)
        if not field:
            continue

        if field_name in _DATE_FIELDS and field.raw_value:
            normalized_date = _normalize_date(field.raw_value)
            if normalized_date:
                field.normalized_value = normalized_date
            else:
                field.warnings.append("Date format could not be normalized; confirm manually.")
                review_required = True

        if field_name == "document_number" and field.raw_value:
            normalized, number_warnings = _normalize_document_number(
                classification.document_type,
                field.raw_value,
            )
            field.normalized_value = normalized
            field.warnings.extend(number_warnings)
            if number_warnings:
                review_required = True

        if field.confidence is not None and field.confidence < 0.90:
            field.warnings.append("OCR confidence is below the preferred threshold.")
            review_required = True

        fields[field_name] = field

    required_fields = {
        DocumentType.NIN: {"document_number"},
        DocumentType.VOTER_CARD: {"document_number"},
        DocumentType.DRIVERS_LICENCE: {"document_number"},
    }[classification.document_type]
    missing = sorted(required_fields.difference(fields))
    if missing:
        warnings.append(f"Missing required fields: {', '.join(missing)}")
        review_required = True

    return DocumentExtraction(
        classification=classification,
        fields=fields,
        warnings=warnings,
        requires_manual_review=review_required,
    )
```

## `ocr-service/src/identity_ocr/main.py`

```python
from fastapi import FastAPI

from identity_ocr.api.routes.health import router as health_router
from identity_ocr.api.routes.ocr import router as ocr_router


def create_app() -> FastAPI:
    app = FastAPI(
        title="Identity OCR Service",
        version="0.1.0",
        docs_url="/docs",
        redoc_url="/redoc",
    )
    app.include_router(health_router)
    app.include_router(ocr_router, prefix="/v1")
    return app


app = create_app()
```

## `ocr-service/src/identity_ocr/providers/__init__.py`

```python

```

## `ocr-service/src/identity_ocr/providers/base.py`

```python
from typing import Protocol

from pydantic import BaseModel, Field

from identity_ocr.schemas.ocr import ExtractionContext, OcrLine, OcrProviderName
from identity_ocr.services.image_validator import ValidatedImage


class ProviderStructuredResult(BaseModel):
    country: str | None = None
    document_type: str | None = None
    fields: dict[str, str | None] = Field(default_factory=dict)
    warnings: list[str] = Field(default_factory=list)
    requires_manual_review: bool = False


class ProviderResult(BaseModel):
    provider: OcrProviderName
    lines: list[OcrLine] = Field(default_factory=list)
    structured: ProviderStructuredResult | None = None
    metadata: dict[str, str | int | float | bool | None] = Field(default_factory=dict)


class OcrProvider(Protocol):
    name: OcrProviderName

    async def extract(
        self,
        image: ValidatedImage,
        context: ExtractionContext,
    ) -> ProviderResult: ...
```

## `ocr-service/src/identity_ocr/providers/factory.py`

```python
from identity_ocr.core.config import Settings
from identity_ocr.providers.base import OcrProvider
from identity_ocr.providers.openai_provider import OpenAiOcrProvider
from identity_ocr.providers.paddle import PaddleOcrProvider


def build_provider(settings: Settings) -> OcrProvider:
    if settings.ocr_provider == "openai":
        return OpenAiOcrProvider(settings)
    return PaddleOcrProvider(settings)
```

## `ocr-service/src/identity_ocr/providers/openai_provider.py`

```python
import asyncio
import base64
import json
from typing import Literal

from pydantic import BaseModel, ConfigDict

from identity_ocr.core.config import Settings
from identity_ocr.providers.base import ProviderResult, ProviderStructuredResult
from identity_ocr.schemas.ocr import ExtractionContext, OcrProviderName
from identity_ocr.services.image_validator import ValidatedImage


class OpenAiIdentityExtraction(BaseModel):
    model_config = ConfigDict(extra="forbid")

    country: str | None
    document_type: Literal["nin", "voter_card", "drivers_licence", "unknown"]
    full_name: str | None
    surname: str | None
    given_names: str | None
    document_number: str | None
    date_of_birth: str | None
    issue_date: str | None
    expiry_date: str | None
    nationality: str | None
    sex: str | None
    address: str | None
    issuing_authority: str | None
    warnings: list[str]
    requires_manual_review: bool


class OpenAiOcrProvider:
    name = OcrProviderName.OPENAI

    def __init__(self, settings: Settings) -> None:
        if not settings.openai_api_key:
            raise ValueError("OPENAI_API_KEY is required when OCR_PROVIDER=openai")
        self._settings = settings
        self._client = None

    def _get_client(self):
        if self._client is not None:
            return self._client
        try:
            from openai import OpenAI
        except (ImportError, AttributeError) as exc:  # pragma: no cover - environment specific
            raise RuntimeError(
                "OpenAI provider selected but the official OpenAI Python SDK is unavailable."
            ) from exc
        self._client = OpenAI(api_key=self._settings.openai_api_key)
        return self._client

    @staticmethod
    def _image_data_url(image: ValidatedImage) -> str:
        encoded = base64.b64encode(image.data).decode("ascii")
        return f"data:{image.media_type};base64,{encoded}"

    def _extract_sync(
        self,
        image: ValidatedImage,
        context: ExtractionContext,
    ) -> ProviderResult:
        hints = {
            "country": context.country,
            "document_type": context.document_type.value if context.document_type else None,
            "document_side": context.document_side.value,
            "language": context.language,
        }
        prompt = (
            "Extract identity-document fields from the image. "
            "Do not guess unreadable characters. Use null for unreadable or absent fields. "
            "For dates, return YYYY-MM-DD only when the date can be read confidently. "
            "document_type must be nin, voter_card, drivers_licence, or unknown. "
            f"Application hints: {json.dumps(hints)}"
        )

        schema = OpenAiIdentityExtraction.model_json_schema()
        response = self._get_client().responses.create(
            model=self._settings.openai_model,
            reasoning={"effort": self._settings.openai_reasoning_effort},
            input=[
                {
                    "role": "user",
                    "content": [
                        {"type": "input_text", "text": prompt},
                        {
                            "type": "input_image",
                            "image_url": self._image_data_url(image),
                            "detail": "original",
                        },
                    ],
                }
            ],
            text={
                "format": {
                    "type": "json_schema",
                    "name": "identity_document_extraction",
                    "schema": schema,
                    "strict": True,
                }
            },
            store=False,
        )
        parsed = OpenAiIdentityExtraction.model_validate_json(response.output_text)
        fields = {
            "full_name": parsed.full_name,
            "surname": parsed.surname,
            "given_names": parsed.given_names,
            "document_number": parsed.document_number,
            "date_of_birth": parsed.date_of_birth,
            "issue_date": parsed.issue_date,
            "expiry_date": parsed.expiry_date,
            "nationality": parsed.nationality,
            "sex": parsed.sex,
            "address": parsed.address,
            "issuing_authority": parsed.issuing_authority,
        }
        return ProviderResult(
            provider=self.name,
            structured=ProviderStructuredResult(
                country=parsed.country,
                document_type=parsed.document_type,
                fields=fields,
                warnings=parsed.warnings,
                requires_manual_review=parsed.requires_manual_review,
            ),
            metadata={"model": self._settings.openai_model},
        )

    async def extract(
        self,
        image: ValidatedImage,
        context: ExtractionContext,
    ) -> ProviderResult:
        return await asyncio.to_thread(self._extract_sync, image, context)
```

## `ocr-service/src/identity_ocr/providers/paddle.py`

```python
import asyncio
from io import BytesIO
from threading import Lock
from typing import Any

import numpy as np
from PIL import Image, ImageOps

from identity_ocr.core.config import Settings
from identity_ocr.providers.base import ProviderResult
from identity_ocr.schemas.ocr import ExtractionContext, OcrLine, OcrProviderName, Point
from identity_ocr.services.image_validator import ValidatedImage


_ARABIC_SCRIPT_LANGUAGES = {"ar", "fa", "ur", "ps"}


def _as_list(value: Any) -> list[Any]:
    if value is None:
        return []
    if hasattr(value, "tolist"):
        return value.tolist()
    return list(value)


def normalize_paddle_results(results: list[Any]) -> list[OcrLine]:
    lines: list[OcrLine] = []
    for result in results:
        payload = result.json if hasattr(result, "json") else result
        if callable(payload):
            payload = payload()
        if not isinstance(payload, dict):
            continue

        body = payload.get("res", payload)
        texts = _as_list(body.get("rec_texts"))
        scores = _as_list(body.get("rec_scores"))
        polygons = _as_list(body.get("rec_polys"))

        for index, text in enumerate(texts):
            clean_text = str(text).strip()
            if not clean_text:
                continue

            score = float(scores[index]) if index < len(scores) else None
            raw_polygon = _as_list(polygons[index]) if index < len(polygons) else []
            polygon = [
                Point(x=float(point[0]), y=float(point[1]))
                for point in raw_polygon
                if isinstance(point, (list, tuple)) and len(point) >= 2
            ]
            lines.append(OcrLine(text=clean_text, confidence=score, polygon=polygon))
    return lines


class PaddleOcrProvider:
    name = OcrProviderName.PADDLE

    def __init__(self, settings: Settings) -> None:
        self._settings = settings
        self._pipelines: dict[tuple[str, str], Any] = {}
        self._pipeline_lock = Lock()

    def _resolve_version(self, language: str) -> str:
        if language.lower() in _ARABIC_SCRIPT_LANGUAGES:
            return "PP-OCRv5"
        return self._settings.paddle_default_ocr_version

    def _get_pipeline(self, language: str) -> Any:
        version = self._resolve_version(language)
        key = (language, version)
        if key in self._pipelines:
            return self._pipelines[key]

        with self._pipeline_lock:
            if key in self._pipelines:
                return self._pipelines[key]

            try:
                from paddleocr import PaddleOCR
            except ImportError as exc:  # pragma: no cover - deployment-specific dependency
                raise RuntimeError(
                    "PaddleOCR provider selected but paddleocr is not installed. "
                    "Install the project's paddle extra and a compatible inference engine."
                ) from exc

            pipeline = PaddleOCR(
                lang=language,
                ocr_version=version,
                device=self._settings.paddle_device,
                use_doc_orientation_classify=self._settings.paddle_use_doc_orientation,
                use_doc_unwarping=self._settings.paddle_use_doc_unwarping,
                use_textline_orientation=self._settings.paddle_use_textline_orientation,
            )
            self._pipelines[key] = pipeline
            return pipeline

    @staticmethod
    def _to_array(image: ValidatedImage) -> np.ndarray:
        with Image.open(BytesIO(image.data)) as source:
            oriented = ImageOps.exif_transpose(source).convert("RGB")
            return np.asarray(oriented)

    def _predict_sync(self, image: ValidatedImage, language: str) -> list[Any]:
        pipeline = self._get_pipeline(language)
        return list(pipeline.predict(self._to_array(image)))

    async def extract(
        self,
        image: ValidatedImage,
        context: ExtractionContext,
    ) -> ProviderResult:
        language = (context.language or self._settings.paddle_default_language).lower()
        results = await asyncio.to_thread(self._predict_sync, image, language)
        return ProviderResult(
            provider=self.name,
            lines=normalize_paddle_results(results),
            metadata={
                "language": language,
                "ocr_version": self._resolve_version(language),
                "device": self._settings.paddle_device,
            },
        )
```

## `ocr-service/src/identity_ocr/schemas/__init__.py`

```python

```

## `ocr-service/src/identity_ocr/schemas/ocr.py`

```python
from enum import StrEnum
from typing import Any

from pydantic import BaseModel, ConfigDict, Field


class OcrProviderName(StrEnum):
    PADDLE = "paddle"
    OPENAI = "openai"


class OcrStatus(StrEnum):
    COMPLETED = "completed"
    REVIEW_REQUIRED = "review_required"
    UNSUPPORTED = "unsupported"
    FAILED = "failed"


class DocumentType(StrEnum):
    NIN = "nin"
    VOTER_CARD = "voter_card"
    DRIVERS_LICENCE = "drivers_licence"
    UNKNOWN = "unknown"


class DocumentSide(StrEnum):
    FRONT = "front"
    BACK = "back"
    UNKNOWN = "unknown"


class Point(BaseModel):
    x: float
    y: float


class OcrLine(BaseModel):
    text: str
    confidence: float | None = Field(default=None, ge=0, le=1)
    polygon: list[Point] = Field(default_factory=list)


class ExtractedField(BaseModel):
    raw_value: str | None = None
    normalized_value: str | None = None
    confidence: float | None = Field(default=None, ge=0, le=1)
    source_line_indexes: list[int] = Field(default_factory=list)
    warnings: list[str] = Field(default_factory=list)


class DocumentClassification(BaseModel):
    country: str | None = None
    document_type: DocumentType = DocumentType.UNKNOWN
    version: str | None = None
    side: DocumentSide = DocumentSide.UNKNOWN
    confidence: float | None = Field(default=None, ge=0, le=1)


class ExtractionContext(BaseModel):
    job_id: str = Field(min_length=1, max_length=128)
    country: str | None = Field(default=None, min_length=2, max_length=3)
    document_type: DocumentType | None = None
    document_side: DocumentSide = DocumentSide.UNKNOWN
    language: str | None = Field(default=None, max_length=16)


class DocumentExtraction(BaseModel):
    classification: DocumentClassification
    fields: dict[str, ExtractedField] = Field(default_factory=dict)
    warnings: list[str] = Field(default_factory=list)
    requires_manual_review: bool = False


class OcrResponse(BaseModel):
    model_config = ConfigDict(use_enum_values=False)

    job_id: str
    status: OcrStatus
    provider: OcrProviderName
    document: DocumentClassification
    fields: dict[str, ExtractedField] = Field(default_factory=dict)
    raw_lines: list[OcrLine] = Field(default_factory=list)
    warnings: list[str] = Field(default_factory=list)
    requires_manual_review: bool = False
    provider_metadata: dict[str, Any] = Field(default_factory=dict)
```

## `ocr-service/src/identity_ocr/services/__init__.py`

```python

```

## `ocr-service/src/identity_ocr/services/document_service.py`

```python
from identity_ocr.extractors.nigeria import extract_nigerian_document
from identity_ocr.providers.base import OcrProvider
from identity_ocr.schemas.ocr import (
    DocumentClassification,
    DocumentExtraction,
    DocumentType,
    ExtractedField,
    ExtractionContext,
    OcrResponse,
    OcrStatus,
)
from identity_ocr.services.image_validator import ValidatedImage


class DocumentService:
    def __init__(self, provider: OcrProvider) -> None:
        self._provider = provider

    async def extract(self, image: ValidatedImage, context: ExtractionContext) -> OcrResponse:
        provider_result = await self._provider.extract(image, context)

        if provider_result.structured is not None:
            extraction = self._from_provider_structured(provider_result.structured, context)
        elif (context.country or "NG").upper() in {"NG", "NGA"}:
            extraction = extract_nigerian_document(provider_result.lines, context)
        else:
            extraction = DocumentExtraction(
                classification=DocumentClassification(
                    country=context.country,
                    document_type=DocumentType.UNKNOWN,
                    side=context.document_side,
                    confidence=0,
                ),
                warnings=["This country does not have a registered extraction template yet."],
                requires_manual_review=True,
            )

        status = self._status_for(extraction)
        return OcrResponse(
            job_id=context.job_id,
            status=status,
            provider=provider_result.provider,
            document=extraction.classification,
            fields=extraction.fields,
            raw_lines=provider_result.lines,
            warnings=extraction.warnings,
            requires_manual_review=extraction.requires_manual_review,
            provider_metadata=provider_result.metadata,
        )

    @staticmethod
    def _status_for(extraction: DocumentExtraction) -> OcrStatus:
        if extraction.classification.document_type == DocumentType.UNKNOWN:
            return OcrStatus.UNSUPPORTED
        if extraction.requires_manual_review:
            return OcrStatus.REVIEW_REQUIRED
        return OcrStatus.COMPLETED

    @staticmethod
    def _from_provider_structured(structured, context: ExtractionContext) -> DocumentExtraction:
        try:
            document_type = DocumentType(structured.document_type or "unknown")
        except ValueError:
            document_type = DocumentType.UNKNOWN

        fields = {
            key: ExtractedField(raw_value=value, normalized_value=value)
            for key, value in structured.fields.items()
            if value is not None
        }
        return DocumentExtraction(
            classification=DocumentClassification(
                country=structured.country or context.country,
                document_type=document_type,
                side=context.document_side,
                confidence=None,
                version="provider-structured",
            ),
            fields=fields,
            warnings=structured.warnings,
            requires_manual_review=structured.requires_manual_review,
        )
```

## `ocr-service/src/identity_ocr/services/image_validator.py`

```python
from dataclasses import dataclass
from io import BytesIO

from fastapi import HTTPException, status
from PIL import Image, ImageOps, UnidentifiedImageError

from identity_ocr.core.config import Settings


@dataclass(frozen=True, slots=True)
class ValidatedImage:
    data: bytes
    media_type: str
    width: int
    height: int
    image_format: str


def validate_image(data: bytes, content_type: str | None, settings: Settings) -> ValidatedImage:
    if content_type not in settings.allowed_image_types:
        raise HTTPException(
            status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE,
            detail="Unsupported image type. Use JPEG, PNG, or WebP.",
        )

    if not data:
        raise HTTPException(
            status_code=status.HTTP_422_UNPROCESSABLE_CONTENT,
            detail="The uploaded image is empty.",
        )

    if len(data) > settings.max_upload_bytes:
        raise HTTPException(
            status_code=status.HTTP_413_CONTENT_TOO_LARGE,
            detail="The uploaded image exceeds the configured size limit.",
        )

    try:
        with Image.open(BytesIO(data)) as source:
            source.verify()

        with Image.open(BytesIO(data)) as source:
            oriented = ImageOps.exif_transpose(source)
            width, height = oriented.size
            image_format = (source.format or "").upper()
    except (UnidentifiedImageError, OSError, ValueError) as exc:
        raise HTTPException(
            status_code=status.HTTP_422_UNPROCESSABLE_CONTENT,
            detail="The uploaded file is not a valid decodable image.",
        ) from exc

    expected_format = {
        "image/jpeg": {"JPEG"},
        "image/png": {"PNG"},
        "image/webp": {"WEBP"},
    }[content_type]
    if image_format not in expected_format:
        raise HTTPException(
            status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE,
            detail="The image content does not match its declared media type.",
        )

    if width < settings.min_image_width or height < settings.min_image_height:
        raise HTTPException(
            status_code=status.HTTP_422_UNPROCESSABLE_CONTENT,
            detail=(
                "Image dimensions are too small for reliable OCR. "
                f"Minimum is {settings.min_image_width}x{settings.min_image_height}."
            ),
        )

    return ValidatedImage(
        data=data,
        media_type=content_type,
        width=width,
        height=height,
        image_format=image_format,
    )
```

## `ocr-service/tests/test_api.py`

```python
from io import BytesIO

from fastapi.testclient import TestClient
from PIL import Image

from identity_ocr.api.dependencies import get_document_service
from identity_ocr.core.config import Settings, get_settings
from identity_ocr.main import create_app
from identity_ocr.schemas.ocr import (
    DocumentClassification,
    DocumentType,
    ExtractedField,
    OcrProviderName,
    OcrResponse,
    OcrStatus,
)


class FakeDocumentService:
    async def extract(self, image, context):
        assert image.width == 800
        assert context.country == "NG"
        return OcrResponse(
            job_id=context.job_id,
            status=OcrStatus.COMPLETED,
            provider=OcrProviderName.PADDLE,
            document=DocumentClassification(
                country="NG",
                document_type=DocumentType.NIN,
                version="generic-v1",
                confidence=0.95,
            ),
            fields={
                "document_number": ExtractedField(
                    raw_value="12345678901",
                    normalized_value="12345678901",
                    confidence=0.98,
                )
            },
        )


def jpeg_bytes() -> bytes:
    image = Image.new("RGB", (800, 500), "white")
    output = BytesIO()
    image.save(output, format="JPEG")
    return output.getvalue()


def build_client() -> TestClient:
    app = create_app()
    app.dependency_overrides[get_settings] = lambda: Settings(
        ocr_service_secret="server-secret-123456",
        app_env="test",
    )
    app.dependency_overrides[get_document_service] = lambda: FakeDocumentService()
    return TestClient(app)


def test_health_endpoint_is_available_without_service_secret() -> None:
    client = build_client()

    response = client.get("/health")

    assert response.status_code == 200
    assert response.json()["status"] == "ok"


def test_extract_rejects_missing_service_key() -> None:
    client = build_client()

    response = client.post(
        "/v1/ocr/extract",
        data={"job_id": "job-api-1", "country": "NG"},
        files={"file": ("id.jpg", jpeg_bytes(), "image/jpeg")},
    )

    assert response.status_code == 401


def test_extract_returns_normalized_document_response() -> None:
    client = build_client()

    response = client.post(
        "/v1/ocr/extract",
        headers={"X-OCR-Service-Key": "server-secret-123456"},
        data={
            "job_id": "job-api-2",
            "country": "NG",
            "document_side": "front",
            "language": "en",
        },
        files={"file": ("id.jpg", jpeg_bytes(), "image/jpeg")},
    )

    assert response.status_code == 200
    payload = response.json()
    assert payload["job_id"] == "job-api-2"
    assert payload["provider"] == "paddle"
    assert payload["document"]["document_type"] == "nin"
    assert payload["fields"]["document_number"]["normalized_value"] == "12345678901"


def test_extract_rejects_invalid_image_content() -> None:
    client = build_client()

    response = client.post(
        "/v1/ocr/extract",
        headers={"X-OCR-Service-Key": "server-secret-123456"},
        data={"job_id": "job-api-3", "country": "NG"},
        files={"file": ("id.jpg", b"not-an-image", "image/jpeg")},
    )

    assert response.status_code == 422
```

## `ocr-service/tests/test_document_service.py`

```python
from identity_ocr.providers.base import ProviderResult
from identity_ocr.schemas.ocr import (
    DocumentType,
    ExtractionContext,
    OcrLine,
    OcrProviderName,
)
from identity_ocr.services.document_service import DocumentService
from identity_ocr.services.image_validator import ValidatedImage


class FakeProvider:
    name = OcrProviderName.PADDLE

    async def extract(self, image: ValidatedImage, context: ExtractionContext) -> ProviderResult:
        return ProviderResult(
            provider=self.name,
            lines=[
                OcrLine(text="DRIVER'S LICENCE", confidence=0.99, polygon=[]),
                OcrLine(text="FRSC", confidence=0.99, polygon=[]),
                OcrLine(text="Licence No: ABC123456789", confidence=0.95, polygon=[]),
                OcrLine(text="Name: TEST USER", confidence=0.98, polygon=[]),
            ],
        )


def test_document_service_normalizes_provider_lines_to_common_response() -> None:
    service = DocumentService(FakeProvider())
    image = ValidatedImage(
        data=b"image",
        media_type="image/jpeg",
        width=800,
        height=500,
        image_format="JPEG",
    )

    result = __import__("asyncio").run(
        service.extract(image=image, context=ExtractionContext(job_id="job-5", country="NG"))
    )

    assert result.job_id == "job-5"
    assert result.provider == OcrProviderName.PADDLE
    assert result.document.document_type == DocumentType.DRIVERS_LICENCE
    assert result.fields["document_number"].normalized_value == "ABC123456789"
```

## `ocr-service/tests/test_image_validator.py`

```python
from io import BytesIO

import pytest
from fastapi import HTTPException
from PIL import Image

from identity_ocr.core.config import Settings
from identity_ocr.services.image_validator import validate_image


def make_image(width: int = 800, height: int = 500, image_format: str = "JPEG") -> bytes:
    image = Image.new("RGB", (width, height), "white")
    output = BytesIO()
    image.save(output, format=image_format)
    return output.getvalue()


def settings(**overrides: object) -> Settings:
    values: dict[str, object] = {
        "ocr_service_secret": "test-secret-123456",
        "max_upload_bytes": 8 * 1024 * 1024,
        "min_image_width": 480,
        "min_image_height": 300,
    }
    values.update(overrides)
    return Settings(**values)


def test_validate_image_accepts_decodable_jpeg() -> None:
    result = validate_image(make_image(), "image/jpeg", settings())

    assert result.media_type == "image/jpeg"
    assert result.width == 800
    assert result.height == 500
    assert result.data


def test_validate_image_rejects_unsupported_media_type() -> None:
    with pytest.raises(HTTPException) as exc_info:
        validate_image(make_image(), "application/pdf", settings())

    assert exc_info.value.status_code == 415


def test_validate_image_rejects_payload_larger_than_limit() -> None:
    data = make_image()
    with pytest.raises(HTTPException) as exc_info:
        validate_image(data, "image/jpeg", settings(max_upload_bytes=len(data) - 1))

    assert exc_info.value.status_code == 413


def test_validate_image_rejects_too_small_dimensions() -> None:
    with pytest.raises(HTTPException) as exc_info:
        validate_image(make_image(200, 200), "image/jpeg", settings())

    assert exc_info.value.status_code == 422
    assert "dimensions" in exc_info.value.detail.lower()


def test_validate_image_rejects_fake_image_bytes() -> None:
    with pytest.raises(HTTPException) as exc_info:
        validate_image(b"not-an-image", "image/jpeg", settings())

    assert exc_info.value.status_code == 422
```

## `ocr-service/tests/test_nigeria_extractors.py`

```python
from identity_ocr.extractors.nigeria import extract_nigerian_document
from identity_ocr.schemas.ocr import DocumentType, ExtractionContext, OcrLine


def line(text: str, confidence: float = 0.98) -> OcrLine:
    return OcrLine(text=text, confidence=confidence, polygon=[])


def test_extracts_nin_fields_from_label_value_lines() -> None:
    lines = [
        line("FEDERAL REPUBLIC OF NIGERIA"),
        line("NATIONAL IDENTITY MANAGEMENT COMMISSION"),
        line("NIN"),
        line("12345678901", 0.95),
        line("SURNAME"),
        line("OKAFOR"),
        line("GIVEN NAMES"),
        line("CHINEDU EMEKA"),
        line("DATE OF BIRTH"),
        line("18/03/1995"),
        line("SEX"),
        line("M"),
    ]

    result = extract_nigerian_document(lines, ExtractionContext(job_id="job-1", country="NG"))

    assert result.classification.document_type == DocumentType.NIN
    assert result.fields["document_number"].normalized_value == "12345678901"
    assert result.fields["surname"].normalized_value == "OKAFOR"
    assert result.fields["given_names"].normalized_value == "CHINEDU EMEKA"
    assert result.fields["date_of_birth"].normalized_value == "1995-03-18"
    assert result.fields["sex"].normalized_value == "M"


def test_extracts_driver_licence_fields_from_inline_labels() -> None:
    lines = [
        line("FEDERAL REPUBLIC OF NIGERIA"),
        line("DRIVER'S LICENCE"),
        line("FRSC"),
        line("Name: ADAEZE NNEKA EZE"),
        line("Licence No: ABC123456789", 0.93),
        line("DOB: 04-11-1992"),
        line("Issue Date: 12-05-2025"),
        line("Expiry Date: 11-05-2030"),
    ]

    result = extract_nigerian_document(lines, ExtractionContext(job_id="job-2", country="NG"))

    assert result.classification.document_type == DocumentType.DRIVERS_LICENCE
    assert result.fields["full_name"].normalized_value == "ADAEZE NNEKA EZE"
    assert result.fields["document_number"].normalized_value == "ABC123456789"
    assert result.fields["date_of_birth"].normalized_value == "1992-11-04"
    assert result.fields["expiry_date"].normalized_value == "2030-05-11"


def test_extracts_voter_card_vin() -> None:
    lines = [
        line("INDEPENDENT NATIONAL ELECTORAL COMMISSION"),
        line("PERMANENT VOTER CARD"),
        line("VIN: 90F5B12C34D56789012", 0.96),
        line("NAME: USMAN BELLO"),
        line("DOB: 14/08/1988"),
    ]

    result = extract_nigerian_document(lines, ExtractionContext(job_id="job-3", country="NG"))

    assert result.classification.document_type == DocumentType.VOTER_CARD
    assert result.fields["document_number"].normalized_value == "90F5B12C34D56789012"
    assert result.fields["full_name"].normalized_value == "USMAN BELLO"


def test_returns_unknown_when_no_supported_document_signals_exist() -> None:
    lines = [line("MEMBERSHIP CARD"), line("NAME: SOME PERSON"), line("NUMBER: 12345")]

    result = extract_nigerian_document(lines, ExtractionContext(job_id="job-4", country="NG"))

    assert result.classification.document_type == DocumentType.UNKNOWN
    assert result.fields == {}
    assert result.requires_manual_review is True
    assert "unsupported" in " ".join(result.warnings).lower()


def test_document_type_hint_does_not_force_an_unrecognized_document() -> None:
    lines = [line("MEMBERSHIP CARD"), line("NAME: SOME PERSON"), line("NUMBER: 12345")]

    result = extract_nigerian_document(
        lines,
        ExtractionContext(job_id="job-6", country="NG", document_type=DocumentType.NIN),
    )

    assert result.classification.document_type == DocumentType.UNKNOWN
    assert result.requires_manual_review is True
```

## `ocr-service/tests/test_provider_normalization.py`

```python
from identity_ocr.core.config import Settings
from identity_ocr.providers.factory import build_provider
from identity_ocr.providers.openai_provider import OpenAiIdentityExtraction
from identity_ocr.providers.paddle import normalize_paddle_results
from identity_ocr.schemas.ocr import OcrProviderName


class FakePaddleResult:
    @property
    def json(self):
        return {
            "res": {
                "rec_texts": ["SURNAME", "OKAFOR", "NIN", "12345678901"],
                "rec_scores": [0.99, 0.97, 0.98, 0.95],
                "rec_polys": [
                    [[10, 10], [100, 10], [100, 30], [10, 30]],
                    [[10, 40], [100, 40], [100, 60], [10, 60]],
                    [[200, 10], [250, 10], [250, 30], [200, 30]],
                    [[200, 40], [350, 40], [350, 60], [200, 60]],
                ],
            }
        }


def make_settings(provider: str) -> Settings:
    return Settings(ocr_service_secret="test-secret-123456", ocr_provider=provider)


def test_normalize_paddle_results_preserves_text_scores_and_polygons() -> None:
    lines = normalize_paddle_results([FakePaddleResult()])

    assert [line.text for line in lines] == ["SURNAME", "OKAFOR", "NIN", "12345678901"]
    assert lines[1].confidence == 0.97
    assert lines[0].polygon[0].x == 10
    assert lines[0].polygon[2].y == 30


def test_provider_factory_selects_paddle_without_loading_model() -> None:
    provider = build_provider(make_settings("paddle"))

    assert provider.name == OcrProviderName.PADDLE


def test_provider_factory_selects_openai_without_api_call() -> None:
    settings = make_settings("openai").model_copy(update={"openai_api_key": "sk-test"})
    provider = build_provider(settings)

    assert provider.name == OcrProviderName.OPENAI


def test_openai_structured_model_requires_known_document_shape() -> None:
    parsed = OpenAiIdentityExtraction(
        country="NG",
        document_type="nin",
        full_name="CHINEDU OKAFOR",
        surname="OKAFOR",
        given_names="CHINEDU",
        document_number="12345678901",
        date_of_birth="1995-03-18",
        issue_date=None,
        expiry_date=None,
        nationality="Nigerian",
        sex="M",
        address=None,
        issuing_authority="NIMC",
        warnings=[],
        requires_manual_review=False,
    )

    assert parsed.document_number == "12345678901"
```

## `ocr-service/tests/test_security.py`

```python
import pytest
from fastapi import HTTPException

from identity_ocr.core.security import verify_service_key


def test_verify_service_key_accepts_matching_secret() -> None:
    verify_service_key("server-secret", "server-secret")


def test_verify_service_key_rejects_missing_secret() -> None:
    with pytest.raises(HTTPException) as exc_info:
        verify_service_key(None, "server-secret")

    assert exc_info.value.status_code == 401
    assert exc_info.value.detail == "Invalid service credentials"


def test_verify_service_key_rejects_wrong_secret() -> None:
    with pytest.raises(HTTPException) as exc_info:
        verify_service_key("wrong", "server-secret")

    assert exc_info.value.status_code == 401
```

## `main-app/.env.example`

```dotenv
# Server-side only. Do not prefix either value with NEXT_PUBLIC_.
OCR_SERVICE_URL=http://127.0.0.1:8000
OCR_SERVICE_SECRET=replace-with-the-same-long-random-service-secret
```

## `main-app/README.md`

```markdown
# Identity OCR Main App

Next.js 16.3.3 App Router example showing the trusted flow:

```text
Browser -> Next.js Route Handler -> FastAPI OCR service -> Next.js -> Browser
```

The browser never receives the OCR service secret.

## Setup

```bash
cp .env.example .env.local
npm install
npm run dev
```

Set `OCR_SERVICE_URL` to the internal/public URL of the FastAPI service and set `OCR_SERVICE_SECRET` to the exact same secret configured on the OCR service.

## Routes

- `/scan-id` — capture/upload and review UI
- `POST /api/ocr` — server-side backend-for-frontend route that forwards the image to FastAPI

## Important integration point

This starter intentionally does not invent your user authentication, tenant rules, ORM, or database schema. Protect `POST /api/ocr` with your existing authentication/authorization layer before production, then persist only the user-confirmed fields through your existing application service/repository layer.

The client-side file checks are for UX. The FastAPI service repeats security-critical image validation because browser checks can be bypassed.
```

## `main-app/eslint.config.mjs`

```javascript
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";
import nextTs from "eslint-config-next/typescript";

export default defineConfig([
  ...nextVitals,
  ...nextTs,
  globalIgnores([".next/**", "out/**", "build/**", "next-env.d.ts"]),
]);
```

## `main-app/next-env.d.ts`

```typescript
/// <reference types="next" />
/// <reference types="next/image-types/global" />

// NOTE: This file should not be edited directly.
```

## `main-app/next.config.ts`

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default nextConfig;
```

## `main-app/package.json`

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
    "eslint": "^9.0.0",
    "eslint-config-next": "16.3.3",
    "typescript": "^5.8.0"
  }
}
```

## `main-app/src/app/api/ocr/route.ts`

```typescript
import { NextResponse } from "next/server";

import { requestOcrExtraction } from "@/lib/ocr/client";
import { OcrServiceError } from "@/lib/ocr/types";
import { validateImageCandidate } from "@/lib/ocr/validation";

export const runtime = "nodejs";

function optionalString(formData: FormData, key: string): string | null {
  const value = formData.get(key);
  return typeof value === "string" && value.trim() ? value.trim() : null;
}

export async function POST(request: Request) {
  const incoming = await request.formData();
  const file = incoming.get("file");

  if (!(file instanceof File)) {
    return NextResponse.json({ detail: "An identity document image is required." }, { status: 400 });
  }

  const validationErrors = validateImageCandidate(file);
  if (validationErrors.length > 0) {
    return NextResponse.json(
      { detail: validationErrors.join(" "), errors: validationErrors },
      { status: 422 },
    );
  }

  const outbound = new FormData();
  outbound.set("file", file, file.name || "identity-document");
  outbound.set("job_id", optionalString(incoming, "job_id") ?? crypto.randomUUID());

  for (const key of ["country", "document_type", "document_side", "language"] as const) {
    const value = optionalString(incoming, key);
    if (value) outbound.set(key, value);
  }

  try {
    const result = await requestOcrExtraction(outbound);
    return NextResponse.json(result, { status: 200 });
  } catch (error) {
    if (error instanceof OcrServiceError) {
      return NextResponse.json(
        { detail: error.message },
        { status: error.status >= 400 && error.status < 600 ? error.status : 502 },
      );
    }

    console.error("OCR route failed", {
      error: error instanceof Error ? error.message : "Unknown error",
    });
    return NextResponse.json({ detail: "Unable to process the document." }, { status: 500 });
  }
}
```

## `main-app/src/app/globals.css`

```css
html,
body {
  margin: 0;
  padding: 0;
  font-family: Arial, Helvetica, sans-serif;
}

button,
input,
select {
  font: inherit;
}
```

## `main-app/src/app/layout.tsx`

```tsx
import type { Metadata } from "next";
import type { ReactNode } from "react";

import "./globals.css";

export const metadata: Metadata = {
  title: "Identity OCR",
  description: "Identity document OCR integration example",
};

export default function RootLayout({ children }: Readonly<{ children: ReactNode }>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

## `main-app/src/app/page.tsx`

```tsx
import { redirect } from "next/navigation";

export default function HomePage() {
  redirect("/scan-id");
}
```

## `main-app/src/app/scan-id/page.tsx`

```tsx
"use client";

import { ChangeEvent, FormEvent, useEffect, useMemo, useState } from "react";

import type { OcrResponse } from "@/lib/ocr/types";
import { validateImageCandidate } from "@/lib/ocr/validation";

import styles from "./scan-id.module.css";

const FIELD_LABELS: Record<string, string> = {
  full_name: "Full name",
  surname: "Surname",
  given_names: "Given names",
  document_number: "Document number",
  date_of_birth: "Date of birth",
  issue_date: "Issue date",
  expiry_date: "Expiry date",
  nationality: "Nationality",
  sex: "Sex",
  address: "Address",
  issuing_authority: "Issuing authority",
};

export default function ScanIdPage() {
  const [file, setFile] = useState<File | null>(null);
  const [country, setCountry] = useState("NG");
  const [documentType, setDocumentType] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [result, setResult] = useState<OcrResponse | null>(null);
  const [values, setValues] = useState<Record<string, string>>({});
  const [loading, setLoading] = useState(false);

  const previewUrl = useMemo(() => (file ? URL.createObjectURL(file) : null), [file]);

  useEffect(() => {
    return () => {
      if (previewUrl) URL.revokeObjectURL(previewUrl);
    };
  }, [previewUrl]);

  function chooseFile(event: ChangeEvent<HTMLInputElement>) {
    const selected = event.target.files?.[0] ?? null;
    setError(null);
    setResult(null);
    setValues({});

    if (!selected) {
      setFile(null);
      return;
    }

    const errors = validateImageCandidate(selected);
    if (errors.length > 0) {
      setFile(null);
      setError(errors.join(" "));
      event.target.value = "";
      return;
    }

    setFile(selected);
  }

  async function submit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    if (!file || loading) return;

    setLoading(true);
    setError(null);
    setResult(null);

    const formData = new FormData();
    formData.set("file", file, file.name);
    formData.set("country", country);
    formData.set("document_side", "front");
    formData.set("language", "en");
    if (documentType) formData.set("document_type", documentType);

    try {
      const response = await fetch("/api/ocr", { method: "POST", body: formData });
      const payload = (await response.json()) as OcrResponse | { detail?: string };
      if (!response.ok) {
        throw new Error("detail" in payload && payload.detail ? payload.detail : "OCR failed");
      }

      const ocr = payload as OcrResponse;
      setResult(ocr);
      setValues(
        Object.fromEntries(
          Object.entries(ocr.fields).map(([key, field]) => [
            key,
            field.normalized_value ?? field.raw_value ?? "",
          ]),
        ),
      );
    } catch (cause) {
      setError(cause instanceof Error ? cause.message : "Unable to read this document.");
    } finally {
      setLoading(false);
    }
  }

  return (
    <main className={styles.page}>
      <section className={styles.card}>
        <div>
          <p className={styles.eyebrow}>Identity document OCR</p>
          <h1>Scan an identity document</h1>
          <p className={styles.muted}>
            Upload a clear photo. The extracted values remain editable and should be confirmed before
            your application stores them.
          </p>
        </div>

        <form onSubmit={submit} className={styles.form}>
          <div className={styles.grid}>
            <label>
              Country
              <select value={country} onChange={(event) => setCountry(event.target.value)}>
                <option value="NG">Nigeria</option>
              </select>
            </label>

            <label>
              Document type
              <select value={documentType} onChange={(event) => setDocumentType(event.target.value)}>
                <option value="">Detect automatically</option>
                <option value="nin">NIN</option>
                <option value="voter_card">Voter card</option>
                <option value="drivers_licence">Driver&apos;s licence</option>
              </select>
            </label>
          </div>

          <label className={styles.upload}>
            <span>{file ? file.name : "Choose or take a photo"}</span>
            <small>JPEG, PNG or WebP · max 8 MB</small>
            <input
              type="file"
              accept="image/jpeg,image/png,image/webp"
              capture="environment"
              onChange={chooseFile}
            />
          </label>

          {previewUrl ? <img className={styles.preview} src={previewUrl} alt="Selected ID preview" /> : null}

          {error ? <p className={styles.error}>{error}</p> : null}

          <button type="submit" disabled={!file || loading}>
            {loading ? "Reading document…" : "Read document"}
          </button>
        </form>
      </section>

      {result ? (
        <section className={styles.card}>
          <div className={styles.resultHeader}>
            <div>
              <p className={styles.eyebrow}>Extraction result</p>
              <h2>{result.document.document_type.replaceAll("_", " ")}</h2>
            </div>
            <span className={styles.status}>{result.status.replaceAll("_", " ")}</span>
          </div>

          {result.warnings.length > 0 ? (
            <div className={styles.warningBox}>
              {result.warnings.map((warning) => (
                <p key={warning}>{warning}</p>
              ))}
            </div>
          ) : null}

          <div className={styles.fields}>
            {Object.entries(result.fields).map(([key, field]) => (
              <label key={key}>
                {FIELD_LABELS[key] ?? key.replaceAll("_", " ")}
                <input
                  value={values[key] ?? ""}
                  onChange={(event) =>
                    setValues((current) => ({ ...current, [key]: event.target.value }))
                  }
                />
                <small>
                  {field.confidence != null ? `OCR confidence: ${Math.round(field.confidence * 100)}%` : ""}
                  {field.warnings.length > 0 ? ` · ${field.warnings.join(" ")}` : ""}
                </small>
              </label>
            ))}
          </div>
        </section>
      ) : null}
    </main>
  );
}
```

## `main-app/src/app/scan-id/scan-id.module.css`

```css
.page {
  min-height: 100vh;
  background: #f6f7fb;
  padding: 48px 20px;
  color: #16181d;
}

.card {
  width: min(860px, 100%);
  margin: 0 auto 24px;
  background: white;
  border: 1px solid #e7e9ef;
  border-radius: 18px;
  padding: 28px;
  box-shadow: 0 10px 30px rgba(23, 28, 40, 0.06);
}

.eyebrow {
  margin: 0 0 6px;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #626a7a;
}

.muted {
  color: #626a7a;
  line-height: 1.6;
}

.form,
.fields {
  display: grid;
  gap: 18px;
  margin-top: 24px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

.form label,
.fields label {
  display: grid;
  gap: 8px;
  font-weight: 600;
}

.form input,
.form select,
.fields input {
  width: 100%;
  border: 1px solid #d8dce5;
  border-radius: 10px;
  padding: 12px;
  font: inherit;
  box-sizing: border-box;
}

.upload {
  border: 1px dashed #aeb5c4;
  border-radius: 14px;
  padding: 24px;
  cursor: pointer;
}

.upload input {
  margin-top: 8px;
}

.upload small,
.fields small {
  color: #72798a;
  font-weight: 400;
}

.preview {
  width: 100%;
  max-height: 420px;
  object-fit: contain;
  border-radius: 12px;
  background: #111318;
}

.form button {
  border: 0;
  border-radius: 10px;
  padding: 13px 18px;
  background: #17191f;
  color: white;
  font-weight: 700;
  cursor: pointer;
}

.form button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.error {
  color: #a11919;
  background: #fff0f0;
  border-radius: 10px;
  padding: 12px 14px;
}

.resultHeader {
  display: flex;
  align-items: start;
  justify-content: space-between;
  gap: 16px;
}

.status {
  border-radius: 999px;
  background: #eef0f5;
  padding: 7px 10px;
  font-size: 12px;
  font-weight: 700;
  text-transform: capitalize;
}

.warningBox {
  margin-top: 16px;
  border-radius: 10px;
  background: #fff8e8;
  padding: 12px 14px;
}

.warningBox p {
  margin: 4px 0;
}

@media (max-width: 640px) {
  .page {
    padding: 24px 12px;
  }

  .card {
    padding: 20px;
  }

  .grid {
    grid-template-columns: 1fr;
  }
}
```

## `main-app/src/lib/ocr/client.ts`

```typescript
import "server-only";

import { OcrResponse, OcrServiceError } from "./types";

const DEFAULT_TIMEOUT_MS = 45_000;

function getRequiredEnv(name: "OCR_SERVICE_URL" | "OCR_SERVICE_SECRET"): string {
  const value = process.env[name]?.trim();
  if (!value) {
    throw new Error(`${name} is not configured`);
  }
  return value;
}

async function safeJson(response: Response): Promise<unknown> {
  try {
    return await response.json();
  } catch {
    return null;
  }
}

export async function requestOcrExtraction(formData: FormData): Promise<OcrResponse> {
  const baseUrl = getRequiredEnv("OCR_SERVICE_URL").replace(/\/$/, "");
  const secret = getRequiredEnv("OCR_SERVICE_SECRET");

  let response: Response;
  try {
    response = await fetch(`${baseUrl}/v1/ocr/extract`, {
      method: "POST",
      headers: {
        "X-OCR-Service-Key": secret,
      },
      body: formData,
      cache: "no-store",
      signal: AbortSignal.timeout(DEFAULT_TIMEOUT_MS),
    });
  } catch (error) {
    const message = error instanceof Error ? error.message : "Unknown network failure";
    throw new OcrServiceError(`OCR service is unavailable: ${message}`, 503);
  }

  const payload = await safeJson(response);
  if (!response.ok) {
    const detail =
      payload && typeof payload === "object" && "detail" in payload
        ? String((payload as { detail: unknown }).detail)
        : "OCR request failed";
    throw new OcrServiceError(detail, response.status, payload);
  }

  return payload as OcrResponse;
}
```

## `main-app/src/lib/ocr/types.ts`

```typescript
export type OcrProvider = "paddle" | "openai";
export type OcrStatus = "completed" | "review_required" | "unsupported" | "failed";
export type DocumentType = "nin" | "voter_card" | "drivers_licence" | "unknown";
export type DocumentSide = "front" | "back" | "unknown";

export interface OcrPoint {
  x: number;
  y: number;
}

export interface OcrLine {
  text: string;
  confidence: number | null;
  polygon: OcrPoint[];
}

export interface ExtractedField {
  raw_value: string | null;
  normalized_value: string | null;
  confidence: number | null;
  source_line_indexes: number[];
  warnings: string[];
}

export interface DocumentClassification {
  country: string | null;
  document_type: DocumentType;
  version: string | null;
  side: DocumentSide;
  confidence: number | null;
}

export interface OcrResponse {
  job_id: string;
  status: OcrStatus;
  provider: OcrProvider;
  document: DocumentClassification;
  fields: Record<string, ExtractedField>;
  raw_lines: OcrLine[];
  warnings: string[];
  requires_manual_review: boolean;
  provider_metadata: Record<string, unknown>;
}

export class OcrServiceError extends Error {
  constructor(
    message: string,
    public readonly status: number,
    public readonly details?: unknown,
  ) {
    super(message);
    this.name = "OcrServiceError";
  }
}
```

## `main-app/src/lib/ocr/validation.test.ts`

```typescript
import assert from "node:assert/strict";
import test from "node:test";

import { validateImageCandidate } from "./validation.ts";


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

## `main-app/src/lib/ocr/validation.ts`

```typescript
export const MAX_IMAGE_BYTES = 8 * 1024 * 1024;

export const SUPPORTED_IMAGE_TYPES = new Set([
  "image/jpeg",
  "image/png",
  "image/webp",
]);

export interface ImageCandidate {
  type: string;
  size: number;
}

export function validateImageCandidate(file: ImageCandidate): string[] {
  const errors: string[] = [];

  if (!SUPPORTED_IMAGE_TYPES.has(file.type)) {
    errors.push("Use a JPEG, PNG, or WebP image.");
  }

  if (file.size <= 0) {
    errors.push("The selected image is empty.");
  }

  if (file.size > MAX_IMAGE_BYTES) {
    errors.push("The image must be 8 MB or smaller.");
  }

  return errors;
}
```

## `main-app/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": false,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", ".next/types/**/*.ts", "**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules"]
}
```

