# Olive Young Korea & Global MCP Server (올리브영 MCP 서버)

[![Apify Store](https://img.shields.io/badge/Apify%20Store-oliveyoung--global--kr--beauty--api-00aa5b)](https://apify.com/studio001/oliveyoung-global-kr-beauty-api?fpr=fp2m8h)
[![Pricing](https://img.shields.io/badge/Pay--Per--Event-%240.79%20Gold%20%2F%20%240.99%20Free%20per%201K-blue)](https://apify.com/studio001/oliveyoung-global-kr-beauty-api?fpr=fp2m8h)
[![Transport](https://img.shields.io/badge/MCP-Streamable%20HTTP-purple)](https://mcp.apify.com/?tools=fetch-actor-details,studio001/oliveyoung-global-kr-beauty-api)
[![License: MIT](https://img.shields.io/badge/License-MIT-gray)](./LICENSE)

**English (Olive Young Scraper API)** | **[한국어 (올리브영 MCP 서버 가이드)](#한국어--올리브영-mcp-서버)**

Connect **Claude Code, Claude Desktop, Cursor, VS Code, or Windsurf** directly to live **Olive Young Korea (`oliveyoung.co.kr`) & Olive Young Global (`global.oliveyoung.com`)** K-Beauty catalogs, KRW/USD pricing parity, Top 100 Best Sellers, trending keywords, Today's Special (`오늘특가`), and Today Dream (`오늘드림`) flags over a single Streamable HTTP MCP URL — no login, no cookies, and zero headless browsers (`256 MB` RAM vs `2–4 GB` Playwright scrapers).

Powered by **[`studio001/oliveyoung-global-kr-beauty-api`](https://apify.com/studio001/oliveyoung-global-kr-beauty-api?fpr=fp2m8h)** on Apify (`$0.79/1K` Gold · `$0.99/1K` Free · `$0.00005` start fee · `$0` Global proxy via smart split-proxy routing · `$0` on failed queries · hard `maxTotalChargeUsd` spend cap).

---

## Pinned MCP Endpoint

```text
https://mcp.apify.com/?tools=fetch-actor-details,studio001/oliveyoung-global-kr-beauty-api
```

- **Protocol:** Streamable HTTP (`Authorization: Bearer <APIFY_TOKEN>` or Apify OAuth sign-in)
- **Tools exposed:**
  - `fetch-actor-details` — free input schema & pricing inspection before running
  - `studio001--oliveyoung-global-kr-beauty-api` — Olive Young Global & Korea K-Beauty search, Top 100 Best Sellers & trending keywords
- **3 Built-In Modes:**
  - `search` — keyword & brand search across `"global"`, `"kr"`, or `"both"` storefronts simultaneously
  - `best_sellers` — Global Top 100 Best Sellers ranking (`order-best` with automatic ranking fallback)
  - `popular_keywords` — live trending K-Beauty search terms and rank deltas (`rankDiff`)
- **Extracted fields:** `storefront` (`global`/`kr`), `rank`, `productId`, `productName` & `originalProductName`, `brandName` & `originalBrandName`, `categoryName`, `currency` (`KRW`, `USD`, `JPY`, `EUR`, `SGD`, `GBP`), `regularPrice`, `salePrice`, `discountRate`, `rating`, `reviewCount`, `todaySpecial` (`오늘특가`), `quickDelivery` (`오늘드림`), `isBestSeller`, `isSoldOut`, `imageUrl`, `productUrl`.

---

## Open Endpoint (Tool List Without a Token)

```text
https://oliveyoung-kbeauty-mcp.studio001.dev/mcp
```

- `initialize` and `tools/list` answer without credentials, so MCP directories and health checks can read the full tool schemas. This is the URL published to the official MCP Registry as `dev.studio001/oliveyoung-kbeauty-mcp`.
- Running a tool starts the Actor on **your** Apify account. Send your own token as `Authorization: Bearer <APIFY_TOKEN>`; the endpoint relays it to `mcp.apify.com` for that call and stores nothing. `fetch-actor-details` also works without a token.
- Want Apify OAuth sign-in instead of a token? Use the pinned `mcp.apify.com` URL above.
- The endpoint is the small Cloudflare Worker in [`src/`](./src). `npm test` runs its checks, and `npm run sync-tools` refreshes the tool snapshot from `mcp.apify.com` with your `APIFY_TOKEN`.
- [`bin/stdio.mjs`](./bin/stdio.mjs) serves the same handler over stdio for clients that launch a local process (`node bin/stdio.mjs`, Node 20+, no dependencies). Glama's build checks use it. Listing tools needs no token; set `APIFY_TOKEN` in its environment to run the Actor.

---

## Quick Setup (1-Click Copy)

Get an Apify API token from **Apify Console → Settings → API & Integrations** (or use Apify OAuth in Claude Desktop), then set `export APIFY_TOKEN="apify_api_..."`.

### Claude Code
```bash
claude mcp add --transport http oliveyoung-kbeauty \
  "https://mcp.apify.com/?tools=fetch-actor-details,studio001/oliveyoung-global-kr-beauty-api" \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "oliveyoung-kbeauty": {
      "url": "https://mcp.apify.com/?tools=fetch-actor-details,studio001/oliveyoung-global-kr-beauty-api",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "apify-token",
      "description": "Apify API token (Console > Settings > API & Integrations)",
      "password": true
    }
  ],
  "servers": {
    "oliveyoung-kbeauty": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=fetch-actor-details,studio001/oliveyoung-global-kr-beauty-api",
      "headers": {
        "Authorization": "Bearer ${input:apify-token}"
      }
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)
```json
{
  "mcpServers": {
    "oliveyoung-kbeauty": {
      "serverUrl": "https://mcp.apify.com/?tools=fetch-actor-details,studio001/oliveyoung-global-kr-beauty-api",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

### Claude Desktop (OAuth — No Token Needed)
Open **Settings → Connectors → Add custom connector** and paste:
```text
https://mcp.apify.com/?tools=fetch-actor-details,studio001/oliveyoung-global-kr-beauty-api
```

---

## Example Prompts for Your AI Agent

- *"Pull the Olive Young Global Top 100 Best Sellers in USD and highlight which skincare brands have the highest discount rate or are Today's Special."*
- *"Search both Olive Young Korea (`선크림`) and Olive Young Global (`sunscreen`) to compare KRW vs USD price parity for Round Lab and Torriden."*
- *"Fetch the live trending K-Beauty `popular_keywords` on Olive Young Global and check which products rank top 10 for the fastest-rising term."*

---

## Honest Price Comparison (Audited Live)

Live Apify Store pricing comparison (audited continuously from the anonymous Store API at [studio001inc.github.io/studio001-agent-tools/#compare](https://studio001inc.github.io/studio001-agent-tools/#compare)):

| Scraper / API | Free Tier / 1K | Gold Tier / 1K | Start Fee | Scope & Honest Trade-off |
|---|---:|---:|---:|---|
| **[`studio001/oliveyoung-global-kr-beauty-api`](https://apify.com/studio001/oliveyoung-global-kr-beauty-api?fpr=fp2m8h)** | **$0.99** | **$0.79** | **$0.00005** | **Dual storefront (`global` + `kr` + `both`)**, Top 100 Best Sellers, trending keywords, `todaySpecial` & `quickDelivery`, `$0` Global proxy (`256 MB` zero-browser), `$0` on failed ops. Newer listing (`users30d` still growing). |
| `sian.agency/olive-young-product-scraper` | $7.80 | $1.30 | $0.05 | **Global storefront only** (`7.9x` pricier on Free + `$0.05` start fee per run). Also pricier at Gold tier (`$1.30/1K`), but includes detail ingredients; more established (`12` 30d users). |
| `cocomoon/oliveyoung-scraper` | $4.00 | $3.60 | $0.005 | Korea store (`oliveyoung.co.kr`) rankings, search & KR/EN INCI ingredients. Higher per-1K rate, but established user base (`51` 30d users) and full INCI ingredient lists. |
| `cocomoon/oliveyoung-review-scraper` | $3.00 | $2.60 | $0.005 | Dedicated deep review scraper (KR + Global past the 100-review cap); specialized for full review text & reviewer skin profile (`27` 30d users). |

> **Spend safety:** Every run supports `maxTotalChargeUsd` so an AI agent loop or daily K-Beauty price monitor can never exceed your budget.

---

## 한국어 — 올리브영 MCP 서버

**Claude, Cursor, VS Code, Windsurf** 같은 AI 에이전트에서 별도 로그인이나 헤드리스 브라우저 없이 **올리브영 한국몰(`oliveyoung.co.kr`)과 올리브영 글로벌(`global.oliveyoung.com`)**의 상품 가격(KRW/USD), 글로벌 Top 100 베스트셀러, 실시간 인기 검색어, 오늘특가(`todaySpecial`), 오늘드림(`quickDelivery`) 데이터를 바로 조회할 수 있는 원격 MCP 서버입니다.

### 핵심 특징
- **단일 URL 연결 (Streamable HTTP):** `https://mcp.apify.com/?tools=fetch-actor-details,studio001/oliveyoung-global-kr-beauty-api` 주소만 연결하면 도구 2개(`fetch-actor-details`, `studio001--oliveyoung-global-kr-beauty-api`)가 즉시 활성화됩니다.
- **한국몰 + 글로벌몰 동시 수집 & 스마트 분리 프록시:**
  - `storefront: "both"` 옵션으로 한국몰(`KRW`)과 글로벌몰(`USD`/`JPY`/`EUR`/`SGD`/`GBP`)을 한 번의 실행에서 동시에 비교할 수 있습니다.
  - 글로벌 요청은 `$0` 직통 연결을 유지하고, 한국몰 요청만 Apify Cloud에서 자동으로 KR 레지덴셜 프록시로 분리 라우팅해 프록시 낭비를 줄였습니다.
- **투명한 종량제 (Pay-Per-Event):**
  - Free 티어 **`$0.99 / 1,000건`**, Gold 티어 **`$0.79 / 1,000건`** (시작 수수료 `$0.00005`, 실패/빈 응답은 **`$0` 과금 없음**).
  - Global 전용 `$7.80/1K` Free 티어 스크래퍼 대비 비용을 크게 낮췄으며, `maxTotalChargeUsd`로 실행당 최대 비용 상한을 걸 수 있습니다.
- **3가지 내장 모드:** `search`(키워드·브랜드 검색), `best_sellers`(글로벌 Top 100 베스트셀러), `popular_keywords`(실시간 급상승 검색어 및 순위 변동).

### 활용 예시
- **K-뷰티 글로벌 vs 한국몰 가격 격차(KRW/USD)** 및 할인율·오늘특가 프로모션 모니터링
- **글로벌 Top 100 베스트셀러** 일일 스냅샷으로 급상승 브랜드·품절(`isSoldOut`) 조기 포착
- 한국 이커머스 통합 자동화 (올리브영 + 쿠팡 + 무신사 + 네이버 블로그/카페 워크플로우: [`studio001-apify-clients`](https://github.com/studio001inc/studio001-apify-clients))

---

## More Studio 001 MCP Tools & Workflows

- **All Studio 001 Actors in one MCP URL (Korea + US + B2B + Finance):** [`studio001inc/studio001-agent-tools`](https://github.com/studio001inc/studio001-agent-tools)
- **Live honest price comparison & interactive MCP config builder:** [studio001inc.github.io/studio001-agent-tools](https://studio001inc.github.io/studio001-agent-tools/)
- **Apify Storefront (Olive Young Actor):** [apify.com/studio001/oliveyoung-global-kr-beauty-api](https://apify.com/studio001/oliveyoung-global-kr-beauty-api?fpr=fp2m8h)
- **Coupang Korea MCP Server (쿠팡 MCP):** [`studio001inc/coupang-korea-mcp`](https://github.com/studio001inc/coupang-korea-mcp)
- **TikTok Shop US MCP Server:** [`studio001inc/tiktok-shop-us-mcp`](https://github.com/studio001inc/tiktok-shop-us-mcp)
- **Shopify App Store MCP Server:** [`studio001inc/shopify-app-store-mcp`](https://github.com/studio001inc/shopify-app-store-mcp)
- **n8n templates, Clay recipes & Python examples:** [`studio001inc/studio001-apify-clients`](https://github.com/studio001inc/studio001-apify-clients)

## License

MIT — see [LICENSE](./LICENSE).
