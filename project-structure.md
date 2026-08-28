identity-document-ocr/
├── main-app/                 # Next.js frontend + backend Route Handler
│   ├── src/app/
│   │   ├── api/ocr/
│   │   │   └── route.ts
│   │   └── scan-id/
│   │       └── page.tsx
│   └── src/lib/ocr/
│       ├── client.ts
│       ├── types.ts
│       └── validation.ts
│
├── ocr-service/              # Completely independent OCR codebase
│   ├── src/identity_ocr/
│   │   ├── api/
│   │   ├── core/
│   │   ├── extractors/
│   │   ├── providers/
│   │   ├── schemas/
│   │   └── services/
│   ├── tests/
│   ├── Dockerfile
│   ├── pyproject.toml
│   └── .env.example
│
└── docs/
    └── architecture + implementation documents