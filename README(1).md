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
