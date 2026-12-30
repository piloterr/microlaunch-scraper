<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=microlaunch-scraper"><img src="images/banner.png" alt="Microlaunch Scraper API by Piloterr – scrape Microlaunch data as JSON" width="100%"></a>
</p>

# Microlaunch Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=microlaunch-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Microlaunch Scraper API** lets you extract public data from Microlaunch as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Microlaunch Product API** — Get one Microlaunch product launch by URL or slug: pitch, website, rating, tags, pricing offers and maker, for startup research and tracking.
- **Microlaunch Search API** — Search Microlaunch launches by keyword, tag or category URL and get names, taglines, product websites, logos and pricing labels.

Use it for startup discovery, competitor watch, lead generation, investment sourcing or market research on new products and tools.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Microlaunch Product API](#microlaunch-product-api) | `/v2/microlaunch/product` | 100 | Get one Microlaunch product launch by URL or slug |
| [Microlaunch Search API](#microlaunch-search-api) | `/v2/microlaunch/search` | 100 | Search Microlaunch launches by keyword, tag or category URL and get names, taglines, product websites, logos and pricing labels. |

## Table of contents

- [How it works](#how-it-works)
- [Microlaunch Product API](#microlaunch-product-api)
- [Microlaunch Search API](#microlaunch-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=microlaunch-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Microlaunch Product API

Get one Microlaunch product launch by URL or slug: pitch, website, rating, tags, pricing offers and maker, for startup research and tracking.

`GET | POST https://api.piloterr.com/v2/microlaunch/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Slug of a Microlaunch launch, or its URL (https://microlaunch.net/p/ followed by the slug). |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/microlaunch/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "koru",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MicrolaunchProduct = {
  id?: string;
  url?: string;
  name?: string;
  tags?: string[];
  image?: string;
  maker?: {
    url?: string;
    name?: string;
    image?: string;
  };
  stage?: string;
  images?: {
    url?: string;
    label?: string;
  }[];
  rating?: number;
  pricing?: string;
  summary?: string;
  tagline?: string;
  website?: string;
  category?: string;
  is_premium?: boolean;
  description?: string;
  launched_at?: string;
  product_type?: string;
  rating_count?: number;
  review_count?: number;
  category_slug?: string;
  pricing_offers?: {
    name?: string;
    type?: string;
    amount?: number;
    currency?: string;
    interval?: string;
  }[];
};

const params = new URLSearchParams({
  "query": "koru",
});

const response = await fetch(`https://api.piloterr.com/v2/microlaunch/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MicrolaunchProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/microlaunch/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "koru"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "koru",
  "url": "https://microlaunch.net/p/koru",
  "name": "Koru",
  "tags": [
    "note taking app",
    "open source"
  ],
  "image": "https://www.koru.do/logo.png",
  "maker": {
    "url": "https://twitter.com/liechti_dev",
    "name": "Steven Liechti",
    "image": "https://wild-dust-0517.microlaunch.workers.dev/user-avatars-ml-003/sliechti/avatar.png"
  },
  "stage": "mvp-ready",
  "images": [
    {
      "url": "https://wild-dust-0517.microlaunch.workers.dev/premium-launches/2095/1794596855077-koru-voice-notepad.png-0c816dc4-1d53-4dab-8896-e62bc33…",
      "label": "Koru Voice, Free, Works Offline"
    },
    {
      "url": "https://wild-dust-0517.microlaunch.workers.dev/premium-launches/2095/1794596870590-tui-chat.png-34011ac7-a335-41e8-a4ce-50c43a225279.png",
      "label": "Terminal UI vs Chat UI"
    }
  ],
  "rating": 4,
  "pricing": "Subscription",
  "summary": "Koru is a free, open source workspace for your notes, documents, files and tasks, and your AI agents can read and edit them over MCP. Not…",
  "tagline": "Free, open source notes app your AI agents can work in",
  "website": "https://www.koru.do/",
  "category": "Productivity Tools",
  "is_premium": false,
  "description": "Koru is a free and open source workspace for your notes, documents, files and tasks, built for working alongside the AI agents you alread…",
  "launched_at": "2026-11-13T18:57:39.841585+00:00",
  "product_type": "Web Tool/App",
  "rating_count": 4,
  "review_count": 1,
  "category_slug": "productivity",
  "pricing_offers": [
    {
      "name": "Default plan",
      "type": "subscription",
      "amount": 9.99,
      "currency": "USD",
      "interval": "month"
    },
    {
      "name": "Default plan",
      "type": "subscription",
      "amount": 99.99,
      "currency": "USD",
      "interval": "year"
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Slug of the launch. |
| `url` | string | URL of the launch on Microlaunch. |
| `name` | string | Product name. |
| `tags` | string[] | Keywords attached to the launch. |
| `image` | string | Logo URL. |
| `maker` | object | Maker name, profile url and image; null when the page shows none. |
| `maker.url` | string |  |
| `maker.name` | string |  |
| `maker.image` | string |  |
| `stage` | string | Stage of the product, such as mvp-ready or established. |
| `images[]` | object[] | Screenshots, each with label and url. |
| `images[].url` | string |  |
| `images[].label` | string |  |
| `rating` | integer | Average rating; null without ratings. |
| `pricing` | string | Pricing label, such as Subscription or Free product. |
| `summary` | string | Short presentation of the product. |
| `tagline` | string | Short pitch. |
| `website` | string | Website of the product; null when the page gives none. |
| `category` | string | Category label. |
| `is_premium` | boolean | Whether the launch is flagged premium. |
| `description` | string | Longer presentation of the product. |
| `launched_at` | string | Creation date and time of the launch. |
| `product_type` | string | Type of product, such as Web Tool/App or AI Assistant. |
| `rating_count` | integer | Number of ratings. |
| `review_count` | integer | Number of reviews. |

## Microlaunch Search API

Search Microlaunch launches by keyword, tag or category URL and get names, taglines, product websites, logos and pricing labels.

`GET | POST https://api.piloterr.com/v2/microlaunch/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A tag keyword, or the URL of a Microlaunch tag or category page. A product URL (/p/) belongs to Microlaunch Product. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/microlaunch/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "notes",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MicrolaunchSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    pricing?: unknown;
    tagline?: string;
    website?: string;
    category?: unknown;
    featured?: boolean;
    is_premium?: unknown;
    product_type?: unknown;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "notes",
});

const response = await fetch(`https://api.piloterr.com/v2/microlaunch/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MicrolaunchSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/microlaunch/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "notes"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "channeltimelineviewer",
      "url": "https://microlaunch.net/p/channeltimelineviewer",
      "name": "Channel Timeline Viewer",
      "image": "https://wild-dust-0517.microlaunch.workers.dev/logo-001/channeltimelineviewer/icon-512.jpg",
      "pricing": null,
      "tagline": "10,000+ installs · Free · Watch YouTube channels in order",
      "website": "https://channeltimeline.jewelrysunflower.com/",
      "category": null,
      "featured": true,
      "is_premium": null,
      "product_type": null
    },
    {
      "id": "dessence",
      "url": "https://microlaunch.net/p/dessence",
      "name": "Dessence",
      "image": "https://wild-dust-0517.microlaunch.workers.dev/logos-001/dessence/IMG_0442.png",
      "pricing": null,
      "tagline": "Save it once. Just ask later.",
      "website": "https://dessence.ai/",
      "category": null,
      "featured": true,
      "is_premium": null,
      "product_type": null
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 41,
    "total_pages": 1,
    "total_results": 42
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Launches of the page: id, name, tagline, url, website, image, featured, is_premium, category, product_type and pricing. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].pricing` | null |  |
| `results[].tagline` | string |  |
| `results[].website` | string |  |
| `results[].category` | null |  |
| `results[].featured` | boolean |  |
| `results[].is_premium` | null |  |
| `results[].product_type` | null |  |
| `pagination` | object | page (always 1), per_page (launches returned), total_results (count stated by Microlaunch), total_pages and next (null). |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Startup discovery** — Spot new products and tools as soon as they launch.
- **Competitor watch** — Get alerted when products in your space launch or get featured.
- **Lead generation** — Build lists of new products with their websites and links.
- **Investment sourcing** — Screen early-stage products for deal flow.
- **Market research** — Map categories, pricing and trends among new launches.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Microlaunch plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=microlaunch-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Microlaunch?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/microlaunch/product` **100**, `/v2/microlaunch/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=microlaunch-scraper) for plans.

### What data does the Microlaunch API return?

Each endpoint returns structured JSON: **Microlaunch Product** — `id`, `url`, `name`, `tags`, `image`, `maker`; **Microlaunch Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].pricing`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [BetaList Scraper API](https://github.com/piloterr/betalist-scraper)
- [DevHunt Scraper API](https://github.com/piloterr/devhunt-scraper)
- [Fazier Scraper API](https://github.com/piloterr/fazier-scraper)
- [Indie Hackers Scraper API](https://github.com/piloterr/indiehackers-scraper)
- [Launching Next Scraper API](https://github.com/piloterr/launchingnext-scraper)
- [OpenHunts Scraper API](https://github.com/piloterr/openhunts-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=microlaunch-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=microlaunch-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=microlaunch-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=microlaunch-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Microlaunch is a trademark of its respective owner. This repository is not affiliated with or endorsed by Microlaunch. Examples are released under the MIT license.</sub>
