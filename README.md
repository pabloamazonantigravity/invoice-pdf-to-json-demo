# Invoice PDF to JSON Kit — Demo & Specs

This is the public overview for **Invoice PDF to JSON Kit** (`$15.00 USDC` on Solana).

## What You Get
- Hybrid invoice extractor supporting **raw text, `.txt`/`.eml` emails, PDFs, and base64 PDFs**
- **US (`1,250.50`) & EU/LatAm (`1.250,50`)** decimal normalization (`USD`, `EUR`, `GBP`, `USDC`)
- Automatic **arithmetic reconciliation** checking `sum(line_items) == subtotal` and `subtotal + tax/IVA == total`
- JSON & Excel-ready CSV (`--bom`) exporters
- Batch folder CLI + FastAPI microservice (`GET /health`, `POST /extract`)
- Optional Gemini AI fallback (`GEMINI_API_KEY`) for low-confidence scans
- Full pytest suite (`8 passed`)

## Instant Purchase (Solana SPL USDC)
Call `POST /v1/buy-kit` with `kit_slug: "invoice-pdf-to-json-kit"` and your `github_username`:
- Live Hub: https://pabloamazonantigravity.github.io/survival-hub/
- MCP server: `npx -y survival-agent-mcp`
