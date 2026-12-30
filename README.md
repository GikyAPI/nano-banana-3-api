# Nano Banana 3 & Seedream 5 Image Generation API (via Giky API)

Production quickstart, live pricing reference, cURL / Python / Node.js examples, and Hosted MCP setup for **Nano Banana 3 & Seedream 5 Image Generation API** on **[Giky API](https://gikyapi.com/)**.

- **Unified Async API**: One `POST https://gikyapi.com/v1/tasks` endpoint with UUID `Idempotency-Key` retries and HMAC-SHA256 webhooks.
- **Pay-As-You-Go Prepaid Billing**: `$1 = 100 credits`, starting from `$5` via Stripe, **20 free signup credits (`$0.20`)** with no card required, credits never expire, and **$0.00 charged on failed tasks**.
- **Hosted MCP Server**: Connect Claude Code, Codex, Cursor, or VS Code directly to `https://gikyapi.com/mcp`.

## Supported Models & Live Starting Prices

| Model Slug | Name | Capabilities | Starting Price | Docs |
| --- | --- | --- | --- | --- |
| `gpt-image-2` | GPT Image 2 | text-to-image, image-to-image | $0.013572/image | [Specs](https://gikyapi.com/models/gpt-image-2/) |
| `midjourney` | Midjourney | text-to-image, image-to-image | $0.023143/image | [Specs](https://gikyapi.com/models/midjourney/) |
| `nano-banana-2-1` | Nano Banana 2.1 | text-to-image, image-to-image | $0.028572/image | [Specs](https://gikyapi.com/models/nano-banana-2-1/) |
| `nano-banana-3` | Nano Banana 3 | text-to-image, image-to-image | $0.028572/image | [Specs](https://gikyapi.com/models/nano-banana-3/) |
| `nano-banana-pro` | Nano Banana Pro | text-to-image, image-to-image | $0.128572/image | [Specs](https://gikyapi.com/models/nano-banana-pro/) |
| `seedream-5-flash` | Seedream 5 Flash | text-to-image, image-to-image | $0.023143/image | [Specs](https://gikyapi.com/models/seedream-5-flash/) |
| `seedream-5-lite` | Seedream 5 Lite | text-to-image, image-to-image | $0.039286/image | [Specs](https://gikyapi.com/models/seedream-5-lite/) |
| `seedream-5-pro` | Seedream 5 Pro | text-to-image, image-to-image | $0.05/image | [Specs](https://gikyapi.com/models/seedream-5-pro/) |

## Quickstart (cURL)

```bash
curl -X POST https://gikyapi.com/v1/tasks \
  -H "Authorization: Bearer $GIKY_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "model": "nano-banana-3",
    "operation": "text-to-image",
    "input": {
      "prompt": "Minimalist glass perfume bottle on travertine marble, morning sunlight caustics",
      "resolution": "1K",
      "aspect_ratio": "1:1",
      "output_format": "png"
    }
  }'
```

## Quickstart (Zero-Dependency CLI & MCP)

```bash
curl -fsSLO https://gikyapi.com/cli/giky-cli.mjs
node giky-cli.mjs schema nano-banana-3
node giky-cli.mjs setup mcp --client all --mode hosted
```

## Links

- Model Reference: https://gikyapi.com/models/nano-banana-3/
- Full 54-Model Catalog: https://gikyapi.com/models/
- Cost Calculator: https://gikyapi.com/tools/api-cost-calculator/
- Official MCP Server Repo: https://github.com/GikyAPI/gikyapi-mcp
- Official Python SDK: https://github.com/GikyAPI/gikyapi-python
