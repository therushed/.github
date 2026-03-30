<img src="https://assets.therushed.com.br/institutional/logos/favicon.png" alt="Rushed" width="48" />

# Rushed.

**Intelligence, delivered at the speed of the market.**

Rushed is a news intelligence API built for the financial market. We scan 150+ sources every minute, classify every story with AI, and deliver exactly what's relevant — to the right person, at the right moment.

---

### What we do

Every article processed by Rushed goes through a deep AI pipeline:

- **25 sectors, 28 topics** — automatic classification
- **Sentiment analysis** — 5 levels with confidence scores
- **Market impact** — level, horizon, scope, confidence
- **Entity extraction** — companies, tickers, people, institutions (10 types)
- **5-dimension scoring** — source credibility, depth, exclusivity, financial impact, content type
- **Bilingual translation** — every article in PT and EN with editorial tone

### Products

| | |
|---|---|
| **[API](https://worker.rushed.com.br)** | RESTful API with 55+ endpoints, API key auth, tiered enrichment modules |
| **[SDK](https://www.npmjs.com/package/@therushed/sdk)** | `npm install @therushed/sdk` — TypeScript first, zero dependencies |
| **[Dashboard](https://dash.rushed.com.br)** | API keys, usage analytics, billing, team management |
| **[Terminal](https://therushed.com.br/terminal)** | Live news terminal — breaking alerts, filters, sentiment |
| **[Docs](https://docs.rushed.com.br)** | API reference, guides, interactive playground |

### Quick start

```bash
npm install @therushed/sdk
```

```typescript
import { Rushed } from '@therushed/sdk';

const rushed = new Rushed('rsh_live_xxxxxxxxxxxx');

const { data } = await rushed.articles.list({
  primarySector: 'FIN',
  sort: 'relevance',
  include: ['sentiment', 'entities'],
});
```

### Repositories

| Repo | Description |
|------|-------------|
| [`sdk`](https://github.com/therushed/sdk) | Node.js/TypeScript SDK |
| [`landing`](https://github.com/therushed/landing) | Landing page — therushed.com.br |
| [`docs`](https://github.com/therushed/docs) | API documentation (Mintlify) |
| [`dashboard`](https://github.com/therushed/dashboard) | Client dashboard |
| [`proxy`](https://github.com/therushed/proxy) | Cloudflare Worker proxy for terminal |

### Links

[Website](https://therushed.com.br) · [Docs](https://docs.rushed.com.br) · [Dashboard](https://dash.rushed.com.br) · [Status](https://status.rushed.com.br) · [npm](https://www.npmjs.com/package/@therushed/sdk)

---

<sub>Rushed® is a registered trademark of Rushed USA Inc. All rights reserved.</sub>
