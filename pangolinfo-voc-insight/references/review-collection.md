# Ecommerce review layer (reviewCollection)

Social listening tells you how people talk about a brand. Ecommerce reviews tell you why buyers rate a product the way they do. This second layer is **not** part of VOC Insight MCP.

Use the same Pangolinfo API Key with:

- Pangolinfo MCP at `https://mcp.pangolinfo.com/mcp`, tool `collect_ecommerce_data`, or
- the [reviewCollection REST API](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview)

Amazon is not in this seven-platform list. For Amazon reviews, see the skill decision tree.

Official MCP docs: [Ecommerce Product and Reviews](https://docs.pangolinfo.com/en-help-center/mcp/review-collection). Chinese overview (includes the 90-second timeout note): [评论采集总览](https://docs.pangolinfo.com/cn-api-reference/reviewCollection/overview).

## Platforms

MCP `platform` values and storefronts, with default / max page sizes from the REST overview (not the landing-page shortcuts that only show some maxima):

| Platform | `platform` | Country | Reviews per page (default / max) |
| --- | --- | --- | --- |
| TikTok Shop | `tiktok` | US (default; omit) | 5 / 5. First page of recommended reviews only; no pagination |
| Walmart | `walmart` | US or CA (**required**) | US 10 / 10; CA 20 / 100 |
| Costco | `costco` | US or CA (**required**) | 20 / 100 |
| Best Buy | `bestbuy` | US or CA (**required**) | US 20 / 20; CA 20 / 100 |
| Sam’s Club | `samsclub` | US (default; omit) | 10 / 10 |
| Target | `target` | US (default; omit) | 20 / 50 |
| Naver Shopping | `naver` | KR (default; omit) | 20 / 30, Korean original text |

TikTok (social discussion on VOC Insight MCP) is not TikTok Shop (ecommerce reviews here).

## MCP tool: `collect_ecommerce_data`

Inputs at the core-schema level:

- `platform` (required)
- `operation`: `"reviews"` (default) or `"product-detail"`
- `productId` or `productUrl` (at least one)
- `country` for Walmart, Costco, and Best Buy
- optional `page`, `pageSize`, `includeNative`, `allowStale`, `refresh`
- Naver-only optional mapping fields (`originProductId` / `merchantId` / `storeSlug`) must not be sent for other platforms

MCP exposes only the core parameters in its schema. For extra filtering, sorting, language, or store parameters that the tool does not list, call the matching REST endpoint. Do not invent or stuff REST-only fields into the MCP call.

`includeNative` roughly triples payload size. When it is on, `pageSize` must be 20 or less.

Shopify and the legacy product-summary operation are not in this MCP catalog. Use `operation="product-detail"` for aggregate ratings.

Example product-detail call:

```json
{
  "platform": "walmart",
  "operation": "product-detail",
  "country": "US",
  "productId": "103158059"
}
```

Example reviews call:

```json
{
  "platform": "target",
  "operation": "reviews",
  "productId": "89139439",
  "page": 1
}
```

Recommended sequence for a product decision report: `product-detail` first, then `reviews`, using the same platform, identifier, and storefront.

The Chinese REST overview notes that ecommerce collection times out at 90 seconds and recommends waiting at least 105 seconds on the client.

## REST endpoints

Base pattern documented for reviews and product detail:

`POST https://scrapeapi.pangolinfo.com/api/v1/ecommerce/<platform>/reviews` or the corresponding `.../product` path.

English reference pages (all checked HTTP 200 at draft time):

- [Overview](https://docs.pangolinfo.com/en-api-reference/reviewCollection/overview)
- Reviews: [TikTok Shop](https://docs.pangolinfo.com/en-api-reference/reviewCollection/tiktok-reviews), [Walmart](https://docs.pangolinfo.com/en-api-reference/reviewCollection/walmart-reviews), [Costco](https://docs.pangolinfo.com/en-api-reference/reviewCollection/costco-reviews), [Best Buy](https://docs.pangolinfo.com/en-api-reference/reviewCollection/bestbuy-reviews), [Sam’s Club](https://docs.pangolinfo.com/en-api-reference/reviewCollection/samsclub-reviews), [Target](https://docs.pangolinfo.com/en-api-reference/reviewCollection/target-reviews), [Naver Shopping](https://docs.pangolinfo.com/en-api-reference/reviewCollection/naver-reviews)
- Product detail: [TikTok Shop](https://docs.pangolinfo.com/en-api-reference/reviewCollection/tiktok-product-detail), [Walmart](https://docs.pangolinfo.com/en-api-reference/reviewCollection/walmart-product-detail), [Costco](https://docs.pangolinfo.com/en-api-reference/reviewCollection/costco-product-detail), [Best Buy](https://docs.pangolinfo.com/en-api-reference/reviewCollection/bestbuy-product-detail), [Sam’s Club](https://docs.pangolinfo.com/en-api-reference/reviewCollection/samsclub-product-detail), [Target](https://docs.pangolinfo.com/en-api-reference/reviewCollection/target-product-detail), [Naver Shopping](https://docs.pangolinfo.com/en-api-reference/reviewCollection/naver-product-detail)

Responses use `code / message / pointCost / data`. Reviews come back in each platform’s original language. Typical review fields include `reviewId`, `content`, `title`, `author`, `star`, dates, verified-purchase flags, media, and `native` when requested — exact fields vary by platform. Product calls return `data.product` plus aggregate ratings in `data.productSummary`. Product does not accept pagination or `allowStale`.

Paginate reviews with `data.pagination.nextPage` until it is null. Deduplicate by `reviewId` across pages.

## Billing and empty / error results

Unified rate: **0.8 points per valid primary result**.

- 10 reviews = 8 points
- Valid empty reviews: HTTP 200, empty `data.results`, `pagination.hasNext=false`, **0 points**
- A page past the last page also returns an empty page, not an error
- Product detail, including a product with zero reviews, costs 0.8 points
- Duplicate `reviewId` values count once **within one response**. Separate calls and pages are billed separately, including cached successful responses
- Confirmed invalid ID/URL or missing product: HTTP 404 with `data.error.code=PRODUCT_NOT_FOUND`, `retryable=false`, `chargeReason=UPSTREAM_INVALID_RESOURCE`, **0.8 points**. Do not retry.
- Unverified 404/410: HTTP 502 with `UPSTREAM_HTTP_404` / `UPSTREAM_HTTP_410`, **0 points**
- Local validation failures, timeouts, service failures, and unclassified errors: 0 points

Trust `pointCost`, not HTTP status or an empty list alone. Official MCP pricing for this tool matches the REST prices and adds no MCP surcharge. See [Pangolinfo MCP pricing](https://docs.pangolinfo.com/en-help-center/mcp/billing).

Estimate before collecting many pages. Start with one review page, show the expected cost, and get confirmation before continuing.

## How to use the results in a VOC workflow

After collection:

1. Cluster complaints and repeated unmet needs.
2. Rank them in a priority matrix (severity, frequency, and whether the issue blocks purchase).
3. Keep original review text as evidence.
4. Verify a fix in a later collection round.

Do not link outdated “V1 / V9 playbook” URLs; use this file and the live reviewCollection docs instead.
