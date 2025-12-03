# URL Inspector API - Cloudflare Workers

A comprehensive URL analysis and inspection API built for Cloudflare Workers. This is a complete API-only backend (no frontend) designed to run on Cloudflare's edge network.

## Features

- **URL Inspection**: Full website analysis including SSL, performance, SEO, and security
- **Rate Limiting**: Built-in rate limiting using Cloudflare KV
- **API Key Management**: Create and manage API keys with different tiers
- **Webhooks**: Event-driven notifications via Cloudflare Queues
- **Monitoring**: URL uptime monitoring with scheduled checks
- **Scan History**: Track all scans per API key

## API Endpoints

### Core Analysis Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/status` | GET | Health check and status |
| `/api/metrics` | GET | System metrics |
| `/api/config` | GET | API configuration |
| `/api/inspect?url=` | GET | Full URL inspection |
| `/api/inspect` | POST | Batch URL inspection |
| `/api/basic?url=` | GET | Basic URL info |
| `/api/full?url=` | GET | Complete analysis |
| `/api/ssl?url=` | GET | SSL certificate analysis |
| `/api/security?url=` | GET | Security scanning |
| `/api/performance?url=` | GET | Performance metrics |
| `/api/seo?url=` | GET | SEO analysis |
| `/api/developer?url=` | GET | Developer tools |
| `/api/business?url=` | GET | Business intelligence |
| `/api/audit?url=` | GET | Comprehensive audit |
| `/api/ultimate?url=` | GET | Ultimate analysis |

### Management Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/keys` | POST | Create API key |
| `/api/v1/keys/validate` | GET | Validate API key |
| `/api/v1/keys/:id` | DELETE | Delete API key |
| `/api/v1/webhooks` | POST | Create webhook |
| `/api/v1/webhooks` | GET | List webhooks |
| `/api/v1/webhooks/:id` | DELETE | Delete webhook |
| `/api/v1/webhooks/test` | POST | Test webhook |
| `/api/v1/monitor` | POST | Add URL to monitoring |
| `/api/v1/monitor` | GET | List monitored URLs |
| `/api/v1/monitor/:id` | DELETE | Remove monitor |
| `/api/v1/history` | GET | Get scan history |

## Deployment Instructions

### Prerequisites

1. Cloudflare account
2. Wrangler CLI installed (`npm install -g wrangler`)
3. Node.js 18+

### Step 1: Login to Cloudflare

```bash
cd cloudflare-worker
wrangler login
```

### Step 2: Create D1 Database

```bash
wrangler d1 create url-inspector-db
```

Copy the `database_id` from the output and update `wrangler.toml`:

```toml
[[d1_databases]]
binding = "DB"
database_name = "url-inspector-db"
database_id = "YOUR_DATABASE_ID_HERE"  # Replace with actual ID
```

### Step 3: Create KV Namespaces

```bash
# Rate limiting KV
wrangler kv:namespace create RATE_LIMIT_KV

# Cache KV
wrangler kv:namespace create CACHE_KV
```

Update `wrangler.toml` with the namespace IDs.

### Step 4: Create Queue (for webhooks)

```bash
wrangler queues create webhook-queue
```

### Step 5: Run Database Migrations

```bash
# For local development
wrangler d1 migrations apply url-inspector-db --local

# For production
wrangler d1 migrations apply url-inspector-db
```

### Step 6: Install Dependencies

```bash
npm install
```

### Step 7: Local Development

```bash
npm run dev
```

The API will be available at `http://localhost:8787`

### Step 8: Deploy to Production

```bash
npm run deploy
```

Your API will be live at `https://url-inspector-api.<YOUR_SUBDOMAIN>.workers.dev`

## Configuration

### Environment Variables (wrangler.toml)

```toml
[vars]
ENVIRONMENT = "production"
API_VERSION = "1.0.0"
MAX_BATCH_SIZE = "50"
DEFAULT_TIMEOUT = "12000"
RATE_LIMIT_FREE = "10"
RATE_LIMIT_PREMIUM = "100"
RATE_LIMIT_ENTERPRISE = "1000"
```

### Rate Limits

| Tier | Requests/Min | Daily Limit |
|------|-------------|-------------|
| Free | 10 | 100 |
| Premium | 100 | 10,000 |
| Enterprise | 1,000 | 100,000 |

## Usage Examples

### Basic URL Inspection

```bash
curl "https://your-worker.workers.dev/api/inspect?url=https://example.com"
```

### Create API Key

```bash
curl -X POST "https://your-worker.workers.dev/api/v1/keys" \
  -H "Content-Type: application/json" \
  -d '{"name": "My API Key", "tier": "free"}'
```

### Batch Inspection

```bash
curl -X POST "https://your-worker.workers.dev/api/inspect" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{"urls": ["https://example.com", "https://google.com"]}'
```

### Create Webhook

```bash
curl -X POST "https://your-worker.workers.dev/api/v1/webhooks" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{
    "url": "https://your-server.com/webhook",
    "events": ["scan.completed", "ssl.expiring"]
  }'
```

## Cloudflare Features Used

- **Workers**: Serverless edge compute
- **D1**: SQLite database for API keys, webhooks, and history
- **KV**: Key-value storage for rate limiting and caching
- **Queues**: Async webhook delivery
- **Cron Triggers**: Scheduled cleanup tasks

## Differences from Original Express Version

| Feature | Express Version | Cloudflare Workers Version |
|---------|----------------|---------------------------|
| Background Jobs | `setInterval` | Cron Triggers |
| Webhooks | In-memory queue | Cloudflare Queues |
| Rate Limiting | Memory storage | Cloudflare KV |
| Database | PostgreSQL (Neon) | Cloudflare D1 |
| Runtime | Node.js | V8 Isolates |

## Limitations

- **CPU Time**: 50ms on free tier, 30s on paid
- **Request Size**: 100MB max
- **No WebSocket persistence**: Request-based execution
- **Some Node.js APIs**: May not be available

## License

MIT
